---
title: github-trending-ai-ml-2026-11-23

categories:
  - github
  - 热点项目

tags:
  - github
  - 热点项目

date: "2026-11-23"

author: 深海如梦

excerpt: 本周 GitHub Trending（Weekly）AI/ML 领域 Top 10 被 Agent 生态全部占领：漏洞挖掘技能包 Claude-BugHunter 单周涨 1.1 万 Star 居首，Agent 操作系统 ECC、跨平台调研技能 last30days、腾讯自托管工作台 LoopForge、官方 anthropics/skills、本地视频剪辑 ffmpeg-skill、多 Bot 桌面端 OpenMausBot、阿里开源代码评审、AG-UI 交互协议与 Chrome 的现代 Web 技能包紧随其后，合计新增 47,995 Star。

---

# GitHub 本周 Trending · AI / ML 热门项目 Top 10（2026-11-23）

> 数据来源：GitHub Trending（Weekly 维度）— https://github.com/trending?since=weekly
> 交叉参考：Python / TypeScript / JavaScript / Go / Rust 语言周榜，并用 GitHub REST API 复核 Star 数
> 数据抓取时间：2026-11-23 09:40（GMT+8）
> 筛选规则：从本周 Trending 中筛选 AI / 机器学习相关项目（关键词：AI、LLM、machine-learning、deep-learning、GPT、agent 等），按「本周新增 Star」降序排列，取前 10 名。本周 10 个项目合计新增 **47,995 Star**。

---

## 1. Claude-BugHunter — elementalsouls

- **Star**：17,889 ｜ **本周新增**：+11,269 ｜ **语言**：Python
- **仓库**：https://github.com/elementalsouls/Claude-BugHunter

**一句话概述**：一套开箱即用的 Claude Code 技能包，把通用对话模型变成会做漏洞挖掘和外部红队测试的研究员，同时守住授权范围这条红线。

**核心功能**

- 83 个技能 + 15 个斜杠命令，覆盖 24 类核心漏洞；按你描述的目标自动加载对应技能，不用记命令名
- 从 681 份公开披露报告提炼检测模式、payload 与绕过对照表，提供可复用的漏洞利用链模板
- 企业侧攻击矩阵（M365 / Entra、Okta、vCenter、SSL-VPN、SharePoint、云 IAM）叠加 2024–2026 CVE 链，配 Burp MCP 与证据脱敏、报告交付流程

**适用场景**：授权漏洞赏金 · 甲方红队演练 · 安全靶场教学

---

## 2. ECC — affaan-m

- **Star**：309,047 ｜ **本周新增**：+5,444 ｜ **语言**：JavaScript
- **仓库**：https://github.com/affaan-m/ECC

**一句话概述**：给编码 Agent 装一套「操作系统」：把技能、记忆、规则、安全扫描固化下来，替代在每个提示词里重复描述同一套工作方式。

**核心功能**

- 72 个专用 agent + 328 个技能 + 99 个命令，覆盖规划、代码评审、构建修复、安全审计、架构与领域工作
- hooks、规则、记忆与持续学习打通，会话摘要和「直觉」沉淀下来，跨会话保留项目上下文
- 内置 AgentShield 扫描提示词、钩子、MCP 配置、权限与密钥；支持 Claude Code、Codex、Cursor、Copilot、Qwen 等多种 harness，也可接自托管模型

**适用场景**：团队工程规范固化 · 长期维护的老项目 · 多 Agent 平台统一

---

## 3. last30days-skill — mvanhorn

- **Star**：72,751 ｜ **本周新增**：+4,731 ｜ **语言**：Python
- **仓库**：https://github.com/mvanhorn/last30days-skill

**一句话概述**：一个 Agent 驱动的「人味」搜索引擎：聚合 Reddit、X、YouTube、TikTok、Hacker News、Polymarket 上真实用户的互动数据，而不是编辑挑选过的网页。

**核心功能**

- 并行检索十几路数据源，含 arXiv、Techmeme，以及公司话题下的专利申请与招聘页面
- 用点赞、投票、真金白银的市场赔率给结果打分排序，再由 AI judge 合成一份带引用的简报
- 零配置即可跑通 Reddit / HN / Polymarket / GitHub，向导里填入自己的 key 与浏览器会话即可解锁 X、YouTube、TikTok

**适用场景**：选题与趋势调研 · 用户口碑分析 · 投资与舆情跟踪

---

## 4. LoopForge — Tencent

- **Star**：5,675 ｜ **本周新增**：+4,316 ｜ **语言**：Go
- **仓库**：https://github.com/Tencent/LoopForge

**一句话概述**：腾讯开源的自托管编码 Agent 工作台：在 Docker 沙箱里把「一句需求 → 一个 PR」的流程固化成可重复执行的 SOP。

**核心功能**

- Main Bot 对话式派活，自动开沙箱、检出仓库、按项目角色分派子 Agent，最后开 PR
- SOP 引擎按「Agent 节点 → 脚本节点 → 人工审批节点 → 子 SOP」顺序执行，流程可复用、可审计
- 兼容 CodeBuddy、Codex、Claude Code、OpenCode、Cursor CLI、Kimi Code 等十余种 CLI，MIT 协议、部署在自己的基础设施上

**适用场景**：研发流程自动化 · 需要人工卡点的交付 · 企业内网部署

---

## 5. anthropics/skills — anthropics

- **Star**：199,026 ｜ **本周新增**：+3,864 ｜ **语言**：Python
- **仓库**：https://github.com/anthropics/skills

**一句话概述**：Anthropic 官方的 Agent Skills 示例库：用「一个文件夹 + 一份 SKILL.md」教 Claude 按固定流程完成专项任务，也是 Skills 标准的参考实现。

**核心功能**

- 成品技能横跨创意（艺术、音乐、设计）、工程（Web 测试、MCP 服务生成）与企业流程（品牌、沟通）三类
- 开源了支撑 Claude 文档创建与编辑能力的技能（Apache 2.0），可直接读改后自用
- 每个技能自包含（指令 + 脚本 + 资源），是学习 agentskills.io 标准、搭建私有技能库的模板

**适用场景**：私有技能库搭建 · Agent Skills 学习 · 文档流水线

---

## 6. ffmpeg-skill — kajisho5

- **Star**：9,746 ｜ **本周新增**：+3,748 ｜ **语言**：Python
- **仓库**：https://github.com/kajisho5/ffmpeg-skill

**一句话概述**：给编码 Agent 配一个本地视频剪辑器：42 个 FFmpeg 工具封装成机器可读的契约，剪完还能自己验片。

**核心功能**

- 字幕（弹出动画、卡拉 OK 逐字）、9:16 重构、静音检测、响度标准化、调色、防抖、抠像合成等 42 个可调用脚本
- 每步输出都带校验（时长、响度、平台安全区），并生成一个本地 review 页面逐条对照前后效果、直接写修改指令回传给 Agent
- 纯 Python 标准库实现，无云端、无 API key；Claude Code、Cursor、Codex 或任意 MCP 客户端都能接

**适用场景**：短视频切条 · 播客/课程成片 · 素材不出本地

---

## 7. OpenMausBot — milind-soni

- **Star**：26,861 ｜ **本周新增**：+3,728 ｜ **语言**：TypeScript
- **仓库**：https://github.com/milind-soni/OpenMausBot

**一句话概述**：Grok Bot 的开源替代品：在聊天界面里养一队各有性格、各带一台云电脑的 AI 助手，像联系人一样对话。

**核心功能**

- 侧边栏每个 bot 都是一个真实 Agent（本地跑 Claude 或 Codex），人格、模型、云电脑、已连接应用各自独立
- 可以旁观它们干活，关键动作停下来等你批准，适合把长流程交给常驻 Agent
- 本地优先、自带模型 key；提供 macOS（签名公证）、Windows、Ubuntu / Fedora 安装包

**适用场景**：个人多 Agent 常驻 · 数据不出本地 · 小团队自动化

---

## 8. open-code-review — alibaba

- **Star**：55,427 ｜ **本周新增**：+3,700 ｜ **语言**：Go
- **仓库**：https://github.com/alibaba/open-code-review

**一句话概述**：阿里内部用了两年的 AI 代码评审助手，开源成 CLI：读 Git diff、带工具调用去问模型，产出带行号的评审意见。

**核心功能**

- Agent 能读完整文件、搜代码库、交叉查看其他改动文件，避免只看 diff 的表面评审
- `ocr scan` 支持整文件审计，用来快速摸清没有有效 diff 的陌生仓库或目录
- 自建基准上，同等底座模型的精确率与 F1 高于通用 Agent，token 消耗约为其 1/9（主动用召回换信噪比）

**适用场景**：CI 里加 AI 评审 · 陌生代码库审计 · 大团队代码规范

---

## 9. ag-ui — ag-ui-protocol

- **Star**：21,203 ｜ **本周新增**：+3,620 ｜ **语言**：TypeScript
- **仓库**：https://github.com/ag-ui-protocol/ag-ui

**一句话概述**：Agent 与前端的开放交互协议：用一条双向事件流，替掉每家框架各写一遍的自定义接线。

**核心功能**

- 标准化流式 token、回复中途的工具调用、共享状态更新、人工介入与子 Agent 派生等事件
- 1.0 规范已冻结并有 JSON Schema，TypeScript / Python / .NET SDK 由规范直接生成，且与 0.x 双向兼容
- CLI 一键脚手架出 CopilotKit（Next.js）前端或终端客户端，接上你选的 Agent 框架

**适用场景**：Agent 产品前端 · 一套后端多端复用 · 框架解耦

---

## 10. modern-web-guidance-src — GoogleChrome

- **Star**：10,222 ｜ **本周新增**：+3,575 ｜ **语言**：TypeScript
- **仓库**：https://github.com/GoogleChrome/modern-web-guidance-src

**一句话概述**：Chrome 团队把现代 Web 平台的最佳实践与浏览器兼容数据做成技能塞进编码 Agent，让它别再写老掉牙的写法。

**核心功能**

- 技能内嵌 Web 平台能力与兼容性数据，引导 Agent 从遗留写法转向现代 CSS / JS 方案
- 配套内容撰写、校准与评测工具链，公开 Eval 面板可量化 Agent 给出的建议质量
- 由 Chrome、Edge、Firefox、MDN 团队共同维护，属于跨厂商的「平台知识」供给

**适用场景**：前端团队补平台知识 · Agent 输出质量评测 · 遗留代码现代化

---

## 本周观察

1. **Top 10 全军覆没于 Agent 生态。** 十席里有九个直接是技能包、Agent 工具链或编排平台，剩下一个（modern-web-guidance）也是给 Agent 喂领域知识的技能库。换句话说，本周没有一个模型训练框架或推理引擎挤进前十。
2. **技能包的「垂直化」开始分胜负。** 上周还是泛化的 skills 合集霸榜，这周跑出的是带真实战绩的垂类包——8.3 万字的漏洞挖掘技能、42 个 FFmpeg 工具、阿里两年内部验证的评审 Agent。光有「许多技能」不够了，得说清在什么场景下降本多少。
3. **Agent 正在从「对话」走向「交付」。** LoopForge 用 SOP + Docker 沙箱 + 人工审批把 Agent 接进交付流水线，ffmpeg-skill 让 Agent 自己验片，open-code-review 直接把评审挂进 CI。评价标准从「回答得好不好」变成「产物能不能直接合并」。
4. **顺手一提：** 唯一属性接近「模型本身」的 jingyaogong/minimind（两小时从零训出 64M 大模型，本周 +3,331）排在第 11，刚好被挤出榜单。

---

### 统计

| 排名 | 项目 | 语言 | 总 Star | 本周新增 |
| :--: | --- | --- | ---: | ---: |
| 1 | elementalsouls/Claude-BugHunter | Python | 17,889 | +11,269 |
| 2 | affaan-m/ECC | JavaScript | 309,047 | +5,444 |
| 3 | mvanhorn/last30days-skill | Python | 72,751 | +4,731 |
| 4 | Tencent/LoopForge | Go | 5,675 | +4,316 |
| 5 | anthropics/skills | Python | 199,026 | +3,864 |
| 6 | kajisho5/ffmpeg-skill | Python | 9,746 | +3,748 |
| 7 | milind-soni/OpenMausBot | TypeScript | 26,861 | +3,728 |
| 8 | alibaba/open-code-review | Go | 55,427 | +3,700 |
| 9 | ag-ui-protocol/ag-ui | TypeScript | 21,203 | +3,620 |
| 10 | GoogleChrome/modern-web-guidance-src | TypeScript | 10,222 | +3,575 |
| — | **合计** | — | — | **+47,995** |

> 数据来源：GitHub Trending（Weekly）与 GitHub REST API，抓取时间 2026-11-23 09:40（GMT+8）。
> 已排除的非 AI/ML 热门项目：meta/astryx（设计系统）、dream-num/univer（办公表格 SDK）、DeanChensj/jiangshan-map（历史地图）、we-promise/sure（记账）、getarcaneapp/arcane（Docker 面板）、pookjw/HermesEnabler（表盘）、louislam/uptime-kuma（监控）等。
