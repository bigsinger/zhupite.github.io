---
layout: post
title: "Aerial：给国产电视的一块干净桌面——仿 Apple TV 的开源 Android TV launcher，无广告无推荐流"
categories: [tool]
description: "Aerial 是仿 tvOS 的开源 Android TV 桌面（MIT，15k Star）：没有广告和推荐流，只有你的 App、壁纸和 Apple 航拍屏保。适合小米、TCL、创维、索尼、海信等国产电视，不用 root 随时还原，支持手机整理图标、控制中心、个性化，老电视可用 Aerial Lite。"
tags:
  - aerial
  - android-tv
  - launcher
  - screensaver
  - tvos
---

## 一句话结论

Aerial 是**给国产电视的一块干净桌面**：参照 Apple TV（tvOS）做的开源 Android TV launcher（MIT，15k Star）——**没有广告、没有推荐流，只有你的 App、壁纸和航拍屏保**。小米、TCL、创维、索尼、海信等国产电视都能装，不用 root、不动系统应用、随时还原；开机自动进入，待机也不怕被清理。

## 它是什么

| 项目 | 说明 |
|---|---|
| 项目 | pengchujin / aerial-tv（官网 aerial.qust.me） |
| 定位 | 仿 tvOS 的开源 Android TV 桌面 |
| 许可证 | MIT（Inter 字体 OFL，图标 Material Symbols Apache 2.0，磁贴图归各自作者） |
| 语言 | Kotlin |
| 热度 | 约 15,190 Star / 1,311 Fork |
| 最新版本 | v2.34（2026-12-21，更新很勤） |
| 适用系统 | Android 5.0+（完整版）；Android 4.0–4.4 用 Aerial Lite（测试版） |
| 创建时间 | 2026-10-20 |

**对比图一目了然**：电视自带桌面是满屏剧集推荐、会员和限免角标；换上 Aerial 之后只剩干净的 App 磁贴和壁纸。

## 功能

| 功能 | 说明 |
|---|---|
| **首页** | 常用一排 App 在底部玻璃底板上，往下是全部 App；小米「应用中心」「米家」这类藏起来的系统 App 也在 |
| **整理** | 长按 OK 键移动、进文件夹、隐藏、卸载、设「开机时打开」（开机/待机醒来直达）；HDMI 磁贴可换成 Apple TV、PlayStation、Switch、Xbox、电脑等图标 |
| **用手机整理** | 扫电视二维码，手机上是和电视一样的图标网格：按住拖动排序、改名、换图标、放文件夹、加 HDMI 信号源 |
| **图标库** | 常用 App 有现成的 16:9 磁贴图，一个 App 可有多张（来源都标注：le5inioo 画的一套、App 自己的 tvOS 版图标、Aerial 自绘系统图标、当贝桌面） |
| **控制中心** | 第一排按上键到右上角：信号源、网络、设置、音量、亮度、个性化 |
| **屏保** | Apple TV 的 114 段航拍影片（电视支持时 4K / 4K 杜比视界），也可换成照片、时钟或手机添加的本地视频 |
| **壁纸** | 必应每日精选、14 张内置壁纸、手机扫码传的照片和视频、或航拍（主屏停 10 秒后磁贴后播放） |
| **个性化** | 每排 4/5/6 个 App、单双排、时钟大小位置、App 名称、焦点样式、按键声音 |

## 安装（不用 root，随时还原）

### 第 1 步：打开电视的 ADB 调试

| 电视 | 怎么打开 |
|---|---|
| 小米 / Redmi | 设置 → 关于 → 连续按产品型号进开发者模式 → 账号与安全 → 开「ADB 调试」+「安装未知来源应用」 |
| TCL / 雷鸟 | 设置 → 关于 → 本机信息 → 遥控器快速按「上下左右」→ 底部「更多」里开 ADB |
| 海信 / Vidda | 声音关杜比全景声 → 专业音响设置里快速交替按确认/菜单 → 工厂菜单把 To Fac 改 M 后重启（**只改一次**，反复改可能 USB 失灵） |
| OPPO | 设置 → 系统 → 关于本机 → 按「上上右右」→ 开发者选项开 USB 调试 |
| 其他 Android TV | 连按「内部版本号」7 次 → 开发者选项开 USB 调试 |

Android 11+ 只有无线调试的电视（如索尼 BRAVIA Android 14）要先 `adb pair` 配对，再 `adb connect`；部分 TCL 固件没配对码入口，要用数据线连一次授权。分品牌完整说明在 `docs/devices/adb-by-brand.md`。

### 第 2 步：装（四种方式）

| 方式 | 做法 |
|---|---|
| **交给 Agent（推荐）** | 把 README 里的安装说明 + 电视 IP 发给能跑命令的 Agent（Claude Code、Codex、豆包电脑版等），它装完会贴 `mCurrentFocus` 输出给你验收 |
| **一行命令**（macOS/Linux） | `curl -fsSL https://aerial.qust.me/install.sh | KEEP_ADB=1 TV=<电视IP> bash` |
| **手动 adb** | 下载 aerial-standard.apk → `adb connect` → `adb install -r` → 授权 → 启动 → 编译加速 |
| **U 盘** | APK 拷 U 盘，电视文件管理器打开安装 |

三个 APK：**aerial-standard**（Android 5.0+，先装这个）、**aerial-guard**（提示"不允许安装桌面类 App"时用）、**aerial-lite**（Android 4.0–4.4 老电视，测试版）。装好按主页键选 Aerial →「始终」；国产电视不弹选择框时从「我的应用」打开 Aerial 按提示设主屏幕。

- **还原**：`curl -fsSL https://aerial.qust.me/install.sh | TV=<电视IP> bash -s restore`（加 `--uninstall` 顺便卸载）；
- **升级**：1.32 起控制中心出现「有新版本」，点进去电视上确认即可，设置全保留；1.31 及以前需重跑安装命令。

## 它怎么接管桌面（一句话）

国产电视大多只认自家桌面、待机还会清第三方 App，所以 Aerial 用一个**无障碍服务**——原桌面一出现就切回来（只看哪个窗口在前台，不读屏幕内容）；被清理后靠通知监听让系统拉起自己。原生 Android TV 不需要这些，直接设成默认桌面就行。

## 支持的机型（部分摘录）

- **✅ 日常可用**：小米/Redmi 多款（含 HyperOS）、TCL MT5879/85Q9L Pro、索尼 A80J/BRAVIA 系列、创维 K3 Pro、海信多款、极米 RS20 Pro Max、康佳、海尔、乐视超4 X55 等；
- **⚠️ 能用有限制**：创维/酷开部分机型开机先出原桌面几秒、华为 Vision 86 部分控制项打不开、海信 VIDAA 主页键可接管但开机先进聚好看等；
- **❌ 暂时接管不了**：雷鸟部分机型固件每分钟清无障碍、长虹部分机型无授权框、创维 7T641 黑屏等；
- **不支持**：LG webOS、三星 Tizen、不带安卓兼容的华为鸿蒙（HarmonyOS 4 带安卓 10 的 Vision 86 可用）、Android 4.0 以前。

「我的电视能用吗」以 **`docs/devices/` 机型笔记 + issue 实机反馈**为准，README 有几百条用户实测记录，很多带 #issue 链接。

## 常见问题要点

- **原来的桌面、会员、小爱、账号和有线电视还在吗**：都在。Aerial 只换桌面，原桌面在 App 列表里；小爱同学、小米账号、有线电视照常；
- **开机广告**：固件播的，**去不掉**；
- TCL 弹「多屏互动」选同意；创维 `adb install` 报 `INSTALL_FAILED_USER_RESTRICTED` 先关 verifier；电脑连不上电视先关代理/VPN 的 TUN 模式。

## 适配与开发

- **交给 Agent 适配**：把「按主页键回到原桌面/信号源口不对」等症状发给能跑命令的 Agent，它自检、能改的当场改、出报告你确认后再提交 GitHub（`aerial.qust.me/adapt.md`）；
- **手机提交**：控制中心 → 个性化 → 扫二维码 → 反馈问题，型号版本自动填、诊断信息自动复制（不含账号/IP/Wi-Fi 名/App 列表）；
- **开发**：JDK 17 + Android SDK 36，`./gradlew assembleStandardRelease assembleGuardRelease`。

## 许可与版权边界

MIT。**航拍影片版权归 Apple，由 Apple 的服务器直接播放**；每日精选图片来自必应；天气数据来自 Open-Meteo。Aerial 是独立开源项目，与 Apple、小米、TCL 等公司无关。

## 适合谁 / 不适合谁

**适合**：受够了国产电视桌面推荐流和广告、想要「干净 Apple TV 感」的人；小米/TCL/创维/索尼/海信等主流国产电视用户（有大量实机反馈背书）；想用手机远程整理电视图标的人；有老电视（Android 4.x）也想换桌面的人（Aerial Lite）。

**不适合**：**不能/不愿开 ADB 的电视**（部分乐视、荣耀智慧屏、老康佳打不开 ADB）；LG webOS、三星 Tizen 用户；追求 100% 接管稳定性的用户（⚠️/❌ 机型要接受开机先闪原桌面、偶尔被清理等限制）；在意"开机广告必须消除"的人（固件级广告去不掉）；想在 4.x 老机上用完整版的人（只能 Lite 测试版）。

## 项目现状

| 指标 | 值 |
|---|---|
| 仓库 | `pengchujin/aerial-tv`，Kotlin |
| Star / Fork | 约 15,190 / 1,311 |
| 最新版本 | v2.34（2026-12-21） |
| 许可证 | MIT |
| 开放 issue | 391（机型适配反馈驱动，迭代极快） |
| 创建时间 | 2026-10-20，当日仍有推送 |

## 结语

Aerial 解决了国产电视最普遍的痛点：**桌面是广告位，不是启动器**。它用仿 tvOS 的干净界面 + Apple 航拍屏保 + 手机远程整理把体验拉回「工具」本质，而且安装路径对小白友好（Agent 装 + 一行命令 + U 盘三种），适配靠几百条用户实测持续迭代。

想装的人按这个顺序走：**先在支持机型表里确认自己的电视（✅/⚠️/❌）→ 打开 ADB → 交给 Agent 或一行命令装 → 验收 `mCurrentFocus` → 不顺手就一行命令还原**。记住两条边界：开机广告是固件播的，去不掉；Aerial 只换桌面，你的会员和小爱都在。

## 参考资料

- 仓库：<https://github.com/pengchujin/aerial-tv>
- 官网：<https://aerial.qust.me/>
- 安装说明（Agent 版）：<https://aerial.qust.me/agent.md>
- 分品牌 ADB 说明：<https://github.com/pengchujin/aerial-tv/blob/main/docs/devices/adb-by-brand.md>
- Releases：<https://github.com/pengchujin/aerial-tv/releases>

来源字段：2026-12-22 ｜ GitHub 仓库、README 与 Release（v2.34，2026-12-21）｜ https://github.com/pengchujin/aerial-tv ｜ Aerial 介绍：仿 tvOS 的开源 Android TV 桌面，无广告无推荐流，小米/TCL/创维/索尼等国产电视免 root 安装，支持手机整理/控制中心/Apple 航拍屏保/个性化，老电视用 Lite 版；MIT ｜ 适合受够电视推荐流与广告的国产电视用户；文中不展开无障碍接管实现原理。
