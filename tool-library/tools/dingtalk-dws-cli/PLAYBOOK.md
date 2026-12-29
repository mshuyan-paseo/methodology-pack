1. 查人（只读）：dws contact user search --query "<姓名>" -f json，确认姓名唯一（看 title 区分同名）。
2. 预览：$c = Get-Content -Raw -Encoding UTF8 '<正文文件>'; dws chat +dm --to "<姓名>" --content $c --dry-run（不发送，检查 receiverOpenDingTalkId 与正文）。
3. 发送（write，需用户明确授权）：dws chat +dm --to "<姓名>" --content $c --yes；返回 success:true 即已提交。默认 --ai-tag=true，消息带 AI 发送角标，保留以示透明。
4. 回读核验：dws chat +search-msg --query "<正文关键词>" --days 1 --limit 5 --no-enrich -f json，确认 messages 中有该条。
坑：PowerShell 5.1 向原生 exe 传参时，正文里的 ASCII 双引号会被吞掉；正文改用中文引号「」。正文按 Markdown 渲染，编号列表项之间可能被合并成一行，需要分行时在列表项间空一行。
其他：dws chat +send-to-group 发群；dws chat +broadcast 群发多人单聊；所有写操作都先 --dry-run。