[![易术科技 · 记忆路由 · 给智能一份记忆](assets/banner-zh.png)](https://memoryrouterai.com/)

[English](README.md) · **简体中文**　 |　 [申请试用](https://memoryrouterai.com/#join) · [通过 MCP 接入](https://memoryrouterai.com/#connect) · [了解 Yishu M1](https://memoryrouterai.com/#m1)

# 记忆路由 MemoryRouterAI 企业版

线上书店一期为什么没接信用卡？结算页规范写了支持哪些支付方式，当初的项目讨论里才有做这个决定的原因。

**记忆路由**让团队在不同 AI 工具中复用这些项目记录。你可以指定智能体能读取哪些资料，沿着回答里的出处回到原文，也可以在修改写入团队记忆前逐条确认。

[![在 YouTube 观看记忆路由企业版演示，78 秒，中英双语字幕](assets/demo-overview.png)](https://www.youtube.com/watch?v=rewpWK3oc64)

[00:21 上下文处理](https://www.youtube.com/watch?v=rewpWK3oc64&t=21s) · [00:35 人工确认修订](https://www.youtube.com/watch?v=rewpWK3oc64&t=35s) · [00:49 权限与审计](https://www.youtube.com/watch?v=rewpWK3oc64&t=49s) · [00:55 团队场景](https://www.youtube.com/watch?v=rewpWK3oc64&t=55s)

## 用两款 AI 工具验证项目记忆

1. **准备测试空间。** 添加[线上书店示例记录](docs/introduction.md#中文)，里面写明了一期的支付方式和暂缓接入信用卡的原因。
2. **连接两款工具。** 按照[模型上下文协议（MCP）接入说明](https://memoryrouterai.com/#connect)完成授权，两款工具都只读这个测试空间。
3. **在新对话中分别提问。** “为什么一期暂不接入信用卡？请引用当时的决策记录。” 检查两款工具能否找到三周审核期和对应原文。
4. **验证一次修订。** 将一款工具的权限改为写入需确认，让它补充部分退款需求。对比人工确认前后，另一款工具能读到的内容。

[查看完整验证步骤 →](docs/introduction.md#中文)

## 一份项目记录如何在不同工具间流转

![多源接入、语义压缩、上下文编排与跨模型分发，必要时回到原始记录核对和补全。](assets/architecture-zh.png)

[**Yishu M1**](https://memoryrouterai.com/#m1) 负责整理、压缩和检索项目资料。当摘要省略了影响决策的条件时，可以沿着出处回到原始记录核对。

[查看技术架构](docs/architecture.md#中文) · [比较读写权限](docs/architecture.md#访问权限)

## 同一个项目，三个团队关心的问题

| 团队 | 问题 | 核对依据 |
| --- | --- | --- |
| 研发 | 一期为什么没接信用卡？ | 结算页决策记录与审核周期 |
| 客服 | 拆封后的书还能退吗？ | 售后条款和例外情形 |
| 交付 | 首页视觉稿要由谁确认？ | 客户合作约定 |

[查看三个场景的示例答案](docs/use-cases.md#中文) · [在 X 观看另一版演示](https://x.com/yishueai/status/2136288432200831348)

[![在 X 观看跨模型共享项目记忆演示](assets/demo-workflow.png)](https://x.com/yishueai/status/2136288432200831348)

---

**仓库范围** · 公开产品文档、示例和演示素材。产品服务端源代码与模型权重不在本仓库发布。

[**易术科技**](https://github.com/yishueai) · [官网](https://www.yishuos.com/) · [YouTube](https://www.youtube.com/@yishuos) · [X](https://x.com/yishueai) · [商务合作](mailto:baron@yishuos.com)

<sub>文案与插图由 AI 辅助制作，品牌标识由易术科技提供。</sub>
