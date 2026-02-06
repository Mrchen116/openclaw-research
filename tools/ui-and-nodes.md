# Tools Category: UI / Nodes / Automation（canvas / nodes / image / tts / cron / gateway）

一句话定位：这些工具让 OpenClaw 从“纯文本代理”变成“能操作设备、能呈现 UI、能定时唤醒、能自我运维”的个人助手。它们的共同点是：**输出往往是 MEDIA/FILE 路径或 gateway RPC 的结构化结果**，并且多数工具通过 `node.invoke` / gateway RPC 间接实现。

## `canvas`

- **功能**：控制节点 Canvas（present/hide/navigate/eval/snapshot/A2UI）。
- **来源文件**：`openclaw/src/agents/tools/canvas-tool.ts`（`createCanvasTool()`）
- **关键动作**：`present`, `hide`, `navigate`, `eval`, `snapshot`, `a2ui_push`, `a2ui_reset`
- **输出特征**：
  - `snapshot` 会写临时文件并返回 image block（通常带 `MEDIA:<path>`）
  - `a2ui_push` 支持直接传 `jsonl` 或 `jsonlPath`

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

## `image`

- **功能**：用配置的视觉模型分析图片（文件路径/URL/data URL）。
- **来源文件**：`openclaw/src/agents/tools/image-tool.ts`（`createImageTool()`）
- **关键点**：
  - tool 是否出现取决于 `agents.defaults.imageModel` 或“从默认模型推断可用视觉模型 + 有 auth”
  - 若主模型本身具备 vision 且 prompt 里的图片会自动注入，tool description 会提示“只有当图片不在用户消息里时才用”
  - sandbox 模式不允许远程 URL（防数据外流/绕过网络策略）

## `tts`

- **功能**：文本转语音，返回 `MEDIA:` 路径（某些渠道会加 `[[audio_as_voice]]` 提示作为语音气泡发送）。
- **来源文件**：`openclaw/src/agents/tools/tts-tool.ts`
- **关键点**：提示“Copy the MEDIA line exactly”（对模型是强约束，避免路径被改写）

## `cron`

- **功能**：管理 gateway cron jobs 与 wake events（提醒/定时任务）。
- **来源文件**：`openclaw/src/agents/tools/cron-tool.ts`
- **关键点**：
  - schema 故意做成“扁平对象 + runtime 校验”，避免 provider JSON Schema 兼容问题（嵌套 union）
  - `wake` 支持 mode：`now` / `next-heartbeat`
  - `add` 支持把最近消息摘要注入到 reminder 文本（`contextMessages`）

## `gateway`

- **功能**：gateway 就地重启、读/写配置、运行更新（in-place）。
- **来源文件**：`openclaw/src/agents/tools/gateway-tool.ts`
- **关键点**：
  - `restart` 默认禁用，需要 `commands.restart=true`
  - `config.patch` 用于“安全的部分更新”（merge），`config.apply` 用于“替换整份配置”（风险更高）
  - schema 同样采用扁平对象（避免 top-level anyOf/oneOf 触发 provider 拒绝）

