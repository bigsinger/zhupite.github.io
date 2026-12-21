---
layout: post
title: "Velxio：浏览器里写 Arduino/ESP32/Raspberry Pi，编译后跑在 40 块真实开发板上，v3.0 怎么用"
categories: [tool]
description: "Velxio 是浏览器端的 Arduino/ESP32/树莓派多板模拟器：写 C++/MicroPython/ESP-IDF，编译后跑在 40 块开发板、5 个 CPU 家族的模拟上，带 150+ 电子元件、示波器与虚拟 WiFi。双许可：AGPLv3 免费，商用需购买商业授权。"
tags:
  - Velxio
  - Arduino
  - ESP32
  - 模拟器
  - 工具介绍
---

> **⚠️ 许可先看**：Velxio 是**双许可**——AGPLv3（个人/教育/开源免费）与商业授权（闭源产品/SaaS 付费）。AGPL 下商用也行，但必须把修改与网络部署的源码按同许可开源；做不到就买商业授权。所有贡献者都要签 CLA。

## 一句话结论

Velxio 是一个**浏览器里的嵌入式开发模拟器**（灵感来自 Wokwi）：写 Arduino C++、MicroPython、ESP-IDF 或 Python，点编译，在 **40 块开发板、5 个 CPU 家族**的模拟上直接跑——Arduino Uno、ESP32、ESP32-C3、树莓派 Pico、树莓派 3/5 都有，配 150+ 电子元件、示波器、虚拟 WiFi 与 MQTT。免安装在线用，也能 Docker 自托管。

## 它是什么

| 项目 | 说明 |
|---|---|
| 项目 | davidmonterocrespo24 / velxio（velxio.dev） |
| 定位 | 多板嵌入式模拟器 + 电路仿真（浏览器） |
| 支持语言 | Arduino C++、MicroPython、ESP-IDF（C）、Python |
| 规模 | 40 块板、5 个 CPU 家族、150+ 交互式电子元件 |
| CPU 家族 | AVR8（ATmega/ATtiny）、ARM Cortex-M（RP2040/STM32）、Xtensa（ESP32/S3）、RISC-V（C3/C6）、ARM Cortex-A Linux（树莓派 0–5） |
| 许可证 | **AGPLv3（免费）/ 商业授权（付费）双许可** |
| 当前版本 | v3.0.6（2026-12-09） |
| 在线入口 | <https://velxio.dev>（零安装） |
| 热度 | 约 4,613 Star / 528 Fork |

## 两种运行方式（决定你能用哪些板）

| 方式 | 覆盖 | 说明 |
|---|---|---|
| **浏览器内模拟** | AVR（Uno/Nano/Mega/ATtiny85）、RP2040（Pico/Pico W） | 基于 avr8js / rp2040js，完全在页面里跑，数据不出本机 |
| **后端 QEMU 模拟** | ESP32 家族、STM32、Raspberry Pi Linux | 后端起真实 QEMU 机器，GPIO 与串口流式渲染到画布 |

自托管 Docker 镜像内置 **Arduino、树莓派 Pico、ESP32** 三族；STM32、树莓派 Linux、品牌合作板（M5Stack、Pimoroni、Seeed、DFRobot 等）只在在线版提供（部分需付费档或 Velxio Desktop）。

## 板级速览

| 家族 | 代表板 | 语言 | 运行位置 |
|---|---|---|---|
| Arduino / AVR | Uno、Nano、Mega 2560、ATtiny85 | Arduino C++ | 浏览器（自托管/在线） |
| Raspberry Pi Pico | Pico、Pico W | C++、MicroPython | 浏览器 |
| ESP32 | DevKit V1、CAM、Wemos Lolin32 Lite | C++、MicroPython、ESP-IDF | QEMU（自托管/在线） |
| ESP32-S3 / C3 | DevKit、XIAO、Nano ESP32、SuperMini | 同上 | QEMU |
| STM32 | Blue Pill、Black Pill、F4 Discovery | Arduino C++ | 在线付费/Desktop |
| Raspberry Pi Linux | Zero、1B+–5，真 Linux + Python 终端 | Python | 在线付费/Desktop |
| 品牌合作板 | M5Stack Cardputer、Badger 2350、XIAO Sense 等 | C++、MicroPython、ESP-IDF | 在线免费（UNIHIKER 需付费） |

## 核心功能

| 功能 | 说明 |
|---|---|
| 编辑器 | Monaco：语法高亮、自动补全、暗色主题、多文件工作区（.ino/.h/.cpp/.py） |
| 编译 | arduino-cli 后端，输出 .hex/.bin，完整编译控制台 |
| 外设 | 真实 ATmega/RP2040 模拟：GPIO、定时器、UART、ADC、SPI、I2C、PWM，~60 FPS 循环 |
| 仪表 | 示波器（GPIO 约 8ns 分辨率）、SPICE 电气层（显示电流/电压/短路） |
| 虚拟网络 | ESP32 加入虚拟 AP、拿 IP，经公共 MQTT broker 收发消息 |
| 自定义芯片 | 用 C 写自己的 IC，编译成 WebAssembly 摆到画布上 |
| 示例库 | 400+ 可运行项目（含 100 Days 100 IoT Projects），按板子/难度/主题筛选 |
| MicroPython | 内置 REPL 终端 |

## 怎么开始

### 在线（推荐先用这个）

打开 <https://velxio.dev> → 选板子 → 写代码 → Play。不需要装任何东西；平板/手机也能用（触屏画电路、双指缩放）。

### Docker 自托管

```bash
docker run -d --name velxio -p 3080:80 \
  -v velxio-data:/app/data \
  -v velxio-arduino-libs:/root/.arduino15 \
  -v velxio-arduino-user-libs:/root/Arduino \
  -v velxio-ccache:/var/cache/ccache \
  -v velxio-build:/var/lib/velxio-build \
  ghcr.io/davidmonterocrespo24/velxio:master
```

**卷很重要**：不挂载 `velxio-build` 等命名卷，容器重启会清掉 ESP-IDF 构建缓存，首次编译从 5–30 秒变 5–7 分钟。

浏览器要求：需 WebAssembly + Web Workers（Chrome/Edge 为测试基准；Firefox/Safari 欢迎报问题）。从浏览器刷真板用 Web Serial（仅桌面 Chrome/Edge/Opera）。

### 从源码跑

```bash
git clone https://github.com/davidmonterocrespo24/velxio.git && cd velxio
# 终端1：后端
cd backend && python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8001
# 终端2：前端
cd frontend && npm install && npm run dev
```

首次还要配 arduino-cli core（AVR / rp2040 / ATTinyCore 三套）；ESP32 编译需 ESP-IDF v5.5.4 + arduino-esp32 3.3.10（Docker 镜像内置，手动装见 ESP32_EMULATION.md）。

## 许可与贡献

| 场景 | 许可 | 费用 |
|---|---|---|
| 个人 / 教育 / 开源（AGPL 合规） | AGPLv3 | 免费 |
| 闭源产品 / SaaS | 商业授权 | 付费 |

- 硬件伙伴（DFRobot、M5Stack）链接是**联盟链接**，模拟器本身 AGPL 免费不受影响；
- 所有贡献者必须签 **CLA**（PR 评论 "I have read the CLA Document and I hereby sign the CLA"），以保证双许可有效；
- 技术细节、QEMU 桥、MCP server 与路线图在仓库 `docs/`。

## 适合谁 / 不适合谁

**适合**：没有开发板的学生/爱好者（浏览器免费板子够学）；要做固件冒烟测试、又不想要硬件的 CI 团队；想演示 IoT demo 的人；MicroPython/ESP-IDF 学习与对比测试。

**不适合**：**闭源商用又不愿买授权**的团队（AGPL 义务会咬人）；需要 STM32/树莓派 Linux 模拟的免费用户（在线付费档才有）；时序/射频敏感场景（模拟器快，但真实外设行为仍以真板为准）；只想离线又不想 Docker 的环境。

## 项目现状

| 指标 | 值 |
|---|---|
| 仓库 | `davidmonterocrespo24/velxio`，TypeScript |
| Star / Fork | 约 4,613 / 528 |
| 最新版本 | v3.0.6（2026-12-09） |
| 许可证 | AGPLv3 + 商业授权双许可（GitHub 标 NOASSERTION） |
| 创建时间 | 2026-03-03，迭代活跃（当日仍有推送） |
| 生态 | 基于 avr8js、rp2040js、wokwi-elements（灵感来源 Wokwi） |

## 结语

Velxio 把 Wokwi 式的"浏览器写板子"扩展到了**更多 CPU 家族和真实 Linux 板**：浏览器内跑 AVR/Pico，后端 QEMU 跑 ESP32/STM32/树莓派，还带示波器、SPICE 电路层和虚拟 WiFi。

对学习者，在线免费档的 Arduino/Pico/ESP32 足够日常；对团队，自托管镜像适合 CI 冒烟测试。唯一要盯紧的是**许可**：AGPL 还是商业授权，上线前先想清楚。

## 参考资料

- 仓库：<https://github.com/davidmonterocrespo24/velxio>
- 在线版：<https://velxio.dev>
- Releases：<https://github.com/davidmonterocrespo24/velxio/releases>
- 文档：<https://velxio.dev/docs>
- ESP32 模拟技术文档：<https://github.com/davidmonterocrespo24/velxio/blob/master/docs/ESP32_EMULATION.md>

来源字段：2026-12-21｜GitHub 仓库、README 与 Release（v3.0.6，2026-12-09）｜https://github.com/davidmonterocrespo24/velxio ｜Velxio v3.0 介绍：浏览器内 Arduino/ESP32/树莓派多板模拟器，40 板 5 CPU 家族、150+ 元件、QEMU 后端与虚拟 WiFi；AGPLv3/商业双许可｜适合无硬件的嵌入式学习者、固件 CI 冒烟测试与 IoT demo 场景；文中不含模拟器实现原理。
