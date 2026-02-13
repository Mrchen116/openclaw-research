# Tools Category: Memory（memory_search / memory_get）

一句话定位：OpenClaw 的记忆工具不是“自动记忆”，而是 **显式检索**：先 `memory_search` 找相关片段，再 `memory_get` 精确拉取所需行；并且系统提示词会把它写成“回答历史问题前的 mandatory recall step”。

## `memory_search`

- **功能**：语义检索 `MEMORY.md` + `memory/*.md`（可选含会话转录），返回 top snippets（路径 + 行号）。
- **来源文件**：`openclaw/src/agents/tools/memory-tool.ts`（`createMemorySearchTool()`）
- **描述（源码）**：明确写成 “Mandatory recall step … before answering questions about prior work, decisions, dates, people, preferences, or todos”
- **入参（schema）**：
  - `query: string`（必填）：检索 query
  - `maxResults?: number`：最大结果数
  - `minScore?: number`：最小相似度阈值
- **可用性 gating**：
  - 需要 config 存在
  - 需要 `resolveMemorySearchConfig(cfg, agentId)` 返回 true（否则工具不出现）
- **引用（citations）模式**：
  - `cfg.memory.citations = on|off|auto`
  - auto：默认 direct chat 才加 `Source: path#Lx-Ly`，群聊/频道默认抑制（减少泄露风险）
- **出参**：`AgentToolResult`
  - `content[0].text`：JSON 字符串（通常是搜索结果的摘要/序列化）
  - `details.results: Array<MemorySearchResult>`（常用字段）：
    - `path: string`：相对路径（如 `MEMORY.md`、`memory/todos.md`）
    - `startLine: number`（1-based）
    - `endLine: number`（1-based）
    - `score: number`
    - `snippet: string`
    - `source: "memory" | "sessions"`
    - `citation?: string`：形如 `MEMORY.md#L10-L15`
  - `details.citations: "on" | "off" | "auto"`：当前引用模式
  - 出错/禁用时可能包含：`details.disabled=true`、`details.error?`

## `memory_get`

- **功能**：按文件与行范围读取小片段（避免把整份记忆塞进上下文）。
- **来源文件**：同上（`createMemoryGetTool()`）
- **入参（schema）**：
  - `path: string`（必填）：记忆文件相对路径（`MEMORY.md` 或 `memory/*.md`）
  - `from?: number`：起始行号（1-based）
  - `lines?: number`：读取行数
- **出参**：`AgentToolResult`
  - `content[0].text`：JSON 字符串
  - `details: { path: string, text: string }`
  - 出错/禁用时可能包含：`details.disabled=true`、`details.error?`

## 系统提示词中的位置（为什么它影响行为）

当且仅当工具列表里存在 `memory_search/memory_get` 且 promptMode=full 时，系统提示词会出现 `## Memory Recall` 段落，要求：

- 回答涉及“之前工作/决策/偏好/todos”等问题前，必须先 search 再 get

来源：`openclaw/src/agents/system-prompt.ts`（`buildMemorySection()`）

