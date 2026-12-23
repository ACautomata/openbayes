# OpenBayes Agent Automation

本上下文负责让 agent 以明确、可恢复的事务操作 OpenBayes。它区分编排事务、协议调用与远端资源的真实结果，也区分服务端执行和用户设备提供的网络位置。

## Orchestration

**Use Case**:
一个具有完整业务目标和明确完成判据的操作，例如发布数据集版本或启动容器任务。一个用例可以编排多个原子动作，但不因此拆成多个独立事务。
_Avoid_: CLI wrapper、工具函数、原子命令

**Transaction**:
一个用例的一次持久化执行及其状态边界；它保证执行记录的一致性、可恢复性和可核对的副作用，不承诺远端系统参与分布式 ACID 事务。读取用例形成无副作用的读事务，写用例形成可恢复事务。
_Avoid_: 数据库事务、远端回滚、exactly-once

**Operation**:
事务内部一个具有明确前后置条件的原子动作；一个事务可以包含多个 Operation，且每个动作的完成事实都被单独保留。
_Avoid_: 用例、事务

**Deterministic Workflow**:
由固定输入、明确状态转换和完成判据决定的业务流程；它消除隐式选择与任意重放，但不保证外部环境对相同输入永远返回相同结果。
_Avoid_: 固定随机种子、远端结果不变、提示词约束

**Execution Plan**:
事务执行前冻结的目标、输入、动作顺序、外部依赖和完成判据；关键外部状态变化会使计划失效，而不是在执行中隐式改变计划。
_Avoid_: 命令行、提示词、临时脚本

**Reconciliation**:
当远端动作的结果未知时，通过查询远端事实来判定它已经发生、没有发生或仍无法确定的过程。
_Avoid_: 重试、重放、回滚

**Compensation**:
为抵消已确认的远端副作用而单独执行的显式业务动作；它留下新的业务事实，不等同于撤销已经发生的历史。
_Avoid_: 回滚、自动清理

**MCP Task**:
一次长时 MCP 调用的可轮询句柄及其协议状态；它不是业务 Transaction，也不是 OpenBayes Job。
_Avoid_: 训练任务、事务、后台线程

## OpenBayes

**Party**:
拥有或操作 OpenBayes 资源的个人或组织主体；一次执行必须明确绑定其中一个，不能依赖进程中的隐式切换。
_Avoid_: 用户、当前组织、账号

**Project**:
一组相关 Job 所属的容器或高性能计算项目，而不是一次运行；项目通过机器学习或高性能计算通道区分。
_Avoid_: 容器、任务、工作目录

**Project Binding**:
一个 Server Workspace 与一个既有 Project 的明确关联；它不代表“最近运行的 Job”，也不提供隐式目标。
_Avoid_: 当前目录、最近任务、全局绑定

**Job**:
OpenBayes 中一次具体的容器或高性能计算执行实例，具有独立标识、模式和生命周期。创建受理、正在运行与成功终态是不同事实。
_Avoid_: Transaction、MCP Task、Project

**Hyperparameter Tuning**:
以调参配置创建的一类 Job；它的创建与等待最终结果是不同业务目标。
_Avoid_: 普通 task、训练成功、同步命令

**Dataset**:
可版本化并供 Job 绑定的数据对象；模型或检查点内容可以作为其类别或内容存在，但当前 CLI 不因此形成独立命令域。
_Avoid_: DatasetVersion、挂载点、本地目录

**DatasetVersion**:
Dataset 的一个不可混淆的版本对象，具有版本对象标识与数值版本序号；上传完成与版本可绑定使用是不同事实。
_Avoid_: Dataset、文件目录、上传批次

**Data Binding**:
把一个 DatasetVersion 或 Job 输出以指定挂载路径和读写权限提供给 Job 的关系；绑定配置不是文件复制行为。
_Avoid_: Dataset、持久卷、软链接

**Runtime**:
Job 可使用的容器或计算运行环境，由框架与版本共同标识。
_Avoid_: Resource、容器实例、本地 Python 环境

**Compute Resource**:
Job 可申请的算力规格及其配额和并发约束。
_Avoid_: MCP Resource、Runtime、资源余量承诺

**Job Artifact**:
Job 产生并可被下载或显式取回的输出内容；下载请求受理、服务端保存和用户设备收到副本是不同事实。
_Avoid_: Job、日志流、临时压缩包

## Execution And Access

**Execution Context**:
一次控制面执行明确绑定的 OpenBayes endpoint、Party、身份和 MCP Host 上的 Server Workspace；不允许用隐式的当前环境、当前组织或最近任务替换它。
_Avoid_: 当前环境、默认组织、最近任务

**MCP Host**:
运行 MCP server、事务记录、控制面 adapter 和 Server Workspace 的服务器；它是 OpenBayes 的外部调用方，不是 OpenBayes 训练服务器。
_Avoid_: 训练服务器、Training Runtime、Client Device

**Server Workspace**:
MCP Host 为一个事务分配的隔离工作范围，用于控制面输入 staging 与产物暂存；它只包含明确提供的输入，既不是用户设备目录，也不是训练 Job 内的文件系统。
_Avoid_: 当前目录、用户工作区、共享 HOME、训练工作目录

**Training Runtime**:
OpenBayes 为 Job 分配并执行训练或工作负载的计算环境；其生命周期和文件系统由 OpenBayes 管理，与 MCP Host 分离。
_Avoid_: MCP Host、MCP server、Runtime 镜像

**Client Device**:
运行 Claude Code 插件、本地浏览器和网络 sidecar 的用户设备；它提供经授权的本地网络位置，但不是控制面用例的执行位置。
_Avoid_: MCP Host、Training Runtime、本地执行器

**Source Snapshot**:
为一次执行明确提供并冻结内容的源码集合；它与用户设备上随后发生的变化无关。
_Avoid_: 当前目录、最新分支、隐式全目录上传

**Login Session**:
由 agent 发起、由用户在本地浏览器完成的 OpenBayes 外部授权过程；它只产生经验证的登录结果，与调用者访问 MCP 服务本身的鉴权相互独立。
_Avoid_: MCP authorization、token 传递、agent 登录

**Network Route Grant**:
允许一个事务经用户设备的网络访问指定目标的临时授权；它不是对用户整个内网的通用访问许可。
_Avoid_: 网络代理、VPN、任意内网访问

**Client Network Tunnel**:
由用户设备主动建立、供服务端执行环境访问已授权网络目标的加密通道；它只承载被授权的流量，不提供任意命令执行能力。
_Avoid_: Client-side Executor、远程 shell、开放代理
