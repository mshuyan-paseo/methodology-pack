## 使用原则
- 在目标 Windows 主机涉及钉钉聊天记录、联系人、待办、OA、日志查询时，优先核查并调用 `dws` CLI，禁止跳过 CLI 直接走桌面 GUI 滚屏截图。
- PowerShell 输出中文前先设置 `[Console]::OutputEncoding=[Text.Encoding]::UTF8`。

## 高频只读命令（均已实测）
1. 检查当前登录态：`dws profile list`
2. 按姓名查联系人（取 `data.profile.orgUserId`）：`dws contact +lookup --name "<姓名>"`
3. 拉取指定单聊最近 N 天消息：`dws chat +chat-messages --user "<orgUserId>" --days 14 --page-all -f markdown`（可用 `--output "./out.json" --overwrite` 落盘）
4. 拉取指定时间窗全部活跃会话（含单聊与群聊）：`dws chat +recent-conversations --start "YYYY-MM-DD 00:00:00"`
5. 按会话 ID 拉取消息（同时支持单聊和群聊）：`dws chat +chat-messages --conversation-id "<conversationId>" --start "YYYY-MM-DD 00:00:00" --order asc --page-all -f markdown`
6. 按发送者与时间窗检索发出的消息：`dws chat +search-msg --sender "<userId>" --start "YYYY-MM-DDT00:00:00+08:00" --page-all -f markdown`

## 注意事项
- `+lookup` 必须用 `--name` 显式传参，不能用位置参数。
- 不要打印或保存敏感凭据；发送消息类写命令须经用户明确确认。