---
layout: post
title: "小米电视 DeepSeek 语音助手：无需 root，复用小爱唤醒和原声播报，把知识问答交给 DeepSeek Flash"
categories: [tool]
description: "开源的小米电视 DeepSeek 语音助手桥接（MIT，Java）：复用内置远场麦克风、小爱唤醒与原声 TTS，将知识问答分流给 DeepSeek Flash，原生操作仍由小爱处理；支持连续对话与播报中插话。目前仅在 MiTV-ASTP0（Android 9、小爱 5.11.6.0）验证，其他机型未验证。"
tags:
  - xiaomi-tv
  - deepseek
  - voice-assistant
  - adb
  - bridge
---

## 一句话结论

小米电视 DeepSeek 语音助手是一个**把知识问答交给 DeepSeek、其余仍由小爱处理**的开源桥接 App（MIT，Java）：**无需 root**，复用电视内置远场麦克风、小爱唤醒和原声播报——喊一声"小爱同学"提问，涉及知识问答的内容由 DeepSeek Flash 回答（小爱原声读出来），原生操作（音量、打开设置等）仍由小爱自己处理；支持**连续追问和播报中插话**。**注意：目前只在 MiTV-ASTP0（mulan）、Android 9、小爱 5.11.6.0 上验证通过，其他设备尚未验证。**

## 它是什么

| 项目 | 说明 |
|---|---|
| 项目 | Pandas886 / xiaomi-tv-deepseek |
| 定位 | 独立 App 与原生小爱的桥接（知识问答 → DeepSeek Flash） |
| 许可证 | MIT（原厂组件及第三方服务不在本许可范围） |
| 语言 | Java |
| 热度 | 约 1 Star / 0 Fork（极早期项目） |
| 创建时间 | 2026-10-21，最近推送 2026-10-21（两个多月未更新） |
| 验证状态 | **仅 MiTV-ASTP0（mulan）、Android 9、小爱 5.11.6.0** |

**边界声明（官方原文）**：本项目是独立 App 与原生小爱的桥接，**没有修改或重新分发小爱 APK，没有替换小爱内部的云端引擎**；实现使用当前固件的私有接口，**不保证其他电视或版本可用**。

## 已实现的功能

| 功能 | 说明 |
|---|---|
| 连续对话 | 喊一次"小爱同学"后提问，同一会话中直接追问或插话 |
| 智能分流 | 知识问答交给 DeepSeek，原生操作保留小爱处理，减少重复回复 |
| 上下文 | 最近最多 6 轮问答上下文；空闲 2 分钟或重启助手后清空 |
| 历史查看 | App 内查看当前保存的问题和回答，遥控器可上下滚动 |
| 原生全双工 | 收音、打断与静默退出由小爱原生全双工负责，不靠估算播报结束时间重开麦克风 |
| 后台运行 | 前台服务可在电视桌面后台运行，有明确停止按钮，**不默认开机自启** |

## 工作流程（一句话版）

```text
内置麦克风 → 小爱唤醒/全双工识别 → 本地问答历史
  ├─ 原生操作或未知类型 → 小爱继续处理
  └─ 同轮大模型问答标记 → DeepSeek Flash → 小爱原声 TTS → 电视音响
```

分流依赖同一 `dialog_id` 的问答标记：没有该标记的内容继续由小爱处理——这就是"哪些给 DeepSeek、哪些留小爱"的判定机制（详细接口原理在 `docs/architecture.md`）。

## 构建与安装

### 构建（macOS 验证，无 Gradle 依赖）

需要 Android SDK Platform 28、Build Tools 34.0.0、Platform Tools、JDK 8 + JDK 17、Ruby、ripgrep 和 zip。手工打包，无 Gradle/Maven 依赖下载：

```bash
git clone https://github.com/Pandas886/xiaomi-tv-deepseek.git
cd xiaomi-tv-deepseek
export ANDROID_HOME="$HOME/Library/Android/sdk"
export JAVA8_HOME="$(/usr/libexec/java_home -v 1.8)"
export JAVA17_HOME="$(/usr/libexec/java_home -v 17)"
bash voicebridge/test.sh
bash voicebridge/build.sh
```

产物为 `voicebridge/build/VoiceBridge.apk`。首次构建生成**仅供本地调试的签名密钥**（密钥和 APK 均不提交仓库，非正式发布签名）。

### 安装与配置

电视需开启 ADB 调试并授权本机连接；电视上的小爱需已登录且能正常使用：

```bash
adb install -r voicebridge/build/VoiceBridge.apk
mkdir -p "$HOME/.config/xiaomi-tv-deepseek"
cp config.example.json "$HOME/.config/xiaomi-tv-deepseek/deepseek.json"
chmod 600 "$HOME/.config/xiaomi-tv-deepseek/deepseek.json"   # 编辑成自己的 DeepSeek API Key
ruby voicebridge/provision.rb                                 # 从电视账号元数据读取唯一小米账号标识，Key 写入 App 私有目录，不打印
ruby voicebridge/native-duplex.rb enable                      # 启用全双工（会备份原配置）
adb shell am start -n com.tv.voicebridge/.MainActivity --ez start true
```

**重要**：`native-duplex.rb enable` 的设置**作用于原生小爱，停止本 App 不会自动恢复它**——需要恢复时运行 `ruby voicebridge/native-duplex.rb restore`。检测到零个或多个小米账号时 `provision.rb` 会停止（当前无多账号选择功能）。

### 使用与退出

打开 App →「启动助手」→ 喊"小爱同学"提问 → 回答以"**DeepSeek回答**"开头。同一原生会话中可追问、播报时可插话；静默退出后需重新唤醒。停止桥接用 App 或通知中的停止按钮（调试可 `adb shell am force-stop com.tv.voicebridge`）；卸载 `adb uninstall com.tv.voicebridge`（先 restore）。

## 当前边界（官方自述，照实列出）

- 私有 Provider、服务 action 和系统配置**可能随固件变化**，不保证其他电视或版本可用；
- 混合指令尚未全面覆盖（无 `dialog_id` 标记的内容仍由小爱处理）；
- App 在最终问题到达后才取消旧网络请求，**尚未接入语音起始/VAD 回调**（打断靠小爱原生）；
- 上下文只记入已完整生成且成功提交播报的问答，**不代表用户一定听完**；
- **无原始音频保存逻辑**；App 的私有诊断日志包含问题与回答文字，**历史问题及上下文会随请求发送给 DeepSeek**；
- 尚未验证：重启后配置保持、长期运行、各种背景声音/音量/距离场景。

## 适合谁 / 不适合谁

**适合**：手上有 **MiTV-ASTP0（mulan）、Android 9、小爱 5.11.6.0** 且想给电视加 DeepSeek 知识问答的人（唯一验证过的环境）；能接受自构建（macOS SDK 手工打包）与 ADB 流程的开发者；想研究"如何复用原生小爱全双工做第三方问答桥接"的人（docs 有接口原理与验证结论）。

**不适合**：**其他任何小米电视型号的用户**（官方明说尚未验证，私有接口随时可能失效）；没有 ADB 基础或不想自构建的人（无现成 APK 发布，需自己编译签名）；介意"问答历史和上下文发送给 DeepSeek、诊断日志含问答文字"的隐私敏感用户；期待长期维护与社区支持的人（★1、两个月未更新）。

## 项目现状

| 指标 | 值 |
|---|---|
| 仓库 | `Pandas886/xiaomi-tv-deepseek`，Java |
| Star / Fork | 约 1 / 0 |
| 许可证 | MIT（原厂组件不在许可范围） |
| 创建时间 | 2026-10-21，最近推送 2026-10-21 |
| 发布产物 | 无 Release，需自构建（本地调试签名） |

## 结语

这个项目的价值在于**思路**：不魔改小爱、不替换云端引擎，而是作为独立 App 桥接——唤醒、收音、播报全复用原生，只把"知识问答"这一段分流给 DeepSeek Flash。设计上也很克制：不默认自启、有明确停止按钮、Key 不进仓库不打印、全双工改动可 restore。

但请务必看清边界：**它目前是"单一机型验证"的项目**（MiTV-ASTP0 + Android 9 + 小爱 5.11.6.0），无现成安装包、两个月未更新。想试的人先确认自己的电视型号完全匹配，接受自构建与 ADB 流程，并知晓问答内容会发给 DeepSeek。

## 参考资料

- 仓库：<https://github.com/Pandas886/xiaomi-tv-deepseek>
- 实现原理：<https://github.com/Pandas886/xiaomi-tv-deepseek/blob/main/docs/architecture.md>
- 原生全双工说明：<https://github.com/Pandas886/xiaomi-tv-deepseek/blob/main/docs/native-duplex.md>
- 验证结论：<https://github.com/Pandas886/xiaomi-tv-deepseek/blob/main/docs/verification.md>

来源字段：2026-12-22 ｜ GitHub 仓库与 README（raw 实测 200 可达，3,004 字节与快照一致）｜ https://github.com/Pandas886/xiaomi-tv-deepseek ｜ 小米电视 DeepSeek 语音助手介绍：无需 root 的独立桥接 App，复用小爱唤醒/原声播报，知识问答分流 DeepSeek Flash，支持连续对话与插话；MIT｜适合拥有 MiTV-ASTP0（Android 9、小爱 5.11.6.0）且接受自构建的用户；仅单机型验证、两个月未更新，基于公开资料撰写。
