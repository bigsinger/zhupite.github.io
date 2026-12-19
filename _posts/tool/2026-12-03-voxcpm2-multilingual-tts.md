---
layout: post
title: "VoxCPM2：44k Star 的多语言 TTS，能克隆声音也能从描述造新声音，怎么用"
categories: [tool]
description: "OpenBMB 的 VoxCPM2 是一个 2B 参数的多语言 TTS：30 种语言直接合成、从自然语言描述设计全新声音、参考音频克隆音色，输出 48kHz 音频。Apache-2.0 可商用，支持 Python API、CLI、vLLM-Omni 与端侧 llama.cpp。"
tags:
  - VoxCPM
  - TTS
  - 语音克隆
  - 多语言合成
  - 工具介绍
---

> **定位说明**：本文只介绍 VoxCPM 是什么、能做什么、怎么用，不展开模型架构与训练原理。声音克隆类工具涉及滥用风险，文末有必须读的合规部分。

## 一句话结论

VoxCPM2 是目前 GitHub 上最热的多语言开源 TTS 之一（44k+ Star）：**2B 参数、30 种语言直接合成、48kHz 输出**，三种声音玩法一条链路——用文字描述凭空造声音、用短音频克隆音色、用"参考音频 + 转录文本"做最高保真的克隆。全程 Apache-2.0，个人与商用都免费。

## 它是什么

| 项目 | 说明 |
|---|---|
| 项目 | OpenBMB / VoxCPM（voxcpm.com） |
| 定位 | Tokenizer-free 端到端多语言 TTS 系统 |
| 当前版本 | **VoxCPM2**（2B，2026.04 发布） |
| 许可证 | Apache-2.0，权重与代码均可商用 |
| 语言 | 30 种（含中文及粤语、四川话、吴语、闽南语等 9 个中文方言） |
| 输出 | 48kHz 音频（VoxCPM1.5 为 44.1kHz，0.5B 为 16kHz） |
| 依赖 | Python ≥ 3.10（<3.13）、PyTorch ≥ 2.5、CUDA ≥ 12.0 |
| 安装 | `pip install voxcpm`（PyPI 当前 2.0.3） |

版本矩阵：

| | VoxCPM2 | VoxCPM1.5 | VoxCPM-0.5B |
|---|---|---|---|
| 状态 | 最新 | 稳定 | 旧版 |
| 参数量 | 2B | 0.6B | 0.5B |
| 语言 | 30 | 中/英 | 中/英 |
| 采样率 | 48kHz | 44.1kHz | 16kHz |
| 声音设计 / 可控克隆 | ✅ | — | — |
| 显存占用 | ~8 GB | ~6 GB | ~5 GB |

## 四种玩法

### 1. 普通合成：给文字，出语音

```python
from voxcpm import VoxCPM
import soundfile as sf

model = VoxCPM.from_pretrained("openbmb/VoxCPM2", load_denoiser=False)
wav = model.generate(
    text="VoxCPM2 is the current recommended release for realistic multilingual speech synthesis.",
    cfg_value=2.0, inference_timesteps=10, seed=42,
)
sf.write("demo.wav", wav, model.tts_model.sample_rate)
```

30 种语言直接输入，不用语言标签；也会根据文本内容自动推断语气与节奏。

### 2. 声音设计：只靠一段描述造声音

把声音描述放在括号里，加在文本开头即可：

```python
wav = model.generate(
    text="(A young woman, gentle and sweet voice)Hello, welcome to VoxCPM2!",
)
```

不需要任何参考音频，描述里可以写性别、年龄、语气、情绪、语速。这是 VoxCPM2 相对前代的新能力。

### 3. 可控克隆：克隆音色 + 指令调风格

给一段参考音频克隆音色，同时用描述调整语速、情绪、风格：

```python
wav = model.generate(
    text="(slightly faster, cheerful tone)This is a cloned voice with style control.",
    reference_wav_path="path/to/voice.wav",
)
```

### 4. 终极克隆：参考音频 + 转录文本

同时提供参考音频和它的原文转录，模型从参考处无缝续写，尽量保留音色、节奏、情绪与风格的所有细节：

```python
wav = model.generate(
    text="This is an ultimate cloning demonstration using VoxCPM2.",
    prompt_wav_path="path/to/voice.wav",
    prompt_text="The transcript of the reference audio.",
    reference_wav_path="path/to/voice.wav",  # 可选，进一步提升相似度
)
```

另有 `generate_streaming()` 流式接口，边生成边吐音频块。

## CLI 与网页版

```bash
# 声音设计（无需参考音频）
voxcpm design --text "VoxCPM2 brings studio-quality multilingual speech synthesis." --output out.wav

# 可控克隆（参考音频 + 风格控制）
voxcpm clone --text "This is a voice cloning demo." --reference-audio voice.wav --output out.wav

# 终极克隆（参考音频 + 转录）
voxcpm clone --text "..." --prompt-audio voice.wav --prompt-text "reference transcript" --output out.wav

# 批量处理
voxcpm batch --input examples/input.txt --output-dir outs

# 可选：生成后时间戳（词级/字级）
pip install "voxcpm[timestamps]"
voxcpm design --text "欢迎使用 VoxCPM2。" --output out.wav --timestamps --timestamp-level char --timestamp-language zh
```

网页演示一条命令：`python app.py --port 8808`，`--device` 支持 `auto` / `cpu` / `mps` / `cuda` / `cuda:N`（Apple Silicon 用 MPS）。

## 部署选项

| 场景 | 方案 | 要点 |
|---|---|---|
| 个人 / 实验室 | PyTorch 直跑 | RTX 4090 上 RTF 约 0.3（即生成 1 秒音频约需 0.3 秒） |
| 高吞吐服务 | **Nano-vLLM-VoxCPM** | `pip install nano-vllm-voxcpm`，RTF 可到 ~0.13，支持并发请求与 FastAPI |
| 多租户生产 | **vLLM-Omni**（vLLM 官方 omni 扩展） | `vllm serve openbmb/VoxCPM2 --omni --port 8000`，提供 OpenAI 兼容的 `/v1/audio/speech` 接口，curl 即可调用 |
| 端侧 / 无 Python | **llama.cpp-omni** | GGUF 权重（BaseLM + Acoustic 两个文件），CPU / Metal / CUDA / Vulkan；M4 Pro 上 Q8_0 RTF 约 1.76 |

对多数人来说，先 PyTorch 跑通，再按吞吐需求决定要不要上 vLLM-Omni。

## 性能参考（官方自测，未独立复现）

挑三个公开基准里 VoxCPM2（2B）的数据：

| 基准 | 指标 | VoxCPM2 | 对比参照 |
|---|---|---|---|
| Seed-TTS-eval | test-EN WER ↓ / SIM ↑ | 1.84 / 75.3 | 开源阵营中上；SIM 高于多数开源模型 |
| Seed-TTS-eval | test-ZH CER ↓ / SIM ↑ | 0.97 / 79.5 | 中文识别误差率低、相似度靠前 |
| CV3-eval | hard-zh / hard-en CER ↓ | 8.55 / 8.48 | 低于 CosyVoice3-1.5B 的 9.77 / 10.55 |
| MLS 多语言 | 25 语 SIM ↑ | 多数语言第一（en 85.4、fi 89.0 等） | 相似度明显领先 ElevenLabs/Qwen3-TTS |
| MLS 多语言 | 部分语种 WER ↓ | 阿拉伯语 13.0、捷克语 24.1、乌克兰语 6.3 等偏高 | 相似度高≠识别误差低，冷门语言要注意 |

一个诚实的结论：**它最亮的是音色相似度，不是所有语言的识别误差**。阿拉伯语、捷克语、印地语、罗马尼亚语、乌克兰语的 WER 明显落后于 ElevenLabs 等闭源服务，选型时按目标语言看数据，别只看"30 语言"这个数字。

## 微调

三个版本都支持 SFT 与 LoRA，README 给了 LoRA（参数高效，推荐）与全量微调两套流程；想补冷门语言、做特定音色或行业风格，官方文档有配方。

## 许可与合规（必读）

**许可**：Apache-2.0，权重与代码可商用——这是它比多数闭源 TTS 吸引人的地方。

**风险**：官方在 "Risks and Limitations" 里写得很直白：

1. **严格禁止**用声音克隆做冒名、诈骗或虚假信息；建议任何 AI 生成内容都要明确标注；
2. 声音设计与可控克隆的结果**不同次运行可能不一致**，官方建议生成 1–3 次挑选满意结果；
3. 30 种语言之外的语种可直接试或自行微调，官方计划逐步扩展；
4. 生产环境使用前，建议按自己的场景做充分测试与安全评估。

翻译成行动建议：**克隆别人声音前先取得同意；生成的语音标注"AI 合成"；不用于客服诈骗、伪造证据、虚假名人音频等场景。** 能力上做得到，不代表法律上允许。

## 适合谁 / 不适合谁

**适合**：内容创作（配音、有声内容、多语言视频）；产品要内置 TTS 且希望免费商用的团队；需要多语言或中文方言合成的场景；想本地化、不想数据出域的部署。

**不适合**：对阿拉伯语、捷克语等冷门语言识别质量有硬要求的场景（先看 WER）；没有 GPU 又不想用云服务的用户（CPU 可跑但慢）；任何未授权的语音克隆用途。

## 项目现状

| 指标 | 值 |
|---|---|
| 仓库 | `OpenBMB/VoxCPM`，Python |
| Star / Fork | 44,194 / 5,046 |
| 许可证 | Apache-2.0 |
| 创建时间 | 2025-09-16 |
| PyPI | `voxcpm` 2.0.3 |
| 里程碑 | 2025.09 0.5B（HF 趋势榜第 1）→ 2025.12 1.5B（GitHub 趋势榜第 1）→ 2026.04 VoxCPM2 |

## 结语

VoxCPM 的路线很清晰：**先用 0.5B 验证可行性，1.5B 补 SFT/LoRA，2B 一步到位加声音设计与可控克隆**，每代都开源 Apache-2.0。对想本地部署 TTS、又要免费商用许可的团队，它是目前综合成本最低的选项之一。

装之前记住三件事：先看目标语言的 WER；克隆要授权；生成的语音标清楚是 AI。其余交给 `pip install voxcpm`。

## 参考资料

- 仓库：<https://github.com/OpenBMB/VoxCPM>
- 官网：<https://voxcpm.com>
- PyPI：<https://pypi.org/project/voxcpm/>
- vLLM-Omni（生产部署）：<https://github.com/vllm-project/vllm-omni>
- llama.cpp-omni（端侧推理）：<https://github.com/tc-mb/llama.cpp-omni>

来源字段：2026-12-03｜GitHub 仓库与项目 README｜https://github.com/OpenBMB/VoxCPM ｜VoxCPM2 介绍：2B 多语言 TTS，30 语言、48kHz、声音设计与可控克隆，Apache-2.0 可商用；含安装、Python API、CLI、部署选项与官方评测数据｜适合内容创作、产品内置 TTS 与本地化语音合成的团队选型参考。文中不含模型架构原理。
