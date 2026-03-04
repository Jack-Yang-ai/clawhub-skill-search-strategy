# ClawHub Skills

## unified-search-strategy

一个面向 OpenClaw 的“统一搜索编排”Skill，用来把多条搜索链路整合成稳定流程：

- 动态链路：BrowserWing MCP（优先）/ OpenClaw browser（降级）
- 静态链路：Baidu / Sogou（兜底）
- 质量控制：去重、交叉验证、可信度分层（已核验/待核验）

---

## 这个 Skill 是干嘛的？

用于“搜最新信息/找来源/做快速事实核验”这类任务，避免只依赖单一搜索渠道。
核心目标：**稳定拿到结果 + 可核验输出**。

它会采用统一 SOP：
1. 主链路先取样（动态源/API）
2. 判断触发阈值（报错/空结果/结果过少）
3. 自动补链路
4. 去重（URL/tweet id）
5. 交叉验证（至少2个独立来源）
6. 输出分层（已核验/待核验）

---

## 如何使用

### 1) 安装/放置 Skill
把 `unified-search-strategy/SKILL.md` 放到你的 skills 目录中并启用。

### 2) 触发方式（自然语言）
示例：
- “帮我搜一下今天伊朗相关最新动态，并给来源链接”
- “查下这个事件的多个来源，标出哪些已核验”
- “X 上实时舆情先查，不够再补网页来源”

### 3) 预期输出
- 最新要点（3-5 条）
- 来源链接列表
- 可信度说明（High/Medium/Low）
- 已核验 / 待核验分层

---

## 依赖建议

配合这些 skill 效果最佳：
- browser-search
- http-fetch-search
- search-result-parser
- search-quality-checker
- search-validator（可选）
- opentwitter-mcp（X/Twitter 场景）

---

## 备注

本 Skill 侧重“编排策略”，不是单一引擎封装。
如果你只想调用单一接口，请使用对应子 skill（如 opentwitter-mcp 或 browser-search）。
