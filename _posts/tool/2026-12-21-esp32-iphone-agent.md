---
layout: post
title: "ESP32 iPhone Agent：7 美元的 ESP32 当眼睛和手，让 AI 像人一样用你的 iPhone——无越狱、无 Mac"
categories: [tool]
description: "Manina AI（ESP32 iPhone Agent）：一个 7 美元 ESP32-S3 板子当眼睛（AirPlay 收屏幕）和手（USB/蓝牙 HID 触控），任何 OpenAI 兼容视觉模型当大脑，让 AI 像人一样操作真实 iPhone——无越狱、无 Mac、无开发者账号。支持 iOS 16.4+ 与 Android 6.0+，附 MCP server 可接 Claude Code/Codex。"
tags:
  - ESP32
  - iPhone 自动化
  - AI Agent
  - MCP
  - 工具介绍
---

> **⚠️ 负责使用 + 供应链防身（先读）**：官方要求——**只自动化你自己拥有或获准操作的设备，并让停止控制随时在手边**。另一个来自官方的明确警告：**只按本仓库或 manina.ai 上的安装说明操作，绝不运行 issue/评论里出现的一行"快速安装"命令（`iex(irm...)` 之类）**——那是投毒攻击的经典入口。

## 一句话结论

ESP32 iPhone Agent（Manina AI）让 **AI 模型像人一样操作一台真实的 iPhone**：一个 **7 美元的 ESP32-S3 板子**当"眼睛"（AirPlay 收屏幕画面）和"手"（USB/蓝牙 HID 模拟鼠标键盘），配任意 OpenAI 兼容的视觉模型当"大脑"。**不需要 Mac、不需要开发者账号、不需要越狱**——刷好固件后，iPhone 就能完全独立地自己跑任务（官方演示：自己完成一节 Duolingo 课程，8 倍速、零人手）。

## 它是什么

| 项目 | 说明 |
|---|---|
| 项目 | onehumanbeing / esp32-iphone-agent（manina.ai） |
| 定位 | 用真实 iPhone 的 AI 手机 Agent（硬件 + 固件 + App + 模型） |
| 许可证 | MIT（`airplay/` 目录 GPL-3.0，`skills/` MIT-0） |
| 硬件 | Seeed Studio XIAO ESP32S3（外置天线版，约 $7，非 Sense） |
| 兼容 | iPhone 8+（iOS 16.4+）、Android 6.0+ |
| 形态 | App Store / Google Play / TestFlight + 浏览器一键刷固件 |
| 热度 | 约 6,334 Star / 870 Fork |
| 创建时间 | 2026-10-11（新项目，当日仍有推送） |

## 为什么是"一块板子"而不是 Mac

大多数 iPhone Agent 要把手机拴在电脑上跑 Xcode + WebDriverAgent。这里用 7 美元的板子**取代整台电脑**：

| | ESP32 iPhone Agent | 电脑系绳方案（WebDriverAgent / CoreDevice / idevice） |
|---|---|---|
| 需要什么 | **一台 iPhone + 一块 $7 板子** | Mac + Xcode + 开发者工具 |
| 配置 | 浏览器刷机 + 应用商店装 App + 引导 | clone、编译、装依赖、签名辅助程序 |
| 对 iPhone 的改动 | 开 AssistiveTouch（App 内引导） | 开发者模式、USB 信任与配对 |
| 运行中 | **只有手机，随身带走** | 电脑必须保持唤醒并连着 |

权衡：板子要 7 美元；每一步操作要几秒；热点模式走蜂窝流量（也可在设置里连 2.4GHz 家庭 Wi-Fi 走 LAN）。

## 三步开始

| 步骤 | 做法 |
|---|---|
| 1. 买板子 | Seeed Studio XIAO ESP32S3 外置天线版（8MB PSRAM，**不是** Sense；Plus 也可但需本地刷机） |
| 2. 一键刷机 | Chrome/Edge 打开 **manina.ai/install**，USB 连接，约 30 秒刷完 |
| 3. 装 App 并引导 | App Store 装 **Manina AI**，完成 App 内 4 步：BLE 配对 → 屏幕镜像到 "ESP32 Agent" → 开启 AssistiveTouch（自动校准）→ 选免费 AI 线或填自己的 API key |

然后就能下任务："打开设置并进 Wi-Fi" → 点 Start（也能用 Siri、快捷指令、小组件、控制中心触发）。

## 工作原理（一句话版）

```text
iPhone ──屏幕镜像(Wi-Fi)──▶ ESP32-S3（AirPlay，H.264 TCP:7201）
   ▲                                          │
   └── USB/蓝牙 HID ◀── BLE 命令 ◀── ESP32 Agent App（同一台 iPhone）
```

- **眼睛（AirPlay）**：板子开热点（或连你的 2.4GHz Wi-Fi），把 H.264 帧原样转发到 TCP `:7201`，MCU 不解码；
- **手（USB/蓝牙 HID）**：标准鼠标+键盘，AssistiveTouch 把指针点击/拖拽转成点按/滑动；
- **闭环大脑（App）**：后台解码画面（Dynamic Island 显示状态），跑 planner + actor 模型，细点之前先归位并**视觉重校准相对指针**，验证屏幕变化，全程录制可回放。

## 模型

| 模型 | 说明 |
|---|---|
| **Manina-4B-HD-1.0** | 开源权重 4B 定位模型（基于 Qwen3.5-4B，零用户数据）：单次 1,280 视觉 token，**ScreenSpot-v2 mobile 96.81%**（未标注图标 93.36%，公开榜上仅两个 72B 模型更高）；非商用研究许可 |
| **Manina-4B-Lite-1.0** | 托管 Locate & Act API：**84 ms /v1/locate、113 ms /v1/act**（P50/A100），已服务 2,250+ TestFlight 用户的 50%+ 实时步骤 |
| 其他 | App 支持**任何 OpenAI 兼容的视觉端点**；有内置免费 AI 线（繁忙 503 时可换自己的 key） |

快速上手：`POST /v1/locate` 传截图 + 目标描述（"蓝色 Login 按钮"），返回点击坐标 `{'x':1203,'y':330}` 和是否在屏上；$0.0003/次、报错免费、注册送 $0.10。

## 接进你的编码 Agent（MCP / CLI）

- **MCP server**：`claude mcp add esp32agent -- npx -y esp32agent mcp`（Codex 同理），配对后就能让 Claude Code/Codex 驱动真实 iPhone（板子固件 v0.2.2+，无需 iOS App）；
- **esp32agent CLI**：配对、net join 等操作；
- **Manina CLI**（`npm i -g manina`）：从 Mac 用 AirPlay+蓝牙驱动 iPhone，或 adb 驱动 Android；
- **skydive 实验**：`manina skydive` 无需 ESP32，用 ChatGPT Skydive 账号即可语音控制手机。

## 许可与社区

- 主仓库 **MIT**；`hardware/hid_bridge/src/airplay/` 为 GPL-3.0（链接的固件二进制因此整体 GPL-3.0）；`skills/` 为 MIT-0；
- 引用 Manina-4B-HD-1.0 请引技术报告（arXiv:2612.00985）；
- 社区竞品对照：boboabw/phone-agent（最接近，本项目加了板载 AirPlay 眼睛）、ja1chen/actell（需开发者模式）、yoyicue/glassbox（需 macOS + PicoKVM）。

## 适合谁 / 不适合谁

**适合**：想给 Claude Code/Codex 加"能操作真实 iPhone"能力的开发者（MCP 接入 10 分钟）；App 自动化测试与回归的个人/小团队；研究手机 GUI grounding 模型的人（开源权重 + ScreenSpot-v2 高分）；想体验"手机自己完成任务"的爱好者。

**不适合**：**打算让它去操作别人设备/账号的人**（红线）；不能接受屏幕镜像画面经本地板子转发、模型供应商可能看到对话内容的人；追求企业级稳定性与官方支持的人（社区项目）；没有 USB-C iPhone 又不想用蓝牙模式的 Lightning 用户（Lightning 要蓝牙模式或 Camera Adapter）。

## 项目现状

| 指标 | 值 |
|---|---|
| 仓库 | `onehumanbeing/esp32-iphone-agent`，Swift 为主 |
| Star / Fork | 约 6,334 / 870 |
| 许可证 | MIT（部分 GPL-3.0 / MIT-0） |
| 平台产物 | iOS App / Android App（0.2.25，2026-12-21）/ 固件 / MCP / CLI |
| 创建时间 | 2026-10-11，当日仍有推送 |

## 结语

这个项目把"手机 Agent"的硬件成本从"一台 Mac"压到"一块 7 美元的板子"，且**不改 iOS 系统**（无越狱、无开发者模式）。它的三层设计很干净：AirPlay 当眼睛、HID 当手、App 当闭环大脑——接 MCP 后，Claude Code 直接获得"真实 iPhone"作为可操作设备。

想玩的人记住三件事：**只操作自己的设备、只信仓库和 manina.ai 的安装说明、把停止按钮放在手边**。然后就是买板子 → 网页刷机 → App 引导四步。

## 参考资料

- 仓库：<https://github.com/onehumanbeing/esp32-iphone-agent>
- 官网：<https://manina.ai/>
- 技术报告：<https://arxiv.org/abs/2612.00985>
- 中文 README：<https://github.com/onehumanbeing/esp32-iphone-agent/blob/main/README.zh-CN.md>

来源字段：2026-12-21｜GitHub 仓库、README 与 Release（android-app-0.2.25，2026-12-21）｜https://github.com/onehumanbeing/esp32-iphone-agent ｜ESP32 iPhone Agent 介绍：7 美元 ESP32-S3 当 AirPlay 眼睛 + HID 手，让 AI 操作真实 iPhone/Android，无越狱无 Mac；MIT｜适合想给编码 Agent 接真实手机能力的开发者；本文不含固件与 App 实现细节。
