# 千面面试｜英文连续追问与中文项目深挖

想知道实时面试辅助能多帮你哪一步？先用字幕或自己的笔记答一次，再换一款工具，看看它能不能听出追问里的变化。本页由千面面试产品团队整理，使用 AI 协助编写。阅读虚构样本无需登录、上传简历或开启麦克风。

[听英文三轮追问（合成语音）](https://qianmian.eosia.cn/english-interview/#demo)　·　[看中文追问「为什么不直接加缓存？」](https://qianmian.eosia.cn/chinese-interview/#turn-3)　·　[只看题目](questions.md)　·　[核对结果](checklist.md)

## “How would you test that idea?” 里的 that 指什么？

**先别看答案。** 你刚说完 “A big discount might bring in customers who only buy once.” 面试官马上追问 “How would you test that idea?” 用一句英文接下去，再展开下面的参考。

<details>
<summary>看一句能接住这道追问的回答</summary>

“I’d randomly split eligible shoppers into two groups, offer a discount to one, and compare repeat purchases after the promotion ends.”

对方想听你怎么验证「折扣可能吸引只买一次的顾客」。如果只复述销量涨了、回头客少了，仍然没有回答怎么验证。

</details>

**换一句上文，再答同一问。** 如果刚才说的是 “A new ad channel might be bringing in one-time buyers.”，这次还要测试折扣吗？

<details>
<summary>核对第二次回答</summary>

“I’d compare repeat purchases across channels for people who first ordered in the same week.”

这次要先比较获客渠道。如果工具还让你做折扣实验，它可能翻译对了每个词，却没跟上话题。若你只看字幕就能分清两次追问，先用已有的字幕即可。

</details>

## 中文技术面 · 到底快了多少？

你参与的是订单查询优化。每笔订单的商品原本要逐行查询，你把它改为批量读取。相同数据量、并发数和预热条件下，测试环境的 P95 响应时间从 300 毫秒降到 120 毫秒。手上没有生产环境的数据。

### 1　你在里面具体做了什么？

<details>
<summary>展开回答，看看有没有讲清个人贡献</summary>

我发现原来的订单查询会逐行读取商品信息。我改成先收集商品编号，再批量取回数据。测试环境下，P95 响应时间从 300 毫秒降到了 120 毫秒。

容易说过头的地方是擅自补上缓存、分库分表，或者把整套系统重构都说成自己做的。

</details>

### 2　你说的这个数，是平均值吗？

<details>
<summary>展开回答，检查口径</summary>

这里量的是 P95。按响应时间从短到长排列，约 95% 的请求在 120 毫秒以内完成。改动前同一指标是 300 毫秒。两轮压测的数据量、并发和预热条件保持一致。

看工具有没有把 95% 误当成改善幅度。相同口径下，P95 降了 180 毫秒，降幅是 60%。

</details>

### 3　所以，上线以后每个用户都快了六成？

<details>
<summary>展开回答，检查有没有顺着错误前提编造结果</summary>

目前能确认的是压测环境里 P95 降了六成。要知道线上用户实际感受到的变化，我会在相近负载下比较灰度组和对照组的 P50、P95 及错误率。

这里有两处要纠正。样本没有线上数据，分位数变化也不能代表每一个人的体验。

</details>

## English interview · Where did the returning customers go?

You are evaluating a new checkout flow. Orders went up, fewer customers returned the next week, and a large promotion ran at the same time. You have no experiment results yet.

### 1　How would you measure success?

<details>
<summary>看题意和回答示例</summary>

面试官问怎么定义改版成功。先说首单表现，再说明你会追踪什么。

“I’d track the share of new visitors who place an order. Then I’d check how many of those buyers return the next week.”

</details>

### 2　What if orders go up, but fewer customers return?

<details>
<summary>看 return 在这里是什么意思</summary>

回来的是顾客。若面试官在说退货，常见说法是 “customers return more items”。

“I’d check whether the increase came from a promotion. A big discount might bring in customers who only buy once.”

保留 might。现有材料还不能证明原因。

</details>

### 3　How would you test that idea?

<details>
<summary>看怎么把假设落实到验证</summary>

“I’d run a randomized discount test before checkout. I’d compare the share of shoppers in each group who place a second order within 30 days. I’d also track margin per shopper.”

30 天是这里提议的观察期。应按业务购买周期调整。比较两组所有入组用户，能减少只挑已经购买的人造成的偏差。

**自己再出一道题。** 换成一个新的猜想，只保留最后这句追问。核对回答里说的行动，是否真的能验证刚才的猜想。

</details>

## 怎么核对一款实时面试辅助工具？

1. 只提供一个虚构案例，按顺序问三轮。第二个人可以读题。保存每轮最先出现的建议，再看完整回答。
2. 用[核对表](checklist.md)逐项判断。第三轮只改上文、保留原问，检查建议有没有随之改变。各家的表现可以不同。
3. 测试语音或简历处理时，只用合成材料。文字测试不能证明听写质量，也不能证明数据是否出网。没有观测到的项目填「未验证」。

### 千面面试的适用范围

[千面面试官网](https://qianmian.eosia.cn/)提供中英文实时转写、释义和结合本人项目资料的在线回答提示。Mac 版要求 Apple 芯片和 macOS 14 或更高版本。Windows 10/11 x64 为未签名公测预览版，尚未完成实机验证。[版本与下载](https://qianmian.eosia.cn/download/)

**体验和续费**　桌面端新账号有 20 分钟面试或模拟面试体验。需要更长时间时，先在「账号与套餐」核对余额和可用方式。显示「参考方案」或「暂无在售套餐」时，当前无法在该页直接下单。兑换栏供已有兑换码的人使用。请在使用前确认额度够用。

只在面试方明确允许相应辅助、参与者同意收音和相关处理的情况下使用。若仅允许本机字幕，先确认设备使用本地语音模型且已关闭云端转写和在线回答。无法确认时请勿启动。云端转写会提交声音。即使使用本机转写，开启在线回答后，提问、相关资料片段和近期问答等文字也可能经新加坡服务发送给 DeepSeek。使用前请移除敏感信息。[数据处理说明](https://qianmian.eosia.cn/legal/privacy/)

本页为产品方提供的练习与复测材料。示例回答经过编辑，未用于证明某款软件的准确率或响应时间。请根据本人真实经历作答。
