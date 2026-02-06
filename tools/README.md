# OpenClaw Tools（研究笔记索引）

一句话定位：OpenClaw 的工具体系由三层组成：**基础 coding tools**（来自 pi-coding-agent 且会被 OpenClaw 包装）、**OpenClaw 原生工具**（browser/canvas/nodes/message/cron/...）、以及 **插件工具**（extensions/plugins 注册的额外 tool）。

## 1. 工具“装配入口”（决定工具清单）

- 主装配：`openclaw/src/agents/pi-tools.ts`
  - `createOpenClawCodingTools()`：拼装 coding tools + `exec/process/apply_patch` + channel dock tools + OpenClaw 原生工具 + 插件工具
- OpenClaw 原生工具集合：`openclaw/src/agents/openclaw-tools.ts`（`createOpenClawTools()`）
- 插件工具装载：`openclaw/src/plugins/tools.ts`（`resolvePluginTools()`）

## 2. 工具“可不可用”（policy 过滤）

- tool group/profile/allow/deny：`openclaw/src/agents/tool-policy.ts`
- policy 解析与合并（含 sub-agent deny）：`openclaw/src/agents/pi-tools.policy.ts`
- 文档解释（工具目录与参数简表）：`openclaw/docs/tools/index.md`

## 3. 本目录笔记清单

- `policy.md`：工具组/工具 profile/allow+deny/插件工具 allowlist 的语义
- `filesystem.md`：`read/write/edit/apply_patch`（含 Claude 参数兼容包装）
- `runtime.md`：`exec/process`（后台会话、审批、sandbox/host/node）
- `web-and-browser.md`：`web_search/web_fetch/browser`（外部内容包装、SSR F guard、浏览器 profile/refs）
- `messaging-and-sessions.md`：`message` 与 `sessions_*`、`session_status`、`agents_list`
- `memory.md`：`memory_search/memory_get`（何时出现、引用模式）
- `ui-and-nodes.md`：`canvas/nodes/image/tts/cron/gateway`（以及各自的用途与关键约束）

