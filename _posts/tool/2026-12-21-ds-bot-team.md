---
layout: post
title: "DS Bot：把 DeepSeek Harness 变成一支 Bot 团队——常驻角色、群聊协作、直连 Claude Code 等 24 种 CLI"
categories: [tool]
description: "DS Bot 是构建在 DeepSeek Harness（DSH）上的开源 Bot 团队系统（Apache-2.0）：桌面 App 或 DSH 插件形态。主 Bot 'Chief' 一句话建团队，每个 Bot 是长驻身份+单连续会话，支持群聊/并行任务/私有 Bot，还能把本机 Claude Code、Codex、Cursor 等 24 种编码 CLI 直接接成 Bot。"
tags:
  - DS Bot
  - DeepSeek Harness
  - AI 团队
  - 多 Agent
  - 工具介绍
---

> **⚠️ 定位声明（官方原文）**：DS Bot 是**独立的社区项目，不是 DeepSeek 官方产品**，与 DeepSeek 无隶属、背书或赞助关系；"DeepSeek" 等名称仅用于说明它兼容什么。Bot 使用你自己的模型额度，会在你要求时读写文件、执行命令——**重要操作请自己复核**。

## 一句话结论

DS Bot 是构建在 **DeepSeek Harness（DSH）** 之上的开源"Bot 团队"系统（Apache-2.0，约 10.8k Star）：把 DSH 从"一个助手"变成"一支常驻的 Bot 团队"。桌面 App 或 DSH 插件形态，**跟主 Bot "Chief" 说一句话，它就帮你把团队和群聊搭好**；每个 Bot 是长驻身份、单一连续会话；还能把本机的 Claude Code、Codex、Cursor 等 24 种编码 CLI 直接接成团队一员。

## 它是什么

| 项目 | 说明 |
|---|---|
| 项目 | Fei-Craft / DS-Bot（dsbot.app） |
| 定位 | 基于 DeepSeek Harness 的长驻 Bot 团队系统 |
| 形态 | 独立桌面 App（Windows/macOS/Linux）+ DSH 插件 + Docker + 移动端 |
| 许可证 | Apache-2.0 |
| 当前版本 | v0.4.15（2026-12-20） |
| 热度 | 约 10,845 Star / 1,122 Fork |
| 创建时间 | 2026-10-07（新项目，59 个 Release，迭代极快） |

## 安装（三选一）

| 方式 | 做法 |
|---|---|
| 桌面 App | 从 dsbot.app 或 Releases 下载对应平台包，**自带固定版 DSH 无需预装**；打开后在 Settings 配置模型（可复制 DSH 现有 Bot 团队） |
| DSH 插件 | DSH Desktop 侧栏 **Plugins → Add plugin → `ds-bot`**（国内把 Registry 设为大陆镜像）；DSH Web 用 `npx @deepseek-ai/dsh@0.2.2-rc.5 plugin --profile web add ds-bot` |
| Docker | 见 `docker/README.md`（NAS/Linux 服务器） |

未签名提示：Windows 选 **More info → Run anyway**；macOS 在 **系统设置 → 隐私与安全性 → 仍要打开**。

## 核心概念

| 概念 | 说明 |
|---|---|
| **Main Bot（Chief）** | 你的"主管"，有创建和管理其他 Bot 与群聊的特权（只有你能删 Bot 或改 Main Bot 身份）；新团队默认叫 Chief，跟它说话即可搭建团队 |
| **Bot** | 长驻身份 + **一条连续会话**（没有会话列表、不用手动切换）；上下文满了自动浓缩或滚动到新 part，旧历史仍可读可搜；每个 Bot 有自己的模型/思考级别/指令/工作目录/权限预设 |
| **群聊** | 每个群有 admin 默认应答；消息里 `@Name` 直接点名成员（点名多个成员**并行执行**并汇报进度）；群共享记忆、工作目录、任务板与待办；大项目可用 **`/goal`**：admin 和你对齐完成标准、分阶段、验收证据后再推进 |
| **Private Bot** | 开 Private 后单独工作目录，其他 Bot 读不到它的目录/记忆/历史；对外发消息或写目录外文件需你批准；删了也受保护直到你手动释放 |
| **本地 Agent** | 把本机已装的编码 CLI **直接接成 Bot**：Claude Code、Codex CLI、Cursor CLI、GitHub Copilot、Devin CLI、OpenCode、Gemini CLI、Qwen Code 等 **24 种内置 CLI + 自定义 CLI**；用 CLI 自己的登录/模型/工具，同时参与私聊、群聊、交接与记忆 |

常用指令：`/new-part`（清上下文开新 part，群聊可重置所有闲置成员）、`/scheduled-task`（定时任务）、`/side`（旁路提问）、`/goal`（群目标流程）、`delegate_work`（群内派活）、`post_to_group`（群外发消息）。

## 设置与界面

- **⌘K / Ctrl+K** 全局搜索：跳到任意设置、Bot、群聊或模型；
- 设置项分区：Account / General & Appearance（8 种 UI 语言、主题）/ Models（Providers·本地 Agent·Bot 模型）/ Team（Bot·群聊·定时任务）/ Connect（连接器·IM·Phone·API）/ Tools（Computer use·Browser·Secrets·Web search）/ Plugins；
- 桌面 App 可登录 **ChatGPT 或 SpaceXSI 计划**当 Bot 模型，无需 API Key（需 OS 安全存储）。

## 适合谁 / 不适合谁

**适合**：深度用 DSH 想要"多角色常驻团队"的人；想把本机多个编码 CLI（Claude Code/Codex/Cursor…）纳入统一团队编排、共享记忆与群聊的开发流；需要群聊式并行任务 + 定时任务 + 私有 Bot 隔离敏感工作的场景；愿意接受社区项目节奏（746 个开放 issue，但迭代极快）的用户。

**不适合**：没用 DSH 也不打算用的人（它是 DSH 的扩展而非替代）；需要官方背书与长期稳定 API 承诺的企业（明确非 DeepSeek 官方产品）；介意"Bot 读写文件/执行命令 + 模型供应商可见对话"的人（private 隔离也不是 OS 级沙箱）；大模型配额敏感的用户（Bot 用自己的额度，多 Bot 会显著耗 token）。

## 项目现状

| 指标 | 值 |
|---|---|
| 仓库 | `Fei-Craft/DS-Bot`，JavaScript |
| Star / Fork | 约 10,845 / 1,122 |
| 最新版本 | v0.4.15（2026-12-20） |
| 许可证 | Apache-2.0 |
| 平台产物 | Windows/macOS(arm+x64)/Linux(deb+AppImage)/Android APK/Docker |
| 创建时间 | 2026-10-07，当日仍有推送 |

## 结语

DS Bot 的核心主张：**AI 协作的单元不是"一次对话"，而是"一个常驻角色"**。长驻身份 + 连续会话 + 群聊 + 本地 CLI 直连，让它成为把零散 Agent 工具编排成"团队"的实用方案；而 "Chief 一句话建团队" 的入口和 ⌘K 全局跳转，让复杂度没有一开始就砸在脸上。

上手建议：**装桌面 App → 配置模型 → 跟 Chief 说"帮我建一个写手和一个程序员"→ 建个群把它们拉进来**。记住官方那句提醒：重要操作自己复核。

## 参考资料

- 仓库：<https://github.com/Fei-Craft/DS-Bot>
- 官网：<https://dsbot.app>
- 中文 README：<https://github.com/Fei-Craft/DS-Bot/blob/main/README.zh.md>
- DeepSeek Harness：<https://github.com/deepseek-ai/deepseek-harness>
- Releases：<https://github.com/Fei-Craft/DS-Bot/releases>

来源字段：2026-12-21｜GitHub 仓库、README 与 Release（v0.4.15，2026-12-20）｜https://github.com/Fei-Craft/DS-Bot ｜DS Bot 介绍：基于 DeepSeek Harness 的 Bot 团队系统，Chief 一句话建团队、长驻 Bot、群聊并行、私有 Bot、24 种本地编码 CLI 直连；Apache-2.0，非 DeepSeek 官方产品｜适合深度使用 DSH 并想要多角色协作团队的用户；本文不含内部实现细节。
