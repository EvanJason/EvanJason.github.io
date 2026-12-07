---
title: github-trending-ai-ml-2026-12-07

categories:
  - github
  - 热点项目

tags:
  - github
  - 热点项目

date: "2026-12-07"

author: 深海如梦

excerpt: 本周 GitHub Trending AI/ML 热门项目 Top 10 盘点：Agent Skills 技能生态持续爆发，或成绝对主线——Orca 用自有订阅调度 AI 机器人舰队本周狂揽 15,240 星领跑，Claude-BugHunter 漏洞挖掘技能包、awesome-design-md 设计系统、superpowers 开发方法论紧随其后；ponytail「代码极简」技能、diagram-design 图表技能、icm-architect 上下文工程等纷纷上榜。Firecrawl 为 Agent 提供联网知识底座，last30days-skill 做社交搜索，AutoClip 把长视频一键剪成短视频。十强本周新增 Star 合计 +62,059。
---

# GitHub 本周 AI/ML 热门项目 Top 10（2026-12-07）

> 数据抓取时间：**2026-12-07 09:30（UTC+8）**
> 数据来源：GitHub Trending（Weekly）主榜 + Python / TypeScript / JavaScript / Go / Rust 语言周榜交叉筛选，项目描述与 Star 数经 GitHub REST API 复核。
> 排序规则：按**本周新增 Star** 降序排列。

本周十强新增 Star 合计 **+62,059**，主线依旧围绕 **Agent Skills 技能生态**——从机器人调度、漏洞挖掘、设计系统、开发方法论，到代码极简、图表生成、上下文工程，技能包几乎占据半壁江山；Firecrawl、last30days-skill、AutoClip 则分别从联网数据、社交搜索、视频剪辑切入应用层。

---

## 1. [stablyai/orca](https://github.com/stablyai/orca) `TypeScript`

- **总 Star**：160,349 ｜ **本周新增**：**+15,240**
- **一句话概述**：开源 AI 机器人集群调度平台，用你自己的订阅（Claude Code / Grok / Codex 等）驱动一支 bots 舰队，桌面、手机、远程运行时都能用。
- **核心功能**：
  - 自带订阅与机器：复用你的 Claude Code / Codex 账号，本地或远程机器均可接入。
  - 在 Slack、Linear、GitHub 里给 bot 派活，回来就是一个测过的 Pull Request。
  - 桌面端 / 移动端 / 远程运行时全覆盖，需要人工介入时主动找你。
- **适用场景**：`AI Agent 编排` `机器人集群` `开发者工具` `远程运行`

## 2. [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) `Python`

- **总 Star**：35,923 ｜ **本周新增**：**+7,983**
- **一句话概述**：面向 Claude Code 的漏洞挖掘与红队技能包，把 85 个技能、16 个斜杠命令和 681 份披露报告模式打包成一套安全测试工作流。
- **核心功能**：
  - 覆盖 24 类核心漏洞，另含企业身份与基础设施攻击矩阵。
  - 681 份已披露漏洞报告模式，沉淀真实攻防经验。
  - 85 个技能 + 16 个 slash 命令，即装即用于 Claude Code。
- **适用场景**：`漏洞挖掘` `红队渗透` `安全审计` `Agent Skills`

## 3. [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) `Markdown`

- **总 Star**：135,836 ｜ **本周新增**：**+5,939**
- **一句话概述**：知名设计系统的 DESIGN.md 文件合集，把一个文件丢进项目，让编码 Agent 生成风格统一、有设计深度的 UI，而非表面化输出。
- **核心功能**：
  - 从真实品牌设计系统提炼的模式、Token 与规则。
  - 纯 Markdown 文件，无需 Figma 导出 / JSON Schema / 专用工具。
  - 与设计 Agent 协作：AGENTS.md 管「怎么构建」，DESIGN.md 管「长什么样」。
- **适用场景**：`设计系统` `UI 生成` `Agent Skills` `前端开发`

## 4. [obra/superpowers](https://github.com/obra/superpowers) `Shell`

- **总 Star**：333,926 ｜ **本周新增**：**+5,642**
- **一句话概述**：一套真正可用的 Agent 技能框架与软件开发方法论，由可组合的 skills 和初始指令构建，覆盖主流编码 Agent。
- **核心功能**：
  - 可组合技能 + 初始指令构成完整开发方法论。
  - 适配 Claude Code、Codex、Cursor、Copilot CLI、Gemini CLI、Qwen Code 等 20+ Agent。
  - 强调工程纪律与流程，而非零散提示词。
- **适用场景**：`Agent 框架` `开发方法论` `Skills` `软件工程`

## 5. [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) `TypeScript`

- **总 Star**：217,604 ｜ **本周新增**：**+5,019**
- **一句话概述**：让 Agent 更聪明的知识基础设施，把网站转成干净的结构化数据，把你的 Agent 连接到整个网络。
- **核心功能**：
  - 网页抓取并转为 LLM 友好的 Markdown / 结构化数据。
  - 为 Agent 提供联网检索与实时网页访问能力。
  - 提供 API 与多语言 SDK，易于集成进 RAG / Agent 应用。
- **适用场景**：`网页抓取` `RAG 基础设施` `Agent 数据` `API`

## 6. [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) `JavaScript`

- **总 Star**：205,985 ｜ **本周新增**：**+4,730**
- **一句话概述**：一个让 AI Agent「像屋里最懒的资深工程师一样思考」的技能——最好的代码，是你根本没写的那一行。
- **核心功能**：
  - 引导 Agent 最小化实现，减少冗余代码。
  - 官方基准：代码量 -53%、耗时 -41%、成本 -26%、Token -45%。
  - 风险逻辑带测试比例从 68% 提升到 98%（Claude Code 基准测试）。
- **适用场景**：`代码极简` `Agent Skills` `降本增效` `开发纪律`

## 7. [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) `HTML`

- **总 Star**：79,926 ｜ **本周新增**：**+4,658**
- **一句话概述**：一个用单个自包含 HTML + SVG 文件画图表的 Agent 技能，54 种图表类型、匹配你的品牌风格，拒绝 Mermaid 式粗糙产出。
- **核心功能**：
  - 自然语言描述即可生成架构图、四象限、时序图等 54 类图表。
  - 输出单一 HTML 文件，双击即开，可导入站点配色与字体。
  - 兼容 Claude Code、Codex、Copilot、Cursor、Gemini CLI 等主流 Agent。
- **适用场景**：`图表设计` `可视化` `Agent Skills` `SVG`

## 8. [RinDig/icm-architect](https://github.com/RinDig/icm-architect) `Python`

- **总 Star**：7,351 ｜ **本周新增**：**+4,453**
- **一句话概述**：一个把任意流程、想法或问题设计成 ICM 工作区的 Agent 技能，用文件夹结构作为 Agent 架构，替代编排代码。
- **核心功能**：
  - Build 模式：从你的描述抽取结构与检查点，脚手架最小工作区。
  - Restructure 模式：审计已有目录/仓库，分类文件并生成迁移映射。
  - 序列 / 货架 / 清单三种原语，每步设检查点防止错误累积。
- **适用场景**：`上下文工程` `Agent 架构` `工作流设计` `Agent Skills`

## 9. [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) `Python`

- **总 Star**：81,466 ｜ **本周新增**：**+4,233**
- **一句话概述**：号称第一的 Agent 社交搜索引擎，让 Agent 跨 Reddit、X、YouTube、TikTok、HN、Polymarket 等 15+ 来源调研任意话题。
- **核心功能**：
  - 聚合 15+ 社交与社区平台，一站式主题调研。
  - 以 Agent Skill 形式安装，可被各类编码 Agent 调用。
  - 聚焦「最近 30 天」信息，适合趋势与舆情追踪。
- **适用场景**：`社交搜索` `Agent Skills` `趋势调研` `信息聚合`

## 10. [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) `Python`

- **总 Star**：22,668 ｜ **本周新增**：**+4,162**
- **一句话概述**：开源的 OpusClip 替代品，本地优先的 AI 视频剪辑桌面工具，一个链接一键出片，把长视频自动剪成可发布的短视频。
- **核心功能**：
  - 播客、访谈、课程等长视频智能切片与智能重剪。
  - 自动生成字幕、封面、标题与发布文案。
  - 本地优先 + MCP Server，零订阅，适配抖音 / 小红书 / TikTok / Reels / Shorts。
- **适用场景**：`AI 视频剪辑` `本地优先` `MCP` `内容创作`

---

> 本周新增 Star 为 GitHub Trending 页面原值，可能含四舍五入；总 Star 经 GitHub REST API 复核。数据抓取于 2026-12-07 09:30（UTC+8）。
