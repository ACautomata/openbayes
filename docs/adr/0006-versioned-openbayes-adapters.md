# 选择性复制并重新连接上游 CLI 底层组件

## 状态

已接受

## 背景

PyPI 当前为 `openbayes-cli 0.28.6`，既有私有部署要求 `0.28.2`。对两个 wheel 的静态源码核验表明：没有 JSON 输出、dry-run、幂等键或稳定业务错误码；共享配置和目录状态会串上下文；部分失败仍退出 0。`0.28.2` 的源码上传不遵守 `.openbayesignore`，`0.28.3` 起任务查询新增旧服务端可能不支持的字段，`0.28.5` 才引入 Web 登录，`0.28.6` 删除密码登录。HPC 路径还残留机器学习标签过滤。

上游 GraphQL client、Pydantic model 和存储传输代码已经封装了部署相关字段、上传、续传和下载细节。另写一套平行协议实现会制造长期漂移；但直接 import Typer 命令或 user-case 层又会引入全局配置、交互、`sys.exit` 和事件循环副作用。

## 决策

采用**选择性 vendoring 与重新连接**：把每个受支持版本所需的上游底层组件复制到外层 OpenBayes adapter，并围绕我们的 Execution Context、事务边界和隧道出口重新组装。不是另写一套平行 GraphQL/S3 协议实现，也不是把人类 CLI 层复制进 MCP。

- 优先复用 `bayes.client` 中的 GraphQL 文档、请求变量构造和 Pydantic model，以及 MinIO/S3 分片、断点续传、下载和必要的忽略规则组件。
- 按 `0.28.2` 与 `0.28.6` 保留独立的上游来源清单、wheel 哈希、版本标识和本地修改说明；同一 profile 的复制组件作为一个兼容单元管理，避免跨版本混搭。
- 不复制 Typer/Click 命令入口、人类文本展示、prompt、浏览器调用、spinner 和全局环境切换。必要的上游 user-case 逻辑只能以原子 Operation 形式选择性移植，不能成为我们的业务用例或事务边界。
- 在 vendored 边界移除 `sys.exit` 和进程级副作用，统一转换为我们的结构化错误；显式注入 endpoint、Party、凭证、超时、取消、网络出口和存储位置。
- 上游同步 GraphQL client 通过隔离执行上下文接入异步 MCP server，不在 MCP 事件循环内直接驱动其同步 async-transport 包装；每事务隔离 HOME 与 Server Workspace。
- 内层领域 model 不继承上游 Pydantic model；外层 adapter 负责映射。Transaction、Execution Plan、授权和状态机始终由我们的内层模型拥有。
- 人类 CLI 文本与退出码只作诊断证据。写后核验使用复制的结构化查询组件，MCP 输出使用我们的稳定错误码和版本化 Schema。
- `0.28.2` 的不安全整目录上传不能直接复用。保留其安全存储传输原语，但源码清单生成、强制过滤和 staging 由我们的安全边界负责。
- 所有 Job 目标显式传 ID；禁止无界 `-f`、隐式最近任务和交互式覆盖。DatasetVersion 对象 ID 与数值版本分别建模。
- HPC 只有在目标部署通过结构化契约验证后才开放写用例；不沿用上游错误标签。每个 profile 的能力差异显式报告，不静默降级。
- 复制前取得并保存上游完整许可文本与再分发条件，保留必要版权和许可声明。wheel 仅标注 `OpenBayes Public Source License` 而未附完整许可文件，不能据此假定任意复制和修改已获授权；许可未解决前不得提交 vendored 源码。

## 后果

减少了协议字段与复杂存储逻辑的重复实现，并能让每个私有 profile 固定到经过验证的上游行为。代价是我们承担 vendored 代码的安全维护、版本升级、差异审计和许可合规责任；上游修复不能靠普通依赖升级自动获得。

真实私有网关 schema 尚未在线验证。契约测试必须分别覆盖两个版本的复制组件与我们做出的修改，真实部署写能力仍需经授权的 smoke test。
