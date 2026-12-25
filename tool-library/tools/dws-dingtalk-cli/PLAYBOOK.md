# DingTalk Workspace CLI (dws) 实操经验

## 1. 基本约定
- 在 Windows PowerShell 中调用前先设置 `[Console]::OutputEncoding=[Text.Encoding]::UTF8`，防止中文乱码。
- 所有只读查询默认使用 `-f json` 或 `-f markdown`，避免无边界全量拉取。

## 2. 查联系人并拉取单聊完整记录与普通附件
1. 按姓名查对方账号：`dws contact +lookup --name "<姓名>" -f json`，从 `data.profile.orgUserId` 取稳定 `userId`。
2. 拉取单聊记录并自动下载普通图片/文件附件：
   `dws chat +chat-messages --user "<userId>" --days 14 --page-all --overwrite --output "./messages.json" --download-resources --output-dir "./resources" -f markdown`
   注：`--output` 和 `--output-dir` 必须是当前工作目录内的相对路径，禁止绝对路径或 `..`。

## 3. 下载单聊/群聊中发送的「文件夹」消息（关键技巧）
- `+chat-messages` 与 `+messages-mget` 对聊天里发送的 `[文件夹]` 消息不会自动下载，也不一定透出 `resourceRefs`。
- 正确三步法（已实测通过）：
  1. 用底层原子接口取消息原始字段：`dws chat message list-by-ids --msg-ids "<messageId>" -f raw`，从 `result.messages[0].resources[0]` 读取 `resourceId`（`resourceIdType: "dentryUuid"`）。
  2. 查节点所属空间：`dws drive +info --node-id "<dentryUuid>" -f json`，读取 `data.spaceId`；如需先看目录清单，用 `dws drive list --parent-id "<dentryUuid>" -f json`。
  3. 递归下载整个文件夹到本地：`dws drive pull --local-folder "<本地绝对路径>" --remote-folder "<dentryUuid>" --space-id "<spaceId>" --yes -f json`（注意：仅在用户已明确授权下载到本地目录时传 `--yes`）。

## 4. 关键词跨会话搜索与会议听记
- 搜索消息：`dws chat +search-msg --query "<关键词>" --days 7 -f json`
- 查看会议听记列表：`dws minutes +list-all -f json`
- 查钉盘最近文件：`dws drive +recent -f json`
