# 控制面执行留在 MCP Host，插件只提供本地网络与浏览器能力

## 状态

已接受

## 背景

OpenBayes 可能位于仅用户设备可访问的内网，但已明确要求所有 OpenBayes 控制面 CLI 与业务编排都在 MCP server 所在的 MCP Host 上。MCP Host 只是 OpenBayes 的外部调用方，不是 OpenBayes 训练服务器；训练代码由 OpenBayes Job 在其 Training Runtime 中运行。曾考虑在用户设备执行 CLI 的 Client-side Executor；该方案与新的约束冲突。标准 MCP 也没有把服务端任意网络请求交给客户端操作系统执行的核心能力。

## 决策

Claude Code 插件在 Client Device 部署本地 sidecar，由 sidecar 向 MCP Host 的独立 gateway 主动建立经过鉴权的持久加密隧道。MCP 业务消息仍走标准 MCP；隧道是插件旁路控制面，不把代理流量伪装成 tool calls，也不要求通用 MCP host 实现私有扩展。

- MCP Host 上的 GraphQL、普通 HTTP、S3/MinIO、下载和日志 WebSocket 流量必须通过统一出口进入隧道，覆盖事务运行中动态获得的存储地址。
- 隧道支持多路复用、流序号、半关闭、背压、取消与心跳；大文件和日志流不进入 LLM 上下文。
- 内网模式下禁止 MCP Host 直连 fallback。插件缺失、版本不兼容、未授权或断线分别返回稳定错误。
- HTTPS 目标采用端到端 TLS 的 CONNECT 方式，代理解密不被默认启用。
- 携带凭证的明文 HTTP 默认拒绝。私有部署确需使用时必须显式开启例外；外层隧道加密不改变最后一跳 HTTP 可被链路和端点观察的事实。
- Network Route Grant 按 MCP identity、事务、目标和用途授权。agent 可以申请但不能批准；默认只允许已配置 OpenBayes endpoint。
- 动态对象存储地址只能来自受信控制面响应，并匹配明确的授权规则。重定向和 DNS 结果都重新校验；禁止任意端口、入站监听、云 metadata 和未授权的内网目标。
- 审计只记录目标、事务、字节数和结果，不记录 Authorization、Cookie、授权码或正文。

插件 sidecar 不接收任意 shell，不开放通用 TCP 隧道。浏览器打开由本地客户端完成，MCP Host 不尝试操作用户桌面。

## 后果

保留了 MCP Host 统一控制面执行和事务状态，同时支持 Client Device 的网络位置；Job 的实际训练执行仍发生在 OpenBayes Training Runtime。代价是必须部署插件、维护长连接和处理断线恢复；动态存储路由与私有 HTTP 是显式安全边界，不能当作普通代理配置忽略。
