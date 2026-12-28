---
layout: post
title: "Spaceship IDE：把 AI 交互做成飞船驾驶舱——拖旋钮回退文本、锁定注意力、调节紧张感与节奏来影响续写"
categories: [tool]
description: "Spaceship IDE 是探索「与 LLM 实时交互」的网页原型（MIT，1.4k Star）：拖动旋钮操控 AI 续写故事，支持拖回退并重新生成、锁定 AI 重点关注的词句、调节紧张感/节奏等维度；提出四大交互范式——关注度监视器、注意力锁定、未来向量转向、实时重生成。可在线试玩，带自己的 Cerebras/Gemini key 可跑真。"
tags:
  - spaceship-ide
  - llm-interaction
  - prototype
  - ai-ux
  - generative-ui
---

## 一句话结论

Spaceship IDE 是一个**探索「与 LLM 实时交互」的网页原型**（MIT，约 1.4k Star，作者 Chuanqi Sun / MIT Media Lab）：**像飞船驾驶员一样操控你的想法**——**拖动旋钮**让 AI 续写故事；**往回拖即可回退并重新生成**、可**锁定 AI 重点关注的词句**、可**调节紧张感、节奏等维度**来影响后续内容。它不是写作软件，而是一个关于「当 LLM 能到 60 FPS 交互时，人该怎么和它一起想」的猜想演示。

## 它是什么

| 项目 | 说明 |
|---|---|
| 项目 | chuanqisun / spaceship（Spaceship IDE） |
| 定位 | 与 LLM 实时交互的网页原型 / 概念演示 |
| 许可证 | MIT |
| 语言 | HTML / TypeScript（Vite） |
| 热度 | 约 1,367 Star / 157 Fork |
| 在线试玩 | chuanqisun.github.io/spaceship/（可填自己的 Cerebras、Gemini API key 跑真） |
| 创建时间 | 2026-11-16，最近推送 2026-12-13 |

**核心猜想（原文）**：不久的将来，LLM 与决策模型会达到 **60 FPS 的交互**——那时会解锁什么新的交互范式？

## 四个交互概念

| 概念 | 说明 |
|---|---|
| **Focus monitor（关注度监视器）** | 能不能可视化 LLM 正在关注什么，并用它来引导人的注意力投向重要之处？ |
| **Attention lock（注意力锁定）** | 能不能强制 LLM 更关注某些词句，从而影响它的后续行为？ |
| **Future Vector Steering（未来向量转向）** | 能不能把任务分解成特征向量、各自独立调节、再重新组合，从而影响即将到来的文本？ |
| **Realtime re-generation（实时重生成）** | 当文本生成又快又便宜时，能不能靠「拖动」探索不同的未来？ |

配图 GIF 演示了这几个概念的实际样子（focus-monitor / attention-lock / future-steering / realtime-regeneration）。

## 试玩与风险提示

- 打开 **github.io/spaceship** 有模拟器（simulator）模式；也可选 **live 模式**填自己的 **Cerebras** 和 **Gemini** API key 跑真；
- **Key 只存在你的浏览器 localStorage 里**——官方原文提醒：**自担风险（at your own risk）**。

## 设计过程（作者自述）

- 用 **Claude Code** 做了大部分实现，但 UI/UX 始终亲自把关；
- 用「interactive style swatches」方法迭代：让 AI 给多样设计选项、自己反馈、再迭代——设计中间产物在 `extra/style-1.html`；
- 为了实现实时体验，用了**激进的推测生成（aggressive speculative generation）+ 基于用户交互的缓存失效管理**——例如主旋钮往回拖时，要清空未来文本并取消在途请求。作者说这类判断很多，「Claude 没能一次做对」。

## 理论背景与社区

- 作者当前专注「帮助人类实时塑造想法的系统」，是他在 MIT Media Lab 的 thesis 的一小步（语义系统与符号系统如何耦合以增强创造力、能动性与手艺的乐趣）；
- **社区衍生**：Spaceship Writer（VS Code 扩展，未来向量转向的独立实现）、Spaceship Lime（浏览器内调节本地模型）、Story Pilot（提炼的设计模式）、Orbital Strike（受它启发的 DJ 系统）；
- 引用方式：仓库有 CITATION.cff（bibtex）。

## 适合谁 / 不适合谁

**适合**：对 **AI 交互设计 / 生成式 UI / 实时 Agent 体验**感兴趣的产品与研究者；想找「旋钮式控制 LLM」灵感的设计师与前端；写论文要引用交互范式的人（有 citation）；想抄这个模式做自己玩具的人（MIT 可自由用）。

**不适合**：想要**现成写作工具**的人（它是原型，不是产品）；不愿提供 API key 的用户（live 模式需自配 Cerebras/Gemini，key 存在浏览器）；需要稳定功能、长期维护的人（0 issue、最近推送 2026-12-13，是研究向项目）；期待「拖完就写出好文章」的人（演示焦点是交互，不是文本质量）。

## 项目现状

| 指标 | 值 |
|---|---|
| 仓库 | `chuanqisun/spaceship`，HTML/TypeScript |
| Star / Fork | 约 1,367 / 157 |
| 许可证 | MIT |
| 创建时间 | 2026-11-16，最近推送 2026-12-13 |
| 开放 issue | 0 |

## 结语

Spaceship IDE 的价值不在「做出一款写作 App」，而在把一个问题摊开看：**如果模型快到可以实时交互，人与 AI 的界面该长什么样？** 它的四个答案——关注度可视化、注意力锁定、可分解的向量转向、可拖动的实时重生成——都配了能玩的原型和 GIF 演示，连实现取舍（推测生成、缓存失效）和设计方法（style swatches）也写在了 README 里。

想找灵感：**先看 README 的四个 GIF → 在线试模拟器 → 有兴趣再填自己的 key 跑 live**。

## 参考资料

- 仓库：<https://github.com/chuanqisun/spaceship>
- 在线试玩：<https://chuanqisun.github.io/spaceship/>
- 设计过程：<https://chuanqisun.github.io/spaceship/extra/style-1.html>
- 作者 thesis：<https://code.chuanqisun.com/master-thesis/>

来源字段：2026-12-28 ｜ GitHub 仓库与 README｜ https://github.com/chuanqisun/spaceship ｜ Spaceship IDE 介绍：探索与 LLM 实时交互的网页原型，拖旋钮操控续写/回退/注意力锁定/向量转向，提出四大交互范式，可在线试玩（Cerebras/Gemini key 自配）；MIT｜ 适合 AI 交互设计与研究者；文中不含实现机制细节。
