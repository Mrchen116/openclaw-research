# Tools Category: Filesystem（OpenClaw）

一句话定位：OpenClaw 的文件类工具一部分来自 `@mariozechner/pi-coding-agent`（`read/write/edit` 等），但会被 OpenClaw 包装以适配不同模型习惯（尤其是 Claude Code 参数命名），并在 sandbox 场景下加上路径护栏；另外 `apply_patch` 是 OpenClaw 自研实现（可选开启）。

## `read`

- **功能**：读取文件内容；遇到图片会返回 image block，并做 MIME 校验与图片体积清洗。
- **为什么重要**：OpenClaw 专门做了“读图结果归一化 + 图片清洗”，避免 provider 因 payload 过大/格式不一致而失败。
- **来源文件（包装）**：`openclaw/src/agents/pi-tools.read.ts`（`createOpenClawReadTool()` / `createSandboxedReadTool()`）
- **来源库（底层）**：`@mariozechner/pi-coding-agent`（`createReadTool()`）
- **关键兼容点**：
  - 支持 `file_path` → `path` 参数别名（给 Claude Code 习惯用法兜底）
  - 会校验必填参数组（避免模型反复 tool-call loop）
- **入参**：
  - `path: string`（必填）：文件路径
  - `file_path?: string`：`path` 的别名（Claude Code 兼容）
  - `offset?: number`：起始行号（0-based）
  - `limit?: number`：读取行数
- **出参**：`AgentToolResult`
  - `content: Array<...>`
    - 文本：`{ type: "text", text: string }`
    - 图片：`{ type: "image", data: string, mimeType: string }`（base64）
  - `details?: object`：可选元数据

## `write`

- **功能**：写入/覆盖文件。
- **来源文件（装配/兼容）**：`openclaw/src/agents/pi-tools.ts`、`openclaw/src/agents/pi-tools.read.ts`
- **关键兼容点**：
  - 参数兼容：`file_path` → `path`
  - schema 兼容：为 Claude Code 增加 alias 字段（避免模型填错参数名）
- **sandbox 行为**：在 sandbox workspace 且允许写时，会使用 `createSandboxedWriteTool()` 并加路径护栏（禁止越出 sandboxRoot）。
- **入参**：
  - `path: string`（必填）：文件路径
  - `file_path?: string`：`path` 的别名（Claude Code 兼容）
  - `content: string`（必填）：要写入的内容（覆盖写）
- **出参**：`AgentToolResult`
  - `content: [{ type: "text", text: string }]`：成功/失败提示文本
  - `details?: object`：可选元数据

## `edit`

- **功能**：对文件做精确字符串替换式编辑（old/new 文本）。
- **来源文件（装配/兼容）**：`openclaw/src/agents/pi-tools.ts`、`openclaw/src/agents/pi-tools.read.ts`
- **关键兼容点**：
  - 参数兼容：`old_string/new_string/file_path` → `oldText/newText/path`
  - 必填参数组检查：避免“缺参数导致的无限重试”
- **sandbox 行为**：同 `write`，会加路径护栏。
- **入参**：
  - `path: string`（必填）：文件路径
  - `file_path?: string`：`path` 的别名（Claude Code 兼容）
  - `oldText: string`（必填）：要替换的旧文本
  - `old_string?: string`：`oldText` 的别名（Claude Code 兼容）
  - `newText: string`（必填）：新文本
  - `new_string?: string`：`newText` 的别名（Claude Code 兼容）
  - `replaceAll?: boolean`：是否替换所有匹配（默认 `false`）
- **出参**：`AgentToolResult`
  - `content: [{ type: "text", text: string }]`：编辑结果/错误信息
  - `details?: object`：可选元数据

## `apply_patch`

- **功能**：按 `*** Begin Patch` / `*** End Patch` 的补丁格式批量增删改文件（多文件、多 chunk）。
- **来源文件**：`openclaw/src/agents/apply-patch.ts`（`createApplyPatchTool()`）
- **关键约束**：
  - 在 `createOpenClawCodingTools()` 里是 **可选** 工具：需要配置开启，并且目前对模型/provider 有 gating。
  - sandbox workspace 为只读时不会装配该工具（避免写入）。
- **装配与 gating 来源**：`openclaw/src/agents/pi-tools.ts`
- **入参（schema）**：
  - `input: string`（必填）：补丁全文（需包含 `*** Begin Patch` 与 `*** End Patch`）
- **出参**：`AgentToolResult<ApplyPatchToolDetails>`
  - `content: [{ type: "text", text: string }]`：执行摘要（A/M/D 列表）
  - `details.summary.added: string[]`：新增文件
  - `details.summary.modified: string[]`：修改文件
  - `details.summary.deleted: string[]`：删除文件

