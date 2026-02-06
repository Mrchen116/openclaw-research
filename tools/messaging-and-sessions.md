# Tools Category: Messaging & Sessions（message / sessions_* / session_status / agents_list）

一句话定位：OpenClaw 把“对外发消息”与“跨会话协作”拆成两套工具：`message` 面向渠道插件（Discord/Slack/Telegram/...），`sessions_*` 面向内部会话与子代理；并用 sandbox 可见性与 agent-to-agent policy 防止跨上下文泄露。

## `message`

- **功能**：通过 channel plugins 发送/管理消息及动作（send/react/poll/pin/thread/...）。
- **来源文件**：`openclaw/src/agents/tools/message-tool.ts`（`createMessageTool()`）
- **关键特性**：
  - schema 会根据当前配置裁剪 action 集合（不同渠道支持的 action 不一样）
  - description 在“已知当前 channel”时会提示：当前 channel 支持哪些 actions（帮助模型少走弯路）
  - **显式 target 要求（可选强制）**：在某些运行（例如安全/防串聊）可要求必须传 `target/targets/...` 才能 send
    - 来源：`message-tool.ts`（`requireExplicitTarget` + `actionNeedsExplicitTarget`）
  - gateway 参数可覆盖：`gatewayUrl/gatewayToken/timeoutMs`（需要显式传 token）

## `sessions_list`

- **功能**：列出会话（可按 kind/活跃度过滤，可带最后 N 条消息）。
- **来源文件**：`openclaw/src/agents/tools/sessions-list-tool.ts`
- **关键护栏**：
  - sandbox 模式下可设置 `sessionToolsVisibility="spawned"`：仅允许看到“我 spawn 出来的子会话”
    - 体现为 `restrictToSpawned` 分支（请求者不是 subagent 时限制更严格）
  - agent-to-agent policy：跨 agent 的会话会被过滤（除非允许）

## `sessions_history`

- **功能**：读取某个会话的历史消息（可选择是否包含 tool 消息）。
- **来源文件**：`openclaw/src/agents/tools/sessions-history-tool.ts`
- **关键护栏**：
  - sandbox 可见性同 `sessions_list`
  - agent-to-agent policy：跨 agent history 需要显式允许

## `sessions_send`

- **功能**：往另一个 session 发送一条消息（可通过 `sessionKey` 或 `label` 定位目标）。
- **来源文件**：`openclaw/src/agents/tools/sessions-send-tool.ts`
- **关键语义**：
  - 支持 `timeoutSeconds=0` fire-and-forget；>0 则会 wait 完成并抓取回复
  - 支持跨 agent send，但需要 tools.agentToAgent policy 允许
  - 有一个“reply-back ping-pong + announce”流程（让目标 agent 回答后再做宣布）

## `sessions_spawn`

- **功能**：spawn 子代理（隔离 session 的后台 run），并在完成后 announce 回请求者聊天。
- **来源文件**：`openclaw/src/agents/tools/sessions-spawn-tool.ts`
- **关键护栏**：
  - 禁止从 subagent session 再 spawn
  - 跨 agent spawn 需要 `agents.<id>.subagents.allowAgents` allowlist

## `session_status`

- **功能**：输出等价 `/status` 的状态卡（用量/时间/模型/队列等），并可设置 per-session model override（`model=default` 重置）。
- **来源文件**：`openclaw/src/agents/tools/session-status-tool.ts`
- **关键护栏**：
  - 跨 agent status 需要 tools.agentToAgent policy 允许
  - 支持用 sessionId 输入并解析回 sessionKey（同样受 policy 限制）

## `agents_list`

- **功能**：列出当前 session 可用于 `sessions_spawn` 的 agentId（基于 allowlist）。
- **来源文件**：`openclaw/src/agents/tools/agents-list-tool.ts`
- **输出**：包含 `requester`、`allowAny` 与 `agents[]`（每项含 configured/name）

