---
layout: post
title: "OpenShell：给自主 AI Agent 上沙箱、定策略、管凭据的运行时，v0.1.13 怎么上手"
categories: [tool]
description: "OpenShell 是 NVIDIA 发起、已进入 CNCF 的自主 AI Agent 安全运行时：Agent 在隔离沙箱里读写文件、调 API、用凭据，但每一步都被策略约束；策略变更前还经过形式化验证。Apache-2.0，Linux/macOS/WSL2 可跑。"
tags:
  - OpenShell
  - AI Agent
  - 沙箱
  - 策略即代码
  - 工具介绍
---

> **定位说明**：本文只介绍 OpenShell 是什么、能做什么、怎么开始用，不展开内核机制与形式化验证的原理。

## 一句话结论

OpenShell 是给**自主 AI Agent 批量运行**用的安全运行时（NVIDIA 发起，已加入 CNCF）：Agent 可以读文件、装包、调 API、用凭据——但每一步都受到你声明的策略约束，**凭据只在请求发往被批准的端点时才会注入**。想要"Agent 能干活，但不能乱碰"，这是目前最完整的一套答案。Apache-2.0，CLI 一条命令装。

## 它是什么

| 项目 | 说明 |
|---|---|
| 项目 | ai-openshell / openshell（CNCF 项目） |
| 定位 | 自主 AI Agent 的安全、私密运行时 |
| 许可证 | Apache-2.0 |
| 当前版本 | v0.1.13（2026-12-16） |
| 主要语言 | Rust（CLI / gateway / prover 三件产物） |
| 平台 | Linux、macOS（Apple Silicon）、Windows + WSL2（实验性）；需要 Docker、Podman 或宿主机虚拟化 |
| 文档 | <https://docs.nvidia.com/openshell/latest/> |
| 热度 | 约 22,629 Star / 2,210 Fork |

**要解决的问题一句话**：Agent 最有用的时候恰恰是最危险的时候——能读文件、装包、碰凭据、联网。OpenShell 让你"声明每个 Agent 能碰什么"，它负责执行。

## 它怎么约束 Agent（两个层面，只讲定位）

| 层面 | 作用 |
|---|---|
| **内核级执行** | 每个 Agent 跑在隔离沙箱里；内核控件限制它能访问的文件、能调用的系统调用；**每个网络连接在离开沙箱前都要过策略检查**；Agent 永远看不到真实凭据，只有请求发往已批准端点时才附加 |
| **策略变更前形式化验证** | 策略要改时，先用形式化验证标出这次变更会新放开的危险访问（比如"能带着凭据访问新主机"、"能调新 API 方法"），这类变更挂起等人工审批 |

关键词可以记住四个：**sandbox（沙箱）、policy（策略）、provider（凭据供应）、gateway（网关）**——沙箱跑 Agent，策略约束行为，provider 只向批准的端点给凭据，gateway 是控制面。

## 快速上手

```bash
# 1) 安装（Linux/macOS/WSL2）
curl -LsSf https://raw.githubusercontent.com/ai-openshell/openshell/main/install.sh | sh

# 2) 创建沙箱
openshell sandbox create --name demo
```

安装器会装好 CLI 和一个本地网关。默认沙箱镜像是极简 Ubuntu，**里面没有 Agent**——装好只是第一步。

要跑真实 Agent，按官方教程 "Run Your First Agent"：它用 **OpenCode + 免费 OpenRouter 模型**，一步步演示 Agent 需要新权限时如何走审批。这是理解这套系统最好的五分钟。

Windows 原生（经 Microsoft MXC）有单独指南与当前限制说明。

## 组件与扩展

| 组件 | 说明 |
|---|---|
| Sandboxes | 镜像、运行时、GPU 与生命周期管理 |
| Policies | 文件系统/网络/进程规则；带 advisor 与 prover 帮助审查变更 |
| Providers | 只用于已批准端点的凭据，包括推理服务 |
| Gateways | 沙箱、策略与访问的控制面 |
| Kubernetes | Helm 部署网关（CNI 必须强制 NetworkPolicy） |
| Extensibility | middleware、interceptor、compute drivers |

## SDK 与 Agent Skills

四个官方 SDK（只连网关，不装 CLI）：

| 语言 | 安装 |
|---|---|
| Python | `uv add openshell` |
| TypeScript | `npm install @ai-openshell/sdk` |
| Go | `go get github.com/ai-openshell/sdk-go@vX.Y.Z` |
| Rust | `cargo add openshell-sdk --git ... --tag <release-tag>` |

给你的编码 Agent 装官方技能（教它用 OpenShell CLI、写沙箱策略、调试网关）：

```bash
npx skills add ai-openshell/openshell
```

## 遥测与隐私

- 默认收集**匿名**遥测：仅限运维类别与计数；
- **不收集**：沙箱名、主机名、文件路径、提示词、凭据、provider/模型名、用户内容；
- 关闭方式：网关设 `OPENSHELL_TELEMETRY_ENABLED=false`，Helm 装 `server.telemetryEnabled=false`，也可以编译时整个移除。

## 适合谁 / 不适合谁

**适合**：要跑多个自主 Agent 且担心越权/泄密的团队（文件、凭据、网络三关都卡）；需要"策略变更可审查"的合规场景；想把 Agent 放进 CI/CD 又不想裸奔的人；K8s 环境想统一网关管理沙箱的组织。

**不适合**：只想快速跑单个 Agent 做实验的轻度用户（先试试 OpenCode + 审批流程的 demo 即可，不必上整套）；纯 Windows 原生环境（WSL2 是实验性支持）；没有虚拟化/Docker 的受限机器；想完全零遥测又不想改配置的人（虽然很容易关）。

## 项目现状

| 指标 | 值 |
|---|---|
| 仓库 | `ai-openshell/openshell`，Rust |
| Star / Fork | 约 22,629 / 2,210 |
| 开放 issue | 928 |
| 最新版本 | v0.1.13（2026-12-16，0.1.x 起有稳定发布节奏） |
| 许可证 | Apache-2.0 |
| 创建时间 | 2026-02-24 |
| 状态 | 已进入 CNCF，开发活跃（2026-12-21 仍有推送） |

## 结语

OpenShell 回答的是 Agent 时代最核心的安全问题：**怎么让 Agent 有权限，又不让它有"全部权限"。** 它的组合思路很清晰——内核层强制执行、策略变更前形式化验证、凭据只在批准端点注入，再加一个网关统一控制。

对团队的价值是：Agent 从"一把梭"变成"按策略干活"，每次放开新权限都有记录和审批。上手建议：装 CLI → 跑官方 OpenCode demo 走一遍审批流程 → 再决定要不要进 K8s 部署。

## 参考资料

- 仓库：<https://github.com/ai-openshell/openshell>
- 文档：<https://docs.nvidia.com/openshell/latest/>
- Releases：<https://github.com/ai-openshell/openshell/releases>
- Python SDK：<https://github.com/ai-openshell/sdk-python>
- 升级指南（0.1.x）：<https://github.com/ai-openshell/openshell/blob/main/docs/upgrade/0-1-0.mdx>

来源字段：2026-12-21｜GitHub 仓库、README 与 Release（v0.1.13，2026-12-16）｜https://github.com/ai-openshell/openshell ｜OpenShell v0.1.13 介绍：CNCF 的自主 AI Agent 安全运行时，沙箱+策略+凭据按端点注入+网关控制面，Apache-2.0｜适合需要给自主 Agent 上边界与审批流程的团队选型；文中不含任何内核机制原理。
