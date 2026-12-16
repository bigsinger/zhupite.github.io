---
layout: post
title: "OmniVoice：646 种语言的零样本 TTS，VoiceStudio 的默认引擎，怎么用"
categories: [tool]
description: "k2-fsa 与小米合作的 OmniVoice 是 600+ 语言零样本 TTS：短音频克隆、属性描述造声音、自动选声音三种模式，支持笑声等非语言符号与拼音发音纠正。Apache-2.0，NVIDIA/Apple/Intel 三平台可跑。"
tags:
  - OmniVoice
  - TTS
  - 零样本语音合成
  - 多语言
  - 工具介绍
---

> **定位说明**：本文只介绍 OmniVoice 是什么、能做什么、怎么用，不展开模型架构原理。这是 VoiceStudio 的默认引擎（本站前一篇介绍过），也是 k2-fsa 生态的核心模型——三篇对照看：VoxCPM2 是"能挂进 VoiceStudio 的引擎之一"，OmniVoice 是"VoiceStudio 开箱默认的引擎"。

## 一句话结论

OmniVoice 是**语言覆盖最广的开源零样本 TTS**：646 种语言、58.1 万小时训练数据（官方口径），三种玩法——给段参考音频克隆声音、给一句属性描述造声音、或者什么都不给让它自动选声。Apache-2.0 授权，NVIDIA、Apple Silicon、Intel Arc 都能跑。

## 它是什么

| 项目 | 说明 |
|---|---|
| 项目 | k2-fsa / OmniVoice（小米合作研究项目） |
| 定位 | 大规模多语言零样本 TTS 模型 |
| 许可证 | Apache-2.0（代码仓库） |
| 语言 | **646 种**（官方列表，含 ISO 639-3 代码与训练时长表） |
| 训练数据 | 总计 58.1 万小时（官方口径） |
| 当前版本 | PyPI `omnivoice` 0.2.1 |
| 输出采样率 | 24 kHz |
| 论文 | arXiv 2604.00688（Diffusion Language Models） |
| 关系 | **非小米官方产品**（README 免责声明写明），k2-fsa 出品 |

## 三种生成模式

### 1. 声音克隆（最稳的模式）

给参考音频 + 它的转录文本；不给转录文本也行，模型会用 Whisper 自动转写：

```python
from omnivoice import OmniVoice
import soundfile as sf
import torch

model = OmniVoice.from_pretrained("k2-fsa/OmniVoice", device_map="cuda:0", dtype=torch.float16)

audio = model.generate(
    text="Hello, this is a test of zero-shot voice cloning.",
    ref_audio="ref.wav",
    ref_text="Transcription of the reference audio.",
)
sf.write("out.wav", audio[0], 24000)
```

- 参考音频建议 **3–10 秒**；太长反而拖慢推理、可能降低克隆质量。
- 跨语言克隆（参考音频语言 ≠ 目标语言）会带上参考语言的**口音**。
- 想跨会话复用同一声音：先 `create_voice_clone_prompt` 存成 `.pt` 文件，以后直接加载，省掉每次转写。

### 2. 声音设计（中文/英文训练，可泛化到其他语言）

不用参考音频，用属性描述造声音：性别、年龄、音高、耳语风格、英语口音、中文方言，逗号分隔自由组合：

```python
audio = model.generate(
    text="Hello, this is a test of zero-shot voice design.",
    instruct="female, low pitch, british accent",
)
```

官方提醒：**声音设计只在中文和英文数据上训练**，其他语言能用但低资源语言可能不稳定——想要稳定声音，优先走克隆模式。

### 3. 自动声音

不提供任何声音提示，模型自己选一个声音朗读：

```python
audio = model.generate(text="This is a sentence without any voice prompt.")
```

### 精细控制

| 控制 | 用法 |
|---|---|
| 非语言符号 | 文本里插 `[laughter]`、`[sigh]`、`[question-oh]`、`[surprise-wa]` 等 13 种标签 |
| 中文发音纠正 | 带声调拼音：`打ZHE2出售后他严重SHE2本了，再也经不起ZHE1腾了` |
| 英文发音纠正 | CMU 音标：`[B EY1 S] guitar` vs `[B AE1 S] fish` |
| 数字朗读 | `normalize_text=True`（需 `pip install "omnivoice[tn]"`，英文用 WeTextProcessing、其他语言回退 num2words） |
| 速度/时长 | `speed=1.2` 或固定 `duration=10.0` |
| 扩散步数 | `num_step=32`（默认，可降 16 提速） |

## 安装

```bash
# NVIDIA GPU（按你的 CUDA 版本选 wheel，示例 cu128）
pip install torch==2.8.0+cu128 torchaudio==2.8.0+cu128 --extra-index-url https://download.pytorch.org/whl/cu128
pip install omnivoice

# Apple Silicon
pip install torch==2.8.0 torchaudio==2.8.0
pip install omnivoice

# Intel Arc GPU（XPU，A310/B50 实测过）
pip install torch torchaudio --index-url https://pytorch-extension.intel.com/release-whl/stable/xpu/us/
pip install omnivoice
```

`uv sync` 也可；国内拉不到 HuggingFace 模型时先 `export HF_ENDPOINT="https://hf-mirror.com"`。

## CLI 三件套

| 命令 | 用途 |
|---|---|
| `omnivoice-demo --ip 0.0.0.0 --port 8001` | 本地 Gradio 网页界面（克隆 + 设计） |
| `omnivoice-infer` | 单条推理：克隆 / 设计 / 自动三模式都支持 |
| `omnivoice-infer-batch` | 批量 + 多 GPU 分发，测试列表是 JSONL |

单条示例：

```bash
omnivoice-infer --model k2-fsa/OmniVoice \
    --text "This is a test for text to speech." \
    --ref_audio ref.wav --ref_text "Transcription of the reference audio." \
    --output hello.wav

# 声音设计
omnivoice-infer --model k2-fsa/OmniVoice \
    --text "..." --instruct "male, British accent" --output hello.wav
```

批量 JSONL 每行一个任务：`{"id","text","ref_audio","ref_text","instruct","language_id","duration","speed"}`，只有 `id` 和 `text` 必填。

## 性能

| 指标 | 官方口径 |
|---|---|
| RTF | 最低 0.025（比实时快约 40 倍） |
| FlashInfer 加速 | 无损 2.0–2.9x；H100 上 batch=8 时 RTF 0.0115（官方基准，fp16、32 步） |
| CUDA graph | 单流（batch=1）推荐，比普通 FlashInfer 再快约 20% |

速度是它相对同类的明显卖点；FlashInfer 安装需要匹配 CUDA 版本的专用 wheel，属于进阶项，日常用不到。

## 生态

- **VoiceStudio**（前一篇）：把它做成默认引擎，封装成桌面应用；
- HuggingFace Space / Colab 笔记本 / 本地 web demo 三条零代码试用路径；
- `docs/community-projects.md` 收录大量社区集成；
- 训练/微调完整示例在 `examples/`，可以自己补语言、调音色。

## 合规（官方免责声明原文）

README 的 Disclaimer 值得原样记住：

> 本项目是研究产物，**不是小米官方产品**；开发者不对使用后果负责。
> **严格禁止**将本模型用于未授权的声音克隆、声音冒充、欺诈、诈骗或其他非法/不道德活动。

## 适合谁 / 不适合谁

**适合**：需要超多语言覆盖的 TTS（646 语言是当前开源天花板）；做"克隆一次、复用多次"的场景（提示文件缓存很实用）；批量合成需要高吞吐的团队（CLI 批量 + FlashInfer）；已经在用 VoiceStudio 想了解默认引擎能力的用户。

**不适合**：想要"声音设计开箱即稳"的非中英用户（先测目标语言）；必须离线安装又懒得配 GPU 的环境（模型需要下载，CPU 可用但慢）；未授权克隆的任何场景。

## 项目现状

| 指标 | 值 |
|---|---|
| 仓库 | `k2-fsa/OmniVoice`，Python |
| Star / Fork | 18,483 / 2,717 |
| 最新版本 | PyPI `omnivoice` 0.2.1 |
| 许可证 | Apache-2.0 |
| 创建时间 | 2026-03-31 |
| 语言数据 | 646 语言 / 58.1 万小时（docs/languages.md） |

## 结语

OmniVoice 的三件事做得很清楚：**语言覆盖做到开源第一**（646）、**零样本三模式一条 API**（克隆/设计/自动）、**速度做到实时 40 倍以上**。配合 VoiceStudio 桌面封装和完整训练示例，它是"想在本机跑多语言 TTS"的默认起点。

动手前记住三条：参考音频 3–10 秒、声音设计对非中英语言要实测、克隆必须获得授权。

## 参考资料

- 仓库：<https://github.com/k2-fsa/OmniVoice>
- 语言列表：<https://github.com/k2-fsa/OmniVoice/blob/master/docs/languages.md>
- HuggingFace 模型：<https://huggingface.co/k2-fsa/OmniVoice>
- 论文（arXiv 2604.00688）：<https://arxiv.org/abs/2604.00688>
- PyPI：<https://pypi.org/project/omnivoice/>
- 关联阅读（本站）：VoiceStudio 介绍 <https://zhupite.com/tool/voicestudio-local-voice-studio.html>、VoxCPM2 介绍 <https://zhupite.com/tool/voxcpm2-multilingual-tts.html>

来源字段：2026-12-03｜GitHub 仓库、README 与 docs/languages.md｜https://github.com/k2-fsa/OmniVoice ｜OmniVoice 介绍：646 语言零样本 TTS，克隆/设计/自动三种模式，24kHz 输出、RTF 0.025，Apache-2.0；含安装、Python API、CLI 与合规边界｜适合需要多语言 TTS 或本地语音合成的团队选型参考。文中不含模型架构原理。
