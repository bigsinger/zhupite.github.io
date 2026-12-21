---
layout: post
title: "KCC：把漫画转成 Kindle/Kobo 专用格式的老牌神器，v13.0.4 怎么用"
categories: [tool]
description: "Kindle Comic Converter（KCC）是 2012 年至今持续维护的漫画转换工具：把 JPG/PNG/CBZ/EPUB/PDF 转成 Kindle、Kobo、ReMarkable 优化的 MOBI/KEPUB/PDF，全屏无白边、修黑位、修 Kaleido 3 彩虹纹。ISC 许可，三平台。"
tags:
  - KCC
  - Kindle
  - 漫画转换
  - Kobo
  - 工具介绍
---

> **⚠️ 版权提醒**：KCC 只是格式转换工具，**请只转换你合法拥有的文件**（比如自己购买的 DRM-free 漫画、已授权的扫描件）。不要把盗版漫画导入电子书，也不要二次分发转换产物。

## 一句话结论

KCC（Kindle Comic Converter）是一个从 2012 年维护至今的漫画/杂志转换工具：把图片文件夹、CBZ/EPUB 压缩包或 PDF **按你的电子书屏幕原生分辨率重新优化**，输出 MOBI/AZW3、EPUB、KEPUB、CBZ 或 PDF，全屏无白边。Kobo、Kindle、ReMarkable 等墨水屏设备都支持，Windows/macOS/Linux 三平台可用。

## 它是什么

| 项目 | 说明 |
|---|---|
| 项目 | ciromattia / kcc（Kindle Comic Converter） |
| 定位 | 为 E-ink 电子书优化的漫画/杂志转换器 |
| 许可证 | **ISC**（宽松许可，可商用） |
| 版本史 | 2012 年至今持续开发，当前 **v13.0.4**（2026-11-22） |
| 代码签名 | Windows 与 macOS 均已签名（Windows 由 SignPath 免费提供） |
| 平台 | Windows（含 ARM64、Win7 兼容版）、macOS（Apple Silicon/Intel）、Linux（AppImage） |
| 输入 | 图片文件夹（JPG/PNG）、CBZ、EPUB、PDF |
| 输出 | MOBI/AZW3、EPUB、KEPUB、CBZ、PDF、图片文件夹 |
| 热度 | 约 6,226 Star / 380 Fork |

**核心目标一句话**：在尽可能小的文件体积下保留最高图像质量。官方示例：把 600 MB 的 Humble Bundle 漫画卷压到 100 MB——靠的是把图缩到目标设备的原生分辨率，顺便改善老旧电子书的翻页速度和续航。

## 它解决什么（五个招牌能力）

| 能力 | 说明 |
|---|---|
| 按设备缩放到原生分辨率 | 匹配 Kindle/Kobo 具体机型，体积大幅下降，翻页更快 |
| 真正的全屏无白边 | 不像其他软件那样加边距，页面从上到下铺满 |
| 修灰黑 | 修复许多商店版漫画发灰/发淡的黑色，还原纯黑 |
| 修 Kaleido 3 彩虹纹 | 彩色墨水屏（如 Kindle Colorsoft、Kobo Libra Colour）的网状纹理，用 2D 傅里叶变换处理，不模糊画面 |
| 双页跨页检测 | 半自动识别被拆开的跨页图，可旋转合并看，也可先看单页再看合并 |

## 怎么开始用

1. **下载**：GitHub Releases 的 Assets 里取你要的包：
   - Windows → `KCC_13.0.4.exe`（87.7 MB）或 ARM64 版；
   - macOS → `kcc_macos_arm_13.0.4.dmg`（Apple Silicon）或 `kcc_macos_i386_13.0.4.dmg`（Intel）；
   - Linux → `kcc_linux-13.0.4-x86_64.AppImage`；
   - 命令行爱好者 → `tool_cli_c2e` / `tool_cli_c2p` 两个 CLI 工具。
2. **拖入文件**：把漫画文件夹、CBZ/EPUB 或 PDF 直接拖进 KCC 窗口。
3. **选输出**：选目标设备（Kindle 具体机型 / Kobo / 通用），勾选需要的选项（每个选项悬停有说明），点转换。
4. **传设备**：把输出文件用 USB 拷到设备 `documents` 目录，重启/刷新后漫画会和普通书一起出现在书架里。

**注意事项**：

- **不要用 Calibre 改 KCC 输出**：Calibre 对固定版式 EPUB/MOBI 支持不好，动一下元数据都可能破坏排版和页码；官方建议直接 USB 拷入。
- **Kindle Scribe 2025 的 MOBI 支持有限**：可能白页，改用 PDF 输出。
- **Kindle Colorsoft 可能白页**：官方建议换 JPG 或买 Kobo Colour；翻页太快时更容易出现。
- macOS 配 2022+ Kindle 可能需要 Amazon USB File Manager 或 OpenMTP。

## 可选：越狱装 KOReader（不必须）

不越狱也能看：KCC 转出的 MOBI 原生阅读器直接能打开。越狱装 KOReader 后额外获得：

1. 支持更适合漫画的 4-bit PNG/WEBP——**同样画质下体积再减一半**（墨水屏本身只有 4-bit，视觉无损）；
2. 不依赖 kindlegen，直接转 CBZ，**转换速度快约一倍**；
3. 可在 KCC 里抖动（部分勾选 JPG/PNG 框），提高翻页速度与续航。

## 从源码跑

```bash
# Windows
python -m venv venv
venv\Scripts\activate
pip install --upgrade pip
pip install -r requirements.txt
python kcc.py

# macOS / Linux
python3 -m venv venv
source venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
python kcc.py
```

想打包成可分发版本：`python setup.py build_binary`。

## 许可与归属

- 主程序 **ISC License**（Copyright 2012-2025 四位作者），宽松、可商用；
- 内置部分组件有独立许可：`DualMetaFix`（GPL-3）、Mangle 的 image.py（及其 fork）、图标（CC BY-NC-SA 3.0）；
- 官方不保证与 Amazon 的 Kindle Comic Creator 有任何关系，也非 Amazon 背书。

## 隐私

KCC 只在**启动时**联网做版本检查和公告检查，转换过程不联网。

## 适合谁 / 不适合谁

**适合**：Kindle/Kobo/ReMarkable 用户买了漫画想按设备优化；对"商店版灰黑、白边、彩虹纹"不满的重度漫画读者；想给老旧墨水屏减负的人。

**不适合**：没有合法漫画文件的人（版权红线）；只用 Calibre 管理图书、不愿改变习惯的人（两者配合会出问题）；需要复杂元数据管理或书籍内嵌章节结构的用户（KCC 专注漫画版式）。

## 项目现状

| 指标 | 值 |
|---|---|
| 仓库 | `ciromattia/kcc`，Python |
| Star / Fork | 约 6,226 / 380 |
| 最新版本 | v13.0.4（2026-11-22） |
| 项目年龄 | 2012-11-30 创建，**14 年持续维护** |
| 许可证 | ISC |
| 最近更新 | 2026-12-21 仍有推送 |

## 结语

KCC 属于那种"老而弥坚"的工具：14 年里解决的问题没变（把漫画在墨水屏上看清楚），但解法一直在更新——从 Kindle Paperwhite 时代一路做到 Kaleido 3 彩虹纹修复。对新用户，它最大的价值是**按设备优化的压缩**：同样的漫画，体积能小好几倍，翻页还更快。

上手就三步：下载 → 拖文件 → 选设备点转换。记得只转换你合法拥有的文件。

## 参考资料

- 仓库：<https://github.com/ciromattia/kcc>
- Releases：<https://github.com/ciromattia/kcc/releases>
- Wiki（安装与已知问题）：<https://github.com/ciromattia/kcc/wiki>
- 许可证：<https://github.com/ciromattia/kcc/blob/master/LICENSE.txt>

来源字段：2026-12-21｜GitHub 仓库、README 与 Release（v13.0.4，2026-11-22）｜https://github.com/ciromattia/kcc ｜KCC v13.0.4 介绍：Kindle/Kobo 漫画转换神器，按设备优化压缩、全屏无白边、修灰黑与 Kaleido 3 彩虹纹；ISC 许可三平台｜适合 Kindle/Kobo 漫画读者的格式转换与设备优化参考；本文不含盗版资源获取方式。
