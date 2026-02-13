# 03 上下文 compaction：摘要化与“分块压缩”

这部分对应你听说的第二种机制：**总上下文更大时，对上下文整体压缩**。在 OpenClaw 里主要通过 Pi session 的 `session.compact()` 完成（摘要化历史），并配合 safeguard 扩展做分块/兜底。

## 1) 两条“compact”路径：Pi compaction vs Gateway sessions.compact

- **Pi compaction（摘要化）**：把历史消息压缩为摘要（目标：降低 token 占用，同时保留关键信息）。
  - 关键代码：`openclaw/src/agents/compaction.ts`、`openclaw/src/agents/pi-extensions/compaction-safeguard.ts`
  - 触发入口：`/compact` 命令最终调用 `compactEmbeddedPiSession()`（`openclaw/src/auto-reply/reply/commands-compact.ts` → `openclaw/src/agents/pi-embedded-runner/compact.ts`）
- **Gateway sessions.compact（硬裁剪）**：直接把 transcript 文件截到最后 N 行（目标：快速瘦身 transcript；不是摘要）。
  - 见第 04 节单独说明（`openclaw/src/gateway/server-methods/sessions.ts`）

下面主要讨论 **Pi compaction（摘要化 + 分块压缩）**。

## 2) 分块策略：按 token 估算做 chunking / split / merge

核心工具在 `openclaw/src/agents/compaction.ts`：

- **token 估算**：`estimateTokens(message)`；并引入 `SAFETY_MARGIN = 1.2` 给不准确性留余量
- **按 token 上限切块**：`chunkMessagesByMaxTokens(messages, maxTokens)`
  - 如果单条 message token 估算值本身就 > maxTokens，会强制把当前 chunk 推出，避免 chunk 无界增长
- **按 token 份额切分**：`splitMessagesByTokenShare(messages, parts)`
  - 先估算总 tokens，再按 `total/parts` 的目标 tokens，把消息分到多个 chunk（用于“分段总结”）

### 分段总结（stages）+ 合并

`summarizeInStages()` 的策略是：

1. 如果 messages 不够多/不够长，就走 `summarizeWithFallback()`（直接总结 + 失败兜底）
2. 否则按 `parts`（默认 2）分段总结，得到多个 partial summaries
3. 再把 partial summaries 当作“新的 messages”，用额外指令 `MERGE_SUMMARIES_INSTRUCTIONS` 合并成一个 cohesive summary

## 3) 自适应 chunk ratio：消息越大，chunk 越小

`computeAdaptiveChunkRatio(messages, contextWindow)`：

- 基准：`BASE_CHUNK_RATIO = 0.4`，下限：`MIN_CHUNK_RATIO = 0.15`
- 计算平均 message tokens（乘 `SAFETY_MARGIN`），如果平均 message 占窗口比例 \(>10\%\)，就降低 chunk ratio
- 目的：避免“单条消息很大导致总结 chunk 超上下文”

## 4) 处理超大消息：> 50% context 的消息不参与总结

`isOversizedForSummary(msg, contextWindow)`：

- 如果 `estimateTokens(msg) * SAFETY_MARGIN > contextWindow * 0.5`，认为该 message 太大，无法安全总结
- 在 `summarizeWithFallback()` 的 fallback 路径中：
  - 把 oversized message 排除出总结
  - 在 summary 末尾追加类似注记：`[Large <role> (~<K> tokens) omitted from summary]`

这等价于“**局部放弃细节，保留可总结部分**”，保证 compaction 不会反过来因为超大消息而失败。

## 5) safeguard：在 compaction 前先做“历史预算裁剪”，并对被裁部分另行总结

Pi 扩展 `openclaw/src/agents/pi-extensions/compaction-safeguard.ts` 做了一个关键的“二阶段压缩”：

- **目标**：避免新内容占用太多窗口，导致历史总结本身也塞不下
- **参数**：
  - `maxHistoryShare` 默认 0.5（也可配置在 `agents.defaults.compaction.maxHistoryShare`）
  - `maxHistoryTokens = contextWindow * maxHistoryShare * SAFETY_MARGIN`
- **判定**：
  - `tokensBefore` 来自 compaction preparation
  - `summarizableTokens = tokens(messagesToSummarize) + tokens(turnPrefixMessages)`
  - `newContentTokens = tokensBefore - summarizableTokens`
  - 如果 `newContentTokens > maxHistoryTokens`：
    - 对 `messagesToSummarize` 执行 `pruneHistoryForContextShare()`：按 token share 丢弃最老的 chunk，直到落入预算
    - 然后对“被丢弃的消息列表”再做一次 `summarizeInStages()`，得到 `droppedSummary`
    - 最终把 `droppedSummary` 作为 `previousSummary` 注入主总结，让信息尽量不丢

这基本就是你说的“**更大阈值时整体压缩 + 分块压缩（先丢弃、再分块总结）**”。

## 6) compaction summary 里额外注入的信息：tool failures + 文件读写列表

safeguard 还会把“工程上下文”压缩进 summary：

- **Tool Failures**：从 `toolResult(isError=true)` 中提取失败摘要，最多 8 条，每条最多 240 chars
- **File operations**：把本轮 read/modified 文件列表追加到 summary（用 `<read-files>` / `<modified-files>` 包裹）

这是一种“把关键可恢复状态写入压缩后上下文”的技巧：即使旧 tool result 被裁掉，失败原因和文件接触面仍可追溯。

## 7) 自动触发：运行循环检测到 context overflow 时尝试 auto-compaction

在 embedded run loop 里（测试：`openclaw/src/agents/pi-embedded-runner/run.overflow-compaction.test.ts`）：

- 当模型返回类似 `request_too_large / Request size exceeds model context window` 的错误时，会认为是 **context_overflow**
- 会尝试一次 `compactEmbeddedPiSessionDirect()` 并重试运行
- 如果 compaction 失败，或 compaction 后仍 overflow，则返回错误
- 如果错误被识别为 **compaction_failure**（例如“summarization failed”导致的 overflow），则不会再尝试 auto-compaction，避免无限循环

