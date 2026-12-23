# 使用现代 MCP 协议并分离三种状态

## 状态

已接受

## 背景

最新公开规范为 `2026-07-28`：现代协议通过每请求元数据声明版本，并提供 `server/discover`；旧客户端仍可能使用 `2025-11-25` 的 `initialize` 握手。Tasks 在该修订中是需要双方显式协商的 Beta 扩展，并非所有客户端都支持。OpenBayes Job、业务 Transaction 和 MCP Task 的完成语义不同，共用一个状态字段会误报训练成功或事务提交。

## 决策

以 `2026-07-28` 为主协议，使用官方 Python SDK v2，并提供 `2025-11-25` legacy 兼容；实现时锁定经过协议测试的 SDK 版本。现代客户端使用 `server/discover` 和每请求 capability negotiation，legacy 客户端使用初始化握手。

三层状态保持独立：

| 层级 | 状态语义 |
| --- | --- |
| MCP Task | 一次长调用的 `working`、`input_required`、`completed`、`failed`、`cancelled` 等协议状态 |
| Transaction | 用例编排的提交、失败、中断、未知结果与补偿需求 |
| OpenBayes Job | `QUEUED`、`CREATED`、`RUNNING`、`SUCCEEDED`、`CANCELLING`、`CANCELLED`、`FAILED` 等远端生命周期 |

支持 Tasks 扩展的客户端在长调用中取得持久化 task handle；不支持时返回包含 `transaction_id` 的结构化受理结果，由 `transaction_get` 轮询，不无限阻塞连接。MCP Task 的 TTL 只管理协议句柄，不删除业务 Transaction。

`job_run_task` 的完成判据是 Job 创建结果已核验且 Job ID 已持久化，不是训练成功；`job_request_stop` 的完成判据是停止请求被接受，不是已经终态。等待 Job 终态由 `job_wait_terminal` 明确表达，日志跟踪由 `job_logs_follow` 表达。

所有工具使用版本化结构化输出，至少区分事务标识、业务状态、远端对象状态、稳定错误码和允许的下一步。原始 CLI 文本只作诊断证据。

## 后果

旧客户端仍可使用核心业务，但只有协商成功的客户端获得 Tasks 体验。调用方必须分别判断“请求完成”“事务提交”和“Job 成功”，不能只看 MCP 调用是否成功。
