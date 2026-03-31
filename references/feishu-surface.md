# 飞书能力边界说明

这份参考文档的作用，是让 `decision-tracker` 不会设计成“看起来很强，但实际上跑不通”的 Skill。

## 官方资料

飞书官方仓库：

- https://github.com/larksuite/lark-openapi-mcp

飞书 MCP 集成说明：

- https://open.feishu.cn/document/uAjLw4CM/ukTMukTMukTM/mcp_integration/mcp_introduction

## 这套工具现在适合做什么

`lark-mcp` 的价值，不是单独调用某一个 API，而是把飞书里一组分散的能力暴露成 MCP 工具，让 AI 客户端可以自然地把它们串起来。

对 `decision-tracker` 这类 Skill 来说，比较适合使用的能力主要有：

- 文档检索和内容读取
- Wiki 搜索
- 多维表格记录创建与更新
- 任务创建和修改
- 联系人查询
- IM 发送消息
- 日历回看点创建

## 这个 Skill 应优先使用的工具族

- `docx.builtin.search`
- `docx.v1.document.rawContent`
- `wiki.v1.node.search`
- `bitable.v1.appTableRecord.search`
- `bitable.v1.appTableRecord.create`
- `bitable.v1.appTableRecord.update`
- `task.v2.task.create`
- `task.v2.task.patch`
- `contact.v3.user.batchGetId`
- `im.v1.message.create`
- `calendar.v4.calendarEvent.create`

## 鉴权建议

如果涉及用户个人数据，优先使用：

- `--oauth`
- `--token-mode user_access_token`

这类模式更适合处理用户自己的文档、消息、任务和日历。

## 当前需要尊重的限制

当前版本并不适合：

- 文件上传
- 文件下载
- 图片上传
- 图片下载

所以不要把 Skill 设计成高度依赖附件流转的流程。

在文档能力上，当前更强的是“搜索、读取、导入”，而不是“随意打开一份已有文档并在里面做复杂原地编辑”。

更稳的做法是：

- 把状态放进多维表格
- 把明确执行项放进任务
- 把提醒放进 IM
- 需要回看时再落到日历

## 为什么这对项目很重要

`decision-tracker` 之所以和普通的“会议纪要助手”不同，不是因为它文案更漂亮。

而是因为它有状态感：

- 它会留下台账
- 会映射 owner
- 会识别漂移
- 会在决定快散掉之前提醒一下
