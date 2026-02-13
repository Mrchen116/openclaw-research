# Tools Category: Runtime（exec / process）

一句话定位：OpenClaw 用 `exec` 执行命令、用 `process` 管理后台命令会话；两者组合解决“长命令/交互式命令/后台轮询/可控终止”，并且在 gateway/node 上有更严格的安全护栏（审批 + allowlist + 环境变量清洗）。

## `exec`

- **功能**：执行 shell 命令；支持 PTY；支持 yield/background 让长任务转后台。
- **来源文件**：`openclaw/src/agents/bash-tools.exec.ts`（`createExecTool()`）
- **描述（源码）**：强调 `yieldMs/background` + 用 `process` 继续；TTY 场景用 `pty=true`。
- **入参（schema）**：
  - `command: string`（必填）：要执行的 shell 命令
  - `workdir?: string`：工作目录（默认当前 cwd）
  - `env?: Record<string, string>`：环境变量（host 执行会清洗注入类变量）
  - `yieldMs?: number`：多少毫秒后自动 background（默认 `10000`）
  - `background?: boolean`：是否立即 background
  - `timeout?: number`：超时秒数（超时 kill）
  - `pty?: boolean`：是否使用伪终端（交互式 CLI/TTY 场景）
  - `host?: "sandbox" | "gateway" | "node"`：执行位置
  - `security?: "deny" | "allowlist" | "full"`：安全模式（影响 allowlist/审批）
  - `ask?: "off" | "on-miss" | "always"`：审批策略
  - `node?: string`：当 `host="node"` 时指定 node（id/name）
  - `elevated?: boolean`：是否请求提升权限（需 runtime 允许，强 gated）
- **关键护栏（代码层面）**：
  - **host 执行的 env 清洗**：禁止 `LD_*`、`DYLD_*`、`NODE_OPTIONS` 等注入类环境变量；并禁止自定义 `PATH`（防二进制劫持）
    - 来源：`openclaw/src/agents/bash-tools.exec.ts`（`validateHostEnv()`）
  - **审批与 allowlist**：gateway/node 执行会走审批/allowlist 逻辑（`ask` 与 `security` 共同决定是否需要审批）
    - 来源：`openclaw/src/agents/bash-tools.exec.ts`（`requiresExecApproval` 相关分支）
- **出参**：`AgentToolResult<ExecToolDetails>`
  - `content: [{ type: "text", text: string }]`：命令输出或状态提示
  - `details.status` 三种形态（常用字段）：
    - **同步完成**：`status: "completed" | "failed"`，`exitCode`，`durationMs`，`aggregated`，`cwd?`
    - **后台运行**：`status: "running"`，`sessionId`（后续用 `process` 管理），`pid?`，`startedAt`，`tail?`，`cwd?`
    - **需要审批**：`status: "approval-pending"`，`approvalId`，`approvalSlug`，`expiresAtMs`，`host`，`command`，`cwd?`，`nodeId?`

## `process`

- **功能**：管理后台 exec 会话（列出/轮询/抓日志/写 stdin/发按键/kill/清理）。
- **来源文件**：`openclaw/src/agents/bash-tools.process.ts`（`createProcessTool()`）
- **动作（action）**：
  - `list`：列出 running + recent finished
  - `poll`：拉取增量输出 + 是否退出
  - `log`：按 offset/limit 拉取日志切片
  - `write`：写 stdin（可 `eof`）
  - `send-keys` / `submit` / `paste`：给交互式程序喂按键/回车/粘贴
  - `kill`：终止
  - `clear` / `remove`：清理 finished 或移除会话
- **作用域（scopeKey）**：`process` 默认按 agent scope 隔离（避免看到别的 agent 的 exec 会话）。
  - 来源：`openclaw/src/agents/bash-tools.process.ts`（`isInScope`）
- **入参（schema）**：
  - `action: "list" | "poll" | "log" | "write" | "send-keys" | "submit" | "paste" | "kill" | "clear" | "remove"`（必填）
  - `sessionId?: string`：会话 ID（除 `list/clear` 外通常必填）
  - `data?: string`：`write` 的 stdin 文本
  - `eof?: boolean`：`write` 后是否关闭 stdin（默认 `false`）
  - `offset?: number`：`log` 的行偏移（用于分页）
  - `limit?: number`：`log` 的行数限制（用于分页）
  - `keys?: string[]`：`send-keys` 的按键 token 数组
  - `hex?: string[]`：`send-keys` 的十六进制字节数组
  - `literal?: string`：`send-keys` 的字面字符串
  - `text?: string`：`paste` 要粘贴的文本
  - `bracketed?: boolean`：`paste` 是否 bracketed paste（默认 `true`）
- **出参**：`AgentToolResult`
  - `content: [{ type: "text", text: string }]`：操作结果文本
  - `details`：随 action 变化（常见）：
    - `list`：`{ status:"completed", sessions:[{ sessionId, status, pid?, startedAt, runtimeMs, cwd, command, tail, exitCode?, endedAt?, ...}] }`
    - `poll`：`{ status:"running"|"completed"|"failed", sessionId, aggregated, exitCode?, ... }`
    - `log`：`{ status:"running"|"completed"|"failed", sessionId, totalLines, totalChars, truncated, exitCode?, ... }`
    - `write/send-keys/submit/paste`：`{ status:"running", sessionId, ... }`
    - `kill/remove/clear`：`{ status:"completed" | "failed", ... }`

## 组合语义（为什么要成对出现）

- `exec` 负责“启动/输出/后台化/审批”
- `process` 负责“持续控制与收尾”

并且 `exec` 在系统提示词中会明确写出：后台后用 `process` 继续（这是对模型的强引导）。
来源：`openclaw/src/agents/system-prompt.ts`（Tooling 段落的 core tool summaries + 文本提示）

