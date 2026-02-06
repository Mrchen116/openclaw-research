# OpenClaw Agents（研究笔记索引）

一句话定位：按你在 `opencode-research` 的写法，这里每一篇都是“一个 agent 一个 md”，并且固定包含：

- `## 1. 身份与系统提示词 (Identity & Prompt)`（按顺序把系统提示词整篇提炼重点）
- `## 2. 工具系统 (可调用工具)`（这个 agent 能用哪些工具，哪些是条件出现/被策略裁掉）
- `## 3. 可调用 Sub-agent (含用途)`（能否 spawn 子代理、如何约束）
- `## 4. Hook (生命周期钩子与作用)`
- `## 5. Skills (可加载技能与作用)`

## 本目录笔记清单（每 agent 一篇）

- `main.md`：OpenClaw 主 Agent（主会话 / `PromptMode=full`）
- `subagent.md`：OpenClaw 子 Agent（sub-agent 会话 / `PromptMode=minimal` + 默认工具 deny）

## 参考：这些 agent 的 prompt/权限从哪里来（权威来源）

- 系统提示词拼装：`openclaw/src/agents/system-prompt.ts`（`buildAgentSystemPrompt()`）
- 嵌入式入口：`openclaw/src/agents/pi-embedded-runner/system-prompt.ts`（`buildEmbeddedSystemPrompt()`）
- 工具装配与过滤：`openclaw/src/agents/pi-tools.ts` + `openclaw/src/agents/pi-tools.policy.ts` + `openclaw/src/agents/tool-policy.ts`
- 子代理 spawn：`openclaw/src/agents/tools/sessions-spawn-tool.ts` + `openclaw/src/agents/subagent-registry.ts`
- Hooks：`openclaw/docs/hooks.md` + `openclaw/src/agents/pi-tools.before-tool-call.ts`
- Skills：`openclaw/docs/tools/skills.md` + `openclaw/src/agents/skills/workspace.ts`

