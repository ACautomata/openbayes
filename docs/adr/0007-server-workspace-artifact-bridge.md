# MCP Host 工作区与显式文件桥接

## 状态

已接受

## 背景

所有控制面 CLI 在 MCP Host 执行后，当前目录指 MCP Host 的 Server Workspace，而不是用户设备上的 Claude Code 项目，也不是 OpenBayes Training Runtime 内的目录。MCP Host 只负责向 OpenBayes 提供输入、创建和观测 Job；训练代码由 OpenBayes 在 Job 的 Training Runtime 中运行。若继续把用户当前目录当作隐式上传集，会上传错误内容；若开放任意路径，则形成文件越权。大文件与产物也不能通过 MCP 文本消息可靠传输。

## 决策

每个事务在 MCP Host 使用独立 Server Workspace、隔离 HOME 和受限本地状态，输入只能来自明确的 Source Snapshot；这些目录不属于 Training Runtime：

- Git 来源固定到 commit；插件上传来源固定文件清单与内容摘要。执行不追随分支或用户目录的后续变化。
- 插件只上传用户明确选择的文件，不自动复制整个 Claude Code 工作目录，也不接受任意绝对路径。
- 大文件先进入 MCP Host 的受限 staging，再由 MCP Host 执行 OpenBayes 控制面上传；staging 与事务绑定并校验内容摘要。
- 上传前执行强制忽略与秘密文件检查，不能依赖上游版本是否实现 `.openbayesignore`。
- Job 产物先下载到 MCP Host staging，默认保留归档；未经检查不自动解压或执行。
- `artifact_export` 只有在用户明确请求时把已校验产物取回用户设备，目标为新位置，不隐式覆盖。
- 事务记录只保存必要的清单、摘要和位置引用；凭证、预签名 URL 和文件正文不进入事务快照或 MCP 输出。

## 后果

执行内容可审计、可重放核验，且不会因部署位置改变而误传文件。代价是大文件需要经过插件到 MCP Host、MCP Host 到 OpenBayes 的两段控制面传输，并需要 staging 配额、清理策略和断线续传。
