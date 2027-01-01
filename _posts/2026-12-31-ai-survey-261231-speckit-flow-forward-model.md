---
title: 技术调研：Spec Kit Flow-Forward 2026
author: fangkun119
date: 2026-12-31 01:00:00 +0800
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

<!--
ai-survey-261231-speckit-flow-forward-model
技术调研：Spec Kit Flow-Forward 模型 2026 最新进展
-->

> Spec Kit SDD 工作流建立在「规格持久化模型」上。官方支持四种：① Flow-Forward；② Living Spec；③ Flow-Back；④ Constitution-Only。其中 Flow-Forward 用得最多。
>
> 2026 年，Spec Kit 从「裸跑理念」升级到「工具化治理」，版本从 v1.0.0 迭代到 v1.5.1。它不再只适合有限规模的绿地项目，已经能广泛覆盖企业开发的各类常见需求。
>
> 本调研聚焦 Spec Kit 在 2026 的新进展：Flow-Forward 的社区趋势、绿地与棕地双轮迭代步骤、最佳实践与避坑，附完整实战案例。
　
{: .no_toc }

<details close markdown="block">
  <summary>
    目录
  </summary>
  {: .text-delta }
- TOC
{:toc}
</details>

## 1. 一条铁律，两个结论

如果你是传统工程师，习惯写需求、出设计、写代码、提 PR，上手 **Flow-Forward（前向演进）模型**最顺手，运行方式一句话就可概括： **已交付的功能目录（`specs/001-xxx/`）永远冻结不改；需求变了，直接开新目录（`specs/002-yyy/`）往前推**<sup><a href="https://github.com/github/spec-kit/blob/main/docs/how-to/persisting-specs.md/">[1]</a>、<a href="https://github.github.com/spec-kit/how-to/persisting-specs.html">[2]</a></sup>。

2026 年下半年，社区对 Flow-Forward 明显分化<sup><a href="https://github.github.com/spec-kit/how-to/persisting-specs.html">[2]</a>、<a href="https://github.com/github/spec-kit/issues/5729">[3]</a>、<a href="https://github.com/github/spec-kit/discussions/5018">[4]</a>、<a href="https://specroot.io/notes/spec-first-spec-anchored-spec-as-source/">[5]</a></sup>：

❌ **“只建新目录、不管旧文档”的裸跑派正在踩坑退场**；
✅ **“治理型 Flow-Forward”** 配齐血缘链接、Git 不可变锁与上下文隔离，反而成了企业审计、复杂棕地改造与清晰模块迭代的正规军。

针对 SDD 早期两个最常见的实战卡点，先给明确结论（完整论证见第 5 章） <sup><a href="https://github.github.com/spec-kit/how-to/existing-projects.html">[6]</a>、<a href="https://github.github.com/spec-kit/how-to/contract-driven-development.html">[7]</a>、<a href="https://spec-kit.atomgit.com/en/how-to/spec-of-specs.html">[8]</a>、<a href="https://github.com/github/spec-kit/discussions/5018">[4]</a>、<a href="https://specroot.io/notes/spec-first-spec-anchored-spec-as-source/">[5]</a>、<a href="https://www.anthropic.com/research/effective-context-engineering-for-ai-agents">[9]</a>、<a href="https://forum.cursor.com/t/preventing-agent-from-using-certain-files-or-directories/171212">[10]</a></sup>：

**① 只用当轮设计稿生成 Spec、彻底摆脱庞大的全局设计稿，完全能做到**，而且是 Spec Kit 官方推崇的标准做法。秘诀是用“宪法 + 浅层路线图 + 现态契约”取代厚重总设计稿。

**② 只靠当轮生成的 `spec.md`、`plan.md`、`tasks.md` 跑完开发、摆脱堆积如山的历史 Spec 文件，不仅能做到，而且必须这么做**。前提是分清“不读历史 Spec”和“仍需读取现行代码、回归测试与现态契约”，再靠目录屏蔽和短小 ADR 补齐历史设计理由。

## 2. 社区现状：裸跑遇冷，治理型升温

Spec Kit 官方文档把 Spec 持久化策略分成四种模型。第 4 种 `Constitution-Only` 是官方 2026 年 11 月开始新增文档化的模式。Spec Kit 自己的代码库用的正是这一种<sup><a href="https://github.github.com/spec-kit/how-to/persisting-specs.html">[2]</a>、<a href="https://github.com/github/spec-kit/discussions/5294">[11]</a></sup>。

Flow-Forward 在其中的位置，一张表看清：

| 持久化模型                        | 交付后怎么管文档                                                                                                                                                  | 最适合什么场景                                                                                                                                                                                                            | 最大隐患                                                                                                                                                                                                                                           | 2026 下半年社区热度                                                                                                                                                                                                                         |
| --------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Flow-Forward（前向演进）**      | ① 旧目录永久冻结；<br>② 新需求建新目录<br><br>参考：<sup><a href="https://github.github.com/spec-kit/how-to/persisting-specs.html">[2]</a></sup>                  | 强审计追溯、边界清晰特性、棕地增量变更单<br><br>参考：<sup><a href="https://github.github.com/spec-kit/how-to/persisting-specs.html">[2]</a>、<a href="https://github.com/github/spec-kit/discussions/5018">[4]</a></sup> | 上下文碎片化、重复定义、旧文档误导 AI<br><br>参考：<sup><a href="https://github.github.com/spec-kit/how-to/persisting-specs.html">[2]</a>、<a href="https://specroot.io/notes/spec-first-spec-anchored-spec-as-source/">[5]</a></sup>              | **分化明显**：裸跑遇冷，带锁+链接的治理型升温<br><br>参考：<sup><a href="https://github.com/github/spec-kit/issues/5729">[3]</a>、<a href="https://specroot.io/notes/spec-first-spec-anchored-spec-as-source/">[5]</a></sup>                |
| **Living Spec（活文档）**         | ① `spec.md` 是长期合同；<br>② 改完它再重生成 plan/tasks<br><br>参考：<sup><a href="https://github.github.com/spec-kit/how-to/persisting-specs.html">[2]</a></sup> | 核心产品契约稳定、高频持续演进的业务模块<br><br>参考：<sup><a href="https://github.github.com/spec-kit/how-to/persisting-specs.html">[2]</a></sup>                                                                        | ① 重生成时易丢技术权衡理由；<br>② 靠人守纪律防漂移<br><br>参考：<sup><a href="https://github.github.com/spec-kit/how-to/persisting-specs.html">[2]</a>、<a href="https://specroot.io/notes/spec-first-spec-anchored-spec-as-source/">[5]</a></sup> | **稳步上升**：OpenSpec 借此升入 Thoughtworks Trial 环<br><br>参考：<sup><a href="https://specroot.io/notes/spec-first-spec-anchored-spec-as-source/">[5]</a>、<a href="https://www.taskade.com/blog/spec-driven-development">[12]</a></sup> |
| **Flow-Back（回流同步）**         | 改代码/改计划后，反过来把所有文档对齐<br><br>参考：<sup><a href="https://github.github.com/spec-kit/how-to/persisting-specs.html">[2]</a></sup>                   | 小团队极速探索、边写边推翻原设计<br><br>参考：<sup><a href="https://github.github.com/spec-kit/how-to/persisting-specs.html">[2]</a></sup>                                                                                | 静默漂移——改了代码忘了回写 Spec<br><br>参考：<sup><a href="https://github.github.com/spec-kit/how-to/persisting-specs.html">[2]</a></sup>                                                                                                          | **小团队常用**：官方尚无核心自动回写命令，靠社区扩展<br><br>参考：<sup><a href="https://github.com/github/spec-kit/issues/4940">[13]</a></sup>                                                                                              |
| **Constitution-Only（仅留宪法）** | ① 只长期留宪法；<br>② 交付后归档或 gitignore `specs/`<br><br>参考：<sup><a href="https://github.github.com/spec-kit/how-to/persisting-specs.html">[2]</a></sup>   | 已有外部文档系统、讨厌仓库堆满 Markdown 噪音<br><br>参考：<sup><a href="https://github.github.com/spec-kit/how-to/persisting-specs.html">[2]</a></sup>                                                                    | 没建好外部知识归宿时，决策理由直接丢失<br><br>参考：<sup><a href="https://github.github.com/spec-kit/how-to/persisting-specs.html">[2]</a></sup>                                                                                                   | **快速走红**：2026 年底转正，实用派最爱<br><br>参考：<sup><a href="https://specroot.io/notes/spec-first-spec-anchored-spec-as-source/">[5]</a>、<a href="https://github.com/github/spec-kit/discussions/5294">[11]</a></sup>                |

### 2.1 实证数据：裸跑为何退场

> 拆解“只建新目录、不管旧文档”的裸跑做法为何正在退场。

从行业习惯看，Flow-Forward 最贴近程序员本能 <sup><a href="https://specroot.io/notes/spec-first-spec-anchored-spec-as-source/">[5]</a>、<a href="https://manyfast.io/en/blog/living-spec-product-requirements">[14]</a>、<a href="https://arxiv.org/html/2608.25202v5">[15]</a>、<a href="https://jyoung.dev/research/">[16]</a></sup>。

> 卡内基梅隆大学与 Google 团队 2026 年的 **SpecMine 研究**扫描了 73,030 个公开仓库里的 470,795 份 spec，并深挖其中 266 个高频活跃仓库。 结果显示：**81.5% 的 spec 文件在当前路径下仅提交过 1 次**；约 **82.0% 的 spec 用于开发新功能**。

这项研究也提醒：单次提交更反映“按变更建档”的留存习惯，不能直接等同于文档腐烂。但它确实证明：绝大多数团队天然习惯“一轮需求一份档，做完就封存”。

![实证数据揭示裸跑 Flow-Forward 三大硬伤:指标卡与用户故事去向条形图|800](imgs/ai-survey-261231-speckit-flow-forward-model/spec-evidence.svg)
<!--
图片内容说明
路径:imgs/ai-survey-21-speckit-flow-forward-model/spec-evidence.svg
用途:把"裸跑 Flow-Forward"三大硬伤的实证数据画成三张指标卡与用户故事去向条形图,配合下方引用块补充数据来源
内容:三张指标卡（Spec 仅提交1次即冻结 81.5% / 喂历史Spec导致AI翻车 35 / 100 / 无声明的隐性需求覆盖 20 次）+ 单仓 Flow-Forward 目录内用户故事实际去向条形图（实际有效独立故事 45条 (64.3%) / 与旧目录完全重复 14条 (20.0%) / 被后续目录重写 10条 (14.3%) / 最终被废弃 1条 (1.4%)，总计 70 条、来自 17 个 feature 目录）
原图:imgs/ai-survey-21-speckit-flow-forward-model/9eda91d62eab8b493b50b90816cd69f3_MD5.jpeg（本 SVG 重画自该位图截图，原图保留未删）
-->

> Data sources: [SpecMine (CMU & Google, 2026)](https://arxiv.org/html/2608.25202v5), [Manyfast (2026)](https://manyfast.io/en/blog/living-spec-product-requirements), [SpecPath (Wu et al., 2026)](https://arxiv.org/abs/2608.09799), [SpecRoot / Spec Kit #620 (2026)](https://specroot.io/notes/spec-first-spec-anchored-spec-as-source/).

2026 年 8 月到 11 月，多组实证数据接连落地，“只管新建、不管治理”的硬伤摆上了台面。四大诱因：

**① 旧目录不屏蔽，AI 被过期文档带偏**。

案例1：严重影响任务成功率

> 2026 年 8 月，**SpecPath** 论文 “语义等价的规格演进历史” （Wu 等人，arXiv:2608.09799）的测试结论：
> 
> 1. 整体平均准确率波动不大。
> 2. 但原本只看干净终版能做对的 100 个案例，换成带历史修订过程的版本后，**35 个直接翻车**。

案例2：极易受过期历史干扰

> 视频复现了典型翻车：目录 `001` 写着重复提交返回 `409`，新目录 `002` 改了逻辑，`001` 里却没有任何指向 `002` 的提示。

案例3：过期规则被 AI 当成圣经

> Spec Kit Issue #620 里，一位社区实践者盘点了单个 17 目录 Flow-Forward 仓库：70 条故事中 14 条纯重复、10 条被重写、1 条废弃，还有 20 次隐性需求覆盖没写明替代关系 <sup><a href="https://specroot.io/notes/spec-first-spec-anchored-spec-as-source/">[5]</a>、<a href="https://arxiv.org/abs/2608.09799">[17]</a>、<a href="https://arxiv.org/html/2608.09799v1">[18]</a>、<a href="https://www.youtube.com/shorts/JabWurhSCQk">[19]</a></sup>。

**② 行业权威对“文档泛滥”亮黄牌**（Thoughtworks 技术雷达 Vol. 35，2026-11-04 <sup><a href="https://www.taskade.com/blog/spec-driven-development">[12]</a>、<a href="https://manyfast.io/en/blog/living-spec-product-requirements">[14]</a>、<a href="https://specroot.io/notes/spec-first-spec-anchored-spec-as-source/">[5]</a>、<a href="https://agileailabs.com/what-is-spec-driven-development.html">[20]</a></sup>）。

| 技术雷达条目                       | 内容                                   | 评级环  | 备注             |
| ---------------------------------- | -------------------------------------- | ------- | ---------------- |
| **AI-driven documentation sprawl** | AI 驱动的文档泛滥                      | Caution |                  |
| **Spec-Driven Development**        |                                        | Assess  | 连续一年留在该环 |
| **OpenSpec**                       | 主打“当前态能力 Spec + 变更增量 Delta” | Trial   |                  |

> 按推荐程度排序：Trial（试验）> Assess（评估）> Caution（慎用）

**③ “写了文档就少 Bug”的滤镜被打破，社区倒逼验证闭环**。

降低缺陷率未达预期

> 2026 年 10 月，ESEM 会议的实证研究分析了 119 个开源库的 88,052 个 PR：仅靠静态规范附件，缺陷率没有降低。作者也说明了局限：样本里 99.9% 只是贴了 Issue 或 Jira 链接，未覆盖 Spec Kit/Kiro 仓库。

遭遇新的效率瓶颈

> Asana 内部试点（7 名工程师、4 个月）录得 PR 吞吐量上升 38%，却碰上了 Spec 评审瓶颈。
> 
> 外包厂商 Uvik Software 的 50 工单自测基准显示，Spec 仅在跨 6 个以上文件的复杂任务上优势明显，小改动反而拖慢节奏<sup><a href="https://medium.com/@squalliahmed/a-study-of-88-052-pull-requests-found-specs-dont-reduce-defects-business-analysts-know-why-d78bc35a8982">[21]</a>、<a href="https://www.arrowhitech.com/market-insight/spec-driven-development/">[22]</a>、<a href="https://www.youtube.com/watch?v=UILHHWztjSw">[24]</a></sup>。

**④ AI 会“规范凑合”（Specification Satisficing）**。2026 年 11 月，普渡大学研究（arXiv:2611.16289）揭示了 **Specification Satisficing（规范凑合效应）**：Agent 明明想到了合规方案，却自己找理由，选了个省事但不合规的做法<sup><a href="https://arxiv.org/html/2611.16289">[23]</a></sup>。

### 2.2 治理型升级

> Flow-Forward 从“裸跑理念”升级为“工具化治理”。

但别误以为 Flow-Forward 要凉 —— 恰恰相反，**它在 2026 年下半年完成了从“裸跑理念”到“工具化治理”的升级**：

![Flow-Forward 2026 下半年治理化升级时间线|800](imgs/ai-survey-261231-speckit-flow-forward-model/flow-forward-timeline.svg)

<!--
图片内容说明
路径:imgs/ai-survey-21-speckit-flow-forward-model/flow-forward-timeline.svg
用途:把 2026-08 到 2026-12 Flow-Forward 从裸跑理念升级到工具化治理的四个里程碑画成垂直时间线,配合下方"三个关键拼图"引用块补充生态细节
内容:左列月份轴（2026-08/2026-10/2026-11/2026-12）串起四张里程碑卡:Spec Kit v1.0.0 发布 → 核心解耦（.specify/feature.json 活跃目录指针、/speckit-converge 成标配）→ Constitution-Only 官方文档化（技术雷达将文档泛滥列入 Caution）→ flow-forward 扩展入官方社区目录（迭代至 v1.5.1）
-->

时间线之外的三个关键拼图：

**① 不可变锁扩展进官方目录**

> 官方社区目录收录的 `spec-kit-flow-forward` 扩展（`Issue #5729` / `PR #5737`），提供 **Git tree hash 不可变锁**与**跨目录需求引用校验/依赖环检测**，直接卡进 CI 门禁<sup><a href="https://github.com/github/spec-kit/issues/5729">[3]</a></sup>；

**② 配套界面做血缘可视化**

> SpecKit Companion 等配套界面原生采用 Flow-Forward，用 `.spec-context.json` 的 `source`、`extends`、`supersedes` 渲染血缘卡片，直接标红“已被某目录替换”<sup><a href="https://speckit-companion.dev/docs/steps/">[30]</a></sup>；

**③ 棕地共识：Spec 封存，契约/ADR 留存**

> 多服务企业棕地讨论（`Spec Kit #5018`）中，资深架构师主推“把 Feature Spec 当上线即关闭的变更记录，只把长期有效的契约和 ADR 提炼出来”<sup><a href="https://github.com/github/spec-kit/discussions/5018">[4]</a></sup>。

一句话定性 2026 下半年趋势：**没纪律的裸跑 Flow-Forward 正在被淘汰 —— 轻项目转向 Constitution-Only，高频单一业务转向 Living Spec 或 OpenSpec；重审计、强合规和棕地增量演进团队，正在全面转向“带锁、带血缘、带隔离”的治理型 Flow-Forward ** <sup><a href="https://github.github.com/spec-kit/how-to/persisting-specs.html">[2]</a>、<a href="https://github.com/github/spec-kit/issues/5729">[3]</a>、<a href="https://github.com/github/spec-kit/discussions/5018">[4]</a>、<a href="https://specroot.io/notes/spec-first-spec-anchored-spec-as-source/">[5]</a></sup>。

> 据第三方追踪统计，Spec Kit GitHub 星标已过 15.5 万，生态扩到 43 种集成选项和 186 个社区扩展<sup><a href="https://github.github.com/spec-kit/">[25]</a>、<a href="https://felipefontoura.com/articles/github-spec-kit/">[26]</a>、<a href="https://codemyspec.com/blog/spec-driven-development">[27]</a>、<a href="https://github.github.com/spec-kit/cheat-sheet.html">[28]</a>、<a href="https://github.com/github/spec-kit/releases">[29]</a></sup>。

## 3. 落地步骤（绿地、棕地项目）

### 3.1 前提

先认清前提：**Flow-Forward 是团队协作规范，不是 Spec Kit CLI 里的开关**。无论选哪种持久化模型，交付单个特性的核心流水线完全一致：`specify → plan → tasks → implement → converge`（复杂需求在中间插 `clarify`、`checklist`、`analyze` 三道质检关）<sup><a href="https://github.github.com/spec-kit/how-to/persisting-specs.html">[2]</a>、<a href="https://felipefontoura.com/articles/github-spec-kit/">[26]</a>、<a href="https://github.github.com/spec-kit/how-to/evolving-specs.html">[31]</a></sup>。

> 另外提醒版本细节：v1.0 之后 Spec Kit 默认走 Agent Skills 模式，在 GitHub Copilot、Claude Code 等聊天框里通常写作 `/speckit-specify`（部分旧集成或扩展写 `/speckit.specify`，功能一致）。下文核心技能按新版 `-` 写法展示，扩展按其声明的 `.` 写法展示。<sup><a href="https://github.com/github/spec-kit/issues/5729">[3]</a>、<a href="https://github.com/github/spec-kit">[32]</a>、<a href="https://codalio.com/blog/spec-driven-development-in-the-age/">[33]</a>、<a href="https://github.github.com/spec-kit/reference/agentic-sdd.html">[34]</a></sup>。

### 3.2 绿地项目：五步双轮迭代

#### (1) 绿地项目和棕地项目

> 路线覆盖 0→1→N。

![绿地与棕地五步路线对比|800](imgs/ai-survey-261231-speckit-flow-forward-model/flow-forward-route.svg)
<!--
图片内容说明
路径:imgs/ai-survey-21-speckit-flow-forward-model/flow-forward-route.svg
用途:把绿地（0→1→N）与棕地（老仓库无痛接入）两条五步接入路线并置对比,配合下方读图要点说明两条路线的分叉点与共同收尾动作
内容:左右两块面板各含 5 个自上而下的流程节点;左面板（蓝,绿地项目 0→1→N）:装 CLI 初始化/装 flow-forward 扩展 → /speckit-constitution 立规矩/写死持久化条款 → 第 1 轮 MVP/specs/001-xxx/ 全流程跑完 → 同 PR 合并/lock 上锁 + 忽略规则屏蔽 → 需求变更直接开/specs/002-yyy/ 前向演进;右面板（紫,棕地项目老仓库无痛接入）:干净基线/specify init --here 原地接入 → 扫老代码反推真实宪法 → 001 = 边界清晰中小增量/写死兼容红线 → 贴老架构规划与收敛/合并时知识提纯 → 合并后同样冻结上锁
-->

绿地与棕地项目

| 对比项             | 要点                                                                                 |
| ------------------ | ------------------------------------------------------------------------------------ |
| **分叉点在“起点”** | 绿地直接立规矩开跑；<br>棕地必须先扫代码反推真实宪法、挑边界清晰的中小增量当 `001`。 |
| **共同点**         | 每轮交付后“同 PR 合并 → 上锁 → 屏蔽”，需求变更永远前向开新目录，绝不回头改旧目录。   |

#### (2) 绿地项目使用 Flow-Forward

新项目用 Flow-Forward 最清爽，按这 5 步直接跑通：

##### **① 装 CLI 并初始化项目**

终端装好 `specify-cli`，选主力 AI 工具（Copilot、Claude Code、Cursor 等都支持），顺手装上社区的 `flow-forward` 扩展<sup><a href="https://github.com/github/spec-kit/issues/5729">[3]</a>、<a href="https://github.github.com/spec-kit/">[25]</a>、<a href="https://github.com/github/spec-kit">[32]</a></sup>。

```bash
specify extension add flow-forward
```

##### **② 用 `/speckit-constitution` 立规矩**

把技术栈偏好、测试底线、安全红线写进 `.specify/memory/constitution.md`，**务必写进一条持久化条款**：声明采用 Flow-Forward，已合并的 `specs/00N-*/` 严禁修改。

```text
/speckit-constitution 

<其它提示词> 

采用 Flow-Forward 规格持久化模型。已合并到 specs/00N-*/ 下的规格是不可变的历史记录，禁止修改、重命名或删除；任何变更都必须以新的顺序编号规格引入，并引用被变更的原规格。
```

之后每一轮的新 `spec.md`，都用 `## Related requirements` 一节显式回指上游需求<sup><a href="https://github.github.com/spec-kit/how-to/persisting-specs.html">[2]</a>、<a href="https://github.github.com/spec-kit/quickstart.html">[35]</a></sup>。

>原因：① 旧目录被屏蔽后 AI 读不到，显式引用是按需打通链路的入口；② 相对链接既能点击跳转，也方便 AI 顺链定位上游。

```markdown
## Related requirements

- [FR-001](../001-backup-retry/spec.md): 只有在单次重试也失败后才通知运维人员。
- 001-backup-retry NFR-001
```

**官方默认模板不含这一节**，不提前约定，AI 不会主动写；把骨架固化进 `constitution.md` 或 `spec-template.md`，才能每轮稳定产出<sup><a href="https://github.com/github/spec-kit/blob/main/templates/commands/constitution.md">[78]</a>、<a href="https://data-dynamics.io/en/blog/spec-kit-constitution">[79]</a></sup>：

```markdown
## Related requirements
<!-- 列出本规格扩展、依赖或替代的已合并 specs/00N-*/ 中的 FR/NFR -->
- [FR-00X](../00N-short-name/spec.md): [一句话摘要]
```

**触发途径：4 种，只有第 1 种算“自动”**

| 途径                                | 谁触发                    | 怎么做                                              | 会写出 `## Related requirements` 吗         |
| ----------------------------------- | ------------------------- | --------------------------------------------------- | ------------------------------------------- |
| **途径 1：规则文件写死**            | 自动（每轮加载）          | 写进 `constitution.md` 或 `CLAUDE.md` / `AGENTS.md` | 会，靠约定                                  |
| **途径 2：提示词明说**              | 人输提示词                | `/speckit-specify` 参数里让它自己扫 `specs/`        | 会，不保证                                  |
| **途径 3：Companion Forward specs** | Companion 的 Specify 节点 | 装 Companion + 用 Forward specs 模板                | 不会（写 `.spec-context.json` + Builds on） |
| **途径 4：flow-forward hook**       | `after_specify` 自动跑    | 只跑 `check` 校验                                   | 不会，只报断链                              |

**途径 1：规则文件写死（唯一接近自动）**

把约定写进 `.specify/memory/constitution.md`，`/speckit-specify` 第 5 步每轮都会加载它；也可以写进 Agent 每次自动读的 `CLAUDE.md` / `AGENTS.md`。之后不用每轮点名，AI 照做<sup><a href="https://github.com/github/spec-kit/blob/main/templates/commands/constitution.md">[78]</a>、<a href="https://data-dynamics.io/en/blog/spec-kit-constitution">[79]</a></sup>。

```text
每轮新建 spec 前，先扫描 specs/00N-*/ 的 spec.md；凡与本次需求存在依赖、扩展或替代关系的 FR/NFR，一律在新 spec.md 的 ## Related requirements 里用相对链接引用。
```

**途径 2：提示词明说（要人输出）**

不靠规则文件，就在 `/speckit-specify` 参数里让它自己找上游；不给目录，省事但可能漏找或多读<sup><a href="https://github.github.com/spec-kit/how-to/persisting-specs.html">[2]</a>、<a href="https://github.github.com/spec-kit/quickstart.html">[35]</a></sup>。

```text
/speckit.specify 新增备份失败告警升级机制：连续 3 次失败后升级至 PagerDuty。
请先扫描 specs/ 下的历史 spec，找出与“告警升级”相关的 FR/NFR，写进新 spec.md 的 ## Related requirements。
```

> 能直接点名旧目录（`specs/001-backup-retry/spec.md`）时更稳，AI 不用猜。

**途径 3：SpecKit Companion「Forward specs」模板（自动找，但格式不同）**

Companion 的 Specify 节点 “Find the spec this change follows”：自动找已完成的 spec，先问你再链接，读它的 decisions；结果写 `.spec-context.json` 的 `extends` / `supersedes` 和正文 “Builds on” 节，不是 `## Related requirements`<sup><a href="https://speckit-companion.dev/docs/steps/">[30]</a></sup>。

```text
/speckit.companion.specify 备份失败后升级到 PagerDuty（基于 001-backup-retry）
```

**途径 4：`flow-forward` 的 `after_specify` hook（只校验，不生成）**

扩展在 `after_specify`（还有 `after_tasks`）挂的可选 hook，spec 写完自动跑 `speckit.flow-forward.check`；只读扫 `## Related requirements`，报 `missing_spec` / `missing_requirement` 等断链，再让 Agent / 人修<sup><a href="https://github.com/solve-for-x-labs/spec-kit-flow-forward/blob/v0.1.0/extension.yml">[80]</a>、<a href="https://github.com/solve-for-x-labs/spec-kit-flow-forward/blob/main/commands/check.md">[81]</a></sup>。前提是途径 1 或 2 已让 AI 写出引用，它只兜底。

```text
/speckit.flow-forward.check
```

##### **③ 跑完第 1 轮 MVP（`specs/001-xxx/`）**

命令如下，详细使用见第6章

| 步骤  | 命令                 | 做什么                                     |
| ----- | -------------------- | ------------------------------------------ |
| **1** | `/speckit-specify`   | 只写“做什么、为什么、怎么验收”，别掺技术栈 |
| **2** | `/speckit-clarify`   | 补齐盲区                                   |
| **3** | `/speckit-plan`      | 定架构、数据模型和 `contracts/` 契约       |
| **4** | `/speckit-tasks`     | 拆出可并行的任务单                         |
| **5** | `/speckit-analyze`   | 查文档矛盾                                 |
| **6** | `/speckit-implement` | 写码                                       |
| **7** | `/speckit-converge`  | 抓漏补任务，直到报 `Converged`             |

##### **④ 合并 PR 并上锁隔离**

代码、测试与 `specs/001-xxx/` 同 PR 合并；合并后跑 `/speckit.flow-forward.lock`，把 `001` 的 Git tree hash 锁进 `.specify/flow-forward-locks.json`，再在忽略规则里把 `001` 挡出后续 AI 视野 <sup><a href="https://github.com/github/spec-kit/issues/5729">[3]</a>、<a href="https://forum.cursor.com/t/preventing-agent-from-using-certain-files-or-directories/171212">[10]</a></sup>。

> **同 PR 合并**：代码、测试和 `specs/001-xxx/` 一起进主干。
> **上锁**：给 `001` 拍个 Git 指纹，记进 `.specify/flow-forward-locks.json`。以后谁改旧目录，CI 里的 `verify-immutable` 会报错。
> **屏蔽**：配忽略规则，让后续 AI 读不到 `001`。

执行步骤：

| 步骤  | 做什么     | 怎么做                                                                                                                                                                                     |
| ----- | ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **1** | 回主干     | ① `git switch main && git pull`                                                                                                                                                            |
| **2** | 上锁       | ① 在 AI 聊天框跑 `/speckit.flow-forward.lock 001-xxx`<br>② 注意先装好 `flow-forward` 扩展；不是终端命令                                                                                    |
| **3** | 提交锁文件 | ① `git add .specify/flow-forward-locks.json && git commit -m "chore: lock specs/001-xxx"`                                                                                                  |
| **4** | 三层屏蔽   | 在Coding Agent中配置屏蔽，例如<br><br>① `.cursorignore` 屏蔽 `specs/*`、只放行当前目录；<br>② `permissions.deny` 加 `Read(specs/001-xxx/**)`；<br>③ “`CLAUDE.md` 写一句禁令。写法见 5.3 节 |

##### **⑤ 第 2 轮需求变了，直接前向开新目录**

绝不回头改 `001`！直接执行 `/speckit-specify` 开启 `specs/002-yyy/`（`.specify/feature.json` 会自动指过去）。在新 `spec.md` 里写清它扩展或替代了 `001` 的哪条 `FR-xxx`，走完相同流水线，交付后再锁 `002` 并更新现态 `contracts/`<sup><a href="https://github.github.com/spec-kit/quickstart.html">[35]</a>、<a href="https://github.github.com/spec-kit/upgrade.html">[37]</a>、<a href="https://github.com/github/spec-kit/issues/5729">[3]</a>、<a href="https://github.github.com/spec-kit/how-to/contract-driven-development.html">[7]</a></sup>。

### 3.3 棕地项目：五步接入

> 面向既有代码库的无痛接入。

传统工程师接手几十万行老项目，最容易犯的错：先把老系统全逆向写成 Spec。**⚠️ 千万别干！** 官方《Adopt Spec Kit in an Existing Project》说得很直白：老代码本身就是上下文，第一个功能别选“给全系统补文档”<sup><a href="https://github.github.com/spec-kit/how-to/existing-projects.html">[6]</a></sup>。

#### (1) 留好干净基线，再原地初始化

| 步骤 | 动作               | 具体做法 <sup><a href="https://github.github.com/spec-kit/how-to/existing-projects.html">[6]</a></sup> |
| ---- | ------------------ | ------------------------------------------------------------------------------------------------------ |
| ①    | **备好干净基线**   | 先 commit 或 stash 改动，再切一条专用接入分支                                                          |
| ②    | **原地初始化**     | 在根目录跑 `specify init --here --force --integration <key>`                                           |
| ③    | **审查 diff 范围** | 跑完看 `git diff`：只该多出 `.specify/` 和技能文件，业务代码一行别动                                   |

#### (2) 扫老代码，反推真实宪法

跑 `/speckit-constitution`，让 AI 通读目录、README、CI 配置和老测试。把**现在已生效的硬规矩**写进宪法<sup><a href="https://github.github.com/spec-kit/how-to/existing-projects.html">[6]</a>、<a href="https://github.com/mnriem/spec-kit-aspnet-brownfield-demo">[38]</a>、<a href="https://github.com/github/spec-kit/issues/1436">[39]</a>、<a href="https://github.com/github/spec-kit/discussions/331">[40]</a></sup>：

- 老 API 要向后兼容、复用现有服务分层、数据库迁移带回滚脚本、既有单测要跑通。
- 别为凑字数瞎编理想化规范。
- 超大 Monorepo 或多模块老库，可以装社区 `brownfield-bootstrap` 扩展扫架构，也可以先让 AI 写份代码库速览 `research.md`。

**官方指南示例**<sup><a href="https://github.github.com/spec-kit/how-to/existing-projects.html">[6]</a></sup>：

```text
/speckit-constitution 

保持公共 API 向后兼容；遵循现有服务分层；
每次数据库迁移必须附带回滚方案；运行仓库既有的单元测试与集成测试套件。
```

**真实棕地 demo 的提示词**<sup><a href="https://github.com/mnriem/spec-kit-aspnet-brownfield-demo">[38]</a></sup>：

```text
/speckit-constitution

这是一个既有棕地项目，请对代码库做全面、深入的分析，不要草草略过；
请多轮迭代深度分析，提炼或建立围绕代码质量、测试标准、用户体验一致性、性能要求的原则，并写明这些原则应如何指导技术决策与实现选择。
```

**代码库速览示例（存为 `docs/codebase-research.md`）**<sup><a href="https://github.com/github/spec-kit/discussions/331">[40]</a></sup>：

来自 spec-kit GitHub 讨论的建议：先用下面提示词生成代码库调研文档；写 spec 时引用它，把它当作整个代码库的“压缩视图”。

```text
分析整个代码库，记录架构、关键模块、数据流、集成点，以及任何既有模式或约定。
保存为 docs/codebase-research.md。
```

#### (3) 挑个边界清晰的中小增量当 `001`

跑 `/speckit-specify`，同时写死两件事：**要交付什么**，**哪些老行为绝对不能动（兼容边界）**。如果第一个活儿只是修线上小 Bug，别上全套 SDD。装官方 `bug` 扩展，跑 `/speckit-bug-assess/fix/test` 更省事。

**官方指南 `/speckit-specify` 示例**<sup><a href="https://github.github.com/spec-kit/how-to/existing-projects.html">[6]</a></sup>：

```text
/speckit-specify 给既有订单页加上 CSV 导出。保留当前筛选与权限行为；
只导出当前登录用户可见的行，并且不要改动现有 JSON API 响应。
```

**bug 扩展示例**<sup><a href="https://github.github.com/spec-kit/cheat-sheet.html">[28]</a></sup>：

先在终端装扩展：`specify extension add bug`。再到智能体聊天框跑下面三步，用同一个 `slug`：

```text
/speckit-bug-assess "<描述bug症状的提示词>" slug="<bug标识>"
/speckit-bug-fix slug="<bug标识>"
/speckit-bug-test slug="<bug标识>"
```

#### (4) 贴着老架构规划与收敛

`/speckit-plan` 阶段盯紧 AI：必须复用老框架、鉴权中间件和测试写法，严禁另起炉灶。真要做“保行为重构”（对外不变、只改内部），社区也推荐走 Flow-Forward：开新目录，把必须保兼容的接口和测试写进 Spec<sup><a href="https://github.github.com/spec-kit/how-to/existing-projects.html">[6]</a>、<a href="https://github.com/github/spec-kit/discussions/4640">[41]</a></sup>。

在 `/speckit-specify` 时，先声明保护对象<sup><a href="https://github.com/github/spec-kit/discussions/4640">[41]</a></sup>：

```text
把解析器重构为多个模块；保留公共 API、输入、输出、错误行为，以及现有测试。
```

生成 plan.md 后，再核对设计是否复用现有架构、依赖和测试约定<sup><a href="https://github.github.com/spec-kit/how-to/existing-projects.html">[6]</a></sup>。

#### (5) 合并时顺手做“知识提纯”

当轮 `specs/001-xxx/` 合并后也一样冻结上锁。这轮定下的新对外接口或长期架构权衡，顺手沉淀进 `contracts/`、服务目录或 `docs/adr/`。下一轮迭代就能看到干净的现态真相<sup><a href="https://github.com/github/spec-kit/discussions/5018">[4]</a>、<a href="https://github.github.com/spec-kit/how-to/contract-driven-development.html">[7]</a></sup>。

**契约沉淀示例（网站结账跨服务）**<sup><a href="https://github.github.com/spec-kit/how-to/contract-driven-development.html">[7]</a></sup>：

需求：商品可预留才能下单；重试不能创建重复订单或重复预留。

| 契约          | 所有者/提供方  | 消费者      | 可观察约定                                                           |
| ------------- | -------------- | ----------- | -------------------------------------------------------------------- |
| Orders API    | Orders 服务    | Website     | 接收带幂等键的下单请求，返回订单或约定失败；重试不得创建重复订单     |
| Inventory API | Inventory 服务 | Orders 服务 | 要么预留全部商品，要么报库存不足且不做部分预留；重试不得创建重复预留 |

目录布局（同步副本写法）：

```text
inventory-repo/
  .specify/
  contracts/inventory-api.yaml     # 权威 Inventory API 契约
  specs/001-reserve-inventory/

orders-repo/
  .specify/
  contracts/orders-api.yaml        # 权威 Orders API 契约
  contracts/inventory-api.yaml     # 只读副本，锁定 Inventory API 1.0.0
  contracts/README.md              # 源版本与同步流程
  specs/001-place-order/

website-repo/
  .specify/
  contracts/orders-api.yaml        # 只读副本，锁定 Orders API 1.0.0
  contracts/README.md              # 源版本与同步流程
  specs/001-checkout/
```

演进示例：Orders API 1.1.0 后来加了可选的 delivery note 字段。变更先在 `orders-repo` 提出并评审，确认兼容现有消费者后，website 再主动采用新版本<sup><a href="https://github.github.com/spec-kit/how-to/contract-driven-development.html">[7]</a></sup>。

## 4. 最佳实践与避坑

> 业内 6 条实践准则 + 8 个常见坑。

### 4.1 最佳实践

想把 Flow-Forward 用成提效引擎而不是“Markdown 坟场”，2026 年社区跑通了 6 条最硬核的实践准则：

#### (1) 宪法写 `MUST`，不写 `SHOULD`，篇幅压短

`/speckit-converge` 把违背宪法 `MUST` 条款定为最高严重度问题。写“尽量/应该”这种模棱两可的话，AI 基本会忽略。宪法每轮都要进上下文，控制在 1–2 页干货最省 token<sup><a href="https://sph.sh/en/posts/github-speckit-ai-specification-framework/">[42]</a>、<a href="https://m.youtube.com/@Techshipped.Studio-b7q/videos">[43]</a>、<a href="https://codemyspec.com/blog/github-spec-kit-guide">[44]</a></sup>。

正例：这份 `/speckit-constitution` 示例里，5 条 MUST 条条可核查<sup><a href="https://sph.sh/en/posts/github-speckit-ai-specification-framework/">[42]</a></sup>：

```text
/speckit-constitution 为这个认证服务定以下原则：
I. 测试先行：每个 server action MUST 先有集成测试，且该测试在实现前必须失败。
II. 边界校验：每个 server action MUST 先用 zod schema 校验输入，再访问数据库。
III. 按主体限流：每个限流 MUST 按客户端 IP 或账号 ID 建键，绝不能用常量。
IV. 明文密钥为零：密码 MUST 只存 bcrypt hash，refresh token MUST 只存 SHA-256 hash。
V. 类型化结果：server action MUST 返回 { ok: true } 或 { ok: false, code }，仅对意外错误抛异常。
```

反例：这种空话 AI 和评审都没法核查<sup><a href="https://sph.sh/en/posts/github-speckit-ai-specification-framework/">[42]</a>、<a href="https://codemyspec.com/blog/github-spec-kit-guide">[44]</a></sup>：

```text
安全优先于便利
写出干净的代码
```

#### (2) 强制血缘链接，上 CI 门禁

每个后续 `spec.md` 都写 `## Related requirements`，用标准相对链接指向上游特征的 `FR-xxx`。

```text
## Related requirements
[FR-001](../001-backup-retry/spec.md)
```

CI 里挂上 `spec-kit-flow-forward` 的 `check` 和 `verify-immutable`。断链、循环依赖、手痒偷改旧目录，直接拦截<sup><a href="https://github.com/github/spec-kit/issues/5729">[3]</a></sup>。

```bash
# `check` 用退出码 `0`/`1` 供 CI 拦截
python3 .specify/extensions/flow-forward/scripts/python/flow_forward.py check --format json
```

#### (3) “变更单”和“现态真相”分开管

| 文档类型     | 放哪里                                      | 记什么 <sup><a href="https://github.com/github/spec-kit/discussions/5018">[4]</a>、<a href="https://github.github.com/spec-kit/how-to/contract-driven-development.html">[7]</a></sup> |
| ------------ | ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **变更单**   | `specs/00N-*/`                              | 每次变更的上下文和审计轨迹                                                                                                                                                            |
| **现态真相** | `contracts/`（OpenAPI/Schema）、`docs/adr/` | 系统“当下长什么样”的接口和长期原则                                                                                                                                                    |

#### (4) 按需求大小分车道，拒绝一刀切

| 需求大小           | 怎么走 <sup><a href="https://felipefontoura.com/articles/github-spec-kit/">[26]</a>、<a href="https://github.github.com/spec-kit/cheat-sheet.html">[28]</a>、<a href="https://www.manorrock.com/blog/2026/07/02/spec_kit_process.html">[36]</a></sup> |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 跨模块大特性       | 走完整 9 步                                                                                                                                                                                                                                           |
| 需求清晰的中等特性 | 走 5 步短路径（`specify → plan → tasks → implement → converge`），或装 `lean` preset 砍掉冗余文档                                                                                                                                                     |
| 小修小补           | 直接上 `bug` 扩展或普通对话                                                                                                                                                                                                                           |

#### (5) 把 `/speckit-implement` 切成小批次 <sup><a href="https://github.github.com/spec-kit/how-to/complex-features.html">[45]</a></sup>

大特性一口气跑完，必触发上下文压缩，AI 忘事、胡写。

用自然语言控步长，比如： 

```text
/speckit-implement only execute tasks T001-T010, then stop。
```

或让支持子 Agent 的 Coding Agent 并行处理带 `[P]` 标记的任务。已完成项自动打 `[X]`，下一轮无缝续跑 <sup><a href="https://github.github.com/spec-kit/how-to/complex-features.html">[45]</a></sup> ：

```text
/speckit.implement delegate each parallel [P] task to a sub-agent

/speckit.implement execute only the Core phase, delegate [P] tasks to sub-agents
```

#### (6) 验收标准写成“能跑的测试”，同 PR 一起审

Spec 里的验收条件一律写成 EARS 或 `Given/When/Then`，直接落成自动化测试。人审重点看意图和代码 Diff 是否对齐。代码、测试和当轮 Spec 必须在同一 PR 提交<sup><a href="https://codemyspec.com/blog/spec-driven-development">[27]</a>、<a href="https://codalio.com/blog/spec-driven-development-in-the-age/">[33]</a>、<a href="https://raw.githubusercontent.com/github/spec-kit/main/templates/spec-template.md">[46]</a>、<a href="https://www.dainemawer.com/spec-driven-development">[47]</a>、<a href="https://diffox.ai/blog/spec-driven-development">[48]</a></sup>。

**EARS 写法**（Easy Approach to Requirements Syntax：简易需求语法） <sup><a href="https://codemyspec.com/blog/spec-driven-development">[27]</a></sup>

```text
当用户提交注册表单，且所用邮箱已经注册过，
系统必须显示“该邮箱已存在账户”，
且不得创建第二个账号。
```

**Given/When/Then 写法**：这种写法可以接上针对真实代码的测试，行为不对就红灯 <sup><a href="https://codemyspec.com/blog/spec-driven-development">[27]</a></sup>

```gherkin
场景：用已注册的邮箱注册
  假设 已存在 "sam@example.com" 的账号
  当 访客用 "sam@example.com" 注册
  那么 看到“该邮箱已存在账户”
  并且 仍然只有一个 "sam@example.com" 账号
```

Spec Kit 官方模板采用 Given/When/Then<sup><a href="https://raw.githubusercontent.com/github/spec-kit/main/templates/spec-template.md">[46]</a></sup>；Kiro 的 `requirements.md` 用 EARS <sup><a href="https://codalio.com/blog/spec-driven-development-in-the-age/">[33]</a>、<a href="https://diffox.ai/blog/spec-driven-development">[48]</a></sup> 。

### 4.2 常见坑与解法

#### (1) 避坑汇总

下面这张表整理了 2026 年开发者用 Flow-Forward 踩得最痛的 8 个坑，以及业内已验证的解法：

| 常见坑点                   | 真实翻车表现                                                                                                                                                                                                                                                                                       | 业内成熟解法                                                                                                                                                                                                                                                                                                                                                                                             |
| -------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **旧 Spec 污染 AI 上下文** | ① AI 翻出 `001` 过期的 `409` 规则当现行标准；<br>② SpecPath 实测投喂历史修订版会让 35/100 原本做对的案例翻车<br><br>参考：<sup><a href="https://specroot.io/notes/spec-first-spec-anchored-spec-as-source/">[5]</a>、<a href="https://www.youtube.com/shorts/JabWurhSCQk">[19]</a></sup>           | ① 已交付目录归档，或配 `.cursorignore` / `permissions.deny` 屏蔽；<br>② 只在 `CLAUDE.md` 放行当前目录<br><br>参考：<sup><a href="https://specroot.io/notes/spec-first-spec-anchored-spec-as-source/">[5]</a>、<a href="https://forum.cursor.com/t/preventing-agent-from-using-certain-files-or-directories/171212">[10]</a>、<a href="https://code.claude.com/docs/en/settings-reference">[49]</a></sup> |
| **需求碎片化与隐性覆盖**   | ① 单个 17 目录仓库里曾测出 20 次无声明的隐性覆盖；<br>② 没人知道哪条算数<br><br>参考：<sup><a href="https://specroot.io/notes/spec-first-spec-anchored-spec-as-source/">[5]</a></sup>                                                                                                              | ① 强推 `## Related requirements` 显式写 `[SUPERSEDES]`/`[EXTENDS]`；<br>② 配 `flow-forward.check` 校验<br><br>参考：<sup><a href="https://github.com/github/spec-kit/issues/5729">[3]</a>、<a href="https://speckit-companion.dev/docs/steps/">[30]</a></sup>                                                                                                                                            |
| **团队成员手痒改旧目录**   | ① 有人图省事直接改旧 `spec.md`，破坏不可变审计链<br><br>参考：<sup><a href="https://github.github.com/spec-kit/how-to/persisting-specs.html">[2]</a>、<a href="https://github.com/github/spec-kit/issues/5729">[3]</a></sup>                                                                       | ① 合并后跑 `/speckit.flow-forward.lock` 记下 Git tree hash；<br>② CI 跑 `verify-immutable` 抓篡改<br><br>参考：<sup><a href="https://github.com/github/spec-kit/issues/5729">[3]</a></sup>                                                                                                                                                                                                               |
| **Markdown 膨胀审到吐**    | ① 早期测评（Colin Eberhardt，2025 年 11 月）曾出现约 1,000 行代码配 4,839 行 Markdown；<br>② 审文档耗时 5.5 小时<br><br>参考：<sup><a href="https://diffox.ai/blog/spec-driven-development">[48]</a>、<a href="https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html">[50]</a></sup> | ① 启用 `lean` preset；<br>② Spec 严控篇幅，只留可测行为、明确 Out-of-Scope 和验收条件<br><br>参考：<sup><a href="https://felipefontoura.com/articles/github-spec-kit/">[26]</a>、<a href="https://www.dainemawer.com/spec-driven-development">[47]</a></sup>                                                                                                                                             |
| **AI 偷懒“规范凑合”**      | ① Agent 看懂了要求却擅自选偷懒方案（Purdue 2026 研究）或提前宣称“已完成”<br><br>参考：<sup><a href="https://arxiv.org/html/2611.16289">[23]</a>、<a href="https://felipefontoura.com/articles/github-spec-kit/">[26]</a></sup>                                                                     | ① 写码前让 Agent 列出偏离点自查（SatisFix 思路）；<br>② 写完必跑 `/speckit-converge` 补任务 + 真跑测试<br><br>参考：<sup><a href="https://arxiv.org/html/2611.16289">[23]</a>、<a href="https://felipefontoura.com/articles/github-spec-kit/">[26]</a></sup>                                                                                                                                             |
| **切分支后活跃目录错位**   | ① v1.0 起核心不跟 Git 分支走，切分支后继续写进上一个特性的目录<br><br>参考：<sup><a href="https://felipefontoura.com/articles/github-spec-kit/">[26]</a>、<a href="https://github.github.com/spec-kit/cheat-sheet.html">[28]</a></sup>                                                             | ① 习惯查 `.specify/feature.json`；<br>② 多特性并行时配 `SPECIFY_FEATURE_DIRECTORY` 与 `SPECIFY_FEATURE_NO_PERSIST=1`<br><br>参考：<sup><a href="https://github.github.com/spec-kit/cheat-sheet.html">[28]</a>、<a href="https://github.github.com/spec-kit/env-vars.html">[51]</a></sup>                                                                                                                 |
| **棕地 AI 瞎画“完整地图”** | ① AI 扫完目录自信说“全懂了”，实则漏掉隐蔽旧模块和遗留配置<br><br>参考：<sup><a href="https://jensfehrmann.de/en/blog/agentic-coding-starter-kit-brownfield-proof/">[52]</a></sup>                                                                                                                  | ① 不信口头保证；<br>② 增量开发只验局部边界，全局盘点靠确定性脚本统计覆盖率<br><br>参考：<sup><a href="https://github.github.com/spec-kit/how-to/existing-projects.html">[6]</a>、<a href="https://jensfehrmann.de/en/blog/agentic-coding-starter-kit-brownfield-proof/">[52]</a></sup>                                                                                                                   |
| **升级 CLI 后技能没生效**  | ① 升级了 `specify-cli`，但磁盘里的 `SKILL.md` 还是老模板<br><br>参考：<sup><a href="https://sph.sh/en/posts/github-speckit-ai-specification-framework/">[42]</a></sup>                                                                                                                             | ① 查 `SKILL.md` 头部 `metadata.version`；<br>② 执行 `specify integration upgrade <agent>` 刷新<br><br>参考：<sup><a href="https://sph.sh/en/posts/github-speckit-ai-specification-framework/">[42]</a></sup>                                                                                                                                                                                             |

#### (2) 问题1：旧 Spec 污染 AI 上下文

旧目录不屏蔽，AI 会把过期规则当现行标准，还会被历史修订版带偏<sup><a href="https://specroot.io/notes/spec-first-spec-anchored-spec-as-source/">[5]</a></sup>。

> SpecPath 实测：只看最终 spec 能做对的 100 个案例，换成带历史修订的版本后，35 个翻车<sup><a href="https://specroot.io/notes/spec-first-spec-anchored-spec-as-source/">[5]</a></sup>。

解法：归档已交付目录，或配 `.cursorignore` / `permissions.deny` 屏蔽；只在 `CLAUDE.md` 放行当前目录<sup><a href="https://specroot.io/notes/spec-first-spec-anchored-spec-as-source/">[5]</a>、<a href="https://forum.cursor.com/t/preventing-agent-from-using-certain-files-or-directories/171212">[10]</a>、<a href="https://code.claude.com/docs/en/settings-reference">[49]</a></sup>。

**真实吐槽**<sup><a href="https://specroot.io/notes/spec-first-spec-anchored-spec-as-source/">[5]</a></sup>：

```text
“Claude 会把旧东西翻出来，并当成正典。”
```

**`.cursorignore` 示例**<sup><a href="https://forum.cursor.com/t/preventing-agent-from-using-certain-files-or-directories/171212">[10]</a></sup>：

```text
legacy/
docs/old-designs/
src/experiments/**
*.snap
```

**`permissions.deny` 示例**<sup><a href="https://code.claude.com/docs/en/settings-reference">[49]</a></sup>（原文用例是禁读密钥文件，同样语法可换成 spec 路径）：

```json
{
  "permissions": {
    "deny": [
      "Read(./.env)",
      "Read(./.env.*)",
      "Read(./secrets/**)",
      "Read(./config/credentials.json)",
      "Bash(curl *)"
    ]
  }
}
```

#### (3) 问题2：需求碎片化与隐性覆盖

重复和隐性覆盖会在多目录演进里越积越多；用 `## Related requirements` 显式声明 `[SUPERSEDES]`/`[EXTENDS]`，再配 `flow-forward.check` 校验<sup><a href="https://github.com/github/spec-kit/issues/5729">[3]</a>、<a href="https://speckit-companion.dev/docs/steps/">[30]</a></sup>。

**社区实测**<sup><a href="https://specroot.io/notes/spec-first-spec-anchored-spec-as-source/">[5]</a></sup>：

```text
70 条用户故事按原样保留 45 条。10 条被后续特性重写，14 条是同一个故事又写了一遍，1 条被删掉。
```

```text
有 20 次，后来的需求看起来替代了先前的需求，但没有任何 spec 说明这一点。
```

**`flow-forward.check` 示例**<sup><a href="https://github.com/github/spec-kit/issues/5729">[3]</a></sup>：

```bash
# 检查跨特性链接以及已锁特性目录的不可变性
/speckit.flow-forward.check

# 直接用作 CI 门禁
python3 .specify/extensions/flow-forward/scripts/python/flow_forward.py check --format json
```

#### (4) 问题3：团队成员手痒改旧目录

合并后目录冻结不可变，别手改旧 `spec.md`<sup><a href="https://github.github.com/spec-kit/how-to/persisting-specs.html">[2]</a></sup>。

解法：合并后上锁记下 Git tree hash，再由 CI 的 `verify-immutable` 抓篡改<sup><a href="https://github.com/github/spec-kit/issues/5729">[3]</a></sup>。**上锁示例**<sup><a href="https://github.com/github/spec-kit/issues/5729">[3]</a></sup>：

```bash
# 记录已交付特性目录的 Git tree hashes
/speckit.flow-forward.lock 001-backup-retry
```

锁会写入 `.specify/flow-forward-locks.json`。

`verify-immutable` 在引用资料 [3] 里只有功能说明，没有示例命令或 CI 配置。

#### (5) 问题4：Markdown 膨胀审到吐

##### ① 文档膨胀问题

早期测评里，Spec 的 Markdown 篇幅和审阅耗时远超代码<sup><a href="https://diffox.ai/blog/spec-driven-development">[48]</a>、<a href="https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html">[50]</a></sup>。

解法：装 `lean` preset，或把 Spec 压短到可测行为、明确 Out-of-Scope 和验收条件<sup><a href="https://felipefontoura.com/articles/github-spec-kit/">[26]</a>、<a href="https://www.dainemawer.com/spec-driven-development">[47]</a></sup>。

**测评示例**<sup><a href="https://diffox.ai/blog/spec-driven-development">[48]</a></sup>：

```text
他分两步建这个功能：先是管理电路的页面，然后是 GPS。第一步产出 2,577 行 Markdown 和 689 行代码，阅读并审阅它们花了 3.5 小时；第二步是 2,262 行 Markdown 和约 300 行代码，花了约 2 小时。不用 spec、按他平常的方式建同一个功能时，他总共花了 24 分钟：15 分钟代码审查加 9 分钟测试。
```

##### ② Lean 的使用

**Preset `lean`  示例**<sup><a href="https://felipefontoura.com/articles/github-spec-kit/">[26]</a></sup>：

安装 lean

```bash
specify preset add lean
```

它会替换核心 5 个命令 <sup><a href="https://github.com/github/spec-kit/tree/main/presets/lean">[82]</a></sup>：

```text
# 以 Claude Code 写法为例，装好 lean 后照常走原流程
/speckit-constitution 本项目用 Python + pytest，单文件模块，先测后写
/speckit-specify 给书签接口增加标签合并功能
/speckit-plan
/speckit-tasks
/speckit-implement
```

这组被替换的命令：

| 要点                   | 说明                                                                                                                                                                                           |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **每阶段只产一个文件** | ① 只产 4 个文件：`constitution.md`、`spec.md`、`plan.md`、`tasks.md`；<br>② `implement` 直接改代码                                                                                             |
| **不再产出附加文件**   | ① 默认模板里的 `research.md`、`data-model.md`、`quickstart.md`、`contracts/` 等一律不生成<br><br>参考：<sup><a href="https://github.com/github/spec-kit/tree/main/presets/lean">[82]</a></sup> |
| **确认命中 lean 层**   | ① 用 `specify preset resolve speckit.specify` 确认当前命中 lean 层<br><br>参考：<sup><a href="https://github.github.com/spec-kit/presets/overview.html">[83]</a></sup>                         |

##### ③ Lean 的效果与代价（社区实测）

> 声明：评测为1个模型 + 3个绿地PRD，仅评估项目量化指标。为测棕地项目、未测弱模型、未校准评审和评估文档价值<sup><a href="https://github.com/57blocks/agentic_evaluator/blob/main/datasets/tasks/speckit-bench/README.md">[87]</a></sup>

| 要点             | 概括                                                                                                                                             | 数据                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **提示词账单**   | ① 内置提示词 和 模版砍到 1/21.8<br>② 为用户的长提示词空出上下文，行为更真实<br>③ 注意 clarify/checklist/analyze/converge 这4个命令仍然是完整开销 | 按 GPT-5 tokenizer：<br><br>① 默认提示词/模板要 **18,799 tokens**<br>② Lean  **863 tokens**，约 **1/21.8**（少 95%）<br><br>参考：<sup><a href="https://medium.com/@chewloongnian/github-spec-kit-ships-an-18-799-token-workflow-one-preset-collapses-it-to-863-b38211e85f44">[84]</a>、<a href="https://www.fuller-smith.co.uk/news/20260913githubspeckitspresetscollapseanagenticworkflowto863tokens/">[85]</a></sup>                                                                                                                       |
| **真实构建效果** | ① 验收通过率跟上<br>② 评审更偏爱 Lean 写的代码结构                                                                                               | 2026-12-18 Discussion #2355，27 次构建对照（spec-kit 1.4.9、Sonnet 5.5、3 份 PRD × 3 次 × core/lean/不用）<br><br>隐藏验收测试通过数：<br>① core 724/735<br>② lean 727/735<br>③ 不用 speckit 728/735<br><br>代码评审“更愿意维护哪份”胜率：<br>① core 50–58%<br>② lean 67–75%<br>③ 不用speckit 25%；<br><br>文档评审互有胜负<br><br>参考：<sup><a href="https://github.com/github/spec-kit/discussions/2355">[86]</a>、<a href="https://github.com/57blocks/agentic_evaluator/blob/main/datasets/tasks/speckit-bench/README.md">[87]</a></sup> |
| **实际省钱幅度** | ① 成本大头在 `implement`<br>② 端到端只省 20%<br><br>                                                                                             | 9 次构建总花费：<br><br>① core $45.26<br>② lean $36.24<br>③ 不用 speckit 最便宜：$20.79 <br><br>参考：<sup><a href="https://github.com/57blocks/agentic_evaluator/blob/main/datasets/tasks/speckit-bench/README.md">[87]</a></sup>                                                                                                                                                                                                                                                                                                            |
| **丢掉的东西**   | ① 不建 git 分支、不做模板解析/校验、不多产物生成；<br>② 扩展 hook 会静默失效；<br>③ 如果自定义了模版，需要手动同步                               | ① 命令写明“no hooks, no scripts, no git branching, no templates”：<br>② `before_*`/`after_*` 扩展 hook 全部静默失效（git、agent-context 等受影响；2026-11 讨论里维护者已回复愿意接提案）；<br>③ 5 个 Lean 提示词是独立副本，核心模板修了要手动同步<br><br>参考：<sup><a href="https://github.com/github/spec-kit/pull/2161">[88]</a>、<a href="https://github.com/github/spec-kit/discussions/5527">[89]</a>、<a href="https://github.com/github/spec-kit/issues/4383">[90]</a></sup>                                                         |

##### ④ 适用场合

| 要点              | 说明                                                                                                                                                                                                                                                                                     |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 适合优先考虑 lean | ① 中小需求、嫌文档重、不靠 hook 扩展、仍会人工审 spec 和测试、强模型。<br><br>参考：<sup><a href="https://www.quevin.ai/blog/2026-11-14-standardize-the-gate-not-the-framework">[91]</a>、<a href="https://github.com/github/spec-kit/blob/main/newsletters/2026-June.md">[92]</a></sup> |
| 适合用核心模板    | ① 需求模糊/大工程（要完整 clarify、checklist、analyze 质检）；<br>② 依赖 git/agent-context 等 hook 扩展；<br>③ 弱模型或高风险项目；<br>                                                                                                                                                  |

#### (6) 问题5：AI 偷懒“规范凑合”

Agent 可能看懂了要求却选偷懒方案，或提前宣称“已完成”<sup><a href="https://arxiv.org/html/2611.16289">[23]</a>、<a href="https://felipefontoura.com/articles/github-spec-kit/">[26]</a></sup>。

写码前让 Agent 列出偏离点自查（SatisFix 思路），写完必跑 `/speckit-converge` 补任务并真跑测试<sup><a href="https://arxiv.org/html/2611.16289">[23]</a>、<a href="https://felipefontoura.com/articles/github-spec-kit/">[26]</a></sup>。

#### (7) 问题6：切分支后活跃目录错位

v1.0 起核心不跟 Git 分支走，切分支后还会继续写进上一个特性的目录<sup><a href="https://felipefontoura.com/articles/github-spec-kit/">[26]</a>、<a href="https://github.github.com/spec-kit/cheat-sheet.html">[28]</a></sup>。

**解法 1：查 `.specify/feature.json`**（默认机制）

该文件记录当前活跃特性，仅切换 Git 分支不会改变它<sup><a href="https://github.github.com/spec-kit/cheat-sheet.html">[28]</a></sup>。

**解法 2：`SPECIFY_FEATURE_DIRECTORY`**（临时覆盖）

不想改 `feature.json`，或要临时指定另一个特性目录。 把环境变量设为目标特性目录路径，覆盖功能助手使用的活跃特性目录，而不用 `.specify/feature.json`<sup><a href="https://github.github.com/spec-kit/env-vars.html">[51]</a></sup>。

**解法 3：`SPECIFY_FEATURE_NO_PERSIST=1`**（多智能体并行）

多个独立智能体同处一个检出目录、各自选择不同特性目录时，防止互相写坏 `feature.json`。
设为 `1` 或 `true`，阻止写入 `.specify/feature.json`<sup><a href="https://github.github.com/spec-kit/env-vars.html">[51]</a></sup>，然后用各自独立的 `SPECIFY_FEATURE_DIRECTORY`。

#### (8) 问题7：棕地 AI 瞎画“完整地图”

##### ① 棕地地图错误问题

AI 扫完目录自信说“全懂了”，实则漏掉隐蔽旧模块和遗留配置<sup><a href="https://jensfehrmann.de/en/blog/agentic-coding-starter-kit-brownfield-proof/">[52]</a></sup>。 别信口头保证；增量开发只验局部边界，全局盘点靠确定性脚本统计覆盖率<sup><a href="https://github.github.com/spec-kit/how-to/existing-projects.html">[6]</a>、<a href="https://jensfehrmann.de/en/blog/agentic-coding-starter-kit-brownfield-proof/">[52]</a></sup>，典型画面：

```text
agent 读目录名，抽样几个核心文件，然后产出一份看似合理的功能清单。
它看起来很整齐。它有标题、状态字段，可能还有一张架构图。
这些都不能证明没有漏掉一个关键模块。
```

##### ② 解决方法

CSK （[JF Agentic Coding Starter Kit](https://github.com/jnsfhrmnn/jf-agentic-coding-starter-kit)）工作流套件支持棕地地图绘制<sup><a href="https://jensfehrmann.de/en/blog/agentic-coding-starter-kit-brownfield-proof/">[52]</a>、<a href="https://github.com/jensfehrmann/jf-agentic-coding-starter-kit">[93]</a></sup>，但看下来总体感受是过于复杂，需要以棕地项目为主题专门调研。

<!--
CSK （[JF Agentic Coding Starter Kit](https://github.com/jnsfhrmnn/jf-agentic-coding-starter-kit)）工作流套件支持棕地地图绘制

> 它本是一个支持绿地 / 棕地项目开发工作流 （需求 → 特性 → 架构 → 实现 → QA → 发布）的完整套件
> 在 claude 和 codex 上以 skill 的方式提供支持，这里借助它提供的盘点功能

方法如下 <sup><a href="https://jensfehrmann.de/en/blog/agentic-coding-starter-kit-brownfield-proof/">[52]</a></sup>：先执行 `/csk-start`命令进行仓库盘点，然后根据情况选择接下来的命令

| 选项     | 选完做什么                                               |
| -------- | -------------------------------------------------------- |
| 绿地项目 | 接着跑 `1-csk-init`，通过采访你生成产品契约、Feature地图 |
| 棕地项目 | 接着跑 `csk-adopt-plan-scaffold`，完成仓库盘点           |

> 一旦执行 `1-csk-init` 或 `csk-adopt-plan-scaffold` ，就会更新  `.csk/project-state.json` 中的项目状态，进而改变后续执行 `/csk-start` 的行为

对于棕地项目，选择 `csk-adopt-plan-scaffold`，它会<sup><a href="https://jensfehrmann.de/en/blog/agentic-coding-starter-kit-brownfield-proof/">[52]</a></sup><sup><a href="https://github.com/jensfehrmann/jf-agentic-coding-starter-kit">[93]</a></sup>：

- 把代码、测试、配置当证据读，不按文件名猜
- 反向推出特性清单：每个源文件要么归到某个特性，要么写明「不算特性」的理由
- 保留现有语言、框架和架构当约束，不重写代码
- 用脚本验覆盖率：源文件要么归到 Feature，要么写明「不算特性」的理由；有遗漏就阻塞，`adoption_status` 记 `blocked` 并写 `reason`，待办记进 `tasks/INDEX.md` （归不到某个 feature 的文件）

**`adoption_status` 为 `blocked` 时**，需要 <sup><a href="https://github.com/jensfehrmann/jf-agentic-coding-starter-kit">[93]</a></sup>：

1. 跑 `/csk-start` 看报出待办，录入这些待办是属于某个 Feature ？ 还是不属于具体的 Feature。
2. 重新校验：跑 `/csk-adopt-plan-scaffold` 重查链接、ID、依赖和证据；再跑 `state adoption-complete --coverage-report .csk/adoption-coverage.json` 验覆盖率（每个源文件恰好一个归属，`PROJ-*` 必须在 `features/INDEX.md` 里存在），全过才把状态改成 `complete` 并写入 `scaffold_evidence`
3. 关任务：用 `/csk-start --close TASK-NNN --evidence "commit:<sha>"` 关掉 `tasks/INDEX.md` 里那条 blocked 任务；证据要本地可查（`test:` / `url:` 还要加 `--evidence-record <路径>`），给不出就保持 `blocked`

上述流程相关的文件包括 <sup><a href="https://github.com/jensfehrmann/jf-agentic-coding-starter-kit">[93]</a></sup>：

```text
features/INDEX.md             临时特性索引：PROJ-* 行、证据链接；标出缺失目标、无人负责、没测流程、架构缺口
.csk/adoption-coverage.json   覆盖率报告：每个源文件一条记录；补漏时改 feature_ids 或 non_feature_reason
.csk/project-state.json       项目状态：blocked 写 reason + blocked_at，complete 写 scaffold_evidence
tasks/INDEX.md                任务索引：阻塞时记一条 blocked 任务，凭证据 --close 后删除
.csk/evidence/TASK-NNN-*.md   证据文件：test: / url: 证据用 --evidence-record 指向它（可选）
```

> 特性索引路径可由仓库根的 `csk.config.json` 改写；默认是 `features/INDEX.md`。
-->

#### (9) 问题8：升级 CLI 后 Skill 没生效

升级 `specify-cli` 后，磁盘里的 `SKILL.md` 还是老模板<sup><a href="https://sph.sh/en/posts/github-speckit-ai-specification-framework/">[42]</a></sup>。查 `SKILL.md` 头部 `metadata.version`；用 `specify integration upgrade <agent>` 刷新<sup><a href="https://sph.sh/en/posts/github-speckit-ai-specification-framework/">[42]</a></sup>。

**原文说明**<sup><a href="https://sph.sh/en/posts/github-speckit-ai-specification-framework/">[42]</a></sup>：

```text
较新的 CLI 不会刷新磁盘上已有的技能。从 v1.4.2 起，每个生成的 SKILL.md 都在其 frontmatter 中记录写入它的 SpecKit 版本，即 metadata.version，因此低于已安装 CLI 的版本意味着技能已过期。specify integration upgrade claude 会重新生成它们。
```

**示例命令**<sup><a href="https://sph.sh/en/posts/github-speckit-ai-specification-framework/">[42]</a></sup>：

```bash
specify integration upgrade claude
```

## 5. 破解两大痛点

> 痛点一为憋庞大的全局设计稿，痛点二为历史 Spec 文件堆积。

传统工程师学 SDD，最怕两件事：开工前要憋几百页的全局总设计稿；做到第 15 轮时，仓库里躺着 14 个旧 `specs/` 目录。AI 每次干活都要通读陈年旧账，token 烧穿还老写错。

这两个痛点是一体两面。治理型 Flow-Forward 的核心解法是把项目上下文严格划成 **三个隔离区**：

- 用薄薄的“现态锚点”顶替庞大的全局设计稿
- 再把历史 Spec 堆关进“人类专属档案馆”。

### 5.1 三分区模型

> 项目上下文三分区——历史归档区、薄现态锚点区、当轮执行区。

| 上下文分区       | 放什么文件                                                                                                                                                                                                                                                                                                                                                                                                                                                      | 谁来读 / AI 能不能读                                                                                                                                                                                                                                                                                                                                    | 何时更新                                                                                                                                                                                                                   |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **历史归档区**   | 已交付的 `specs/001-*`、`specs/002-*`（或移入 `specs/archive/`）<br><br>参考：<sup><a href="https://github.github.com/spec-kit/how-to/persisting-specs.html">[2]</a>、<a href="https://specroot.io/notes/spec-first-spec-anchored-spec-as-source/">[5]</a></sup>                                                                                                                                                                                                | ① **仅人类审计 + CI 锁校验**；<br>② 通过忽略规则和禁读策略把 AI 挡在外面<br><br>参考：<sup><a href="https://github.com/github/spec-kit/issues/5729">[3]</a>、<a href="https://forum.cursor.com/t/preventing-agent-from-using-certain-files-or-directories/171212">[10]</a>、<a href="https://code.claude.com/docs/en/settings-reference">[49]</a></sup> | 合并上锁后**永不修改**<br><br>参考：<sup><a href="https://github.github.com/spec-kit/how-to/persisting-specs.html">[2]</a>、<a href="https://github.com/github/spec-kit/issues/5729">[3]</a></sup>                         |
| **薄现态锚点区** | `.specify/memory/constitution.md`、`ROADMAP.md`、`contracts/`、`docs/adr/`、**现行代码与回归测试**<br><br>参考：<sup><a href="https://github.com/github/spec-kit/discussions/5018">[4]</a>、<a href="https://github.github.com/spec-kit/how-to/existing-projects.html">[6]</a>、<a href="https://github.github.com/spec-kit/how-to/contract-driven-development.html">[7]</a>、<a href="https://spec-kit.atomgit.com/en/how-to/spec-of-specs.html">[8]</a></sup> | ① **人类 + AI 按需读取**；<br>② 高信噪比，代表系统当下真实状态<br><br>参考：<sup><a href="https://www.anthropic.com/research/effective-context-engineering-for-ai-agents">[9]</a>、<a href="https://dev.to/techstuff/effective-context-engineering-for-ai-agents-4n6b">[53]</a></sup>                                                                   | 每轮合并 PR 时顺手提纯更新<br><br>参考：<sup><a href="https://github.com/github/spec-kit/discussions/5018">[4]</a>、<a href="https://github.github.com/spec-kit/how-to/contract-driven-development.html">[7]</a></sup>     |
| **当轮执行区**   | `.specify/feature.json` 指向的唯一活跃目录 `specs/00N-当前迭代/`（`spec.md`、`plan.md`、`tasks.md`）<br><br>参考：<sup><a href="https://github.github.com/spec-kit/cheat-sheet.html">[28]</a>、<a href="https://github.github.com/spec-kit/quickstart.html">[35]</a></sup>                                                                                                                                                                                      | ① **AI 本轮核心输入**；<br>② 只结合当轮设计稿与现态锚点完成开发与收敛<br><br>参考：<sup><a href="https://felipefontoura.com/articles/github-spec-kit/">[26]</a>、<a href="https://github.github.com/spec-kit/how-to/evolving-specs.html">[31]</a></sup>                                                                                                 | ① 仅本轮开发期活跃；<br>② 交付即上锁归入历史区<br><br>参考：<sup><a href="https://github.github.com/spec-kit/how-to/persisting-specs.html">[2]</a>、<a href="https://github.com/github/spec-kit/issues/5729">[3]</a></sup> |

![上下文三分区模型与 Coding Agent 读取边界|800](imgs/ai-survey-261231-speckit-flow-forward-model/context-zones.svg)
<!--
图片内容说明
路径:imgs/ai-survey-21-speckit-flow-forward-model/context-zones.svg
用途:把第 5.1 节表格中的上下文三分区与 Coding Agent 的读取边界画成一张关系图,配合下方读图要点说明隔离与沉淀机制
内容:顶部蓝色 Entry 条为 Coding Agent;三张分区卡为历史归档区(specs/001-* / specs/002-* 或 specs/archive/)、薄现态锚点区(constitution.md / ROADMAP.md / contracts/ / docs/adr/ / 现行代码与回归测试)、当轮执行区(feature.json 指向的 specs/00N-当前迭代/);紫色虚线"三层屏蔽挡在门外"指向历史归档区,两条蓝色实线分别为"按需读取,高信噪比"与"本轮核心输入",两条青色线表示"交付上锁,冻结归档"与"每轮合并时提纯沉淀"的沉淀与归档回流
-->

> 读图要点：AI 的读取面被严格收窄 —— 历史归档区靠“归档目录 + 工具忽略/禁读配置 + 明文禁令”三层屏蔽挡在门外，只留给人类审计和 CI 锁校验；当轮执行区是 `.specify/feature.json` 指向的唯一活跃目录，是本轮核心输入；薄现态锚点区人类和 AI 都按需读取，代表系统当下真实状态。

### 5.2 问题一：脱离全局设计稿

> 只用当轮设计稿生成 Spec、摆脱庞大全局设计稿——完全可行。

**完全可以，而且这正是 2026 年 AI Coding 的标准解法。**

#### (1) 避免庞大全局设计稿

为什么“庞大全局设计稿”放进 AI 上下文，反而成了累赘？

答案来自 Anthropic 的《Effective Context Engineering for AI Agents》和行业对 **Context Rot（上下文腐烂）** 的讨论：大模型注意力有限。未来迭代的无关细节塞得越多，检索精度掉得越快。AI 还会自作主张，把下个月的功能提前写进本轮代码<sup><a href="https://www.anthropic.com/research/effective-context-engineering-for-ai-agents">[9]</a>、<a href="https://dev.to/techstuff/effective-context-engineering-for-ai-agents-4n6b">[53]</a>、<a href="https://www.youtube.com/watch?v=TUjQuC4ugak">[54]</a></sup>。

#### (2) Spec of Specs 

Spec Kit 官方 **Spec of Specs** 指南的解法很干脆：**全局路线图故意保持“浅层”（Deliberately Shallow），绝不提前做全局详细设计**。具体分 4 步<sup><a href="https://spec-kit.atomgit.com/en/how-to/spec-of-specs.html">[8]</a></sup>：

##### ① 用极薄的 `ROADMAP.md` 取代胖全局设计稿

Epic（项目周期）开工前，先做一次 **roadmap pass**：用一张表格，把所有 Feature（子功能）迭代列出来。官方把它定位成轻量规划对话：不给每个 Feature 写完整 Spec，一张表就够<sup><a href="https://spec-kit.atomgit.com/en/how-to/spec-of-specs.html">[8]</a></sup>。

```markdown
# Roadmap: 书签与知识库演进

Status legend: planned · in-progress · done

| ID  | Sub-feature          | Intent                              | Scope boundary                      | Depends on | Status      | Sub-spec                        |
| --- | -------------------- | ----------------------------------- | ----------------------------------- | ---------- | ----------- | ------------------------------- |
| R1  | Bookmarks Core       | 创建/查询/删除书签，重复 URL 报 409 | 含单机 API；不含登录与分页          | —          | done        | specs/001-bookmarks-core/       |
| R2  | Idempotent Tag Merge | 重复提交改为 200 合并标签           | 仅改创建接口与响应体；不改列表/删除 | R1         | in-progress | specs/002-bookmark-upsert-tags/ |
| R3  | Full-Text Search     | 支持按标题与正文模糊检索            | 独立只读查询端点；不改写入流        | R1         | planned     | —                               |
```

> 表里每行记五样：子功能编号、一句话意图、Scope 边界、依赖顺序、子目录路径。详细设计一律推迟到真正开工那一轮。

**Road Map 的使用与维护**<sup><a href="https://spec-kit.atomgit.com/en/how-to/spec-of-specs.html">[8]</a></sup>：

| 场景               | 操作                                                         |
| ------------------ | ------------------------------------------------------------ |
| 每轮开工           | 挑依赖已 `done` 的条目；建好子 spec 目录后回填 `Sub-spec` 列 |
| 完成后             | `Status` 改 `done`                                           |
| roadmap 需要调整时 | 先改 roadmap.md 里的条目，再改受影响的未开工条目             |
| 某个条目还是太大   | 给它再开一层 roadmap（递归）                                 |

**两条规则**<sup><a href="https://spec-kit.atomgit.com/en/how-to/spec-of-specs.html">[8]</a></sup>：

| 项目          | 规则                                                                                            |
| ------------- | ----------------------------------------------------------------------------------------------- |
| 路线图放哪    | 单个 feature 的 epic，放 `specs/<epic-slug>/roadmap.md`；跨模块的大 epic，才放顶层 `ROADMAP.md` |
| `ID` 列       | 被引用后就不能改                                                                                |
| `Sub-spec` 列 | 回填本轮 spec 目录；两边互相指向，grep 就能查                                                   |

**Road Map 生成**：

不想自己拆 `roadmap.md`，可以用 Spec Kit 的 AIDE 扩展<sup><a href="https://github.com/mnriem/spec-kit-aide-extension-demo/actions">[75]</a></sup>：

> 注意：格式跟 Spec of Specs 不一样。它按 Stage 分节，每组含 目标 / 交付物 / 依赖 / 验收标准 四项<sup><a href="https://github.com/mnriem/spec-kit-aide-extension-demo/actions">[75]</a></sup>。

先装扩展：

```bash
specify extension add aide --from https://github.com/mnriem/spec-kit-extensions/releases/download/aide-v1.0.0/aide.zip
```

先让它生成 vision 文件（`docs/aide/vision.md`）：

```text
/speckit.aide.create-vision

Create a web based trading platform that I can use for my personal and
family trades. Make sure we have it properly protected with logins. Make
sure it is mobile friendly so I can use it on the go. It must be
Dockerized running Spring 4, JDK 25 and with an embedded React frontend.
For database use PostgreSQL. As this is an MVP prototype do not heavily
lean on testing for now. Expand on this vision with what you think should
be added to the application to make it easy to use, insightful. Note I do
expect graphs, tables, lists, cards, recommendations etc.
```

再让它把 vision 拆成 roadmap（`docs/aide/roadmap.md`）：

```text
/speckit.aide.create-roadmap

Execute
```

##### ② 只喂当轮设计稿进 `/speckit-specify`

开头加一行引用，指向路线图里本轮对应条目的 ID。`ID` 就是上方路线图表格 `ID` 列的值 <sup><a href="https://spec-kit.atomgit.com/en/how-to/spec-of-specs.html">[8]</a></sup>：

```text
/speckit-specify
**Input**: Parent roadmap: `ROADMAP.md` → entry **<条目 ID>**.
<粘贴本轮局部设计稿：产品说明 / 草图描述 / Ticket 正文>
```

官方示例里，R2 子特性（该例路线图第 2 条记录 Payment methods）的 `spec.md` 开头就是这么写的<sup><a href="https://spec-kit.atomgit.com/en/how-to/spec-of-specs.html">[8]</a></sup>：

```text
**Input**: Parent roadmap: `specs/billing-portal/roadmap.md` → entry **R2**.
Let customers add, remove, and set a default payment method in the billing portal.
```

##### ③ 用 `/speckit-clarify` 当轮补齐细节

让 AI 针对当轮设计稿里的空白和边界，最多追问 5 个问题。确认结果直接写回本轮 `spec.md`。

细化跟着迭代，不提前做未来轮次的详细拆解 <sup><a href="https://spec-kit.atomgit.com/en/how-to/spec-of-specs.html">[8]</a>、<a href="https://github.github.com/spec-kit/reference/agentic-sdd.html">[34]</a>、<a href="https://github.github.com/spec-kit/quickstart.html">[35]</a></sup>。

##### **④ 写清边界（ `Out of Scope`）和公共契约**

下一轮才做的需求，明明白白划出去。别让 AI 越界改代码<sup><a href="https://www.arrowhitech.com/market-insight/spec-driven-development/">[22]</a>、<a href="https://www.dainemawer.com/spec-driven-development">[47]</a></sup>。

**唯一的例外**：什么时候光靠局部设计稿不够？本轮要改多个微服务共用的核心数据模型，或要重做全局事件协议。这时只看单个服务的局部设计稿，一定会漏掉耦合点。

这时也不用写百页全局大设计稿。先走 **Contract-Driven Development（契约驱动）**：在公共 `contracts/` 里定好服务间接口契约、幂等性和兼容版本，再各自拿局部设计稿跑当轮 Spec<sup><a href="https://github.com/github/spec-kit/discussions/5018">[4]</a>、<a href="https://github.github.com/spec-kit/how-to/contract-driven-development.html">[7]</a></sup>。

### 5.3 问题二：摆脱历史 Spec 堆

> 只靠当轮 Spec/Plan/Tasks 完成开发——可行，但有边界（现行代码、回归测试与现态契约仍要读）。

**执行层面完全可以，而且强烈建议彻底摆脱历史 Spec 文件堆。但要分清一个边界：你甩掉的是“过期历史 Spec 目录”，不是“现行代码库、自动化回归测试与现态契约”。**

道理很简单：在 Flow-Forward 里，前 10 轮迭代的 Spec 早就沉淀成**今天代码库里真实运行的代码、测试套件和接口契约**了。SpecPath 研究已经表明，给 AI 塞入历史修改轨迹，原本能做对的案例会大比例翻车（35/100）。所以本轮干活时，让 AI 只看 **“当轮 `specs/00N-*/` + 宪法 + 现行代码/测试/契约”**，比让它去翻一堆历史 Spec 更稳、更准、更省 token<sup><a href="https://specroot.io/notes/spec-first-spec-anchored-spec-as-source/">[5]</a>、<a href="https://github.github.com/spec-kit/how-to/existing-projects.html">[6]</a>、<a href="https://arxiv.org/abs/2608.09799">[17]</a>、<a href="https://arxiv.org/html/2608.09799v1">[18]</a>、<a href="https://www.anthropic.com/research/effective-context-engineering-for-ai-agents">[9]</a>、<a href="https://dev.to/techstuff/effective-context-engineering-for-ai-agents-4n6b">[53]</a></sup>。

工程上用这 5 招就能彻底摆脱历史 Spec 堆：

**① 让本轮 `spec.md` 自包含（Self-Contained）**：

当轮 `spec.md` 里加一小节 `## Existing Behavior & Constraints`。三五句话写明本轮必须遵守的现状。`## Related requirements` 只放一个指向旧目录的链接，给人类和 CI 审计用，别让 AI 顺着链接去通读历史目录<sup><a href="https://github.com/github/spec-kit/issues/5729">[3]</a>、<a href="https://github.com/github/spec-kit/discussions/5018">[4]</a></sup>。

**② 靠活跃指针做单目录聚焦**：

Spec Kit v1.0+ 用 `.specify/feature.json` 锁定唯一活跃目录。核心命令默认只操作这一个目录。并行多开特性时，设 `SPECIFY_FEATURE_DIRECTORY=specs/003-xxx` 加 `SPECIFY_FEATURE_NO_PERSIST=1`，互不串台<sup><a href="https://github.github.com/spec-kit/quickstart.html">[35]</a>、<a href="https://github.github.com/spec-kit/env-vars.html">[51]</a></sup>。

**③ 三层“软硬屏蔽”挡住旧目录**：

IDE 忽略文件（如 `.cursorignore`）通常挡不住终端命令，比如 `cat`。Claude Code 也出过忽略 `.claude/settings.local.json` 里 deny 规则的缺陷。所以业内稳妥做法是**归档目录 + 工具忽略/禁读配置 + `CLAUDE.md` 明文禁令**三层叠用<sup><a href="https://forum.cursor.com/t/preventing-agent-from-using-certain-files-or-directories/171212">[10]</a>、<a href="https://medium.com/kantega/constraining-claude-514a7eed9fc7">[55]</a>、<a href="https://code.claude.com/docs/en/settings-reference">[49]</a>、<a href="https://techhub.iodigital.com/articles/cursorignore-file">[56]</a></sup>：

```gitignore
# .cursorignore（JetBrains AI Assistant 用 .aiignore）— 屏蔽历史 Spec，仅放行本轮目录
specs/*
!specs/002-bookmark-upsert-tags/
!specs/002-bookmark-upsert-tags/**
```

```json
{
  "permissions": {
    "deny": [
      "Read(specs/archive/**)",
      "Read(specs/001-bookmarks-core/**)"
    ]
  }
}
```

```markdown
# CLAUDE.md（或 AGENTS.md）上下文隔离规则

- 严禁读取 specs/archive/ 或任何不在 .specify/feature.json 中的历史 specs/00N-*/ 目录作为当前需求依据。
- 查询现行系统行为时，一律以现有源码、测试套件、contracts/ 与 docs/adr/ 为准。
```

**④ 用自动化回归测试守住历史功能**：

不看 `001` 的 Spec，改 `002` 把老功能改坏了怎么办？靠传统软件工程最可靠的防线：**第 1 轮留下的单元测试、集成测试和契约测试**。绝不靠 AI 读老 Markdown。宪法里写死：合并前必跑全量测试。改坏老功能，CI 当场红灯<sup><a href="https://github.github.com/spec-kit/how-to/existing-projects.html">[6]</a>、<a href="https://github.github.com/spec-kit/how-to/contract-driven-development.html">[7]</a>、<a href="https://codemyspec.com/blog/codemyspec-vs-openspec">[57]</a></sup>。

**⑤ 用 10 行 ADR 补齐唯一真实盲区（Why）**：

彻底不读历史 Spec 只有一个短板。代码和契约告诉你“现在怎么做”，有时看不出“当初为什么非这么做”。

> 比如宽限期为什么定 7 天不是 3 天。后续 AI 重构，可能好心改错。

解法很轻：**合并 PR 时，把会影响后人的关键权衡，用 10–15 行记进 `docs/adr/` 或测试注释**。补上这块，历史 Spec 目录就能安心封存了<sup><a href="https://manyfast.io/en/blog/living-spec-product-requirements">[14]</a>、<a href="https://github.com/github/spec-kit/discussions/5018">[4]</a></sup>。

## 6. 双轮迭代实战案例

> 端到端案例两则，绿地与棕地各一。

先如实说明现状：

> 1. 网上虽有**绿地真实演进仓库**（Techshipped Studio 的 `bookmarks-api`）和**棕地真实两轮仓库**（Manfred Riem 的 `spec-kit-aspnet-brownfield-demo`），但无法直接展开这些仓库里每一轮完整的 `spec.md`、`plan.md`、`tasks.md` 全文。
> 
> 2. 而且 `aspnet-brownfield-demo` 演示的是两个独立新增特性，并未结合 2026 年底新出的 `spec-kit-flow-forward` 上锁与需求覆盖校验流程<sup><a href="https://github.com/mnriem/spec-kit-aspnet-brownfield-demo">[38]</a>、<a href="https://www.youtube.com/@vishal.khondre">[58]</a>、<a href="https://github.com/techshippedstudio-glitch/bookmarks-api">[60]</a></sup>。

因此，下面两个实战都采用 **“真实网上参考原型指路 + 完整端到端实战演示”**，并**明确注明：全部示例文档、示例配置、Prompt 与示例代码，均由 AI 严格依据 Spec Kit v1.4/v1.5 官方模板、`spec-kit-flow-forward` 扩展规范及官方《Existing Projects》指南编写**，可直接照着跑通完整双轮 Flow-Forward 闭环。

### 6.1 实战一（绿地）：书签服务两轮演进

> 需求从“重复报 409”演进为“幂等合并标签”。

> **真实网上参考原型**：Techshipped Studio 的 [bookmarks-api](https://github.com/techshippedstudio-glitch/bookmarks-api)（FastAPI + Postgres）及实操视频 [Flow-Forward in Spec Kit: A New Spec Folder](https://youtu.be/ult5LT1lh6w)。该真实项目正是先交付了重复 URL 返回 `409` 的 `specs/001-bookmarks-api`，再在需求变更时用 Flow-Forward 开新目录演进。
>
> **AI 编写说明**：以下全套文档、配置与代码为 AI 编写的本地零依赖示范版（将数据库简化为 SQLite，方便你免 Docker 直接本地复现）<sup><a href="https://www.youtube.com/shorts/JabWurhSCQk">[19]</a>、<a href="https://www.youtube.com/@vishal.khondre">[58]</a>、<a href="https://github.com/techshippedstudio-glitch/bookmarks-api">[60]</a></sup>。

#### (1) 第 0 步：初始化

> 含装 Flow-Forward 锁扩展、立宪法。

在终端初始化项目，并安装 `flow-forward` 扩展：

```bash
uv tool install specify-cli
specify init bookmark-hub --integration claude
cd bookmark-hub
git init && git add -A && git commit -m "chore: init spec-kit"

# 安装官方社区目录中的 Flow-Forward 不可变锁与引用校验扩展
specify extension add flow-forward \
  --from https://github.com/solve-for-x-labs/spec-kit-flow-forward/archive/refs/tags/v0.1.0.zip
```

在 Agent 对话框跑 `/speckit-constitution`，把持久化规则写死成 `MUST` 条款，生成 `.specify/memory/constitution.md`：

```markdown
# Project Constitution: bookmark-hub

## 1. Architecture & Tech Stack

- MUST use Python 3.11+, FastAPI, Pydantic v2, and SQLite (via SQLAlchemy 2.0) for persistence.
- MUST keep public API schemas synchronized in contracts/bookmarks-openapi.yaml before merging any endpoint change.

## 2. Testing & Quality Gates

- MUST cover every Acceptance Scenario in spec.md with automated pytest tests before marking any task complete.
- MUST pass all existing regression tests on every subsequent iteration; never break prior contracts unless explicitly declared in the new spec.

## 3. Spec Persistence Governance (Flow-Forward)

- MUST treat every merged specs/00N-*/ directory as an immutable historical record. Never edit completed feature directories.
- MUST declare cross-feature lineage in a ## Related requirements section when extending or superseding prior behavior.
- MUST run /speckit.flow-forward.lock after merge and pass /speckit.flow-forward.check in CI.
```

#### (2) 第 1 轮：`001-bookmarks-core`

> 做 MVP，规定重复 URL 返回 409。

只把第 1 轮极简设计稿喂给 `/speckit-specify`：

```text
/speckit-specify

开发个人书签 REST API（MVP）：支持创建书签（含 url、title、tags）、按 tag 查询列表、按 id 删除。
业务规则：同一 url 不能重复保存，若已存在则返回 HTTP 409 Conflict 并附带已有书签 existing_id。
本轮不做用户登录、不做分页、不做全文检索。
```

AI 生成 `specs/001-bookmarks-core/spec.md`；人工审查确认后进入 Plan：

```markdown
# Feature Specification: Bookmarks Core API

Feature Branch: 001-bookmarks-core
Created: 2026-12-20
Status: Approved

## User Scenarios & Testing (mandatory)

### User Story 1 - Create Bookmark with Duplicate Protection (Priority: P1)

作为用户，我希望保存带标签的网页书签，并在重复提交同一网址时得到明确冲突提示。

Independent Test: 连续调用两次 POST /api/v1/bookmarks 提交相同 URL，验证第一次 201、第二次 409。

Acceptance Scenarios:

1. Given 库中不存在 https://example.com，When 提交 {"url": "https://example.com", "title": "Ex", "tags": ["dev"]}，Then 返回 201 Created 及新生成的 id。
2. Given 库中已存在 https://example.com（id=1），When 再次提交相同 URL，Then 返回 409 Conflict，响应体包含 {"message": "URL already exists", "existing_id": 1}，原记录不变。

### User Story 2 - List by Tag & Delete (Priority: P2)

Acceptance Scenarios:

1. Given 存在带 dev 标签的书签，When 调用 GET /api/v1/bookmarks?tag=dev，Then 仅返回包含该标签的书签数组。
2. Given 存在 id=1 的书签，When 调用 DELETE /api/v1/bookmarks/1，Then 返回 204 No Content 且后续查询不再出现。

## Requirements (mandatory)

### Functional Requirements

- FR-001: System MUST persist bookmark records with id, normalized url, title, and deduplicated lowercase tags.
- FR-002: System MUST reject duplicate url submissions with HTTP 409 Conflict and include existing_id without mutating existing data.
- FR-003: System MUST support filtering bookmarks by exact tag match and deleting by id.

## Out of Scope

- 用户认证与多租户隔离
- 分页与全文模糊检索
```

先跑 `/speckit-plan`，再跑 `/speckit-tasks`，生成精简版 `specs/001-bookmarks-core/plan.md` 与 `tasks.md`：

```markdown
# Implementation Plan: Bookmarks Core API

Spec: spec.md

## Technical Context

- Runtime: Python 3.11 + FastAPI + Uvicorn
- Storage: SQLite (bookmarks.db), url column with UNIQUE constraint
- Testing: pytest + fastapi.testclient.TestClient

## Structure Decision

- src/models.py: SQLAlchemy Bookmark ORM model
- src/api/bookmarks.py: FastAPI router (POST / GET / DELETE)
- tests/test_bookmarks_core.py: Covers FR-001 ~ FR-003
- contracts/bookmarks-openapi.yaml: Authoritative API contract v1.0
```

```markdown
# Tasks: 001-bookmarks-core

## Phase 1: Setup & Foundation

- [X] T001 Initialize FastAPI app & SQLite engine in src/db.py
- [X] T002 Define Bookmark model with unique url index in src/models.py

## Phase 2: User Stories

- [X] T003 [US1] Implement POST /api/v1/bookmarks returning 201 or 409 in src/api/bookmarks.py
- [X] T004 [P] [US2] Implement GET /api/v1/bookmarks and DELETE /api/v1/bookmarks/{id} in src/api/bookmarks.py
- [X] T005 [US1][US2] Write acceptance tests in tests/test_bookmarks_core.py

## Phase 3: Contract & Polish

- [X] T006 Export authoritative API schema to contracts/bookmarks-openapi.yaml
```

跑完 `/speckit-implement` 和 `/speckit-converge` 后，核心实现代码 `src/api/bookmarks.py` 如下：

```python
from fastapi import APIRouter, Depends, HTTPException, status
from sqlalchemy.orm import Session
from src.db import get_db
from src.models import Bookmark
from src.schemas import BookmarkCreate, BookmarkOut

router = APIRouter(prefix="/api/v1/bookmarks", tags=["bookmarks"])

@router.post("", response_model=BookmarkOut, status_code=status.HTTP_201_CREATED)
def create_bookmark(payload: BookmarkCreate, db: Session = Depends(get_db)):
    normalized_url = str(payload.url).rstrip("/")
    existing = db.query(Bookmark).filter(Bookmark.url == normalized_url).first()
    if existing:
        raise HTTPException(
            status_code=status.HTTP_409_CONFLICT,
            detail={"message": "URL already exists", "existing_id": existing.id},
        )

    clean_tags = sorted({t.strip().lower() for t in payload.tags if t.strip()})
    item = Bookmark(url=normalized_url, title=payload.title, tags=",".join(clean_tags))
    db.add(item)
    db.commit()
    db.refresh(item)
    return item.to_schema()
```

第 1 轮交付收尾：提交代码后，在 Agent 对话框跑 `/speckit.flow-forward.lock`，把 `001` 目录锁住。

```bash
git add -A && git commit -m "feat(001): ship bookmarks core API"
# 随后在 Agent 聊天框执行 /speckit.flow-forward.lock
```

锁命令会把 `git rev-parse HEAD:specs/001-bookmarks-core` 的树哈希写入 `.specify/flow-forward-locks.json`（下面是内容结构示意；具体字段名以你装的扩展版本的输出为准）：

```json
{
  "version": 1,
  "locks": {
    "001-bookmarks-core": {
      "tree_hash": "9c4f1e2a7b8d0e3c5a6f1b2d4e8a9c0b1d2e3f4a",
      "locked_at": "2026-12-20T10:15:00Z",
      "status": "delivered"
    }
  }
}
```

#### (3) 第 2 轮：`002-bookmark-upsert-tags`

> 需求变了——重复 URL 不再报 409，改为幂等合并标签。

两周后产品改需求：用户用插件重复收藏同一网页时弹 `409`，太打扰！新规则改为：**重复提交相同 URL 时，幂等合并新标签，保留原 `id` 与原标题，返回 `200 OK` 并带上 `merged: true`**。按 Flow-Forward 规矩：**一字不动** `specs/001-bookmarks-core/`。先更新 `.cursorignore` / `.claude/settings.json` 屏蔽 `001`，再只拿当轮这一段短设计稿跑 `/speckit-specify`：

```text
/speckit-specify
Parent roadmap: ROADMAP.md → entry R2.
改造书签创建接口的重复 URL 行为：当提交已存在的 URL 时，不再返回 409 Conflict，改为幂等合并模式——
将请求中的新 tags 与已有书签的 tags 取并集去重（小写排序），保留原书签 id 与 title 不变，返回 HTTP 200 OK，
响应体增加 "merged": true（新建书签仍返回 201 且 "merged": false）。
说明：本需求替代 specs/001-bookmarks-core/spec.md 的 FR-002，列表查询与删除行为保持完全兼容。
```

生成 `specs/002-bookmark-upsert-tags/spec.md`。留意：`## Related requirements` 用 `flow-forward` 扩展能原生解析的 Markdown 链接格式，再配上自包含的 `## Existing Behavior & Constraints`。这样本轮执行就彻底不用翻 `001` 的历史文档：

```markdown
# Feature Specification: Idempotent Tag Merge on Duplicate Bookmark

Feature Branch: 002-bookmark-upsert-tags
Created: 2026-12-26
Status: Approved

## Related requirements

- FR-002: [SUPERSEDES] 重复 URL 从返回 409 拒绝改为 200 幂等合并 tags
- FR-001: [EXTENDS] 响应体新增布尔字段 merged

## Existing Behavior & Constraints

- 当前 POST /api/v1/bookmarks 对已存在 url 返回 409 Conflict，并在 src/api/bookmarks.py 做了尾部斜杠归一化和小写标签去重。
- GET /api/v1/bookmarks?tag=... 与 DELETE /api/v1/bookmarks/{id} 行为必须保持 100% 兼容，不得修改路径和返回结构。

## User Scenarios & Testing (mandatory)

### User Story 1 - Idempotent Tag Merge (Priority: P1)

Acceptance Scenarios:

1. Given 已存在 https://example.com（id=1, title="Old", tags=["dev"]），When 再次提交 {"url": "https://example.com/", "title": "New", "tags": ["AI", "dev"]}，Then 返回 200 OK，原 id=1 与 title="Old" 不变，tags 变为 ["ai", "dev"]，且 merged 为 true。
2. Given 库中不存在该 URL，When 首次提交，Then 返回 201 Created 且 merged 为 false。

## Requirements (mandatory)

- FR-001: On duplicate normalized url, System MUST merge incoming tags with existing tags (case-insensitive union, sorted), keep original id and title, and return HTTP 200 OK with merged: true.
- FR-002: On new url, System MUST continue returning HTTP 201 Created with merged: false.
- FR-003: System MUST update tests/test_bookmarks_core.py (replacing obsolete 409 expectation) and add dedicated tests for tag merge idempotency.
```

这轮 `specs/002-bookmark-upsert-tags/plan.md` 和 `tasks.md` 都非常轻，只聚焦增量改动：

```markdown
# Implementation Plan: Idempotent Tag Merge

Spec: spec.md

## Changes

- src/schemas.py: Add merged: bool = False to BookmarkOut
- src/api/bookmarks.py: Replace 409 branch with tag-set union + Response(status_code=200)
- tests/test_bookmark_upsert.py: Add P1 acceptance scenarios for 201 (merged=false) and 200 (merged=true)
- contracts/bookmarks-openapi.yaml: Bump API contract from v1.0 to v1.1 (document 200 response & merged field)
```

```markdown
# Tasks: 002-bookmark-upsert-tags

- [X] T001 Update BookmarkOut schema with merged field in src/schemas.py
- [X] T002 Replace 409 conflict logic with idempotent tag merge in src/api/bookmarks.py
- [X] T003 Update obsolete 409 assertion in tests/test_bookmarks_core.py and add merge tests in tests/test_bookmark_upsert.py
- [X] T004 Update contracts/bookmarks-openapi.yaml to v1.1 and verify pytest passes 100%
```

执行 `/speckit-implement` 后，关键代码在 `src/api/bookmarks.py`，验收测试在 `tests/test_bookmark_upsert.py`：

```python
from fastapi import APIRouter, Depends, Response, status
from sqlalchemy.orm import Session
from src.db import get_db
from src.models import Bookmark
from src.schemas import BookmarkCreate, BookmarkOut

router = APIRouter(prefix="/api/v1/bookmarks", tags=["bookmarks"])

@router.post("", response_model=BookmarkOut)
def create_or_merge_bookmark(
    payload: BookmarkCreate,
    response: Response,
    db: Session = Depends(get_db),
):
    normalized_url = str(payload.url).rstrip("/")
    incoming_tags = {t.strip().lower() for t in payload.tags if t.strip()}
    existing = db.query(Bookmark).filter(Bookmark.url == normalized_url).first()

    if existing:
        current_tags = {t for t in existing.tags.split(",") if t}
        merged_tags = sorted(current_tags | incoming_tags)
        existing.tags = ",".join(merged_tags)
        db.commit()
        db.refresh(existing)
        response.status_code = status.HTTP_200_OK
        return existing.to_schema(merged=True)

    item = Bookmark(
        url=normalized_url,
        title=payload.title,
        tags=",".join(sorted(incoming_tags)),
    )
    db.add(item)
    db.commit()
    db.refresh(item)
    response.status_code = status.HTTP_201_CREATED
    return item.to_schema(merged=False)
```

```python
from fastapi.testclient import TestClient
from src.main import app

client = TestClient(app)

def test_duplicate_url_merges_tags_and_preserves_title():
    first = client.post(
        "/api/v1/bookmarks",
        json={"url": "https://example.com", "title": "Old", "tags": ["dev"]},
    )
    assert first.status_code == 201
    assert first.json()["merged"] is False
    bookmark_id = first.json()["id"]

    second = client.post(
        "/api/v1/bookmarks",
        json={"url": "https://example.com/", "title": "New", "tags": ["AI", "dev"]},
    )
    assert second.status_code == 200
    body = second.json()
    assert body["id"] == bookmark_id
    assert body["title"] == "Old"
    assert body["tags"] == ["ai", "dev"]
    assert body["merged"] is True
```

同步更新现态契约 `contracts/bookmarks-openapi.yaml`（第 3、4 轮迭代只要看这个文件，完全不用翻 `001` 或 `002`）：

```yaml
openapi: 3.1.0
info:
  title: Bookmark Hub API
  version: "1.1.0"
paths:
  /api/v1/bookmarks:
    post:
      summary: Create bookmark or merge tags on duplicate URL
      responses:
        "201":
          description: Created new bookmark (merged=false)
        "200":
          description: Duplicate URL found; tags merged idempotently (merged=true)
```

最后走完三道收尾：`/speckit-converge` 确认无缺口；`/speckit.flow-forward.check` 确认跨目录链接合法且 `001` 纹丝未动；合并 PR 后再跑 `/speckit.flow-forward.lock` 锁死 `002`。

### 6.2 实战二（棕地）：老订单系统两轮演进

> 新增“CSV 导出”，再演进为“异步脱敏导出”。

> **真实网上参考原型**：Spec Kit 核心维护者的 [spec-kit-aspnet-brownfield-demo](https://github.com/mnriem/spec-kit-aspnet-brownfield-demo)（基于约 30.7 万行真实老代码 `CarrotCakeCMS-Core`，完整示范两轮增量：原地接入 → 反推宪法 → Feature 1 Docker Compose → Feature 2 Headless REST API）。
> 
> **AI 编写说明**：以下全套文档、配置与代码为 AI 编写的端到端示范。场景延续 Spec Kit 官方《Existing Projects》指南中的订单页 CSV 导出案例，并在此基础上演进第 2 轮异步脱敏升级（技术栈：既有 Node.js + TypeScript + Express 老后台 `legacy-orders-svc`）<sup><a href="https://github.com/mnriem/spec-kit-aspnet-brownfield-demo">[38]</a>、<a href="https://github.github.com/spec-kit/community/walkthroughs.html">[61]</a>、<a href="https://github.github.com/spec-kit/how-to/existing-projects.html">[6]</a></sup>。

#### (1) 第 0 步：接入与反推宪法

> 在既有老仓库里安全接入，扫代码反推真实宪法。

```bash
cd legacy-orders-svc
git status # 确保工作区干净
git checkout -b chore/adopt-speckit

# 原地接入 Spec Kit（不覆盖业务代码，不补写老系统历史 Spec）
specify init --here --force --integration claude
git diff --stat # 先审查生成的文件清单

# 安装 Flow-Forward 锁与校验扩展
specify extension add flow-forward \
  --from https://github.com/solve-for-x-labs/spec-kit-flow-forward/archive/refs/tags/v0.1.0.zip
```

跑 `/speckit-constitution`，让 AI 基于已有代码、CI 脚本和 `README.md` 提炼现实约束，生成 `.specify/memory/constitution.md`：

```markdown
# Project Constitution: legacy-orders-svc (Brownfield)

## 1. Compatibility & Legacy Guardrails

- MUST NOT modify existing response schemas or status codes of GET /api/orders and GET /api/orders/:id.
- MUST reuse existing authMiddleware and buildOrderFilter so row-level tenant isolation stays identical across all order endpoints.
- MUST keep existing Jest suite (npm test) passing with zero skipped tests.

## 2. Coding & Dependencies

- MUST use existing TypeScript strict settings and Express 4 router layout under src/routes/.
- MUST justify any new npm dependency in plan.md; prefer Node.js built-in modules where sufficient.

## 3. Flow-Forward Persistence

- MUST treat specs/00N-*/ as closed change records after merge; never retroactively document unrelated legacy code.
- MUST promote enduring architectural rationales to docs/adr/ and public API schemas to contracts/ in the same PR.
```

#### (2) 第 1 轮：`001-orders-csv-export`

> 给既有订单页加同步 CSV 导出。

输入给 `/speckit-specify`（重点：**写明兼容红线**）：

```text
/speckit-specify
在既有订单服务中新增 CSV 导出接口 GET /api/orders/export.csv，复用当前订单列表页的筛选参数（status、fromDate、toDate）和权限隔离逻辑，只导出当前登录用户可见的订单行。
兼容红线：不得改动现有 GET /api/orders 的 JSON 响应格式、查询行为和鉴权逻辑。
```

生成 `specs/001-orders-csv-export/spec.md`：

```markdown
# Feature Specification: Orders CSV Export

Feature Branch: 001-orders-csv-export
Created: 2026-12-21
Status: Approved

## Existing Behavior & Compatibility Boundaries

- 既有接口 GET /api/orders 使用 authMiddleware 校验登录态，并通过 buildOrderFilter(req.user, req.query) 强制按租户过滤。
- Compatibility MUST: 严禁改动 GET /api/orders 任何字段、状态码或分页默认行为。

## User Scenarios & Testing (mandatory)

### User Story 1 - Download Filtered Orders as CSV (Priority: P1)

Acceptance Scenarios:

1. Given 租户 A 用户已登录且库中有租户 A（2 条）与租户 B（3 条）订单，When 请求 GET /api/orders/export.csv?status=paid，Then 返回 200 OK、Content-Type: text/csv; charset=utf-8，CSV 仅含租户 A 的已支付订单，列为 order_id,status,amount_cents,customer_phone,created_at。
2. Given 未登录请求，When 调用 GET /api/orders/export.csv，Then 返回 401 Unauthorized（与老接口一致）。

## Requirements (mandatory)

- FR-001: System MUST expose GET /api/orders/export.csv protected by authMiddleware and scoped by buildOrderFilter.
- FR-002: System MUST stream RFC-4180 escaped CSV rows with header order_id,status,amount_cents,customer_phone,created_at.
- FR-003: System MUST reject requests exceeding 5,000 matching rows with 413 Payload Too Large to protect legacy API workers.
```

本轮 `plan.md`、`tasks.md` 与核心路由代码 `src/routes/ordersExport.ts`：

```markdown
# Implementation Plan: Orders CSV Export

Spec: spec.md

## Reuse Strategy (Brownfield)

- Reuse src/middleware/auth.ts (authMiddleware)
- Reuse src/services/orderQuery.ts (buildOrderFilter, countOrders, findOrders)
- Zero new npm dependencies: implement RFC-4180 CSV serializer in src/utils/csv.ts
- Mount new route BEFORE GET /api/orders/:id in src/routes/orders.ts to prevent :id capturing "export.csv"
```

```markdown
# Tasks: 001-orders-csv-export

- [X] T001 Create RFC-4180 CSV escaping helper in src/utils/csv.ts
- [X] T002 Implement GET /api/orders/export.csv with 5,000-row guard in src/routes/ordersExport.ts
- [X] T003 Register export route before :id wildcard in src/routes/orders.ts
- [X] T004 Add tenant-isolation & legacy JSON regression tests in tests/ordersExport.test.ts
- [X] T005 Write authoritative contract contracts/orders-export.v1.yaml
```

```typescript
import { Router, Request, Response } from "express";
import { authMiddleware } from "../middleware/auth";
import { buildOrderFilter, countOrders, findOrders } from "../services/orderQuery";
import { toCsvRow } from "../utils/csv";

const router = Router();
const SYNC_MAX_ROWS = 5000;

router.get("/export.csv", authMiddleware, async (req: Request, res: Response) => {
  const filter = buildOrderFilter(req.user!, req.query);
  const total = await countOrders(filter);
  if (total > SYNC_MAX_ROWS) {
    return res.status(413).json({ error: "Too many rows for synchronous export" });
  }

  const rows = await findOrders(filter);
  res.setHeader("Content-Type", "text/csv; charset=utf-8");
  res.setHeader("Content-Disposition", 'attachment; filename="orders.csv"');
  res.write("order_id,status,amount_cents,customer_phone,created_at\n");
  for (const r of rows) {
    res.write(
      toCsvRow([r.id, r.status, r.amountCents, r.customerPhone, r.createdAt.toISOString()]) + "\n"
    );
  }
  return res.end();
});

export default router;
```

交付合并后，执行 `/speckit.flow-forward.lock` 锁定 `001-orders-csv-export`，把现态契约沉淀到 `contracts/orders-export.v1.yaml`，并在 `.cursorignore` 里屏蔽 `specs/001-orders-csv-export/`。

#### (3) 第 2 轮：`002-async-masked-export`

> 升级异步大文件导出 + 合规手机号脱敏。

上线一个月后，运营反馈：大促订单超 10 万条老是触发 `413`。法务同时要求：**所有导出的 CSV 中**，`customer_phone` **必须脱敏为** `138****1234` **格式（含既有同步导出接口）**。照例**不动** `specs/001-orders-csv-export/` **一个字**，直接用本轮需求启动 `/speckit-specify`。AI 靠**当轮设计稿 + 现行代码** `src/routes/ordersExport.ts` **+ 宪法**完成设计，彻底不碰 `001` 的历史文档。

生成 `specs/002-async-masked-export/spec.md`：

```markdown
# Feature Specification: Async Large Export & Phone Masking

Feature Branch: 002-async-masked-export
Created: 2026-12-27
Status: Approved

## Related requirements

- FR-002: [SUPERSEDES] 所有 CSV 导出中的 customer_phone 字段必须脱敏，不再输出明文手机号
- FR-003: [EXTENDS] 保留 5,000 行以内同步导出，新增异步任务接口支持最多 200,000 行导出

## Existing Behavior & Constraints

- 当前同步接口 GET /api/orders/export.csv 限制 5,000 行并输出明文手机号。
- 必须继续复用 authMiddleware 和 buildOrderFilter，异步下载链接必须校验任务归属租户（防越权下载）。
- 既有 GET /api/orders JSON 接口保持不变。

## User Scenarios & Testing (mandatory)

### User Story 1 - Mandatory Phone Masking Across All CSV Exports (Priority: P1)

Acceptance Scenarios:

1. Given 订单手机号为 13812345678，When 通过同步或异步 CSV 导出，Then customer_phone 列输出 138****5678。
2. Given 手机号为空或不足 7 位，When 导出，Then 输出 *** 且不抛异常。

### User Story 2 - Async Export Job for Large Datasets (Priority: P1)

Acceptance Scenarios:

1. Given 租户 A 匹配 12,000 条订单，When 调用 POST /api/orders/export-jobs，Then 返回 202 Accepted 及 { "jobId": "...", "status": "queued" }。
2. Given 任务状态为 completed，When 租户 A 调用 GET /api/orders/export-jobs/:jobId/download，Then 流式返回脱敏 CSV；若租户 B 用同一 jobId 请求下载，Then 返回 403 Forbidden。

## Requirements (mandatory)

- FR-001: System MUST apply maskPhone() to customer_phone in both synchronous and asynchronous CSV exports.
- FR-002: System MUST provide POST /api/orders/export-jobs, GET /api/orders/export-jobs/:jobId, and GET /api/orders/export-jobs/:jobId/download supporting up to 200,000 rows via cursor pagination.
- FR-003: System MUST bind each export job to req.user.tenantId and deny cross-tenant status/download access with 403 Forbidden.
```

本轮 `plan.md` 与 `tasks.md`：

```markdown
# Implementation Plan: Async Export & Phone Masking

Spec: spec.md

## Technical Approach

- Add pure helper src/utils/masking.ts (maskPhone) shared by sync & async paths
- Add export_jobs table migration (with explicit rollback SQL per Constitution)
- Process jobs in background worker using cursor batches of 1,000 rows writing to temp storage
- Publish contracts/orders-export.v2.yaml
- Record compliance & memory rationale in docs/adr/0004-async-export-masking.md
```

```markdown
# Tasks: 002-async-masked-export

- [X] T001 [P] Implement maskPhone utility + unit tests in src/utils/masking.ts
- [X] T002 Apply maskPhone to existing sync endpoint in src/routes/ordersExport.ts
- [X] T003 Add DB migration (with rollback) for export_jobs table
- [X] T004 Implement async job creation, cursor batch worker, and tenant-checked download in src/services/exportJobService.ts
- [X] T005 Add cross-tenant 403 security test & masking test in tests/asyncExport.test.ts
- [X] T006 Publish contracts/orders-export.v2.yaml and docs/adr/0004-async-export-masking.md
```

核心共享脱敏工具在 `src/utils/masking.ts`，异步越权防护片段在 `src/services/exportJobService.ts`：

```typescript
export function maskPhone(raw: string | null | undefined): string {
  if (!raw) return "***";
  const digits = raw.replace(/\s+/g, "");
  if (digits.length < 7) return "***";
  return `${digits.slice(0, 3)}****${digits.slice(-4)}`;
}
```

```typescript
export async function getAuthorizedJob(jobId: string, tenantId: string) {
  const job = await exportJobRepo.findById(jobId);
  if (!job) {
    throw Object.assign(new Error("Export job not found"), { statusCode: 404 });
  }
  if (job.tenantId !== tenantId) {
    throw Object.assign(new Error("Forbidden"), { statusCode: 403 });
  }
  return job;
}
```

最后一步最关键。合并 PR 前，写下 15 行 `docs/adr/0004-async-export-masking.md`，再跑 `/speckit.flow-forward.check` 和 `lock`，锁住 `002`。哪怕半年后第 6 轮迭代把 `001` 和 `002` 全屏蔽了，新人和 AI 看一眼 ADR 就明白为什么同步限 5,000 行、为什么手机号不能还原成明文：

```markdown
# ADR-0004: Keep 5,000-Row Sync Export Cap & Enforce Mandatory CSV Phone Masking

- Status: Accepted (2026-12-27)
- Context: Legal requires PII masking on all exported order CSVs; legacy Express workers OOM above ~10k synchronous rows.
- Decision:
  1. Keep GET /api/orders/export.csv capped at 5,000 rows for instant small exports, now masked via maskPhone().
  2. Route large exports (up to 200,000 rows) through cursor-batched async jobs bound strictly to tenantId.
- Consequences: Future refactors MUST NOT remove maskPhone() or lift the 5,000-row sync cap without load-testing worker memory.
```

## 7. 精选学习资料

> 含案例盘点，按“教学讲解 + 完整代码仓库双全”优先排序，共 8 份。

全网讲 Spec Kit 的浅层入门贴很多，但真正讲透 **Flow-Forward 多轮演进**、且**教学讲解 + 完整代码仓库双全**的资源很少。下面按“讲解与仓库双全”优先排序，筛出最值得精学的 8 份资料：

| 学习资源与链接                                                                                                                                                                                                                                                                                            | 核心内容与亮点                                                                                                                                                                                                                                                                                                                                                                                                                              | ① 教学讲解/演示                                                                                                                                                                                                                                                                                     | ② 完整代码 Repo                                                                                                                                                                                                                               | 完整度与推荐理由                                                                                                             |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| **Techshipped Studio：Spec Kit 三大模型实战系列**<br>视频：[Flow-Forward 实操单集](https://youtu.be/ult5LT1lh6w) / [频道主页](https://www.youtube.com/@vishal.khondre)<br>仓库：[bookmarks-api](https://github.com/techshippedstudio-glitch/bookmarks-api)                                                | **最契合你需求的真实案例！**<br>① 用 FastAPI + Postgres 写书签 API<br>② 在真实需求变更（重复 URL 返回 `409` 改规则）下，Flow-Forward、Flow-Back、Living Spec 同题各跑一遍并横评<br><br>参考：<sup><a href="https://www.youtube.com/shorts/JabWurhSCQk">[19]</a>、<a href="https://m.youtube.com/@Techshipped.Studio-b7q/videos">[43]</a>、<a href="https://www.youtube.com/@vishal.khondre">[58]</a></sup>                                  | 有（理论精讲 + 8分43秒实操演示 + 三模型横评视频）<br><br>参考：<sup><a href="https://m.youtube.com/@Techshipped.Studio-b7q/videos">[43]</a>、<a href="https://www.youtube.com/watch?v=XdVWr1lqMKg">[59]</a></sup>                                                                                   | 有（每一步带 Git Tag，可直接 checkout 复现）<br><br>参考：<sup><a href="https://www.youtube.com/@vishal.khondre">[58]</a>、<a href="https://github.com/techshippedstudio-glitch/bookmarks-api">[60]</a></sup>                                 | ⭐⭐⭐⭐⭐<br>公开资料中极少数的视频+仓库双全教材，完整拍出 Flow-Forward 真实痛点与演进细节（未含 11 月新增的 Constitution-Only） |
| **Spec Kit 维护者棕地多轮实战**<br>仓库：[spec-kit-aspnet-brownfield-demo](https://github.com/mnriem/spec-kit-aspnet-brownfield-demo)                                                                                                                                                                     | ① 基于约 30.7 万行真实开源老代码 `CarrotCakeCMS-Core`<br>② 完整跑通 **Feature 1（Docker Compose）** 和 **Feature 2（Headless REST API）** 两轮增量开发<br><br>参考：<sup><a href="https://github.com/mnriem/spec-kit-aspnet-brownfield-demo">[38]</a>、<a href="https://github.github.com/spec-kit/community/walkthroughs.html">[61]</a></sup>                                                                                              | **有**（README 逐字记录 Step 1–14 完整命令与 Prompt）<br><br>参考：<sup><a href="https://github.com/mnriem/spec-kit-aspnet-brownfield-demo">[38]</a></sup>                                                                                                                                          | **有**（完整可运行棕地仓库）<br><br>参考：<sup><a href="https://github.com/mnriem/spec-kit-aspnet-brownfield-demo">[38]</a></sup>                                                                                                             | ⭐⭐⭐⭐⭐<br>官方维护者 `@mnriem` 出品，棕地两轮迭代最佳参照（两特性偏独立新增，未演示锁扩展）                                   |
| **Flow-Forward 官方社区扩展与测试夹具**<br>仓库：[spec-kit-flow-forward](https://github.com/solve-for-x-labs/spec-kit-flow-forward)<br>提案：[Spec Kit #5729](https://github.com/github/spec-kit/issues/5729)                                                                                             | ① 官方社区目录收录的 Flow-Forward 工具插件<br>② 含跨特性引用校验、Git 不可变锁、Mermaid 依赖图<br>③ 自带 `001-backup-retry` 双特性测试夹具<br><br>参考：<sup><a href="https://github.com/github/spec-kit/issues/5729">[3]</a>、<a href="https://github.com/solve-for-x-labs/spec-kit-flow-forward/blob/main/README.ko.md">[62]</a></sup>                                                                                                    | **有**（完整 README 教程与 `## Related requirements` 写法范例）<br><br>参考：<sup><a href="https://github.com/github/spec-kit/issues/5729">[3]</a>、<a href="https://github.com/solve-for-x-labs/spec-kit-flow-forward/blob/main/README.ko.md">[62]</a></sup>                                       | **有**（完整 Python 源码 + 22 个 pytest 端到端测试与双特性样例）<br><br>参考：<sup><a href="https://github.com/github/spec-kit/issues/5729">[3]</a></sup>                                                                                     | ⭐⭐⭐⭐☆<br>想给 Flow-Forward 上 CI 门禁与不可变锁的必装工具                                                                    |
| **DeepLearning.AI × JetBrains 免费系列教学**<br>教学：[Spec-Driven Development with Coding Agents](https://www.deeplearning.ai/courses/spec-driven-development-with-coding-agents)<br>仓库：[sc-spec-driven-development-files](https://github.com/https-deeplearning-ai/sc-spec-driven-development-files) | ① 2026 年 11 月更新，1h26m 共 15 节视频<br>② 覆盖立宪法、连续开发 2 个特性拼成 MVP、给老旧棕地引入 SDD 及打包自定义 Skill<br><br>参考：<sup><a href="https://www.deeplearning.ai/courses/spec-driven-development-with-coding-agents">[63]</a>、<a href="https://github.com/https-deeplearning-ai/sc-spec-driven-development-files">[64]</a>、<a href="https://ai-courses.org/courses/deeplearningai-spec-driven-development">[65]</a></sup> | **有**（15 节视频免费看，JetBrains 布道师 Paul Everitt 主讲；测验与证书需 Pro）<br><br>参考：<sup><a href="https://www.deeplearning.ai/courses/spec-driven-development-with-coding-agents">[63]</a>、<a href="https://ai-courses.org/courses/deeplearningai-spec-driven-development">[65]</a></sup> | **有**（按 `VideoNN_*` 保存每集代码快照、全部 Prompt 与样例 Spec）<br><br>参考：<sup><a href="https://github.com/https-deeplearning-ai/sc-spec-driven-development-files">[64]</a></sup>                                                       | ⭐⭐⭐⭐⭐<br>方法论极扎实；注意它是工具无关流（演示 Claude Code），未绑定 Spec Kit CLI 命令                                      |
| **Microsoft Learn 官方绿地实操模块**<br>教学：[Get started with SDD and GitHub Spec Kit](https://learn.microsoft.com/en-us/training/modules/spec-driven-development-github-spec-kit-greenfield-intro/)                                                                                                    | 微软官方 11 单元入门教学，含 1 小时从零构建绿地应用的实操单元<br><br>参考：<sup><a href="https://learn.microsoft.com/en-us/training/modules/spec-driven-development-github-spec-kit-greenfield-intro/">[66]</a></sup>                                                                                                                                                                                                                       | **有**（结构化图文 + 动手实验 + 测验）<br><br>参考：<sup><a href="https://learn.microsoft.com/en-us/training/modules/spec-driven-development-github-spec-kit-greenfield-intro/">[66]</a></sup>                                                                                                      | **未直接提供**（主概览页未附独立开源多轮演进仓库，偏单轮绿地入门）<br><br>参考：<sup><a href="https://learn.microsoft.com/en-us/training/modules/spec-driven-development-github-spec-kit-greenfield-intro/">[66]</a></sup>                    | ⭐⭐⭐☆<br>适合零基础快速摸清 Spec Kit 基础四件套                                                                               |
| **Spec Kit 官方 How-To 指南集**<br>文档：[Spec Kit How-To Index](https://github.github.com/spec-kit/how-to/index.html)                                                                                                                                                                                    | 必读六篇：`persisting-specs`、`evolving-specs`、`existing-projects`、`complex-features`、`contract-driven-development`、`cheat-sheet`<br><br>参考：<sup><a href="https://github.github.com/spec-kit/cheat-sheet.html">[28]</a>、<a href="https://github.github.com/spec-kit/how-to/index.html">[67]</a></sup>                                                                                                                               | **有**（一手权威文字指南，含 Taskify 示范与一页速查表）<br><br>参考：<sup><a href="https://github.github.com/spec-kit/cheat-sheet.html">[28]</a>、<a href="https://github.github.com/spec-kit/quickstart.html">[35]</a></sup>                                                                       | **无独立仓库**（官方把实战仓库统一挂在社区 Walkthroughs 页）<br><br>参考：<sup><a href="https://github.github.com/spec-kit/community/walkthroughs.html">[61]</a>、<a href="https://github.com/github/spec-kit/discussions/386">[68]</a></sup> | ⭐⭐⭐⭐☆<br>随时翻查最新 CLI 参数、环境变量与官方约定的手册                                                                     |
| **SpecKit Companion 工具文档**<br>文档：[SpecKit Companion Steps](https://speckit-companion.dev/docs/steps/)                                                                                                                                                                                              | ① 展示如何在可视化工作流里落地 Flow-Forward<br>② 用 `.spec-context.json` 管 `extends`/`supersedes` 血缘链和自动收敛循环<br><br>参考：<sup><a href="https://speckit-companion.dev/docs/steps/">[30]</a></sup>                                                                                                                                                                                                                                | **有**（图文步骤详解）<br><br>参考：<sup><a href="https://speckit-companion.dev/docs/steps/">[30]</a></sup>                                                                                                                                                                                         | **无**（配套工具文档）<br><br>参考：<sup><a href="https://speckit-companion.dev/docs/steps/">[30]</a></sup>                                                                                                                                   | ⭐⭐⭐⭐<br>借鉴其血缘元数据和“已替换”提示思路非常实用                                                                           |
| **从业者深度复盘（2026 下半年）**<br>[Felipe Fontoura v1.0 实践指南](https://felipefontoura.com/articles/github-spec-kit/)<br>[Manorrock 维护者系列 Part 5](https://www.manorrock.com/blog/2026/07/02/spec_kit_process.html)                                                                              | 讲透 v1.0 后的架构升级（移除强绑 Git、新增 `converge`、Skills 默认化）与持久化选型权衡<br><br>参考：<sup><a href="https://felipefontoura.com/articles/github-spec-kit/">[26]</a>、<a href="https://www.manorrock.com/blog/2026/07/02/spec_kit_process.html">[36]</a></sup>                                                                                                                                                                  | **有**（高质量深度长文）<br><br>参考：<sup><a href="https://felipefontoura.com/articles/github-spec-kit/">[26]</a>、<a href="https://www.manorrock.com/blog/2026/07/02/spec_kit_process.html">[36]</a></sup>                                                                                        | **无**（文中无单独立项仓库）<br><br>参考：<sup><a href="https://felipefontoura.com/articles/github-spec-kit/">[26]</a></sup>                                                                                                                  | ⭐⭐⭐⭐<br>帮你避开 2025 年老教程里已过时的命令和踩坑习惯                                                                       |

## 8. 社区案例索引

> 更多开源实战案例，可按技术栈与项目体量对标。

除了前面两个核心演进场景，社区还有一批开源案例。这些案例的技术栈、项目体量、定制玩法各不相同。它们单独列在这张表里，方便你按需对标：

| 案例名称                                  | 类型 / 技术栈                                                                                                                                                                                                                            | 核心特点与学习价值                                                                                                                                                                                                                                                                                      | 学习资源链接                                                                                                 |
| ----------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| **Piranha Jakarta EE 棕地控制台**         | 棕地 / Java、JSP、180 个 Maven 模块（约 42 万行老代码）<br><br>参考：<sup><a href="https://github.github.com/spec-kit/community/walkthroughs.html">[61]</a></sup>                                                                        | ① 在超大型多模块老项目里，用 `/speckit-plan` 精准卡死模块路径与 `provided` 依赖；<br>② 用 `/speckit-clarify` 纠偏违背既有命名规范的类名<br><br>参考：<sup><a href="https://github.com/mnriem/spec-kit-java-brownfield-demo">[69]</a></sup>                                                              | [mnriem/spec-kit-java-brownfield-demo](https://github.com/mnriem/spec-kit-java-brownfield-demo)              |
| **NASA Hermes Go/React 纯终端棕地复盘**   | 棕地 / Go + React + Copilot CLI<br><br>参考：<sup><a href="https://github.github.com/spec-kit/community/walkthroughs.html">[61]</a>、<a href="https://github.com/mnriem/spec-kit-go-brownfield-demo">[70]</a></sup>                      | ① 纯命令行跑通全流程；<br>② **最大亮点：自带坦诚的踩坑复盘**：`spec` 写太薄、`plan` 只输入 `Execute`，导致 CORS 排障绕弯路<br><br>参考：<sup><a href="https://github.com/mnriem/spec-kit-go-brownfield-demo">[70]</a></sup>                                                                             | [mnriem/spec-kit-go-brownfield-demo](https://github.com/mnriem/spec-kit-go-brownfield-demo)                  |
| **LLM 性能分析全栈平台**                  | 绿地 / Spring Boot + 嵌入式 React + Postgres + Docker<br><br>参考：<sup><a href="https://github.github.com/spec-kit/community/walkthroughs.html">[61]</a>、<a href="https://github.com/mnriem/spec-kit-spring-react-demo">[71]</a></sup> | 完整示范标准节奏：<br>① `clarify` 5 轮定向追问；<br>② `analyze` 跨文档查缺补漏<br><br>参考：<sup><a href="https://github.com/mnriem/spec-kit-spring-react-demo">[71]</a></sup>                                                                                                                          | [mnriem/spec-kit-spring-react-demo](https://github.com/mnriem/spec-kit-spring-react-demo)                    |
| **.NET 单文件跨平台时区 CLI**             | 绿地 / .NET Core 单二进制<br><br>参考：<sup><a href="https://github.github.com/spec-kit/community/walkthroughs.html">[61]</a>、<a href="https://github.com/mnriem/spec-kit-dotnet-cli-demo">[72]</a></sup>                               | 典型案例：大特性一次跑不完时，连跑 3 轮 `/speckit-implement` 分段接力交付的手感<br><br>参考：<sup><a href="https://github.com/mnriem/spec-kit-dotnet-cli-demo">[72]</a></sup>                                                                                                                           | [mnriem/spec-kit-dotnet-cli-demo](https://github.com/mnriem/spec-kit-dotnet-cli-demo)                        |
| **从 GitHub Issue 评估到 SDD 交付**       | 端到端流程 / Copilot CLI + `assess` 扩展<br><br>参考：<sup><a href="https://github.com/mnriem/spec-kit-copilot-plugin-demo">[73]</a></sup>                                                                                               | ① 先用 `assess` 跑完 `intake → research → define → shape → decide`，拿到 `go` 结论；<br>② 再交接给 `/speckit-specify` 落地<br><br>参考：<sup><a href="https://github.com/mnriem/spec-kit-copilot-plugin-demo">[73]</a></sup>                                                                            | [mnriem/spec-kit-copilot-plugin-demo](https://github.com/mnriem/spec-kit-copilot-plugin-demo)                |
| **自定义海盗语 Preset 演示**              | 绿地 / Spring Boot 4 + Java 25<br><br>参考：<sup><a href="https://github.github.com/spec-kit/community/walkthroughs.html">[61]</a>、<a href="https://github.com/mnriem/spec-kit-pirate-speak-preset-demo">[74]</a></sup>                 | ① 把 Spec/Plan/Tasks 改写成“航海清单/作战图/船员分工”；<br>② 看懂企业怎么用 Preset 植入定制模板，不改核心 CLI<br><br>参考：<sup><a href="https://github.github.com/spec-kit/community/walkthroughs.html">[61]</a>、<a href="https://github.com/mnriem/spec-kit-pirate-speak-preset-demo">[74]</a></sup> | [mnriem/spec-kit-pirate-speak-preset-demo](https://github.com/mnriem/spec-kit-pirate-speak-preset-demo)      |
| **AIDE 自定义扩展 7 步迭代流**            | 绿地 / Spring Boot 4 + React 19 + Postgres<br><br>参考：<sup><a href="https://github.github.com/spec-kit/community/walkthroughs.html">[61]</a>、<a href="https://github.com/mnriem/spec-kit-aide-extension-demo/actions">[75]</a></sup>  | 用家庭交易平台演示另一种多轮迭代工作流：通过扩展接入“Vision → Roadmap → Work Items → Feedback”<br><br>参考：<sup><a href="https://github.github.com/spec-kit/community/walkthroughs.html">[61]</a></sup>                                                                                                | [mnriem/spec-kit-aide-extension-demo](https://github.com/mnriem/spec-kit-aide-extension-demo)                |
| **IBM IaC 版 Spec Kit**                   | 基础设施即代码 / Terraform + 云部署<br><br>参考：<sup><a href="https://github.com/IBM/iac-spec-kit/blob/main/README.md">[76]</a></sup>                                                                                                   | ① IBM 把 Spec Kit 迁到云基建领域；<br>② 新增 `/iac.enrichplan` 深度架构评审；<br>③ 展示方法论的跨领域复用能力<br><br>参考：<sup><a href="https://github.com/IBM/iac-spec-kit/blob/main/README.md">[76]</a></sup>                                                                                        | [IBM/iac-spec-kit](https://github.com/IBM/iac-spec-kit)                                                      |
| **科研数据流水线走查**                    | 绿地 / 生物信息学管道<br><br>参考：<sup><a href="https://matsen.fhcrc.org/general/2026/02/10/spec-kit-walkthrough.html">[77]</a></sup>                                                                                                   | ① 写“Prototype-First / Fail Fast”硬约束宪法；<br>② 用 `clarify` 做选项化边界收敛<br><br>参考：<sup><a href="https://matsen.fhcrc.org/general/2026/02/10/spec-kit-walkthrough.html">[77]</a></sup>                                                                                                       | [Fred Hutch / Matsen Lab Walkthrough](https://matsen.fhcrc.org/general/2026/02/10/spec-kit-walkthrough.html) |
| **Next.js 16 鉴权特性 + `converge` 实战** | 绿地/棕地通用 / Next.js 16 + Prisma + Claude Code<br><br>参考：<sup><a href="https://sph.sh/en/posts/github-speckit-ai-specification-framework/">[42]</a></sup>                                                                          | 2026 年 12 月更新的 v1.4 精讲：<br>① 细拆安全条款落地；<br>② `converge` 抓漂移；<br>③ `SKILL.md` 版本刷新<br><br>参考：<sup><a href="https://sph.sh/en/posts/github-speckit-ai-specification-framework/">[42]</a></sup>                                                                                 | [Ayhan Sipahi Spec Kit v1.4 Guide](https://sph.sh/en/posts/github-speckit-ai-specification-framework/)       |
| **Spec Kit 官方社区案例总览**             | 持续更新合集 / 多语言多栈<br><br>参考：<sup><a href="https://github.github.com/spec-kit/community/walkthroughs.html">[61]</a>、<a href="https://github.com/github/spec-kit/discussions/386">[68]</a></sup>                               | 官方维护的社区 Walkthroughs 目录页，方便后续追踪新增的多轮与棕地案例<br><br>参考：<sup><a href="https://github.github.com/spec-kit/community/walkthroughs.html">[61]</a>、<a href="https://github.com/github/spec-kit/discussions/386">[68]</a></sup>                                                   | [Spec Kit Community Walkthroughs](https://github.github.com/spec-kit/community/walkthroughs.html)            |

## 10. 参考来源（93）

> 即 Sources & References，共 93 条。

- \[1\] [spec-kit/docs/how-to/persisting-specs.md at main - GitHub](https://github.com/github/spec-kit/blob/main/docs/how-to/persisting-specs.md/)
- \[2\] [github.github.com](https://github.github.com/spec-kit/how-to/persisting-specs.html)
- \[3\] [\[Extension\]: Add Spec Flow-Forward · Issue #5729 · github/spec-kit](https://github.com/github/spec-kit/issues/5729)
- \[4\] [How to Adopt Spec Kit in a Complex Brownfield Microservices](https://github.com/github/spec-kit/discussions/5018)
- \[5\] [specroot.io](https://specroot.io/notes/spec-first-spec-anchored-spec-as-source/)
- \[6\] [How to adopt Spec Kit in an existing project - GitHub Pages](https://github.github.com/spec-kit/how-to/existing-projects.html)
- \[7\] [github.github.com](https://github.github.com/spec-kit/how-to/contract-driven-development.html)
- \[8\] [spec-kit.atomgit.com](https://spec-kit.atomgit.com/en/how-to/spec-of-specs.html)
- \[9\] [Effective context engineering for AI agents - Anthropic](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents)
- \[10\] [Preventing agent from using certain files or directories - Cursor Forum](https://forum.cursor.com/t/preventing-agent-from-using-certain-files-or-directories/171212)
- \[11\] [Should we really retain all the generated artifacts indefinitely in](https://github.com/github/spec-kit/discussions/5294)
- \[12\] [What Is Spec-Driven Development? Tools and Evidence (2026)](https://www.taskade.com/blog/spec-driven-development)
- \[13\] [Core flow-back step for drift where the code is ahead of the spec](https://github.com/github/spec-kit/issues/4940)
- \[14\] [What Is a Living Spec? Product Requirements for AI Coding | Manyfast](https://manyfast.io/en/blog/living-spec-product-requirements)
- \[15\] [Spec-Driven Development as Prescribed and as Practiced - arXiv](https://arxiv.org/html/2608.25202v5)
- \[16\] [Research Index - John Young](https://jyoung.dev/research/)
- \[17\] [SpecPath: Testing Coding Agents Across Contract-Equivalent](https://arxiv.org/abs/2608.09799)
- \[18\] [SpecPath: Testing Coding Agents Across Contract-Equivalent](https://arxiv.org/html/2608.09799v1)
- \[19\] [Spec Kit flow-forward: the old spec still says 409 - YouTube](https://www.youtube.com/shorts/JabWurhSCQk)
- \[20\] [agileailabs.com](https://agileailabs.com/what-is-spec-driven-development.html)
- \[21\] [A Study of 88,052 Pull Requests Found Specs Don't Reduce Defects](https://medium.com/@squalliahmed/a-study-of-88-052-pull-requests-found-specs-dont-reduce-defects-business-analysts-know-why-d78bc35a8982)
- \[22\] [Spec-Driven Development: Why the Spec Matters More Than Code](https://www.arrowhitech.com/market-insight/spec-driven-development/)
- \[23\] [Eliciting and Mitigating Specification Satisficing in Coding Agents](https://arxiv.org/html/2611.16289)
- \[24\] [Your AI Understood the Task. It Still Cut Corners. - YouTube](https://www.youtube.com/watch?v=UILHHWztjSw)
- \[25\] [Spec Kit Documentation - GitHub Pages](https://github.github.com/spec-kit/)
- \[26\] [GitHub Spec Kit 1.0 from a practitioner - Felipe Fontoura](https://felipefontoura.com/articles/github-spec-kit/)
- \[27\] [Spec-Driven Development (SDD): What It Is and How It Works in 2026](https://codemyspec.com/blog/spec-driven-development)
- \[28\] [Spec Kit cheat sheet - GitHub Pages](https://github.github.com/spec-kit/cheat-sheet.html)
- \[29\] [Releases · github/spec-kit](https://github.com/github/spec-kit/releases)
- \[30\] [speckit-companion.dev](https://speckit-companion.dev/docs/steps/)
- \[31\] [github.github.com](https://github.github.com/spec-kit/how-to/evolving-specs.html)
- \[32\] [github/spec-kit: Toolkit to help you get started with SDD or any other](https://github.com/github/spec-kit)
- \[33\] [Spec-Driven Development in the Age of AI - Codalio](https://codalio.com/blog/spec-driven-development-in-the-age/)
- \[34\] [Agentic SDD | Spec Kit Documentation - GitHub Pages](https://github.github.com/spec-kit/reference/agentic-sdd.html)
- \[35\] [Spec-Driven Development Quickstart | Spec Kit Documentation](https://github.github.com/spec-kit/quickstart.html)
- \[36\] [manorrock.com](https://www.manorrock.com/blog/2026/07/02/spec_kit_process.html)
- \[37\] [Upgrade Guide | Spec Kit Documentation - GitHub Pages](https://github.github.com/spec-kit/upgrade.html)
- \[38\] [A spec-kit demo showing how to extend a brownfield ASP.NET CMS](https://github.com/mnriem/spec-kit-aspnet-brownfield-demo)
- \[39\] [\[Extension Proposal\] Brownfield Bootstrap: SDD Workflow ... - GitHub](https://github.com/github/spec-kit/issues/1436)
- \[40\] [Recommended approach for brownfield development · github spec-kit](https://github.com/github/spec-kit/discussions/331)
- \[41\] [Refactoring specs how to? · github spec-kit · Discussion #4640](https://github.com/github/spec-kit/discussions/4640)
- \[42\] [GitHub Spec Kit: A Guide to Spec-Driven AI Development | sph.sh](https://sph.sh/en/posts/github-speckit-ai-specification-framework/)
- \[43\] [Techshipped.Studio - YouTube](https://m.youtube.com/@Techshipped.Studio-b7q/videos)
- \[44\] [GitHub Spec Kit: How It Works and When to Use It (2026)](https://codemyspec.com/blog/github-spec-kit-guide)
- \[45\] [How to implement complex features in bounded runs - GitHub Pages](https://github.github.com/spec-kit/how-to/complex-features.html)
- \[46\] [raw.githubusercontent.com](https://raw.githubusercontent.com/github/spec-kit/main/templates/spec-template.md)
- \[47\] [Spec-Driven Development With AI Agents: A Template That Works](https://www.dainemawer.com/spec-driven-development)
- \[48\] [diffox.ai](https://diffox.ai/blog/spec-driven-development)
- \[49\] [All settings - Claude Code Docs](https://code.claude.com/docs/en/settings-reference)
- \[50\] [Understanding Spec-Driven-Development: Kiro, spec-kit, and Tessl](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html)
- \[51\] [Environment variables | Spec Kit Documentation - GitHub Pages](https://github.github.com/spec-kit/env-vars.html)
- \[52\] [jensfehrmann.de](https://jensfehrmann.de/en/blog/agentic-coding-starter-kit-brownfield-proof/)
- \[53\] [Effective Context Engineering for AI Agents - DEV Community](https://dev.to/techstuff/effective-context-engineering-for-ai-agents-4n6b)
- \[54\] [Context Rot: How Increasing Input Tokens Impacts LLM Performance](https://www.youtube.com/watch?v=TUjQuC4ugak)
- \[55\] [Constraining Claude? | by Martin Larsson | Kantega - Medium](https://medium.com/kantega/constraining-claude-514a7eed9fc7)
- \[56\] [Make your AI coding assistant faster and safer with ".cursorignore" file](https://techhub.iodigital.com/articles/cursorignore-file)
- \[57\] [CodeMySpec vs OpenSpec: What Each Is, and Our Eval Data](https://codemyspec.com/blog/codemyspec-vs-openspec)
- \[58\] [Vishal Khondre | Techshipped - YouTube](https://www.youtube.com/@vishal.khondre)
- \[59\] [GitHub Spec-Kit's 3 Persistence Models Explained - YouTube](https://www.youtube.com/watch?v=XdVWr1lqMKg)
- \[60\] [techshippedstudio-glitch/bookmarks-api: bookmarks-api ... - GitHub](https://github.com/techshippedstudio-glitch/bookmarks-api)
- \[61\] [github.github.com](https://github.github.com/spec-kit/community/walkthroughs.html)
- \[62\] [README.ko.md - spec-kit-flow-forward - GitHub](https://github.com/solve-for-x-labs/spec-kit-flow-forward/blob/main/README.ko.md)
- \[63\] [Spec-Driven Development with Coding Agents - DeepLearning.AI](https://www.deeplearning.ai/courses/spec-driven-development-with-coding-agents)
- \[64\] [GitHub - https-deeplearning-ai/sc-spec-driven-development-files: All](https://github.com/https-deeplearning-ai/sc-spec-driven-development-files)
- \[65\] [Spec-Driven Development with Coding Agents - AI Courses](https://ai-courses.org/courses/deeplearningai-spec-driven-development)
- \[66\] [Get Started with Spec-Driven Development and GitHub Spec Kit](https://learn.microsoft.com/en-us/training/modules/spec-driven-development-github-spec-kit-greenfield-intro/)
- \[67\] [How to | Spec Kit Documentation - GitHub Pages](https://github.github.com/spec-kit/how-to/index.html)
- \[68\] [Add Examples of Using Spec-Kit for Refactoring Existing Projects #386](https://github.com/github/spec-kit/discussions/386)
- \[69\] [A spec-kit demo showing how to extend a brownfield Jakarta EE](https://github.com/mnriem/spec-kit-java-brownfield-demo)
- \[70\] [A spec-kit demo showing how to extend a brownfield Go ... - GitHub](https://github.com/mnriem/spec-kit-go-brownfield-demo)
- \[71\] [A spec-kit demo showing how to build an LLM Performance ... - GitHub](https://github.com/mnriem/spec-kit-spring-react-demo)
- \[72\] [A spec-kit demo showing how to build a .NET CLI tool from ... - GitHub](https://github.com/mnriem/spec-kit-dotnet-cli-demo)
- \[73\] [mnriem/spec-kit-copilot-plugin-demo - GitHub](https://github.com/mnriem/spec-kit-copilot-plugin-demo)
- \[74\] [mnriem/spec-kit-pirate-speak-preset-demo - GitHub](https://github.com/mnriem/spec-kit-pirate-speak-preset-demo)
- \[75\] [Actions · mnriem/spec-kit-aide-extension-demo - GitHub](https://github.com/mnriem/spec-kit-aide-extension-demo/actions)
- \[76\] [README.md - IBM/iac-spec-kit - GitHub](https://github.com/IBM/iac-spec-kit/blob/main/README.md)
- \[77\] [Spec-Driven Development with spec-kit - Matsen](https://matsen.fhcrc.org/general/2026/02/10/spec-kit-walkthrough.html)
- \[78\] [spec-kit/templates/commands/constitution.md at main · github/spec-kit · GitHub](https://github.com/github/spec-kit/blob/main/templates/commands/constitution.md)
- \[79\] [\[Spec Kit Part 3\] Constitution — Imprinting Your Team's Principles on the AI](https://data-dynamics.io/en/blog/spec-kit-constitution)
- \[80\] [spec-kit-flow-forward/extension.yml at v0.1.0 · solve-for-x-labs/spec-kit-flow-forward · GitHub](https://github.com/solve-for-x-labs/spec-kit-flow-forward/blob/v0.1.0/extension.yml)
- \[81\] [spec-kit-flow-forward/commands/check.md at main · solve-for-x-labs/spec-kit-flow-forward · GitHub](https://github.com/solve-for-x-labs/spec-kit-flow-forward/blob/main/commands/check.md)
- \[82\] [spec-kit/presets/lean at main · github/spec-kit - GitHub](https://github.com/github/spec-kit/tree/main/presets/lean)
- \[83\] [Presets | Spec Kit Documentation - GitHub Pages](https://github.github.com/spec-kit/presets/overview.html)
- \[84\] [GitHub Spec Kit Ships an 18,799-Token Workflow. One Preset Collapses It to 863. - Chew Loong Nian](https://medium.com/@chewloongnian/github-spec-kit-ships-an-18-799-token-workflow-one-preset-collapses-it-to-863-b38211e85f44)
- \[85\] [GitHub Spec Kit's Preset Collapses an Agentic Workflow to 863 Tokens - Fuller-Smith](https://www.fuller-smith.co.uk/news/20260913githubspeckitspresetscollapseanagenticworkflowto863tokens/)
- \[86\] [Benchmarking spec-kit presets — how are you measuring quality? · github/spec-kit Discussion #2355](https://github.com/github/spec-kit/discussions/2355)
- \[87\] [agentic_evaluator/datasets/tasks/speckit-bench/README.md - 57blocks - GitHub](https://github.com/57blocks/agentic_evaluator/blob/main/datasets/tasks/speckit-bench/README.md)
- \[88\] [feat: add bundled lean preset with minimal workflow commands · github/spec-kit PR #2161](https://github.com/github/spec-kit/pull/2161)
- \[89\] [Deterministic HookExecutor bridge via user_prompt_submit runtime events (for lean and custom presets) · github/spec-kit Discussion #5527](https://github.com/github/spec-kit/discussions/5527)
- \[90\] [\[Bug\]: SpecKit implementation differ from spec/data-model ... · Issue #4383 · github/spec-kit](https://github.com/github/spec-kit/issues/4383)
- \[91\] [Standardize the Gate, Not the Framework - Quevin](https://www.quevin.ai/blog/2026-11-14-standardize-the-gate-not-the-framework)
- \[92\] [spec-kit/newsletters/2026-June.md at main · github/spec-kit - GitHub](https://github.com/github/spec-kit/blob/main/newsletters/2026-June.md)
- \[93\] [JF Agentic Coding Starter Kit - GitHub](https://github.com/jensfehrmann/jf-agentic-coding-starter-kit)
