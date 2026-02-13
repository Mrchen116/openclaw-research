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
- **入参（schema，按渠道 options 动态裁剪）**：
  - `action: string`（必填）：动作类型（**枚举值会动态生成**，取决于当前 channel plugins 支持能力）
  - **路由/目标**（按运行配置可能要求显式指定）：
    - `channel?: string`：渠道标识（discord/telegram/...）
    - `target?: string`：目标（频道/会话/用户 id 或 name）
    - `targets?: string[]`：多个目标
    - `accountId?: string`
    - `dryRun?: boolean`
  - **发送（常用）**：
    - `message?: string`：文本
    - `media?: string`：媒体 URL 或本地路径（实现会拒绝不安全形态）
    - `path?: string`：文件路径（各渠道兼容字段之一）
    - `filePath?: string`：文件路径（各渠道兼容字段之一）
    - `buffer?: string`：base64 附件内容（部分渠道/动作使用）
    - `filename?` / `mimeType?` / `contentType?` / `caption?`
    - `replyTo?: string` / `threadId?: string`
    - `asVoice?: boolean`（部分渠道）
    - `silent?: boolean`（部分渠道）
  - **交互能力（按渠道动态出现）**：
    - `buttons?: Array<Array<{ text: string; callback_data: string }>>`：inline buttons（例如 Telegram）
    - `card?: object`：adaptive card（例如某些企业 IM）
  - **反应/读取/管理等动作**：会按 action 额外要求字段（例如 `messageId`、`emoji`、`remove`、`limit`、`before/after`、投票字段等）
  - **Gateway 覆写**：
    - `gatewayUrl?: string`
    - `gatewayToken?: string`
    - `timeoutMs?: number`
- **出参**：`AgentToolResult`
  - `content: Array<{ type: "text" | "image" | "audio" | "file"; text?: string; data?: string; mimeType?: string }>`（不同 action 不同）
  - `details?: object`：各 action 的结构化结果（例如 messageId、投递状态、列表结果等）

> 备注：`message` 的 schema 很“宽”，因为它要覆盖多个渠道；实际可用 action/字段以运行时 description 提示与当前 channel options 为准。

## `sessions_list`

- **功能**：列出会话（可按 kind/活跃度过滤，可带最后 N 条消息）。
- **来源文件**：`openclaw/src/agents/tools/sessions-list-tool.ts`
- **关键护栏**：
  - sandbox 模式下可设置 `sessionToolsVisibility="spawned"`：仅允许看到“我 spawn 出来的子会话”
    - 体现为 `restrictToSpawned` 分支（请求者不是 subagent 时限制更严格）
  - agent-to-agent policy：跨 agent 的会话会被过滤（除非允许）
- **入参（schema）**：
  - `kinds?: Array<"main" | "group" | "cron" | "hook" | "node" | "other">`：会话类型过滤
  - `limit?: number`：最大返回数（最小 1；上限受服务端限制）
  - `activeMinutes?: number`：仅返回 N 分钟内更新的会话
  - `messageLimit?: number`：包含每个会话最后 N 条消息（`0`=不包含，默认 `0`，最大通常 20）
- **出参**：对象 `{ count, sessions[] }`
  - `sessions[]` 常见字段：`key`、`kind`、`channel`、`label?`、`displayName?`、`updatedAt?`、`sessionId?`、`model?`、`contextTokens?`、`totalTokens?`、`messages?`（当 `messageLimit>0`）

## `sessions_history`

- **功能**：读取某个会话的历史消息（可选择是否包含 tool 消息）。
- **来源文件**：`openclaw/src/agents/tools/sessions-history-tool.ts`
- **关键护栏**：
  - sandbox 可见性同 `sessions_list`
  - agent-to-agent policy：跨 agent history 需要显式允许
- **入参（schema）**：
  - `sessionKey: string`（必填）：会话 key（也接受 `sessions_list` 的 `sessionId`）
  - `limit?: number`：最大消息数（最小 1；上限受服务端限制）
  - `includeTools?: boolean`：是否包含工具消息（默认 `false`，会过滤 `role:"toolResult"`）
- **出参**：对象 `{ sessionKey, messages[] }`

## `sessions_send`

- **功能**：往另一个 session 发送一条消息（可通过 `sessionKey` 或 `label` 定位目标）。
- **来源文件**：`openclaw/src/agents/tools/sessions-send-tool.ts`
- **关键语义**：
  - 支持 `timeoutSeconds=0` fire-and-forget；>0 则会 wait 完成并抓取回复
  - 支持跨 agent send，但需要 tools.agentToAgent policy 允许
  - 有一个“reply-back ping-pong + announce”流程（让目标 agent 回答后再做宣布）
- **入参（schema）**：
  - `message: string`（必填）：要发送的文本
  - 目标（二选一）：
    - `sessionKey?: string`：会话 key 或 sessionId
    - `label?: string`：会话 label（可配合 `agentId?`）
      - `agentId?: string`
  - `timeoutSeconds?: number`：等待秒数（默认 `30`；`0` 表示不等待立即返回）
- **出参**（对象，按分支）：
  - `timeoutSeconds=0`：`{ runId, status:"accepted", sessionKey, delivery:{ status:"pending", mode:"announce" } }`
  - 等待成功：`{ runId, status:"ok", reply?, sessionKey, delivery:{...} }`
  - 超时：`{ runId, status:"timeout", error?, sessionKey }`
  - 错误：`{ runId, status:"error"|"forbidden", error, sessionKey? }`

## `sessions_spawn`

- **功能**：spawn 子代理（隔离 session 的后台 run），并在完成后 announce 回请求者聊天。
- **来源文件**：`openclaw/src/agents/tools/sessions-spawn-tool.ts`
- **关键护栏**：
  - 禁止从 subagent session 再 spawn
  - 跨 agent spawn 需要 `agents.<id>.subagents.allowAgents` allowlist
- **入参（schema）**：
  - `task: string`（必填）：要执行的任务描述（主 agent 会把它变成 subagent 的 extraSystemPrompt）
  - `label?: string`：子会话标签
  - `agentId?: string`：要 spawn 的 agentId（默认同 requester）
  - `model?: string`：子代理模型覆盖
  - `thinking?: string`：子代理思考级别覆盖
  - `runTimeoutSeconds?: number`：子代理运行超时（秒）
    - `timeoutSeconds?: number`：兼容别名（优先使用 `runTimeoutSeconds`）
  - `cleanup?: "delete" | "keep"`：完成后清理策略（默认 `"keep"`）
- **出参**：
  - 成功：`{ status:"accepted", childSessionKey, runId, modelApplied?, warning? }`
  - 错误/禁止：`{ status:"error"|"forbidden", error, childSessionKey?, runId? }`

## `session_status`

- **功能**：输出等价 `/status` 的状态卡（用量/时间/模型/队列等），并可设置 per-session model override（`model=default` 重置）。
- **来源文件**：`openclaw/src/agents/tools/session-status-tool.ts`
- **关键护栏**：
  - 跨 agent status 需要 tools.agentToAgent policy 允许
  - 支持用 sessionId 输入并解析回 sessionKey（同样受 policy 限制）
- **入参（schema）**：
  - `sessionKey?: string`：要查看的会话（默认当前；可传 sessionId）
  - `model?: string`：会话模型覆盖；传 `"default"` 清除覆盖
- **出参**：`AgentToolResult<object>`
  - `content: [{ type:"text", text: string }]`：格式化状态文本
  - `details: { ok: boolean, sessionKey: string, changedModel?: boolean, statusText: string }`

## `agents_list`

- **功能**：列出当前 session 可用于 `sessions_spawn` 的 agentId（基于 allowlist）。
- **来源文件**：`openclaw/src/agents/tools/agents-list-tool.ts`
- **输出**：包含 `requester`、`allowAny` 与 `agents[]`（每项含 configured/name）
- **入参**：无（空对象 schema）
- **出参**：对象 `{ requester, allowAny, agents[] }`
  - `agents[]`: `{ id: string, name?: string, configured: boolean }`

