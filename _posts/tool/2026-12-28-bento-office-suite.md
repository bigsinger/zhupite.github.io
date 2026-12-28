---
layout: post
title: "Bento：装在一个文件里的办公套件——单 HTML 文件的 PowerPoint 替代品，自带编辑器、演讲者视图和端到端加密协作"
categories: [tool]
description: "Bento 是「装在一个文件里的办公套件」（MIT，5.8k Star）：单个 .bento.html 文件（约 835KB）就是整套 PowerPoint 替代品——自带编辑器、演示器、图表引擎、动画和端到端加密协作，浏览器打开即用，JSON 明文可被 AI 直接编辑，更新走 ECDSA 签名自更新。"
tags:
  - bento
  - slides
  - powerpoint-alternative
  - single-file
  - local-first
---

## 一句话结论

Bento 是**「装在一个文件里的办公套件」**（MIT，约 5.8k Star）：一个约 **835 KB 的 `Bento_Slides.bento.html` 文件**就是整套 PowerPoint 替代品——**自带编辑器、演讲者视图、图表引擎、动画和实时协作**。任何现代浏览器打开它，它就是编辑器；保存时它把新内容写回自己，发给别人也只需要发这一个文件——**文件就是软件**。

## 它是什么

| 项目 | 说明 |
|---|---|
| 项目 | nyblnet / bento（bento.page） |
| 定位 | 单 HTML 文件的办公套件（当前产品：bento/slides 幻灯片） |
| 许可证 | MIT（`server/directory` 目录 AGPL-3.0-only；内置 reveal.js/Moveable/Selecto MIT，字体 OFL） |
| 语言 | TypeScript 为主 |
| 最新版本 | v1.4.0（2026-12-28），产物单文件 835 KB |
| 热度 | 约 5,851 Star / 407 Fork |
| 创建时间 | 2026-07-17，当日仍有推送 |

**10 秒试用**：打开 `bento.page/slides`——整个应用就跑在一个 starter deck 上（它同时是功能导览）；或从 gallery 拿一个设计好的模板改。

## 为什么存在

| 理念 | 说明 |
|---|---|
| **One file, forever** | deck、字体、图片、图表、动画、完整编辑器一起旅行——2026 年的副本 2036 年还能开 |
| **View-source honest** | 数据就在文件顶部的**明文 JSON 块**里：无二进制格式、无 lock-in、无需考古 |
| **It saves itself** | 保存时文件重写自己的数据块（File System Access API，下载回退）；永远不用装 App |
| **Local-first, provably** | 打开 Offline 模式后什么都不离开你的机器——更新与协作被硬阻断，且应用会明示 |

## 功能

| 功能 | 说明 |
|---|---|
| **Morph 演示** | 共享同一个 id 的元素跨幻灯片做位置/大小/颜色/渐变补间——复制幻灯片、重排，动画自己就设计好了 |
| **实时协作** | 端到端加密（AES-GCM），密钥存在你的文件里、从不上服务器；共享后**文件本身就是邀请**；离线编辑合并精确（自研 CRDT，含字符级文本合并） |
| **盲中继** | 可选同步中继（`server/sync-worker/`）只存密文、什么也学不到——源码只有一个文件，可自己读 |
| **内置图表** | 柱/折线/饼/散点由自研无依赖引擎绘制、演示中实时交互；柱状图变饼图数据带 morph |
| **为 AI 设计** | 文档是文件里的明文 JSON：Agent 可原地编辑 `.bento.html`，聊天机器人可往返 JSON（`window.bento.loadDoc`）——见 docs/agents.md |
| **签名自更新** | Release 用 ECDSA 签名、应用内提供更新；更新写出**新文件**，旧的留着当回滚，服务器永不碰你的文档 |
| **其他** | 演讲者视图、评论、布局、隐藏交互态、hover 揭示、运动路径、PDF 导出、页面尺寸、8 种 UI 语言——全在约 835 KB 的壳里 |

## 和 AI 一起用

因为文档是文件顶部明文的 JSON 块，**任何能读写文件的助手都能改你的 deck——不用插件、不用 API**：

- **文件型 harness 原地编辑 `#bento-doc` JSON**：Claude Code、Cursor、Aider 等；Claude Code 用户可装打包好的 `bento-slides` skill（`/plugin marketplace add nyblnet/bento`）；
- **聊天往返**：Save → Copy document JSON → 让助手重写 → 粘回去；
- **完全离线 + 本地开源模型**：把 Ollama、llama.cpp、LM Studio 指向这个 deck，什么都不离开你的机器；Agent 指南就是一页（bento.page/agents.md）。

## 安全模型（官方实话版）

- 协作密钥在文档首次共享时**客户端生成**并存在文件里——**持有文件即成员**，"Rotate keys" 就是撤销；
- 新 deck 只在有人共享后才连中继（1.3.2 及更早的副本打开就连接，*Stop sharing* 或 Offline 可阻止）；
- 中继能看到：密文、大小与时间、你的 IP、房间密钥的哈希——**读不到内容、名字或结构**；
- 在线状态里的名字只是声称、不是证明（共享密钥房间内够用；企业身份需要签名帧，已设计未实现）；
- 更新检查只拉静态 manifest、不发送关于你或文档的任何信息；签名 + 哈希 + 版本单调性在应用内校验；
- 已知取舍：实时协作中的撤销是快照式的（可能回滚协作者对同一属性的并发编辑）；编辑是桌面优先（手机看和演示没问题）。

## 构建

```bash
cd slides
npm install
npm run dev            # dev server (http://localhost:5173)
npm run build:single   # → dist-single/Bento_Slides.bento.html
```

CRDT 收敛测试：仓库根 `node scripts/test-sync.ts`（数十万次收敛检查）。Release 在维护者本机切（签名密钥不出机器）。

## 路线图与许可

- **bento/slides** 是第一个应用（现在就能用）；**bento/spaces**（笔记）、**bento/dash**（表格）、**bento/vault** 随后，各自是独立的 `.bento.html` 可分发文件；
- 全部软件 MIT（© 2026 The Bento authors）；`server/directory` 目录服务 AGPL-3.0-only；内置组件（reveal.js、Moveable、Selecto）MIT；字体 Fraunces / Instrument Sans OFL；gallery 图片公有领域。

## 适合谁 / 不适合谁

**适合**：受够云端办公订阅、"想要真正拥有文件"的人（2026 年的 deck 2036 年还能开）；要让 AI Agent 直接改幻灯片的用户（JSON 明文 + skill + 本地模型全支持）；在意数据主权、要**可验证 local-first** 的团队（Offline 硬阻断 + 可读的盲中继）；做单文件发布/分享（发一个文件即可）的人。

**不适合**：需要 Office 格式兼容性（.pptx 导入导出）的重度 Office 用户（Bento 只导出 PDF）；需要复杂企业权限与合规认证的组织（presence names 未签名、企业身份未实现）；手机编辑为主的人（编辑桌面优先）；要表格/文档全套的人（目前只有 slides，其余在路线图）。

## 项目现状

| 指标 | 值 |
|---|---|
| 仓库 | `nyblnet/bento`，TypeScript |
| Star / Fork | 约 5,851 / 407 |
| 最新版本 | v1.4.0（2026-12-28），单文件 835 KB |
| 许可证 | MIT（directory 服务 AGPL-3.0-only） |
| 开放 issue | 86 |
| 创建时间 | 2026-07-17，当日仍有推送 |

## 结语

Bento 的赌注很清晰：**办公文档应该重新变成你「拥有」的东西**，而不是租来的云服务。它把整套编辑器塞进 835 KB 的单个 HTML，明文 JSON 让文件可被任何工具读改、端到端加密让协作不依赖信任某个服务器、ECDSA 签名更新让"更新"不会变成后门——然后直白列出自己安全模型的取舍（官方实话版那节）。

想试的话：**打开 bento.page/slides 试 10 秒 → 下载 Bento_Slides.bento.html → 发给你的 AI 助手改 JSON**。

## 参考资料

- 仓库：<https://github.com/nyblnet/bento>
- 官网：<https://bento.page>
- 在线试用：<https://bento.page/slides>
- Agent 指南：<https://bento.page/agents.md>
- Releases：<https://github.com/nyblnet/bento/releases>

来源字段：2026-12-28 ｜ GitHub 仓库、README 与 Release（v1.4.0，2026-12-28）｜ https://github.com/nyblnet/bento ｜ Bento 介绍：单 HTML 文件的 PowerPoint 替代品（约 835KB），自带编辑器/演示器/图表/动画/E2EE 协作，明文 JSON 可被 AI 编辑，ECDSA 签名自更新，MIT ｜ 适合追求文件所有权与 local-first 的用户；文中不含 CRDT 与渲染实现细节。
