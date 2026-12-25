钉钉官方 AI/命令行工具（DingTalk Workspace CLI，简称 dws，开源仓库 DingTalk-Real-AI/dingtalk-workspace-cli）。凡涉及钉钉通讯录、单聊/群聊消息读取、附件/图片下载、钉钉文档、钉盘、待办、日历、审批等操作，一律优先使用 dws，严禁跳过 dws 改用桌面截屏/GUI 点击。

实测常用只读命令：
1. 检查状态：`dws --version`、`dws auth status`
2. 查联系人：`dws contact +lookup --name "<姓名>"`（支持同音/模糊匹配，返回 orgUserId）
3. 拉单聊/群聊消息：`dws chat +chat-messages --user "<orgUserId>" --days 14 --limit 50 --output "./messages.json" --overwrite -f markdown`（避免首轮直接加 `--download-resources` 配大天数导致超时；先拉消息定位具体资源再按需下载）
4. 下载文件/附件：`dws chat +messages-resource-download --type fileId --resource-id "<fileId>" --message-id "<msgId>" --open-conversation-id "<cid>" --output "./downloads/" --overwrite`
5. 检测坑位：在 PowerShell 中检测 `dws` 时，勿与 `Get-Process | Select-Object` 等不同列结构的对象混在同一条输出流中，否则默认表格格式化器会吞掉 `Get-Command dws` 的显示行；应单独执行 `Get-Command dws | Format-List`。
6. 发送消息/审批等写操作必须获得用户明确授权；纯查询默认只读，不要盲目加 `--yes`。