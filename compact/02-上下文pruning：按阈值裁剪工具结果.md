# 02 上下文 pruning：按阈值裁剪“可裁剪的工具结果”

这部分对应你听说的第一种机制：**总上下文到一定阈值，会对工具返回进行裁剪**。在 OpenClaw 里，这个机制叫 **context pruning**，实现为 Pi 扩展（extension），会在构建 prompt 的“context 阶段”直接改写会话消息列表。

## 1) 触发方式：在 `context` 事件里裁剪

- 扩展入口：`openclaw/src/agents/pi-extensions/context-pruning/extension.ts`
- 核心行为：当 runtime 开启且满足 TTL 条件时，对 `event.messages` 执行 `pruneContextMessages()` 并返回新的 messages。

### cache-ttl 模式（避免每次都裁剪）

默认支持的模式是 `cache-ttl`：

- 当 `mode="cache-ttl"` 时，只有“距离上次裁剪超过 TTL”才会再次裁剪（`runtime.lastCacheTouchAt`）。
- TTL 由配置 `agents.defaults.contextPruning.ttl`（duration string）控制，解析逻辑见 `settings.ts`。

## 2) 阈值：按“上下文占窗口比例”触发 softTrim / hardClear

`pruner.ts` 用**字符数**近似 token（`CHARS_PER_TOKEN_ESTIMATE = 4`），估算当前上下文占用比例：

- 估算窗口大小：`charWindow = contextWindowTokens * 4`
- 估算上下文大小：对每条 message 估算字符数（文本长度；工具参数 JSON；思考文本；图片用常量 `IMAGE_CHAR_ESTIMATE=8000` 估算）
- 触发阈值（默认值在 `settings.ts`）：
  - **softTrimRatio = 0.3**：当 `totalChars/charWindow >= 0.3`，开始对“可裁剪 toolResult”做**软裁剪**
  - **hardClearRatio = 0.5**：当 `totalChars/charWindow >= 0.5`，进一步进入**硬清空**阶段（如果启用）

## 3) 裁剪对象：只裁剪“旧的、可裁剪、且不含图片”的 toolResult

pruner 的安全约束很明确：

- **只处理 `role === "toolResult"` 的消息**
- **只裁剪允许的工具**：`isToolPrunable()` 由 allow/deny 规则生成（`tools.ts`），配置在 `agents.defaults.contextPruning.tools.allow/deny`
- **跳过含图片的 toolResult**：`hasImageBlocks()` 为真就不裁剪（避免破坏图像上下文）

## 4) 保护尾部对话：`keepLastAssistants`

为了避免影响最近对话连贯性：

- `keepLastAssistants` 默认 3：会从末尾往前数 assistant 消息，保留这段“受保护尾部”；只裁剪更早的消息（`findAssistantCutoffIndex()`）。

## 5) Bootstrap 安全：不裁剪 first user message 之前的内容

实现上有个很关键的保护：

- **永远不裁剪 first user message 之前的任何内容**（`findFirstUserIndex()` + `pruneStartIndex`）
- 注释说明这是为了保护启动阶段的“身份/规则文件读取”（如 `SOUL.md`、`USER.md` 等）不会被裁掉。

## 6) 两级动作：softTrim（头尾保留）→ hardClear（占位符）

### softTrim：头尾截断并加注释

当单条 toolResult 的文本超过 `softTrim.maxChars`（默认 4000）：

- 保留 head（默认 1500 chars）+ tail（默认 1500 chars）
- 中间用 `...\n` 连接
- 追加注释：

`[Tool result trimmed: kept first X chars and last Y chars of Z chars.]`

### hardClear：把旧 toolResult 直接替换为占位符

hardClear 只有在满足三个条件时才会逐条清空：

- `ratio >= hardClearRatio`
- `hardClear.enabled === true`
- 可裁剪 toolResult 的总字符数 `prunableToolChars >= minPrunableToolChars`（默认 50_000）

清空后 toolResult 的 content 变为单条文本占位符（默认：`[Old tool result content cleared]`）。

## 7) 配置入口（schema）

配置项在 `openclaw/src/config/zod-schema.agent-defaults.ts` 的 `agents.defaults.contextPruning` 下，主要包括：

- `mode`: `"off" | "cache-ttl"`
- `ttl`
- `keepLastAssistants`
- `softTrimRatio` / `hardClearRatio`
- `minPrunableToolChars`
- `tools.allow/deny`
- `softTrim.{maxChars, headChars, tailChars}`
- `hardClear.{enabled, placeholder}`

