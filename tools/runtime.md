# Tools Category: Runtime（exec / process）

一句话定位：OpenClaw 用 `exec` 执行命令、用 `process` 管理后台命令会话；两者组合解决“长命令/交互式命令/后台轮询/可控终止”，并且在 gateway/node 上有更严格的安全护栏（审批 + allowlist + 环境变量清洗）。

## `exec`

- **功能**：执行 shell 命令；支持 PTY；支持 yield/background 让长任务转后台。
- **来源文件**：`openclaw/src/agents/bash-tools.exec.ts`（`createExecTool()`）
- **描述（源码）**：强调 `yieldMs/background` + 用 `process` 继续；TTY 场景用 `pty=true`。
- **关键参数（schema）**：
  - `command`（必填）
  - `workdir`、`env`
  - `yieldMs`（多少 ms 后自动 background，默认 10s）
  - `background`（立即 background）
  - `timeout`（秒；超时 kill）
  - `pty`（bool；需要 TTY 的 CLI）
  - `host`：`sandbox | gateway | node`
  - `security`：`deny | allowlist | full`
  - `ask`：`off | on-miss | always`
  - `node`：当 `host=node` 指定目标 node
  - `elevated`：在允许时走 host=gateway 且可把 security 提升到 full（强 gated）
- **关键护栏（代码层面）**：
  - **host 执行的 env 清洗**：禁止 `LD_*`、`DYLD_*`、`NODE_OPTIONS` 等注入类环境变量；并禁止自定义 `PATH`（防二进制劫持）
    - 来源：`openclaw/src/agents/bash-tools.exec.ts`（`validateHostEnv()`）
  - **审批与 allowlist**：gateway/node 执行会走审批/allowlist 逻辑（`ask` 与 `security` 共同决定是否需要审批）
    - 来源：`openclaw/src/agents/bash-tools.exec.ts`（`requiresExecApproval` 相关分支）
- **出参要点**：
  - 同步完成：返回聚合输出
  - 被 background：返回 `status:"running"` + `sessionId`（后续用 `process`）
  - 需要审批：返回 `status:"approval-pending"` + `approvalId/approvalSlug`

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

## 组合语义（为什么要成对出现）

- `exec` 负责“启动/输出/后台化/审批”
- `process` 负责“持续控制与收尾”

并且 `exec` 在系统提示词中会明确写出：后台后用 `process` 继续（这是对模型的强引导）。
来源：`openclaw/src/agents/system-prompt.ts`（Tooling 段落的 core tool summaries + 文本提示）

