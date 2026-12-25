# Test shared context with two clients

[English home](../README.md) · [中文](#中文) · [中文首页](../README.zh-CN.md)

You need a MemoryRouterAI workspace and two supported MCP clients, such as Claude and Cursor. [Request access](https://memoryrouterai.com/#join) if needed. The following bookstore is fictional. Use a separate test space with no customer records.

## Copy this sample into a new space

> **Bookstore · Checkout decision 01**  
> Release one accepts WeChat Pay and Alipay. The card processor needs three weeks for review, so we deferred card payments. Complete the refund flow before launch.

1. **Connect.** Follow the [official setup](https://memoryrouterai.com/#connect) for each client. Authorize only the test space, initially read-only. Keep tokens out of prompts and public files.
2. **Retrieve.** In a new chat in each client, ask “Which payment methods can we launch with? Why are cards missing? Quote the source.” Do not paste the answer into the chat.
3. **Verify.** Compare the facts, not the wording. Look for both payment methods, the three-week review and a reference to decision 01. No launch date is given.
4. **Review.** Let one client write with confirmation. Ask it to propose “Support partial refunds before launch.” Check the suggested change, then approve it in the test space. Ask the other client in a fresh chat what the refund requirement now includes.
5. **Disconnect.** Revoke the test connection. Verify that a new request cannot fetch new records from this space. Previously displayed messages may remain in chat history.

If a client misses the decision, check the selected space, authorization and source text. A copied context package is a snapshot. Refresh it after a change.

## 中文

准备一个记忆路由工作空间，以及两款支持 MCP 的工具，例如 Claude 和 Cursor。如需开通，可先[申请试用](https://memoryrouterai.com/#join)。以下为虚构的书店案例，请在独立测试空间操作。

### 把这条记录放入新空间

> **线上书店 · 结算决策 01**  
> 一期支持微信支付和支付宝。信用卡通道审核需要三周，暂缓接入。上线前需要补齐退款流程。

1. **连接。** 按[官网接入说明](https://memoryrouterai.com/#connect)连接两个客户端，初始只授权读取测试空间。令牌只填在指定的配置位置。
2. **检索。** 两端分别新开对话，提问“一期支持哪些支付方式？为什么没有信用卡？请引述原文。” 提问时不要附带原始记录。
3. **核对。** 对照微信支付、支付宝、三周审核期和决策 01 的出处。原文没有提供上线日期。
4. **确认修改。** 将其中一端设为写入需确认，要求补充“上线前支持部分退款”。检查修订内容，在测试空间确认后，到另一端新开对话，询问退款需求有什么变化。
5. **断开。** 撤销测试连接，用新请求检查该工具是否仍能从测试空间获取新记录。已显示的聊天内容可能保留在客户端。

如果查不到记录，先核对授权空间和原始记录。手动复制的上下文包只包含复制时的内容，修改后需要重新复制。
