---
layout: post
title: "Claude Code Game Studios：说一句游戏想法，AI 提问、写简报、做出可玩的浏览器游戏"
categories: [tool]
description: "Claude Code Game Studios 是一个 MIT 的 Claude Code 工作流模板（49 个 AI Agent、75 个工作流技能）：你说一句游戏想法，它问一轮问题、写一页简报、构建一个可玩的浏览器游戏，再按你的要求改、分享、成长到正式项目。支持 Web/Godot/Unity/Unreal 引擎。"
tags:
  - Claude Code
  - AI 游戏开发
  - 游戏原型
  - 工作流
  - 工具介绍
---

> **定位说明**：本文只介绍 Claude Code Game Studios 是什么、工作流怎么走、怎么开始用，不深入实现细节。

## 一句话结论

Claude Code Game Studios 是给 **Claude Code 用的"游戏开发工作室"工作流模板**（MIT，44k Star）：你只说一句想法（"做一个钓鱼游戏，稀有鱼只在黄昏咬钩"），它**问一轮问题 → 写一页游戏简报 → 构建一个双击就能玩的浏览器游戏**，而且交付前会用无头浏览器跑一遍检查。之后继续让它改、让它分享、按一个功能一个功能地长成正式项目（Vite + TypeScript），也能切 Godot/Unity/Unreal。

## 它是什么

| 项目 | 说明 |
|---|---|
| 项目 | Donchitos / Claude-Code-Game-Studios |
| 定位 | Claude Code 的游戏开发工作流模板（不是引擎，是流程与技能） |
| 许可证 | MIT |
| 规模 | 49 个 AI Agent、75 个工作流技能、完整协调系统 |
| 当前状态 | 持续维护（106 个开放 issue，社区活跃） |
| 热度 | 约 43,905 Star / 5,826 Fork |
| 主开发平台 | Windows 10（Git Bash）；hooks/脚本在 macOS、Linux 也测试过 |

**一句话定位**：把 Claude Code 从"帮你写代码"变成"一个完整游戏工作室"——从一句话想法到可玩原型，再到可发布的正式项目。

## 工作流四步（/prototype 默认路径）

| 步骤 | 内容 |
|---|---|
| 1. 问一轮问题 | 按类型挑：塑造游戏的选择、手感、画面、难度、目标；每个问题带常用答案，"你选"即可；模糊想法会先给 2–3 个一句话 pitch 让你挑 |
| 2. 一页简报 | `design/game-brief.md`：保留你原话、画面、第一分钟、挑战、功能与"以后再说"清单；你可以改完再说 Build it |
| 3. 首个构建 | `prototypes/<name>/` 下的浏览器游戏，双击即开；**每个图形都绘制、不用 emoji 美术、不抄别的游戏、不能太简单**；可要求"medium 力度"以更省 |
| 4. 交付前检查 | 无头浏览器模拟按键：确认能打开、无报错、能响应；过小/重叠/出屏文字与卡屏一轮修掉；简报每一条都标记 built / missing / broken / not assessed；交接卡写明哪些通过、哪些还坏、哪些是猜的，结尾是"Not yet played by a person" |

交付后四条路径：

| 动作 | 说明 |
|---|---|
| 改 | 每次改动按你"要保留/要避免"的话检查；接受的改动是可回退的检查点；要调参就加一个带滑块的 tweak 面板 |
| 分享 | 生成无面板、无工作文件的干净副本，直接传 itch.io 或发链接 |
| 成长 | 变成正式 Web 项目（Vite + TypeScript、数值进数据文件、有测试与构建），**一次一个功能**：说下一个功能 → 构建 → 检查 → commit；每个功能后同一 seed 回放给你看变化 |
| 收尾 | `/cut` 建议砍什么 + 打磨清单 + 定一个发售日期 |

已有浏览器游戏？`/prototype --from <path>` 把它带进来，同样可以改和成长。

## 它被"实际验证"过什么（作者自述，未独立复现）

- **首构建**：三个游戏想法的盲测中，其问题生成的简报 3 次全胜手写简报；两种简报产出的 6 个游戏，测试者都说会继续做；
- **成长**：一个游戏从首构建经 6 个 story 长成"测试者愿意继续做"的项目——**只是 1 个案例，还不是规律**；
- **未验证**：引擎路线（Godot/Unity/Unreal）与"用设计文档深挖单一系统"都构建并通过了框架自检，但**没有做过上面那样的测试**。

游戏本身**刻意不放进仓库**：这是个模板，别人的游戏是你的仓库里的杂物，不是证据。

## 怎么开始

### 前置要求

| 依赖 | 用途 | 缺失影响 |
|---|---|---|
| Git | 克隆 | — |
| Claude Code | 工作流本体 | — |
| Python 3 | 读 `project.yaml` 驱动技能/hook | 缺了设置全部静默回退默认 |
| Bash | 跑所有 hook | Windows 缺了 hook 跳过、会话提示检查关闭 |
| Chrome/Edge/Chromium | 原型检查与截图 | 缺了这些检查标"未评估" |
| Node.js（推荐） | 成长成 Web 项目、three.js、web 引擎构建测试 | 缺了对应能力不可用 |
| jq（推荐） | hook 校验 | 缺了损失部分校验 |

Hook 对可选工具**优雅降级**，只有一个故意例外：提交含数据 JSON 而无 Python 时会被拦截。

### 四步上手

```bash
git clone https://github.com/Donchitos/Claude-Code-Game-Studios.git my-game
cd my-game
claude
```

在项目根目录（含 `CLAUDE.md` 与 `project.yaml` 的目录）开 Claude Code 会话——**在 `src/` 等子目录启动会跳过项目的 hooks、deny 规则与先问后做模式**。然后：

```
/start          # 问你在哪：做游戏/只有想法/有清晰设计/已有作品，引导到对应流程
/prototype 做一个钓鱼游戏，稀有鱼只在黄昏咬钩
```

其他入口：`/next-step`（下一步做什么）、`/brainstorm`（从零发散想法）、`/setup-engine godot 4.7`（先定引擎）、`/project-stage-detect`（分析现有项目）。

## 引擎支持

| 引擎 | `engine.name` | 代码根 | 说明 |
|---|---|---|---|
| Web | `Web` | `src/` | 新项目默认；可加 three.js / Phaser / PixiJS 起步 |
| Godot 4 | `Godot` | `src/` | GDScript、C# 或 GDExtension |
| Unity | `Unity` | `Assets/` | Unity 只编译 Assets/ 与 Packages/ |
| Unreal 5 | `Unreal` | `Source/<Module>/` | C++ 与 Blueprints |

`/setup-engine` 固定引擎版本并写参考文档；**未设引擎时先在浏览器里原型，玩过了再选引擎**。

## 配置

`project.yaml` 是唯一事实来源：引擎、命名约定、`modes` 块（流程重量）。最关键的是 **`modes.rigor`**：`minimal`（默认）/ `standard` / `full`——一个入口管六个旋钮（工作流要求、文档密度、QA 级别、story 粒度、评审 agent 数量、团队规模）。模板强调：**这是模板不是锁死的框架**，Agent、提示词、技能、规则、hooks 都可删改。

## 适合谁 / 不适合谁

**适合**：想用 AI 快速验证游戏点子、一周做出多个可玩原型的独立开发者；有 Claude Code 但不知道"怎么让它系统化干活"的人；想要"想法 → 简报 → 原型 → 正式项目"完整管线的团队；Game Jam 冲刺（盲测中简报质量高于手写的实验很加分）。

**不适合**：不用 Claude Code 的人（绑定 Anthropic CLI）；期待"零干预直接出正式游戏"的用户（它是工作流，不是许愿机，交付前那句 "Not yet played by a person" 就是态度）；对引擎路线要稳的团队（Godot/Unity/Unreal 路线作者自己说还没经过盲测）；纯 Windows 不用 Git Bash 的环境。

## 项目现状

| 指标 | 值 |
|---|---|
| 仓库 | `Donchitos/Claude-Code-Game-Studios`，Shell 为主 |
| Star / Fork | 约 43,905 / 5,826 |
| 许可证 | MIT |
| 创建时间 | 2026-02-12 |
| 最近推送 | 2026-11-09 |
| 开放 issue | 106 |

## 结语

这个项目的核心主张是：**游戏开发最难的部分不是写代码，而是把"一个想法"变成"一个明确可执行的东西"**——它把这一环做成了流程：先问清楚、写一页简报、构建、检查、交接卡说明"哪些通过、哪些还坏、哪些是猜的"。

对想用 AI 做游戏的人，这是目前最完整的免费模板。上手记住三件事：**在项目根目录启动、装好 Chrome 让检查生效、先 `minimal` 模式跑通一个原型再说**。

## 参考资料

- 仓库：<https://github.com/Donchitos/Claude-Code-Game-Studios>
- Claude Code 文档：<https://code.claude.com/docs>
- LICENSE：<https://github.com/Donchitos/Claude-Code-Game-Studios/blob/main/LICENSE>

来源字段：2026-12-21｜GitHub 仓库与 README｜https://github.com/Donchitos/Claude-Code-Game-Studios ｜Claude Code Game Studios 介绍：MIT 的 Claude Code 游戏开发工作流模板，49 Agent/75 技能，一句话想法→一页简报→可玩浏览器游戏，可成长到正式项目并切换 Godot/Unity/Unreal｜适合想用 AI 做游戏原型与完整开发管线的独立开发者；文中不含实现原理。
