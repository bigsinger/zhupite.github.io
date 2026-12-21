---
layout: post
title: "EditHere：把修改意见直接标在截图/视频上，AI 照着改，v0.14 怎么用"
categories: [tool]
description: "EditHere 是面向 Vibe Coding 的本地优先视觉反馈工作台：截图/视频上圈出问题、拖动布局、逐页批注，把「改哪里、怎么改」整理成 JSON 或纯文本交给 AI。注意：PolyForm Noncommercial 1.0.0，禁止商用。"
tags:
  - EditHere
  - Vibe Coding
  - AI 反馈
  - 视觉批注
  - 工具介绍
---

> **⚠️ 许可先看**：EditHere 用的是 **PolyForm Noncommercial License 1.0.0**——个人使用、学习、开源协作免费，但**禁止商业用途**（商用需要另行授权）。README 开头那句"开源项目"别误读成"可商用"，这点和大多数开源工具不一样。

## 一句话结论

EditHere 是一个**把"修改意见"变成"直接操作"的视觉反馈工作台**：你对着 AI 生成的界面截图，圈一下、点一下、把按钮拖到想要的位置，写下意见，一次打包交给 AI 修改。网页、桌面、游戏 HUD、AI 生图、视频都能用，反馈不绑定某个模型，输出是 JSON 或纯文本。

## 它是什么

| 项目 | 说明 |
|---|---|
| 项目 | Inginnng / EditHere |
| 定位 | 面向 Vibe Coding 与视觉创作的本地优先反馈工作台 |
| 作者 | 印迹（学生个人开发者，README 自述） |
| 技术栈 | C++20 + Qt 6.8+（桌面）；另有 Web 版、CLI |
| 当前版本 | v0.14.25（2026-12-19，迭代很快） |
| 许可证 | **PolyForm Noncommercial 1.0.0（非商用）** |
| 平台 | Windows x64（27.5 MB）、macOS universal（50 MB）、Linux AppImage（51 MB）、Web 版 |
| 热度 | 约 2,227 Star / 143 Fork；入选 HelloGitHub |
| 反馈格式 | 结构化 JSON（截图/视频/组图三种 Schema）+ AI 解析纯文本 |

**核心工作流**：AI 收集画面 → 你在 EditHere 批注/拖动 → AI 读反馈改源码 → 更新截图继续复审。

## 为什么需要它

Vibe Coding 的问题是"改细节"很难说清楚。EditHere 把每种说不清的情况变成一种操作：

| 你想表达的修改 | 在 EditHere 中怎么做 |
|---|---|
| 「右边第二个按钮颜色不对」 | 点一下 / 框一下，指向目标并写意见 |
| 「把按钮移到标题旁边」 | 直接拖动，记录调整前后的位置与大小 |
| 「首页、设置页和弹窗都要改」 | 项目组图集中评审，逐页批注一次提交 |
| 「第 3 秒的字幕需要调整」 | 暂停视频批注，保留时间戳与对应帧截图 |
| 「目标 AI 只接收文字」 | AI 解析成修改清单，核对后复制纯文本 |

同一套操作适用于不同画面：网页、原生应用、游戏、生成图片都可以通过图像批注，**不需要页面暴露 DOM**；批注与原图分开保存，不遮住原始细节。

## 核心功能

| 功能 | 说明 |
|---|---|
| 点 / 框批注 | 单击或框选定位目标，编号 + 文字意见 |
| 拖动布局 | 直接移动组件，记录调整前后的位置与大小（位移 dx/dy） |
| 项目组图 | 最多 64 页集中评审，逐页批注与整组意见；AI 修改后只替换有变化的截图，同一组图中继续复审 |
| 视频批注 | 暂停视频，保留时间戳与对应帧 |
| AI 解析 | 把截图、批注与布局调整整理成**可编辑的纯文本修改清单**，核对后交给目标 AI |
| 多页评审 | 页面清单、增量换图与多轮评审（PROJECT-REVIEW 文档） |
| 本地优先 | 数据在本地，不绑定特定模型服务 |

## 反馈长什么样

反馈以 JSON 交付，例如"把按钮移到标题旁边"：

```json
{
  "schemaVersion": "feedback-minimal-4",
  "tool": { "name": "EditHere", "version": "0.13.4" },
  "annotationSpace": "result",
  "objects": [
    {
      "id": "o1",
      "kind": "region",
      "source": { "x1": 600, "y1": 80, "x2": 800, "y2": 140 },
      "movement": { "rect": { "x1": 320, "y1": 80, "x2": 520, "y2": 140 }, "dx": -280, "dy": 0 },
      "annotations": [{ "number": 1, "text": "把按钮移到标题旁边" }]
    }
  ]
}
```

`source` 定位原始区域，`movement` 记录最终目标与位移，`annotations` 保留意见与编号。**注意坐标以图像像素为单位，不能直接当 CSS 像素用。** 完整定义见图片 / 视频 / 组图三种 Schema 文档。

## 怎么开始用

1. **下载**：GitHub Releases 按平台取 `EditHere-win-x64-setup.exe` / `macos-universal.dmg` / `linux-x86_64.AppImage`；只想轻量试用可下 `EditHere-web.zip`（离线 HTML）或直接注册 Web 版。
2. **安装运行**：桌面版按系统安装，打开后把 AI 生成界面的截图拖进来（或粘贴截图）。
3. **开始批注**：点/框目标 → 写意见 → 拖动布局 → 保存项目。
4. **交给 AI**：
   - 目标 AI 支持 JSON → 直接导出反馈 JSON + 配套截图；
   - 目标 AI 只收文字 → 用「AI 解析」导出纯文本修改清单，核对后粘贴；
   - 远程开发 → 截图下载到本地批注，JSON 与图片传回远程项目（VS Code Remote SSH 有专门文档）。

## 接入 AI 的方式

| 方式 | 说明 |
|---|---|
| CLI | Release 附带 `edithere-cli`，可脚本化导出反馈 |
| Agent 接入 | AGENT-CLI 文档：CLI 命令、Agent 接入、远程开发流程 |
| DSH 组图 | 本机会话、截图导入、CLI 与技能（`EditHere-dsh.zip`） |
| Web Agent | `EditHere-web-agent.zip`，离线 Web 环境接入 |
| AI 安装指南 | AI-SETUP 文档：桌面程序 + skill 配置 |

不绑定特定 AI：Codex、Claude Code、DeepSeek Harness 等只要能读 JSON 或纯文本，就能消费这份反馈。

## 适合谁 / 不适合谁

**适合**：Vibe Coding 重度用户（尤其是 AI 生成界面后反复返工细节的人）；需要"多页、多轮、可追溯"评审的项目；视频/动画/生图场景要精确标注时间点的创作者；想要"不把截图散在聊天记录里"的团队。

**不适合**：**商用项目**——许可证禁止商用，先联系作者拿授权；只用现成 UI 工具不想折腾 JSON/CLI 的用户（Web 版更合适）；没有截图-反馈工作流的纯后端开发场景（它解决的是视觉反馈）。

## 项目现状

| 指标 | 值 |
|---|---|
| 仓库 | `Inginnng/EditHere`，C++ 为主 |
| Star / Fork | 约 2,227 / 143 |
| 最新版本 | v0.14.25（2026-12-19；0.13 → 0.14 迭代密集） |
| 创建时间 | 2026-09-11 |
| 默认分支 | `codex/native` |
| 许可证 | PolyForm Noncommercial 1.0.0 |
| 分发 | 桌面三平台 + Web + CLI + DSH 包，均带 sha256 |

## 结语

EditHere 解决的是 Vibe Coding 里最容易被忽略的一环：**"AI 能听懂代码，但听不懂你指的画面。"** 它把反馈从"一大段文字描述"变成"圈一下 + 拖一下 + 写一句"，而且用 Schema 化的 JSON 保证 AI 拿到的信息是结构化的。

试用建议：先下 Web 版把截图批注跑通，觉得值得再装桌面版；商用前记得先谈授权。

## 参考资料

- 仓库：<https://github.com/Inginnng/EditHere>
- 英文 README：<https://github.com/Inginnng/EditHere/blob/codex/native/README.en.md>
- 更新日志：<https://github.com/Inginnng/EditHere/blob/codex/native/CHANGELOG.md>
- 反馈 Schema：<https://github.com/Inginnng/EditHere/tree/codex/native/schema>
- 许可证（PolyForm Noncommercial 1.0.0）：<https://github.com/Inginnng/EditHere/blob/codex/native/LICENSE>

来源字段：2026-12-21｜GitHub 仓库、README 与 Release（v0.14.25，2026-12-19）｜https://github.com/Inginnng/EditHere ｜EditHere v0.14 介绍：截图/视频上圈问题、拖布局、多页评审，把修改意图以 JSON 或纯文本交给 AI；PolyForm 非商用许可｜适合 Vibe Coding 用户与需要精确视觉反馈的团队；本文不含任何模型原理。
