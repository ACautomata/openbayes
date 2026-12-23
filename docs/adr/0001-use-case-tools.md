# 每个用例独立暴露为一个 MCP 工具

## 状态

已接受

## 背景

需要同时满足“一个用例对应一个事务”和“MCP 直接为 agent 提供工具”。曾考虑过通用 `workflow.plan/execute` 入口，以及额外的 `openbayes-agent` CLI，但这会隐藏业务用例，或制造第二套外部接口。原始 `bayes` 的 41 个子命令也不等于 41 个业务用例：部分业务目标需要多个原子操作，部分原始命令只是同一用例的不同呈现方式。

## 决策

采用 **一个用例 = 一个事务边界 = 一个独立 MCP tool**。不实现额外的自研 CLI，也不使用通用业务分派工具替代具名用例工具。一个用例仍可编排多个原始 CLI、GraphQL 或对象存储操作；内部步骤不单独暴露为工具。

首版用例目录如下：

| 业务模块 | MCP tools |
| --- | --- |
| 身份与上下文 | `auth_login`、`auth_forget_local`、`context_get`、`party_list` |
| 项目 | `project_list`、`project_bind_existing`、`project_create_and_bind` |
| 资源与绑定 | `compute_resource_list`、`runtime_list`、`data_binding_list` |
| Job 写入 | `job_run_task`、`job_start_workspace`、`job_start_hypertuning`、`job_restart_workspace`、`job_request_stop` |
| Job 观测 | `job_get`、`job_list`、`job_wait_terminal`、`job_logs_read`、`job_logs_follow`、`job_connection_get` |
| 数据集 | `dataset_create`、`dataset_create_empty_version`、`dataset_publish_version`、`dataset_list`、`dataset_versions_list` |
| 产物与控制台 | `artifact_download`、`artifact_export`、`console_open` |
| SSH 公钥 | `ssh_key_upload_existing`、`ssh_key_create_and_upload` |
| 事务管理 | `transaction_get`、`transaction_resume`、`transaction_reconcile` |

`dataset_publish_version` 可以在一个事务中完成版本定位或创建、上传和验收；`job_run_task` 可以完成源码准备、创建请求、Job ID 持久化和创建核验。读取用例形成无副作用的读事务，不伪造远端写入。

MCP adapter 只负责协议、Schema 和错误映射。内层按 `identity`、`project`、`job`、`dataset`、`artifact`、`ssh`、`transaction` 等业务模块组织，每个模块拥有自己的 model、use case 与 repository interface；MCP、OpenBayes、持久化和隧道实现属于外层 adapter，依赖只能向内。

Resources 只提供版本化用例目录、脱敏事务快照和只读业务视图；Prompts 只提供固定 playbook，均不构成第二条写入通道。

## 后果

Agent 能直接发现业务能力和独立输入输出 Schema，同时不需要理解底层命令拼接。工具数量较多，但每个工具保持单一完成判据。新增用例需要同时定义领域规则、事务语义和 MCP Schema，不能只注册一个转发函数。
