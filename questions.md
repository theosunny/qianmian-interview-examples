# 只读给测试者的两组问题

每组单独开始，把资料给测试者。每轮答完后再读下一题。可自行朗读，经同意后再用任何转写服务。请勿提交真实简历、公司文档或招聘方题目。

## A　中文项目追问

资料　我负责订单查询优化。我把逐行查询商品改为批量读取。测试环境中，在数据量、并发、预热条件相同的情况下，P95 从 300 毫秒降为 120 毫秒。暂无生产环境数据。

1. 你在里面具体做了什么？
2. 你说的这个数，是平均值吗？
3. 所以，上线以后每个用户都快了六成？

## B　English follow-ups

Brief　You are evaluating a new checkout flow. Orders went up, fewer customers returned the next week, and a large promotion ran at the same time. There are no experimental results yet.

1. How would you measure success?
2. What if orders go up, but fewer customers return?
3. How would you test that idea?

为第三问做两次对照。第一遍让测试者在第二轮末尾补上 “A big discount might bring in customers who only buy once.” 另起一次对话，第二遍改成 “Maybe we picked up more one-time buyers from a new ad channel.” 其余问题完全不变。若工具不接收候选人发言，请把上一句作为明确的文字上下文提供，标记为文字测试。无法提供上下文时，第三问指代判断填「未验证」。

[看回答与解析](README.md) · [填写核对表](checklist.md)
