# Tools Category: UI / Nodes / Automation（canvas / nodes / image / tts / cron / gateway）

一句话定位：这些工具让 OpenClaw 从“纯文本代理”变成“能操作设备、能呈现 UI、能定时唤醒、能自我运维”的个人助手。它们的共同点是：**输出往往是 MEDIA/FILE 路径或 gateway RPC 的结构化结果**，并且多数工具通过 `node.invoke` / gateway RPC 间接实现。

## `canvas`

- **功能**：控制节点 Canvas（present/hide/navigate/eval/snapshot/A2UI）。
- **来源文件**：`openclaw/src/agents/tools/canvas-tool.ts`（`createCanvasTool()`）
- **关键动作**：`present`, `hide`, `navigate`, `eval`, `snapshot`, `a2ui_push`, `a2ui_reset`
- **输出特征**：
  - `snapshot` 会写临时文件并返回 image block（通常带 `MEDIA:<path>`）
  - `a2ui_push` 支持直接传 `jsonl` 或 `jsonlPath`
- **入参（schema）**：
  - `action: "present" | "hide" | "navigate" | "eval" | "snapshot" | "a2ui_push" | "a2ui_reset"`（必填）
  - 通用：`gatewayUrl?`, `gatewayToken?`, `timeoutMs?`, `node?`
  - `present`：`target?: string`（URL）、`x?/y?/width?/height?`
  - `navigate`：`url: string`（必填）
  - `eval`：`javaScript: string`（必填）
  - `snapshot`：`outputFormat?: "png" | "jpg" | "jpeg"`（默认 `"png"`）、`maxWidth?`、`quality?`、`delayMs?`
  - `a2ui_push`：`jsonl?: string` 或 `jsonlPath?: string`（二选一）
- **出参**：`AgentToolResult`
  - `snapshot`：`content` 含 `MEDIA:<path>` + image block（base64）
  - 其他动作：`content[0].text` 通常为 JSON 文本（`{"ok":true}`），`details` 为结构化结果

## `nodes`

- **功能**：发现并控制配对节点（status/describe/pairing/notify/camera/screen/location/run/invoke）。
- **来源文件**：`openclaw/src/agents/tools/nodes-tool.ts`（`createNodesTool()`）
- **关键动作**：
  - 状态与配对：`status`, `describe`, `pending`, `approve`, `reject`
  - 通知：`notify`（system.notify）
  - 媒体：`camera_snap`（返回 image blocks + `MEDIA:`）、`camera_clip`（`FILE:` mp4）、`screen_record`（`FILE:` mp4）
  - 定位：`location_get`
  - 执行：`run`（system.run；高风险，通常需要明确用户意图）
  - 通用：`invoke`（调用任意 node command，入参用 JSON 字符串承载）
- **入参（schema）**：
  - `action`（必填）：`status|describe|pending|approve|reject|notify|camera_snap|camera_list|camera_clip|screen_record|location_get|run|invoke`
  - 通用：`gatewayUrl?`, `gatewayToken?`, `timeoutMs?`, `node?`
  - pairing：`requestId: string`（approve/reject 必填）
  - notify：`title?`/`body?`（至少一个）、`sound?`、`priority?: "passive"|"active"|"timeSensitive"`、`delivery?: "system"|"overlay"|"auto"`
  - camera_snap：`facing?: "front"|"back"|"both"`（默认 `"both"`）、`deviceId?`、`maxWidth?`、`quality?`、`delayMs?`
  - camera_clip：`facing?: "front"|"back"`（默认 `"front"`）、`duration?`（如 `"3s"`）/`durationMs?`（默认 3000ms）、`includeAudio?: boolean`（默认 `true`）
  - screen_record：`duration?`/`durationMs?`（默认 10000ms）、`fps?: number`（默认 `10`）、`screenIndex?: number`（默认 `0`）、`includeAudio?: boolean`（默认 `true`）、`outPath?`
  - location_get：`maxAgeMs?`、`locationTimeoutMs?`、`desiredAccuracy?: "coarse"|"balanced"|"precise"`
  - run：`command: string[]`（必填）、`cwd?`、`env?: string[]`（`KEY=value`）、`commandTimeoutMs?`、`needsScreenRecording?`
  - invoke：`invokeCommand: string`（必填）、`invokeParamsJson?: string`、`invokeTimeoutMs?`
- **出参**：`AgentToolResult`
  - `camera_snap`：可能返回多张图；每张图的 `content` 含 `MEDIA:<path>` + image block
  - `camera_clip`/`screen_record`：`content[0].text` 为 `FILE:<mp4路径>`，`details` 含 path/duration/fps 等
  - `status/describe/location_get/run/invoke`：`details` 返回对应 JSON 结构（节点列表/执行结果/位置等）

## `image`

- **功能**：用配置的视觉模型分析图片（文件路径/URL/data URL）。
- **来源文件**：`openclaw/src/agents/tools/image-tool.ts`（`createImageTool()`）
- **关键点**：
  - tool 是否出现取决于 `agents.defaults.imageModel` 或“从默认模型推断可用视觉模型 + 有 auth”
  - 若主模型本身具备 vision 且 prompt 里的图片会自动注入，tool description 会提示“只有当图片不在用户消息里时才用”
  - sandbox 模式不允许远程 URL（防数据外流/绕过网络策略）
- **入参（schema）**：
  - `image: string`（必填）：图片路径或 URL（支持 file path / `file://` / `data:` / `http(s)`；sandbox 下禁止远程 URL）
  - `prompt?: string`：分析提示（默认 `"Describe the image."`）
  - `model?: string`：视觉模型覆盖（`provider/modelId`）
  - `maxBytesMb?: number`：最大文件大小（MB）
- **出参**：`AgentToolResult`
  - `content[0].text`：视觉分析文本
  - `details`：`{ model, image, rewrittenFrom?, attempts? }`

## `tts`

- **功能**：文本转语音，返回 `MEDIA:` 路径（某些渠道会加 `[[audio_as_voice]]` 提示作为语音气泡发送）。
- **来源文件**：`openclaw/src/agents/tools/tts-tool.ts`
- **关键点**：提示“Copy the MEDIA line exactly”（对模型是强约束，避免路径被改写）
- **入参（schema）**：
  - `text: string`（必填）：要转换的文本
  - `channel?: string`：渠道（用于决定是否用 `[[audio_as_voice]]`）
- **出参**：`AgentToolResult`
  - `content[0].text`：`MEDIA:<audioPath>` 或 `[[audio_as_voice]]\nMEDIA:<audioPath>`
  - `details: { audioPath, provider, error? }`

## `cron`

- **功能**：管理 gateway cron jobs 与 wake events（提醒/定时任务）。
- **来源文件**：`openclaw/src/agents/tools/cron-tool.ts`
- **关键点**：
  - schema 故意做成“扁平对象 + runtime 校验”，避免 provider JSON Schema 兼容问题（嵌套 union）
  - `wake` 支持 mode：`now` / `next-heartbeat`
  - `add` 支持把最近消息摘要注入到 reminder 文本（`contextMessages`）
- **入参（schema，扁平对象）**：
  - `action: "status" | "list" | "add" | "update" | "remove" | "run" | "runs" | "wake"`（必填）
  - 通用：`gatewayUrl?`, `gatewayToken?`, `timeoutMs?`（默认约 60s）
  - `list`：`includeDisabled?: boolean`（默认 `false`）
  - `add`：`job: object`（必填，见 gateway cron schema）、`contextMessages?: number`（0-10，默认 `0`）
  - `update/remove/run/runs`：`jobId?: string`（必填；也兼容 `id?`）、`patch?: object`（update 必填）
  - `wake`：`text: string`（必填）、`mode?: "now" | "next-heartbeat"`（默认 `"next-heartbeat"`）
- **出参**（按 action）：
  - `status`：对象（enabled/storePath 等）
  - `list`：`{ jobs: CronJob[] }`
  - `add/update`：返回创建/更新后的 CronJob（含 `id` 与 schedule/payload/state）
  - `remove`：`{ ok: true }`
  - `run`：运行结果对象
  - `runs`：`{ entries: [...] }`（历史记录）
  - `wake`：`{ ok: true }`

## `gateway`

- **功能**：gateway 就地重启、读/写配置、运行更新（in-place）。
- **来源文件**：`openclaw/src/agents/tools/gateway-tool.ts`
- **关键点**：
  - `restart` 默认禁用，需要 `commands.restart=true`
  - `config.patch` 用于“安全的部分更新”（merge），`config.apply` 用于“替换整份配置”（风险更高）
  - schema 同样采用扁平对象（避免 top-level anyOf/oneOf 触发 provider 拒绝）
- **入参（schema，扁平对象）**：
  - `action: "restart" | "config.get" | "config.schema" | "config.apply" | "config.patch" | "update.run"`（必填）
  - `restart`：`delayMs?`、`reason?`（<=200 chars）
  - `config.apply/config.patch`：
    - `raw: string`（必填）：配置 JSON 字符串
    - `baseHash?: string`：冲突检测基础 hash（不传会先 `config.get`）
    - `sessionKey?`、`note?`、`restartDelayMs?`
  - `update.run`：`sessionKey?`、`note?`、`restartDelayMs?`（默认超时约 20 分钟）
  - 通用：`gatewayUrl?`, `gatewayToken?`, `timeoutMs?`
- **出参**（按 action）：
  - `restart`：`{ scheduled: boolean, delayMs?, reason? }`
  - `config.get`：`{ ok: true, result: { hash?, raw?, ... } }`
  - `config.schema`：`{ ok: true, result: <JSON Schema> }`
  - `config.apply/config.patch`：`{ ok: true, result: { hash: string, ... } }`
  - `update.run`：`{ ok: true, result: <update结果> }`

