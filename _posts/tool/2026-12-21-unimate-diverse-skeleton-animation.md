---
layout: post
title: "UniMate：一个模型动起所有骨骼——四足、鸟、鱼、机甲、花都能文本驱动动画"
categories: [tool]
description: "SIGGRAPH Asia 2026 论文项目 UniMate 用一个统一模型给任意骨骼生成动画：两足、四足、禽类、鱼类、昆虫、蛇形、关节化刚体，一句提示词生成运动，支持补间、编辑与动作扩展，还能自带 rig。注意：权重为 CC BY-NC 4.0 非商用。"
tags:
  - UniMate
  - 角色动画
  - 文本驱动
  - SIGGRAPH
  - 工具介绍
---

> **⚠️ 许可边界（先读）**：代码仓库是 **MIT**，但**模型权重是 CC BY-NC 4.0（非商用）**，商用需要另行确认；训练数据来自 Mixamo（Adobe 条款）、Objaverse-XL（逐对象许可）与 Truebones（商业许可），使用数据前各自核对。

## 一句话结论

UniMate 是 SIGGRAPH Asia 2026 论文项目：**一个统一模型给"任意骨骼"生成动画**。两足人形、四足动物、鸟类、鱼类、昆虫、蛇形、甚至关节化的机架和花朵——给它一句提示词（"一只物体向前走""一个物体用右腿踢"），它就能在 3D 资产上生成对应运动。权重公开（非商用许可），自带 demo、数据集和处理管线。

## 它是什么

| 项目 | 说明 |
|---|---|
| 项目 | Friedrich-M / UniMate |
| 论文 | arXiv 2609.05415（SIGGRAPH Asia 2026） |
| 定位 | 统一骨骼动画模型：文本驱动任意骨架运动生成 |
| 代码许可 | MIT |
| 权重许可 | **CC BY-NC 4.0（非商用）** |
| 数据 | UniML3D：13,769 条文本配对动作片段、7,430 套骨骼 |
| 覆盖骨骼 | 两足、四足、禽类、海洋、昆虫、蛇形、关节化刚体对象 |
| 入口 | 项目页 + 交互式 3D demo + HF checkpoints |
| 热度 | 约 2,986 Star / 301 Fork |

**它解决的核心问题**：之前的运动生成模型基本绑定人形骨架，换个骨骼拓扑（四条腿、翅膀、触角、机械臂）就得重新训练。UniMate 把各种拓扑统一成一个可动画的表征，**一套权重动多种骨骼**。

## 能做什么

| 能力 | 说明 |
|---|---|
| 文本→运动 | 一句提示词驱动骨骼动作：行走、跳跃、踢腿、攻击、飞行、游动 |
| 补间（inbetween） | 给起始/结束姿态，生成中间过渡 |
| 动作编辑（motion edit） | 按约束改写已有动作 |
| 动作扩展（motion expand） | 一段提示词列表接龙：站起来 → 向前走 → 原地转身，段间可设重叠帧 |
| 自带 rig（bring your own rig） | `rig_preprocess` 把任意带 rig 的 GLB/glTF/FBX（含未动画的）变成可动画资产；会先让 LLM 标注关节并停下来给你复核 |

每个模式写入 `--output_dir` 下的独立子目录（`inbetween/`、`motion_edit/`、`motion_expand/`），并附一个记录约束的 JSON；`scripts/` 里每个模式都有封装脚本，`-h` 可看全部选项。

## 怎么开始用

### 1. 先看效果

- **交互式 Demo**：<https://linzhanmou.com/unimate/interactive.html>（浏览器 3D 浏览动画结果）；
- **权重**：HuggingFace `Linzhan/UniMate`；
- **数据集**：HuggingFace `Linzhan/UniML3D`。

### 2. 推理

先下载官方 checkpoint（如 `unimate_uniml3d_f60_v3`）到 `outputs/`，然后：

```bash
# 示例资产：Unitree Go2 四足机器人、老鹰、鲨鱼
python -m unimate.inference.sample --exp_dir outputs/unimate_uniml3d_f60_v3 \
    --asset assets/examples/unitree_go2 \
    --prompt "An object trots forward." "An object rears up on its hind legs." \
    --output_dir outputs/samples/custom

# 把每段动作贴到对应资产的网格上，输出带动画的网格
bash scripts/run_animate_motion.sh outputs/samples/custom
```

内置骨骼命名格式：`<dataset>:<object_type>`——`truebones:Horse`、`mixamo`、`objaverse:<uid>`。官方示例里连 Garfield、高达、Baymax、一朵花都能动。

### 3. 用你自己的资产

```bash
python -m unimate.inference.sample --exp_dir outputs/unimate_uniml3d_f60_v3 \
    --asset assets/examples/eagle \
    --prompt "An object flaps its wings." "An object strikes forward."
```

自己的 rig 走 `rig_preprocess`（LLM 标关节 + 人工复核关节标签与朝向），其 README 有逐步说明与每个选项。

## 数据与许可

| 部分 | 许可 |
|---|---|
| 代码 | MIT |
| 模型权重 | **CC BY-NC 4.0（非商用）** |
| Mixamo 资产 | Adobe Mixamo 使用条款 |
| Objaverse-XL 资产 | 每个原始对象的附加许可 |
| Truebones ZOO 动作 | Truebones 商业许可 |

一句话：**代码随便用，权重别商用，数据各自查。**

## 训练（可选）

官方给了完整训练配置：推荐配方在 `uniml3d_*` 配置（120k 步；发布的 `unimate_uniml3d_f60_v3` 训了 150k），支持按数据源单独训练（`truebones_*` / `mixamo_*` / `objaverse_*`）、60 帧/片段的长度设置、混合文本 caption 采样，以及 flow matching 训练目标（论文细节，不在这里展开）。

## 适合谁 / 不适合谁

**适合**：需要"给任意角色骨骼生成动作"的动画师与游戏开发者（尤其非人形角色——四足、鸟、鱼、机械体）；做程序化动画、预可视化、短视频内容的研究者；想研究跨拓扑运动生成的学生。

**不适合**：**商用项目**（权重 CC BY-NC，先确认授权路径）；只想用官方模型生成人形动作、不想碰推理脚本的轻量用户（先玩交互式 demo 再决定）；对数据许可敏感、无法接受 Mixamo/Objaverse/Truebones 条款的团队；需要实时游戏内推理的场合（这是离线生成模型）。

## 项目现状

| 指标 | 值 |
|---|---|
| 仓库 | `Friedrich-M/UniMate`，Python |
| Star / Fork | 约 2,986 / 301 |
| 创建时间 | 2026-07-18 被 SIGGRAPH Asia 接收；仓库 2026-07-22 |
| 最近推送 | 2026-10-08 |
| 版本发布 | 无 Release（权重走 HuggingFace） |
| 论文 | arXiv 2609.05415 |

## 结语

UniMate 的意义在于把"动画生成"从人形限定里解放出来：**一套权重，覆盖几乎所有骨骼拓扑**，而且支持自己带 rig 的资产——这对动画/游戏行业是最实用的部分。文本到动作、补间、编辑、扩展四个模式都有脚本，跑通 demo 很快。

动手前记住三件事：**权重非商用、数据各自查许可、用自己的资产先走一遍 rig 复核**。

## 参考资料

- 仓库：<https://github.com/Friedrich-M/UniMate>
- 项目页：<https://linzhanmou.com/unimate/>
- 论文：<https://arxiv.org/abs/2609.05415>
- 交互式 Demo：<https://linzhanmou.com/unimate/interactive.html>
- 权重：<https://huggingface.co/Linzhan/UniMate>
- 数据集：<https://huggingface.co/datasets/Linzhan/UniML3D>

来源字段：2026-12-21｜GitHub 仓库、README 与论文信息（arXiv 2609.05415）｜https://github.com/Friedrich-M/UniMate ｜UniMate 介绍：SIGGRAPH Asia 2026 的统一骨骼动画模型，文本驱动任意拓扑运动，支持补间/编辑/扩展与自带 rig；代码 MIT、权重 CC BY-NC｜适合动画师、游戏开发者与跨拓扑运动生成研究者；文中不含模型训练原理。
