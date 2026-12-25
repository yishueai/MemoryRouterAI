# From an original record to an agent response

[English home](../README.md) · [中文](#中文) · [中文首页](../README.zh-CN.md)

![Context workflow](../assets/architecture-en.png)

This conceptual diagram follows the [enterprise demo](https://www.youtube.com/watch?v=rewpWK3oc64&t=21s). It describes information flow, not a deployment topology.

1. **Collect.** Add source documents, images or conversations to a project space.
2. **Compress.** [Yishu M1](https://memoryrouterai.com/#m1) helps organize and retrieve information. The four levels in the demo are the original record, individual entries, concepts and summaries.
3. **Assemble.** Choose context relevant to the task and its token budget. A checkout summary may list payment options while the decision record explains why the team deferred one.
4. **Share.** Authorized MCP clients can read the selected context. For a tool without MCP support, copy a context package and check its contents before sharing.
5. **Trace.** If a summary is incomplete, follow the reference to the original. Check the constraint before proposing a correction.

## Access

| Mode | When to use it |
| --- | --- |
| Read only | Look up an approved decision without changing it. |
| Write with confirmation | Review an agent’s proposed revision before accepting it. |
| Direct write | Let a trusted workflow write to a designated space without individual review. |

Review the calling client, space and operation in the activity log. Disconnect a client when its task is complete. Revocation does not erase copies already exported.

## 中文

![上下文处理流程](../assets/architecture-zh.png)

本图根据[企业版演示](https://www.youtube.com/watch?v=rewpWK3oc64&t=21s)整理，描述信息流转过程。实际部署方式以具体环境为准。

1. **接入。** 将文档、图像或对话记录放入对应的项目空间。
2. **压缩。** [Yishu M1](https://memoryrouterai.com/#m1) 协助整理、压缩与检索。演示展示了原文、条目、概念和摘要四个层次。
3. **编排。** 根据任务与可用的 token 预算选择上下文。支付方式可以看摘要，暂缓接入的原因则要查决策原文。
4. **分发。** 经授权的 MCP 客户端可以读取选定的上下文。其他工具可使用手动复制的上下文包，发送前先核对内容。
5. **溯源。** 摘要缺少关键条件时，沿引用回到原文，核实后再提出修订。

### 访问权限

| 模式 | 适用场景 |
| --- | --- |
| 只读 | 查询已确认的决定，保持记录原样。 |
| 写入需确认 | 智能体提出修改，由人核对后生效。 |
| 直接写入 | 允许可信工作流程在指定空间写入，无需逐条确认。 |

通过审计记录检查调用方、空间和操作。任务结束后可断开连接。已导出的副本需要单独管理。
