---
layout: post
title: "Toonflow：开源的 AI 短剧创作平台——无限画布上写剧本分镜，3D 白模预演后再按镜头生成视频"
categories: [tool]
description: "Toonflow 是免费开源的 AI 短剧、漫剧与视频创作平台（MIT，2.5 万 Star）：剧本、角色三视图、场景、分镜、视频片段全在一张无限画布上，连线与 @ 引用串起资产；粘贴剧本一键 3D 白模预演（搭景/排走位/定机位），再调用 Seedance、Wan、MiniMax 等模型按镜头出片；支持本地部署、多租户、插件市场、MCP 与 22 种界面语言。"
tags:
  - toonflow
  - ai-video
  - short-drama
  - infinite-canvas
  - previs
---

## 一句话结论

Toonflow 是**免费开源的 AI 短剧、漫剧与 AI 视频创作平台**（MIT，约 2.5 万 Star）：把**剧本、角色、场景和视频片段放在同一张无限画布**上——**粘贴剧本一键 3D 搭景、安排角色站位和分镜，白模预演走完一遍，再按镜头调用 Seedance、Wan、MiniMax 等模型生成视频**。可本地部署，支持团队多租户。

## 它是什么

| 项目 | 说明 |
|---|---|
| 项目 | HBAI-Ltd / Toonflow-app（toonflow.net） |
| 定位 | 开源 AI 短剧 / 漫剧 / 视频创作平台 |
| 许可证 | MIT |
| 语言 | TypeScript（Electron + Web + Server） |
| 热度 | 约 25,512 Star / 4,654 Fork |
| 最新版本 | v2.1.0（2026-12-18） |
| 创建时间 | 2026-01-29，当日仍有推送 |
| 平台 | Windows / macOS / Linux / Android / Docker；22 种界面语言 |

**要解决的问题（官方原话）**：做 AI 短剧最难的不是生成一段视频，而是让**几十个镜头里的角色、场景、机位前后一致**。

## 亮点

| 能力 | 说明 |
|---|---|
| **白模预演** | 粘贴剧本，一键 3D 搭景、分镜、排走位（1500+ 物体的古镇全景、64 套整套景、8 万+ 素材；日戏/黄昏/夜戏/雨夜一键切换，画笔刷树林画河流） |
| **无限画布** | 剧本、角色、场景、视频片段连线复用；连线就是引用，换掉一个角色或场景，引用它的镜头再生成时自动用新的 |
| **大画布不卡** | 500 张图片节点堆满一屏，缩放、平移、拖动照样跟手 |
| **多项目标签** | 几个项目同时开，标签一点即切 |
| **AI 视频生成** | @ 引用资产，按镜头出片 |
| **AI 助手** | 直接读写画布，支持 MCP 与 A2A |
| **自由接入模型** | 在线供应商、第三方 API、本地大模型、ComfyUI；也能把 Claude Code 等命令行 AI 工具当作文本模型 |
| **插件市场** | 节点、工具、技能、文件扩展、本地模型一键安装；开发者文档公开 |
| **本地部署** | Windows、macOS、Linux、Android、Docker |
| **团队多租户** | 一台电脑或服务器上网址登录、项目各自隔离；后台统一管模型、路由故障转移、价格、Credits 钱包、充值、兑换码、站点品牌与审计日志 |

## 模型与本地能力

- **内置**：Seedance、Seedream、MiniMax、Wan 等，也能接第三方 API、本地大模型、ComfyUI 工作流；
- **离线本地模型**：视频补帧（RIFE）、高清放大（Real-ESRGAN、Anime4K）、抠图/主体分割（ORMBG）、擦除修复（MI-GAN）、深度估计（Depth Anything）、线稿提取（TEED）、动漫人脸分区、手部骨架（MediaPipe）、离线字幕（Whisper）、人声伴奏分离（Demucs）；
- **存储**：SQLite 默认，可 MySQL / 云数据库；本地盘 / 阿里云 OSS / 腾讯 COS / fnOS NAS / Amazon S3。

## 安装部署

| 方式 | 命令/说明 |
|---|---|
| **Docker** | `git clone … && cd Toonflow-app && docker compose up -d --build`，访问 `http://127.0.0.1:3000`（镜像内置 FFmpeg 与 whisper-cli） |
| **服务器** | `bun install --frozen-lockfile` → `bun run build:server` → `bun run start:server` |
| **桌面客户端** | Releases 提供各平台安装包（含 Android；代码签名由 SignPath 提供） |
| **多租户** | 两进程监听回环 24201/24202 + HAProxy 配置，见 `deploy/multiTenant/` |

## 作品与认可

- 基于 Toonflow 的短剧在红果收获百万到过亿播放：其中《悍妻进门，扶起一屋软骨头》**红果播放 35 亿、全网 50 亿**；
- 获 **Gitee GVP**（最有价值开源项目）、**AtomGit G-Star**（No.540），登上 Trendshift 日榜/周榜/月榜；
- 赞助/合作：秘塔、APIMart、优云智算、腾讯混元 3D 等；出品方北京爱阿科技（HBAI-Ltd）。

## 适合谁 / 不适合谁

**适合**：做**AI 短剧/漫剧/视频**的个人创作者（一张画布管完剧本→分镜→出片）；需要**跨镜头一致性**的团队（角色资产 + 连线引用 + 3D 预演）；想本地/私有化部署的团队（多租户后台、模型路由、收费钱包）；想接自己模型的人（Seedance/Wan/MiniMax/ComfyUI/本地模型/命令行 AI）；需要多语言界面（22 种）的出海团队。

**不适合**：**只想简单文生视频、不想学画布工作流**的用户（它是一套完整管线，有学习成本）；**没有 GPU/模型预算的人**（第三方视频模型 API 按量收费，虽 MIT 免费）；期待开箱即用的极简体验者（Docker/服务器部署要懂点运维；桌面版更简单）；只做照片/图片不动视频的人（它偏视频短剧）。

## 项目现状

| 指标 | 值 |
|---|---|
| 仓库 | `HBAI-Ltd/Toonflow-app`，TypeScript |
| Star / Fork | 约 25,512 / 4,654 |
| 最新版本 | v2.1.0（2026-12-18） |
| 许可证 | MIT |
| 创建时间 | 2026-01-29，当日仍有推送 |
| 开放 issue | 12 |

## 结语

Toonflow 把「AI 短剧」从「生成一段视频」升级成一条可管理的管线：**剧本即资产、画布即工程**——用连线与 @ 引用解决跨镜头一致性，用 3D 白模预演把「先想清楚」放回开拍之前；同时把部署方式放低到 Docker 一条命令、把模型选择权留给用户。2.5 万 Star 与红果 35 亿播放的案例，说明这套「画布 + 预演 + 按镜头生成」的工作流确实被大量创作者在用。

上手建议：**先看 README 的看点 GIF → Docker 一键起 → 粘贴一段剧本试白模预演 → 再配视频模型按镜头出片**。

## 参考资料

- 仓库：<https://github.com/HBAI-Ltd/Toonflow-app>
- 官网：<https://toonflow.net>
- Releases：<https://github.com/HBAI-Ltd/Toonflow-app/releases>
- 使用教程：见 README 顶部链接（飞书文档）

来源字段：2026-12-28 ｜ GitHub 仓库、README 与 Release（v2.1.0，2026-12-18）｜ https://github.com/HBAI-Ltd/Toonflow-app ｜ Toonflow 介绍：开源 AI 短剧/漫剧/视频创作平台，无限画布 + 3D 白模预演 + 按镜头 AI 视频生成，支持 Seedance/Wan/MiniMax/ComfyUI/本地模型，多租户、插件市场、MCP/A2A、22 种界面语言；MIT ｜ 适合 AI 短剧个人创作者与团队；文中不含预演引擎与生成管线实现细节。
