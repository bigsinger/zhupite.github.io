---
layout: post
title: "pixelfx：244 个像素特效全部开源，每个特效就是一段代码，还能用 Claude Code 生成新的"
categories: [tool]
description: "pixelfx 是 244 个像素艺术特效库：火、爆炸、魔法、天气、UI、掉落物、小生物，每个特效就是一段可复用代码。零依赖接入浏览器游戏，可导出精灵表给 Godot/Unity 等引擎，附 Claude Code 技能批量生成新特效。MIT 许可可商用。"
tags:
  - pixelfx
  - 像素艺术
  - 游戏特效
  - Claude Code
  - 工具介绍
---

> **定位说明**：本文只介绍 pixelfx 是什么、有什么、怎么接入，不深入讲解特效实现原理。

## 一句话结论

pixelfx 是一个 **244 个像素艺术特效/动画的开源库**，来自游戏平台 Patch：火、爆炸、魔法、天气、UI、拾取物、小生物……**每个特效就是一个小文件（一段代码）**，零依赖，能直接放进浏览器游戏，也能导出精灵表给 Godot/Unity/GameMaker 等任何引擎用。MIT 许可，商用没问题，还附带一个 **Claude Code 技能**帮你生成新特效。

## 它是什么

| 项目 | 说明 |
|---|---|
| 项目 | patch-gg / pixelfx（Patch 出品） |
| 定位 | 像素艺术特效库（代码即特效） |
| 许可证 | **MIT（代码与特效，可商用）**；Patch Pixel 字体除外（见 NOTICE.md） |
| 特效数量 | 244 个 |
| 依赖 | 零依赖（浏览器 canvas / Phaser / PixiJS / Kaplay / three.js 都可用） |
| 安装 | `npm i github:patch-gg/pixelfx` 或直接复制 `src/core` + 所需特效 |
| 画廊 | <https://patch-gg.github.io/pixelfx/> |
| 热度 | 约 13,523 Star / 1,681 Fork |

方法来源是 Hugo Duprez 的"用 Claude 做像素特效"（code is clay, trust your eyes, feed your references），`src/core/sim.js` 与部分特效基于他的 MIT 代码改编。

## 244 个特效都在哪

每个特效是 `src/fx/<分类>/<名字>.js` 一个文件。21 个分类速览：

| 分类 | 数量 | 代表 |
|---|---|---|
| 动作（moves） | 12 | 箭矢射击、猛击、火焰球、神圣制裁 |
| 火 / 爆炸 / 水 / 冰 | 12/12/12/10 | 营火、大爆炸、喷泉、霜新星 |
| 闪电 / 科幻 / 近战 | 11/12/12 | 链式闪电、力场、剑风 |
| 命中 / 投射物 / 出生死亡 | 11/13/10 | 暴击、追踪导弹、硬币掉落 |
| 奥术 / 神圣 / 暗影 | 12/10/12 | 奥术光束、治疗环、黑洞 |
| 状态 / 自然 / 天气 | 13/13/12 | 流血、毒云、樱花 |
| UI / 拾取物 / 转场 | 12/11/10 | 连击计数、宝箱、菱形擦除 |
| 小生物（critters） | 12 | 蝙蝠、蝴蝶、飞颅 |

每个特效都支持 **调色板**：给一个"从暗到亮"的十六进制色阶，火可以烧成蓝色、治疗可以闪粉光，不用改代码。

## 接进浏览器游戏

```js
import { createFrame, clearFrame, createFx, composite } from "pixelfx";
import * as frostNova from "pixelfx/fx/ice/frost-nova";

const frame = createFrame(320, 180);                  // 你的游戏像素分辨率
const img = new ImageData(320, 180);
const fx = createFx(frostNova, { x: 160, y: 140 });   // 可配 flip/angle/seed/palette/light

function tick(dt) {
  fx.update(dt);
  clearFrame(frame);
  fx.draw(frame, "back");     // 角色背后
  drawCharacters();
  fx.draw(frame, "front");    // 角色前面
  composite(frame, img.data, backgroundColor);
  ctx.putImageData(img, 0, 0);
}
```

双缓冲设计：`color` 存像素（不透明/抖动/真透明），`light` 存加法辉光，热的东西看起来"热"靠的就是光层。

## 导精灵表给其他引擎

```bash
# 单个特效：PNG 网格 + Aseprite 风格 JSON（帧矩形、时长、fps、循环、pivot）
node tools/render.mjs ice/frost-nova --sheet

# 全库导出到 sheets/
node tools/sheets.mjs

# 调色板重着色示例
node tools/render.mjs fire/torch --gif --opts '{"palette": ["#102","#215","#43a","#8cf","#cff","#fff"]}'
```

JSON 里带 `meta.pixelfx`，Phaser 的 atlas loader、Godot/Unity 的 Aseprite 导入器都能直接读。

## 连角色动作一起演（acting 系统）

61 个特效带角色、12 个完整动作（蓄力 → 出手 → 命中冻结 → 收招）：
- 每个动作是**纯数据**（`act`：poses 的时间轴、hits 的冻结/震屏/击退参数），游戏可读它来做自己的蓄力动画和命中停顿；
- `createAct` 直接播放"角色 + 目标"完整一段；
- 骨架可复用：`skeleton(pose)` 给每个关节的 3D 位置，`posedParts(pose)` 给单独绘制的部件；
- 特效 id 不变、精灵表仍是纯特效，已有游戏不受影响。

## Claude Code 技能：让 AI 照着像素画师的思路做新特效

安装（插件或直接复制 `skills/pixelfx` 到 `~/.claude/skills/`）：

```
/plugin marketplace add patch-gg/pixelfx
/plugin install pixelfx@pixelfx
```

然后直接说需求：给法师的大招加个霜新星、做五个金币拾取变体挑两个最好的、把火和爆炸分类导出成 Godot 精灵表、"这个命中特效发飘，让它更重"。

自己做新特效的循环（draft → render → look → refine）：

```bash
node tools/new.mjs arcane/my-spell      # 生成可运行的起点（--loop 加循环）
node tools/render.mjs arcane/my-spell   # 生成 contact 图，肉眼看
node tools/check.mjs arcane/my-spell    # 检查溢出、接缝、未固定随机、慢帧
```

官方画廊可本地跑：`node tools/serve.mjs`。

## 发布到 Patch（可选）

用 `pch` CLI 把用它做的浏览器游戏发到 patch.gg 让玩家玩和改：

```bash
npm i -g @patchgg/cli
pch login && pch init && pch publish
```

发布需要 Windows 上开着 Patch Desktop（发布前会实际跑一遍你的游戏测试）。

## 许可细节

- **MIT，代码和特效**：可放进任何东西，商用包含在内；
- 部分特效改编自 Hugo Duprez 的 MIT 特效与 Hollow Crown 的 MIT 源码；
- **Patch Pixel 字体不在 MIT 范围**（Patch 自有），见 NOTICE.md。

## 适合谁 / 不适合谁

**适合**：做像素风网页游戏的独立开发者（零依赖直接嵌入）；用 Godot/Unity 等引擎、想要现成像素特效精灵表的团队；想让 Claude Code 批量产出风格一致特效的 AI 工作流玩家；美术资源匮乏又不想外包的 MVP 阶段。

**不适合**：需要 3D/高分辨率特效的项目（这是像素向）；想要"一键拖入"而非"读代码/跑 CLI"的用户；游戏里必须用 Patch Pixel 字体做商业分发的人（字体许可除外）。

## 项目现状

| 指标 | 值 |
|---|---|
| 仓库 | `patch-gg/pixelfx`，JavaScript |
| Star / Fork | 约 13,523 / 1,681 |
| 创建时间 | 2026-10-30（很新） |
| 最近推送 | 2026-11-13 |
| 许可证 | MIT |
| 发布 | 无 GitHub Release，走 npm（`github:patch-gg/pixelfx`） |

## 结语

pixelfx 的价值是把"像素特效"从美术资产变成**代码库**：244 个现成特效、零依赖、可调色、可镜像、可导出精灵表，还带着一套"AI 生成新特效"的技能和画师式质检循环。

对独立游戏开发者，最省事的路是：画廊里挑特效 → `npm i` → 画进游戏 → 需要新特效时让 Claude Code 按 pixelfx 技能做一个。唯一要记住的许可细节：**Patch Pixel 字体不在 MIT 内**。

## 参考资料

- 仓库：<https://github.com/patch-gg/pixelfx>
- 画廊：<https://patch-gg.github.io/pixelfx/>
- 目录：<https://github.com/patch-gg/pixelfx/blob/main/docs/CATALOG.md>
- 创作指南（AUTHORING）：<https://github.com/patch-gg/pixelfx/blob/main/docs/AUTHORING.md>
- NOTICE：<https://github.com/patch-gg/pixelfx/blob/main/NOTICE.md>

来源字段：2026-12-21｜GitHub 仓库与 README｜https://github.com/patch-gg/pixelfx ｜pixelfx 介绍：244 个 MIT 像素特效代码库，零依赖接浏览器游戏、可导精灵表、带 Claude Code 生成技能与 acting 动作系统｜适合像素风游戏开发者与 AI 工作流用户选型；文中不含特效实现原理。
