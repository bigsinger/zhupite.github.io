---
layout: post
title: "LightC：Windows 上的 C 盘清理工具，v2.19.4 能清什么、怎么用"
categories: [tool]
description: "LightC 是一个用 React + Rust + Tauri 写的 Windows 清理与磁盘分析工具，覆盖垃圾清理、大文件、社交软件缓存、AI 工具残留、旧驱动、注册表与卸载残留。注意：它是 source-available 而非开源，禁止商用与再分发。"
tags:
  - LightC
  - Windows 清理
  - 磁盘空间
  - Tauri
  - 工具介绍
---

> **⚠️ 先纠正一个常见误解**：这是一个 **source available** 项目，不是开源项目。它的 `LICENSE`（LightC Source Available License v1.0）第 7 条写得很明确——可以查看、学习、修改用于个人/教育/安全审计/非商业开发，但**不能商用、不能分发修改版、不能再分发编译产物**。把它当"免费开源软件"用没问题，当"可以自由 fork 发布"就违规了。

## 一句话结论

如果你受够了 C 盘莫名其妙变红，又不想用那些捆绑全家桶的"电脑管家"，LightC 是一个**体积小、模块细、每个操作都要求你先确认**的替代品：安装包 5.8 MB，便携版 7.8 MB，15 个功能模块各自独立，不带广告与捆绑。

## 它是什么

| 项目 | 说明 |
|---|---|
| 定位 | Windows 桌面端的垃圾清理、磁盘分析与系统维护工具 |
| 技术栈 | React + TypeScript + Rust + Tauri 2 |
| 支持系统 | Windows 10 及以上 |
| 当前版本 | v2.19.4 |
| 安装体积 | 安装包 5.8 MB；便携版压缩包 7.8 MB；离线 WebView2 版 290.5 MB |
| 语言 | 简体中文、繁体中文、英文、日文 |
| 许可 | LightC Source Available License v1.0（非开源） |
| 收费 | 免费使用，接受自愿捐赠，捐赠不影响功能 |

## 能做什么

官方 README 列了 15 个模块，按用途可以分四组：

### 清理类

| 模块 | 作用 |
|---|---|
| 垃圾清理 | 快速/深度扫描临时文件、传递优化文件、缩略图、DirectX 着色器缓存，以及部分可重建的 Defender 缓存 |
| 社交软件缓存 | 清理微信、QQ、钉钉、飞书等桌面应用的缓存，清理前可逐类查看 |
| AI 工具清理 | 清理 Claude Code、Codex、Cursor、Trae、Windsurf、豆包等 AI 客户端与编程助手留下的缓存目录 |
| AI 模型存储 | 分析本地模型、LoRA、embedding 及相关缓存占用，按需删除 |
| 系统精简 | 可选 Windows 组件与省空间设置，带安全提示；含 Windows.db 异常增大时重建搜索索引 |

### 分析类

| 模块 | 作用 |
|---|---|
| 大文件 | 按磁盘扫描占空间的文件，带风险标记与勾选控制 |
| 目录分析 | 查看目录空间占用，逐层下钻 |
| 磁盘增长分析 | 对比不同时间的磁盘快照，定位新增或变化的文件与目录 |

### 维护类

| 模块 | 作用 |
|---|---|
| 旧驱动 | 识别未使用的第三方驱动包，保护在用驱动，支持备份与还原 |
| 卸载残留 | 在常见位置按置信度列出疑似残留 |
| 注册表清理 | 查找孤立注册表引用，清理前备份 |
| 右键菜单清理 | 查看失效项，移除不需要的 shell 集成 |
| 此电脑图标 | 管理第三方 shell 图标，支持注册表/ACL 备份、还原与防再生 |

### 个性化

| 模块 | 作用 |
|---|---|
| 背景壁纸 | 任意图片作背景，支持填充/适应/原始尺寸，明暗主题可分别设置清晰度 |

## 安全边界：官方自己划的线

清理工具最重要的不是"能删多少"，而是"不会删什么"。官方 README 明确写了四条：

1. **不扫描、不删除** Windows Defender 根目录、隔离区、定义更新、平台数据等受保护内容；
2. Defender 清理只限于可重建的 `LocalCopy` 与 `Support` 目录；
3. **System32 清理只限于明确支持的 DirectX 着色器缓存路径**；
4. 部分文件需要管理员权限或重启，可能显示为未完成。

它自己给的使用建议是：**永久清理前逐项确认选中内容，重要数据先备份。**

对注册表、旧驱动、卸载残留这三个高风险模块，工具提供的是"列出候选 + 备份 + 你确认"的流程，不是"一键全自动"。这个设计取向值得肯定——清理工具最怕的就是默认全选。

## 怎么开始用

### 方式一：安装版

从 GitHub Releases 下载 `LightC_2.19.4_x64-setup.exe`（5.8 MB），正常安装即可。

### 方式二：便携版

下载 `LightC_portable_x64_v2.19.4.zip`（7.8 MB），解压后直接运行，不写系统目录。

如果需要把配置、本地数据和 WebView 数据也放在程序旁边，在可执行文件同级放一个 `LightC.portable.json`，它就变成完全便携模式。

### 方式三：离线 WebView2 版

`LightC_webview2_offline_x64_v2.19.4.exe` 有 290.5 MB，原因是内置了 WebView2 运行时。适合**没装 WebView2、也无法联网安装**的离线机器或内网环境。

### 从源码跑

需要 Node.js 20.19+、Rust 工具链和 Tauri 2 的前置依赖：

```bash
npm install
npm run dev          # 前端开发
npm run tauri dev    # 完整应用
npm run build        # 构建前端
```

打包脚本在 `pack.ps1`，i18n 一致性检查用 `npm run check:i18n`。

## 许可：能做与不能做

| 行为 | 是否允许 |
|---|---|
| 个人使用、免费下载运行 | ✅ |
| 查看、学习、安全审计源码 | ✅ |
| 为提交 PR 而 fork、修改 | ✅ |
| 非商业开发与评估 | ✅ |
| 商用、出租、托管服务 | ❌ 需书面许可 |
| 分发修改版或改名版 | ❌ |
| 分发编译产物（安装包/便携包） | ❌ PR 流程除外 |
| 移除版权与作者署名 | ❌ |
| 用 LightC 名义推广非官方版本 | ❌ |

一句话：**自己用、学着用都行；拿去卖或发布改版不行。**

## 适合谁

- C 盘经常告急、又不想装全家桶的 Windows 用户；
- 装了多个 AI 编程工具（Cursor、Claude Code、Codex、Windsurf 等），缓存目录堆了几十 GB 的开发者；
- 需要便携版、在内网或离线机器上做清理的运维；
- 想审计一个清理工具到底会删什么的安全同学（源码可读）。

## 不适合谁

- 需要批量部署到大量终端的团队：许可证不允许再分发，得逐台从官方渠道获取；
- 想要"一键全自动、什么都不用看"的用户：这个工具的核心交互就是让你确认；
- macOS / Linux 用户：只支持 Windows 10+；
- 需要商业集成或二次分发的场景。

## 项目现状

| 指标 | 值 |
|---|---|
| 仓库 | `Chunyu33/light-c` |
| Star / Fork | 4,852 / 204 |
| 开放 issue | 2 |
| 最新版本 | v2.19.4 |
| 更新节奏 | 很密，版本号已到 2.x 后期 |
| 最近更新下载量 | 安装包约 8,000 次、便携版约 1,300 次（Release 资源统计） |

issue 数量少（仅 2 个开放）说明维护响应及时，也可能说明使用者更倾向在群里反馈——这一点无法从仓库判断。

## 结语

LightC 的产品思路很清楚：**把"清理"拆成 15 个可单独确认的模块，而不是一个吓人的"一键优化"按钮。** 对清理工具来说，这个克制比功能数量更重要。

装之前只需要记住两件事：它是 **source available 不是开源**，别拿去做商用或再分发；清理前把重要的东西备份一遍，尤其是注册表和旧驱动模块。

## 参考资料

- 仓库：<https://github.com/Chunyu33/light-c>
- 官网：<https://www.lightc.app/>
- README：<https://github.com/Chunyu33/light-c/blob/main/README.md>
- 中文 README：<https://github.com/Chunyu33/light-c/blob/main/README.zh-CN.md>
- 许可证：<https://github.com/Chunyu33/light-c/blob/main/LICENSE>
- 更新日志：<https://github.com/Chunyu33/light-c/blob/main/CHANGELOG-zh.md>
- Releases：<https://github.com/Chunyu33/light-c/releases>

来源字段：2026-12-03｜GitHub 仓库与项目 README / LICENSE｜https://github.com/Chunyu33/light-c ｜LightC v2.19.4 介绍：Windows C 盘清理与磁盘分析工具，15 个模块覆盖垃圾、社交缓存、AI 工具残留、旧驱动与注册表，source-available 许可禁止商用与再分发｜适合需要轻量清理工具的 Windows 用户与装了多个 AI 编程工具的开发者，可作为选型与上手参考。
