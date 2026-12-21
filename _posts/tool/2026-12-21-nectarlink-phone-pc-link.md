---
layout: post
title: "NectarLink：手机和 PC 合二为一——通知、短信、通话、剪贴板、文件、投屏一把通，v0.1.7 怎么用"
categories: [tool]
description: "NectarLink 是本地优先、端到端加密、无账号无云的开源手机-PC 协同工具：通知与回复、短信/微信/Telegram 消息、电话、剪贴板、文件互传、照片备份、屏幕镜像、手机 App 开成 PC 窗口，还能把手机当摄像头/麦克风。应用层 GPL-3.0，核心 MPL-2.0。"
tags:
  - NectarLink
  - 手机电脑协同
  - 端到端加密
  - 开源工具
  - 工具介绍
---

> **定位说明**：本文只介绍 NectarLink 是什么、能做什么、怎么开始用，不展开安全模型与协议实现原理。

## 一句话结论

NectarLink 是一个**把手机和 PC 合二为一**的开源工具：通知、短信/微信/Telegram 消息、电话、剪贴板、文件互传、照片备份、屏幕镜像、把手机 App 开成 PC 上的独立窗口，还能把手机当摄像头/麦克风。**本地优先、端到端加密、不注册账号、不上云**，Windows / Linux / macOS 都能连 Android。

## 它是什么

| 项目 | 说明 |
|---|---|
| 项目 | thtbee / nectarlink（nectarlink.org） |
| 定位 | Android ↔ PC 一体化协同（Windows / Linux / macOS 预览版） |
| 许可证 | **应用层 GPL-3.0-or-later；核心库 MPL-2.0**（字体 OFL-1.1、文档 CC BY 4.0、MCP/CLI 部分 GPL） |
| 隐私 | 本地优先、端到端加密、无账号、无云 |
| 当前版本 | v0.1.7 "Pollen"（2026-12-14） |
| 技术栈 | Rust（Qt Quick 桌面）+ Kotlin/Jetpack Compose（Android，API 26+） |
| 热度 | 约 10,457 Star / 822 Fork |
| 作者 | Bee（@thtbee_，X 上公开开发） |

**它想解决什么**：作者自己的痛点——通知和消息用 Phone Link、剪贴板用 KDE Connect、文件用 LocalSend，三个工具各管一摊。于是做了一个全都要的。

## 功能全景（八组）

| 组 | 功能 |
|---|---|
| **通知与消息** | PC 上看通知（含回复、操作、进度类 Live Update、一次性验证码的 Copy code 按钮）；短信/彩信 + RCS、WhatsApp、Telegram、Signal 等统一收件箱，可回复、发图、新开会话 |
| **通话** | PC 上看谁来电、接听/拒绝/挂断 |
| **剪贴板** | 一端复制另一端粘贴；可选加密历史；**密码管理器内容默认不发**（需开"Sync copied passwords"），一次性验证码不留在历史 |
| **文件与照片** | 双向文件/文件夹互传（Wi-Fi 速度、断线续传、资源管理器右键 Send to、手机存储映射）；照片浏览 + 自动备份（按年月归档、永不删除）；与 LocalSend 设备互通、QR 码分享 |
| **屏幕与 App** | 屏幕镜像（最高 120 FPS、带声音、可截图录屏）；手机 App 在 PC 上**各自独立窗口**运行；PC 键盘直接在手机上打字（无需镜像）；手机端遥控 PC（触控板、空中鼠标、语音输入、演示遥控） |
| **反向控制** | PC 屏幕投到手机并可控制；Deck（Stream Deck 式按钮网格，支持媒体/快捷键/OBS）；锁屏/睡眠/唤醒 PC |
| **音频设备** | 手机当 PC 的**摄像头**（Zoom/Teams/Meet/OBS 可用）；手机当**麦克风**（经虚拟音频线，如 VB-CABLE）；手机当扬声器；手机当录音笔（直接存 PC） |
| **Handoff** | 链接、地图、视频（同时间戳）跨设备接力打开 |

值得单独点名的两个设计：**剪贴板默认不传密码、一次性验证码不进历史**；**Photo backup 只增不删**。

## 配对与开始（74 秒搞定）

1. PC 装桌面端，手机装 Android App（APK / F-Droid / Google Play）；
2. 配对三选一：**PC 显示 QR 码 → 手机扫码**；手机就近设备列表选 PC 后比对 **6 位数字码**；或 USB 线 + `adb`；
3. **每个功能独立开关**，敏感功能（通话、文件、摄像头等）默认关闭，按需打开。

注意：Windows 安装包暂未代码签名（SmartScreen 要选"仍要运行"）；macOS 预览版未经过 Apple 签名，首次打开需按 Getting started 处理。

## 隐私设计（值得看）

官方主动交代了遥测细节：

- 每日匿名计数只含：应用版本/渠道、平台、OS 版本、手机品牌型号、昨日功能结果计数；
- 带一个**随机 128-bit ID，仅用于统计安装数**；
- **PC 与 GitHub 构建默认开，F-Droid 构建默认关，Google Play 构建首次询问且默认关**；Debug 构建不发任何数据；
- Android 安装后（或开启后）**等一天**才开始计数。

对"手机+PC 协同"这类高敏感工具，把遥测开关按渠道差异化，且明确列清单，算很坦诚的做法。

## 许可结构（为什么 GitHub 标 NOASSERTION）

| 部分 | 许可 |
|---|---|
| Android 应用 / 桌面应用 / 安装器 / vcam 等 | GPL-3.0-or-later |
| 核心库（protocol / core / FFI / ADB / 签名） | **MPL-2.0** |
| CLI 与 MCP server（`nectarlink-agent`） | GPL |
| 字体 | OFL-1.1 |
| 文档 | CC BY 4.0 |
| 图标品牌 | 见 TRADEMARKS.md |

协议是版本化且公开文档化的：QUIC（iroh）流上的长度前缀 CBOR 消息，端到端加密由核心库完成——细节在 security-model.md，本文不展开。

## 适合谁 / 不适合谁

**适合**：Windows 10/11 或 Linux 用户想用一套开源工具替代 Phone Link + KDE Connect + LocalSend 组合；对"无账号无云、数据留在本机"有硬要求的用户；需要手机当摄像头/麦克风做直播或会议的人；手机 App 想在 PC 上多开窗口提高效率的人；喜欢"每个功能独立开关、敏感默认关"这种控制感的用户。

**不适合**：iOS 用户（目前只支持 Android）；需要官方级代码签名与商店合规的公司环境（Windows/macOS 未签名，需自行评估）；对 GPL 义务敏感的团队（应用层 GPL 会传染衍生分发）；追求开箱即用、不想读指南的人。

## 项目现状

| 指标 | 值 |
|---|---|
| 仓库 | `thtbee/nectarlink`，Rust 为主 |
| Star / Fork | 约 10,457 / 822 |
| 最新版本 | v0.1.7 "Pollen"（2026-12-14） |
| 平台产物 | Windows x64/ARM64、Linux（deb/rpm/AppImage/aarch64）、macOS universal dmg、Android APK、CLI |
| 许可证 | 双许可结构（见上表） |
| 创建时间 | 2026-10-04，迭代极快（2,478 commits，当日仍有推送） |

## 结语

NectarLink 把 Phone Link、KDE Connect、LocalSend 三个工具的能力收进一个**本地优先、端到端加密、无账号无云**的开源应用里，而且设计上很克制：功能按需开、敏感默认关、剪贴板不碰密码、备份只增不删。

对不想让手机数据过云端、又想要"手机和 PC 是一台设备"体验的人，它目前是最有希望的一个选择。上手就是扫码配对，然后逐个打开你需要的开关。

## 参考资料

- 仓库：<https://github.com/thtbee/nectarlink>
- 官网：<https://nectarlink.org/>
- 中文 README：<https://github.com/thtbee/nectarlink/blob/main/README.zh-CN.md>
- 用户指南：<https://github.com/thtbee/nectarlink/blob/main/docs/guide/README.md>
- 隐私与安全：<https://github.com/thtbee/nectarlink/blob/main/docs/guide/privacy-and-security.md>
- Releases：<https://github.com/thtbee/nectarlink/releases>

来源字段：2026-12-21｜GitHub 仓库、README 与 Release（v0.1.7，2026-12-14）｜https://github.com/thtbee/nectarlink ｜NectarLink v0.1.7 介绍：本地优先、端到端加密的 Android-PC 协同工具，通知/消息/通话/剪贴板/文件/投屏/手机当摄像头麦克风；应用层 GPL-3.0、核心 MPL-2.0｜适合不想把手机数据上云的 Windows/Linux 用户；文中不含安全模型与协议实现原理。
