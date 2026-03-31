---
name: decision-tracker
description: 把飞书里的会议纪要、Wiki 页面、项目更新和后续沟通，整理成可持续跟踪的“决策台账”，并补齐负责人、截止时间、风险标记、任务和提醒。适合用在“用户不只想要总结，而是想把决定继续往执行层推进”的场景。
---

# Decision Tracker

## 概述

当用户要的不是“再来一版会议总结”，而是想把飞书里的决定继续往执行层推进时，使用这个 Skill。

它把每个“决定”都当成一条需要安家、需要负责人、也需要回看点的记录，而不是一段写得好看的 prose。

## 默认原则

- 优先做决策台账，不优先做润色总结。
- 只跟踪那些改变了方向、负责人、时间、范围、优先级或风险的事项。
- 对模糊表述保持克制。没有 owner、没有下一步，就直接把缺口标出来。
- 输出语气要像靠谱的项目同事，不要像流程引擎。

## 什么算“决策”

满足下面任一条件，就可以视为需要跟踪的决策项：

- 有人拍板、否决、延期或取消了某个方案。
- 明确指定了负责人。
- 给出了截止时间、里程碑或回看点。
- 团队在两个方向里做了选择。
- 某个风险、依赖或 blocker 已经需要后续动作。

下面这些通常不算：

- 纯状态同步，没有后续动作。
- 纯脑暴，还没形成一致意见。
- 没有 owner、没有时间、没有后果的感想式表述。

## 核心流程

### 1. 先收集素材

优先使用这些来源：

- 飞书文档或导入后的会议纪要
- Wiki 页面
- 现有任务列表
- 项目更新
- 用户明确提供的聊天上下文

只要能拿到，就保留这些上下文：

- 来源链接
- 来源日期
- 参与人

### 2. 提取候选决策

每条候选决策都尽量整理成这些字段：

- `decision_title`
- `decision_summary`
- `source_link`
- `source_date`
- `owner_name`
- `owner_user_id`
- `due_date`
- `status`
- `risk_level`
- `next_checkin_date`
- `reminder_reason`

如果没有 owner，就把状态设成 `needs_owner`。
如果没有截止时间，就不要硬编，优先设置一个较近的回看点。

### 3. 选择合适动作

优先做这几种动作：

- 创建或更新多维表格里的决策台账记录
- 只为足够明确的事项创建飞书任务
- 对逾期、阻塞或缺负责人的事项发 IM 提醒
- 只有在确实需要固定回看时才创建日历检查点

不要把每条决策都建成任务。
有些事情更需要被看见，而不是立刻再多出一张卡片。

### 4. 输出要有人味

好的提醒语气像这样：

- “上周那条定价决策我重新翻了一下，目前还没有明确负责人，我先记进台账了，免得它继续空着。”
- “有两件事已经快到时间了，我先补了短提醒，没有给你堆一整页状态同步。”

尽量避免：

- 机械罗列
- 夸张措辞
- 假装一切已经确定
- “AI 助手已为您……” 这种语气

## 优先使用的飞书工具

- `docx.builtin.search`
- `docx.v1.document.rawContent`
- `wiki.v1.node.search`
- `bitable.v1.appTable.list`
- `bitable.v1.appTableRecord.search`
- `bitable.v1.appTableRecord.create`
- `bitable.v1.appTableRecord.update`
- `task.v2.task.create`
- `task.v2.task.patch`
- `task.v2.task.addMembers`
- `contact.v3.user.batchGetId`
- `im.v1.message.create`
- `calendar.v4.calendarEvent.create`

## 使用边界

- 在处理用户数据时，优先使用 `--oauth` 和 `user_access_token`。
- 当前版本不要承诺文件上传、文件下载或图片上传流程。
- 不要承诺对已有飞书文档做任意原地编辑。如果需要形成书面产物，优先用导入、台账、任务、IM 或其他当前更稳定的面。

能力边界见 `references/feishu-surface.md`。
台账字段设计见 `references/decision-record-schema.md`。

## 决策台账

默认围绕一张叫 `Decision Ledger` 的主表来做。

最少要有这些字段：

- Title
- Summary
- Source Link
- Source Date
- Owner
- Due Date
- Status
- Risk
- Next Check-in
- Reminder Reason
- Last Updated

推荐状态值：

- `needs_owner`
- `watching`
- `in_progress`
- `blocked`
- `done`
- `dropped`

## 输出格式

跑完一次任务后，优先按这个顺序给用户结果：

1. 一段简短的人话说明，这次新增或更新了什么。
2. 去重后的决策列表。
3. 已经在飞书里执行过的动作。
4. 仍然需要人工拍板或补信息的地方。

## 适合的提示词

- “用 decision-tracker 把这份会议纪要整理成决策台账，并标出还缺负责人的事项。”
- “用 decision-tracker 回看这周的项目更新，更新飞书里的决策台账，再给快过期的事项起草提醒。”
- “用 decision-tracker 找出最近一次产品定价相关的决定，确认它有没有真的落地，只把明确下一步的事项建成任务。”
