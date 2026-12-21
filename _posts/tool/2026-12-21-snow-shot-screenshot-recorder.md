---
layout: post
title: "Snow Shot：截图、标注、贴图、OCR、录屏一把抓的免费开源工具，v1.9.2 怎么用"
categories: [tool]
description: "Snow Shot 是 Windows/macOS 的免费开源截图与录屏工具：区域/窗口/滚动截图、标注贴图、本地 OCR 与二维码、屏幕录制（视频/GIF/APNG/WebP）、拼图与自定义快捷键，还带 MCP 集成可让 AI 客户端调用。GPL-3.0-or-later。"
tags:
  - Snow Shot
  - 截图工具
  - OCR
  - 录屏
  - 工具介绍
---

> **定位说明**：本文只介绍 Snow Shot 是什么、能做什么、怎么安装使用，不展开实现原理。

## 一句话结论

Snow Shot 是一款 **Windows 和 macOS 都支持的免费开源截图 + 录屏工具**：区域截图、滚动截图、标注、贴图、本地 OCR、二维码识别、录屏导出视频/GIF/APNG/WebP、拼图，甚至能通过 **MCP 让 AI 客户端调用它的工具**。GPL-3.0-or-later，Snow Shot 完整版与轻量 Mini 版两个选择。

## 它是什么

| 项目 | 说明 |
|---|---|
| 项目 | mg-chao / snow-shot |
| 定位 | 截图、录屏、贴图、OCR 一体化桌面工具 |
| 技术栈 | C++ / Qt + Rust |
| 许可证 | **GPL-3.0-or-later** |
| 平台 | Windows（x64 / ARM64）、macOS 15+（Apple Silicon / Intel） |
| 当前版本 | v1.9.2（2026-12-20） |
| 界面语言 | 简体中文、繁体中文、英文 |
| 官网 | snowshot.top |
| 热度 | 约 9,082 Star / 616 Fork |

**一句话概括它的定位**：本地优先的"截图生产力套件"——OCR 走本地模型，常用功能离线可用，在线服务（翻译、表格识别、AI 转换）是可选项。

## 八项能力

| 能力 | 说明 |
|---|---|
| 截图 | 区域、聚焦窗口、当前显示器、延时、**滚动截图** |
| 标注 | 箭头、形状、文字、编号步骤、高亮、模糊等；也能直接编辑已有图片 |
| 贴图 | 把图片和剪贴板内容钉在其它窗口之上，可组织与恢复 |
| 文字提取 | **本地 OCR** + 二维码识别；可选在线服务加翻译、表格识别、AI 转换 |
| 录屏 | 屏幕录制，可含系统/麦克风音频，导出视频或 GIF、APNG、WebP 动画 |
| 拼图 | 拼接图片、拆分图片、全屏画布草图 |
| 个性化 | 自定义快捷键、工具栏、主题、导出偏好 |
| AI 接入 | **MCP 集成**：兼容的 AI 客户端可调用 Snow Shot 支持的截图/OCR 等工具 |

对做内容或做开发的人，滚动截图 + 贴图 + 本地 OCR 这三个是最常用的组合；对 AI 玩家，MCP 集成是加分项——让 Agent 能"自己截图自己读"。

## 安装

### Windows

```bash
# WinGet（含默认 OCR 资源）
winget install --exact --id mg-chao.snow-shot --source winget

# 或 Scoop（官方 Extras bucket 的便携版）
scoop bucket add extras
scoop install extras/snowshot
```

### macOS

```bash
brew update
brew install --cask mg-chao/tap/snow-shot
```

也可以从 GitHub Releases 直接下载：Windows 有安装版/便携版/离线版（离线版内置 OCR 资源，适合内网），macOS 有 dmg 与 Homebrew 包。

### Snow Shot 还是 Snow Shot Mini？

| | Snow Shot（完整版） | Mini（轻量版） |
|---|---|---|
| 截图/标注/贴图/录屏/手动 OCR | ✅ | ✅ |
| OCR 模型 | 内置默认资源 | **按需下载** |
| 二维码/表格/Markdown/HTML/LaTeX/翻译 | ✅ | ❌ |
| 扩展功能与 API 配置 | ✅ | ❌ |
| 平台 | Windows / macOS | Windows / Apple Silicon Mac |

先按需求选：偶尔截图标注 → Mini 够用；要用 OCR/翻译/表格 → 完整版。

## 快速上手

1. **设快捷键**：在"全局快捷键"里给截图动作指定组合键；
2. **截图并精修**：框选区域 → 标注（箭头/文字/高亮/模糊）→ 文字识别；
3. **继续工作**：结果复制、保存，或**贴图**钉在窗口旁边；静态图不够就录屏。

## 开发

源码在 `mg-chao/snow-shot`，开发仓库是 `mg-chao/snow-apps`（子模块：drawing、OCR、updater）：

```bash
git clone --recurse-submodules https://github.com/mg-chao/snow-apps.git
cd snow-apps
```

只接受 bug 修复类 PR；新功能先与社区讨论达成一致再接（CONTRIBUTING.md）。

## 适合谁 / 不适合谁

**适合**：Windows/macOS 用户想要一个本地、无广告、开源的截图录屏方案；需要滚动截图和贴图做文档/教程的人；要做本地 OCR 又不想上云的用户；用 AI 客户端 + MCP 想让它自己截图分析的开发者。

**不适合**：只需要"纯录屏"且不想装大件工具的用户（Mini 仍偏截图工具）；**必须把截图数据留在本地、又刚好需要在线翻译/表格识别**的人（在线服务可选但会用第三方 API；注意 Bilibili 翻译 API 属于在线调用）；GPL 许可敏感、需要闭源集成的商业项目。

## 项目现状

| 指标 | 值 |
|---|---|
| 仓库 | `mg-chao/snow-shot`，C++/Qt + Rust |
| Star / Fork | 约 9,082 / 616 |
| 最新版本 | v1.9.2（2026-12-20，迭代很密） |
| 许可证 | GPL-3.0-or-later（仓库标注 NOASSERTION，README 指向 `snow_shot/COPYRIGHT`） |
| 创建时间 | 2025-02-26 |
| 平台产物 | Windows x64/ARM64（在线/离线）、macOS arm64/x86_64（dmg/homebrew） |

## 结语

Snow Shot 在截图工具里属于"全家桶但克制"的类型：**常用功能离线可用、OCR 本地跑、界面三语、快捷键全自定义**，再加上贴图和 MCP 集成这两个杀手锏，适合从截图到文档再到 AI 工作流的一站式需求。

上手建议：先装完整版设好全局快捷键，日常截图标注贴图用一周，再决定要不要把 OCR/翻译开起来，或者让 AI 客户端通过 MCP 接入。

## 参考资料

- 仓库：<https://github.com/mg-chao/snow-shot>
- 官网：<https://snowshot.top/>
- Releases：<https://github.com/mg-chao/snow-shot/releases>
- 中文 README：<https://github.com/mg-chao/snow-shot/blob/main/README.zh-CN.md>
- 许可与第三方声明：<https://github.com/mg-chao/snow-shot/blob/main/LICENSE.md>

来源字段：2026-12-21｜GitHub 仓库、README 与 Release（v1.9.2，2026-12-20）｜https://github.com/mg-chao/snow-shot ｜Snow Shot v1.9.2 介绍：免费开源截图录屏工具，滚动截图、标注贴图、本地 OCR、录屏导出多格式，GPL-3.0-or-later，支持 MCP 集成｜适合需要本地截图/OCR 生产力工具的 Windows/macOS 用户与 AI 工作流开发者；文中不含任何实现原理。
