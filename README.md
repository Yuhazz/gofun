# Gofun — 多主办方活动票务平台

> 草稿状态：基于仓库现有代码结构与文档（`docs/order-pipeline.md`、`docs/load-testing-interview.md`、`PERFORMANCE_NUMBERS.md`）整理，待账号找回后替换仓库根目录 README。运行命令按仓库现有 `docker-compose.yml` / `.env.example` 写就，本次整理未实际启动验证，上线前请本人跑通一遍。

用户找演出、买票；主办方卖票、看转化；平台审批上架、盯系统健康。项目重点不在 CRUD，而在**限时开售（rush sale）场景下的库存一致性、订单异步确认与故障恢复**：抢票请求先被快速受理并落库，再由消息队列异步确认，任何一步失败都有可重驱动的恢复路径。

![Gofun](docs/demo/gofun-overview.gif)

## 功能概览

- **购票**：按城市/分类/关键词发现活动；门票制（按张数）与选座制（对号入座，VIP/前排/普通座分区）两种卖法；限时开售独立场次 + 倒计时，热门票档单独放量；沙箱收银台、售罄候补（选座活动不走候补）、电子票核销。
- **主办方**：销售概览（近 7 天金额/订单/票数/退款率，带环比）、购票转化漏斗（曝光 → 详情 → 下单 → 付款）、活动与场次/票档配置、厅图按场馆分组且**发布后冻结版本**、限时开售配置与现场核销。
- **平台**：系统健康页（流量、平均/尾部延迟、错误率、订单确认/库存预扣/队列积压）、主办方与活动审批、全站销售口径。

## 技术栈

| 层 | 选型 |
|---|---|
| 后端 | Go / Gin，分层 controller → service → repository → models |
| 数据 | MySQL 8.0（订单与库存的最终事实源）、Redis 7.4（库存预扣、限流、缓存） |
| 消息 | RabbitMQ（订单确认、库存归还事件），Transactional Outbox 投递 |
| 前端 | Vue 3 + Vite |
| 部署/可观测 | Docker Compose（另有 cluster 版）、Nginx、Prometheus + Grafana、GitHub Actions CI |

## 架构

```text
Vue 前端
   │  HTTP (JWT + 幂等键)
   ▼
Gin API ── 校验活动/票档/限购/幂等键
   │  Redis Lua 原子预扣库存 + 保存预扣凭证
   │  MySQL 事务：订单 + 明细 + Outbox（选座订单同事务占座）
   ▼  返回订单号（queued）
Outbox Publisher ×4 ── 分批领取 → 发 RabbitMQ 等发布确认 → 一条 SQL 批量更新成功状态
   ▼
Order Consumer ×12 ── 事务内扣减库存 + Inbox 去重 + 状态迁移 pending_payment，提交后 ACK
   ▼
支付回调（验签/核金额/锁内更新）→ 电子票；超时关单、退款、库存归还由恢复 Worker 兜底
```

后端目录：`backend/{controller,service,repository,models}` 业务分层，`backend/pkg/{lock,middleware,telemetry,validator,ws,apperr,response}` 基础设施，`backend/{search,metrics,migrations,container}` 搜索、指标、迁移与依赖装配；压测在 `tests/load`（k6）与 `backend/tests/load`。

## 核心难点与解决方案

### 1. 抢票不超卖：预扣与最终扣减分离
接单时用 Redis Lua 原子预扣库存并保存凭证，MySQL 事务只写订单与 Outbox 就返回，把慢的确认动作移出请求路径；Consumer 在事务内做最终库存扣减。库存按 32 个分桶（inventory bucket）分散行锁竞争——压测中分桶后 `row_lock_waits` 中位数由 1359 降到 274（-79.8%），MQ 追平时间 -50.2%，且超卖为 0（见 `PERFORMANCE_NUMBERS.md`）。

### 2. 订单不丢、不重：Outbox + Inbox 去重
订单与 Outbox 事件同事务落库，Publisher 分批领取、等 RabbitMQ 发布确认后批量更新状态，中途失败允许重投；Consumer 事务内做消费去重，重复投递不会重复扣库存。重复下单场景验证：1000 次请求对应 100 笔逻辑订单，最终只生成 100 单、库存只扣 100 次，相同幂等键改内容会被拒绝。

### 3. 支付、关单、退款的并发竞争
支付回调验签核金额后在事务中锁定支付记录与订单；超时扫描器每 10 秒分页扫到期订单，关单与支付用一致的加锁顺序并在锁内核查状态与期限，防止「支付成功又被关单」。退款先持久化 `refunding` 再在事务外调网关，超过 2 分钟未收尾由后台 Worker 重驱动；库存归还走 Outbox 事件 + `FOR UPDATE SKIP LOCKED` 领取 + 幂等 token（订单号+归还类型），Redis 已归还但 DB 提交失败时重试靠 token 去重，最多尝试 12 次。

### 4. 预扣与订单的恢复对账
恢复 Worker 分两个独立循环：超时关单（10 秒）与异常核查/库存归还（30 秒），另每 5 分钟做库存差异对账，互不阻塞。预扣恢复先查 MySQL：订单存在则确认凭证，不存在则写入与正常下单同主键的隐藏恢复标记订单——正在提交的订单与恢复动作只有一方能成功，从机制上避免误归还。

### 5. 限流分层
下单入口本地令牌桶（普通下单与抢票共用 150/s、burst 50）、每用户 Redis 滑动窗口、全局 HTTP 与 IP 限流各自独立；压测时逐层隔离验证，避免把快速 429 误读成下单吞吐。多实例部署时入口令牌桶需改集群额度（已知限制，见下）。

## 压测证据（可复现，勿外推）

方法：k6 `constant-arrival-rate` 真实 HTTP 请求，受理吞吐与后台确认吞吐分开统计；每轮排空后核对订单、Inbox、Redis/MySQL 库存。环境为单机 Docker 容器限额（后端 2 CPU/1GB、MySQL 2 CPU/2GB、Redis 1 CPU/512MB、RabbitMQ 1 CPU/1GB、Elasticsearch 1 CPU/1GB，`innodb_flush_log_at_trx_commit=1`、`sync_binlog=1`），压测端与被测系统共享主机，**数字不能外推为生产多机容量**。详见 `docs/load-testing-interview.md`。

- **持续压测**：150 单/秒持续 25 分钟，228,501 单全部最终确认，受理成功率 100%，HTTP P95/P99 约 70ms/162ms；中途插入 500/s×10s 高峰，待确认峰值 2,591 单，高峰后约 26 秒消化至正常。
- **优化对照**：300 请求/秒档位，Outbox 状态合并更新 + Consumer 查询精简 + Worker 6→12 后，实际确认吞吐由约 128 提升至约 250 单/秒（该档位数字，非长期稳定容量声明）。
- **正确性场景**：售罄（库存 1,000 / 提交 5,000 → 确认 1,000、售罄 4,000）、重复下单、限购（限购 20、提交 200 → 确认 20）均通过库存与订单核对。
- **故障场景**：停 RabbitMQ 后恢复，已受理订单最终确认 1,001 单；应用强制重启场景最终确认 500 单。未覆盖 Redis 数据丢失、主从切换、网络分区，不宣称「任何故障零丢单」。
- 入口峰值参考（`PERFORMANCE_NUMBERS.md`）：200 VUS 时约 1,442 req/s、p99 312ms、成功率 100%；1000 VUS 时约 1,451 req/s、p99 2,041ms、成功率 97.0%。

> TODO（发布前实测）：在当前机器按 `tests/load` 脚本复跑一轮阶梯 + 持续压测，确认上述数字仍可复现，并把机器配置、脚本路径、原始报告链接补到本节；复跑前不要在简历中引用未复现的数字。

## 快速开始

```bash
cp .env.example .env   # 逐项替换为随机强密钥：openssl rand -hex 32
docker compose up -d --build
# 前端 http://localhost ，后端健康检查 /healthz
```

中间件端口仅绑定宿主机本机（MySQL 127.0.0.1:3307、Redis 6379、RabbitMQ 5672/15672），跨主机访问请走 SSH 隧道或编排网络。演示数据种子命令在 `backend/cmd/seed_*`。

> TODO：补一条最小演示路径（种子账号、如何触发一次限时开售），让评审 5 分钟内跑通抢票链路；本次整理未实际启动，命令需本人验证后定稿。

## 测试

- 单元与集成测试：`backend/service/*_test.go`（订单、选座、退款恢复、购票限额、Outbox 批量、库存预扣/回收等集成测试，`backend/` 下共 57 个 `*_test.go`）。
- 压测：`tests/load`（k6 脚本与结果）、`docs/load-testing-interview.md`（方法、瓶颈定位与结论边界）。

## 已知限制

- 入口令牌桶为单实例计算，多实例时总受理额度随实例数放大，需集群限流改造。
- Redis 库存/去重数据整体丢失时需暂停售卖，依据数据库与未完成任务核查重建（无自动重建）。
- 支付为沙箱网关，非真实支付渠道；压测为单机容器环境，非生产容量证明。

## 面试可讲点

1. 为什么受理与确认分离：HTTP 成功只代表订单+Outbox 落库，如何分别度量两种吞吐与积压消化。
2. 超卖防线分层：Redis Lua 预扣、库存分桶降行锁、Consumer 事务最终扣减、售罄场景验证。
3. Outbox 批量确认更新的优化与瓶颈转移：发布侧 128/s → 跟上 300/s 后积压转到消费侧，如何用指标定位而非猜。
4. 支付/关单/退款/归还的锁顺序与幂等 token 设计，恢复标记订单与正常下单同主键的竞争处理。
5. 压测方法论：固定到达率 vs 固定 VU、dropped_iterations 与服务端 429 的区别、拒绝响应不能计入成功吞吐。
