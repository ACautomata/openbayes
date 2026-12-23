# 分离 MCP、隧道与 OpenBayes 三种身份凭证

## 状态

已接受

## 背景

调用者访问 MCP server、插件连接隧道、server 访问 OpenBayes 是三个不同信任关系，不能互相透传 token。`openbayes-cli 0.28.6` 的 `login --web` 使用一次性授权码与 PKCE，但仍要求用户从网页复制授权码；`0.28.2` 没有该能力。密码、授权码和 token 都不能进入 agent 上下文或 MCP form elicitation。

## 决策

MCP server 至少提供一种调用方鉴权：生产环境作为 OAuth 2.1/OIDC resource server，校验 issuer、audience、有效期与 scopes；小型私有部署可使用按客户端签发、服务端仅存哈希的预共享 Bearer token。非 loopback 监听禁止匿名访问。 scopes 区分工作流读写、登录、执行和代理控制，网络代理权限不随写权限自动获得。

插件隧道使用独立的短期、可撤销凭证，绑定用户、设备和会话。插件通过本地浏览器完成一次性设备配对；同一 Transaction 只能使用发起身份授权的隧道，不能借用其他用户的连接。

OpenBayes 登录采用以下流程：

1. `auth_login` 创建 Login Session，server 保存 PKCE verifier 与一次性状态。
2. 通过 MCP URL mode elicitation 让本地客户端在用户同意后打开浏览器；插件的显式打开能力作为兼容后备。
3. 浏览器访问 server 的短期登录页，再进入 OpenBayes 授权页；用户在本地完成授权。
4. 用户把一次性授权码粘贴到浏览器安全页面，由页面经 HTTPS 直接提交 server，不经过 MCP 消息或 LLM。
5. server 用 verifier 换取 OpenBayes token，通过只读身份查询验证 endpoint 与 username，再保存到 per-user 受限凭证存储。
6. MCP 只返回 `authenticated`、`awaiting_user`、`expired` 或失败结果，不返回授权码或 token。

旧服务端不支持授权码交换时，可以在同一浏览器安全页面输入密码或既有 token，由 server 的认证 adapter 验证；是否可用取决于目标服务端能力，绝不伪装成 PKCE 登录。凭证输入仍不经过 agent。

业务用例在副作用前发现未认证时返回登录要求，不自动弹窗；运行中失效则安全暂停。`auth_forget_local` 只移除 server 保存的凭证，不宣称撤销远端 PAT。

## 后果

本地浏览器体验与远端 MCP Host 控制面执行可以共存，秘密不进入模型上下文。系统需要维护登录会话、用户绑定和安全凭证存储；对无 Web 授权能力的旧服务端，登录能力必须如实降级。
