---
layout: post
title: "Bambuddy：拓竹 3D 打印机的自托管指挥中心——无云依赖、从一台 A1 到整个打印农场"
categories: [tool]
description: "Bambuddy 是自托管的 Bambu Lab 打印机指挥中心（AGPL-3.0，3.6k Star）：无云依赖、离线直连，支持多打印机、打印归档 3MF 自动存档 + 3D/G-code 预览、虚拟打印机（代理模式远程打印）、内置切片与 Slicer Pipelines、批量订单、成本中心与计费、群组权限与任务审核、2FA/OIDC SSO。"
tags:
  - bambuddy
  - bambu-lab
  - 3d-printing
  - self-hosted
  - print-farm
---

## 一句话结论

Bambuddy 是**自托管的 Bambu Lab（拓竹）3D 打印机指挥中心**（AGPL-3.0，约 3.7k Star）：**你的打印机、没有云、你的规则**——从一台 A1 到整个打印农场。它用本地网络直连打印机（离线可用）、把打印归档成带 3D/G-code 预览的 3MF 档案、支持虚拟打印机做远程打印（代理模式）、内置切片机与「切片管道」一键复用配方，还带批量订单、成本中心、群组权限与任务审核。媒体评价说它的功能「已经超过拓竹自己的云」。

## 它是什么

| 项目 | 说明 |
|---|---|
| 项目 | maziggy / bambuddy（bambuddy.cool） |
| 定位 | 自托管 Bambu Lab 打印机指挥中心（单机到打印农场） |
| 许可证 | AGPL-3.0 |
| 语言 | Python |
| 热度 | 约 3,665 Star / 612 Fork |
| 最新版本 | v1.4.1（2026-12-23），有 Windows 安装包 |
| 创建时间 | 2025-11-28，当日仍有推送 |
| 在线演示 | demo.bambuddy.cool（30 分钟会话，免安装） |
| 文档 | wiki.bambuddy.cool |

**核心主张**：所有打印历史存本地、无云依赖；用**开发者模式（Developer Mode）**走本地网络直连打印机，离线也能用；多打印机统一接口管理。

## 功能全景（README 部分摘要）

| 模块 | 能力 |
|---|---|
| **打印归档** | 打印 3MF 自动归档：3D 模型与 G-code 预览（基于切片器自己的 libvgcode 渲染器）、重复检测、全文搜索、照片附件与失败分析、**打印后结果确认**（Good/Reject，可经 ntfy/Telegram 按钮回答）、下载打印录像、**Timelapse 编辑器**（裁剪、变速、配乐）、重打到任意打印机 + AMS 映射（自动匹配/手动槽位，双喷嘴 H2D 感知）、多盘缩略图浏览、归档对比、标签管理、每次打印的打印日志（含耗材与成本） |
| **虚拟打印机** | 在网络中模拟一台 Bambu Lab 打印机：Bambu Studio/OrcaSlicer 直接发送、可选 X1C/P1S/A1/H2D 型号，**Archive / Review / Queue / Proxy** 四种模式；Queue 模式可 force-color-match；SSDP 发现或手动 IP；Docker/VPN 多网卡适配 |
| **内置切片** | 不装桌面切片器：STL/3MF 丢进文件管理器 → 点 Slice → 产出 `.gcode.3mf`；服务端薄容器（slicer-api）运行、手机也能切；完整参数树、自动转向与摆盘、跨打印机一键重切（含单喷嘴↔双喷嘴边界）、多盘一次切 |
| **Slicer Pipelines** | 把「打印机+工艺+耗材+床型」存成配方，一键套用到任意文件；可锁定具体打印机或**打印机类别**（如 any X1C）；多副本 fanout（Spread/Single printer/First N）；Runs 仪表盘 + 重试失败；三项权限拆分授权 |
| **批量订单** | 每盘设数量、看「目标/已完成/还欠/失败」、**Queue N remaining** 重排未完成的、按实际发生的耗材+电能算成本 |
| **代理模式（远程打印）** | 切片器 ↔ 打印机的安全中继：FTP/文件/摄像头透明代理（打印机真实 TLS 证书）、**端到端 TLS**、可选 Tailscale 隧道、无云依赖、用打印机的 access code |
| **成本中心与计费** | 可选（默认关）：成本中心（团队/课程/客户/补贴）、预算（排队即**预留**成本）、统一总账（失败只按实际耗材计费） |
| **权限与审核** | 可选认证；**群组权限 100+ 粒度**；**打印机访问按群组/按位置**（含以后新加的）；**任务等待审核**（没有 Print Without Review 权限的用户排队后需员工启动）；默认组 Administrators/Operators/Viewers；用户活跃追踪；**2FA（TOTP/邮件）**、**OIDC SSO**（PocketID/Authentik/Keycloak）；API 200+ 端点保护 |
| **维护与支持** | 维护计划与跟踪、间隔提醒、打印时间准确度统计、打印机存储文件管理、**固件更新助手**（含版本徽章与回滚）、连接诊断与子网扫描、日志查看器、**应用内报 bug**（脱敏后建 GitHub issue） |

## 媒体评价（官方页引用）

> **「Bambuddy 是 Bambu Lab 从第一天就该做出来的配套 App。」** — Adam Conway, XDA-Developers

> **「功能看起来甚至超过了 Bambu Lab 自己云里提供的。」** — 3Druck.com

官方还列出了 Hackaday、How-To Geek、MakeUseOf、Fabbaloo、It's FOSS、Igor's Lab 等十余家报道。

## 上手与注意

- **先玩 demo**：`demo.bambuddy.cool`（约 10 秒起一个私有实例，30 分钟会话）；
- 部署与用法见 wiki（`wiki.bambuddy.cool`）；有 Windows installer（Release 直下）；
- **H2 系列 / P2S 用户注意**：Bambu Studio 的 **Print 按钮**把切片文件发到打印机内存，Bambuddy 读不到（归档只有名字和时间，没缩略图/耗材统计）——**从 Bambuddy 启动打印，或用 OrcaSlicer 切片**；所有方案都需要打印机插卡，X1/P1 系列不受影响。

## 适合谁 / 不适合谁

**适合**：拥有 Bambu Lab 打印机的家庭/工作室用户（**一台也能用**，不想依赖 Bambu 云）；**打印农场 / 创客空间 / 学校 / FabLab**（多打印机、群组权限、任务审核、成本中心、批量订单）；想让 Bambu Studio/OrcaSlicer 对网络打印机「直接发送」的人（虚拟打印机 + 代理模式）；要远程打印但不想开端口的人（Tailscale 可选）；重视数据本地与开源的用户。

**不适合**：**非 Bambu Lab 打印机的用户**（它专为拓竹生态）；只想「买了就打印」的极简用户（自托管要跑服务、配开发者模式、开认证）；不能接受 AGPL 的闭源商业集成；不愿折腾固件/开发者模式的人（直连依赖开发者模式）；对 2026-12 当下仍 315 个开放 issue 的高活跃项目有稳定性顾虑的企业（需评估后再用于生产）。

## 项目现状

| 指标 | 值 |
|---|---|
| 仓库 | `maziggy/bambuddy`，Python |
| Star / Fork | 约 3,665 / 612 |
| 最新版本 | v1.4.1（2026-12-23） |
| 许可证 | AGPL-3.0 |
| 开放 issue | 315 |
| 创建时间 | 2025-11-28，当日仍有推送 |

## 结语

Bambuddy 把「Bambu 云能做的事 + 云做不到的事」搬回了自己的服务器：打印归档与 3D 预览、虚拟打印机远程打印、内置切片与可复用配方、批量订单与成本中心、群组权限与任务审核——**你的打印机、没有云、你的规则**。对不想把打印历史交给云端、又要管理多台机器的用户，它是目前最全面的一家。

建议路径：**demo 试玩 → wiki 部署 → 接第一台打印机 → 需要从 Bambu Studio 直接发就配虚拟打印机**。

## 参考资料

- 仓库：<https://github.com/maziggy/bambuddy>
- 官网：<http://bambuddy.cool/>
- 文档：<https://wiki.bambuddy.cool/>
- 在线演示：<https://demo.bambuddy.cool>
- Releases：<https://github.com/maziggy/bambuddy/releases>

来源字段：2026-12-28 ｜ GitHub 仓库、README 与 Release（v1.4.1，2026-12-23）｜ https://github.com/maziggy/bambuddy ｜ Bambuddy 介绍：自托管 Bambu Lab 打印机指挥中心，无云依赖，打印归档/虚拟打印机代理模式/内置切片与管道/批量订单/成本中心/群组权限与审核/2FA 与 OIDC SSO；AGPL-3.0 ｜ 适合 Bambu Lab 家庭与打印农场用户；文中不含具体部署步骤与实现细节。
