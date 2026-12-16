---
layout: post
title: "VoiceStudio：128k Star 的本地 ElevenLabs 替代品，克隆、配音、听写一条龙"
categories: [tool]
description: "VoiceStudio 是 AGPL-3.0 的全本地语音工作室：克隆、设计声音、视频配音、听写、转录与有声书，声称支持 646 种语言。默认引擎 OmniVoice，可切换 VoxCPM2、CosyVoice3、IndexTTS 等，覆盖桌面、移动端。"
tags:
  - VoiceStudio
  - 语音克隆
  - 本地优先
  - 视频配音
  - 工具介绍
---

> **定位说明**：本文只介绍 VoiceStudio 是什么、能做什么、怎么用，不展开实现原理。声音克隆涉及滥用风险，文末有必须读的合规部分。顺带一提：本站前一篇介绍过 VoxCPM2，VoiceStudio 把它作为可选引擎之一——两篇可以对照看。

## 一句话结论

VoiceStudio 是目前开源语音应用里**热度最高**的本地替代品（128k+ Star）：一个应用同时做**语音克隆、声音设计、视频配音、听写、转录和有声书**，宣称覆盖 646 种语言，全部在本地跑。它不是单一模型，而是一个"语音模型管理器"——默认用 OmniVoice，也可以换 VoxCPM2、CosyVoice3、IndexTTS 等一堆引擎。

## 它是什么

| 项目 | 说明 |
|---|---|
| 项目 | debpalash / VoiceStudio（voicestudio.sh） |
| 定位 | 全本地（fully-local）的 AI 语音工作室 |
| 许可证 | AGPL-3.0（应用层；模型各有自己的许可） |
| 当前版本 | v0.6.1 |
| 默认引擎 | k2-fsa/OmniVoice |
| 语言 | 官方声称 646 种（取决于所选引擎） |
| 平台 | Windows、macOS、Linux、Android、iOS（均有发布产物） |
| 热度 | 128,662 Star / 14,468 Fork（核验时） |

一句话概括它的产品形态：**不是"一个 TTS 模型"，而是"一个语音应用的启动器 + 引擎仓库 + 模型许可管理"。** 想用哪个引擎、哪个转录模型，在应用里选，模型按需下载。

## 能做什么

官方 feature catalog 列了 12 项功能，核心六件套：

| 功能 | 说明 |
|---|---|
| 语音克隆 | 参考音频克隆音色，本地检查与导出 |
| 声音设计 | 从文字描述生成全新声音 |
| 视频配音 | 多说话人配音、导出字幕，有专门指南 |
| 听写小部件 | 悬浮式实时听写（sherpa-onnx 驱动） |
| 转录 | WhisperX 默认，可换 Faster-Whisper、MLX Whisper、FunASR、Parakeet、Moonshine 等 |
| 有声书 | 长文本分章朗读生成 |

再加六项周边能力：**人声分离、说话人分离（diarization）、批量队列、MCP Server**（可被 Agent 调用）、**AI 水印**（标注生成内容）、以及"GPU 自动检测 + 远程模型下载 + 可扩展引擎"这类工程特性。

## 引擎生态：一个应用，几十个引擎

语音生成（节选）：

| 引擎 | 说明 |
|---|---|
| VoiceStudio（默认） | 由 k2-fsa/OmniVoice 驱动 |
| VoxCPM2 | 上一篇文章介绍过的 2B 多语言 TTS |
| CosyVoice 3 / CosyVoice 3 GGUF | 阿里的多语言 TTS（GGUF 版走 Vulkan） |
| IndexTTS 2.5 | 标注为 ⚡ 推荐项 |
| KittenTTS、MLX-Audio、MOSS-TTS、gpt-sovits、sherpa-onnx、ming-tts、pockettts、dots.tts 等 | 各有适用场景 |

转录引擎：**WhisperX**（默认）、Faster-Whisper、MLX Whisper、PyTorch Whisper、Parakeet TDT、Moonshine、FunASR，以及 OpenAI 兼容服务（需自配服务器）。

选型逻辑很简单：**中文/方言 → CosyVoice 或 FunASR；多语言高质量 → VoxCPM2 或 IndexTTS；低资源设备 → sherpa-onnx / pockettts。** 引擎在 Model Manager 里随时切。

## 怎么开始用

### 桌面端

| 平台 | 安装 |
|---|---|
| Windows | `VoiceStudio-0.6.1-win-x64.exe`（166 MB）/ win-arm64 |
| macOS | `mac-arm64.dmg`（183 MB）/ mac-x64（189 MB） |
| Linux | AppImage（189 MB）或 `.deb`（155 MB）；支持 snap（`sudo snap connect voicestudio:audio-record` 授权录音） |

### 移动端

Release 里有 `android.apk`（134 MB）、`android.aab` 与 iOS 的 unsigned `.ipa`——Android 可以直接装，iOS 需要自行签名。

### 从源码跑

```bash
git clone https://github.com/debpalash/VoiceStudio.git
cd VoiceStudio
# Nix / NixOS 进 FHS 开发环境后：
nix develop .#fhs
bun run dev
```

模型默认从远程下载（首次按引擎大小不等），也可以手动导入本地模型文件。

## Pro 与 Cloud

| 档位 | 内容 |
|---|---|
| 免费（开源） | AGPL-3.0 条款下使用，本地功能齐全 |
| **VoiceStudio Pro** | 商业授权（代码用于客户项目）、1 用户 3 设备、把任务下发到自己的其他 GPU、新功能优先 |
| **VoiceStudio Cloud** | 托管语音与配音 API（"即将推出"）：免 GPU、按日/项目计费、长任务自动运行 |

注意免费档的边界：**AGPL-3.0 允许商用，但修改并对外提供服务时有 AGPL 的对应义务**（源码提供）；"拿去给客户做付费项目"是 Pro 商业授权覆盖的场景，两者别搞混。

## 许可与合规（必读）

官方在 License 与负责使用部分写得很清楚，它的模型许可管理也做得比多数项目严谨：

1. **AGPL-3.0 只覆盖应用本身**。模型权重、声音、生成产物各有自己的许可，Model Manager 对每个模型显示许可；`backend/config/model_licenses.json` 登记了 63 个模型仓库，带商业使用审查标记，CI 里还有一道"缺记录就失败"的门禁。
2. **克隆声音必须得到所有者许可**——官方原文就是这句话。
3. 官方提供的 **AI 水印**功能就是为了让生成内容可被识别；建议开启。

值得说一句：这个仓库对"模型许可没审清楚"的诚实度很高——inventory 文档明确写"目前没有任何一条记录声称完成商业使用审查"，大量记录是 `unreviewed`。也就是说：**"AGPL-3.0" 管得住应用代码，管不住每个模型的权重条款，商用前逐个核对。**

## 适合谁 / 不适合谁

**适合**：不想把语音数据发到云上的创作者与团队；需要多引擎自由切换、按语言/场景选模型的人；要在本地做配音、听写、转录流水线的用户；给 Agent 加语音能力（MCP Server）的开发者。

**不适合**：只要"装一个就跑、不想研究引擎"的用户（首次要选引擎 + 下载模型）；对 AGPL 义务敏感、不想开源自己服务的商业项目；需要开箱即用的托管 API 的人（Cloud 还没出）；追求最小体积的用户（桌面包 150–190 MB）。

## 项目现状

| 指标 | 值 |
|---|---|
| 仓库 | `debpalash/VoiceStudio`，Python 为主的大型 monorepo |
| Star / Fork | 128,662 / 14,468 |
| 最新版本 | v0.6.1 |
| 提交数 | 8,740 |
| 创建时间 | 2026-04-09 |
| 许可 | AGPL-3.0 |

⚠️ 这个 Star 量在同类里几乎是现象级（4 月起一年不到涨到 128k）。热度高意味着功能迭代快、issue 响应活跃，也意味着 README 里的数字（646 语言、几十引擎）要**按引擎逐个验证**，别当单一产品承诺。

## 结语

VoiceStudio 的价值在于把"本地语音"这件事**从命令行拼装变成了一个应用**：克隆、设计、配音、听写、转录、有声书六个场景一个入口，几十个引擎按需切换，连模型许可以及 AI 水印都做成了一等公民。

适合它的用法：数据敏感、不想出域 → 本地跑；多语言内容制作 → 按语言选引擎；给客户交付 → 先买 Pro 商业授权，并逐个核对模型条款。

## 参考资料

- 仓库：<https://github.com/debpalash/VoiceStudio>
- 官网：<https://voicestudio.sh/>
- 功能与引擎目录：<https://github.com/debpalash/VoiceStudio/blob/main/docs/feature-catalog.md>
- 模型许可清单：<https://github.com/debpalash/VoiceStudio/blob/main/docs/licensing/model-inventory.md>
- Releases：<https://github.com/debpalash/VoiceStudio/releases>

来源字段：2026-12-03｜GitHub 仓库、README 与 feature-catalog / model-inventory 文档｜https://github.com/debpalash/VoiceStudio ｜VoiceStudio v0.6.1 介绍：AGPL-3.0 全本地语音工作室，克隆/配音/听写/转录/有声书一体，OmniVoice 默认、可换 VoxCPM2 等几十引擎；含安装、Pro/Cloud 与模型许可要点｜适合想本地化语音流水线或给 Agent 加语音能力的团队选型参考。文中不含任何模型原理。
