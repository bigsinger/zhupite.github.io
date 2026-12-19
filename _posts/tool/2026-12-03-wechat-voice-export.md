---
layout: post
title: "导出微信收藏语音为WAV"
categories: [tool]
description: "用微信播放目标收藏语音，让微信自行解密缓存；再用wxvoice找到本机已解密的 SILK 数据并解码为 PCM WAV。全程不经过麦克风或扬声器回录。"
tags:
  - wxvoice
  - 微信语音导出
  - WeChat 4.x
  - Windows 工具
  - 工具介绍
---


## 核心方案：微信收藏语音导出 WAV

**一句话：** 用微信播放目标收藏语音，让微信自行解密缓存；再用 `wxvoice` 找到本机已解密的 SILK 数据并解码为 PCM WAV。全程不经过麦克风或扬声器回录。

### 开源方案与地址

**核心工具：HestiaLab / wxvoice（wechat-voice-export）**

- 仓库：`https://github.com/HestiaLab/wechat-voice-export`
- v0.1.0 发布页（Windows x64 可执行文件）：`https://github.com/HestiaLab/wechat-voice-export/releases/tag/v0.1.0`
- 使用指南：`https://github.com/HestiaLab/wechat-voice-export/blob/v0.1.0/docs/guides/usage.md`

**机制与许可边界：** wxvoice 从磁盘 `.silk` / `.silk_temp` 缓存中按密文 MD5 去重，得出短编号和候选长度；微信播放时，明文 SILK 载荷会短暂进入 `Weixin.exe` 进程内存，工具只读扫描该内存恢复载荷，再解码为 24 kHz 单声道 16-bit PCM WAV。仅支持 Windows x64 + 微信 4.x；不注入进程、不写内存转储、不联网。SILK SDK 使用 BSD 风格许可，编解码器存在独立专利声明；项目本身的具体许可证建议以仓库 `LICENSE` 文件为准。

**相关开源组件（补充）：**

- **wx-voice**（`https://github.com/Ang-YC/wx-voice`，MIT 许可）：SILK 与 MP3/M4A/WAV 等通用格式互转的编解码库，适合**已有明文 SILK、只需转码**的场景。维护分支 `binsee/wx-voice` 同样为 MIT 许可，已提供预编译 SILK SDK，支持 Windows x64/arm64。
- **Rust SILK v3 工具**：内置官方 SILK C 源码（BSD 3-Clause），提供 CLI，覆盖微信语音（含腾讯前缀）与 PCM/WAV 互转，同样可作为独立解码组件参考。

> 这套方案的关键不在解码本身，而在于**让微信完成解密并把明文 SILK 暴露在可读内存中**；wxvoice 负责定位、校验并调用解码器完成最后一步。仅做格式转码时，wx-voice 等组件更轻量。

### 最小操作步骤

1. 在微信收藏中找到目标语音，必要时先播放一次生成缓存。
2. 找到本账号 `xwechat_files\账号目录\business\favorite\temp` 下的 `.silk` 或 `.silk_temp` 文件。
3. 将**一个**缓存文件拖到 `导出微信收藏语音.cmd`，或双击入口后粘贴完整路径。
4. 按提示回车，切回微信，在 **60 秒内播放同一条收藏语音**。
5. 到 `exports` 试听 `voice_短编号_日期_时间.wav`，检查开头、中间、结尾和时长后重命名保存。

### 关键边界

- 只处理本人有权访问的收藏语音；必须依赖原账号微信能播放并加载对应音频，**只有缓存文件无法保证恢复**。
- 短编号只用于选择缓存，不能解密，也不能单独证明候选就是目标声音。
- 每次换语音都要重新选择文件或短编号；出现多个候选时逐一试听。
- 长期留存优先保存原始 WAV，再另存剪辑版或 MP3。