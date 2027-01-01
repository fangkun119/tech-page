---
title: 技术调研：Spec Kit 2026 全景
author: fangkun119
date: 2026-12-31 00:00:00 +0800
categories: [AI编程工具, SpecKit]
tags: [AI编程, AI编程工具, SpecKit]
pin: false
math: true
mermaid: true
image:
  path: imgs/cover/speckit.jpg
  lqip: data:image/webp;base64,UklGRpoAAABXRUJQVlA4WAoAAAAQAAAADwAABwAAQUxQSDIAAAARL0AmbZurmr57yyIiqE8oiG0bejIYEQTgqiDA9vqnsUSI6H+oAERp2HZ65qP/VIAWAFZQOCBCAAAA8AEAnQEqEAAIAAVAfCWkAALp8sF8rgRgAP7o9FDvMCkMde9PK7euH5M1m6VWoDXf2FkP3BqV0ZYbO6NA/VFIAAAA
  alt: ai programming
---

>
> Spec Kit 和 AI 编程方法在 2026 年快速演进，变化巨大。
>
> 本调研专注于 Spec Kit 年度升级脉络、最新功能、社区风向；并附带一个双轮迭代例子。
>

{: .no_toc }

<details close markdown="block">
  <summary>
    目录
  </summary>
  {: .text-delta }
- TOC
{:toc}
</details>

<!--
aicmigr-00-opening-00-migration-intro
技术调研：Spec Kit 2026 全景
-->

<!--
一、背景
我是一个正在学习如何使用 speckit 进行企业级项目开发的工程师。我注意到 2026 年 speckit 做了大量的功能升级，新增了preset和extension，同时技术社区也产生数量众多使用方法和讨论。
二、任务需求
在2026年年底这个时间点，我想对 speckit 做一个全景调研 ，得到一张学习和使用speckit的全景地图。
我想知道：
1、speckit 现在都有哪些功能，2026年有哪些新的升级。 有哪些主流的 preset和 extension。 这些之中，哪些越来越被技术社区重视，哪些被淘汰、或者越来越不被采用。
2、技术和社区如何把Speckit用在中型、大型软件开发项目中？ 这些之中，哪些越来越被技术社区重视，哪些被淘汰、或者越来越不被采用。
3、在2026年底仍是主流（没被淘汰）的方法中：
(1)  企业和技术社区是如何在软件开发项目中使用speckit的、效果怎样？ 
(2) 有哪些基于 speckit 的开发工作流程，这些流程从头到尾，有哪些步骤 ，每个步骤都在做什么？流程还搭配了哪些技术？开发者需要做什么事情？
(3) 有哪些注意事项和最佳实践？ 
(4)  有哪些学习资料？网上有哪些案例演示、完整度怎样？特别要分别备注：① 是否提供了教学讲解或演示；② 完整的代码repo。优先两者都提供学习资料。
4、挑选一个最适合企业中型项目使用基于speckit的开发流程
(1) 找一个有代表性、能覆盖至少两轮需求迭代的实战例子，我希望是网上能找到完整步骤教材、代码仓库的，这样我才能得到完整的参考。如果网上实在找不到，需要你来根据查阅到的方法指导来生成例子，但是要注明这些例子是AI写的。
(2)  如果有更多例子，请单独一张列出，介绍每个例子的特点，并附上学习资源链接
三、表达要求
表达方面，要求措辞精炼、短句、口语化、易懂、易速度。
格式补充：用例中不只是 示例代码要放在 markdown code block 中， 示例文档、示例配置 等 也要放在 code block 中
-->

## 1. 速览

### 1.1 Spec Kit 现状

截至 2026 年 12 月下旬，Spec Kit 已迭代到 **`v1.5.1`**（12 月 15 日发布）。**GitHub Stars 15.65 万**（12 月 22 日统计）。支持 **43 种集成选项**，覆盖 41 款主流 AI 编程工具。社区目录攒了 **186 个扩展（Extension）**、**42 个预设（Preset）**。

它早不是年初那个“四个斜杠命令写文档”的小脚本，而是一套 **AI 工程框架**，分三层：

① **五大可组合原语**：Integrations、Extensions、Presets、Workflows、Workflow Steps
② **角色打包层**：Bundles
③ **分层治理目录**：Catalogs

### 1.2 三条结论

先给三条结论<sup><a href="https://codemyspec.com/blog/github-spec-kit-guide">[6]</a>、<a href="https://wavect.io/blog/github-spec-kit-production-guide/">[7]</a>、<a href="https://defract.dev/blog/github-spec-kit-vs-bmad-method">[8]</a>、<a href="https://www.aiposthub.com/en/github-spec-kit-tops-150-000-stars-farewell-to-vibe-coding-how-does-spec-driven-development-sdd-bring-ai-coding-into-practice-en-2cba05/">[9]</a>、<a href="https://github.com/github/spec-kit/blob/main/newsletters/2026-June.md">[10]</a>、<a href="https://github.github.io/spec-kit/how-to/existing-projects.html">[11]</a>、<a href="https://github.com/github/spec-kit/blob/main/docs/how-to/persisting-specs.md/">[12]</a>、<a href="https://github.com/github/spec-kit/blob/main/docs/how-to/complex-features.md">[13]</a></sup>：

① **价值在哪？** 把**架构分歧**和**需求盲区**提前到写代码之前。

> 它不帮你省打字，也不是一键生成零缺陷系统。

② **边界在哪？** 社区踩了一年：**复杂新特性、高规范存量系统、多人协作**，最值。

> 反过来，小改小修、一次性脚本也硬上九步流程，开发和评审耗时反被放大几倍。

③ **怎么落地？** 企业中型项目，2026 年底最稳就走这五步：

> **存量渐进建宪** → **Flow-Forward 多轮前向迭代** → **关键门禁把关** → **分段实施 + Converge 闭环** → **真实 CI 兜底**。

## 2. 功能与生态

### 2.1 组成概览

#### (1) 定位

Spec Kit 是开源工具箱，模型中立，用 Markdown 规格与 CLI 脚手架管住 AI 编程代理。它不自带大模型，也不绑定 IDE。

先在终端用 `specify` CLI 搭骨架，再到 Copilot、Claude Code、Cursor 等聊天窗跑斜杠技能，把口头需求压实成可评审文档，最后交 AI 按单施工<sup><a href="https://codemyspec.com/blog/github-spec-kit-guide">[6]</a>、<a href="https://wavect.io/blog/github-spec-kit-production-guide/">[7]</a>、<a href="https://github.com/github/spec-kit/blob/main/README.zh-CN.md">[14]</a>、<a href="https://www.paperclipped.de/en/blog/github-spec-kit-spec-driven-development/">[15]</a>、<a href="https://vibemap.ai/blog/github-spec-kit">[16]</a></sup>。

#### (2) 三条内置研发流

2026 年底，官方内置研发流已扩充到三条，彼此独立、按需启动<sup><a href="https://github.com/github/spec-kit/blob/main/README.zh-CN.md">[14]</a>、<a href="https://github.com/github/spec-kit">[17]</a></sup>：

<img src="imgs/ai-survey-261231-speckit-landscape-2026/图-三条内置研发流.svg" style="display: block; width: 800px;" alt="三条内置研发流">

<!-- 图片内容说明
路径：imgs/ai-survey-20-speckit-landscape-2026/图-三条内置研发流.svg
用途：展示 Spec Kit 官方内置的三条研发流及其步骤
内容：顶部入口条「Spec Kit 内置研发流」，下方三条横向流程带：
① SDD 核心闭环：constitution → specify → plan → tasks → implement → converge，蓝框节点箭头串联；下方细注「方括号三步为可选质量门禁：clarify / checklist / analyze」。
② Bug 流程：bug-assess → bug-fix → bug-test；下方细注「过程文件落盘 .specify/bugs/<slug>/」。
③ 立项评估流：intake → research → define → shape → decide。
-->

**① 规格驱动开发（SDD 核心闭环）**

完整走 9 步<sup><a href="https://github.com/github/spec-kit/blob/main/newsletters/2026-August.md">[4]</a>、<a href="https://codemyspec.com/blog/github-spec-kit-guide">[6]</a>、<a href="https://github.github.io/spec-kit/reference/agentic-sdd.html">[18]</a></sup>，放在`[]`中的为可选步骤：

| 序号 | 步骤           | 做什么                           |
| ---- | -------------- | -------------------------------- |
| 1    | `constitution` | 立宪法                           |
| 2    | `specify`      | 定需求                           |
| 3    | `[clarify]`    | 澄清歧义（可选质量门禁）         |
| 4    | `plan`         | 定技术方案                       |
| 5    | `[checklist]`  | 需求质检表（可选质量门禁）       |
| 6    | `tasks`        | 拆任务                           |
| 7    | `[analyze]`    | 跨文档一致性检查（可选质量门禁） |
| 8    | `implement`    | 写代码                           |
| 9    | `converge`     | 对照规格查缺补漏                 |

**② 结构化修 Bug 流（内置 `bug` 扩展 / `bugfix` Bundle）**，共 3 步<sup><a href="https://github.com/github/spec-kit/blob/main/README.zh-CN.md">[14]</a>、<a href="https://github.com/github/spec-kit/issues/4495">[19]</a>、<a href="https://github.com/github/spec-kit/issues/2870">[20]</a></sup>：

| 序号 | 步骤         | 做什么   | 备注               |
| ---- | ------------ | -------- | ------------------ |
| 1    | `bug-assess` | 查因定界 | 人工确认根因再往下 |
| 2    | `bug-fix`    | 定点修复 |                    |
| 3    | `bug-test`   | 复现验证 | 复现用例跑通过     |

> 过程文件统一落盘到 `.specify/bugs/<slug>/`，不污染业务特性目录。

**③ 需求立项评估流（内置 `assess` 扩展 / `assess` Bundle）**

写 Spec 之前使用，评估点子值不值得立项<sup><a href="https://github.com/github/spec-kit/blob/main/README.zh-CN.md">[14]</a>、<a href="https://github.com/github/spec-kit/blob/main/newsletters/2026-July.md">[21]</a>、<a href="https://github.com/mnriem/spec-kit-copilot-plugin-demo">[22]</a></sup>：

| 序号 | 步骤       | 做什么         | 备注                                          |
| ---- | ---------- | -------------- | --------------------------------------------- |
| 1    | `intake`   | 收集需求输入   |                                               |
| 2    | `research` | 调研           | 强制含反面证据                                |
| 3    | `define`   | 把点子定义清楚 |                                               |
| 4    | `shape`    | 收敛成形       |                                               |
| 5    | `decide`   | 拍板           | 三选一：`go` / `needs-clarification` / `kill` |

#### (3) 定制与治理

定制与治理能力收口在 “五大原语 + Bundle 分发层 + 分层 Catalog + 自省底座” 骨架上。

<img src="imgs/ai-survey-261231-speckit-landscape-2026/图-五大原语分层架构.svg" style="display: block; width: 800px;" alt="五大原语分层架构">

<!-- 图片内容说明
路径：imgs/ai-survey-20-speckit-landscape-2026/图-五大原语分层架构.svg
用途：展示 Spec Kit 整体分层架构与各层关系
内容：自上而下四层 + 右侧 Bundles + 底部说明：
① 内置研发流程层：SDD 闭环（Specify → Converge）、Bug 修复（Assess → Fix → Test）、立项评估（Intake → Decide）。
② 五大核心原语层：Integrations（43 项代理接入）、Extensions（命令 / 钩子 / 事件）、Presets（模板 / 命令叠加）、Workflows（YAML 编排与门禁）、Workflow Steps（可复用执行步），横向箭头指向右侧 Bundles（角色一键打包分发）。
③ 分层目录与信任边界（Catalogs）：可安装白名单源（企业私有 / 官方内置）、仅发现源（社区目录，需人工审计）。
④ 项目状态与自省底座：.specify/ 与 feature.json、Artifact 清单栈、本地 MCP 服务（specify mcp）。
底部说明：2026 年底 Spec Kit 已从早期线性命令集演进为分层可扩展平台：顶层覆盖三大开箱研发流程，中层由五大可组合原语提供定制能力，右侧通过 Bundle 打包分发，底层由分层 Catalog 与实验性 MCP 提供企业治理与工具自省。
-->

二次定制时别混用原语，按“对号入座表”选型<sup><a href="https://github.com/github/spec-kit/blob/main/README.zh-CN.md">[14]</a>、<a href="https://github.github.io/spec-kit/how-to/customization.html">[23]</a></sup>。

| 你的工程诉求                   | 该用哪块原语               | 核心机制与关键特点                                                                                                                                                                                                                                                                                                                                                              |
| ------------------------------ | -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 接入或切换 AI 编程代理         | **Integration**            | ① 注册表插件式接入；<br>② 支持 41 款工具 + `generic` + `none`；<br>③ 一条 `specify integration switch` 无痛换代理<br><br>参考：<sup><a href="https://github.github.com/spec-kit/">[3]</a>、<a href="https://github.github.io/spec-kit/overview/history.html">[5]</a>、<a href="https://github.github.com/spec-kit/integrations/index.html">[24]</a></sup>                       |
| 新增命令、连外部工具、挂钩子   | **Extension**              | ① 通过 `extension.yml` 加命令、挂前后置 Hook；<br>② 原生运行时事件（Runtime Events）直接触发本地脚本<br><br>参考：<sup><a href="https://github.github.io/spec-kit/extensions/overview.html">[25]</a>、<a href="https://github.com/github/spec-kit/blob/main/docs/extensions/api.md">[26]</a></sup>                                                                              |
| 改文档模板、换术语、加合规检查 | **Preset**                 | ① 不用 Fork 源码就能改造流程；<br>② 支持 `replace` / `prepend` / `append` / `wrap` / `replace-section` 五种叠加策略<br><br>参考：<sup><a href="https://github.github.io/spec-kit/presets/overview.html">[27]</a>、<a href="https://github.com/github/spec-kit/blob/main/docs/presets/api.md">[28]</a></sup>                                                                     |
| 单个项目临时微调某份模板       | **Project-Local Override** | ① 直接丢文件进 `.specify/templates/overrides/`；<br>② 解析优先级最高；<br>③ 不用单独打 Preset 包<br><br>参考：<sup><a href="https://github.github.io/spec-kit/how-to/customization.html">[23]</a>、<a href="https://github.github.io/spec-kit/presets/overview.html">[27]</a></sup>                                                                                             |
| 串联多步流程与人工审批门禁     | **Workflow & Steps**       | ① 用 YAML 编排命令、Shell 任务、条件分支、并发 Fan-out 和 `gate` 人工门禁；<br>② 落盘 `state.json` 支持断点续跑<br><br>参考：<sup><a href="https://github.github.io/spec-kit/workflows/overview.html">[29]</a>、<a href="https://github.com/github/spec-kit/blob/main/docs/workflows/api.md/">[30]</a>、<a href="https://github.com/github/spec-kit/issues/2142">[31]</a></sup> |
| 给整个团队打包分发标准研发套装 | **Bundle**                 | ① 用 `bundle.yml` 锁死精确版本号；<br>② 一键装齐扩展、预设与工作流；<br>③ 支持 Bundle 嵌套引用 Bundle<br><br>参考：<sup><a href="https://github.github.io/spec-kit/bundles/overview.html">[32]</a>、<a href="https://github.com/github/spec-kit/blob/main/docs/bundles/api.md">[33]</a></sup>                                                                                   |
| 管控企业内部能搜、能装哪些插件 | **Catalog**                | ① 按环境变量 → 项目 → 用户 → 内置四层解析；<br>② 严格隔离“可安装白名单源”与“仅发现源”<br><br>参考：<sup><a href="https://github.com/github/spec-kit/blob/main/docs/extensions/catalogs.md/">[34]</a>、<a href="https://github.github.io/spec-kit/overview/catalogs.html">[35]</a></sup>                                                                                         |
| 让外部工具或 AI 读懂当前项目栈 | **Artifact & MCP**         | ① `specify artifact` 导出 JSON 组成栈；<br>② 实验性 `specify mcp` 提供本地只读 stdio MCP 服务<br><br>参考：<sup><a href="https://github.com/github/spec-kit/blob/main/newsletters/2026-September.md">[36]</a>、<a href="https://github.com/github/spec-kit/blob/main/docs/overview/core.md">[37]</a></sup>                                                                      |

### 2.2 全年升级速览

#### (1) 关键节点时间线

2026 年 Spec Kit 更新极快：仅 3 月 22 日至 10 月 22 日就发了 118 个版本，全年冲到 `v1.5.1`。直接影响企业落地的是六次节点升级<sup><a href="https://sddobservatory.com/frameworks/spec-kit/">[1]</a>、<a href="https://www.paperclipped.de/en/blog/github-spec-kit-spec-driven-development/">[15]</a></sup>：

<img src="imgs/ai-survey-261231-speckit-landscape-2026/图-2026关键升级时间线.svg" style="display: block; width: 800px;" alt="2026关键升级时间线">

<!-- 图片内容说明
路径：imgs/ai-survey-20-speckit-landscape-2026/图-2026关键升级时间线.svg
用途：展示 2026 年六个关键升级节点时间线
内容：标题「2026 年六个关键节点」；左侧竖向时间轴带六个蓝色圆点，右侧六张卡片：1–3 月（换帅（1-22）· 模块化 Extension · Preset 与注册表式 Integration · 离线部署）、4 月（Workflow 引擎与内置 Step）、6 月（converge · bundle · PyPI · bug 扩展 · 移除 --ai / --no-git）、7 月（assess · 脚本 Python 化 · Runtime Events · Spec-of-Specs）、8 月（v1.0.0 · Copilot Skills 默认化）、9–12 月（治理精修 · Cosmos DB · MCP · Bundle 嵌套 · zh-cn · 弃用 PowerShell 5.1）。
-->

> 6 月移除 `--ai` 与 `--no-git`，Git 分支管理拆为 `git` 扩展；`v1.5.1` 弃用 Windows PowerShell 5.1，下个小版本强制 PowerShell 7+。

| 时间（版本）/ 主线                                                            | 升级项                                                                                                                                       | 具体变化                                                                                                                                                                                                                                                                                                                                                                                                                                                            | 参考                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| ----------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **1–3 月**<br>换帅 · 模块化 · 断网离线落地                                    | ① 换帅<br>② 模块化 **Extension**<br>③ 可插拔 **Preset**<br>④ 离线部署                                                                        | ① 1 月 22 日 Manfred Riem 接任主维护者<br>② 2 月推出<br>③ 3 月推出；Integration 重写为注册表式<br>④ 核心模板打进 Python wheel，打通**内网断网/离线部署**                                                                                                                                                                                                                                                                                                            | <sup><a href="https://github.github.io/spec-kit/overview/history.html">[5]</a>、<a href="https://skillhub.brabrix.com/items/newsletters-2026-march">[38]</a></sup>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| **4 月**<br>声明式工作流引擎成型                                              | ① **Workflow 引擎**<br>② 可编排流水线<br>③ 五大原语架构                                                                                      | ① 发布，含内置 Step<br>② 把逐条手敲命令，升级成带门禁的流水线<br>③ 架构确立                                                                                                                                                                                                                                                                                                                                                                                         | <sup><a href="https://github.github.io/spec-kit/overview/history.html">[5]</a>、<a href="https://github.com/github/spec-kit/issues/2142">[31]</a></sup>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| **6 月**（v0.9–v0.12）<br>闭环验收补齐 · 首批破坏性瘦身                       | ① `/speckit-converge`<br>② `specify bundle`<br>③ **PyPI**<br>④ `bug` 扩展<br>⑤ **彻底移除 `--ai` / `--no-git`**<br>⑥ `.specify/feature.json` | ① 上线闭环查漏命令，最受社区认可<br>② 发布角色打包层<br>③ `specify-cli` 上架<br>④ 内置<br>⑤ Git 分支管理拆为按需安装的 `git` 扩展<br>⑥ 当前特性状态改由它跟踪                                                                                                                                                                                                                                                                                                       | <sup><a href="https://github.com/github/spec-kit/blob/main/newsletters/2026-June.md">[10]</a>、<a href="https://www.paperclipped.de/en/blog/github-spec-kit-spec-driven-development/">[15]</a></sup>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| **7 月**（v0.12.3–v0.15.1）<br>需求评估前移 · 脚本 Python 化 · 原生运行时事件 | ① `assess`<br>② **Python** 脚本<br>③ **Runtime Events**<br>④ **Spec-of-Specs**                                                               | ① 发布**立项评估扩展**<br>② 核心脚本全面移植（`--script py`），跨平台兼容性大幅好转<br>③ **Agent 原生运行时事件**，扩展可挂在 `session_start`、`pre_tool_use` 等生命周期跑脚本<br>④ 文档化大特性拆分指南                                                                                                                                                                                                                                                            | <sup><a href="https://github.com/github/spec-kit/blob/main/newsletters/2026-July.md">[21]</a>、<a href="https://github.com/github/spec-kit/blob/main/docs/extensions/api.md">[26]</a></sup>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| **8 月**<br>v1.0.0 里程碑 · Copilot Skills 默认化                             | ① 一周年发布<br>② **Agent Skills**<br>③ 斜杠命令改连字符<br>④ `.specify/.gitignore`                                                          | ① 发布 `v1.0.0`；官方表态：1.0 标志五大原语架构自洽，不是冻结 API 的稳定性承诺<br>② Copilot 集成默认切换<br>③ 由点号 `/speckit.specify` 改为 `/speckit-specify`<br>④ 初始化自动生成托管版                                                                                                                                                                                                                                                                           | <sup><a href="https://github.com/github/spec-kit/blob/main/newsletters/2026-August.md">[4]</a>、<a href="https://www.paperclipped.de/en/blog/github-spec-kit-spec-driven-development/">[15]</a></sup>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| **9–12 月**（v1.0.3–v1.5.1）<br>企业治理精修 · 安全加固                       | ① 9 月治理<br>② 10–11 月扩展<br>③ 12 月本地化                                                                                                | ① Preset 声明依赖（`requires.extensions`）、Workflow 命名插槽（Slots）、`specify artifact` JSON 自省；微软同期发布首个数据库扩展 **Azure Cosmos DB**<br>② 实验性本地 **MCP Server**（`specify mcp`）、Bundle 嵌套引用（schema 1.1）、Workflow 相互调用、Preset 精准章节替换（`replace-section`）、生成技能的**版本溯源字段**（`metadata.version`）<br>③ 社区合入 `zh-cn` **简体中文预设**；`v1.5.1` **弃用 Windows PowerShell 5.1**，下个小版本起强制 PowerShell 7+ | <sup><a href="https://github.com/github/spec-kit/blob/main/CHANGELOG.md">[2]</a>、<a href="https://github.github.io/spec-kit/overview/history.html">[5]</a>、<a href="https://github.github.com/spec-kit/integrations/index.html">[24]</a>、<a href="https://github.com/github/spec-kit/blob/main/docs/presets/api.md">[28]</a>、<a href="https://github.com/github/spec-kit/blob/main/docs/bundles/api.md">[33]</a>、<a href="https://github.com/github/spec-kit/blob/main/newsletters/2026-September.md">[36]</a>、<a href="https://github.com/github/spec-kit/blob/main/docs/overview/core.md">[37]</a>、<a href="https://devblogs.microsoft.com/cosmosdb/spec-driven-development-comes-to-azure-cosmos-db-the-first-database-extension-for-github-spec-kit/">[39]</a>、<a href="https://github.com/github/spec-kit/releases">[40]</a>、<a href="https://github.com/github/spec-kit/blob/main/presets/catalog.community.json">[41]</a></sup> |

#### (2) 生态指标

<img src="imgs/ai-survey-261231-speckit-landscape-2026/图-星标与生态指标.svg" style="display: block; width: 800px;" alt="星标与生态指标">

<!-- 图片内容说明
路径：imgs/ai-survey-20-speckit-landscape-2026/图-星标与生态指标.svg
用途：展示 2026 年社区热度、版本、生态指标与 Stars 增长曲线
内容：标题「2026 年 Spec Kit 社区热度与扩展生态持续走高」。顶部四张指标卡：GitHub Stars 156.5K（截至 2026-12-22）、最新版本 v1.5.1（发布于 2026-12-15）、代理集成选项 43 项（41 款 Agent + generic/none）、社区组件总数 228 个（186 扩展 + 42 预设）。下方折线图「GitHub Stars 增长曲线 (千)」：纵轴累计 Stars (K)，刻度 60K / 90K / 120K / 150K / 180K；横轴 2026-03 / 05 / 06 / 07 / 08 / 09 / 12；数据点 82.6、90.0、116.5、124.7、132.0、139.7、156.5；2026-08 处橙色虚线标出「v1.0.0 发布」里程碑。
-->

<img src="imgs/ai-survey-261231-speckit-landscape-2026/图-扩展与预设增长.svg" style="display: block; width: 800px;" alt="扩展与预设增长">

<!-- 图片内容说明
路径：imgs/ai-survey-20-speckit-landscape-2026/图-扩展与预设增长.svg
用途：展示 2026 下半年社区扩展与预设数量增长
内容：标题「社区目录组件增长 (个)」。分组柱状图：横轴 2026-06 / 07 / 08 / 09 / 12；纵轴 0 / 50 / 100 / 150 / 200。图例：蓝色柱 = 社区扩展 (Extensions)，青色柱 = 社区预设 (Presets)。扩展数值 124 / 144 / 162 / 176 / 186；预设数值 23 / 29 / 34 / 40 / 42。底部图注：截至 2026 年 12 月底，Spec Kit 仓库 Stars 达 15.65 万，支持 43 项集成选项；自 6 月架构成型后，社区扩展与预设规模半年内分别增长 50% 与 83%，生态重心已从核心脚手架转向治理与集成组件。
-->

> 图片数据来源： [SDD Observatory](https://sddobservatory.com/frameworks/spec-kit/) · [GitHub Spec Kit 官方文档](https://github.github.com/spec-kit/) · [Spec Kit CHANGELOG](https://github.com/github/spec-kit/blob/main/CHANGELOG.md) · Spec Kit 官方月报 ([2026-03](https://skillhub.brabrix.com/items/newsletters-2026-march) / [06](https://github.com/github/spec-kit/blob/main/newsletters/2026-June.md) / [07](https://github.com/github/spec-kit/blob/main/newsletters/2026-July.md) / [08](https://github.com/github/spec-kit/blob/main/newsletters/2026-August.md) / [09](https://github.com/github/spec-kit/blob/main/newsletters/2026-September.md))

### 2.3 Preset 与 Extension 年底盘点

#### (1) 分工与解析优先级

两者分工：

| 组件          | 一句话定位 | 具体职责                                                                       |
| ------------- | ---------- | ------------------------------------------------------------------------------ |
| **Preset**    | 改现有规矩 | 改模板格式、压缩提示词、换语言术语、叠加合规条款；多套按优先级数字从小到大叠加 |
| **Extension** | 添新本事   | 加新斜杠命令、挂前后置 Hook、对接看板/设计稿、用运行时事件拦违规操作           |

模板解析优先级固定为：**项目本地覆写 > 已启用 Preset > 已启用 Extension > 核心默认模板**<sup><a href="https://github.github.io/spec-kit/how-to/customization.html">[23]</a>、<a href="https://github.github.io/spec-kit/extensions/overview.html">[25]</a>、<a href="https://github.github.io/spec-kit/presets/overview.html">[27]</a></sup>

#### (2) 主流 Preset 速查

| 赛道分类                | 代表性 Preset                                                                                                    | 核心作用与适用场景                                                                                                                                                                                                                                                                                                                                                                         |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **官方内置**            | ① `lean`<br>② `constitution-sync`                                                                                | ① `lean` 走极简轻量化，**大幅压低 Token**；<br>② `constitution-sync` 在保护手改内容前提下受控同步宪法<br><br>参考：<sup><a href="https://github.github.io/spec-kit/presets/overview.html">[27]</a>、<a href="https://github.com/github/spec-kit/blob/main/newsletters/2026-September.md">[36]</a>、<a href="https://github.com/github/spec-kit/blob/main/presets/README.md">[42]</a></sup> |
| **省 Token 与交互提效** | ① `command-density`<br>② `zh-cn`<br>③ `claude-ask-questions`<br>④ `vscode-ask-questions`                         | ① **压缩 9 个核心命令 Prompt**；<br>② 全套简体中文化输出（保留机器 Key）；<br>③ 澄清问答升级成原生 UI 选择器<br><br>参考：<sup><a href="https://github.com/github/spec-kit/blob/main/presets/catalog.community.json">[41]</a></sup>                                                                                                                                                        |
| **工程纪律与任务调度**  | ① `explicit-task-dependencies`<br>② `codebase-memory-context`<br>③ `closed-vocabulary`<br>④ `db-standards`       | ① 在 `tasks.md` **强制写** `(depends on T###)` 和并行波次 DAG；<br>② 注入验证过的代码库上下文；<br>③ 查枚举值冲突；<br>④ 内置 ORM 无关的数据库规范<br><br>参考：<sup><a href="https://github.com/github/spec-kit/blob/main/presets/catalog.community.json">[41]</a></sup>                                                                                                                  |
| **企业安全与架构治理**  | ① `architecture-governance`<br>② Security Governance<br>③ `agentstandards-gate`<br>④ `autonomous-run-governance` | ① 引入 STRIDE/CAPEC 威胁建模与 arc42；<br>② 多厂商架构未就绪前**硬阻断**任务生成；<br>③ 给自主运行划定权限边界与审批点<br><br>参考：<sup><a href="https://github.com/github/spec-kit/blob/main/CHANGELOG.md">[2]</a>、<a href="https://github.com/github/spec-kit/blob/main/presets/catalog.community.json">[41]</a></sup>                                                                 |
| **存量迁移与专项合规**  | ① `aide-in-place`<br>② `a11y-governance`<br>③ `cross-platform-governance`                                        | ① 适配老系统原地技术栈迁移（X→Y）；<br>② WCAG 2.2 AA 无障碍审计；<br>③ Bash/PowerShell 跨平台脚本一致性<br><br>参考：<sup><a href="https://github.com/github/spec-kit/blob/main/presets/catalog.community.json">[41]</a></sup>                                                                                                                                                             |

#### (3) 主流 Extension 速查

| 赛道分类                           | 代表性 Extension（含配套生态）                                                                                                                     | 核心作用与落地亮点                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| ---------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **官方按需内置**                   | ① `git`<br>② `github`<br>③ `bug`<br>④ `assess`<br>⑤ `agent-context`                                                                                | ① `git` 管编号/时间戳分支、Monorepo 模板与 Conventional Commit 自动提交；<br>② `github` 同步 Issue；<br>③ `bug` 与 `assess` 提供官方修障与立项流<br><br>参考：<sup><a href="https://github.com/github/spec-kit/blob/main/newsletters/2026-June.md">[10]</a>、<a href="https://github.com/github/spec-kit/blob/main/README.zh-CN.md">[14]</a>、<a href="https://github.com/github/spec-kit/blob/main/extensions/git/README.md">[43]</a>、<a href="https://github.com/github/spec-kit/blob/main/extensions/github/README.md">[44]</a>、<a href="https://github.com/github/spec-kit/blob/main/extensions/git/git-config.yml">[45]</a></sup>                                                                                    |
| **企业研发看板与设计打通**         | ① `ado`（配 `ado` Bundle）<br>② Jira 生态（`jira-lifecycle` 工作流与 Jira Bundle）<br>③ GitHub Projects（`ghp` Bundle）<br>④ `gitlab`<br>⑤ `figma` | ① 打通企业任务看板：每次看板状态变更带**人工签字门禁（HITL）**；<br>② `figma` 通过 REST 或 MCP 把设计稿上下文直接喂进规格与方案<br><br>参考：<sup><a href="https://github.com/github/spec-kit/blob/main/CHANGELOG.md">[2]</a>、<a href="https://www.aiposthub.com/en/github-spec-kit-tops-150-000-stars-farewell-to-vibe-coding-how-does-spec-driven-development-sdd-bring-ai-coding-into-practice-en-2cba05/">[9]</a>、<a href="https://github.com/github/spec-kit/blob/main/extensions/catalog.community.json">[46]</a>、<a href="https://github.com/github/spec-kit/issues/5317">[47]</a></sup>                                                                                                                          |
| **确定性门禁与防漂移（热度最高）** | ① `DocGuard`<br>② `Checkwright`<br>③ `Quality Gates`<br>④ `Architecture Guard`<br>⑤ `agent-bdd`<br>⑥ `aee`<br>⑦ `agent-evidence`                   | 补齐“AI 只靠嘴上自觉”的硬伤：<br>① 跑真实文档契约校验；<br>② 代码确定性门禁；<br>③ 转 Gherkin+pytest 验收测试；<br>④ 构建防篡改证据台账与哈希绑定盲审<br><br>参考：<sup><a href="https://github.com/github/spec-kit/blob/main/CHANGELOG.md">[2]</a>、<a href="https://github.github.com/spec-kit/">[3]</a>、<a href="https://github.com/github/spec-kit/blob/main/extensions/catalog.community.json">[46]</a>、<a href="https://github.com/github/spec-kit/issues/4984">[48]</a>、<a href="https://github.github.com/spec-kit/community/extensions.html">[49]</a></sup>                                                                                                                                                     |
| **多仓协同与架构记忆**             | ① `Multirepo Workspace Orchestration`<br>② `Spec Status`<br>③ `adrkit`<br>④ `archive`<br>⑤ `specview`                                              | ① 微服务多仓库规格同步与进度盘点；<br>② `adrkit` 拉取并起草 ADR 决策记忆；<br>③ `archive` 归档已合并特性；<br>④ `specview` 浏览器可视化审规格<br><br>参考：<sup><a href="https://github.com/github/spec-kit/blob/main/CHANGELOG.md">[2]</a>、<a href="https://www.aiposthub.com/en/github-spec-kit-tops-150-000-stars-farewell-to-vibe-coding-how-does-spec-driven-development-sdd-bring-ai-coding-into-practice-en-2cba05/">[9]</a>、<a href="https://github.com/github/spec-kit/releases">[40]</a>、<a href="https://github.com/github/spec-kit/blob/main/extensions/catalog.community.json">[46]</a></sup>                                                                                                               |
| **垂直技术栈与评估桥接**           | ① `Azure Cosmos DB`<br>② `Superpowers Implementation Bridge`<br>③ `SpecJudge`<br>④ `okr`（OKR Bets）<br>⑤ `sizing`（T-Shirt Sizing Gate）          | ① 微软首个数据库扩展（按需注入约 1.5K Token 短索引 + 前后置 Hook）；<br>② 桥接 Superpowers 执行纪律；<br>③ `SpecJudge` 推荐省钱模型；<br>④ 前置业务假设与工作量把关<br><br>参考：<sup><a href="https://github.com/github/spec-kit/blob/main/newsletters/2026-August.md">[4]</a>、<a href="https://www.aiposthub.com/en/github-spec-kit-tops-150-000-stars-farewell-to-vibe-coding-how-does-spec-driven-development-sdd-bring-ai-coding-into-practice-en-2cba05/">[9]</a>、<a href="https://github.com/github/spec-kit/blob/main/extensions/catalog.community.json">[46]</a>、<a href="https://github.com/github/spec-kit/issues/5664">[50]</a>、<a href="https://github.com/AzureCosmosDB/spec-kit-cosmosdb">[51]</a></sup> |

### 2.4 社区风向洗牌

跑完 2026 一整年，社区取舍已很清晰，下表对照“上升主流”与“退场/踩坑项”：

| 演进维度           | 2026 年底越来越受重视的主流                                                                                                                                                                                                                                                                                                                                                                                                                                                       | 已被淘汰、弃用或不受待见的做法                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| ------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **规则执行力**     | **确定性门禁扩展 + 原生 Runtime Events**（用真实脚本在工具调用前硬拦截）<br><br>参考：<sup><a href="https://github.com/github/spec-kit/blob/main/newsletters/2026-July.md">[21]</a>、<a href="https://github.github.com/spec-kit/community/extensions.html">[49]</a>、<a href="https://github.com/github/spec-kit/issues/5886">[52]</a></sup>                                                                                                                                     | 纯靠自然语言在宪法里“劝 AI 自觉”（如 Issue #5632 实测写明 TDD 仍漏生成测试）<br><br>参考：<sup><a href="https://codemyspec.com/blog/github-spec-kit-guide">[6]</a></sup>                                                                                                                                                                                                                                                                                                                                                 |
| **交付闭环**       | `/speckit-converge`**闭环查漏**，配合真实测试套件兜底<br><br>参考：<sup><a href="https://github.com/github/spec-kit/blob/main/newsletters/2026-June.md">[10]</a>、<a href="https://www.paperclipped.de/en/blog/github-spec-kit-spec-driven-development/">[15]</a>、<a href="https://github.com/github/spec-kit/blob/main/templates/commands/converge.md">[53]</a></sup>                                                                                                           | 跑完 `/speckit-implement` 就直接收工，不管代码是否偏离原规格<br><br>参考：<sup><a href="https://github.com/github/spec-kit/blob/main/newsletters/2026-June.md">[10]</a></sup>                                                                                                                                                                                                                                                                                                                                            |
| **上下文与成本**   | ① `lean` / `command-density` 瘦身<br>② `SpecJudge` 选模型<br>③ Cosmos DB 式按需加载短索引<br><br>参考：<sup><a href="https://github.com/github/spec-kit/blob/main/newsletters/2026-August.md">[4]</a>、<a href="https://github.com/github/spec-kit/blob/main/newsletters/2026-September.md">[36]</a>、<a href="https://github.com/github/spec-kit/blob/main/presets/catalog.community.json">[41]</a>、<a href="https://github.com/AzureCosmosDB/spec-kit-cosmosdb">[51]</a></sup> | 大小任务一律灌满全套厚重模板，任由文档与 Token 爆炸<br><br>参考：<sup><a href="https://github.com/github/spec-kit/blob/main/newsletters/2026-August.md">[4]</a>、<a href="https://defract.dev/blog/github-spec-kit-vs-bmad-method">[8]</a>、<a href="https://github.com/github/spec-kit/blob/main/newsletters/2026-September.md">[36]</a></sup>                                                                                                                                                                          |
| **插件与团队分发** | ① 私有审核 Catalog<br>② 版本锁死的 **Role Bundles**<br>③ `--integration none` 代理中立仓<br><br>参考：<sup><a href="https://github.github.com/spec-kit/integrations/index.html">[24]</a>、<a href="https://github.com/github/spec-kit/blob/main/docs/extensions/catalogs.md/">[34]</a>、<a href="https://developer.microsoft.com/blog/from-spec-first-to-enterprise-ready-extending-github-spec-kit/">[54]</a></sup>                                                              | ① 团队直接从公网裸装三方扩展<br>② 把某款特定 IDE 的生成文件硬塞进公共仓库<br><br>参考：<sup><a href="https://github.github.com/spec-kit/integrations/index.html">[24]</a>、<a href="https://github.github.io/spec-kit/extensions/overview.html">[25]</a></sup>                                                                                                                                                                                                                                                           |
| **CLI 与运行环境** | ① PyPI 安装 `specify-cli`<br>② `--integration` 参数<br>③ Agent Skills 布局<br>④ Python/PS7 脚本与 `.specify/feature.json`<br><br>参考：<sup><a href="https://github.com/github/spec-kit/blob/main/CHANGELOG.md">[2]</a>、<a href="https://www.paperclipped.de/en/blog/github-spec-kit-spec-driven-development/">[15]</a>、<a href="https://github.com/github/spec-kit/blob/main/newsletters/2026-July.md">[21]</a></sup>                                                          | ① 已删除的 `--ai` / `--no-git` 参数<br>② 已弃用的 **PowerShell 5.1**<br>③ 已退役的 Windsurf / Roo Code / iFlow 集成<br>④ 老式 Git 分支硬耦合<br><br>参考：<sup><a href="https://github.com/github/spec-kit/blob/main/newsletters/2026-June.md">[10]</a>、<a href="https://www.paperclipped.de/en/blog/github-spec-kit-spec-driven-development/">[15]</a>、<a href="https://github.com/github/spec-kit/blob/main/newsletters/2026-July.md">[21]</a>、<a href="https://github.com/github/spec-kit/releases">[40]</a></sup> |

洗牌背后是一条朴素的工程逻辑：

**① 大家告别“纯提示词全自动生成（Spec-as-Source）”的幻想，把 Spec Kit 用回“可控的 Spec-First / Spec-Anchored 工程脚手架”**。

**②** 社区不再指望“改两行 Markdown 无损重编译全量代码”，而是把重心放在**可控边界、脚本硬校验和低成本维护**上<sup><a href="https://codemyspec.com/blog/github-spec-kit-guide">[6]</a></sup>。

> 1. 官方核心命令 `/speckit-specify` 至今默认只开新特性目录.
> 2. 不原生提供原地 `revise` 命令（GitHub Issue #4156 自 8 月起悬而未决），

## 3. 中大型项目落地

中大型企业项目真正卡脖子的不是“AI 写不出代码”，而是四个现实难题：

1. 老代码包袱重；
2. 大特性撑爆上下文；
3. 多人并行容易互踩；
4. 文档越攒越腐烂。

到 2026 年底，官方和一线团队已沉淀出 6 套经过验证的解法<sup><a href="https://github.com/github/spec-kit/blob/main/newsletters/2026-August.md">[4]</a>、<a href="https://github.github.io/spec-kit/how-to/existing-projects.html">[11]</a>、<a href="https://github.com/github/spec-kit/blob/main/docs/how-to/persisting-specs.md/">[12]</a>、<a href="https://github.com/github/spec-kit/blob/main/docs/how-to/complex-features.md">[13]</a></sup>。

### 3.1 六大实战打法

#### (1) 存量老系统

先说结论：别一上来就给几十万行老代码**倒推补写全套 Spec**。官方存量指南和微软企业实践都在踩刹车——除非**盘点文档本身就是交付目标**。

正确做法 <sup><a href="https://github.github.io/spec-kit/how-to/existing-projects.html">[11]</a></sup>：

1. 在**干净的独立分支**上跑 `specify init --here --force --integration <key>`。
2. 让 `/speckit-constitution` 深读仓库的 `README`、ADR、CI 配置和老代码，只提炼**团队当下真正在执行的规矩**。
3. 挑一个**边界清晰的增量切片**（如加 CSV 导出或只读 REST API），在 `spec.md` 里写死“本次新增什么 + **绝不能破坏哪些旧兼容红线**”。

维护百余文件级别的核心组件库，可参考开源仓 `DnsKitBundle` <sup><a href="https://github.com/mnriem/spec-kit-aspnet-brownfield-demo">[55]</a>、<a href="https://github.com/nowo-tech/DnsKitBundle/blob/main/docs/SPEC-KIT.md">[56]</a></sup>：

1. 建一份 `specs/001-baseline/`，配上 **100% 映射 `src/` 生产文件**的 `code-inventory.md`。
2. 后续每轮新特性建 `specs/002+`，上线后**同步回填**基线清单。

#### (2) 大特性拆解

典型坑：

1. 写规格、出方案、拆任务一路丝滑。
2. 一跑 `/speckit-implement` 做了一半触发上下文压缩（Compaction）。AI 立马忘掉架构原则、跳任务甚至胡乱改代码。

官方 `complex-features.md` 给出由轻到重的四级方案<sup><a href="https://github.com/github/spec-kit/blob/main/docs/how-to/complex-features.md">[13]</a></sup>：

<img src="imgs/ai-survey-261231-speckit-landscape-2026/图-大特性四级阶梯.svg" style="display: block; width: 800px;" alt="大特性四级阶梯">

<!-- 图片内容说明
路径：imgs/ai-survey-20-speckit-landscape-2026/图-大特性四级阶梯.svg
用途：展示拆解大特性上下文崩溃的四级阶梯方案
内容：顶部入口条「大特性 / 上下文将满」，上方提示「触发条件：仍超窗口（L1 → L2）；单 Phase 塞不下（L3 → L4）」；四级阶梯卡从左下到右上排列，卡间蓝色箭头连接：L1 分段限流（零配置，所有 Agent 通用，日常首选）、L2 子代理委派（每个 [P] 并行任务交给子代理）、L3 分段+子代理组合（按阶段限定范围 + 子代理并行）、L4 Spec-of-Specs（单个 Phase 塞不下才用规格拆规格）。
-->

> L1 零配置、所有 Agent 通用，日常首选。L4 仅当单个 Phase 都塞不下窗口时才用。

| 级别   | 策略名称                        | 具体怎么操作                                                                                           | 适用场景与代价                                                                                                                                                                                                                                                    |
| ------ | ------------------------------- | ------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **L1** | **分段限流（Scoping Runs）**    | ① 直接在命令后限定范围，如 `/speckit-implement 只执行 T001-T010 后停止并汇报`；<br>② 靠 `[X]` 断点续跑 | 所有 Agent 通用，零配置成本，日常首选<br><br>参考：<sup><a href="https://github.com/github/spec-kit/blob/main/docs/how-to/complex-features.md">[13]</a></sup>                                                                                                     |
| **L2** | **子代理委派（Sub-Agent）**     | ① 指令：`/speckit-implement 将每个 [P] 并行任务委派给子代理`；<br>② 每个子代理只拿单任务和局部方案     | 需 Copilot/Claude 等支持子代理，主会话不膨胀，并行快<br><br>参考：<sup><a href="https://github.com/github/spec-kit/blob/main/docs/how-to/complex-features.md">[13]</a></sup>                                                                                      |
| **L3** | **分段 + 子代理组合**           | 如 `/speckit-implement 仅执行 Core 阶段，并将 [P] 任务委派给子代理`                                    | 大型跨模块功能，环境支持子代理时的最优平衡<br><br>参考：<sup><a href="https://github.com/github/spec-kit/blob/main/docs/how-to/complex-features.md">[13]</a></sup>                                                                                                |
| **L4** | **Spec-of-Specs（规格拆规格）** | ① 先跑一轮总路线图（Roadmap Spec）；<br>② 再拆成多个独立子特性目录；<br>③ 各自走完整闭环               | 流程开销最大，仅当单个 Phase 都塞不下窗口时才用<br><br>参考：<sup><a href="https://github.com/github/spec-kit/blob/main/docs/how-to/complex-features.md">[13]</a>、<a href="https://github.com/github/spec-kit/blob/main/newsletters/2026-July.md">[21]</a></sup> |

#### (3) 四大 Spec 持久化模型

功能上线后，旧 `specs/` 留还是删？二期改需求，是改旧文件还是开新目录？不先定规矩，半年后仓库就会堆满没人敢信的“文档坟场”。

官方给出四种持久化模型，中大型团队按合规与协作习惯，二选一或三选一即可<sup><a href="https://github.com/github/spec-kit/blob/main/newsletters/2026-August.md">[4]</a>、<a href="https://github.com/github/spec-kit/blob/main/docs/how-to/persisting-specs.md/">[12]</a></sup>：

| 持久化模型                        | 需求变更怎么操作                                                         | 核心优势                     | 主要风险                                         | 最适合的团队                                                                                                                                                                                                                       |
| --------------------------------- | ------------------------------------------------------------------------ | ---------------------------- | ------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Flow-Forward（前向演进）**      | ①旧目录封存只读；<br>②变更一律开新编号目录（`002-`、`003-`）             | 审计链路清晰、无并发改写冲突 | 查“当前全貌”需串看多份历史记录                   | **企业中型/大型项目、有审计合规需求团队（最稳）**<br><br>参考：<sup><a href="https://github.com/github/spec-kit/blob/main/docs/how-to/persisting-specs.md/">[12]</a></sup>                                                         |
| **Living Spec（活体规格）**       | ①持续把 `spec.md` 维护为唯一真相；<br>②`plan/tasks` 视作可重生成的派生品 | 需求与实现始终对齐           | ①人工维护纪律要求高；<br>②需绕开默认新建目录习惯 | 产品契约稳定、核心领域模型清晰的团队<br><br>参考：<sup><a href="https://codemyspec.com/blog/github-spec-kit-guide">[6]</a>、<a href="https://github.com/github/spec-kit/blob/main/docs/how-to/persisting-specs.md/">[12]</a></sup> |
| **Constitution-Only（仅留宪法）** | ①交付后归档或清理 `specs/`；<br>②仓内只留 `constitution.md` 与外部需求库 | 仓库干净，零历史文档噪音     | 若外部系统（Jira/Wiki）未同步，容易丢设计初衷    | **已有成熟 Jira/Confluence 体系的大企业**<br><br>参考：<sup><a href="https://github.com/github/spec-kit/blob/main/docs/how-to/persisting-specs.md/">[12]</a></sup>                                                                 |
| **Flow-Back（回流互改）**         | ①写代码发现问题；<br>②直接回改任意文档；<br>③再手动对账                  | 灵活、迭代快                 | 极易出现文档与代码静默漂移                       | 沟通极紧密的小团队（中大型慎用）<br><br>参考：<sup><a href="https://github.com/github/spec-kit/blob/main/docs/how-to/persisting-specs.md/">[12]</a></sup>                                                                          |

#### (4) 多人并行隔离三板斧

**多人并行与多工具混用的隔离方案** 中大型团队每天多个特性并行，配好三板斧就能防撞车。

##### **① Git Worktree 物理隔离**

特性 `002` 和 `003` 各拉一个 Worktree 目录，分别跑 AI 代理；若必须在同一目录并发跑多代理，用环境变量 `SPECIFY_FEATURE_DIRECTORY` 加 `SPECIFY_FEATURE_NO_PERSIST=1` 防止抢写 `.specify/feature.json`<sup><a href="https://github.com/github/spec-kit/blob/main/docs/overview/core.md">[37]</a>、<a href="https://github.com/github/spec-kit/discussions/1826">[57]</a></sup>。

##### **② Monorepo 分支命名空间**

在 `git` 扩展里配 `branch_template: "{author}/{app}/{number}-{slug}"` 或时间戳编号，避免两人同时新建 `004-` 撞名<sup><a href="https://github.com/github/spec-kit/blob/main/extensions/git/git-config.yml">[45]</a>、<a href="https://github.com/github/spec-kit/blob/main/extensions/git/commands/speckit.git.feature.md">[58]</a></sup>。

##### **③ 代理中立仓库模式**

团队公共仓用 `specify init --integration none` 保持干净；成员本地用 `specify integration switch claude/copilot/cursor-agent` 切自己的工具；提 PR 前切回 `none` 并由 CI 卡点，避免各家配置在 Git 里打架<sup><a href="https://github.github.com/spec-kit/integrations/index.html">[24]</a></sup>。

#### (5) Bundle分发私有管理

**企业私有目录、Bundle 分发与内网断网治理** 

平台组不能放任开发者随手装公网插件。

**① 治理路线** <sup><a href="https://github.com/github/spec-kit/blob/main/docs/extensions/catalogs.md/">[34]</a>、<a href="https://github.github.io/spec-kit/overview/catalogs.html">[35]</a></sup>：

1. 社区或自研插件先过架构与安全组的人工审计，再托管到公司内网 HTTPS 私有 `catalog.json`；
2. 用 `.specify/extension-catalogs.yml` 或 `SPECKIT_CATALOG_URL` 统一接管；
3. 同时把官方社区源死死锁在 `discovery-only`（只准搜、禁直接装）。

**② 容易忽略的坑** <sup><a href="https://github.com/github/spec-kit/blob/main/extensions/README.md">[59]</a></sup>：

1. **扩展和预设加新目录默认是仅发现模式（需加 `--install-allowed`），而工作流、集成和 Bundle 一经添加默认就是可安装状态**，所以未过审的目录别提前配进去。
2. 项目里加了第一个私有目录文件后，默认内置源会被整层顶替，需连同内置源一并写进清单。

**③ 定型后** <sup><a href="https://skillhub.brabrix.com/items/newsletters-2026-march">[38]</a>、<a href="https://github.com/github/spec-kit/blob/main/docs/bundles/overview.md">[60]</a>、<a href="https://github.com/github/spec-kit/blob/main/docs/bundles/developing.md">[61]</a></sup>：

1. 把企业套装封进精确锁版本的 `bundle.yml`，新人一条 `specify bundle install` 即可拉齐。
2. 断网内网靠 wheel 内置核心包加离线 ZIP 配合 `--offline` 落地。

#### (6) 微服务多仓

**微服务多仓与研发管理栈联动** 跨仓协同方面<sup><a href="https://github.com/github/spec-kit/blob/main/CHANGELOG.md">[2]</a>、<a href="https://www.aiposthub.com/en/github-spec-kit-tops-150-000-stars-farewell-to-vibe-coding-how-does-spec-driven-development-sdd-bring-ai-coding-into-practice-en-2cba05/">[9]</a>、<a href="https://github.com/github/spec-kit/blob/main/extensions/catalog.community.json">[46]</a></sup>：

1. 2026 下半年社区推出了 `Multirepo Workspace Orchestration` 与 `Spec Status`，用来追踪跨服务规格状态。
2. 外部协同靠 `ado`、`jira-lifecycle`、`ghp`、`gitlab` 接入企业看板，并插入人工签字门禁。
3. 架构记忆配 `adrkit` 沉淀 ADR，并在规划前自动拉入上下文，补齐“光靠一份宪法记不住历史决策”的短板。

### 3.2 上升路线 vs 淘汰坑位

> 中大型落地的“上升路线 vs 淘汰坑位”。

| 落地维度       | 越来越受重视的主流实践                                                                                                                                                                                                                                                                                                                                                     | 正在被淘汰 / 高频翻车做法                                                                                                                                                                                                                                             |
| -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **存量接入**   | 扫描老代码提炼真实宪法，挑小切片渐进推进<br><br>参考：<sup><a href="https://github.github.io/spec-kit/how-to/existing-projects.html">[11]</a></sup>                                                                                                                                                                                                                        | 上来给几十万行老仓倒推补写全量历史 Spec<br><br>参考：<sup><a href="https://github.github.io/spec-kit/how-to/existing-projects.html">[11]</a></sup>                                                                                                                    |
| **上下文控制** | ① 分段限流；<br>② 子代理隔离；<br>③ `AGENTS.md`/`CLAUDE.md` 与宪法分工<br><br>参考：<sup><a href="https://wavect.io/blog/github-spec-kit-production-guide/">[7]</a>、<a href="https://github.com/github/spec-kit/blob/main/docs/how-to/complex-features.md">[13]</a></sup>                                                                                                 | ① 单次 `/speckit-implement` 一口气跑几十个任务；<br>② 宪法写成万字大部头<br><br>参考：<sup><a href="https://codemyspec.com/blog/github-spec-kit-guide">[6]</a>、<a href="https://github.com/github/spec-kit/blob/main/docs/how-to/complex-features.md">[13]</a></sup> |
| **质量兜底**   | ① `converge` 初筛；<br>② 真实单测/集成测试/CI；<br>③ 确定性门禁扩展<br><br>参考：<sup><a href="https://github.com/github/spec-kit/blob/main/CHANGELOG.md">[2]</a>、<a href="https://github.com/nowo-tech/DnsKitBundle/blob/main/docs/SPEC-KIT.md">[56]</a>、<a href="https://github.com/nashtech-garage/focus-list-speckit-walkthrough/blob/main/README.md">[62]</a></sup> | 迷信“宪法写了 TDD 就会照做”，不看代码 Diff 直接合 PR<br><br>参考：<sup><a href="https://github.com/github/spec-kit/blob/main/newsletters/2026-August.md">[4]</a>、<a href="https://codemyspec.com/blog/github-spec-kit-guide">[6]</a></sup>                           |
| **文档治理**   | ① `lean` 控体积；<br>② `Flow-Forward` / `Constitution-Only` 定时归档<br><br>参考：<sup><a href="https://github.com/github/spec-kit/blob/main/docs/how-to/persisting-specs.md/">[12]</a>、<a href="https://github.com/github/spec-kit/blob/main/newsletters/2026-September.md">[36]</a></sup>                                                                               | ① 放任 `specs/` 无限膨胀；<br>② 社区实录：文档占全仓 73%，引发评审崩溃后退坑<br><br>参考：<sup><a href="https://github.com/github/spec-kit/blob/main/newsletters/2026-August.md">[4]</a></sup>                                                                        |
| **自动化安全** | ① 人工审过脚本再跑工作流；<br>② 无头模式显式禁用默认 `--yolo` 放行<br><br>参考：<sup><a href="https://wavect.io/blog/github-spec-kit-production-guide/">[7]</a>、<a href="https://www.paperclipped.de/en/blog/github-spec-kit-spec-driven-development/">[15]</a></sup>                                                                                                     | ① 直接跑陌生仓库的 Workflow Shell 步骤；<br>② 官方明言：无沙箱、以本机用户权限执行<br><br>参考：<sup><a href="https://wavect.io/blog/github-spec-kit-production-guide/">[7]</a>、<a href="https://github.github.io/spec-kit/overview/catalogs.html">[35]</a></sup>    |

## 4. 年底主流方法深挖

### 4.1 用得怎么样

#### (1) 结论：缺独立 ROI 研究

先给结论：**截至 2026 年底，行业依然缺乏大样本、严格双盲对照的独立第三方企业级 ROI 研究**。流传的提效数据主要来自企业高管媒体自述、微软团队自测、竞品厂商小样本基准和一线开发者记账，必须分清口径。

#### (2) 正向验证案例

正向验证里，最具代表性的企业具名案例是法国国铁科技子公司 **SNCF Connect & Tech**。CTO Emmanuel Cordente 在 2026 年 6 月接受 *CIO Online* 采访时自述<sup><a href="https://sddobservatory.com/frameworks/spec-kit/">[1]</a>、<a href="https://github.com/github/spec-kit/blob/main/newsletters/2026-June.md">[10]</a>、<a href="https://www.paperclipped.de/en/blog/github-spec-kit-spec-driven-development/">[15]</a></sup>：

1. 引入包括 GitHub Spec Kit 在内的开源 SDD 框架后，团队交付速度提升 **2–4 倍**。
2. 他也直言，**Token 成本上涨**与**治理复杂度**是落地痛点。

微软生态这边，首席工程师 Apoorv Gupta 在 6 月与 10 月连续发文背书，凝练出“**规格质量 = 输出质量**”。Azure Cosmos DB 团队官方实测显示<sup><a href="https://github.com/github/spec-kit/blob/main/newsletters/2026-September.md">[36]</a>、<a href="https://github.com/AzureCosmosDB/spec-kit-cosmosdb">[51]</a>、<a href="https://developer.microsoft.com/blog/from-spec-first-to-enterprise-ready-extending-github-spec-kit/">[54]</a></sup>：

1. 挂载前后置 Hook 扩展后，代码对数据库最佳实践的遵循度提升约 **10%**。
2. 他们仓库的跨模型确定性自测显示，微模式、组件模式和脚手架的结构一致性分别达 **80%–95%**、**75%–90%** 和 **85%–95%**。

真实存量改造方面，案例覆盖<sup><a href="https://github.com/mnriem/spec-kit-aspnet-brownfield-demo">[55]</a>、<a href="https://github.com/mnriem/spec-kit-go-brownfield-demo/blob/main/WORKSHOP.md">[63]</a></sup>：

1. 9.85 万行 Go+React 的 NASA Hermes（净增 1,578 行交付 Web 遥测看板）；
2. 30.7 万行的 ASP.NET CMS；42 万行、180 个 Maven 模块的 Eclipse Piranha；
3. 以及 2.6K Stars 的 `agentic-context-engine` 和 90 年代老牌开源工作台 `Debrief`。

#### (3) 独立实测与反面冷水

##### ① CodeMySpec 26 阶段基准

2026 年 12 月，同类 SDD 工具厂商 CodeMySpec 发布开源小样本基准（`N=3`，对象 Spec Kit `v1.5.0`）：

用单页 CRM 简报盲测 26 个端到端浏览器阶段，Spec Kit 仅凭简报:

1. 中位数过 **10/26** 关（三次过 12、10、7 关，中位 API 成本 **$2.53**，耗时 **16.1 分钟**）
2. 与 OpenSpec（11/26）、CodeMySpec 自家工具（11/26）接近
3. 高于 BMAD（7/26）和 Superpowers（7/26）。

喂进**完整详尽的 Spec** 后，三次全部 **26/26 满分通关**。

实验属小样本，且由同行发起，需留意各工具自选技术栈与自动裁判的差异；但它点破核心规律：**简报漏掉的业务细节，Spec Kit 一样会漏；它放大的永远是好规格的威力**<sup><a href="https://codemyspec.com/blog/github-spec-kit-guide">[6]</a></sup>。

##### ② 成本与过度仪式感

成本与过度仪式感的负面案例同样值得警惕。

Scott Logic 团队（Colin Eberhardt）对比同一个 689 行代码的小功能<sup><a href="https://defract.dev/blog/github-spec-kit-vs-bmad-method">[8]</a>、<a href="https://www.paperclipped.de/en/blog/github-spec-kit-spec-driven-development/">[15]</a></sup>：

1. 直接迭代对话只花 **23 分钟**（8 分钟 AI + 15 分钟人审）；
2. 跑 Spec Kit 全流程却吐出 **2,577 行 Markdown**，吃掉 **33.5 分钟 AI 运行 + 约 3.5 小时人工审文档**，耗时放大约 **9 倍以上**。

社区开发者 Chew Loong Nian 测出<sup><a href="https://github.com/github/spec-kit/blob/main/newsletters/2026-September.md">[36]</a></sup>：

1. 默认重流程单次可烧掉 **18,799 个提示词 Token**，切到官方 `lean` 预设后压降到 **863 Token**（暴降 **95.4%**）。

一线个人记账也印证“挑场景用”<sup><a href="https://github.com/github/spec-kit/blob/main/newsletters/2026-August.md">[4]</a>、<a href="https://github.com/github/spec-kit/blob/main/newsletters/2026-June.md">[10]</a></sup>：

1. 日本工程师 `ta_kawano` 跑一轮中等增量特性约 **$31、34 分钟**（测试从 301 增至 331 个）；
2. 俄罗斯开发者在 `vc.ru` 连试四个项目后评估 Spec Kit 适合约 **30%** 的日常需求；
3. 韩国开发者 `chae_eun_ini` 发“退坑长文”——连做 13 个特性后 `specs/` 膨胀到 12,931 行（占全仓 17,590 行代码的 **73%**），人看不动文档，沦为点同意的工具人，最终迁回轻量自建流程

#### (4) 实测图表与数据来源

<img src="imgs/ai-survey-261231-speckit-landscape-2026/图-26阶段通关对比.svg" style="display: block; width: 800px;" alt="26阶段通关对比">

<!-- 图片内容说明
路径：imgs/ai-survey-20-speckit-landscape-2026/图-26阶段通关对比.svg
用途：对比各工具仅给简报与给完整规格时的 26 阶段通关数
内容：标题「实测数据揭示边界：完整规格满分通关，小任务与重提示词代价显著」；小标题「一、26 阶段 CRM 端到端实测通关数（中位数，满分 26）」。图例：完整规格 / Spec Kit 仅简报 / 同类框架仅简报。说明行：N=3 轮测试中位数 · 仅简报中位耗时 16.1 分钟 / 成本 $2.53（默认选型 Django + SQLite）；喂入完整规格后全部达成 26/26。横向条形：Spec Kit v1.5（完整规格）26/26 满分通关；OpenSpec（仅简报）11；CodeMySpec Skills（仅简报）11；Spec Kit v1.5（仅简报）10；BMAD（仅简报）7；Superpowers（仅简报）7。横轴刻度 0 / 5 / 10 / 15 / 20 / 26（满分）。
-->

<img src="imgs/ai-survey-261231-speckit-landscape-2026/图-Token与耗时对比.svg" style="display: block; width: 800px;" alt="Token与耗时对比">

<!-- 图片内容说明
路径：imgs/ai-survey-20-speckit-landscape-2026/图-Token与耗时对比.svg
用途：展示标准流程与 lean 预设 Token 消耗及小功能耗时对比
内容：上下两节横向条形图。上节「二、单次工作流提示词 Token 消耗对比（Tokens）」：图例标准流程 / lean 预设；说明「社区 Token 成本拆解（Chew Loong Nian）· 启用 lean 预设可将单次工作流提示词体积压降 95.4%」；标准完整 Spec Kit 流程 18,799（橙色条），启用 lean 预设 863（青色条），标注 -95.4%；横轴 0–20,000（每 5,000 一档）。下节「三、简单小功能开发与评审总耗时对比（分钟）」：图例人工评审（红色）/ 代理执行（紫色）；说明「Scott Logic 689 行代码功能实测 · Spec Kit 全流程额外产出 2,577 行 Markdown 规格文档，人工评审耗时占总耗时 86%」；Spec Kit 全流程 243.5 分钟（3.5h 人工评审 + 33.5m 代理），标注约 9 倍开销；直接迭代对话 23 分钟（15m 人工 + 8m 代理）；横轴 0–250 分钟。底部三行图注：三组独立社区实测呈现 Spec Kit 真实性价比边界——顶层 26 阶段 CRM 盲测各框架仅凭简报卡在 7-11 关，喂入完整规格后全部 26/26；中层 lean 预设把流程 Token 压降 95.4%；底层警示简单小功能强走全套流程，人工评审耗时放大约 9 倍。
-->

> 图片数据来源： [CodeMySpec (Spec Kit v1.5 26阶段基准实测)](https://codemyspec.com/blog/github-spec-kit-guide) · [GitHub Spec Kit 2026年9月月报 (lean 预设 Token 对比)](https://github.com/github/spec-kit/blob/main/newsletters/2026-September.md) · [Paperclipped (引述 Scott Logic 小功能实测)](https://www.paperclipped.de/en/blog/github-spec-kit-spec-driven-development/) · [Defract (Spec Kit 耗时开销分析)](https://defract.dev/blog/github-spec-kit-vs-bmad-method)

### 4.2 核心工作流

#### (1) 完整门禁版 SDD 流水线

定位：企业复杂特性主力。

分工铁律：**AI 起草文档、推演方案和写代码；开发者定边界、卡门禁、跑真实测试**。

完整十步如下 <sup><a href="https://wavect.io/blog/github-spec-kit-production-guide/">[7]</a>、<a href="https://www.paperclipped.de/en/blog/github-spec-kit-spec-driven-development/">[15]</a>、<a href="https://github.github.io/spec-kit/reference/agentic-sdd.html">[18]</a></sup>。

<img src="imgs/ai-survey-261231-speckit-landscape-2026/图-十步门禁流水线.svg" style="display: block; width: 800px;" alt="十步门禁流水线">

<!-- 图片内容说明
路径：imgs/ai-survey-20-speckit-landscape-2026/图-十步门禁流水线.svg
用途：展示流程一完整门禁版 SDD 核心流水线的十步顺序与 Converge 回流
内容：双行十节点流程：上排 0 建宪 → 1 需求 → 2 澄清需求歧义 → 3 拟定技术方案 → 4 复核需求质量，经折线下接 5 任务 → 6 跨文档对账 → 7 实施 → 8 Converge → 9 验收。节点描边含义：蓝色 = 主流程，橙色 = 人工门禁（2 澄清需求歧义、4 复核需求质量、6 跨文档对账），青色 = 8 Converge，绿色 = 9 验收。底部青色虚线从 8 Converge 回流到 7 实施，标注「有追加任务」。淡红色虚线 = 门禁未通过的失败回退：上排两条分别从 2 澄清需求歧义回退到 1 需求（标注「仍有歧义 → 回 1 / 重跑 2」）、从 4 复核需求质量回退到 2 澄清需求歧义（标注「清单未过 → 回 1/2 修规格」）；下排左侧一条从 6 跨文档对账回退到 5 任务（标注「对账未过 → 按归属回 1/2/3/5 改」）。
-->

> 图片备注：
> 
> 1.  三个橙色门禁为可选步骤，开发者按需决定是否采用。
> 2. 淡红色虚线是门禁未通过的失败回退，注意虚线上方标注的是回退步骤列表，开发者按需决定回退到哪步
> 3. `/speckit-clarify` 最多抛 5 个问题；
> 4. `/speckit-checklist` 要求 ≥80% 条目带需求溯源编号并由人工打 `[x]`；
> 5. `/speckit-converge` 只追加 `missing / partial / contradicts / unrequested` 任务。

| 阶段                        | 执行入口                                               | 核心产出物                                                                                 | 这一步在做什么 & 搭配技术                                                                                                                                                                                                                                                                                                                                                                                                                                       | 开发者必须亲自做什么                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| --------------------------- | ------------------------------------------------------ | ------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **0. 初始化与建宪**         | 终端 `specify init` ；<br>聊天 `/speckit-constitution` | ① `.specify/`<br>② `.specify/memory/constitution.md`                                       | ① 装脚手架，按需装 `git`/预设；<br>② 深度扫描现有仓库，沉淀项目宪法<br><br>参考：<sup><a href="https://github.github.io/spec-kit/how-to/existing-projects.html">[11]</a>、<a href="https://github.github.io/spec-kit/quickstart.html">[64]</a></sup>                                                                                                                                                                                                            | ① 删掉虚构的空话，只留真红线；<br>② 和 `AGENTS.md`/`CLAUDE.md` 划清边界<br><br>参考：<sup><a href="https://wavect.io/blog/github-spec-kit-production-guide/">[7]</a>、<a href="https://github.github.io/spec-kit/how-to/existing-projects.html">[11]</a></sup>                                                                                                                                                                                                                                                                                                                                               |
| **1. 定义需求**             | 聊天 `/speckit-specify`                                | ① `specs/NNN-xxx/spec.md`<br>② `checklists/requirements.md`                                | 只写：① “做什么、为什么”；<br>② 用户故事（P1/P2…）；<br>③ Given/When/Then 场景；<br>④ `FR-*` 与 `SC-*`；<br>不写技术栈<br><br>参考：<sup><a href="https://github.github.io/spec-kit/reference/agentic-sdd.html">[18]</a>、<a href="https://github.com/github/spec-kit/blob/main/templates/spec-template.md">[65]</a></sup>                                                                                                                                      | ① 给清业务边界和**旧功能兼容红线**；<br>② 盯紧 AI 标出的 `[NEEDS CLARIFICATION]`<br><br>参考：<sup><a href="https://github.github.io/spec-kit/how-to/existing-projects.html">[11]</a>、<a href="https://github.com/github/spec-kit/blob/main/templates/spec-template.md">[65]</a></sup>                                                                                                                                                                                                                                                                                                                      |
| **2. 澄清需求歧义（门禁）** | 聊天 `/speckit-clarify`                                | 更新后的 `spec.md`                                                                         | ① AI 按功能、数据、UX、非功能、边界等维度扫盲区，抛最多 5 个关键问题（如并发、旧数据兼容、令牌过期）；<br>② 把结论写回规格；配额用完仍有高风险空白会标 `Deferred`<br><br>参考：<sup><a href="https://github.github.io/spec-kit/reference/agentic-sdd.html">[18]</a>、<a href="https://sph.sh/en/posts/github-speckit-ai-specification-framework/">[66]</a>、<a href="https://github.com/github/spec-kit/blob/main/templates/commands/clarify.md">[87]</a></sup> | 拍板业务和边界取舍，不让 AI 瞎猜；<br>**门禁未过**：仍有歧义先重跑 `/speckit-clarify`（可指定焦点），需求本身缺失或写错则回退 **1 `/speckit-specify`** 改 `spec.md`，改完再进 **3 `/speckit-plan`**<br><br>参考：<sup><a href="https://github.github.io/spec-kit/reference/agentic-sdd.html">[18]</a>、<a href="https://sph.sh/en/posts/github-speckit-ai-specification-framework/">[66]</a>、<a href="https://www.cnblogs.com/uniqueDong/p/21445296">[67]</a>、<a href="https://github.com/github/spec-kit/blob/main/templates/commands/clarify.md">[87]</a></sup>                                          |
| **3. 拟定技术方案**         | 聊天 `/speckit-plan`                                   | ① `plan.md`<br>② `research.md`<br>③ `data-model.md`<br>④ `contracts/`<br>⑤ `quickstart.md` | ① 把需求落成可执行技术设计：敲定技术栈、架构边界、表结构、接口契约；<br>② 自动做一遍宪法合规检查（Constitution Check）<br><br>参考：<sup><a href="https://github.com/github/spec-kit/blob/main/templates/commands/plan.md">[68]</a>、<a href="https://github.com/github/spec-kit/blob/main/templates/plan-template.md">[69]</a></sup>                                                                                                                           | ① **显式锁死技术栈和既有框架**（防 AI 乱选栈）；<br>② 审查违例豁免理由<br><br>参考：<sup><a href="https://codemyspec.com/blog/github-spec-kit-guide">[6]</a>、<a href="https://github.com/github/spec-kit/blob/main/templates/plan-template.md">[69]</a></sup>                                                                                                                                                                                                                                                                                                                                               |
| **4. 复核需求质量（门禁）** | 聊天 `/speckit-checklist`                              | `checklists/<domain>.md`                                                                   | ① 按安全/API/UX 等维度生成“需求单元测试表”，检查需求是否完整、清晰、一致、可测、覆盖边界；<br>② ≥80% 条目带需求溯源编号；AI 不得替评审人勾 `[x]`<br><br>参考：<sup><a href="https://github.github.io/spec-kit/reference/agentic-sdd.html">[18]</a>、<a href="https://github.com/github/spec-kit/blob/main/templates/commands/checklist.md">[70]</a></sup>                                                                                                       | ① 人工复核：质量项满足才手动打 `[x]`；没打勾，`/speckit-implement` 会弹提醒拦住；<br>② **门禁未过**：退回 **2 澄清需求歧义** 补歧义或 **1 定义需求** 改 `spec.md`；需求变动影响设计就重跑 **3 拟定技术方案**，再回来复核<br><br>参考：<sup><a href="https://github.github.io/spec-kit/reference/agentic-sdd.html">[18]</a>、<a href="https://github.com/github/spec-kit/blob/main/templates/commands/checklist.md">[70]</a>、<a href="https://github.github.com/spec-kit/quickstart.html">[71]</a></sup>                                                                                                     |
| **5. 任务拆解**             | 聊天 `/speckit-tasks`                                  | `specs/NNN-xxx/tasks.md`                                                                   | ① 按 Setup → Foundational → User Story → Polish 拆成有序小任务；<br>② 标 `[P]` 并行位和精确文件路径<br><br>参考：<sup><a href="https://github.com/github/spec-kit/blob/main/templates/commands/tasks.md">[72]</a>、<a href="https://github.com/github/spec-kit/blob/main/templates/tasks-template.md">[73]</a></sup>                                                                                                                                            | ① 检查任务粒度够不够细；<br>② 检查测试任务是否真拆出来了（防漏测试）<br><br>参考：<sup><a href="https://codemyspec.com/blog/github-spec-kit-guide">[6]</a>、<a href="https://github.com/nashtech-garage/focus-list-speckit-walkthrough/blob/main/README.md">[62]</a></sup>                                                                                                                                                                                                                                                                                                                                   |
| **6. 跨文档对账（门禁）**   | 聊天 `/speckit-analyze`                                | 只读一致性分析报告                                                                         | ① 只读静态扫 `spec.md`、`plan.md`、`tasks.md`；<br>② 揪出字段名打架、需求漏覆盖、宪法违背，按 CRITICAL/HIGH/MEDIUM/LOW 分级<br><br>参考：<sup><a href="https://github.github.io/spec-kit/reference/agentic-sdd.html">[18]</a>、<a href="https://github.com/github/spec-kit/blob/main/templates/commands/analyze.md">[88]</a></sup>                                                                                                                              | ① 看报告，按问题归属回源头改：需求问题 → **1 `/speckit-specify`** 或 **2 `/speckit-clarify`**；设计问题 → **3 `/speckit-plan`**；任务问题 → **5 `/speckit-tasks`**；<br>② 改完重跑 `/speckit-analyze` 直到无重大冲突；CRITICAL 先解决再进实施<br><br>参考：<sup><a href="https://github.github.io/spec-kit/reference/agentic-sdd.html">[18]</a>、<a href="https://github.github.com/spec-kit/quickstart.html">[71]</a>、<a href="https://github.github.io/spec-kit/how-to/evolving-specs.html">[74]</a>、<a href="https://github.com/github/spec-kit/blob/main/templates/commands/analyze.md">[88]</a></sup> |
| **7. 分段实施**             | 聊天 `/speckit-implement`                              | ① 业务代码<br>② 测试代码<br>③ 更新 `tasks.md` 勾选项                                       | ① 按依赖顺序落代码；<br>② 大特性传范围词分段跑，或委派子代理并行跑 `[P]` 任务<br><br>参考：<sup><a href="https://github.com/github/spec-kit/blob/main/docs/how-to/complex-features.md">[13]</a>、<a href="https://github.github.io/spec-kit/reference/agentic-sdd.html">[18]</a></sup>                                                                                                                                                                          | ① 控每次执行范围，防上下文退化；<br>② 分段看 Diff，跑偏立马叫停<br><br>参考：<sup><a href="https://github.com/github/spec-kit/blob/main/docs/how-to/complex-features.md">[13]</a>、<a href="https://github.com/nashtech-garage/focus-list-speckit-walkthrough/blob/main/README.md">[62]</a></sup>                                                                                                                                                                                                                                                                                                            |
| **8. 闭环收敛**             | 聊天 `/speckit-converge`                               | 在 `tasks.md` 末尾只追加 `## Phase N: Convergence`（或输出 `✅ Converged`）                 | ① 对照规格、方案、任务和宪法扫代码；<br>② 把缺漏按 `missing / partial / contradicts / unrequested` 追加成新任务<br><br>参考：<sup><a href="https://github.com/github/spec-kit/blob/main/newsletters/2026-June.md">[10]</a>、<a href="https://github.com/github/spec-kit/blob/main/templates/commands/converge.md">[53]</a></sup>                                                                                                                                | ① 有追加任务，就再跑 Step 7 和 Step 8，直到收敛；<br>② 打回多写的 `unrequested` 代码<br><br>参考：<sup><a href="https://github.github.io/spec-kit/reference/agentic-sdd.html">[18]</a>、<a href="https://github.com/github/spec-kit/blob/main/templates/commands/converge.md">[53]</a></sup>                                                                                                                                                                                                                                                                                                                 |
| **9. 真实工程验收**         | 本地终端 + Git PR + CI/CD                              | 合入主干的代码与归档制品                                                                   | ① 跑真实单测/集成测试（Testcontainers/Playwright）；<br>② 跑 Lint 与 `DocGuard`/`Checkwright` 门禁<br><br>参考：<sup><a href="https://github.com/github/spec-kit/blob/main/CHANGELOG.md">[2]</a>、<a href="https://github.com/nowo-tech/DnsKitBundle/blob/main/docs/SPEC-KIT.md">[56]</a>、<a href="https://www.cnblogs.com/lying7/p/23916169">[75]</a></sup>                                                                                                   | ① 人工终审全量代码 Diff；<br>② 跑通核心业务；<br>③ 按团队模型归档或留存规格<br><br>参考：<sup><a href="https://github.com/github/spec-kit/blob/main/docs/how-to/persisting-specs.md/">[12]</a>、<a href="https://github.com/nashtech-garage/focus-list-speckit-walkthrough/blob/main/README.md">[62]</a></sup>                                                                                                                                                                                                                                                                                               |

#### (2) 三轨研发流

定位：按任务特性分流（立项 assess + 交付 SDD + 修障 bug）。

成熟团队不会拿一把锤子敲所有钉子。2026 下半年，他们按需求确定性分流<sup><a href="https://github.com/github/spec-kit/blob/main/README.zh-CN.md">[14]</a>、<a href="https://github.com/github/spec-kit">[17]</a></sup>。

<img src="imgs/ai-survey-261231-speckit-landscape-2026/图-三轨研发流.svg" style="display: block; width: 800px;" alt="三轨研发流">

<!-- 图片内容说明
路径：imgs/ai-survey-20-speckit-landscape-2026/图-三轨研发流.svg
用途：展示按需求确定性分流的四条去向（立项评估 / SDD / Bug 流程 / 普通对话）
内容：左侧判断菱形「需求确定性」向右分出五条连线：模糊新想法 → assess 五步立项，再分 go → /speckit-specify 进入 SDD，needs-clarification / kill → 补充或放弃；复杂特性 → /speckit-specify 进入 SDD；线上缺陷 → bug 流程：bug-assess → bug-fix → bug-test；10 分钟能审完的微调 → 普通对话搞定。
-->

> 模糊新想法先走 `assess`，拿到 `go` 再进 `/speckit-specify`；线上缺陷走 `bug`；10 分钟能审完的微调直接跳过。

**① 模糊新想法先走**`assess`<sup><a href="https://github.com/github/spec-kit/blob/main/README.zh-CN.md">[14]</a>、<a href="https://github.com/mnriem/spec-kit-copilot-plugin-demo">[22]</a>、<a href="https://github.com/github/spec-kit/blob/main/docs/bundles/overview.md">[60]</a>、<a href="https://github.com/github/spec-kit/blob/main/extensions/assess/commands/speckit.assess.research.md">[76]</a></sup>：

装 `specify bundle install assess`，跑完 `intake → research（强制含反面证据）→ define → shape → decide`。
拿到 `go` 结论再转入 `/speckit-specify`，少做伪需求。

**② 线上缺陷直接走**`bug`<sup><a href="https://github.com/github/spec-kit/blob/main/README.zh-CN.md">[14]</a>、<a href="https://github.com/github/spec-kit/issues/4495">[19]</a>、<a href="https://github.com/github/spec-kit/issues/2870">[20]</a></sup>：

装 `specify bundle install bugfix`，跑 `bug-assess` → 人工确认根因 → `bug-fix` → `bug-test`（验证复现用例通过）。轻量闭环不折腾。

**③ 复杂特性走完整 SDD，微调直接跳过**<sup><a href="https://defract.dev/blog/github-spec-kit-vs-bmad-method">[8]</a>、<a href="https://www.paperclipped.de/en/blog/github-spec-kit-spec-driven-development/">[15]</a></sup>：

10 分钟能写完并审完的文案修改、单行配置调整，直接跳出 Spec Kit，用普通对话搞定。

<!--
#### (3) YAML 编排流水线

Speckit 支持流水线编排，可以把开发流程固化进脚本，或 CI/CD 时写成声明式 YAML 工作流 <sup><a href="https://github.github.io/spec-kit/workflows/overview.html">[29]</a>、<a href="https://github.com/github/spec-kit/blob/main/docs/workflows/api.md/">[30]</a>、<a href="https://github.com/github/spec-kit/issues/2142">[31]</a></sup>。

**适合的场景**：

1. **固定多步流程带人工审批门禁**：在 spec / plan 后插 `gate`，暂停待审，再 `specify workflow resume <run_id>` 续跑<sup><a href="https://github.github.io/spec-kit/workflows/overview.html">[29]</a>、<a href="https://github.com/github/spec-kit/blob/main/docs/workflows/api.md/">[30]</a>、<a href="https://github.com/github/spec-kit/blob/main/docs/workflows/cli.md">[77]</a></sup>。
2. **长流程中断可恢复**：每次运行独立 `run_id`，状态落盘 `state.json`，已完成步骤不重复执行<sup><a href="https://github.com/github/spec-kit/blob/main/docs/workflows/api.md/">[30]</a></sup>。
3. **多代理、分阶段选模型**：workflow 或单步可指定 `integration`、`model`，按阶段切换 CLI 代理<sup><a href="https://github.github.io/spec-kit/workflows/overview.html">[29]</a>、<a href="https://github.com/github/spec-kit/issues/2142">[31]</a></sup>。
4. **外围接真实脚本校验**：如 `implement` 后跑 `pytest -q`，或用 `specify workflow status --json` 接进 CI/发布系统<sup><a href="https://github.github.io/spec-kit/workflows/overview.html">[29]</a>、<a href="https://github.com/github/spec-kit/blob/main/docs/workflows/cli.md">[77]</a></sup>。

**不适合**：小修小改、一次性任务；纯确定性 CI/CD（官方明确 Workflow 不等同于 GitHub Actions）；无人值守自动合并（shell 步骤无能力沙箱，`requires` 非权限门禁，社区目录只查格式不审代码）；只有 IDE 代理、无 CLI 代理的团队（command/prompt 步骤要求集成支持 CLI 执行）<sup><a href="https://github.github.io/spec-kit/workflows/overview.html">[29]</a>、<a href="https://github.github.io/spec-kit/workflow-steps/types.html">[89]</a>、<a href="https://github.github.io/spec-kit/community/workflows.html">[90]</a></sup>。

代码如下：

```yaml
# AI 根据 Spec Kit v1.5 官方 Workflow API 规范生成的企业门禁工作流示例
schema_version: "1.0"
workflow:
  id: "enterprise-sdd-gated"
  name: "Enterprise Gated SDD Pipeline"
  version: "1.0.0"

inputs:
  spec:
    type: string
    required: true

steps:
  - id: specify
    type: command
    command: speckit.specify
    input:
      args: "{{ inputs.spec }}"

  - id: review_spec
    type: gate
    message: "请人工审阅 spec.md，确认业务边界与兼容红线无误"
    options: ["approve", "reject"]
    on_reject: abort

  - id: plan
    type: command
    command: speckit.plan
    input:
      args: "严格遵循项目宪法及现有技术栈，不引入未经审批的新依赖"

  - id: review_plan
    type: gate
    message: "请技术负责人审阅 plan.md 与 data-model.md"
    options: ["approve", "reject"]
    on_reject: retry

  - id: tasks
    type: command
    command: speckit.tasks

  - id: implement
    type: command
    command: speckit.implement

  - id: run_real_tests
    type: shell
    run: "pytest -q"
    continue_on_error: false
```

这份代码中：

1. CLI 引擎统一调度底层代理 CLI，在关键节点由 `type: gate` 人工审批门禁和 `type: shell` 真实测试的 `step` 把关。
2. 运行状态实时写盘到 `.specify/workflows/runs/<run_id>/state.json`；
3. 卡在审批或报错中断后，跑 `specify workflow resume <run_id>` 就能无缝续跑。
4. 还能用 **Overlay** 在不改原文件的前提下插拔安全审查节点。

配好后，你还能用 `specify workflow status <run_id> --json` 把审批状态和门禁进度接进 GitHub Actions 或内部发布系统 <sup><a href="https://github.com/github/spec-kit/blob/main/newsletters/2026-June.md">[10]</a>、<a href="https://github.com/github/spec-kit/blob/main/newsletters/2026-September.md">[36]</a>、<a href="https://github.com/github/spec-kit/blob/main/docs/workflows/cli.md">[77]</a></sup>。
-->

#### (3) 配套技术栈

> 主流配套技术栈一览。

Spec Kit 从不单打独斗，企业落地通常会配齐下面四层搭档。

| 搭配层级           | 常见搭配技术与工具                                                                                                 | 核心互补作用                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| ------------------ | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **基础运行时**     | ① Python 3.11+；<br>② `uv`；<br>③ `PowerShell 7+`（Win）/ `Bash 4+`（Unix）；<br>④ Git + Git Worktree              | ① 驱动 `specify-cli` 跨平台脚本；<br>② 实现**多特性物理隔离**开发<br><br>参考：<sup><a href="https://github.com/github/spec-kit/blob/main/CHANGELOG.md">[2]</a>、<a href="https://github.com/github/spec-kit/blob/main/README.zh-CN.md">[14]</a>、<a href="https://github.com/github/spec-kit/issues/5664">[50]</a>、<a href="https://github.com/github/spec-kit/discussions/1826">[57]</a></sup>                                                                                    |
| **AI 代理与协议**  | ① Copilot / Claude Code / Cursor / Codex CLI；<br>② GitHub/Figma/DB MCP；<br>③ `AGENTS.md`/`CLAUDE.md`             | ① 承担**实际编码**；<br>② MCP 注入外部系统上下文；<br>③ `AGENTS.md` 放日常编译命令，与宪法互补<br><br>参考：<sup><a href="https://wavect.io/blog/github-spec-kit-production-guide/">[7]</a>、<a href="https://www.paperclipped.de/en/blog/github-spec-kit-spec-driven-development/">[15]</a>、<a href="https://github.github.io/spec-kit/extensions/overview.html">[25]</a>、<a href="https://github.com/github/spec-kit/blob/main/extensions/catalog.community.json">[46]</a></sup> |
| **协同与门禁插件** | ① Jira / Azure DevOps / GitLab / GitHub Projects；<br>② `DocGuard` / `Checkwright` / `Quality Gates` / `agent-bdd` | ① 打通企业工单审批流；<br>② 用**确定性脚本**补齐纯 Prompt 约束的短板<br><br>参考：<sup><a href="https://github.com/github/spec-kit/blob/main/CHANGELOG.md">[2]</a>、<a href="https://github.github.com/spec-kit/">[3]</a>、<a href="https://github.com/github/spec-kit/blob/main/extensions/catalog.community.json">[46]</a></sup>                                                                                                                                                   |
| **硬核工程验证**   | ① 单元测试；<br>② Testcontainers 真库集成测试；<br>③ Playwright E2E；<br>④ 类型/Lint 检查；<br>⑤ CI 流水线         | 做**最终机械证明**：规格与 `converge` 不能替代真实跑通的自动化测试<br><br>参考：<sup><a href="https://github.com/github/spec-kit/blob/main/newsletters/2026-September.md">[36]</a>、<a href="https://github.com/nowo-tech/DnsKitBundle/blob/main/docs/SPEC-KIT.md">[56]</a>、<a href="https://www.cnblogs.com/lying7/p/23916169">[75]</a></sup>                                                                                                                                      |

### 4.3 实战避坑清单

> 10 条实战避坑与最佳实践。

**① 人必须真审制品，别当“橡皮图章”** <sup><a href="https://github.com/github/spec-kit/blob/main/newsletters/2026-August.md">[4]</a>、<a href="https://wavect.io/blog/github-spec-kit-production-guide/">[7]</a>、<a href="https://www.paperclipped.de/en/blog/github-spec-kit-spec-driven-development/">[15]</a></sup>：

所有门禁只有在你真读过 `spec.md`、`plan.md` 和代码 Diff 时才管用；无脑一路点确认，效果立刻退回高价版 Vibe Coding。

**② `/speckit-plan` 里必须把技术栈写死** <sup><a href="https://codemyspec.com/blog/github-spec-kit-guide">[6]</a></sup>：

不指定技术栈，模型就会按默认惯性瞎选（基准实测不锁栈时 100% 给你起 Django + SQLite）。

**③ 宪法求短、求真、分硬软两层** <sup><a href="https://codemyspec.com/blog/github-spec-kit-guide">[6]</a>、<a href="https://github.github.io/spec-kit/how-to/existing-projects.html">[11]</a>、<a href="https://www.cnblogs.com/lying7/p/23916169">[75]</a></sup>：

宪法每一步都会进上下文，太长既烧钱又冲淡注意力；

建议把规则分成“违规就拒合的硬红线（认证安全、分层隔离、日志脱敏）”和“可记豁免的软规范”，千万别为填模板硬编标准。

**④ 绝不一口气跑完巨型 `tasks.md`**<sup><a href="https://github.com/github/spec-kit/blob/main/docs/how-to/complex-features.md">[13]</a></sup>：

任务超过 10 条或跨越多层模块，必须分段限流或开子代理，抢在触发上下文压缩前安全着陆。

**⑤ 认清 `/speckit-converge` 的能力边界**<sup><a href="https://codemyspec.com/blog/github-spec-kit-guide">[6]</a>、<a href="https://github.com/nashtech-garage/focus-list-speckit-walkthrough/blob/main/README.md">[62]</a></sup>：

它本质是让 AI 读文档和代码做“防漏复查”，既不执行测试，也不能证明代码零 Bug；上线前必须过真实测试套件。

**⑥ 主动管住 Token 与技能上下文预算**<sup><a href="https://www.paperclipped.de/en/blog/github-spec-kit-spec-driven-development/">[15]</a>、<a href="https://github.com/github/spec-kit/blob/main/newsletters/2026-September.md">[36]</a>、<a href="https://github.com/github/spec-kit/blob/main/presets/catalog.community.json">[41]</a></sup>：

中等以下需求优先评估 `lean` 或 `command-density` 预设；

在 Claude Code 里若觉得默认技能描述太占窗口，初始化时加 `--integration-options="--no-model-invocation"` 改成仅手动触发。

**⑦ 把社区目录和陌生仓库 `.specify/` 当不可信代码**<sup><a href="https://wavect.io/blog/github-spec-kit-production-guide/">[7]</a>、<a href="https://www.paperclipped.de/en/blog/github-spec-kit-spec-driven-development/">[15]</a>、<a href="https://github.github.io/spec-kit/extensions/overview.html">[25]</a>、<a href="https://github.github.io/spec-kit/overview/catalogs.html">[35]</a></sup>：

官方明言社区 Catalog 只查格式、不审安全，“verified”标签也不代表代码审计；

Workflow 的 Shell 步骤没有沙箱；

Copilot CLI 无头自动化务必配 `SPECKIT_COPILOT_ALLOW_ALL_TOOLS=0` 关掉默认 `--yolo` 权限。

**⑧ 团队环境严格锁版本号**<sup><a href="https://www.paperclipped.de/en/blog/github-spec-kit-spec-driven-development/">[15]</a>、<a href="https://github.com/github/spec-kit/blob/main/docs/bundles/developing.md">[61]</a>、<a href="https://sph.sh/en/posts/github-speckit-ai-specification-framework/">[66]</a></sup>：

Spec Kit 每周都在发版，CI 和 `bundle.yml` 务必锁死精确版本号，升级前先跑 `specify version` 和 `specify self check`。

**⑨ 避开三个高频入门命令坑**<sup><a href="https://github.github.io/spec-kit/how-to/existing-projects.html">[11]</a>、<a href="https://github.com/github/spec-kit/blob/main/README.zh-CN.md">[14]</a>、<a href="https://www.paperclipped.de/en/blog/github-spec-kit-spec-driven-development/">[15]</a>、<a href="https://github.com/nowo-tech/DnsKitBundle/blob/main/docs/SPEC-KIT.md">[56]</a></sup>：

`/speckit-*` 要在 AI 聊天窗敲，别在终端敲；

初始化用 `--integration`，别抄老教程的 `--ai`，且 Cursor 的 Key 是 `cursor-agent` 不是 `cursor` (查一下是不是又变成 `grok` 了)；

`specify init --here --force` 必须在 Git 干净提交或独立分支上执行。

**⑩ 中文团队早定“中英混写规矩”**<sup><a href="https://github.com/github/spec-kit/blob/main/presets/catalog.community.json">[41]</a>、<a href="https://www.cnblogs.com/lying7/p/23916169">[75]</a></sup>：

装 `zh-cn` 预设或在宪法里写明——文档、注释、提交信息用简体中文，变量名、类名、JSON 字段和 API 路径严格用标准英文，读写体验最顺手。

### 4.4 学习资料盘点

> 学习资料与案例演示全景，优先“讲解 + 代码仓”双全。

把 2026 年底公开学习资源按上手价值从高到低梳理，标明 **① 教学讲解/演示** 与 **② 完整代码 Repo**：

| 学习资源名称                                             | 类型与核心亮点                                                              | ① 教学讲解/演示                                | ② 完整代码 Repo                            | 完整度评价与访问链接                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| -------------------------------------------------------- | --------------------------------------------------------------------------- | ---------------------------------------------- | ------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **ASP.NET 存量 CMS 双特性实战**（主维护者 Manfred Riem） | ① 30.7 万行真实老项目；<br>② 走完深度建宪 + 两轮真实业务迭代                | 有（README 14 步完整 Prompt 与讲解）           | 有（完整可运行代码库）                     | **极高（企业中型首选范本）** `https://github.com/mnriem/spec-kit-aspnet-brownfield-demo`<br><br>参考：<sup><a href="https://github.com/mnriem/spec-kit-aspnet-brownfield-demo">[55]</a></sup>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| **NASA Hermes Go+React 存量实战工作坊**（Manfred Riem）  | ① 9.85 万行跨语言老仓；<br>② 纯终端 Copilot CLI 走完含调试联调全过程        | 有（超详尽 12 步 `WORKSHOP.md` 讲义）          | 有（含完整源码与改动统计）                 | **极高（CLI 工作流必看）** `https://github.com/mnriem/spec-kit-go-brownfield-demo/blob/main/WORKSHOP.md`<br><br>参考：<sup><a href="https://github.com/mnriem/spec-kit-go-brownfield-demo/blob/main/WORKSHOP.md">[63]</a></sup>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| **Focus List 动手演练库**（NashTech Garage）             | ① Expo/React Native 应用；<br>② 附讲师纯手写参考答案对照学习                | 有（4 阶段保姆级教材 + 手写参考 Spec/Plan）    | 有（预初始化好完整代码与测试）             | **极高（零基础 1 小时入门最佳）** `https://github.com/nashtech-garage/focus-list-speckit-walkthrough`<br><br>参考：<sup><a href="https://github.com/nashtech-garage/focus-list-speckit-walkthrough/blob/main/README.md">[62]</a></sup>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| **Copilot Plugin：立项评估到交付全链路**（Manfred Riem） | 完整演示 `assess` 五步立项 → `go` 决策 → SDD 落地闭环                       | 有（逐句真实输入指令与 14 步说明）             | 有（含评估与规格完整制品）                 | **极高（学`assess`流程首选）** `https://github.com/mnriem/spec-kit-copilot-plugin-demo`<br><br>参考：<sup><a href="https://github.com/mnriem/spec-kit-copilot-plugin-demo">[22]</a></sup>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| **DnsKitBundle 真实多迭代开源库**（Nowo Tech）           | ① 166 文件 PHP+TS 生产组件；<br>② 示范 `001-baseline` + `002+` 与 PR 门禁   | 有（团队规范文档与踩坑清单）                   | 有（真实生产开源仓库）                     | **高（多轮迭代治理范本）** `https://github.com/nowo-tech/DnsKitBundle/blob/main/docs/SPEC-KIT.md`<br><br>参考：<sup><a href="https://github.com/nowo-tech/DnsKitBundle/blob/main/docs/SPEC-KIT.md">[56]</a></sup>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| **Azure Cosmos DB 官方数据库扩展**（微软团队）           | ① 首个官方垂直扩展；<br>② 示范按需注入与前后置 Hook 工程设计                | 有（微软官方深度博客讲解）                     | 有（完整扩展与脚本源码仓）                 | **高（学写企业级扩展必看）**<br>博客：`https://devblogs.microsoft.com/cosmosdb/spec-driven-development-comes-to-azure-cosmos-db-the-first-database-extension-for-github-spec-kit/`<br>仓库：`https://github.com/AzureCosmosDB/spec-kit-cosmosdb`<br><br>参考：<sup><a href="https://devblogs.microsoft.com/cosmosdb/spec-driven-development-comes-to-azure-cosmos-db-the-first-database-extension-for-github-spec-kit/">[39]</a>、<a href="https://github.com/AzureCosmosDB/spec-kit-cosmosdb">[51]</a></sup>                                                                                                                                                                                                                          |
| **Spec Kit 官方文档与中文 README**                       | ① 最权威的 v1.5 实时参考；<br>② 覆盖五大原语、存量指南、大特性拆解          | 有（含 Taskify 演示、Quickstart、全套 How-to） | 部分（仅官方工具源码，无独立业务 Demo 仓） | **极高（随查手册，必备）**<br>主站：`https://github.github.io/spec-kit/`<br>中文：`https://github.com/github/spec-kit/blob/main/README.zh-CN.md`<br>存量：`https://github.github.io/spec-kit/how-to/existing-projects.html`<br>大特性：`https://github.com/github/spec-kit/blob/main/docs/how-to/complex-features.md`<br><br>参考：<sup><a href="https://github.github.io/spec-kit/how-to/existing-projects.html">[11]</a>、<a href="https://github.com/github/spec-kit/blob/main/docs/how-to/complex-features.md">[13]</a>、<a href="https://github.com/github/spec-kit/blob/main/README.zh-CN.md">[14]</a></sup>                                                                                                                     |
| **Microsoft Learn 企业级 SDD 学习模块**                  | ① 3 小时 13 单元学习模块；<br>② 覆盖 Brownfield、Azure 宪法、团队与 CI/CD   | 有（官方结构化学习模块 + 75 分钟动手实验）     | 无公开独立链接（需在 Learn 实验页内获取）  | **高（企业架构师/Tech Lead 必读）** `https://learn.microsoft.com/en-us/training/modules/spec-driven-development-github-spec-kit-enterprise-developers/`<br><br>参考：<sup><a href="https://learn.microsoft.com/en-us/training/modules/spec-driven-development-github-spec-kit-enterprise-developers/">[78]</a></sup>                                                                                                                                                                                                                                                                                                                                                                                                                   |
| **微软企业扩展架构蓝图**（Apoorv Gupta）                 | ① 2026 年 10 月发布；<br>② 讲透组织如何组合 Preset/Extension/Bundle/Catalog | 有（系统架构文章）                             | 无                                         | **高（平台工程团队参考）** `https://developer.microsoft.com/blog/from-spec-first-to-enterprise-ready-extending-github-spec-kit/`<br><br>参考：<sup><a href="https://developer.microsoft.com/blog/from-spec-first-to-enterprise-ready-extending-github-spec-kit/">[54]</a></sup>                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| **2026 下半年深度独立评测与生产指南**                    | 覆盖 v1.2–v1.5 变动、量化基准、41 Agent 对比与安全避坑                      | 有（深度图文评测与实操步骤）                   | 无独立业务代码仓                           | **高（防入坑冷静剂）**<br>Paperclipped：`https://www.paperclipped.de/en/blog/github-spec-kit-spec-driven-development/`<br>CodeMySpec：`https://codemyspec.com/blog/github-spec-kit-guide`<br>Sipahi v1.4 认证实战：`https://sph.sh/en/posts/github-speckit-ai-specification-framework/`<br>Wavect 生产指南：`https://wavect.io/blog/github-spec-kit-production-guide/`<br><br>参考：<sup><a href="https://codemyspec.com/blog/github-spec-kit-guide">[6]</a>、<a href="https://wavect.io/blog/github-spec-kit-production-guide/">[7]</a>、<a href="https://www.paperclipped.de/en/blog/github-spec-kit-spec-driven-development/">[15]</a>、<a href="https://sph.sh/en/posts/github-speckit-ai-specification-framework/">[66]</a></sup> |
| **中文深度博文、企业宪法范本与视频讲解**                 | ① 贴合中文研发语境；<br>② 含可抄的中文企业宪法精简版与分章视频              | 有（图文拆解 / 读书笔记 / YouTube 分章视频）   | 无独立业务代码仓                           | **中高（中文速览与视频跟学）**<br>中文原理实战：`https://www.cnblogs.com/uniqueDong/p/21445296`<br>《Spec-Kit实战》企业宪法精简版：`https://www.cnblogs.com/lying7/p/23916169`<br>YouTube 全套教程：`https://www.youtube.com/watch?v=chmwCR_rAeQ`<br><br>参考：<sup><a href="https://www.cnblogs.com/uniqueDong/p/21445296">[67]</a>、<a href="https://www.cnblogs.com/lying7/p/23916169">[75]</a>、<a href="https://www.youtube.com/watch?v=chmwCR_rAeQ">[79]</a></sup>                                                                                                                                                                                                                                                               |

## 5. 双轮迭代实战

> 企业中型项目最佳流程与双轮迭代完整实战。

### 5.1 为什么选这套流程

> 为什么为企业中型项目选这套流程？

企业中型项目的典型画像：几万到几十万行存量老代码、5–30 人协同、需求连续滚动迭代；既要提效，又要守住线上兼容与安全底线。照搬轻量原型流，AI 很快改崩老架构。照搬重型大厂全套审批，研发又被文档压垮<sup><a href="https://github.com/github/spec-kit/blob/main/newsletters/2026-August.md">[4]</a>、<a href="https://wavect.io/blog/github-spec-kit-production-guide/">[7]</a>、<a href="https://www.aiposthub.com/en/github-spec-kit-tops-150-000-stars-farewell-to-vibe-coding-how-does-spec-driven-development-sdd-bring-ai-coding-into-practice-en-2cba05/">[9]</a>、<a href="https://github.github.io/spec-kit/how-to/existing-projects.html">[11]</a>、<a href="https://github.com/github/spec-kit/blob/main/docs/how-to/persisting-specs.md/">[12]</a></sup>。

这类项目的黄金组合：**存量渐进建宪 + Flow-Forward 多轮前向迭代 + Clarify/Analyze 关键门禁 + 分段实施与 Converge 闭环 + 真实 CI 兜底**。线上故障走 `bug` 旁路，没想清楚的大点子先走 `assess` 旁路<sup><a href="https://github.github.io/spec-kit/how-to/existing-projects.html">[11]</a>、<a href="https://github.com/github/spec-kit/blob/main/docs/how-to/persisting-specs.md/">[12]</a>、<a href="https://github.com/github/spec-kit/blob/main/docs/how-to/complex-features.md">[13]</a>、<a href="https://github.com/github/spec-kit/blob/main/README.zh-CN.md">[14]</a>、<a href="https://github.com/github/spec-kit">[17]</a></sup>。

<img src="imgs/ai-survey-261231-speckit-landscape-2026/图-双轮迭代流程.svg" style="display: block; width: 800px;" alt="双轮迭代流程">

<!-- 图片内容说明
路径：imgs/ai-survey-20-speckit-landscape-2026/图-双轮迭代流程.svg
用途：展示企业中型存量项目双轮迭代流程与门禁位置
内容：三条阶段带纵向堆叠，图例「橙色菱形 = 人工门禁」。阶段零：存量接入与一次建完——干净分支 init & 扩展配置 → 深度扫描 /speckit-constitution → 沉淀项目宪法（constitution.md）。第一轮迭代：001-基础设施容器化（Flow-Forward）——Specify → Clarify → Plan / Tasks → Analyze → 分段 Implement ⇄ Converge（青色闭环回路）→ 真实测试 + PR。第二轮迭代：002-Headless REST API（保留 001 只读审计）——新分支 Specify → Clarify → Plan：复用 001 & Tasks → Analyze → 分段 Implement ⇄ Converge（青色闭环回路）→ 接口实测 + PR。右下角旁路：修 Bug 走 bug 扩展 / 立项走 assess 扩展。
-->
> 阶段零只跑一次。每轮新需求独立开编号目录，先过 Clarify/Analyze 门禁，再用分段 Implement + Converge 闭环，由真实测试兜底。

### 5.2 双轮迭代示范

> 完整实战：真实开源仓库 + v1.5 标准制品补全。

范本要满足**源码网上可下载、有分步教材、真实跑过两轮企业迭代**。

选的是 Spec Kit 现任主维护者 Manfred Riem 的公开实战仓库`mnriem/spec-kit-aspnet-brownfield-demo`（完整代码与教程地址：`https://github.com/mnriem/spec-kit-aspnet-brownfield-demo`）<sup><a href="https://github.com/mnriem/spec-kit-aspnet-brownfield-demo">[55]</a></sup>。

项目把约 **30.7 万行代码**的真实 ASP.NET 存量 CMS（`CarrotCakeCMS-Core`）克隆进来，零历史文档起手，连续交付两轮企业需求：

1. 第一轮补齐跨平台 **Docker Compose 数据库基础设施**，解决只能在 Windows 本地装 SQL Server 跑测试的痛点；
2. 第二轮叠加带 **Token 鉴权的只读 Headless REST API**，供 SPA、静态站与移动端消费<sup><a href="https://www.paperclipped.de/en/blog/github-spec-kit-spec-driven-development/">[15]</a>、<a href="https://github.com/mnriem/spec-kit-aspnet-brownfield-demo">[55]</a></sup>。

**来源与 AI 补全透明说明**：

> 下方基线仓库克隆、建宪 Prompt 以及两轮迭代的 `/speckit-specify`、`/speckit-plan`、`/speckit-tasks`、`/speckit-implement` 核心业务指令，均**忠实保留该真实开源仓库的原始步骤**。不过，原仓 README 没贴出企业目录治理配置、生成的 Markdown 全文，以及 2026 下半年标配的 `clarify`/`analyze`/分段 `implement`/`converge` 闭环。为让你拿到能直接照抄的完整参考，下文所有补充的**示例配置、示例文档与 v1.5 闭环步骤均明确标注为“AI 补全示例”**，并按要求全部放入 Markdown 代码块<sup><a href="https://github.com/mnriem/spec-kit-aspnet-brownfield-demo">[55]</a></sup>。

#### (1) 阶段零：接入与建宪

> 接入存量老仓、配好企业治理文件并深度建宪。

先拉取基线提交，切到接入分支，装好 `specify-cli` 和可选的 `git` 扩展。原仓写于 PyPI 普及前，从 Git 源码安装；v1.5+ 直接用标准装法 `uv tool install specify-cli`<sup><a href="https://github.github.io/spec-kit/how-to/existing-projects.html">[11]</a>、<a href="https://www.paperclipped.de/en/blog/github-spec-kit-spec-driven-development/">[15]</a>、<a href="https://github.com/mnriem/spec-kit-aspnet-brownfield-demo">[55]</a></sup>。

```bash
# 1. 克隆真实存量项目（案例基线提交 77c7d01）并切干净的接入分支
git clone https://github.com/ninianne98/CarrotCakeCMS-Core
cd CarrotCakeCMS-Core
git checkout -b chore/adopt-speckit

# 2. 安装最新版 Spec Kit CLI（v1.5+ PyPI 标准装法）并确认版本
uv tool install specify-cli
specify version

# 3. 在非空存量目录初始化（先确认 git status 干净再用 --force）
# 示例用 Copilot（v1.0+ 默认开启 skills 模式）；混合代理团队可改用 --integration none
specify init --here --force --integration copilot --script py

# 4. 安装官方按需内置的 git 扩展（v0.10+ 后 Git 分支与自动提交为选装模块）
specify extension add git

# 5. 检查本地环境与集成状态
specify check
specify integration status
```

接着配置两份治理文件：**私有扩展目录栈**与 **Git 分支提交规则**。注意：项目级目录文件会顶替默认栈，要把官方 `default` 和 `community` 一并列清 <sup><a href="https://github.com/github/spec-kit/blob/main/docs/extensions/catalogs.md/">[34]</a>、<a href="https://github.github.io/spec-kit/overview/catalogs.html">[35]</a>、<a href="https://github.com/github/spec-kit/blob/main/extensions/git/git-config.yml">[45]</a></sup>。

下面两份是 **AI 补全示例配置**（按 Spec Kit v1.5 官方规范）。

```yaml
# 文件路径：.specify/extension-catalogs.yml（AI 补全示例配置）
# 作用：企业内部白名单源允许直接安装；官方社区源锁死仅发现，防未经审计插件混入
catalogs:
  - name: "default"
    url: "https://raw.githubusercontent.com/github/spec-kit/main/extensions/catalog.json"
    priority: 1
    install_allowed: true
    description: "Spec Kit 官方内置扩展源"
  - name: "company-approved"
    url: "https://internal.corp.example.com/spec-kit/extensions-catalog.json"
    priority: 2
    install_allowed: true
    description: "公司平台组安全审计通过的扩展白名单"
  - name: "community"
    url: "https://raw.githubusercontent.com/github/spec-kit/main/extensions/catalog.community.json"
    priority: 3
    install_allowed: false
    description: "社区发现源（仅允许 search，禁止直接 add）"
```

```yaml
# 文件路径：.specify/extensions/git/git-config.yml（AI 补全示例配置）
# 作用：多人团队防分支编号撞车，并启用 Conventional Commit 规范提交
branch_numbering: sequential
branch_template: "{author}/{app}/{number}-{slug}"
commit_style: conventional

auto_commit:
  default: false
  after_constitution:
    enabled: true
  after_specify:
    enabled: true
  after_plan:
    enabled: true
  after_tasks:
    enabled: true
  after_implement:
    enabled: false
```

配好后，打开 VS Code 的 Copilot Chat（或 Claude Code / Cursor 聊天窗），发送**真实案例第 6 步的深度建宪指令**，让 AI 多轮通读 30.7 万行老代码，抽取真实规矩<sup><a href="https://github.com/mnriem/spec-kit-aspnet-brownfield-demo">[55]</a></sup>。

```text
/speckit-constitution 

这是一个已有的存量项目，我需要你对代码库进行穷尽式、深入的分析。不要浅尝辄止，请多轮迭代做深入分析，并提炼或创建以下方面的原则：代码质量、测试标准、用户体验一致性、性能要求。还要包含治理条款，说明这些原则应如何指导技术决策和实现选择。
```

<!--
原英文提示词：
As this is a pre-existing brownfield project I need you to analyze the codebase exhaustive and in-depth. Do NOT skim over but use multiple iterations to do a deep analysis and use or create principles focused on code quality, testing standards, user experience consistency, and performance requirements. Include governance for how these principles should guide technical decisions and implementation choices.
-->

产出宪法后，Tech Lead 人工把关，删掉假大空条文（**AI 补全示例**，结合官方宪法模板与该项目特征）<sup><a href="https://github.com/mnriem/spec-kit-aspnet-brownfield-demo">[55]</a>、<a href="https://www.cnblogs.com/lying7/p/23916169">[75]</a>、<a href="https://courses.taltech.akaver.com/agentic-software-development/lectures/speckit">[80]</a></sup>。

```text
CarrotCakeCMS-Core 项目宪法

版本：1.0.0 | 批准日期：2026-12-20 | 范围：存量系统现代化改造

核心原则

I. 旧系统兼容与非破坏性演进（不可协商）

- 现有 appsettings.json 文件和旧有 MVC 控制器路由不得以破坏性方式修改。
- 新增基础设施和 API 能力必须保持增量式，并隔离在配置开关或专用路由命名空间之后。

II. 密钥卫生与安全优先（不可协商）

- 数据库凭据、SA 密码和 API 令牌必须仅通过环境变量或已加入 gitignore 的 .env 文件注入。
- 密钥绝不得出现在受版本控制的配置文件中、日志中或 API 错误响应中。
- 公开的只读端点必须强制令牌认证，并严格避免暴露未发布/草稿状态的 CMS 内容。

III. 跨平台可复现性与测试门禁

- 本地开发基础设施必须在 Windows、macOS 和 Linux 上表现一致，使用标准 docker compose（v2 语法）。
- 每个新功能都必须附带自动化验证（业务逻辑用 dotnet test，基础设施/API 端点用可重复执行的冒烟脚本）。

IV. 最小依赖与简洁

- 复用现有 CMS 数据访问服务和数据模型，不要引入并行的 ORM 或重量级第三方包。

治理

- 每个 /speckit-plan 在开始编码前都必须通过显式的宪法检查。
- 对原则 III–IV 的例外必须记录在方案的复杂度追踪表中并说明理由；原则 I–II 不可豁免。
```

<!--
英文原文：
CarrotCakeCMS-Core Project Constitution
Version: 1.0.0 | Ratified: 2026-12-20 | Scope: Brownfield Modernization
Part 1：Core Principles
I. Legacy Compatibility & Non-Destructive Evolution (NON-NEGOTIABLE)
(a) Existing appsettings.json files and legacy MVC controller routes MUST NOT be modified in breaking ways.
(b) New infrastructure and API capabilities MUST be additive and isolated behind configuration or dedicated routing namespaces.
II. Secret Hygiene & Security First (NON-NEGOTIABLE)
(a) Database credentials, SA passwords, and API tokens MUST be injected exclusively via environment variables or gitignored .env files.
(b) Secrets MUST NEVER appear in source-controlled config files, logs, or API error responses.
(c) Public read-only endpoints MUST enforce token authentication and strictly avoid exposing unpublished/draft CMS content.
III. Cross-Platform Reproducibility & Testing Gate
(a) Local dev infrastructure MUST work identically on Windows, macOS, and Linux via standard docker compose (v2 syntax).
(b) Every new feature MUST ship with automated verification (dotnet test for business logic plus repeatable smoke scripts for infrastructure/API endpoints).
IV. Minimal Dependencies & Simplicity
(a) Reuse existing CMS data access services and data models rather than introducing parallel ORMs or heavy third-party packages.
Part 2：Governance
I. Every /speckit-plan MUST pass an explicit Constitution Check before coding.
II. Exceptions to Principles III–IV MUST be logged in the Plan's Complexity Tracking table with rationale; Principles I–II are non-exemptible.
-->

#### (2) 第一轮：Docker Compose 支持

> `001-docker-compose-support`：打通跨平台容器化数据库基座。

这一轮解决头号工程痛点：把绑定 Windows 本机 SQL Server Express 的环境搬到跨平台 Docker Compose，且严禁改动受版本控制的 `appsettings.json`<sup><a href="https://github.com/mnriem/spec-kit-aspnet-brownfield-demo">[55]</a></sup>。

第一步，发送**真实案例第 7 步原文 Prompt** 起草需求规格<sup><a href="https://github.com/mnriem/spec-kit-aspnet-brownfield-demo">[55]</a></sup>。

```text
/speckit-specify

为 Docker Compose 增加支持，让开发者能在 Windows、macOS 和 Linux 上运行和测试 CMS，而无需在本地安装或配置 SQL Server。Docker Compose 只负责基础设施：启动一个 SQL Server 容器，使用 CMSDataScripts SQL 项目中的脚本初始化 CarrotCoreMVC 和 Northwind 两个数据库，并将 SQL Server 暴露到 localhost，使宿主机上运行的 dotnet run（CMSAdmin）和 dotnet test 进程能够连接到它。把现有的 Windows 集成认证连接字符串（针对 .\SQL2016EXPRESS 的 Trusted_Connection=True）替换为指向 localhost、通过环境变量或本地 .env 文件提供的 SA 密码认证，从而不改动现有的 appsettings.json 文件。包含一个用于数据库数据的持久化卷、一个让应用只在 SQL Server 就绪后才启动的健康检查，以及清晰的开发者说明，介绍先 docker compose up 再 dotnet run 的工作流程。所有凭据都必须由环境变量驱动，源代码管理的文件中不得出现任何密钥。不包含将 CMSAdmin 本身容器化。
```

<!--
原英文提示词：
/speckit-specify Add Docker Compose support so developers can run and test the CMS on Windows, macOS, and Linux without installing or configuring SQL Server locally. Docker Compose is responsible only for infrastructure: spin up a SQL Server container, initialize both the CarrotCoreMVC and Northwind databases using scripts from the CMSDataScripts SQL project, and expose SQL Server on localhost so the host-running dotnet run (CMSAdmin) and dotnet test processes can connect to it. Replace the existing Windows Integrated Authentication connection strings (Trusted_Connection=True against .\SQL2016EXPRESS) with SA password authentication pointing to localhost, supplied via environment variables or a local .env file so existing appsettings.json files are not modified. Include a persistent volume for database data, a health check so the app only starts after SQL Server is ready, and clear developer instructions for the docker compose up then dotnet run workflow. All credentials must be environment-variable driven with no secrets in source-controlled files. Containerizing CMSAdmin itself is out of scope.
-->

AI 自动生成 `specs/001-docker-compose-support/spec.md`（**AI 补全示例**，按官方 `spec-template.md`，呈现核心评审维度）<sup><a href="https://github.com/github/spec-kit/blob/main/templates/spec-template.md">[65]</a></sup>。

```text
功能规格：跨平台 Docker Compose 基础设施

功能分支：001-docker-compose-support
创建时间：2026-12-20
状态：已批准

用户场景与测试（必需）

用户故事 1 - 一键启动本地数据库（优先级：P1）

Windows、macOS 或 Linux 开发者无需本地安装 SQL Server，即可通过 Docker Compose 启动 SQL Server 并自动初始化 CarrotCoreMVC 和 Northwind 数据库。

- 独立测试：运行 docker compose up -d，等待健康状态，连接 localhost:1433，确认两个数据库及种子表都已存在。
- 验收场景：
  1. 给定从 .env.example 复制出 .env 的全新克隆，当运行 docker compose up -d，则 SQL Server 通过健康检查并自动执行 CMSDataScripts。
  2. 给定容器通过 docker compose down && docker compose up -d 重启，当查询数据库，则此前保存的 CMS 数据仍保留在命名卷中。

用户故事 2 - 零改动宿主机应用连接（优先级：P1）

宿主机运行的 dotnet run（CMSAdmin）和 dotnet test 使用通过环境变量注入的 SA 凭据连接，不修改纳入版本控制的 appsettings.json。

- 验收场景：
  1. 给定已设置 ConnectionStrings__* 环境变量，当启动 CMSAdmin，则 CMS 使用 localhost SQL Server 渲染首页，同时 git diff appsettings.json 始终为空。

需求（必需）

- FR-001：基础设施必须通过 docker compose（v2）启动 SQL Server，并在 localhost 暴露 1433 端口。
- FR-002：初始化服务必须幂等地执行 CMSDataScripts 中针对 CarrotCoreMVC 和 Northwind 的脚本。
- FR-003：凭据必须仅通过 .env / 环境变量加载；.env 必须被 git 忽略，并与 .env.example 配套。
- FR-004：明确不包含将 CMSAdmin 本身容器化（OUT OF SCOPE）。

成功标准（必需）

- SC-001：干净机器从克隆到运行 CMS 首页的初始化在 5 分钟内完成。
- SC-002：零密钥提交；受版本跟踪的 appsettings.json 保持不变。
```

<!--
英文原文：
Feature Specification: Cross-Platform Docker Compose Infrastructure
Feature Branch: 001-docker-compose-support
Created: 2026-12-20
Status: Approved
Part 1：User Scenarios & Testing (mandatory)
Part 1.1：User Story 1 - One-Command Local Database Bootstrapping (Priority: P1)
Developers on Windows, macOS, or Linux start SQL Server and auto-initialize CarrotCoreMVC and Northwind databases via Docker Compose without local SQL Server installation.
(a) Independent Test: Run docker compose up -d, wait for healthy status, connect on localhost:1433, verify both databases and seed tables exist.
(b) Acceptance Scenarios:
i. Given a fresh clone with .env copied from .env.example, When running docker compose up -d, Then SQL Server passes healthcheck and runs CMSDataScripts automatically.
ii. Given containers are restarted with docker compose down && docker compose up -d, When querying the DB, Then previously saved CMS data persists in the named volume.
Part 1.2：User Story 2 - Zero-Touch Host App Connection (Priority: P1)
Host-running dotnet run (CMSAdmin) and dotnet test connect using SA credentials injected via environment variables without modifying tracked appsettings.json.
(a) Acceptance Scenarios:
i. Given ConnectionStrings__* environment variables are set, When launching CMSAdmin, Then the CMS renders the homepage using localhost SQL Server while git diff appsettings.json remains empty.
Part 2：Requirements (mandatory)
(a) FR-001: Infrastructure MUST spin up SQL Server via docker compose (v2) exposing port 1433 on localhost.
(b) FR-002: Initialization service MUST idempotently apply scripts from CMSDataScripts for CarrotCoreMVC and Northwind.
(c) FR-003: Credentials MUST load exclusively via .env / environment variables; .env MUST be gitignored and paired with .env.example.
(d) FR-004: Containerizing CMSAdmin itself is explicitly OUT OF SCOPE.
Part 3：Success Criteria (mandatory)
(a) SC-001: Clean machine bootstrap from clone to running CMS homepage completes in under 5 minutes.
(b) SC-002: Zero secrets committed; tracked appsettings.json untouched.
-->

第二步，下达**真实案例第 8–9 步原文指令**，出方案、拆任务，并补跑一次静态一致性检查<sup><a href="https://github.github.io/spec-kit/reference/agentic-sdd.html">[18]</a>、<a href="https://github.com/mnriem/spec-kit-aspnet-brownfield-demo">[55]</a></sup>。

```text
/speckit-plan

执行时请注意，处理 Docker Compose 时必须使用新版 docker compose 语法。
```

<!--
原英文提示词：
/speckit-plan Execute and keep in mind that when dealing with Docker Compose it must use the new style docker compose.
-->

审查生成的 `plan.md` 与宪法合规检查项（**AI 补全示例**，按官方 `plan-template.md`）<sup><a href="https://github.com/github/spec-kit/blob/main/templates/plan-template.md">[69]</a></sup>。

```text
实现方案：跨平台 Docker Compose 基础设施

分支：001-docker-compose-support | 日期：2026-12-20 | 规格：spec.md

技术上下文

- 基础设施：Docker Compose v2（compose.yml），mcr.microsoft.com/mssql/server:2022-latest
- 初始化机制：专用的 db-init 一次性服务，使用 mssql-tools18（sqlcmd），等待 sqlserver 服务达到 service_healthy 状态
- 宿主机运行时：.NET SDK（dotnet run、dotnet test）读取 ASP.NET Core 环境变量覆盖（ConnectionStrings__CarrotwareCMS）
- 约束：脚本可幂等重跑；对受版本跟踪的 appsettings.json 零改动

宪法检查

- [x] 原则 I（非破坏性）：appsettings.json 不变；仅新增 compose.yml + docker/ 脚本。
- [x] 原则 II（密钥卫生）：.env 已加入 .gitignore；仅提交占位符形式的 .env.example。
- [x] 原则 III（跨平台）：使用 docker compose v2 语法，初始化脚本采用 LF 行尾。
- [x] 原则 IV（简洁）：未新增任何 NuGet 包。
```

<!--
英文原文：
Implementation Plan: Cross-Platform Docker Compose Infrastructure
Branch: 001-docker-compose-support | Date: 2026-12-20 | Spec: spec.md
Part 1：Technical Context
(a) Infrastructure: Docker Compose v2 (compose.yml), mcr.microsoft.com/mssql/server:2022-latest
(b) Init Mechanism: Dedicated db-init one-shot service using mssql-tools18 (sqlcmd) waiting on sqlserver: service_healthy
(c) Host Runtime: .NET SDK (dotnet run, dotnet test) reading ASP.NET Core env overrides (ConnectionStrings__CarrotwareCMS)
(d) Constraints: Idempotent script re-runs; zero changes to tracked appsettings.json
Part 2：Constitution Check
[x] Principle I (Non-Destructive): appsettings.json untouched; purely additive compose.yml + docker/ scripts.
[x] Principle II (Secret Hygiene): .env added to .gitignore; placeholder-only .env.example committed.
[x] Principle III (Cross-Platform): Uses docker compose v2 syntax and LF line endings for init scripts.
[x] Principle IV (Simplicity): Zero new NuGet packages added.
-->

接着拆解任务，并跑一遍跨文档对账<sup><a href="https://github.github.io/spec-kit/reference/agentic-sdd.html">[18]</a>、<a href="https://github.com/mnriem/spec-kit-aspnet-brownfield-demo">[55]</a></sup>。

```text
/speckit-tasks Execute
/speckit-analyze
```

`tasks.md` 示例（**AI 补全示例**，按官方 `tasks-template.md`）<sup><a href="https://github.com/github/spec-kit/blob/main/templates/commands/tasks.md">[72]</a>、<a href="https://github.com/github/spec-kit/blob/main/templates/tasks-template.md">[73]</a></sup>。

```text
任务：跨平台 Docker Compose 基础设施

阶段 1：环境搭建

- [ ] T001 确保 .env 被 .gitignore 忽略，并创建包含所需 SA 密码与端口变量的 .env.example
- [ ] T002 [P] 创建 docker/db-init/init-db.sh（LF 行尾），以幂等方式为 CarrotCoreMVC 和 Northwind 执行 CMSDataScripts

阶段 2：基础部分（基础设施）

- [ ] T003 创建根目录 compose.yml，包含 sqlserver 服务、命名卷 mssql_data、sqlcmd 健康检查和 db-init 服务

阶段 3：用户故事 1 和 2（宿主机验证与文档）

- [ ] T004 [US1] 新增跨平台冒烟测试脚本 scripts/verify-db.sh，检查两个数据库和 schema 表
- [ ] T005 [P] [US2] 在 docs/DOCKER_DEV.md 中记录 docker compose up -d + 环境变量 dotnet run / dotnet test 工作流程
```

<!--
英文原文：
Tasks: Cross-Platform Docker Compose Infrastructure
Part 1：Phase 1: Setup
[ ] T001 Ensure .env is ignored in .gitignore and create .env.example with required SA password & port vars
[ ] T002 [P] Create docker/db-init/init-db.sh (LF line endings) to idempotently run CMSDataScripts for CarrotCoreMVC and Northwind
Part 2：Phase 2: Foundational (Infrastructure)
[ ] T003 Create root compose.yml with sqlserver service, named volume mssql_data, sqlcmd healthcheck, and db-init service
Part 3：Phase 3: User Stories 1 & 2 (Host Verification & Docs)
[ ] T004 [US1] Add cross-platform smoke test script scripts/verify-db.sh checking both databases and schema tables
[ ] T005 [P] [US2] Document docker compose up -d + env-var dotnet run / dotnet test workflow in docs/DOCKER_DEV.md
-->

第三步，实施并补上 v1.5 标配的 `/speckit-converge` 闭环。在真机跑通 `docker compose up -d` 和 `dotnet test`，然后把 PR 合并进主干 `main`。按 `Flow-Forward` 规矩，`specs/001-docker-compose-support/` 保留为只读审计记录<sup><a href="https://github.com/github/spec-kit/blob/main/docs/how-to/persisting-specs.md/">[12]</a>、<a href="https://github.github.io/spec-kit/reference/agentic-sdd.html">[18]</a>、<a href="https://github.com/mnriem/spec-kit-aspnet-brownfield-demo">[55]</a></sup>。

```text
/speckit-implement Execute
/speckit-converge
```

#### (3) 第二轮：无头 API

> `002-headless-rest-api`：在既有系统上叠加 Token 鉴权的无头 API。

**第二轮迭代**才是真正考验中型企业开发流的关卡：不动第一轮数据库基座，不破坏老旧 MVC 页面，复用老 CMS 业务服务层对外暴露现代化 JSON API。从最新 `main` 切出干净工作树，直接开第二轮需求<sup><a href="https://github.com/mnriem/spec-kit-aspnet-brownfield-demo">[55]</a></sup>。

##### ① 起草规格

> 第一步，入口 `/speckit-specify`。

发送**真实案例第 11 步原文 Prompt**<sup><a href="https://github.com/mnriem/spec-kit-aspnet-brownfield-demo">[55]</a></sup>：

```text
/speckit-specify

为 CMS 新增一个公开的只读 REST API，将页面、博客文章、导航树、内容片段和微件区域暴露为 JSON 端点。API 使用方应能按 URL slug、分类、标签、日期范围和站点 ID 查询内容，以支持多站点场景。使用基于令牌的认证保护该 API，使其可作为 SPA、静态站点生成器或移动应用的无头后端。
```

<!--
原英文提示词：
/speckit-specify Add a public read-only REST API to the CMS that exposes pages, blog posts, navigation trees, content snippets, and widget zones as JSON endpoints. API consumers should be able to query content by URL slug, category, tag, date range, and site ID for multi-site setups. Secure the API with token-based authentication so it can serve as a headless backend for SPAs, static site generators, or mobile apps.
-->

Spec Kit 自动扫描已有 `specs/001-*`，将本轮目录顺延编成 `specs/002-headless-rest-api/`，并更新本地 `.specify/feature.json` 指向 `002`<sup><a href="https://github.com/github/spec-kit/blob/main/docs/overview/core.md">[37]</a>、<a href="https://github.com/github/spec-kit/blob/main/spec-driven.md">[81]</a></sup>。

##### ② 澄清门禁

> 第二步，入口 `/speckit-clarify`。

补跑 v1.5 标配的 `/speckit-clarify` **门禁（AI 补全步骤）**。原 Prompt 有几个模糊点，线上极易出事故：草稿内容会不会泄密？Token 怎么传和轮换？多站点不传 `siteId` 怎么处理？这些用 `clarify` 趁早拍板，回写 `spec.md`<sup><a href="https://github.github.io/spec-kit/reference/agentic-sdd.html">[18]</a>、<a href="https://sph.sh/en/posts/github-speckit-ai-specification-framework/">[66]</a></sup>：

```text
/speckit-clarify

重点澄清以下方面：草稿/未发布内容的隔离、Token 请求头格式与轮换、多站点默认解析、分页上限，以及错误响应体 schema。
```

<!--
原英文提示词：
/speckit-clarify Focus on draft/unpublished content isolation, token header format and rotation, multi-site default resolution, pagination limits, and error payload schema.
-->

##### ③ 技术方案

> 第三步，入口 `/speckit-plan`。

发送**真实案例第 12 步原文指令**来出技术方案，并显式要求附上自助接口测试脚本<sup><a href="https://github.com/mnriem/spec-kit-aspnet-brownfield-demo">[55]</a></sup>：

```text
/speckit-plan

执行时请注意，我们还需要简单的脚本来自行测试这个 API。
```

<!--
原英文提示词：
/speckit-plan Execute and keep in mind that we also need simple scripts to test the API ourselves.
-->

这轮 `plan.md` 自动读取宪法和现仓，核心是：**复用第一轮 Docker SQL Server 联调环境 + 复用老 CMS 内容查询服务层 + 严格隔离 `/api/v1/headless/*` 路由**（**AI 补全示例**）<sup><a href="https://github.com/mnriem/spec-kit-aspnet-brownfield-demo">[55]</a>、<a href="https://github.com/github/spec-kit/blob/main/templates/plan-template.md">[69]</a></sup>。

```text
实现方案：带令牌认证的无头只读 REST API

分支：002-headless-rest-api | 日期：2026-12-22 | 规格：spec.md

技术上下文

- 框架：CMSAdmin 中现有的 ASP.NET Core MVC 管线（在 Controllers/Api/Headless/ 下新增 API 控制器）
- 数据层：复用现有的 SiteData / PageHelper / CMSData 服务；强制执行 IsActive && GoLiveDate <= UtcNow && RetireDate >= UtcNow 过滤
- 认证：自定义 ApiTokenAuthFilter，按环境变量配置的 SHA-256 令牌哈希（HEADLESS_API_TOKENS）校验 Authorization: Bearer <token>
- 集成环境：复用第一轮（001-docker-compose-support）的 localhost SQL Server + Northwind/CarrotCoreMVC 种子数据
- 验证：dotnet test 单元/集成测试 + scripts/test-headless-api.sh（curl 冒烟脚本）

宪法检查

- [x] 原则 I（旧系统兼容）：所有端点限定在 /api/v1/headless/* 下；现有 Razor/MVC 路由不受影响。
- [x] 原则 II（密钥卫生）：令牌仅从环境变量读取；统一的 401 Unauthorized JSON，不泄露内部堆栈；未发布草稿严格排除。
- [x] 原则 III（测试）：自动化测试覆盖认证失败、草稿过滤、多站点隔离，以及按 slug/tag/date 查询。
- [x] 原则 IV（简洁）：不新增任何 NuGet 包；直接复用现有 CMS 服务层。
```

<!--
英文原文：
Implementation Plan: Token-Authenticated Headless Read-Only REST API
Branch: 002-headless-rest-api | Date: 2026-12-22 | Spec: spec.md
Part 1：Technical Context
(a) Framework: Existing ASP.NET Core MVC pipeline in CMSAdmin (additive API controllers under Controllers/Api/Headless/)
(b) Data Layer: Reuse existing SiteData / PageHelper / CMSData services; enforce IsActive && GoLiveDate <= UtcNow && RetireDate >= UtcNow filter
(c) Auth: Custom ApiTokenAuthFilter validating Authorization: Bearer <token> against env-configured SHA-256 token hashes (HEADLESS_API_TOKENS)
(d) Integration Env: Reuse Iteration 1 (001-docker-compose-support) localhost SQL Server + Northwind/CarrotCoreMVC seed data
(e) Verification: dotnet test unit/integration tests + scripts/test-headless-api.sh (curl smoke script)
Part 2：Constitution Check
[x] Principle I (Legacy Compatibility): All endpoints scoped under /api/v1/headless/*; existing Razor/MVC routes untouched.
[x] Principle II (Secret Hygiene): Tokens read solely via env vars; uniform 401 Unauthorized JSON without internal stack traces; unpublished drafts strictly excluded.
[x] Principle III (Testing): Automated tests cover auth failure, draft filtering, multi-site isolation, and slug/tag/date queries.
[x] Principle IV (Simplicity): Zero new NuGet packages; direct reuse of existing CMS service layer.
-->

##### ④ 拆任务与分段实施

> 第四步。

拆任务、跑跨文档分析。然后走“分段实施 + 子代理 + Converge 闭环”，防止第二轮大任务撑爆上下文<sup><a href="https://github.com/github/spec-kit/blob/main/docs/how-to/complex-features.md">[13]</a>、<a href="https://github.com/mnriem/spec-kit-aspnet-brownfield-demo">[55]</a></sup>。

```text
/speckit-tasks Execute
/speckit-analyze
```

第一段：先落鉴权过滤器、统一错误模型、基础查询层；人工先过安全关键 Diff。

```text
/speckit-implement

只执行 Phase 1（Setup）和 Phase 2（Foundational），然后停止并汇报进度。
```

<!--
原英文提示词：
/speckit-implement only execute Phase 1 (Setup) and Phase 2 (Foundational), then stop and report progress.
-->

第二段：落五类内容端点与接口测试脚本，并行项交给子代理。

```text
/speckit-implement

执行剩余的用户故事阶段（P1-P3）和 Polish，将带 [P] 标记的并行端点任务委派给子代理。
```

<!--
原英文提示词：
/speckit-implement execute remaining User Story phases (P1-P3) and Polish, delegate parallel [P] endpoint tasks to sub-agents.
-->

##### ⑤ 闭环与回归测试

> 第五步：Converge 闭环与回归测试。

跑 Converge，对照规格/方案/宪法查漏补缺。

```text
/speckit-converge
```

假如 `/speckit-converge` 扫完代码揪出两处隐患：导航树端点漏了草稿过滤、日期倒挂缺少 `400` 校验测试。它不会私改原规格或业务代码，而是**严格只追加**一段 `## Phase 6: Convergence` 到 `tasks.md` 末尾（**AI 补全示例**，按官方 `converge.md` 契约）<sup><a href="https://github.com/github/spec-kit/blob/main/templates/commands/converge.md">[53]</a></sup>。

```text
阶段 6：收敛

- [ ] T029 [CRITICAL] 按宪法 II 与 FR-004，在 NavigationController.GetTree 中强制实施 IsActive 与发布窗口过滤（partial）
- [ ] T030 [HIGH] 按 US2/AC3，在 tests/HeadlessApi/PostsQueryTests.cs 中新增集成测试，覆盖 from > to 非法日期范围返回 400 Bad Request（missing）
```

<!--
英文原文：
Phase 6: Convergence
[ ] T029 [CRITICAL] Enforce IsActive & publish-window filter in NavigationController.GetTree per Constitution II & FR-004 (partial)
[ ] T030 [HIGH] Add integration test covering invalid from > to date range returning 400 Bad Request in tests/HeadlessApi/PostsQueryTests.cs per US2/AC3 (missing)
-->

再补跑一轮 `/speckit-implement`（只做 T029–T030）与 `/speckit-converge`，拿到 `✅ Converged`。最后真机连上第一轮起好的数据库，跑全量回归测试<sup><a href="https://github.github.io/spec-kit/reference/agentic-sdd.html">[18]</a>、<a href="https://github.com/mnriem/spec-kit-aspnet-brownfield-demo">[55]</a></sup>。

```bash
# 启动第一轮建好的本地 SQL Server 并执行两轮全量回归验证
docker compose up -d
dotnet test
./scripts/test-headless-api.sh
```

两轮迭代跑顺后，平台组可把这套“中文预设 + Git 规范扩展 + Bug 修复 + 企业门禁工作流”封成团队 `bundle.yml`。全公司一键拉齐。（**AI 补全示例**，按官方 Bundle API Schema v1.0；落地时用 `specify <type> info <id> --versions` 查出的真实版本号替换占位版本）<sup><a href="https://github.com/github/spec-kit/blob/main/docs/bundles/api.md">[33]</a>、<a href="https://github.github.io/spec-kit/overview/catalogs.html">[35]</a>、<a href="https://github.com/github/spec-kit/blob/main/docs/bundles/developing.md">[61]</a></sup>。

```yaml
# 文件路径：team-brownfield-bundle/bundle.yml（AI 补全示例配置；版本号为示意占位）
schema_version: "1.0"
bundle:
  id: "corp-medium-brownfield"
  name: "Enterprise Medium Brownfield SDD Bundle"
  version: "1.0.0"
  role: "developer"
  description: "中型存量项目标准研发包：含中文预设、Git规范分支、Bug修复与门禁工作流"
  author: "Platform Engineering Team"
  license: "MIT"

requires:
  speckit_version: ">=1.4.6,<2.0.0"

provides:
  extensions:
    - id: "git"
      version: "1.0.0"
      priority: 10
    - id: "bug"
      version: "1.0.2"
      priority: 10
  presets:
    - id: "zh-cn"
      version: "1.0.0"
      priority: 5
      strategy: "replace"
  workflows:
    - id: "enterprise-sdd-gated"
      version: "1.0.0"

tags:
  - enterprise
  - brownfield
  - zh-cn
```

## 6. 更多案例速查

> 更多代表性实战案例与资源速查表。

除上面精讲的 ASP.NET 存量双迭代案例，2026 年底社区还有 **9 个最有参考价值的公开代码仓库与实战演示**。下面逐项列出，可直接按你的公司技术栈和目标场景对标拆解：

| 实战案例名称                                   | 项目形态与规模                         | 技术栈                                         | 覆盖轮次 / 核心流程                      | 最大亮点与看点                                                                                                                | 学习资源链接                                                                                                                                                                                                                                                            |
| ---------------------------------------------- | -------------------------------------- | ---------------------------------------------- | ---------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **NASA Hermes 遥测看板**（Manfred Riem）       | 存量中大型（9.85 万行 / 436 文件）     | Go (gRPC) + React/TS + Docker                  | 1 轮核心特性（文末含 `002-` 扩展指引）   | ① 全程脱离 IDE，纯终端用 Copilot CLI 跑通 12 步；<br>② 完整记录真机排查 CORS 和造模拟数据的对话                               | 讲义与仓库：`https://github.com/mnriem/spec-kit-go-brownfield-demo/blob/main/WORKSHOP.md`<br><br>参考：<sup><a href="https://github.com/mnriem/spec-kit-go-brownfield-demo/blob/main/WORKSHOP.md">[63]</a></sup>                                                        |
| **Eclipse Piranha 管理后台**（Manfred Riem）   | 存量超大型（42 万行 / 180 Maven 模块） | Java / Jakarta EE / Maven                      | 1 轮复杂模块新增                         | ① 检验 Spec Kit 在极深的多模块 Java 老仓里如何守住架构边界；<br>② 零文档起手加后台                                            | 代码仓库：`https://github.com/mnriem/spec-kit-java-brownfield-demo`<br><br>参考：<sup><a href="https://www.paperclipped.de/en/blog/github-spec-kit-spec-driven-development/">[15]</a>、<a href="https://github.com/mnriem/spec-kit-java-brownfield-demo">[82]</a></sup> |
| **DnsKitBundle 企业组件库**（Nowo Tech）       | 真实生产开源库（166 生产源码文件）     | PHP (Symfony) + TS/JS + Vitest                 | 多轮迭代（`001-baseline` + `002+`）      | ① 示范怎么维护 100% 映射生产源码的 `code-inventory.md`；<br>② 把规格同步写进 PR 合并检查表和 `composer qa`                    | 规范与仓库：`https://github.com/nowo-tech/DnsKitBundle/blob/main/docs/SPEC-KIT.md`<br><br>参考：<sup><a href="https://github.com/nowo-tech/DnsKitBundle/blob/main/docs/SPEC-KIT.md">[56]</a></sup>                                                                      |
| **Focus List 待办演练库**（NashTech Garage）   | 教学型轻存量 Web 应用                  | Expo / React Native + `node --test`            | 1 轮增量功能（任务优先级）               | ① 仓库里附了讲师纯手写的参考答案 `workshop-artifacts/`；<br>② 方便拿 AI 生成的 Spec/Plan 做对比纠偏                           | 教材与仓库：`https://github.com/nashtech-garage/focus-list-speckit-walkthrough`<br><br>参考：<sup><a href="https://github.com/nashtech-garage/focus-list-speckit-walkthrough/blob/main/README.md">[62]</a></sup>                                                        |
| **Copilot Plugin：立项到交付**（Manfred Riem） | 真实开源文档与特性交付                 | GitHub Copilot CLI Plugin + Markdown           | 完整上游评估 + 1 轮 SDD 交付             | ① 稀缺的 `assess` 五步立项实战；<br>② 从一条真实 GitHub Issue 起步；<br>③ 拿到 `go` 结论再无缝转进 SDD                        | 教程与仓库：`https://github.com/mnriem/spec-kit-copilot-plugin-demo`<br><br>参考：<sup><a href="https://github.com/mnriem/spec-kit-copilot-plugin-demo">[22]</a></sup>                                                                                                  |
| **LLM 性能分析平台**（Manfred Riem）           | 全新绿地全栈项目                       | Java Spring Boot + React + PostgreSQL + Docker | 1 轮完整全栈开发（含 Clarify & Analyze） | ① 绿地项目开箱示范；<br>② 完整保留了 `specs/001-llm-perf-analytics/` 下含澄清问答的全套设计与任务制品                         | 教程与仓库：`https://github.com/mnriem/spec-kit-spring-react-demo`<br><br>参考：<sup><a href="https://github.com/mnriem/spec-kit-spring-react-demo">[83]</a></sup>                                                                                                      |
| **跨平台时区 CLI 工具**（Manfred Riem）        | 全新绿地工具                           | .NET Core 单文件多架构编译                     | 1 轮需求、3 轮分段 Pass 实施             | 直观演示：大实现一轮跑不完时，怎么连跑 Pass 1 / Pass 2 / Pass 3 把 `tasks.md` 逐步清空                                        | 教程与仓库：`https://github.com/mnriem/spec-kit-dotnet-cli-demo`<br><br>参考：<sup><a href="https://github.com/mnriem/spec-kit-dotnet-cli-demo">[84]</a></sup>                                                                                                          |
| **AIDE 扩展 7 步实战**（Manfred Riem）         | 绿地金融交易原型（多工作项）           | Spring 4 + JDK 25 + React + PostgreSQL         | 愿景→路线图→多工作项连续交付             | 演示怎么用第三方 **Extension** 彻底把默认 SDD 替换成带自我纠偏反馈环的自定义研发流                                            | 教程与仓库：`https://github.com/mnriem/spec-kit-aide-extension-demo`<br><br>参考：<sup><a href="https://github.com/mnriem/spec-kit-aide-extension-demo">[85]</a></sup>                                                                                                  |
| **Pirate Speak 预设实战**（Manfred Riem）      | 绿地微服务验证                         | Java 25 + Spring Boot 4 + Thymeleaf            | 1 轮完整流程 + 预设定制演示              | 虽是海盗黑话趣味演示，但讲得最透：① 怎么用 **Preset** 无侵入替换全套模板命令；<br>② 怎么触发 AI 自动调研 Spring Boot 4 新变更 | 教程与仓库：`https://github.com/mnriem/spec-kit-pirate-speak-preset-demo`<br><br>参考：<sup><a href="https://github.com/mnriem/spec-kit-pirate-speak-preset-demo">[86]</a></sup>                                                                                        |

## 7. 30 天上手清单

> 30 天企业上手行动清单。

把 Spec Kit 稳妥带进手头的企业项目，按四周节奏小步快跑最不容易翻车。

<img src="imgs/ai-survey-261231-speckit-landscape-2026/图-四周行动清单.svg" style="display: block; width: 800px;" alt="四周行动清单">

<!-- 图片内容说明
路径：imgs/ai-survey-20-speckit-landscape-2026/图-四周行动清单.svg
用途：展示 30 天企业上手行动清单的四周节奏与每周要点
内容：标题「四周行动清单：从跑通到固化治理的四步节奏」。四张卡片横向排列、蓝色箭头串联：1 第 1 周 · 1 小时跑通五步流程；2 第 2 周 · 中型老仓试点 + 短宪法；3 第 3 周 · 2–3 个真实增量 + 门禁与 converge；4 第 4 周 · 复盘账单，ROI 为正再固化治理。底部说明：第 4 周复盘与是否固化，以第 3 周耗时、返工率与 Token 成本为依据。
-->

> 第 4 周复盘和是否固化治理，都以第 3 周记录的耗时、返工率与 Token 成本为依据。

1. **第 1 周（1 小时跑通手感）**：拉下 `focus-list-speckit-walkthrough`，亲手走一遍 `specify → plan → tasks → implement → converge`，拿手写参考答案对照，体会“好规格 vs 烂规格”<sup><a href="https://github.com/nashtech-garage/focus-list-speckit-walkthrough/blob/main/README.md">[62]</a></sup>。
2. **第 2 周（在自己的中型老仓做无痛试点）**：切独立分支初始化 Spec Kit，装 `git` 扩展（中文团队可试 `zh-cn` 或 `lean` 预设），先深度扫描，提炼一版短小精悍的 `constitution.md`<sup><a href="https://github.github.io/spec-kit/how-to/existing-projects.html">[11]</a>、<a href="https://github.com/github/spec-kit/blob/main/presets/catalog.community.json">[41]</a>、<a href="https://github.com/mnriem/spec-kit-aspnet-brownfield-demo">[55]</a></sup>。
3. **第 3 周（连续交付 2–3 个真实增量切片）**：挑两三个有跨层改动、边界清晰的真实需求，强制过 `clarify` 和 `analyze`。大任务分段执行，用 `converge` 加真实单测收口，并记录耗时、返工率与 Token 成本<sup><a href="https://wavect.io/blog/github-spec-kit-production-guide/">[7]</a>、<a href="https://github.com/github/spec-kit/blob/main/docs/how-to/complex-features.md">[13]</a></sup>。
4. **第 4 周（团队固化与治理升级）**：拿实测账单复盘。ROI 为正后，再搭内网私有审核 Catalog，把磨合好的预设、看板扩展和门禁工作流封进 `bundle.yml` 推给全组<sup><a href="https://wavect.io/blog/github-spec-kit-production-guide/">[7]</a>、<a href="https://github.com/github/spec-kit/blob/main/docs/extensions/catalogs.md/">[34]</a>、<a href="https://developer.microsoft.com/blog/from-spec-first-to-enterprise-ready-extending-github-spec-kit/">[54]</a></sup>。

## 8. 参考资料

- \[1\] [GitHub Spec Kit - SDD Observatory](https://sddobservatory.com/frameworks/spec-kit/)
- \[2\] [spec-kit/CHANGELOG.md at main - GitHub](https://github.com/github/spec-kit/blob/main/CHANGELOG.md)
- \[3\] [Spec Kit Documentation - GitHub Pages](https://github.github.com/spec-kit/)
- \[4\] [spec-kit/newsletters/2026-August.md at main - GitHub](https://github.com/github/spec-kit/blob/main/newsletters/2026-August.md)
- \[5\] [Spec Kit 文档：版本演进历史](https://github.github.io/spec-kit/overview/history.html)
- \[6\] [GitHub Spec Kit: How It Works and When to Use It (2026)](https://codemyspec.com/blog/github-spec-kit-guide)
- \[7\] [GitHub Spec Kit Review for Production Teams - Wavect](https://wavect.io/blog/github-spec-kit-production-guide/)
- \[8\] [GitHub Spec Kit vs BMAD Method (2026) - defract](https://defract.dev/blog/github-spec-kit-vs-bmad-method)
- \[9\] [GitHub Spec Kit Spec-Driven Development (SDD) Toolkit ... - AI郵報](https://www.aiposthub.com/en/github-spec-kit-tops-150-000-stars-farewell-to-vibe-coding-how-does-spec-driven-development-sdd-bring-ai-coding-into-practice-en-2cba05/)
- \[10\] [spec-kit/newsletters/2026-June.md at main - GitHub](https://github.com/github/spec-kit/blob/main/newsletters/2026-June.md)
- \[11\] [Spec Kit 文档：存量项目接入指南](https://github.github.io/spec-kit/how-to/existing-projects.html)
- \[12\] [spec-kit/docs/how-to/persisting-specs.md at main - GitHub](https://github.com/github/spec-kit/blob/main/docs/how-to/persisting-specs.md/)
- \[13\] [spec-kit/docs/how-to/complex-features.md at main - GitHub](https://github.com/github/spec-kit/blob/main/docs/how-to/complex-features.md)
- \[14\] [Spec Kit 中文 README - GitHub](https://github.com/github/spec-kit/blob/main/README.zh-CN.md)
- \[15\] [GitHub Spec Kit Tutorial: Spec-Driven Development Guide](https://www.paperclipped.de/en/blog/github-spec-kit-spec-driven-development/)
- \[16\] [GitHub Spec Kit: Setup, Commands and a Worked Example - VibeMap](https://vibemap.ai/blog/github-spec-kit)
- \[17\] [github/spec-kit: Toolkit to help you get started with SDD or any other](https://github.com/github/spec-kit)
- \[18\] [Spec Kit 文档：Agentic SDD 参考](https://github.github.io/spec-kit/reference/agentic-sdd.html)
- \[19\] [\[Feature\]: First-party bugfix and assess bundles with ... - GitHub](https://github.com/github/spec-kit/issues/4495)
- \[20\] [add bundled bug triage workflow extension · Issue #2870 - GitHub](https://github.com/github/spec-kit/issues/2870)
- \[21\] [spec-kit/newsletters/2026-July.md at main - GitHub](https://github.com/github/spec-kit/blob/main/newsletters/2026-July.md)
- \[22\] [mnriem/spec-kit-copilot-plugin-demo - GitHub](https://github.com/mnriem/spec-kit-copilot-plugin-demo)
- \[23\] [Spec Kit 文档：定制指南](https://github.github.io/spec-kit/how-to/customization.html)
- \[24\] [Integrations | Spec Kit Documentation - GitHub Pages](https://github.github.com/spec-kit/integrations/index.html)
- \[25\] [Spec Kit 文档：Extensions 概览](https://github.github.io/spec-kit/extensions/overview.html)
- \[26\] [spec-kit/docs/extensions/api.md - GitHub](https://github.com/github/spec-kit/blob/main/docs/extensions/api.md)
- \[27\] [Spec Kit 文档：Presets 概览](https://github.github.io/spec-kit/presets/overview.html)
- \[28\] [spec-kit/docs/presets/api.md - GitHub](https://github.com/github/spec-kit/blob/main/docs/presets/api.md)
- \[29\] [Spec Kit 文档：Workflows 概览](https://github.github.io/spec-kit/workflows/overview.html)
- \[30\] [spec-kit/docs/workflows/api.md at main - GitHub](https://github.com/github/spec-kit/blob/main/docs/workflows/api.md/)
- \[31\] [Workflow Engine with Catalog System #2142 - spec-kit - GitHub](https://github.com/github/spec-kit/issues/2142)
- \[32\] [Spec Kit 文档：Bundles 概览](https://github.github.io/spec-kit/bundles/overview.html)
- \[33\] [spec-kit/docs/bundles/api.md at main - GitHub](https://github.com/github/spec-kit/blob/main/docs/bundles/api.md)
- \[34\] [spec-kit/docs/extensions/catalogs.md at main - GitHub](https://github.com/github/spec-kit/blob/main/docs/extensions/catalogs.md/)
- \[35\] [Spec Kit 文档：Catalogs 概览](https://github.github.io/spec-kit/overview/catalogs.html)
- \[36\] [spec-kit/newsletters/2026-September.md - GitHub](https://github.com/github/spec-kit/blob/main/newsletters/2026-September.md)
- \[37\] [spec-kit/docs/overview/core.md - GitHub](https://github.com/github/spec-kit/blob/main/docs/overview/core.md)
- \[38\] [Spec Kit - March 2026 Newsletter - Brabrix Skill Hub](https://skillhub.brabrix.com/items/newsletters-2026-march)
- \[39\] [Spec-Driven Development comes to Azure Cosmos DB](https://devblogs.microsoft.com/cosmosdb/spec-driven-development-comes-to-azure-cosmos-db-the-first-database-extension-for-github-spec-kit/)
- \[40\] [Releases · github/spec-kit](https://github.com/github/spec-kit/releases)
- \[41\] [spec-kit/presets/catalog.community.json - GitHub](https://github.com/github/spec-kit/blob/main/presets/catalog.community.json)
- \[42\] [spec-kit/presets/README.md at main - GitHub](https://github.com/github/spec-kit/blob/main/presets/README.md)
- \[43\] [spec-kit/extensions/git/README.md at main - GitHub](https://github.com/github/spec-kit/blob/main/extensions/git/README.md)
- \[44\] [spec-kit/extensions/github/README.md at main · github/spec-kit](https://github.com/github/spec-kit/blob/main/extensions/github/README.md)
- \[45\] [spec-kit/extensions/git/git-config.yml - GitHub](https://github.com/github/spec-kit/blob/main/extensions/git/git-config.yml)
- \[46\] [spec-kit/extensions/catalog.community.json - GitHub](https://github.com/github/spec-kit/blob/main/extensions/catalog.community.json)
- \[47\] [\[Bundle\]: Add ado · Issue #5317 · github/spec-kit](https://github.com/github/spec-kit/issues/5317)
- \[48\] [Update AEE catalog entry to v1.5.1 · Issue #4984 · github/spec-kit](https://github.com/github/spec-kit/issues/4984)
- \[49\] [Community Extensions | Spec Kit Documentation - GitHub Pages](https://github.github.com/spec-kit/community/extensions.html)
- \[50\] [\[Extension\]: Update speckit-superpowers-bridge to v1.4.0 #5664](https://github.com/github/spec-kit/issues/5664)
- \[51\] [AzureCosmosDB/spec-kit-cosmosdb: Best-practice Azure Cosmos](https://github.com/AzureCosmosDB/spec-kit-cosmosdb)
- \[52\] [\[Extension\]: Add Workflow Gates · Issue #5886 · github/spec-kit](https://github.com/github/spec-kit/issues/5886)
- \[53\] [spec-kit/templates/commands/converge.md at main - GitHub](https://github.com/github/spec-kit/blob/main/templates/commands/converge.md)
- \[54\] [From Spec-First to Enterprise-Ready: Extending GitHub Spec Kit](https://developer.microsoft.com/blog/from-spec-first-to-enterprise-ready-extending-github-spec-kit/)
- \[55\] [A spec-kit demo showing how to extend a brownfield ASP.NET CMS](https://github.com/mnriem/spec-kit-aspnet-brownfield-demo)
- \[56\] [DnsKitBundle/docs/SPEC-KIT.md at main · nowo-tech/DnsKitBundle](https://github.com/nowo-tech/DnsKitBundle/blob/main/docs/SPEC-KIT.md)
- \[57\] [Using Spec-kit with a team of developers who are working ... - GitHub](https://github.com/github/spec-kit/discussions/1826)
- \[58\] [spec-kit/extensions/git/commands/speckit.git.feature.md at main](https://github.com/github/spec-kit/blob/main/extensions/git/commands/speckit.git.feature.md)
- \[59\] [spec-kit/extensions/README.md at main - GitHub](https://github.com/github/spec-kit/blob/main/extensions/README.md)
- \[60\] [spec-kit/docs/bundles/overview.md at main - GitHub](https://github.com/github/spec-kit/blob/main/docs/bundles/overview.md)
- \[61\] [spec-kit/docs/bundles/developing.md at main - GitHub](https://github.com/github/spec-kit/blob/main/docs/bundles/developing.md)
- \[62\] [README.md - focus-list-speckit-walkthrough - GitHub](https://github.com/nashtech-garage/focus-list-speckit-walkthrough/blob/main/README.md)
- \[63\] [spec-kit-go-brownfield-demo/WORKSHOP.md at main · mnriem](https://github.com/mnriem/spec-kit-go-brownfield-demo/blob/main/WORKSHOP.md)
- \[64\] [Spec Kit 文档：Quickstart](https://github.github.io/spec-kit/quickstart.html)
- \[65\] [spec-kit/templates/spec-template.md - GitHub](https://github.com/github/spec-kit/blob/main/templates/spec-template.md)
- \[66\] [GitHub Spec Kit: A Guide to Spec-Driven AI Development | sph.sh](https://sph.sh/en/posts/github-speckit-ai-specification-framework/)
- \[67\] [博客园：Spec-Kit 原理实战（uniqueDong）](https://www.cnblogs.com/uniqueDong/p/21445296)
- \[68\] [spec-kit/templates/commands/plan.md at main - GitHub](https://github.com/github/spec-kit/blob/main/templates/commands/plan.md)
- \[69\] [spec-kit/templates/plan-template.md - GitHub](https://github.com/github/spec-kit/blob/main/templates/plan-template.md)
- \[70\] [spec-kit/templates/commands/checklist.md at main - GitHub](https://github.com/github/spec-kit/blob/main/templates/commands/checklist.md)
- \[71\] [Spec-Driven Development Quickstart | Spec Kit Documentation](https://github.github.com/spec-kit/quickstart.html)
- \[72\] [spec-kit/templates/commands/tasks.md at main - GitHub](https://github.com/github/spec-kit/blob/main/templates/commands/tasks.md)
- \[73\] [spec-kit/templates/tasks-template.md at main - GitHub](https://github.com/github/spec-kit/blob/main/templates/tasks-template.md)
- \[74\] [Spec Kit 文档：演进中的规格（evolving specs）](https://github.github.io/spec-kit/how-to/evolving-specs.html)
- \[75\] [博客园：《Spec-Kit 实战》企业宪法精简版（lying7）](https://www.cnblogs.com/lying7/p/23916169)
- \[76\] [spec-kit/extensions/assess/commands/speckit.assess.research.md](https://github.com/github/spec-kit/blob/main/extensions/assess/commands/speckit.assess.research.md)
- \[77\] [spec-kit/docs/workflows/cli.md at main - GitHub](https://github.com/github/spec-kit/blob/main/docs/workflows/cli.md)
- \[78\] [Implement Spec-Driven Development using the GitHub Spec Kit](https://learn.microsoft.com/en-us/training/modules/spec-driven-development-github-spec-kit-enterprise-developers/)
- \[79\] [Spec Driven Development Full Course | GitHub Spec Kit Tutorial](https://www.youtube.com/watch?v=chmwCR_rAeQ)
- \[80\] [24 - Spec Kit | Agentic Software Development - Courses](https://courses.taltech.akaver.com/agentic-software-development/lectures/speckit)
- \[81\] [spec-kit/spec-driven.md at main - GitHub](https://github.com/github/spec-kit/blob/main/spec-driven.md)
- \[82\] [A spec-kit demo showing how to extend a brownfield Jakarta EE](https://github.com/mnriem/spec-kit-java-brownfield-demo)
- \[83\] [A spec-kit demo showing how to build an LLM Performance ... - GitHub](https://github.com/mnriem/spec-kit-spring-react-demo)
- \[84\] [A spec-kit demo showing how to build a .NET CLI tool from ... - GitHub](https://github.com/mnriem/spec-kit-dotnet-cli-demo)
- \[85\] [mnriem/spec-kit-aide-extension-demo - GitHub](https://github.com/mnriem/spec-kit-aide-extension-demo)
- \[86\] [mnriem/spec-kit-pirate-speak-preset-demo - GitHub](https://github.com/mnriem/spec-kit-pirate-speak-preset-demo)
- \[87\] [spec-kit/templates/commands/clarify.md at main - GitHub](https://github.com/github/spec-kit/blob/main/templates/commands/clarify.md)
- \[88\] [spec-kit/templates/commands/analyze.md at main - GitHub](https://github.com/github/spec-kit/blob/main/templates/commands/analyze.md)
- \[89\] [Spec Kit 文档：内置 Workflow Step 类型与 shell 安全说明](https://github.github.io/spec-kit/workflow-steps/types.html)
- \[90\] [Spec Kit 文档：社区 Workflows 目录](https://github.github.io/spec-kit/community/workflows.html)
