---
layout: post
title: "kubai-icons：让 Claude Code 画一套风格统一的动态图标，外加 5300+ 开源图标库"
categories: [tool]
description: "kubai-icons 是画动态图标的 Agent 技能：装进 Claude Code/Codex，它按 PROMPT.md 规则把产品功能画成统一风格的带动画图标，并自检多轮。附 5300+ 图标（React/Vue/Svelte/Solid/SwiftUI/Go/SVG）。注意三层许可：图标 MIT，技能源可用但不能再发成通用图标库。"
tags:
  - kubai-icons
  - 图标生成
  - Agent 技能
  - 动态图标
  - 工具介绍
---

> **⚠️ 许可分层（先读）**：这个仓库不是"整个 MIT"。**图标与图标包是 MIT（可商用）**；**技能本体是"Kubai Icons License"（源可用）**——你用技能画出的图标归你自己（含商用），但**不能再把这些图标发布成通用图标库**（放进自己产品或给客户做设计没问题）；**网站源码保留所有权利**。

## 一句话结论

kubai-icons 是一个**让 AI 画动态图标**的 Agent 技能（Claude Code、Codex 等通用）：描述产品功能，它按一套固定规则画出**统一风格、会动**的图标（文件夹会打开、锁会弹开），并自动做多轮自检。同时附送 **5,300+ 个 MIT 开源图标**，覆盖 React、Vue、Svelte、Solid、SwiftUI、Go、SVG 等多个生态，配一个 16 语言的浏览网站。

## 它是什么

| 项目 | 说明 |
|---|---|
| 项目 | kubai087 / kubai-icons（icons.kubai.design） |
| 定位 | 统一风格动态图标的 Agent 技能 + 图标库 |
| 形态 | SKILL.md + PROMPT.md（规则）+ engine.js + 自检脚本 + 66 个示例 |
| 许可证 | 三层：图标 MIT / 技能源可用（Kubai Icons License）/ 网站保留 |
| 兼容 | Claude Code、Codex 及其他支持技能的 Agent（推荐 Claude Opus 5.5，需能看图） |
| 图标规模 | 5,300+：1,500+ 对象 + 角标与斜线"关闭"版本 |
| 当前版本 | v3.5.0（2026-12-20，迭代极快） |
| 热度 | 约 2,260 Star / 109 Fork |

## 怎么装

**方式一：让 Agent 自己装**（把下面这句发给它）：

```text
Install the Kubai Icons skill for me:
clone https://github.com/kubai087/kubai-icons into your skills folder as kubai-icons
(~/.claude/skills in Claude Code, ~/.agents/skills in Codex;
if it's already there, pull the latest version instead),
make sure SKILL.md exists in that folder, and tell me when it's ready.
```

重启 Agent 即生效。

**方式二：手动 clone / zip 解压**：

```bash
git clone https://github.com/kubai087/kubai-icons.git ~/.claude/skills/kubai-icons
# 或从 Release 下载 kubai-icons-v*.zip 解压到 ~/.claude/skills/
```

**提示**：技能要求认真几何和多轮"看自己截图"，需要能读图的模型；官方开发与盲测用 Claude Opus 5.5（`claude --model claude-opus-5-5`），Codex 的 GPT 也能用。

## 怎么用

直接说需求，不用点名技能（图标相关请求自动触发）：

- "Read this repository and draw dynamic icons for its main features."
- "We need an icon for Export that matches the others."
- "Give me static SVG files I can drop into Figma."
- "Draw line icons for our toolbar, at a stroke width of 1.5."

Agent 的流程是：**1)** 读规则，每个功能写一行（日常物品 + hover 时的动作："a folder opens"）；**2)** 照着最接近的现有图标画，复用引擎；**3)** 跑自检（静态/悬停/中间帧/24px/28px/全部调色板），和现有图标比大小、轮廓、图层、颜色，循环到检查单全过。

### 三种风格

| 风格 | 长什么样 | 交付 |
|---|---|---|
| Layered（默认） | 文件夹式前后片、外部描边、阴影、悬停动作 | 动画 SVG + JS，或静态 SVG |
| Two-tone（双色实心） | 16 网格实心：浅色主体 + 品牌色点缀，悬停动作"表演"图标含义 | 静态 SVG 或 SVG+JS（独立技能 kubai-duotone） |
| Line（线条） | 24 网格圆角描边，线宽随文字粗细（0.5–3），一个图出四种变体 | 同上（独立技能 kubai-line） |

要 "solid/filled/two-tone" 或 App 小图标 → 双色实心；要 "line/outline/stroke"、SF Symbols 风格或匹配文字线宽 → 线条。

## 5,300+ 图标怎么用

| 包 | 适用 |
|---|---|
| `kubai-icons-react` | React 18+ / Next.js（含服务端渲染） |
| `kubai-icons-vue` / `-svelte` / `-solid` | Vue3+Nuxt / Svelte 5.20+ / Solid 1.9+ |
| `kubai-icons` | 任意页面：无框架 API + `<kubai-icon>` Web Component，一个 script 标签按需加载 |
| `kubai-icons-static` | 纯 SVG 文件（`<img>`、设计工具、CDN） |
| `KubaiIcons`（Swift Package） | iOS/macOS/visionOS/tvOS/watchOS 原生 |
| MyGo / NSGo（Go module） | Go 原生 UI，无 webview 也能跑动画 |

```tsx
import { Folder, CalendarCheck } from "kubai-icons-react";

<Folder />                                   // 24px，跟随文字颜色
<CalendarCheck size={32} color="#22C55E" variant="soft" badgeColor="semantic" />
<button data-kubai-trigger>
  <Folder size={18} trigger="parent" /> Open  // 悬停按钮时播放
</button>
```

HTML 直接来：

```html
<script type="module" src="https://cdn.jsdelivr.net/npm/kubai-icons@0/dist/cdn/element.js"></script>
<kubai-icon name="folder-plus" size="32" color="#6366F1"></kubai-icon>
```

特性：图标像物体一样动（文件夹开、信封开封、日历翻页）；**所有渐变/描边/阴影从一种颜色派生**，跟随 `currentColor` 无脚本改色；**按需付费**——每个图标一个无副作用 ES module，运行时只在图标动的时候跑。用 Iconify 的话，line 与 two-tone 在 Iconify 上是 `kubai-line` / `kubai-duotone`（静态版，动画要装上面的包）。

1x 屏锐度注意：线条图标建议 24px（落在整像素上）；图层图标建议 20px+；**别在图标或其父元素上用小数 transform**（`translate(-50%)`、`scale()`、停在半像素的过渡会让 24px 线图标损失约三分之一实心像素）。

## 网站

icons.kubai.design，**16 种语言**：按名称/形状/含义搜图标、改色、复制代码或"给 Agent 的 Prompt"、下载 SVG/PNG、收藏打包 ZIP。

## 许可细读

| 部分 | 许可 | 一句话 |
|---|---|---|
| 图标与图标包 | MIT | 随意用，商用也行，署名欢迎但不要求 |
| 技能本体 | Kubai Icons License（源可用） | 你的图标归你；**不能再发成通用图标库**；可把引擎/画廊/示例/自检复制进自己的项目；不能改译后转售规则 |
| 网站源码 | 保留所有权利 | 可读源码准备贡献，不可复制或托管 |

## 适合谁 / 不适合谁

**适合**：产品/网页/App 缺统一图标、想用 AI 批量产出风格一致图标的设计师与开发者；用 React/Vue/Svelte/Solid/SwiftUI/Go 多栈、要一处图标多端覆盖的团队；想要"会动的图标"增强产品质感的人。

**不适合**：想**拿这套图标的画法做通用图标库再发布**的人（Kubai Icons License 明确禁止）；需要完全 MIT 全仓库的环境（技能与网站许可不同）；只用静态 PNG、不需要动画与多栈包的简单需求（网站下载即可）；不读图的模型环境（技能核心是多轮看截图自检）。

## 项目现状

| 指标 | 值 |
|---|---|
| 仓库 | `kubai087/kubai-icons`，JavaScript |
| Star / Fork | 约 2,260 / 109 |
| 最新版本 | v3.5.0 / v3.4.0（2026-12-20，当日仍有推送） |
| 许可证 | NOASSERTION（三层结构见上） |
| 创建时间 | 2026-11-03 |

## 结语

kubai-icons 把"统一风格的图标"做成了**可复制、可自检的 Agent 流程**：规则在 PROMPT.md、引擎在 engine.js、验收在 check.mjs——不是让模型自由发挥，而是"照着 66 个示例画、和它们比、循环到过检"。加上 5,300+ 个 MIT 图标和 8 个平台的包，覆盖面在图标项目里数一数二。

上手建议：先到网站搜几个图标看看风格 → 装技能让 Agent 给自己项目画一套 → 记住那条许可红线——**图标随便用，技能画的别拿去发通用图标库**。

## 参考资料

- 仓库：<https://github.com/kubai087/kubai-icons>
- 网站：<https://icons.kubai.design>
- LICENSING：<https://github.com/kubai087/kubai-icons/blob/master/LICENSING.md>
- Releases：<https://github.com/kubai087/kubai-icons/releases>

来源字段：2026-12-21｜GitHub 仓库、README 与 Release（v3.5.0，2026-12-20）｜https://github.com/kubai087/kubai-icons ｜kubai-icons 介绍：画统一风格动态图标的 Agent 技能 + 5300+ MIT 图标库（React/Vue/Svelte/Solid/SwiftUI/Go/SVG）；三层许可需注意｜适合需要 AI 批量产出统一风格图标的设计师与多栈团队；文中不含图标绘制规则细节。
