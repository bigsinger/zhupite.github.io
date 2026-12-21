---
layout: post
title: "esp32sim：在浏览器里跑真·ESP32 固件，还能联网，v0.4.0 怎么玩"
categories: [tool]
description: "esp32sim 是 Rust 写的 ESP32 模拟器：不装驱动、不买开发板，在浏览器或本地跑未修改的 ESP32 固件，支持完整启动链、WiFi、屏幕、触摸、音频与摄像头建模，S3 上还有 JIT 加速。MIT 许可，可加载自己的固件。"
tags:
  - esp32sim
  - ESP32
  - 模拟器
  - 嵌入式
  - 工具介绍
---

> **定位说明**：本文只介绍 esp32sim 是什么、能跑什么、怎么开始用，不展开模拟器架构与实现原理。

## 一句话结论

esp32sim 是一个 **Rust 编写的 ESP32 模拟器**：打开网页就能把**未修改的真实 ESP32 固件**跑起来——不需要开发板、不需要云端、不需要订阅。它从芯片 mask ROM、第二级 bootloader 一路跑到你的应用，还模拟了板子上的屏幕、触摸、LED、按钮、音频、摄像头和 **WiFi**。MIT 许可，桌面版和浏览器版都有。

## 它是什么

| 项目 | 说明 |
|---|---|
| 项目 | mikroverk / esp32sim |
| 定位 | 无硬件运行真实 ESP32 固件的模拟器（桌面 + 浏览器） |
| 技术栈 | Rust；另有 WebAssembly 浏览器版 |
| 许可证 | MIT |
| 当前版本 | v0.4.0（2026-11-15） |
| 作者 | RISE 的 Joakim Eriksson 等三人 + 社区贡献者 |
| 与 Espressif 关系 | **非官方项目，与乐鑫无关联** |
| 试用入口 | <https://mikroverk.github.io/esp32sim/>（浏览器，零安装） |
| 热度 | 约 1,419 Star / 127 Fork |

**卖点一句话**：跑的是**真固件**，不是重写的 demo——mask ROM、bootloader、FreeRTOS、你的 app 一条链都不打补丁。ESP-IDF 编译出来的二进制直接喂给它就行。

## 支持的芯片

| 芯片 | CPU | 成熟度 | 代表板子 |
|---|---|---|---|
| **ESP32-S3** | 双核 Xtensa LX7 | **mature** | Waveshare Touch-LCD-4B、ESP32-S3-CAM、M5Stack StopWatch 等 |
| ESP32-C3 | RISC-V RV32IMC | draft | 仅 console |
| ESP32-C6 | RISC-V RV32IMAC | draft | Waveshare C6-LCD-1.47（含 802.15.4 射频）、XIAO C6 |
| ESP32（经典） | 双核 Xtensa LX6 | early | TTGO T-Display、Cheap Yellow Display、AI-Thinker CAM |
| ESP32-P4 | 双核 RISC-V | draft | P4-WIFI6-Touch-LCD-3.5（WiFi 走模拟 C6 协处理器） |
| ESP32-S31 | 双核 RISC-V | draft | ESP-Mosaico（显示/触摸/WiFi/音频/IMU/按键） |

**S3 是目前最完整的**，官方也在 S3 上做 JTAG lock-step 与真芯片对比；C3/C6 用 console diff 对比。C6 的 802.15.4（Thread/Zigbee 相关射频）已建模，可以跑 Contiki-NG 节点。

## 核心能力

| 能力 | 说明 |
|---|---|
| 完整启动链 | mask ROM → 第二级 bootloader → FreeRTOS → 你的 app，不打补丁 |
| WiFi | 用**未修改的 Espressif WiFi 库**：固件能扫描虚拟 AP、加入网络、拿 DHCP/DNS/NTP，甚至访问真实网络（含 HTTPS）；帧可导出 pcap 或在页面 Network 面板实时看 |
| 板级建模 | 屏幕绘制、触摸、LED、按键、音频输出、摄像头（AI-Thinker CAM 的 OV2640 支持 BMP/PPM 输入，约 10 FPS 原始 RGB565/YUV422 捕获） |
| 速度 | S3 带块缓存 + **JIT**，hello_world 比实时快约 30 倍 |
| 浏览器版 | 同一模拟器的 WebAssembly 构建，页面直接跑 |
| 脚本回放 | 用 script 驱动按键/触摸，自动跑一段固件并保存 wav/截图 |

## 能跑什么（官方 demo）

浏览器演示站上能直接玩的：

- **Linux 6.11 跑在 ESP32-S3 上**（svermigo 的 Linux-on-esp32-S3，有登录 shell）
- Atech 套件的 Pocket Synth 与 C64 SID 点唱机
- 480×480 LVGL 触摸面板 + SID 播放器
- pocket-tank：一个小 transformer 模型控制小鱼
- ESP32-C6 的 802.15.4 能量扫描器、两个 Contiki-NG 节点跑 RPL/IPv6
- C6 WiFi 站点 + 两个虚拟 AP，帧实时显示在 Network 面板
- MicroPython（ESP32_GENERIC v1.29.0 官方镜像）在 T-Display 上跑
- S31 ESP-Mosaico 的圆形 AMOLED 指南针（触摸+按键+马达）

**也可以加载你自己的固件**，任何受支持芯片的 ESP-IDF 构建都行。

## 怎么开始

### 方式一：浏览器零安装

打开 <https://mikroverk.github.io/esp32sim/>，选 demo 或上传自己的固件，直接跑。

### 方式二：本地预编译

Releases 里有 macOS / Linux 预编译包（esp32sim-0.4.0-macos-arm64.tar.gz 9.6 MB、linux-x86_64 36.4 MB 等），解压即用，不需要 Rust。

### 方式三：从源码构建

```bash
cargo build --release
tools/fetch-demo-assets.sh --no-linux   # 下载 mask ROM（不在仓库里）

# 跑一个 Atech 合成器固件 5 秒，输出音频与屏幕截图
./target/release/esp32sim --boot rom --rom web/wasm/fw/esp32s3_rev0_rom.elf \
    --bootloader $FW/atech-bootloader.bin --ptable $FW/atech-ptable.bin \
    --app $FW/atech-firmware.bin --script $FW/atech-script1.txt \
    --wav out.wav --tft-png tft.png --max-seconds 5
```

其他芯片用 `esp32sim-c3` / `esp32sim-c6` / `esp32sim-p4` / `esp32sim-s31` 或 `--chip esp32`。

跑自己的 ESP-IDF 构建、WiFi、脚本、浏览器版与调试，见 [Getting started](https://github.com/mikroverk/esp32sim/blob/main/docs/getting-started.md)。

## 文档清单

| 文档 | 内容 |
|---|---|
| Quick start | 装 Release、取 mask ROM、跑自己的固件 |
| Getting started | 各芯片运行、WiFi、脚本、浏览器构建 |
| CLI reference | 全部 flag、环境变量与输出文件 |
| Boards | 每块板子建模了什么、怎么加新板 |
| Architecture | 模拟器结构（原理向，不在本文范围） |
| Peripherals | 各外设建模的完整度 |
| Hardware testing | 与真芯片的对比方法 |
| README 总索引 | 芯片笔记、设计决策与计划 |

## 许可与第三方内容

- 主程序 **MIT**；QEMU 只用于核对指令语义，**没有复制代码**；
- mask ROM ELF（espressif/esp-rom-elfs）：Apache-2.0，下载所得不在仓库；
- Linux demo 镜像：GPL-3.0；MicroPython：MIT；pocket-tank：MIT；xterm.js：MIT；
- ESP-IDF ADC 校准数据：Apache-2.0（仓库内有 LICENSE-ADC 说明）。

## 适合谁 / 不适合谁

**适合**：没有开发板但想跑 ESP32 固件的学生与爱好者；CI 里想做固件冒烟测试的团队（无硬件、可脚本化）；在浏览器演示产品 demo 的人；嵌入式教学（学生不装驱动就能点按钮）。

**不适合**：要验证时序敏感外设（定时器、DMA 精度、射频性能）的场景——模拟器快，但真实射频/时序行为仍以真板为准；需要未建模外设的项目（先查 [Peripherals](https://github.com/mikroverk/esp32sim/blob/main/docs/peripherals.md) 文档）；必须 100% 复刻真实摄像头/音频采集链路的用户（CAM 走原始 RGB565/YUV422 捕获，JPEG+PSRAM 的 CameraWebServer 路径不支持）。

## 项目现状

| 指标 | 值 |
|---|---|
| 仓库 | `mikroverk/esp32sim`，Rust |
| Star / Fork | 约 1,419 / 127 |
| 最新版本 | v0.4.0（2026-11-15） |
| 创建时间 | 2026-08-25（新项目，迭代快） |
| 许可证 | MIT |
| 最近推送 | 2026-12-20 |

## 结语

esp32sim 的价值是"**没有硬件也能开发 ESP32**"：它把整条启动链和板级外设搬进模拟器，甚至 WiFi 都通到真实网络，浏览器里点开就能跑未修改的固件。

对刚入门的人，最省事的路是打开网页版跑几个 demo；对要进 CI 的人，用 CLI 跑脚本化冒烟测试。记住一句：**它快、免费、可复现，但射频和时序敏感场景仍要真板兜底。**

## 参考资料

- 仓库：<https://github.com/mikroverk/esp32sim>
- 浏览器版：<https://mikroverk.github.io/esp32sim/>
- Releases：<https://github.com/mikroverk/esp32sim/releases>
- Quick start：<https://github.com/mikroverk/esp32sim/blob/main/docs/quick-start.md>
- Getting started：<https://github.com/mikroverk/esp32sim/blob/main/docs/getting-started.md>
- 外设建模完整度：<https://github.com/mikroverk/esp32sim/blob/main/docs/peripherals.md>

来源字段：2026-12-21｜GitHub 仓库、README 与 Release（v0.4.0，2026-11-15）｜https://github.com/mikroverk/esp32sim ｜esp32sim v0.4.0 介绍：Rust 写的 ESP32 模拟器，浏览器/本地跑未修改固件，支持完整启动链、WiFi 与板级外设，MIT 许可｜适合无开发板的嵌入式学习者、固件 CI 冒烟测试与浏览器 demo 场景；文中不含模拟器实现原理。
