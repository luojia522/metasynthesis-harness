# metasynthesis-harness · 综合集成 Harness（人机结合治理层）

![banner](assets/banner.png)

> Agent = Model + Harness + **治理**。
> 模型会换代，Harness 会演进，治理不变——三代同堂，治理为最寿层。
>
> Agent = Model + Harness + **Governance**. Models rotate, harnesses evolve; governance endures.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-0.1.0-blue.svg)](https://github.com/luojia522/metasynthesis-harness)
[![Runtime](https://img.shields.io/badge/runtime-agnostic-brightgreen.svg)](#接入adoption)
[![Sibling](https://img.shields.io/badge/sibling-context--handoff-6f42c1.svg)](https://github.com/luojia522/context-handoff)

[English summary below](#english-summary)

## 这是什么

一个**载体无关的 harness 治理层规范**——不是又一个 agent 框架，而是挂在任何框架之上的一层「治理」。

2026 年的生态现实：harness 工程底座已被大厂开源到极致（DeepSeek 的 DSH、各家 runtime 层出不穷），但**治理层无人做**——谁来下判断、事实凭什么可信、断了怎么接、改了谁负责。插件市场一周千件地长，长的全是「器官」，没有「神经系统」。

本仓是我们在一套真实运行的人机结合系统里实证长出的治理层，整理为四条规约＋四件模板＋三侧接入指引。它不替你选底座——它让任何底座变得**可审计、可交接、裁决在人**。

## 我们理解的 Harness（五层）

| 层 | 器官 | 谁在做 | 状态 |
|---|---|---|---|
| 工具 | 手 | 所有框架 | 极成熟 |
| 记忆 | 会话／存档 | 所有框架 | 成熟但易丢 |
| 节律 | 定时／触发 | 多数框架 | 成熟 |
| 闸门 | 审批／权限 | 少数框架 | 薄弱 |
| **治理** | **口径／呈裁／账本／交接** | **本仓** | **空位** |

治理层四问：**凭什么信（口径）、谁来裁（呈裁）、做过什么（账本）、断了怎么接（交接）**——分别对应本仓 protocols/ 下四条规约。

## 四条规约（protocols/）

1. **[交接规约](protocols/01-handoff.md)**：交五栏（当前口令／勿重做／勿 reopen／工具链／缺口）＋接四步＋**回读验收对物证不对自述**——让协作活过压缩与冷启动。
2. **[口径规约](protocols/02-evidence-grading.md)**：每条材料标成色（甲＝目验／乙＝转载待核／丙＝转引待原书）；未核标【待核】，**【待核】不得进入论据链**；每份呈裁稿必带方法声明。
3. **[呈裁规约](protocols/03-arbitration.md)**：呈裁不替裁——判断、取舍、定性之处拟稿呈人裁定；写入闸永在人侧；禁裁清单不得外包给任何 harness 厂商。
4. **[账本规约](protocols/04-ledger.md)**：出入库登记簿＋版本谱系＋压缩观测立档——一切状态可由事件序列重建（与事件溯源同构，跨域互证）。

## 四件模板（templates/）

接续现场笔记／出入库登记簿／装机清单／方法声明——复制即用，格式即纪律。

## 接入（adoption/）

- **[DeepSeek Harness（DSH）](adoption/deepseek-harness.md)**：治理层作为插件集挂入——approval 策略对位写入闸、telemetry 消费对位能效账、事件溯源流对位登记簿物证源。
- **[Kimi](adoption/kimi.md)**：以 skills 形态装载；姊妹仓 [context-handoff](https://github.com/luojia522/context-handoff) 即交接规约的 Kimi 原生实现。
- **[任意 LLM](adoption/any-llm.md)**：一段可粘贴的系统提示词，把四条规约注入任何对话。

## 方法论谱系

钱学森「人·机结合，以人为主」从定性到定量综合集成法：机器体系供给证据与计算，专家体系执掌判别与裁定。本仓是该思想在 AI agent 工程时代的治理层落地——**人掌无（判断／取舍／定性），机掌有（证据／计算／格式）**。

## English summary

**metasynthesis-harness** is a runtime-agnostic *governance layer* for AI agent harnesses. The formula: **Agent = Model + Harness + Governance**. Open-source harnesses (DeepSeek's DSH and peers) have industrialized tools, memory, scheduling, and gates — but nobody ships governance: who decides, what makes a fact trustworthy, what actually happened, and how work survives a context reset. This repo packages a battle-tested governance layer as four protocols — **handoff** (five-section field notes + four-step intake + artifact-over-narration verification), **evidence grading** (every claim carries a grade; unverified claims never enter argument chains; every deliverable ships a method statement), **arbitration** (the AI drafts, the human decides; write-gates never leave human hands), and **ledger** (append-only registries, version genealogies, compression observation logs) — plus four copy-ready templates and adoption guides for DSH, Kimi, and any LLM via a paste-ready system-prompt excerpt. Rooted in Qian Xuesen's metasynthesis: machines supply evidence and computation; humans hold judgment and arbitration.

## License

MIT © 潘罗嘉 (luojia522)
