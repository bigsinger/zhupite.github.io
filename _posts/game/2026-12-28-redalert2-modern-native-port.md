---
layout: post
title: "redalert2-modern：红警 2 原生移植——Mac、iPhone、Windows 上重编译版，无模拟无 Wine，需要你自己的游戏文件"
categories: [game]
description: "redalert2-modern 把红警 2（及尤里的复仇）移植成原生 App（Mac Apple Silicon、iPhone/iPad、Windows x86_64，另有社区 Linux/Android 构建）：C++ 反编译重建树 + SDL3 平台层 + 现代 clang 编译，无模拟/Wine/Rosetta；仓库不含任何游戏资源，需指向你自己的红警2 安装目录。GPL-3.0。"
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

来源字段：2026-12-28 ｜ GitHub 仓库、README 与 Release（v0.1.13-preview，2026-12-25）｜ https://github.com/meastes/redalert2-modern ｜ redalert2-modern 介绍：红警 2/尤里的复仇原生移植（Mac/iPhone/Windows，社区 Linux/Android），来自 redalert2-decomp rebuild tree，无模拟无 Wine，需自备游戏文件，GPL-3.0 ｜ 适合想在多平台玩原味红警 2 的正版玩家/开发者；文中不含反编译重建实现细节。
