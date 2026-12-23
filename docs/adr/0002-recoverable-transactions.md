# 用持久化 Saga 和显式对账实现事务性

## 状态

已接受

## 背景

OpenBayes 的创建 Job、上传源码和停止容器不能参与本地数据库的 ACID 事务。上游没有幂等键：写请求可能已经生效但响应丢失，盲目重试会重复创建计费资源。部分命令还会在业务失败后退出 0，或在次要操作失败时已经创建主要资源。

## 决策

Transaction 采用持久化 Saga，而非宣称分布式 ACID 或远端 exactly-once：

- 写事务至少区分 `planning`、`awaiting_confirmation`、`executing`、`interrupted`、`outcome_unknown`、`committed`、`failed`、`compensation_required`。
- 每个 Operation 在执行前持久化意图，在取得结果后持久化事实；事务与 Operation 记录先提交，再向调用方暴露可恢复标识。
- 调用方提供的 `request_id` 与 MCP identity 组成唯一请求身份，并永久绑定首次请求的用例和规范化输入摘要。同身份同输入返回原事务，同身份不同输入返回冲突。
- `transaction_resume` 只从已确认的 Operation 之后继续，不能修改业务输入。
- 写请求发出后结果不明时进入 `outcome_unknown`，只允许 `transaction_reconcile`。对账找到唯一可信对象后绑定其 ID；零个或多个候选都不能被猜成确定成功。
- 隧道、进程或连接中断时停止发起新 Operation。已确认完成的副作用不删除，未确认部分先对账。
- 补偿必须是独立且明确授权的业务用例，例如调用 `job_request_stop`；不设置通用的隐式回滚，不篡改原事务历史。

仅承诺本地记录原子性、可恢复性和防止可避免的重复执行。无法被远端事实唯一证明时，结果保持未知。

## 后果

系统能安全处理超时、崩溃和部分完成，但需要长期保存事务、Operation 与外部对象关联。恢复与对账成为一等功能，测试必须覆盖“响应丢失但远端已生效”和“多个候选对象”等情况。
