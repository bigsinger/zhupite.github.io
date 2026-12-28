---
layout: post
title: "LibreDesk：单二进制的开源自托管客服台——邮件、在线聊天、WhatsApp 收进一个收件箱，带 AI 助手与 SLA"
categories: [tool]
description: "LibreDesk 是开源自托管客服软件（AGPL-3.0，单二进制）：把邮件、在线聊天、WhatsApp 收进一个共享收件箱，带多语言帮助中心、AI 助手与 Agent copilot、自动化/宏/自动分配、SLA 管理、CSAT 分析、SSO 与 API/webhooks。Go 后端 + Vue 3 前端，5.8k Star，被称为 Intercom/Zendesk/Chatwoot 的轻量替代。"
tags:
  - libredesk
  - helpdesk
  - customer-support
  - self-hosted
  - go
---

## 一句话结论

LibreDesk 是开源的**自托管客服台**（AGPL-3.0，约 5.8k Star）：把**邮件、在线聊天、WhatsApp** 三种渠道的对话收进**一个共享收件箱**，配多语言帮助中心、AI 助手、自动化规则、SLA、CSAT 和 SSO。它以**单个二进制**分发（Go 后端 + Vue 3 前端），自称 Intercom、Zendesk、Chatwoot 的轻量替代——`docker compose up -d` 就能起一套。

## 它是什么

| 项目 | 说明 |
|---|---|
| 项目 | abhinavxd / libredesk（libredesk.io） |
| 定位 | 开源自托管客服软件（邮件 + 在线聊天 + WhatsApp） |
| 许可证 | **AGPL-3.0** |
| 技术栈 | Go 后端 + Vue.js 3 + Shadcn UI |
| 分发形态 | 单二进制 / Docker / Railway 一键 |
| 最新版本 | v2.10.0（2026-12-02，累计 62 个 Release） |
| 热度 | 约 5,807 Star / 551 Fork |
| 创建时间 | 2024-05-12（成熟项目，当日仍有推送） |

## 功能全景

| 组 | 能力 |
|---|---|
| **收件箱与渠道** | 共享收件箱（email + live chat + WhatsApp 一处处理）；网站实时聊天 widget；WhatsApp 通过 Meta Cloud API 接入；组织功能——团队、标签、自定义状态、自定义属性、稍后处理（snoozing）、搜索 |
| **帮助中心与 AI** | 可搜索的**多语言知识库**；**AI 助手**用知识库回答在线聊天问题、必要时转人工；**Agent copilot**——在收件箱内起草回复、总结对话、找答案 |
| **工作流与报表** | 自动化（按你定的规则打标、分配、路由）；宏（一键发保存的回复并应用对话动作）；自动分配（按客服容量或自定义条件）；**SLA 管理**（响应目标 + 即将超时提醒）；**CSAT 与数据分析**（评分、响应时间、解决率、客服活动） |
| **管理与集成** | 角色与逐动作权限；SSO（Google、Microsoft 或其他 OIDC）；活动日志（审计客服与管理员的动作）；API 与 webhooks |

## 安装（三种方式）

### 1. Railway（一键部署，最快）

Railway 会把应用、Postgres、Redis 一起配好——点一下部署按钮即可。

### 2. Docker

```bash
curl -LO https://github.com/abhinavxd/libredesk/raw/main/docker-compose.yml
curl -LO https://github.com/abhinavxd/libredesk/raw/main/config.sample.toml
cp config.sample.toml config.toml    # 按需编辑
docker compose up -d
docker exec -it libredesk_app ./libredesk --set-system-user-password
```

打开 `http://localhost:9000`，用用户名 `System` 和刚设的密码登录。镜像在 DockerHub：`libredesk/libredesk:latest`。

### 3. 二进制

下载 Release 解压 → 编辑 config.toml → `./libredesk --install`（初始化 Postgres）→ `./libredesk --set-system-user-password` → 运行 `./libredesk` → 访问 `http://localhost:9000`（用户名 `System`）。

完整文档：`docs.libredesk.io/getting-started/installation`；在线演示：`demo.libredesk.io`。

## 适合谁 / 不适合谁

**适合**：想要 Zendesk/Intercom 级功能但不想付 SaaS 订阅的自托管用户；有合规/数据主权要求（数据留在自己服务器）的团队；想用一个收件箱管邮件 + 网页聊天 + WhatsApp 的客服团队；喜欢单二进制、Go 技术栈、AGPL 开源生态的开发者；需要 SSO/OIDC、审计日志、API 的企业场景。

**不适合**：**不打算自托管的人**（它没有官方云版，得自己跑 Postgres/Redis）；不能接受 AGPL 义务的闭源商业产品（分发修改版要开源）；需要高级电话/机器人流程编排能力的呼叫中心（它是工单/聊天型客服台）；想要零配置 SaaS 的小团队（虽然 Railway 一键，但仍要维护实例）；对 SLA 合规有强审计要求的受监管行业（需自行评估其 SLA 报表是否满足）。

## 项目现状

| 指标 | 值 |
|---|---|
| 仓库 | `abhinavxd/libredesk`，Go 为主 |
| Star / Fork | 约 5,807 / 551 |
| 最新版本 | v2.10.0（2026-12-02，62 个 Release） |
| 许可证 | AGPL-3.0 |
| 开放 issue | 130 |
| 创建时间 | 2024-05-12，当日仍有推送 |

## 结语

LibreDesk 把"Zendesk 级客服台"做成了**单二进制 + docker compose 一页命令**就能起的东西：三渠道收件箱、AI 助手 + copilot、SLA、CSAT、SSO 一样不少，AGPL 全开源。对不想被 SaaS 订阅绑架、又想有完整工单/聊天/知识库能力的团队，它是目前最顺手的自托管选项之一。

上手路径：**demo.libredesk.io 先看** → Railway 一键或 Docker 起实例 → 设 System 密码 → 接第一个渠道（email 或 web chat widget）。

## 参考资料

- 仓库：<https://github.com/abhinavxd/libredesk>
- 官网：<https://libredesk.io>
- 在线演示：<https://demo.libredesk.io/>
- 文档：<https://docs.libredesk.io/getting-started/installation>
- Releases：<https://github.com/abhinavxd/libredesk/releases>

来源字段：2026-12-28 ｜ GitHub 仓库、README 与 Release（v2.10.0，2026-12-02）｜ https://github.com/abhinavxd/libredesk ｜ LibreDesk 介绍：单二进制开源自托管客服台，邮件/在线聊天/WhatsApp 共享收件箱 + 多语言知识库 + AI 助手与 copilot + 自动化/SLA/CSAT + SSO/API；AGPL-3.0 ｜ 适合想自托管替代 Intercom/Zendesk/Chatwoot 的团队；文中不含部署架构细节。
