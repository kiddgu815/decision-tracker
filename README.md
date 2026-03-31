# Decision Tracker

`Decision Tracker` 是一个面向飞书场景的 Codex Skill。

它不打算做“另一个会议纪要助手”，而是把会议纪要、Wiki 页面和项目更新里真正做出的决定，继续翻译成三类动作：

- 决策台账
- 明确任务
- 跟进提醒

它关心的不是“这次会总结得漂不漂亮”，而是“这次会里定下来的东西，过几天还有没有人接着往下推”。

## 它解决什么问题

很多团队其实不缺纪要。

真正容易丢的，往往是这些东西：

- 这件事到底算不算已经拍板
- 谁是 owner
- 有没有截止时间
- 现在是在推进，还是其实已经没人接
- 下周再提的时候，是在继续推进，还是只是把同一句话又说一遍

`Decision Tracker` 想解决的，就是这类“会后容易散掉”的问题。

## 它会做什么

- 从会议纪要和项目更新里提取真正的决策项
- 给每条决策补齐负责人、状态、风险和回看时间
- 只为足够明确的事项创建任务
- 对缺负责人或快要散掉的事项补一条短提醒

## 它不会做什么

- 不会把所有会议内容都改写成总结
- 不会把每个模糊事项都强行建成任务
- 不会假装一个没有负责人、没有日期的事项已经进入执行
- 不适合重附件、重文件传输的流程

## 为什么选飞书 CLI / MCP

这个项目建立在飞书官方的 `lark-mcp` 之上。

它已经提供了比较实用的一层接口，让 AI 客户端可以碰到这些能力：

- 文档检索和内容读取
- Wiki 搜索
- 多维表格记录创建与更新
- 任务创建
- IM 提醒
- 日历回看点

这意味着它已经足够支撑一个比较具体的小工作流角色，而不只是“做个聊天机器人”。

## 一个最小演示

最适合演示的场景，是一场小型产品评审会。

比如会议里有这三类情况：

- 一条事项 owner 和截止时间都明确
- 一条事项有人接，但没有日期
- 一条事项大家都说急，但没人认领

这时候，`Decision Tracker` 的价值就会很明显：

- 第一条应该建任务
- 第二条应该先写进台账并设回看点
- 第三条应该暴露为空缺并补提醒，而不是假装它已经进入执行

更完整的演示可以看：

- `examples/demo-run.md`

## 仓库结构

```text
decision-tracker/
|- SKILL.md
|- README.md
|- .gitignore
|- agents/
|  |- openai.yaml
|- examples/
|  |- demo-run.md
|- references/
|  |- decision-record-schema.md
|  |- feishu-surface.md
|- assets/
   |- article-cover-concept.png
   |- article-cover-concept.svg
   |- bitable-mockup-v2.png
   |- bitable-mockup.svg
   |- decision-tracker-flow.png
   |- decision-tracker-flow.svg
   |- skill-logic-v2.png
   |- skill-logic.svg
```

## 当前状态

这还是第一版 Skill 骨架。

它现在已经把这些事情说明白了：

- 场景是什么
- 输入输出是什么
- 决策台账怎么设计
- 哪些情况下建任务，哪些情况下只提醒
- 这套东西依赖飞书 CLI 的哪些能力

后面如果继续往前做，可以再补：

- 真实 Bitable 模板
- 更完整的 demo 数据
- 面向不同团队场景的规则变体
