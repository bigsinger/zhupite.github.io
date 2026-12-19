---
layout: post
title: "wxvoice：把微信 4.x 收藏语音导出为 WAV/MP3，v0.1.0 怎么用"
categories: [tool]
description: "wxvoice 是 Windows 上的命令行小工具，把微信 4.x 已收藏的语音导出为 WAV（可加 MP3），只读扫描本机进程内存、不联网不注入。本文介绍安装、list/export 三步流程、参数与退出码，并附本机实测记录。"
tags:
  - wxvoice
  - 微信语音导出
  - WeChat 4.x
  - Windows 工具
  - 工具介绍
---

> **⚠️ 使用边界（先读这个）**：这个工具读取的是**本机微信进程内存**。它只能也应该用于**导出你本人账号在本机产生的、且你确认有权访问的语音**。未经授权获取他人语音、批量搬运聊天数据，既违反微信服务条款与本地数据政策，也可能触及法律。本文只介绍功能与用法，不展开任何内存采集原理。

## 一句话结论

wxvoice 是一个 277 KB 的 Windows 命令行工具：在微信 4.x 里**播放过的收藏语音**，播放后运行两条命令，就能导出成规范 WAV（可选同时生成 MP3）。设计上刻意克制——不联网、不注入进程、不写内存转储、不修改微信数据。

## 它是什么

| 项目 | 说明 |
|---|---|
| 定位 | 微信 4.x 收藏语音导出工具 |
| 技术栈 | C 语言命令行程序（CMake + Ninja 构建） |
| 当前版本 | v0.1.0 |
| 许可证 | MIT（`third_party/silk/` 保留上游许可） |
| 平台 | 仅 Windows x64（已验证） |
| 适用范围 | 微信 4.x（进程名 `Weixin.exe`）的**收藏语音** |
| 输出格式 | WAV（单声道 16-bit PCM，采样率取自流，微信语音通常 24 kHz）；装 ffmpeg 后可同时出 MP3 |
| 明确不做 | 不解密微信数据库、不导出文字/图片/视频/聊天记录、不支持微信 3.x、不支持 macOS/Linux、无批量导出与监听模式 |

一句话概括它的工作流：**磁盘上只有加密副本，明文只在"播放"瞬间驻留内存**——所以它要求你先播放，再导出。

## 三步工作流

### 第 0 步：拿到程序

直接从 Releases 下载 `wxvoice-v0.1.0-windows-x64.exe`（277 KB，免安装），或按 README 用 CMake 自行构建：

```powershell
./scripts/bootstrap.ps1
cmake --preset ninja-release
cmake --build --preset ninja-release
```

构建需要 CMake 3.21+、支持 C11 的编译器、Ninja 和 Python 3；产物在 `build/ninja-release/bin/wxvoice.exe`。

### 第 1 步：列出收藏语音

```powershell
./wxvoice.exe list
```

默认在 Windows"文档"目录下找 `xwechat_files`（也试 `%USERPROFILE%\Documents\xwechat_files`）。可以显式指定数据根：

```powershell
./wxvoice.exe list --root "D:\WeChat\xwechat_files"
```

输出按密文 MD5 去重，每行给出：序号、短哈希、密文字节数、预期明文区间、来源数量与代表性路径。

### 第 2 步：在微信里播放目标语音

**关键一步，不能省。** 明文 SILK 载荷只在播放或打开语音后进入 `Weixin.exe` 内存。没播放就导出，工具会提示"未找到明文语音载荷"。

### 第 3 步：导出

```powershell
./wxvoice.exe export 1 --out "D:\微信语音导出"
./wxvoice.exe export a1b2c3d4 --out "D:\微信语音导出" --mp3 --watch 30
```

微信常同时跑多个进程，工具自动扫描全部匹配进程并合并候选，一般不用手动 `--pid`。常用选项：

| 选项 | 说明 |
|---|---|
| `--root <目录>` | 指定 `xwechat_files` 或账号目录 |
| `--out <目录>` | 输出目录，默认当前目录下 `exports`；**不得位于微信数据根内**（含符号链接解析后路径） |
| `--name <基名>` | 输出文件基名，不含扩展名 |
| `--mp3` | 同时生成 MP3（需要 ffmpeg） |
| `--ffmpeg <路径>` | 指定 ffmpeg 可执行文件 |
| `--process <名称>` | 微信进程名，默认 `Weixin.exe` |
| `--pid <PID>` | 只扫指定进程；省略则自动扫全部匹配进程 |
| `--watch <秒>` | 未命中时轮询进程直到找到或超时（1–3600 秒） |
| `--candidate <N>` | 存在多个音频不同的候选时选第 N 个 |
| `--force` | 覆盖已存在的输出文件 |
| `--verbose` | 调试信息 |

多个进程/内存副本可能持有字节略有差异但解码相同的 SILK 容器，工具会先合并音频等价的候选；只有真不同的候选才要求你用 `--candidate N` 明确选择，越界不会写文件。

### 退出码

| 退出码 | 含义 |
|---|---|
| 0 | 成功 |
| 2 | 参数、路径、覆盖冲突或输出目录位于数据根内 |
| 3 | 未找到收藏语音资产 |
| 4 | 微信进程不存在、无候选、轮询超时或候选歧义 |
| 5 | SILK 解码或文件写入失败 |
| 6 | MP3 编码失败（WAV 已保留） |

## 本机实测记录

按你的要求，我在 **Windows 环境**下实际下载并运行了 v0.1.0 发布二进制：

| 操作 | 结果 |
|---|---|
| 下载 | `wxvoice-v0.1.0-windows-x64.exe`，277,504 字节，PE32+ x64 控制台程序 |
| `--help` | 正常输出中文用法与全部选项，退出码 0 |
| `--version` | 输出 `wxvoice 0.1.0`，退出码 0 |
| `list`（无微信数据根） | 报错"微信数据根不存在或不可读（尝试过: C:\Users\...\Documents/xwechat_files），请用 --root 指定"，退出码 **2**，与文档退出码表一致 |
| `export 1 --out /tmp/x`（同上） | 同样报数据根错误，退出码 2 |

即：**CLI 可用、错误处理符合文档、无微信环境时优雅失败**。本机没有微信 4.x 与收藏语音，导出链路未做端到端验证——本段只验证到"程序能跑、参数正确、退出码语义准确"。

## 安全边界（官方承诺）

1. 只处理本人设备上的数据，扫描内存前会打印一次提示；
2. 只读扫描进程名匹配的微信进程（默认 `Weixin.exe`），不注入、不写数据；
3. 不联网、不生成内存转储、不修改微信数据；
4. 不请求管理员权限，不尝试提权；
5. 输出目录不得位于微信数据根内（含符号链接解析后路径）。

## 限制

- **依赖微信 4.x 当前的内存布局**：微信升级后扫描可能失效（但不会修改数据）；
- 必须先在微信播放目标语音，工具不会自动操作微信；
- 进程内存读取可能被安全软件拦截；
- 仅验证 Windows x64；
- SILK SDK 是 BSD 风格许可，但 **SILK 编解码器存在独立专利声明**，分发前需自行复核许可与专利约束。

## 适合谁 / 不适合谁

**适合**：想把自己账号收藏的语音导出留存、归档到本地目录的个人用户；需要把微信语音转成可播放文件做合规备份的人（前提是数据权属清晰）。

**不适合**：任何想获取他人语音或未授权聊天数据的行为——这是红线；需要批量导出全部聊天记录的用户（它明确不做）；微信 3.x 用户；macOS/Linux 用户；不想接受"先播放再导出"这个别扭步骤的人。

## 项目现状

| 指标 | 值 |
|---|---|
| 仓库 | `HestiaLab/wechat-voice-export` |
| Star / Fork | 1 / 0 |
| 最新版本 | v0.1.0（2026-10-22） |
| 许可证 | MIT |
| 维护状态 | 早期项目，文档齐全（README/使用指南/CMake/安全政策/ADR 一应俱全） |

⚠️ 这是**只有 1 个 Star 的新项目**。功能与文档都做得规范，但使用者极少、未经大量环境验证；当个人工具试用可以，不要把它当成熟生产工具依赖。

## 结语

wxvoice 的价值在"克制"：一个只做一件事（微信 4.x 收藏语音 → WAV/MP3）的 277 KB 工具，把安全边界写进 README 和每个版本（不联网、不注入、不写转储、只读扫描），连导出目录都禁止放在微信数据根内。

用它之前只需确认一件事：**这些语音确实是你本人的、你有权导出。** 确认了，它就是方便；没确认，它就是越界。

## 参考资料

- 仓库：<https://github.com/HestiaLab/wechat-voice-export>
- 使用指南（v0.1.0）：<https://github.com/HestiaLab/wechat-voice-export/blob/v0.1.0/docs/guides/usage.md>
- README：<https://github.com/HestiaLab/wechat-voice-export/blob/v0.1.0/README.md>
- 安全政策：<https://github.com/HestiaLab/wechat-voice-export/blob/v0.1.0/SECURITY.md>
- Releases：<https://github.com/HestiaLab/wechat-voice-export/releases>

来源字段：2026-12-03｜GitHub 仓库 README 与 docs/guides/usage.md（v0.1.0），并在本机 Windows 实测发布二进制｜https://github.com/HestiaLab/wechat-voice-export ｜wxvoice v0.1.0 介绍：微信 4.x 收藏语音导出为 WAV/MP3 的命令行工具，含三步流程、参数、退出码与本机实测记录｜适合想把本人收藏语音导出留存的 Windows 用户；本文不含任何内存采集原理，也不支持未授权数据导出。
