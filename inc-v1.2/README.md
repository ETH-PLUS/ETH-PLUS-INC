<img src="assets/eth-plus.png" alt="高通量以太网联盟 ETH+ Consortium" width="280">

# 高通量以太网协议 v1.2　在网计算

**ETH+ In-Network Collective（INC）**　2026年10月18日

在网计算让交换机在转发报文的同时完成数据规约或复制。以 AllReduce 为例，主机沿聚合树上送数据，交换机逐级规约，根节点再将结果沿树分发给各成员。三册分别规定报文如何处理、通信组如何建立，以及配置如何在交换机上生效。

## 分册导航

| 分册 | 主要对象 | 关键内容 |
| --- | --- | --- |
| [第 1 册　概况和数据平面](docs/01-data-plane.md) | 主机通信库 `CommLib`、在网计算引擎 `IncEngine` | [编程接口](docs/01-data-plane.md#23-用户编程接口)、[报文格式](docs/01-data-plane.md#31-报文格式)、[查询表](docs/01-data-plane.md#32-交换机查询表)、[模式对比](docs/01-data-plane.md#9-正确性与模式分析) |
| [第 2 册　控制平面（集群）](docs/02-cluster-control.md) | 集群控制器 `IncManager` | [状态模型](docs/02-cluster-control.md#23-incmanager-的状态)、[OpenINC 协议](docs/02-cluster-control.md#31-openinc-协议)、[放置策略](docs/02-cluster-control.md#5-用户策略子系统参考设计)、[RPC 定义](docs/02-cluster-control.md#712-rpc-接口定义) |
| [第 3 册　控制平面（交换机）](docs/03-switch-control.md) | 交换机代理 `IncAgent` | [本机数据库](docs/03-switch-control.md#22-系统状态)、[OpenINC 客户端](docs/03-switch-control.md#3-openinc-客户端)、[IncOrch 编排](docs/03-switch-control.md#4-incorch-模块)、[AsicSync 执行](docs/03-switch-control.md#5-asicsync-模块) |

## 图表速查

| 分册 | 图号与主题 |
| --- | --- |
| [第 1 册 · 数据平面](docs/01-data-plane.md#插图索引) | 图 1–5 体系结构、端点与报文，图 6–11 三种模式及传输效率 |
| [第 2 册 · 集群](docs/02-cluster-control.md#插图索引) | 图 1–2 控制信道与子系统，图 3–5 初始化、建组与销毁 |
| [第 3 册 · 交换机](docs/03-switch-control.md#插图索引) | 图 1–3 模块与启动，图 4–6 规则安装、删除和读回 |

各图均可打开独立 SVG 放大查看。每幅分册插图下都附有原生 Mermaid 图和等宽原图，便于编辑和核对。图中合并的角色表示同类参与方，交互以对应条款为准。宽表按同一行键分组，字段名和代码可直接复制。

## 通信组如何建立

下图展示一次成功建组的主要交互。应用在带外分发 GID。每个成员自行上报本地端点，控制器收到全部成员的请求后才分配资源。

```mermaid
sequenceDiagram
    participant H as 主机 CommLib
    participant C as 控制器 IncManager
    participant S as 交换机 IncAgent
    H->>C: CommunicatorCreate
    C-->>H: 返回 GID
    Note over H: 每个成员在本地创建 QP
    H->>C: CommunicatorJoin（GID 和本地端点）
    Note over C: 收齐 Join，确定聚合树并分配资源
    C->>S: ApplyRules（按节点和类别下发）
    S-->>C: RuleBatchAck
    C->>H: ApplyHostConfig
    H-->>C: HostConfigAck
    Note over C: 两侧均确认后将通信组置为 ACTIVE
    C-->>H: 向各成员返回 Join 成功
```

[放大查看建组时序图](assets/figures/inc-0-00.svg)

部分配置失败时的处理见[集群侧建组流程](docs/02-cluster-control.md#25-工作流程运行时通信组创建)与[交换机侧批内回滚](docs/03-switch-control.md#43-顺序校验与回滚)。单条规则批次的成功回执只确认该批次。

## 从建组到回收

| 阶段 | 主机与数据平面 | 集群控制平面 | 交换机控制平面 |
| --- | --- | --- | --- |
| 初始化 | [组件启动](docs/01-data-plane.md#41-系统初始化) | [能力上报与拓扑发现](docs/02-cluster-control.md#24-工作流程系统初始化) | [本机启动](docs/03-switch-control.md#231-交换机初始化)、[系统接入](docs/03-switch-control.md#232-系统初始化) |
| 创建通信组 | [创建并上报本地 QP](docs/01-data-plane.md#42-通信组初始化与销毁) | [Create、Join 与资源分配](docs/02-cluster-control.md#25-工作流程运行时通信组创建) | [安装规则并应答](docs/03-switch-control.md#233-通信组初始化) |
| 建立数据路径 | [网卡行为与窗口流控](docs/01-data-plane.md#44-协议栈与网卡行为) | [交换机规则](docs/02-cluster-control.md#334-交换机规则下发)、[主机配置](docs/02-cluster-control.md#335-主机配置) | [规则拆解](docs/03-switch-control.md#42-crt_switchcfg-的拆解从-rulebatch-到-asic_db-小表)、[配置写入](docs/03-switch-control.md#52-安装删除与读回) |
| 处理异常 | [回退与系统容错](docs/01-data-plane.md#10-回退与系统容错) | [配置核对](docs/02-cluster-control.md#61-配置与状态一致性检查)、[故障转移](docs/02-cluster-control.md#62-故障检测和转移) | [配置读回](docs/03-switch-control.md#235-一致性检查)、[校验与回滚](docs/03-switch-control.md#43-顺序校验与回滚) |
| 销毁通信组 | [关闭通信组](docs/01-data-plane.md#42-通信组初始化与销毁) | [回收资源并释放 GID](docs/02-cluster-control.md#26-工作流程运行时通信组销毁) | [逆序删除配置](docs/03-switch-control.md#234-通信组销毁) |

## AllReduce 的三种处理方式

| 模式 | 交换机的处理方式 | 工作流程 | 参数 |
| --- | --- | --- | --- |
| [Mode-I 连接终结](docs/01-data-plane.md#5-交换机连接终结模式mode-i) | 逐跳终结 RoCE 连接，按消息聚合与复制 | [消息级处理](docs/01-data-plane.md#53-allreduce-原语调用过程消息粒度) | [窗口与缓冲](docs/01-data-plane.md#55-参数设置) |
| [Mode-II 连接转换](docs/01-data-plane.md#6-交换机连接转换模式mode-ii) | 按报文聚合与转发，端侧承担重传 | [聚合、广播与 ACK 反射](docs/01-data-plane.md#63-allreduce-工作流程) | [端到端窗口](docs/01-data-plane.md#68-参数设置) |
| [Mode-III 连接增强](docs/01-data-plane.md#7-交换机连接增强模式mode-iii) | 在每跳管道上维护确认、重传与缓冲回收状态 | [逐跳可靠传输](docs/01-data-plane.md#74-allreduce-工作流程) | [单跳窗口](docs/01-data-plane.md#79-参数设置) |

## 版本与实现边界

- 文档版本为 **v1.2**。OpenINC 公共头 `version` 字段的线编码为 **`0x0024`**，详见[第 2 册第 7.1.1 节](docs/02-cluster-control.md#711-消息公共头)。
- 节点调用 `IncManagerService.Hello` 建立会话。主机在入组前创建本地 QP 并上报，详见[节点建连](docs/02-cluster-control.md#331-交换机--主机建连)和[主机配置](docs/02-cluster-control.md#335-主机配置)。
- 第 1 册[第 6.6 节](docs/01-data-plane.md#66-算法规范性伪代码)和[第 7.8 节](docs/01-data-plane.md#78-算法规范性伪代码)给出规范性伪代码。第 2、3 册中的系统实现方法供参考，消息结构示例用于说明字段与接口关系。

Copyright © 2026 ETH+ Consortium. All rights reserved.
