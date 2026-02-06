# OpenClaw 工具策略（Tool Policy）笔记

一句话定位：OpenClaw 的“工具清单”不是静态表，而是 **装配后再按多层 policy 过滤** 的结果；系统提示词里看到的工具名，等于“最终允许调用”的工具名集合。

## 1. 工具分组（`group:*`）

OpenClaw 定义了一批工具组，用于 allow/deny 快速写策略：

- `group:memory`：`memory_search`, `memory_get`
- `group:web`：`web_search`, `web_fetch`
- `group:fs`：`read`, `write`, `edit`, `apply_patch`
- `group:runtime`：`exec`, `process`
- `group:sessions`：`sessions_list`, `sessions_history`, `sessions_send`, `sessions_spawn`, `session_status`
- `group:ui`：`browser`, `canvas`
- `group:automation`：`cron`, `gateway`
- `group:messaging`：`message`
- `group:nodes`：`nodes`
- `group:openclaw`：OpenClaw 原生工具全集（不含插件工具）

权威来源：`openclaw/src/agents/tool-policy.ts`（`TOOL_GROUPS`）

## 2. 工具 profile（预设 allowlist）

OpenClaw 内置 profile（在策略应用早期阶段生效）：

- `minimal`：只允许 `session_status`
- `coding`：允许 `group:fs`, `group:runtime`, `group:sessions`, `group:memory`, `image`
- `messaging`：允许 `group:messaging`, `sessions_list`, `sessions_history`, `sessions_send`, `session_status`
- `full`：不限制（等同不设置 profile）

权威来源：`openclaw/src/agents/tool-policy.ts`（`TOOL_PROFILES`）

## 3. 多层 policy 合并（从“宽”到“窄”逐层收敛）

工具在 `createOpenClawCodingTools()` 里完成装配后，会按多层策略依次过滤，典型层级包括：

- profile / provider-profile（基础 allowlist）
- 全局 `tools.allow/deny` 与 `tools.byProvider`
- per-agent `agents.list[].tools` 与 `agents.list[].tools.byProvider`
- group/channel policy（群/频道级别）
- sandbox policy（如果在 sandbox runtime）
- sub-agent policy（如果是 sub-agent session）

权威来源：`openclaw/src/agents/pi-tools.ts`（`createOpenClawCodingTools()` 的 `filterToolsByPolicy` 链）

## 4. 子代理默认 deny（安全护栏）

子代理默认 deny 一组工具（避免把“会话编排/运维/记忆检索”下放到 worker）：

权威来源：`openclaw/src/agents/pi-tools.policy.ts`（`DEFAULT_SUBAGENT_TOOL_DENY`）

## 5. 插件工具（plugins/extensions）与 allowlist 陷阱

插件工具通过 `resolvePluginTools()` 动态加载（并记录 tool 的 `pluginId` 元数据）。

两个关键点：

- **可选插件工具**：如果插件 tool 标为 optional，则只有当 allowlist 命中 tool 名 / pluginId / `group:plugins` 时才会加载
  - 来源：`openclaw/src/plugins/tools.ts`（`isOptionalToolAllowed`）
- **纯插件 allowlist 的“剥离”规则**：如果用户的 allowlist 只写了插件工具（没有任何 core tool 命中），OpenClaw 会忽略该 allowlist，避免“误伤核心工具全部被禁用”
  - 来源：`openclaw/src/agents/tool-policy.ts`（`stripPluginOnlyAllowlist()`）与 `openclaw/src/agents/pi-tools.ts`（log warn + expand）

## 6. Owner-only 工具（按发送者身份裁剪）

存在一类工具只允许 owner sender（例如 `whatsapp_login`）：

- owner 发送者：工具保留且可用
- 非 owner：工具会被移除或执行时抛错（双保险）

权威来源：`openclaw/src/agents/tool-policy.ts`（`OWNER_ONLY_TOOL_NAMES` + `applyOwnerOnlyToolPolicy()`）

