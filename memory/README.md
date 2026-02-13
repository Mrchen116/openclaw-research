# OpenClaw 记忆机制速记

本目录汇总我关心的 OpenClaw 记忆机制：写入时机、存储路径、内容范围、索引与同步。

## 三种可被召回的记忆（按类型）

### A) 长期记忆：`MEMORY.md`

**路径**：工作区根目录 `MEMORY.md`  
**什么时候存**：
- 明确要求“记住这个”时写入
- 日常回顾提炼后写入  
**存什么**：决策、偏好、持久性事实  
**索引/同步**：被 `memory_search` 语义检索；监视文件变更后标记索引为脏并异步同步  

原文片段（`openclaw/docs/zh-CN/concepts/memory.md`）：
```
- `MEMORY.md`（可选）
  - 精心整理的长期记忆。
  - **仅在主要的私人会话中加载**（绝不在群组上下文中加载）。
```
```
- 决策、偏好和持久性事实写入 `MEMORY.md`。
- 日常笔记和运行上下文写入 `memory/YYYY-MM-DD.md`。
- 如果有人说"记住这个"，就写下来（不要只保存在内存中）。
```

原文片段（`openclaw/docs/zh-CN/reference/templates/AGENTS.md`）：
```
- 记录重要事件、想法、决策、观点、经验教训
- 这是你精心整理的记忆 — 提炼的精华，而非原始日志
- 随着时间推移，回顾你的每日文件并将值得保留的内容更新到 MEMORY.md
```

原文片段（`openclaw/docs/zh-CN/concepts/memory.md`）：
```
- 新鲜度：监视器监视 `MEMORY.md`、`memory/` 和 `memorySearch.extraPaths`，标记索引为脏（去抖动 1.5 秒）。
- 同步在会话开始时、搜索时或按间隔安排，并异步运行。
```

---

### B) 每日记忆：`memory/YYYY-MM-DD.md`

**路径**：工作区 `memory/` 目录下的日期文件  
**什么时候存**：
- 当天运行上下文与原始记录
- 自动压缩前的“记忆刷新”提示  
**存什么**：日常笔记、运行上下文  
**索引/同步**：同上（纳入 `memory_search`，watch + 异步同步）

原文片段（`openclaw/docs/zh-CN/concepts/memory.md`）：
```
- `memory/YYYY-MM-DD.md`
  - 每日日志（仅追加）。
  - 在会话开始时读取今天和昨天的内容。
```

原文片段（`openclaw/src/auto-reply/reply/memory-flush.ts`）：
```
export const DEFAULT_MEMORY_FLUSH_PROMPT = [
  "Pre-compaction memory flush.",
  "Store durable memories now (use memory/YYYY-MM-DD.md; create memory/ if needed).",
  `If nothing to store, reply with ${SILENT_REPLY_TOKEN}.`,
].join(" ");
```

---

### C) 会话记忆：`sessions/*.jsonl`（实验性召回）

**路径**：`~/.openclaw/agents/<agentId>/sessions/*.jsonl`  
**什么时候存**：会话运行时由 `SessionManager` 追加写入（自动）  
**存什么**：用户/助手/工具消息的会话记录  
**索引/同步**：实验性 `sessionMemory` 打开后，按增量阈值异步索引进 `memory_search`

原文片段（`openclaw/docs/zh-CN/concepts/memory.md`）：
```
- 会话索引是**选择加入**的（默认关闭）。
- 会话更新被去抖动并在超过增量阈值后**异步索引**（尽力而为）。
- 会话日志存储在磁盘上（`~/.openclaw/agents/<agentId>/sessions/*.jsonl`）。
```

原文片段（`openclaw/docs/zh-CN/concepts/memory.md`）：
```
agents: {
  defaults: {
    memorySearch: {
      experimental: { sessionMemory: true },
      sources: ["memory", "sessions"]
    }
  }
}
```

原文片段（`openclaw/src/config/sessions/transcript.ts`）：
```
const sessionManager = SessionManager.open(sessionFile);
sessionManager.appendMessage({
  role: "assistant",
  content: [{ type: "text", text: mirrorText }],
  ...
});
```

## 记忆检索机制（memory_search / memory_get）

- **memory_search**：语义检索 `MEMORY.md` + `memory/*.md`（可选会话转录）。
- **memory_get**：按路径 + 行号读取小片段。
- 系统提示要求：回答“之前工作/决策/偏好/todos”等问题前，先 search 再 get。

原文片段（`openclaw/src/agents/system-prompt.ts`）：
```
Before answering anything about prior work, decisions, dates, people, preferences, or todos:
run memory_search on MEMORY.md + memory/*.md; then use memory_get to pull only the needed lines.
```

## 相关材料

- 本目录中的 `memory.md`：来自 `openclaw-research/tools/memory.md` 的拷贝
- `openclaw/docs/zh-CN/concepts/memory.md`
- `openclaw/docs/zh-CN/reference/templates/AGENTS.md`
