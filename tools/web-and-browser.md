# Tools Category: Web（web_search / web_fetch）& Browser

一句话定位：OpenClaw 把“外部世界”分成两类访问方式：轻量抓取（`web_search/web_fetch`）与重交互自动化（`browser`）。前者强调 **缓存、内容包装、SSRF 防护**；后者强调 **profile/refs/同 tab 连续性** 以及 **可路由到 node browser proxy**。

## `web_search`

- **功能**：实时网页搜索。
- **来源文件**：`openclaw/src/agents/tools/web-search.ts`（`createWebSearchTool()`）
- **provider**：
  - Brave Search API（默认）
  - Perplexity（direct 或经 OpenRouter）——返回“合成回答 + citations”
- **关键特性**：
  - 缓存：内存 cache + TTL（避免重复调用）
  - Key 缺失时返回结构化错误提示（含 docs 链接）
  - Brave freshness 支持（`pd/pw/pm/py` 或 `YYYY-MM-DDtoYYYY-MM-DD`）
- **用途建议**：
  - 想快速扩展候选链接：`web_search`
  - 想要“带引用的合成答案”（且已配置 Perplexity/OpenRouter）：选 perplexity provider
- **入参（schema）**：
  - `query: string`（必填）：搜索关键词
  - `count?: number`：返回结果数量（1-10，默认 `5`）
  - `country?: string`：国家码（默认 `"US"`，也可 `"ALL"` 等）
  - `search_lang?: string`：搜索语言（ISO 语言码）
  - `ui_lang?: string`：UI 语言（ISO 语言码）
  - `freshness?: string`：时间过滤（Brave 专用）
    - `pd`（24h）/`pw`（7d）/`pm`（30d）/`py`（1y）
    - 或日期范围：`YYYY-MM-DDtoYYYY-MM-DD`
- **出参**（按 provider 分支）：
  - **Brave**：对象 `{ query, provider:"brave", count, tookMs, results[], cached? }`
    - `results[]`: `{ title, url, description, published?, siteName? }`
  - **Perplexity**：对象 `{ query, provider:"perplexity", model, tookMs, content, citations[], cached? }`

## `web_fetch`

- **功能**：抓取 URL 并抽取可读内容（HTML → markdown/text），适合“无需交互”的页面读取。
- **来源文件**：`openclaw/src/agents/tools/web-fetch.ts`（`createWebFetchTool()`）
- **关键特性**：
  - **SSRF guard**：通过 `fetchWithSsrFGuard` 限制内网/危险跳转（安全底线）
  - **Readability 抽取**：HTML 主内容提取（可配置关闭）
  - **Firecrawl 兜底**：当直抓失败或 Readability 无内容时可用 Firecrawl（需 key）
  - **内容包装**：用 `wrapWebContent/wrapExternalContent` 标注“外部内容”，并严格截断到 `maxChars` cap
  - 缓存：URL+extractMode+maxChars 级别缓存
- **适用场景**：
  - 文档/博客/README 快速提取：`web_fetch`
  - JS-heavy/需要登录/需要点击：优先用 `browser`
- **入参（schema）**：
  - `url: string`（必填）：HTTP/HTTPS URL
  - `extractMode?: "markdown" | "text"`：提取模式（默认 `"markdown"`）
  - `maxChars?: number`：最大返回字符数（默认 `50000`，且受 `tools.web.fetch.maxCharsCap` 上限约束）
- **出参**：对象（文本已被外部内容包装，并可能截断）
  - `url` / `finalUrl` / `status` / `contentType`
  - `title?`
  - `extractMode` / `extractor`（`readability`/`firecrawl`/`json`/`raw`）
  - `truncated` / `length` / `rawLength` / `wrappedLength`
  - `fetchedAt` / `tookMs`
  - `text`（提取后的正文）
  - `warning?`（例如 Firecrawl 提示）
  - `cached?`

## `browser`

- **功能**：控制 OpenClaw 管理的浏览器（tabs/snapshot/act/screenshot 等），用于 UI 自动化与 JS-heavy 页面。
- **来源文件**：`openclaw/src/agents/tools/browser-tool.ts`（`createBrowserTool()`）
- **关键概念**：
  - **profiles**：
    - `profile="chrome"`：走浏览器扩展 relay takeover（控制用户现有 Chrome tab）
    - `profile="openclaw"`：隔离的 openclaw-managed 浏览器
    - 规则：用户提到“Chrome extension / Browser Relay / attach tab / toolbar button”时，强制用 `profile="chrome"`（源码提示词写死）
  - **refs 与连续性**：
    - 先 `snapshot` 拿 ref（例如 `e12`）再 `act`
    - 尽量在同一个 tab 上连续操作：复用 snapshot 返回的 `targetId`
    - `refs="aria"` 更稳定（aria-ref ids），默认 role refs 更依赖语义/角色
  - **node browser proxy**：
    - 若连接了 browser-capable node，工具可能自动路由到 node；也可以 `target="node"` + `node=<id|name>` 固定
    - policy 可禁用 node proxy（`gateway.nodes.browser.mode=off`）
  - **sandbox/host**：
    - 有 sandbox bridge 时默认 target=sandbox，否则默认 host
    - sandbox policy 可以禁用 host browser control

- **入参（schema）**：
  - **通用字段**（所有 action 可用）：
    - `action: string`（必填）：操作类型（见下方常用 action）
    - `target?: "sandbox" | "host" | "node"`：浏览器位置（默认按 runtime 决定）
    - `node?: string`：当 `target="node"` 指定 node（id/name）
    - `profile?: "chrome" | "openclaw"`：浏览器 profile
    - `targetId?: string`：tab id（尽量复用）
  - **常用 action（以及额外字段）**：
    - `tabs`：列 tabs
    - `open`：需要 `targetUrl: string`（必填）
    - `navigate`：需要 `targetUrl: string`（必填），可带 `targetId`
    - `snapshot`（最常用）：
      - `snapshotFormat?: "ai" | "aria"`（默认 `"ai"`）
      - `refs?: "role" | "aria"`（默认 `"role"`；`aria` 更稳）
      - `maxChars?: number`（AI 格式，默认 `50000`）
      - `interactive?`, `compact?`, `depth?`, `selector?`, `frame?`, `limit?`
      - `labels?: boolean`：是否生成带标签截图（AI 格式）
    - `screenshot`：
      - `fullPage?: boolean`
      - `ref?: string` 或 `element?: string`
      - `type?: "png" | "jpeg"`（默认 `"png"`）
    - `pdf`：保存 PDF（返回 path）
    - `dialog`：`accept?: boolean`（默认 `true`），`promptText?: string`
    - `upload`：`paths: string[]`（必填）+ `ref/inputRef/element` 三选一定位输入框
    - `act`（最常用）：`request: object`（必填）
      - `request.kind`：`click/type/press/hover/drag/select/fill/resize/wait/evaluate/close`
      - 典型字段：
        - click/type/hover：`ref: string`（必填）；type 还需 `text: string`
        - press：`key: string`
        - drag：`startRef/endRef: string`
        - wait：`timeMs?`/`selector?`/`url?`/`loadState?`/`timeoutMs?`
        - evaluate：`fn: string`（必填），`ref?`
- **出参（按 action）**：
  - `tabs`：`{ tabs: Array<{ targetId, title, url }> }`
  - `open`/`navigate`：`{ ok: true, targetId, url }`
  - `snapshot`：
    - AI：`{ ok:true, format:"ai", targetId, url, snapshot: string, refs?, stats?, truncated?, labels?, imagePath? }`
    - ARIA：`{ ok:true, format:"aria", targetId, url, nodes: Array<{ ref, role, name, value?, description?, depth, ... }> }`
  - `screenshot`/`pdf`：`{ ok:true, path, targetId, url }`
  - `act`：`{ ok:true, targetId, url, result }`

## 参考文档（工具目录）

OpenClaw 官方 tools 目录有更完整的参数列表（但研究笔记以源码 description/schema 为主）：

- `openclaw/docs/tools/index.md`

