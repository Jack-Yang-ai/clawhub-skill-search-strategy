---
name: search-strategy
description: 协调多搜索引擎与双浏览器链路（BrowserWing MCP + OpenClaw browser）的调用顺序和降级策略；按稳定性优先执行，整合 parser/quality-checker 输出可核验结论。
---

# Search Strategy (Orchestrator)

## Capability
统一调度搜索流程：先走动态页面链路（Google/X 等），失败后降级到静态抓取（Baidu/Sogou），并做结果解析与可信度校验。

## Dependencies
- `browser-search`
- `http-fetch-search`
- `search-validator` (optional)
- `search-result-parser`
- `search-quality-checker`

## Two Browser Chains (Implementation + Stability)

### Chain A: BrowserWing MCP
- 路径：`BrowserWing service (localhost:8080) -> /api/v1/mcp/message -> tools/call`
- 特点：工具语义化（navigate/wait/evaluate/snapshot），流程可编排，适合标准化自动化
- 风险点：依赖本地服务存活 + MCP session 初始化
- 适用：需要可重复执行的流程、脚本化采集、需要严格工具边界

### Chain B: OpenClaw browser (CDP / relay)
- 路径：`browser tool -> profile(openclaw|chrome) -> page actions`
- 特点：接入快，和当前浏览器会话（含登录态）贴近，临时检索效率高
- 风险点：受 relay 连接状态影响（未 attach tab 时不可用）
- 适用：即席检索、已登录站点快速取数、人工协作式浏览

## Default Routing Policy
1. **优先 Chain A（BrowserWing MCP）**：若 BrowserWing 服务可用（8080 可达 + MCP initialize 成功）
2. 否则走 **Chain B（OpenClaw browser）**
3. 动态链路拿不到足够结果时，降级到 Baidu -> Sogou（`web_fetch`）

## Priority Chain (Search)
1. Google / X (dynamic): BrowserWing MCP first, OpenClaw browser fallback
2. Baidu (static fallback)
3. Sogou (static fallback)

## Quality Rules
- 核心事实至少 2 个独立来源交叉验证
- 标记“未核验/冲突”信息，不混入已确认结论
- 对时效性话题优先保留带时间戳与原文链接的结果

## Unified SOP (通用执行模板)
1. 主链路先取样（动态源/API）
2. 触发阈值判断（报错/空结果/结果<5）
3. 自动补链路（另一动态链路或静态引擎）
4. 去重（按 URL / tweet id）
5. 交叉验证（>=2独立来源确认核心事实）
6. 分层输出（已核验 / 待核验）

## Output Format
- 【最新要点】3-5 条
- 【来源链接】可点击原始 URL 列表
- 【可信度】High/Medium/Low + 冲突说明
- 【核验分层】已核验 / 待核验
