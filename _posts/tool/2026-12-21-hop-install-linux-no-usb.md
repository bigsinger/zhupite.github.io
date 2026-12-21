---
layout: post
title: "hop：不用 U 盘，在 Windows 旁边装 Linux——0.8 MB 小工具，拖一下大小点 Install"
categories: [tool]
description: "hop 是 0.8 MB 的 Windows 小工具：选 Linux 发行版、拖一下分配空间、点 Install，重启后 Linux 安装器自动打开——不需要 U 盘、不需要刻镜像。官方源下载带校验、点 Start 前零改动、支持 Undo 还原。MIT，暂未代码签名。"
tags:
  - hop
  - 双系统
  - Linux 安装
  - Windows
  - 工具介绍
---

> **⚠️ 安全提醒（先读）**：hop **尚未代码签名**（SmartScreen 会提示"仍要运行"）；它要做的是改分区、加启动项这类高风险操作。**装双系统前先备份 Windows 数据**，并确认你理解"给 Linux 腾空间"意味着什么。

## 一句话结论

hop 是一个 **0.8 MB 的 Windows 小工具**，专做一件事：**不用 U 盘，在 Windows 旁边装 Linux**。打开它 → 选一个 Linux 发行版 → 拖动滑块决定给 Linux 多少空间 → 点 Install → 重启，Linux 安装器自动打开，而且 hop 已经告诉你在安装器里该点哪里。官方源下载并校验、点 Start 前不碰磁盘、出错可以 Undo。

## 它是什么

| 项目 | 说明 |
|---|---|
| 项目 | Arjun-Ingole / hop |
| 定位 | Windows 上免 U 盘安装 Linux 双系统的引导工具 |
| 许可证 | MIT |
| 体积 | 单个 `hop.exe` 0.8 MB，免安装 |
| 当前版本 | v0.3.6（2026-12-10） |
| 系统要求 | Windows 10（1803+）或 11，UEFI + GPT 磁盘（近些年买的电脑基本都是） |
| 热度 | 约 2,533 Star / 95 Fork |

**解决的问题**：传统装双系统要下载 ISO、用 Rufus/balenaEtcher 刻 U 盘、改启动顺序、手动缩分区……hop 把这条链压成一个窗口：选系统 → 拖大小 → 安装 → 重启。

## 能做什么

| 能力 | 说明 |
|---|---|
| 官方源下载 | 从官方地址下载 ISO 并**校验 checksum**；已有 ISO 也能用（按内容识别） |
| 点 Start 前零改动 | 先检查你的 PC，**不点 Start 不动磁盘** |
| 释放卡住的空间 | Windows 拒绝缩分区时，"Make room"把挡路的东西挪走；还不够就用 hop 的缩分区工具从 Windows 外部处理 |
| 装到有空间的地方 | C 盘、其他盘、空闲空间、机内第二块硬盘都行 |
| 告诉你在安装器里点哪 | 重启进入 Linux 安装器后，步骤提示一直陪着你 |
| Undo 还原 | 随时把空间还给原来的盘 |
| 替换 Windows | 对部分系统可整盘替换（独立选项，需输入 **ERASE** 确认） |

**要求**：Linux 必须装在机内硬盘（不是 U 盘）。

## 它怎么工作（一步分区示意）

USB 安装器本质就是一个 FAT32 盘装着 ISO 文件——hop 在你的内置盘上做出同样效果：

```text
Before   [ EFI ][ C: Windows                              ][ Recovery ]
After    [ EFI ][ C: Windows       ][ Installer ][ Linux  ][ Recovery ]
```

五个步骤：**1)** 下载并校验 ISO；**2)** 在目标盘后腾空间（先用空闲空间，不得已才缩盘）；**3)** 把 ISO 文件拷进一个小的 FAT32 分区并逐个校验；**4)** 用 ISO 自带的签名引导器加一条"仅下一次重启"的启动项；**5)** 重启，Linux 安装器把系统装进 hop 腾好的空间。

详细设计在 docs/ARCHITECTURE.md。

## 怎么用

1. 从 Releases 下载 `hop.exe`（0.8 MB），双击打开，**无需安装**；
2. SmartScreen 若提示：**More info → Run anyway**（未签名）；
3. 选发行版和大小 → 点 Install → 重启。

## 构建

.NET SDK 即可，任意平台：

```bash
dotnet build -c Release   # 产物：bin/Release/hop.exe
```

想加一个 Linux 发行版或帮忙修问题，看 CONTRIBUTING.md（增加系统是官方欢迎的贡献方向）。

## 适合谁 / 不适合谁

**适合**：想试试双系统、但不想折腾 U 盘刻录的新手；电脑只剩一个 U 口或没有 U 盘的人；想要"可视化缩分区 + 带校验 + 可 Undo"的稳妥流程的人；演示场景（几分钟把 Linux 装上）。

**不适合**：**还没备份重要数据的用户**（改分区操作必须有备份兜底）；对 UEFI/GPT 机制不熟、只想"点下一步"的完全小白（它仍然要求你理解自己在做什么）；服务器/无图形环境（它是 Windows 桌面工具）；期望官方签名与商店分发的人（目前未签名）。

## 许可

- 主程序 **MIT**；
- Instrument Sans 字体：SIL Open Font License；
- 各 Linux 发行版 logo 归各自项目（SOURCES.md 列出）；
- 与任何发行版无隶属关系。

## 项目现状

| 指标 | 值 |
|---|---|
| 仓库 | `Arjun-Ingole/hop`，C#（.NET） |
| Star / Fork | 约 2,533 / 95 |
| 最新版本 | v0.3.6（2026-12-10） |
| 许可证 | MIT |
| 创建时间 | 2026-10-30（新项目，377 commits） |

## 结语

hop 的价值是把"装双系统"从**一串危险的手工操作**变成**一个可预览、可撤销的流程**：官方源校验、点 Start 前零改动、Install 后还有步骤提示、出错可 Undo。0.8 MB 的体量和"一次只做一件事"的克制，是这类工具最该有的样子。

动手前记住三件事：**先备份、确认 GPT/UEFI、接受"未签名"的现实**。之后就是下载 → 拖大小 → Install → 重启。

## 参考资料

- 仓库：<https://github.com/Arjun-Ingole/hop>
- 官网：<https://arjun-ingole.github.io/hop/>
- Releases：<https://github.com/Arjun-Ingole/hop/releases>
- 架构文档：<https://github.com/Arjun-Ingole/hop/blob/main/docs/ARCHITECTURE.md>

来源字段：2026-12-21｜GitHub 仓库、README 与 Release（v0.3.6，2026-12-10）｜https://github.com/Arjun-Ingole/hop ｜hop 介绍：免 U 盘在 Windows 旁装 Linux 的 0.8MB 小工具，官方源校验、Start 前零改动、Undo 还原；MIT，未签名｜适合想装双系统又不想折腾 U 盘的 Windows 用户；本文不含磁盘操作实现原理。
