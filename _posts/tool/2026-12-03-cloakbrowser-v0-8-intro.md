---
layout: post
title: "CloakBrowser 入门：108 项补丁的隐身 Chromium，v0.8.0 现状与上手"
categories: [tool]
description: "CloakBrowser 是一个可替换 Playwright/Puppeteer 的隐身 Chromium 发行版，当前 v0.8.0 基于 Chromium 158、含 108 项源码级补丁。本文只做介绍：它是什么、能做什么、免费与 Pro 的差别、怎么开始用，以及不适合谁。"
tags:
  - CloakBrowser
  - Playwright
  - 浏览器自动化
  - 反检测浏览器
  - 工具介绍
---

> **本文定位**：只介绍，不拆原理。关于补丁机制、检测对抗的技术分析，见本站 11-30 的《CloakBrowser：把指纹伪装编译进 Chromium 二进制》。那篇写于 v0.7.3（87 项补丁 / Chromium 156）时代，版本数字已过期，机制部分仍可参考；**版本与价格信息以本文为准**。

## 一句话结论

CloakBrowser 是一个**可以顶替 Playwright / Puppeteer 的隐身 Chromium 发行版**：API 不用改，导入换一下，跑起来的就是一个自带指纹与环境伪装的定制浏览器。它由 MIT 协议的包装层 + 专有的浏览器二进制组成，最新版需要 license key，免费档限 1 个并发。

## 它是什么

| 项目 | 说明 |
|---|---|
| 定位 | 面向自动化与采集场景的 stealth Chromium 发行版 |
| 使用方式 | `from cloakbrowser import launch`，返回标准 Playwright `Browser` 对象 |
| 语言支持 | Python、JavaScript/Node.js（Playwright 与 Puppeteer）、.NET（社区客户端） |
| 当前版本 | v0.8.0，基于 Chromium 158.0.8127.36.1 |
| 补丁规模 | 108 项源码级补丁（随版本变化，v0.7.3 时为 87 项） |
| 平台 | Windows x64、macOS（Apple Silicon / Intel）、Linux x64 与 ARM64 |
| 包装层许可 | MIT（可自由使用、修改、商用） |
| 二进制许可 | 专有，见 `BINARY-LICENSE.md`；最新版需 key，免费档 1 并发 |

一句容易误解的地方先说清：**"开源"指的是包装层和集成代码，不是那个浏览器二进制。** 二进制能验证来源（Ed25519 签名、GPG、Sigstore attestation），但不可审计，也不能再分发。

## 它提供什么能力

以下为项目自述能力，属厂商声明，未做独立复现：

| 类别 | 内容 |
|---|---|
| 指纹相关 | Canvas、WebGL、Audio、字体、GPU、屏幕参数、WebRTC |
| 自动化痕迹 | `navigator.webdriver`、`window.chrome`、UA 字符串、CDP 输入行为特征 |
| 网络层 | 代理支持（HTTP / SOCKS5）、按时区与语言自动匹配出口 IP（需 `[geoip]` 扩展）、WebRTC IP 防泄漏 |
| 行为层 | `humanize=True`：鼠标贝塞尔轨迹、逐字符输入、滚动加减速，可选 `careful` 预设 |
| 多身份 | 固定 seed 复用同一设备身份；CDP 模式下按 seed 隔离进程，可一容器多身份 |
| 集成 | 与 browser-use、Crawl4AI、Scrapling、Selenium、Stagehand 等框架对接（官方给示例） |
| 自测 | 项目自述通过 50+ 检测站点测试（含 Turnstile、FingerprintJS、BrowserScan 等） |

官方给的两条使用建议值得提前知道：**无头模式仍可能被识别**，激进站点建议 `headless=False`；Linux 无头环境建议配 Xvfb。

## 免费与 Pro 的差别

| | 免费 | Pro |
|---|---|---|
| 价格 | 邮箱领 key，0 元 | 按官方定价 |
| 并发会话 | **1** | 5 / 20 / 200 / 2000+ |
| 二进制版本 | 与 Pro 相同的构建 | 相同，且优先拿到新补丁 |
| 支持 | 社区 | 含人工支持 |
| 旧版可用性 | 可装 `cloakbrowser<0.7` 跑旧构建 | 可 pin 指定版本回滚 |

实际操作中，**免费档适合验证与开发，跑批或 CI 矩阵必须上 Pro**。这是选择它之前最该算的一笔账。

## 怎么开始用

### 安装

```bash
# Python
pip install cloakbrowser

# JavaScript
npm install cloakbrowser playwright-core
# 或
npm install cloakbrowser puppeteer-core

# 可选：代理出口 IP 自动匹配时区/语言
pip install 'cloakbrowser[geoip]'
```

Node 侧要求 `^20.19.0 || >=22.12.0`。

### 从 Playwright 迁移

只改导入，其余不动：

```diff
- from playwright.sync_api import sync_playwright
- pw = sync_playwright().start()
- browser = pw.chromium.launch()
+ from cloakbrowser import launch
+ browser = launch()

  page = browser.new_page()
  page.goto("https://example.com")
```

### 常用开关

```python
from cloakbrowser import launch

browser = launch()                          # 默认隐身配置
browser = launch(headless=False)            # 有头模式，激进站点更稳
browser = launch(humanize=True)             # 拟人化鼠标/键盘/滚动
browser = launch(proxy="socks5://user:pass@host:1080")
browser = launch(proxy="http://host:8080", geoip=True)   # 按出口 IP 匹配时区语言
browser = launch(args=["--fingerprint=12345"])           # 固定身份
```

### key 怎么给

首次在终端启动会提示领取免费 key；CI / Docker 里没有终端，必须显式设置：

```bash
export CLOAKBROWSER_LICENSE_KEY=cb_xxxxxxxx
# 或先登录保存
cloakbrowser login
```

### 常见环境变量

| 变量 | 作用 |
|---|---|
| `CLOAKBROWSER_LICENSE_KEY` | 授权 key，CI 场景必需 |
| `CLOAKBROWSER_BINARY_PATH` | 跳过下载，用本地 Chromium |
| `CLOAKBROWSER_CACHE_DIR` | 二进制缓存目录，默认 `~/.cloakbrowser` |
| `CLOAKBROWSER_AUTO_UPDATE` | 关掉自动更新（`false`） |
| `CLOAKBROWSER_VERSION` | 固定到指定版本（Pro key） |
| `CLOAKBROWSER_RELEASE_CHANNEL` | `stable` 或 `preview` |

## 适合谁

- **要把自动化脚本跑在防护较强的站点上**，又不想重写 Playwright 代码的团队。
- **做浏览器自动化 / Agent 基础设施**，需要稳定、可复现的浏览器身份。
- **自有站点的风控回归测试**：用它验证自己的检测规则能否识别高级伪装——这是最正当也最有价值的用法。
- **指纹与环境一致性的研究**：需要固定 seed、可复现的多身份环境。

## 不适合谁

- **未获授权的目标**。绕过他人站点的访问控制、验证码与风控，通常违反服务条款，也可能触及法律红线。
- **撞库、批量注册、刷单、抢购、虚假流量**：明确禁止的用途。
- **强合规、需可审计供应链的场景**：二进制闭源，只能验证来源，不能审计内部逻辑。
- **极低延迟任务**：`humanize` 会主动放慢操作节奏。
- **零预算又要跑并发**：免费档只有 1 个并发会话。

## 合规提醒（三句话）

1. 只对**自有或已书面授权**的站点使用，遵守 `robots.txt` 与服务条款。
2. 采集涉及个人信息时，先评估《个人信息保护法》《数据安全法》下的合法性基础。
3. 不要把"能过检测"当成"可以越界"——工具能力不等于使用许可。

## 项目现状（核对时）

| 项目 | 值 |
|---|---|
| 仓库 | `CloakHQ/CloakBrowser` |
| Star / Fork | 约 35,800 / 3,070 |
| 开放 issue | 182 |
| 最新版本 | v0.8.0（Chromium 158.0.8127.36.1） |
| PyPI / npm | 均为 0.8.0 |
| 迭代节奏 | 很密，Chromium 大版本跟进通常在数周内 |

这个迭代速度是它的优点也是成本：**版本跟得紧意味着补丁新，也意味着你要持续处理升级与回归。**

## 结语

如果你的需求是"在现有 Playwright 代码上换一个更不容易被拦的浏览器"，CloakBrowser 是目前上手成本最低的选项之一：改一行导入，配置几个开关就能跑。

但在按下安装之前，先把两件事想清楚：**并发数对应的费用**，以及**你要访问的站点是否允许**。这两条决定了它是生产力工具还是风险来源。

## 参考资料

- 仓库：<https://github.com/CloakHQ/CloakBrowser>
- 官网：<https://cloakbrowser.dev/>
- README（安装与 API）：<https://github.com/CloakHQ/CloakBrowser/blob/main/README.md>
- 二进制许可：<https://github.com/CloakHQ/CloakBrowser/blob/main/BINARY-LICENSE.md>
- 免费 key：<https://cloakbrowser.dev/free>
- PyPI：<https://pypi.org/project/cloakbrowser/>
- npm：<https://www.npmjs.com/package/cloakbrowser>
- 延伸阅读（机制拆解，写于 v0.7.3）：<https://zhupite.com/tool/cloakbrowser-stealth-chromium.html>

来源字段：2026-12-03｜GitHub 仓库与项目 README｜https://github.com/CloakHQ/CloakBrowser ｜CloakBrowser v0.8.0 入门介绍：隐身 Chromium、108 项补丁、可顶替 Playwright/Puppeteer，含免费与 Pro 差别、上手步骤与适用边界｜适合需要浏览器自动化身份稳定性的开发者与团队，可作为选型与首次上手的快速参考。
