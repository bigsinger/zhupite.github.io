---
layout: post
title: "The Agency（agency-agents）：284 个 AI 专家角色库——给 Claude Code、Cursor、Codex 装上「一家公司」"
categories: [tool]
description: "The Agency（agency-agents）是 284 个 AI agent 专家角色的开源合集（MIT，17.8 万 Star）：每个角色有专属人格、任务流程、代码级交付物与成功指标，按部门（Engineering、Security 等）组织；支持 Claude Code、Cursor、Codex、Gemini CLI 等 15+ 工具一键安装，另有原生桌面 App 浏览与更新。"
tags:
  - agency-agents
  - ai-agents
  - claude-code
  - cursor
  - prompt-roles
---

## 一句话结论

The Agency（agency-agents）是一个**巨大的 AI 专家角色库**（MIT，约 **17.8 万 Star**）：**284 个 agent 人格**，从 Frontend Developer、Backend Architect 到 Reddit 社区运营、Whimsy Injector、Reality Checker——每个都是**有独特声音、工作流程、代码级交付物和成功指标**的「专家」，按部门（Engineering、Security 等）组织。用一个脚本或原生桌面 App，一键装进 Claude Code、Cursor、Codex、Gemini CLI 等 15+ 工具。

## 它是什么

| 项目 | 说明 |
|---|---|
| 项目 | msitarzewski / agency-agents（The Agency） |
| 定位 | AI agent 专家角色库（agent personalities collection） |
| 许可证 | MIT |
| 热度 | 约 **178,472 Star / 29,193 Fork** |
| 规模 | **284 个 agent**，多个 division（Engineering、Security 等） |
| 创建时间 | 2025-10-13，当日仍有推送（Shell 为主） |
| 配套 App | Agency Agents 桌面 App（macOS / Linux / Windows，可浏览全 roster 并一键安装） |

**每个 agent 不是通用提示词模板**，而是包含：身份与人格 / 核心使命与工作流 / 技术交付物（带代码示例）/ 成功指标与沟通风格。来源：一个 Reddit 线程 + 数月迭代。

## 安装方式（四种）

| 方式 | 做法 |
|---|---|
| **① 桌面 App（推荐）** | Agency Agents 原生 App 浏览全部 roster → 一键装进 Claude Code、Cursor、Codex、Gemini、Osaurus 等，并自动更新；macOS 可 `brew install --cask msitarzewski/agency-agents/agency-agents` |
| **② Claude Code** | `./scripts/install.sh --tool claude-code`；或手动 `cp engineering/*.md ~/.claude/agents/`；然后「Hey Claude, activate Frontend Developer mode…」 |
| **③ 当参考** | 直接读 `engineering/…md` 等文件，按需复制改编 |
| **④ 其他工具** | `./scripts/convert.sh` 生成集成文件 → `./scripts/install.sh`（交互，自动探测已装工具）或 `--tool <name>` 指定 |

**支持的集成**：GitHub Copilot、Antigravity、Gemini CLI、OpenCode、OpenClaw、Cursor、Aider、Windsurf、Kimi Code、Codex、Osaurus、Hermes、Mistral Vibe、DeepSeek Harness、Trae。

## 选择性安装（不用全装 284 个）

```bash
./scripts/install.sh                                    # 交互向导：选工具 + 选 team
./scripts/install.sh --tool claude-code --division engineering,security
./scripts/install.sh --tool cursor --agent frontend-developer,ui-designer
./scripts/install.sh --list teams                       # 看每个 team 有多少 agent
./scripts/install.sh --tool opencode --division engineering --dry-run
```

- `--agent` / `--agents-file` 接受 slug、显示名或不带 .md 的文件名（与 runbook 的 roster 一致）；
- `strategy/runbooks.json` 里有现成的团队名册（如 startup-mvp），可导出成 `team.txt` 一次装好；
- **OpenCode 注意**：其运行时只注册约 119 个 agent、多出的会静默丢弃（上游 bug）——用 `--division` 装子集，安装器超限时会警告。

## 多语言与社区

多语言分支由社区维护：pt-BR、ru、id、ar、ko、ja-JP（281 日本本地化 agent + 97 日本原创 + 27 workflows）、vi-VN 等。社区在 GitHub Discussions / Issues / r/ClaudeAI / X #TheAgency。

## 适合谁 / 不适合谁

**适合**：用 Claude Code/Cursor/Codex 等编程 Agent、想让每个会话有「专家视角」的开发者（前端、后端、DevOps、安全、网络工程师都有）；想给团队铺一套标准角色 prompt 的人（按 division 选择性安装 + runbook 名册）；学习「怎么把 agent 人格写成可交付工作流」的人；想在多个 Agent 工具间复用同一套角色的团队（convert.sh 生成各工具格式）。

**不适合**：**不想多装任何东西的极简用户**（它需要安装脚本或 App 往工具里写文件）；期待「装上就自动变团队」的人（仍需在会话里点名激活某个 agent）；只需要一两个通用提示词的人（284 个里挑反而增加选择成本）；对 agent 输出质量有强合规要求的企业（角色是社区写的、质量参差，297 个开放 issue 可窥）；对 MIT 以外的素材版权有要求的商业场景（README 声明 MIT，使用第三方素材需自行核对）。

## 项目现状

| 指标 | 值 |
|---|---|
| 仓库 | `msitarzewski/agency-agents`，Shell 为主 |
| Star / Fork | 约 178,472 / 29,193 |
| 许可证 | MIT |
| 规模 | 284 agents、多个 division、runbooks |
| 创建时间 | 2025-10-13，当日仍有推送 |
| 开放 issue | 297 |

## 结语

The Agency 把「AI 助手」从「一个通用对话窗口」变成「**可以点名召集的一支专家团队**」：284 个角色、每个都带着人格、流程、交付物与指标，还按部门编好了建制；一条脚本（或桌面 App）装进你常用的 Agent 工具，按 division 挑你就需要的那几个。

上手路径：**先看 roster 挑一个角色（如 Frontend Developer）→ `./scripts/install.sh --tool claude-code --agent frontend-developer` → 在会话里 activate 它**。

## 参考资料

- 仓库：<https://github.com/msitarzewski/agency-agents>
- 桌面 App：<https://agencyagents.app/>
- App Releases：<https://github.com/msitarzewski/agency-agents-app/releases>
- 社区：<https://github.com/msitarzewski/agency-agents/discussions>

来源字段：2026-12-28 ｜ GitHub 仓库与 README｜ https://github.com/msitarzewski/agency-agents ｜ The Agency 介绍：284 个 AI agent 专家角色库（MIT，17.8 万 Star），按部门组织，支持 Claude Code/Cursor/Codex/Gemini CLI 等 15+ 工具安装，含原生桌面 App、runbooks 与多语言分支｜ 适合想给编程 Agent 增加专家角色的开发者与团队；文中不含各 agent 提示词内容。
