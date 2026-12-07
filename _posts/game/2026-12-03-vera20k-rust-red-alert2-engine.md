---
layout: post
title: "红警2 被 Rust 重写：VERA20K 现在能玩到什么，怎么上手"
categories: [game]
description: "VERA20K 是用 Rust 重写的《红警2：尤里的复仇》引擎，GPLv3、跨平台、支持 30 人与 2 万单位同场。遭遇战与联机已可用，战役尚未完成。本文梳理它是什么、和 OpenRA 的区别、玩家与开发者的两条上手路径，以及必须注意的版权边界。"
tags:
  - VERA20K
  - 红警2
  - Rust
  - 开源游戏引擎
  - RTS
---

> **说明**：本文基于 VERA20K 官网（vera20k.org）与 GitHub 仓库 `YuriPlanet/vera20k` 的 README、LEGAL.md、Release 信息核实。官网首页与仓库 Release 的版本号存在一版差异（首页显示 0.4.6，仓库已发布 0.4.7），下文分别标注。

## 一句话结论

它是**一个用 Rust 重写的《红警2：尤里的复仇》引擎**，不是模拟器，也不是"整合包"——你仍然需要自己买一份正版游戏，它只提供引擎，读取你本地的 `.mix` 资源文件。目前遭遇战、局域网和在线对战都能打，战役还没做完。

## 它是什么，不是什么

| | 说明 |
|---|---|
| 是什么 | 社区主导的开源重实现（reimplementation），把原版引擎的行为、文件格式、规则在 Rust 里重新写一遍 |
| 不是什么 | 不是 DOSBox / Wine 这类兼容层，不是自带游戏的免安装包，不是 EA 官方产品 |
| 需要什么 | 你自己的一份《红警2：尤里的复仇》（Steam 或 EA App） |
| 授权 | 源码 GPLv3（含附加条款），**不分发** `gamemd.exe` 等零售文件 |
| 平台 | Windows x64、macOS（Apple Silicon / Intel）、Linux x64；另有网页版与两个非官方移植 |

GPLv3 之外还有一层要读的文件：`LEGAL.md`。其中明确 VERA20K 的**独立品牌美术资源保留所有权利**，不在 GPLv3 授权范围内；GPLv3 也不授予任何商标权。想二次分发或做衍生项目，先读这一份再动手。

## 现在能玩到什么

官网首页给出的状态是"抢先体验"，具体成熟度差别很大：

| 玩法 | 状态 |
|---|---|
| 遭遇战（Skirmish） | 可玩，三平台都支持 |
| 局域网对战 | 可玩 |
| 在线对战 | **实验性**，已开放 |
| 战役 | **未完成**，部分可运行 |
| Mod | 支持，Options → Mods，每个 Mod 独立目录 |
| 自定义地图 | 支持 `.map` / `.mpr` / `.yrm` |
| 音乐替换 | 支持 WAV / AUD + `music.ini` |
| 高清素材包 | 支持，按 Mod 方式安装后在选项里开启 |
| 多语言 | 支持 `vera20k.<language>.ini`，仓库自带十余种翻译 |

它还有几项**原版没有**的功能：编队指令、地形变形、以及一个"红警2 模式"。地图和 Mod 可以通过 INI 启用 Ares、Phobos、Kratos 的部分特性——Phobos 还有若干功能没移植完，这一点官方文档写得很坦白。

规模是它最大的卖点：**单图最多 30 名玩家、2 万单位**。官网首页的实时面板当时显示"最近 24 小时 66 局、累计约 16,445 次下载"，可以作为活跃度的粗略参考。

## 上手一：只想玩

三步，官网写得很清楚：

1. 在 Steam 或 EA App 安装《红警2：尤里的复仇》；
2. 到 [vera20k.org](https://vera20k.org/) 或 [Releases](https://github.com/YuriPlanet/vera20k/releases) 下载对应平台的包；
3. 打开下载的文件，它会自动找到你的游戏，并在**独立文件夹**里部署 VERA20K（不覆盖原版安装目录）。

安装包体积不大：

| 平台 | 官网 0.4.6 | 仓库 0.4.7 |
|---|---|---|
| Windows x64 | 45 MB | 42.5 MB（setup.exe） |
| macOS Apple Silicon | 53 MB | 50.4 MB（dmg） |
| macOS Intel | 56 MB | 53.2 MB（dmg） |
| Linux x64 | 50 MB | 47.6 MB（AppImage） |

**不想装东西**可以先去 `ra20k.com` 试网页版：它基于 WebAssembly，是单人预览构建，同样需要你自己的游戏文件。该域名本次核验时连接超时，打不开就从官网首页的入口点进去。

macOS 用户注意：首次打开可能被 Gatekeeper 拦，需要在"系统设置 → 隐私与安全性"里放行。Windows 上如果装了杀软，独立 exe 首次运行也可能被拦一次。

## 上手二：想改、想编译、想贡献

开发者的门槛比想象中低——Rust 工具链 + 一个 C++ 构建环境：

```bash
# 1) 准备环境
#    Windows：安装 Rust 时勾选 Visual Studio C++ build tools
#    macOS：xcode-select --install
#    Debian/Ubuntu：
sudo apt install build-essential libasound2-dev libxkbcommon-x11-0 pkg-config

# 2) 拉代码（需要 Rust 1.97+）
git clone https://github.com/YuriPlanet/vera20k.git
cd vera20k

# 3) 配置游戏路径
cp config.toml.example config.toml
# 编辑 config.toml，把 ra2_dir 指向你的游戏目录，例如：
# [paths]
# ra2_dir = "C:/Westworld/RA2"

# 4) 跑起来
cargo run --release --bin vera20k
```

`config.toml` 里除了 `ra2_dir`，还可以指定 `settings_dir`、默认启用的 Mod、以及 INI 根文件覆盖——换规则集不用改代码。

仓库结构大致是 `crates/`（引擎各模块）、`src/`（主程序）、`tests/`、`tools/`（构建、测试、资源检查、与原版行为对比的 native oracle）、`docs/`（Modding、Ares/Phobos/Kratos 兼容性说明）。CI 有 Linux 与 Windows 两套库测试。

## 它为什么能做到 2 万单位

README 给出的架构只有三块，但划分方式很关键：

```text
Application（输入、菜单、音频、平台集成）
      │  命令 ↓        ↑ 世界状态
Simulation（游戏状态与逻辑，确定性）
      │  绘制数据 ↓
Rendering（用原版美术资源，GPU 绘制地形/单位/建筑）
```

**Simulation 与 Rendering 彻底分离、且模拟是确定性的**。这是 RTS 联机同步和"大规模单位不卡"的前提：逻辑层按固定步长推进，渲染层可以掉帧但不影响判定；同时确定性也让回放、断线重连、以及脚本化测试成为可能。

仓库里那套 `native_oracle` 对比工具也值得一看：它不是"猜原版怎么算"，而是拿原版行为做基准，逐项对比新引擎的输出。这是复刻类项目最费功夫、也最容易被忽略的部分。

另一个值得注意的细节写在 README 的"How we work"里：**贡献者在人类指导和审查下，用 AI 编码代理辅助开发和维护**。这大概是"用 25 年前的引擎 + 2026 年的工具链"最具体的一个样本。

## 和 OpenRA 有什么区别

两者经常被混为一谈，但目标不同：

| | OpenRA | VERA20K |
|---|---|---|
| 语言 | C# | Rust |
| 覆盖范围 | 重实现多部 C&C（含 RA1、TD、Dune 2000 等） | **专注**《尤里的复仇》 |
| 与原版兼容 | 有自己的规则体系，平衡性有改动 | 目标是与零售版 YR 的文件格式、INI、Ares/Phobos/Kratos 扩展兼容 |
| 上手成本 | 自带免费素材，装了就能玩 | 必须自备正版游戏文件 |
| 定位 | 独立重制 + 现代化 | 兼容性复刻 + 大规模战斗 |

简单说：**想立刻免费开一局，选 OpenRA；想用原版手感打 30 人 2 万单位，选 VERA20K。**

## 版权边界：这件事必须说清楚

VERA20K 的做法在开源复刻里算克制：

- 源码 GPLv3，**不包含** `gamemd.exe` 或其他零售文件，玩家自备；
- 明确声明与 EA 无关联、未获背书；
- `Command & Conquer`、`Red Alert`、`Yuri's Revenge` 是 EA 商标，零售文件版权归 EA；
- 截图与应用图标使用了 EA 拥有的游戏美术；
- 独立品牌美术保留所有权利。

这意味着两件事：**个人玩没问题；但拿它做商业分发、打包售卖、或宣称官方，都越界。** 想 fork 或做整合包，先读 `LEGAL.md` 的附加条款。

## 想参与的话

| 渠道 | 入口 |
|---|---|
| Discord | `discord.gg/kmjRUn5m5F` |
| QQ 群 | 1097193563 |
| B 站 | VERA20K / Rust红警 |
| 代码贡献 | 仓库 `CONTRIBUTING.md`；官方点名欢迎重构、性能、寻路、UI/UX、随机地图生成 |
| 捐赠去向 | 按 TIBTRE 贡献账本分配给贡献者 |

官方也列了两个非官方移植：Nintendo Switch（Gitee 上的 `chumenzuoguai/vera20k-switch`）与 HarmonyOS PC（`IChuJianI/HRA20K`）。这类移植不受官方支持，出问题别去官方仓库提 issue。

## 核验摘要

| 项目 | 核验结果 |
|---|---|
| 仓库 | `YuriPlanet/vera20k`，Rust，GPL-3.0 |
| Star / Fork | 1,105 / 181（本次核验） |
| 创建时间 | 2026-03-29 |
| 最新 Release | v0.4.7（官网首页仍展示 0.4.6） |
| 是否分发游戏本体 | 否，README 与 LEGAL.md 均明确 |
| 文档完整性 | 有 Modding、Ares/Phobos/Kratos、Wasm、INI、构建、地图工具的独立文档，另有 Documentation Atlas 站点 |
| 已知短板 | 战役未完成、在线对战为实验性、部分 Phobos 特性未移植、172 个开放 issue |

## 结语

VERA20K 值得关注的点，不只是"又有人重写了红警"。它同时是三件事的样本：

1. **老游戏的可持续路径**——不打包盗版资源，只重写引擎，让正版玩家在新平台上继续玩；
2. **确定性模拟架构的价值**——2 万单位不是靠堆显卡，而是靠逻辑与渲染解耦；
3. **AI 辅助工程的现实形态**——不是"AI 自动写完一个引擎"，而是人类定方向、AI 写实现、人来做审查与兼容性验证。

如果你只是想重温一把，下载 45 MB 就能开局；如果你想找点有意思的活干，这个仓库的 172 个开放 issue 里，大概率有一个适合你。

## 参考资料

- 官网：<https://vera20k.org/>
- 中文页面：<https://vera20k.org/zh/>
- 网页版预览：<https://ra20k.com/>
- GitHub 仓库：<https://github.com/YuriPlanet/vera20k>
- README：<https://github.com/YuriPlanet/vera20k/blob/main/README.md>
- 法律声明：<https://github.com/YuriPlanet/vera20k/blob/main/LEGAL.md>
- 最新 Release：<https://github.com/YuriPlanet/vera20k/releases>
- 文档总览：<https://yuriplanet.github.io/vera20k/atlas/>
- OpenRA（对照）：<https://github.com/OpenRA/OpenRA>

来源字段：2026-12-03｜VERA20K 官网与 GitHub 仓库｜https://vera20k.org/ ｜Rust 重写的《红警2：尤里的复仇》开源引擎，GPLv3、跨平台、支持 30 人 2 万单位，遭遇战与联机可用、战役未完成｜适合老 RTS 玩家了解现状与上手方式，也适合对确定性模拟架构、开源游戏复刻与合法边界感兴趣的开发者。
