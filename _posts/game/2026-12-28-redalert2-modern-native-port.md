---
layout: post
title: "redalert2-modern：红警 2 原生移植——Mac、iPhone、Windows 上重编译版，无模拟无 Wine，需要你自己的游戏文件"
categories: [game]
description: "redalert2-modern 把红警 2（及尤里的复仇）移植成原生 App（Mac Apple Silicon、iPhone/iPad、Windows x86_64，另有社区 Linux/Android 构建）：C++ 反编译重建树 + SDL3 平台层 + 现代 clang 编译，无模拟/Wine/Rosetta；仓库不含任何游戏资源，需指向你自己的红警2 安装目录。附 ra2-decomp 调研：尤里复仇 gamemd.exe 1.001 的匹配反编译，99.9% 字节级一致、19,347/19,353 函数已匹配。GPL-3.0。"
tags:
  - red-alert-2
  - native-port
  - decompilation
  - sdl3
  - ios
---

## 一句话结论

redalert2-modern 把**《红色警戒 2》和《尤里的复仇》**做成了**原生 App**——**Mac（Apple Silicon）、iPhone/iPad、Windows x86_64**（另有贡献者维护的 Linux x86_64 与 Android arm64 构建）。它不是模拟器：代码来自 **redalert2-decomp 的 rebuild tree**（从红警 2 基础可执行文件 1.006 反编译重建、逐函数校对过的 C++），用现代 clang 编译 + SDL3 平台层——**没有模拟、没有 Wine、没有 Rosetta、没有原版代码在跑**。**你仍然需要自己的一份游戏文件**。

## 它是什么，不是什么

| | 说明 |
|---|---|
| 是什么 | 红警 2 / 尤里的复仇的原生重编译移植（Mac / iPhone / Windows；Linux、Android 为社区维护） |
| 不是什么 | 不是模拟器、不是 Wine/Rosetta 兼容层、不是自带游戏的整合包、不是 EA 官方产品 |
| 需要什么 | **你自己的红警 2 安装**（仓库与它构建的 App 里没有任何游戏内容：无 exe、mix、电影、地图、表、存档） |
| 数据从哪读 | 首次启动的 launcher 要你指到已安装的红警 2 文件夹；运行时从你自己的 `game.exe`（尤里复仇为 `gamemd.exe`）读取数据；**CD 检查已跳过** |
| 支持的 game.exe | 列在 `port/include/ra2port/game_builds.hpp`：基础 1.006（4,485,392 字节）及数据未变的副本（如签名的 4,489,184 字节 no-CD 版） |
| 许可 | GPL-3.0-or-later；vendored rebuild 另带 GPL + EA section 7 条款（**不授予 EA 商标权**）；非 EA 关联 |

**与站内那篇 VERA20K 的区别**：VERA20K 是用 Rust「重写」引擎；redalert2-modern 是把「反编译重建」的 C++ 原样编译到新平台——路线不同，都要求你有正版游戏。

## ra2-decomp 调研：这片移植的地基

redalert2-modern 的「重建树」来自 **gibbo101/ra2-decomp**——一个**匹配反编译（matching decompilation）**项目：把《红警 2：尤里的复仇》的 `gamemd.exe`（1.001）还原成**用原版编译器 Visual C++ 6.0 编译回去后字节级等于发行版**的 C++ 源码。每函数 matched，整 exe 可 link 回零售 CD 版。

| 项 | 说明 |
|---|---|
| 项目 | gibbo101 / ra2-decomp（★235 / 48 Fork，C++，2026-10-11 创建） |
| 是什么 | 尤里复仇 `gamemd.exe` 1.001 的匹配反编译：可读 C++ 源码，VC6 编译后逐字节等于原版 |
| 不是什么 | 不是可玩 release/remake/port；不放修复或新功能（源码保持原样）；不是 EA 官方源码、不分发游戏文件 |
| 许可证 | 游戏源码（`src/`、`include/`）GPL-3.0-or-later（含 EA 附加条款）；工具与数据 MIT |

### 进度（2026-12-24 状态）

- **3.81 MB / 3.82 MB 代码字节级一致（99.9%）**：19,353 个函数中 **19,347 个匹配**，其余 6 个是从可执行文件手写汇编重构的；
- 实时进度：`bytematch.dev/gibbo101/ra2-decomp`。

### AI 辅助，但「match」标准不放松

README 原话：**Made with AI assistance**——多数函数由 AI agents（Claude）在人类指导下匹配。但「算不算 match」的标准没放松：**只有 checker 证明编译字节与原版相等才计数**；用 casts over real objects 或硬编码地址之类的「替身」即便分数高也被拒。

### 三种整 exe 链接（tools/exelink）

| 链接 | 结果 |
|---|---|
| **Pinned link** | 每个函数/数据都在原地址 → 镜像与零售 1.001 每节一致；把 CD 的 link metadata（Rich header、时间戳、旧 checksum）放回后，**整个文件的 SHA-256 与零售 CD 相同** |
| **Native CD link** | VC6 自带 LINK、不用 /ORDER、原版运行时库 → 19,353 个函数与全部已知数据符号落在原址，**复现 CD 文件全部 4,813,072 字节** |
| **Unpinned link** | 普通 VC6 链接 489 个 object、符号零重复；在 Proton Experimental 下**打过两场完整四人遭遇战到记分屏**；存档与原版双向可读；**完整战役任务和联机未测** |

### 方法与来源

- 方法沿用 **Byte Tactics**（《横扫千军》的匹配反编译）：checker 用原编译器逐函数编译比字节 + agents 按模块推进；
- 尤里复仇源自 Tiberian Sun——数千函数从 OpenTS 的 TibSun archive 与 EA 以 GPL 发布的 Westwood 源码起步；其他红警 2 反编译项目提供了 twins、命名与整 exe link；
- 待办：最后 1 个 steered match（`MapGeneratorClass::Generate_Random_Map`）、更朴素的 native link、可跑的普通 build、43 个函数与约 310 个全局仍为地址式命名（`FUN_`/`DAT_`）。

### 怎么构建（Linux + Wine + VC6）

```sh
tools/setup_toolchain.sh
cp /path/to/your/gamemd.exe orig/gamemd.exe
uv run tools/checkall.py
```

两项目的关系写在 redalert2-modern 的 vendor 目录里：`vendor/ra2-rebuild`（红警 2 rebuild tree，pinned commit）用于红警 2 移植、`vendor/ra2-decomp`（尤里复仇 tree，gibbo101/ra2-decomp）用于尤里复仇移植、另有 `vendor/tibsun`（TibSun 头文件）。modern 的历史记录也写明：移植始于 redalert2-decomp 的 `ports-on-rebuild` 分支（lane P1–P11），后移出为独立仓库。

## 构建命令（macOS Apple Silicon）

| 命令 | 产物 |
|---|---|
| `./build.sh mac` | `build/mac/RA2.app`：红警 2 for Mac |
| `./build.sh ios simulator` | iPhone/iPad 应用（两作合一，模拟器） |
| `RA2_IOS_TEAM=<team id> ./build.sh ios device` | 真机签名版 `build/ios-device/RA2YR.app` |
| `./build.sh mac-one` | `RA2YR.app`：红警 2 + 尤里复仇合一的 Mac 应用 |
| `./build.sh windows` / `yr-windows` | `build/windows/RA2Native.exe` / `YRNative.exe`（各自自包含） |
| `./build.sh windows-one` | `build/windows-one/RA2/`：双作合一，`RA2.exe`（文件夹即应用） |
| `./build.sh linux` / `linux-one` | x86_64 Linux：`ra2-native` / `ra2yr-native` + `ra2-engine.so`、`yr-engine.so` |
| `./build.sh android` | `RA2YR.apk`：arm64 Android 9+ |
| `./build.sh all` | 依次构建 mac/mac-one/ios simulator/windows/yr-windows/windows-one |

**前置**：Xcode（iOS 需要，Mac 命令行工具即可）、CMake 3.24+、Ninja、Python 3；**llvm-mingw 20261020** 与 **SDL 3.4.2 源码**（自行解压到 `toolchains/` 或环境变量指定）；Windows 宿机构建需要 Git Bash/MSYS2，或按 PowerShell 步骤手动 CMake。

**签名状态**：Mac 与 Simulator 构建是 **ad-hoc 签名**，未公证；release 的 iOS 包**未签名**，需玩家用自己 Apple ID 自签。

## 功能要点

| 功能 | 说明 |
|---|---|
| **Launcher** | 启动时选红警 2 或尤里的复仇、游戏文件夹、下次跳过选项 |
| **Mods** | `Mods/<name>` 目录被优先读取（iOS 在 Files app 的 RA2 文件夹）；每作各自选择，Options → Enhancements → Mod；设置页可加 mod 与 map pack（支持 .zip/.rar 解压）；有 `mod.ini` 约定（Name/Game/SkipStartup/Renames/Sources） |
| **Enhancements** | 增强设置页（选项、模组、地图包等） |
| **存档互通** | 红警 2 存档在 Linux 与 Mac/Windows 构建间**双向**通过；尤里复仇存档在 Linux 与 Mac 间通过 |
| **自动检查** | 静态卫生检查（无需游戏）、`ra2-quick` 等带脚本输入的「实际游玩」检查、战役通关回放（`ra2-campaign-won`）、ASAN/UBSAN 构建检查 |
| **状态** | **Android** 由贡献者维护测试（维护者只在模拟器试过）；**Linux** 由贡献者构建测试（维护者未测，需 glibc 2.35+，自带 SDL3） |

## 许可与版权边界

- 源码 **GPL-3.0-or-later**；vendored rebuild 保留自己的 notices 与 LICENSE.md（GPL + Electronic Arts 的 section 7 条款，**不授予任何 EA 商标权**）；
- **Red Alert 2 是 Electronic Arts 的游戏**，本项目与 EA 无关联、未获背书；
- 仓库里**没有任何游戏文件**，也不分发；请自备你合法拥有的游戏副本。

## 适合谁 / 不适合谁

**适合**：想在**Mac / iPhone / iPad / Windows** 上玩原味红警 2、受够 Wine 折腾的玩家；手上有正版红警 2（1.006 或 no-CD 4,489,184 字节版）的人；想自己编译原生版的技术玩家；喜欢验证「反编译重建」这份工程成果的人（有逐函数校对和回放检查）。

**不适合**：**没有正版游戏文件的人**（没它什么也玩不了——这是项目明确的边界）；期待「下载即玩整合包」的用户；要开箱即用的普通玩家（要自己构建或下载 preview 发布包）；期待完美双作体验的人（**仍是 preview 版本** v0.1.13-preview，3 个开放 issue；Linux/Android 状态由社区维护）；在意签名/公证的用户（Mac ad-hoc、iOS 需自签）。

## 项目现状

| 指标 | 值 |
|---|---|
| 仓库 | `meastes/redalert2-modern`，C++ |
| Star / Fork | 约 121 / 23 |
| 最新发布 | v0.1.13-preview（2026-12-25） |
| 许可证 | GPL-3.0-or-later |
| 创建时间 | 2026-11-24（前身 2026-11-23 起于 redalert2-decomp 分支） |
| 开放 issue | 3 |

## 结语

redalert2-modern 是「反编译重建 → 原生编译」这条路线的一个具体范例：**同一份逐函数校对过的 C++ 重建代码，用现代 clang 编译到 arm64 + SDL3**，就把 25 年前的红警 2 带到了 Mac、iPhone 和 Windows 上——没有模拟器、没有 Wine。代价和边界也写得很坦率：**必须自备游戏文件**、preview 阶段、Linux/Android 是社区维护。

想试的人：**准备一份自己的红警 2 安装 → 看 docs/PLAYING.md → 拿 preview release 或自己 `./build.sh mac-one`**。

## 参考资料

- 仓库：<https://github.com/meastes/redalert2-modern>
- Releases：<https://github.com/meastes/redalert2-modern/releases>
- 游玩说明：docs/PLAYING.md（仓库内）
- iOS 安装：docs/INSTALL-iOS.md（仓库内）
- 地基项目：<https://github.com/gibbo101/ra2-decomp>
- 进度看板：<https://bytematch.dev/gibbo101/ra2-decomp>

来源字段：2026-12-28 ｜ GitHub 仓库、README 与 Release（redalert2-modern v0.1.13-preview，2026-12-25；ra2-decomp 状态 2026-12-24）｜ https://github.com/meastes/redalert2-modern · https://github.com/gibbo101/ra2-decomp ｜ redalert2-modern 介绍 + ra2-decomp 调研：红警 2/尤里的复仇原生移植（Mac/iPhone/Windows，社区 Linux/Android），来自 redalert2-decomp rebuild tree，无模拟无 Wine，需自备游戏文件；ra2-decomp 为尤里复仇 gamemd.exe 1.001 的匹配反编译，99.9% 字节一致、19,347/19,353 函数匹配、AI 辅助但 checker 立场不变；GPL-3.0 ｜ 适合想在多平台玩原味红警 2 的正版玩家/开发者；文中不含匹配反编译实现方法细节。
