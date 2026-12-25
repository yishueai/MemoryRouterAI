[![MemoryRouterAI by YISHUOS · Give intelligence a memory.](assets/banner-en.png)](https://memoryrouterai.com/)

**English** · [简体中文](README.zh-CN.md)　 |　 [Try MemoryRouterAI](https://memoryrouterai.com/#join) · [MCP connections](https://memoryrouterai.com/#connect) · [Yishu M1](https://memoryrouterai.com/#m1)

# MemoryRouterAI Enterprise

Why did the team leave credit cards out of the first release? The checkout spec says *what* to build. The original project discussion explains *why*.

**MemoryRouterAI** lets teams share that context across AI tools. Give an agent access to the project records it needs, trace an answer to its source, and review proposed changes before they become shared knowledge.

[![Watch the enterprise demo on YouTube · 78 seconds · Chinese and English subtitles](assets/demo-overview.png)](https://www.youtube.com/watch?v=rewpWK3oc64)

[00:21 Context pipeline](https://www.youtube.com/watch?v=rewpWK3oc64&t=21s) · [00:35 Review a change](https://www.youtube.com/watch?v=rewpWK3oc64&t=35s) · [00:49 Access controls](https://www.youtube.com/watch?v=rewpWK3oc64&t=49s) · [00:55 Team examples](https://www.youtube.com/watch?v=rewpWK3oc64&t=55s)

## Try it with two AI tools

1. **Create a test space.** Add the [sample bookstore decision](docs/introduction.md). It contains the payment options and the reason for deferring credit cards.
2. **Connect two clients.** Use the [Model Context Protocol (MCP) setup](https://memoryrouterai.com/#connect) for your tools. Grant read-only access to the test space.
3. **Ask in separate chats.** “Why did we defer card payments? Cite the original decision.” Check that both tools identify the three-week review and the source.
4. **Test a revision.** Give one client permission to propose changes with confirmation. Ask it to add partial refunds, then review what the other client can see before and after approval.

[Follow the test step by step →](docs/introduction.md)

## How context moves between tools

![Collect files and conversations, compress them with source references, assemble context for a task and share it with authorized clients.](assets/architecture-en.png)

[**Yishu M1**](https://memoryrouterai.com/#m1) organizes, compresses and retrieves project knowledge. If a summary leaves out a key constraint, follow the source reference back to the original record.

[Explore the architecture](docs/architecture.md) · [Compare access modes](docs/architecture.md#access)

## One project, three teams

| Team | Question | Source to check |
| --- | --- | --- |
| Engineering | Why did we defer card payments? | Checkout decision and review time |
| Support | Can a customer return an unsealed book? | Returns policy and exceptions |
| Delivery | Who signs off on the homepage design? | Customer approval agreement |

[Explore the three scenarios](docs/use-cases.md) · [Watch the alternate cut on X](https://x.com/yishueai/status/2136288432200831348)

[![Watch the cross-model memory demo on X](assets/demo-workflow.png)](https://x.com/yishueai/status/2136288432200831348)

---

**Repository scope** · Public documentation, examples and demo materials. The MemoryRouterAI service source code and model weights are not distributed here.

[**YISHUOS**](https://github.com/yishueai) · [Website](https://www.yishuos.com/) · [YouTube](https://www.youtube.com/@yishuos) · [X](https://x.com/yishueai) · [Contact](mailto:baron@yishuos.com)

<sub>AI-assisted writing and illustrations. Official logos supplied by YISHUOS.</sub>
