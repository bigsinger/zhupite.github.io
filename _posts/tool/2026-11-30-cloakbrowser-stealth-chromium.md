---
layout: post
title: "CloakBrowser：把指纹伪装编译进 Chromium 二进制，87 项 C++ 补丁意味着什么"
categories: [tool]
description: "拆解 CloakBrowser 的真实构成：MIT 的 Python/JS 包装层、专有且需要 license key 的 Chromium 二进制、87 项源码级指纹补丁，以及一个被宣传文案隐去的并发限制与合规边界。"
tags:
  - 浏览器指纹
  - CloakBrowser
  - Chromium
  - Playwright
  - 反自动化检测
---

> **⚠️ 定位说明：先说三处与宣传文案不符的地方**
>
> 1. **它不是"完全开源"的项目。** 仓库里能用 MIT 协议复用的是 Python / JavaScript / .NET **包装层**；真正干活的 Chromium 二进制由 CloakHQ 自行构建、以 `BINARY-LICENSE.md` 单独授权，**最新版本需要 license key**（免费 key 需邮箱领取，限 1 个并发会话），且明确禁止再分发与 OEM/SaaS 转售。
> 2. **"87 项补丁"是当前版本的数字，不是固定值。** 它随 Chromium 基线变化：v142 时代是 16 项，v145 是 26–33 项，v146 是 57 项，Chromium 156 这一版才是 87 项。补丁数增长主要来自多平台对齐与一致性修复，不等于"能力翻了五倍"。
> 3. **"兼容 Playwright、Puppeteer"成立，但不是零成本迁移。** API 确实兼容，迁移只需改导入；但首次启动要下载约 200MB 二进制、要处理 key，Docker/CI 里必须显式设置 `CLOAKBROWSER_LICENSE_KEY`，否则起不来。

## 一句话结论

CloakBrowser 值得研究的地方不是"能过检测"，而是**它把指纹伪装的位置从 JavaScript 注入挪到了 C++ 编译期**。这个位置变化决定了它的两个真实优势（不受 Chrome 版本更新影响、没有可被扫描的 JS 补丁特征）和两个真实代价（二进制不可审计、商业授权绑定）。

## 它到底解决什么问题

传统隐身方案分两代：

| 方案 | 做法 | 被识破的位置 |
|---|---|---|
| `playwright-stealth` 一类 | 页面加载后注入 JS，覆写 `navigator.webdriver`、伪造 plugins | 注入痕迹本身、原型链异常、属性描述符不一致 |
| `undetected-chromedriver` 一类 | 打补丁的驱动 + 启动参数，规避 CDP 特征 | 启动参数、行为特征、版本滞后 |
| CloakBrowser | 直接改 Chromium 源码，把值编译进二进制 | 只剩"跨 API 是否自相矛盾"这一层 |

前两代的共同问题是**补丁可被发现**：检测方不需要知道你在伪装什么，只要发现"这里被人动过"就够了。源码级补丁把这个问题变成了"你的 GPU、屏幕、Canvas、Audio 是否互相自洽"——这是另一个难度的对抗。

## 架构与工作流

它不是浏览器，是"包装层 + 自建二进制"：

```text
你的代码
  └─ cloakbrowser（Python / JS / .NET，MIT）
       ├─ 校验并下载二进制（~200MB，Ed25519 签名校验）
       ├─ 注入 stealth 参数、指纹 seed、代理配置
       └─ 启动 Chromium 156（CloakHQ 构建，87 项源码补丁）
            └─ 交给 Playwright / Puppeteer 标准 API 驱动
```

关键点：**返回的是标准 Playwright `Browser` 对象**，所以 `new_page()`、`locator()`、`expect()` 这些都不用改。

## 快速上手

### 安装

```bash
# Python
pip install cloakbrowser

# JS（Playwright 或 Puppeteer 二选一）
npm install cloakbrowser playwright-core
npm install cloakbrowser puppeteer-core

# 可选：从代理出口 IP 自动推断时区/语言
pip install 'cloakbrowser[geoip]'
```

Node 侧要求 `^20.19.0 || >=22.12.0`，`.NET` 另有社区维护客户端。

### 从 Playwright 迁移

官方给出的改法就是替换导入：

```diff
- from playwright.sync_api import sync_playwright
- pw = sync_playwright().start()
- browser = pw.chromium.launch()
+ from cloakbrowser import launch
+ browser = launch()

  page = browser.new_page()
  page.goto("https://example.com")
  # 后面的代码不用动
```

### 三个最常用的开关

```python
from cloakbrowser import launch

# 1) 行为拟人：鼠标走贝塞尔曲线、逐字符输入、滚动有加减速
browser = launch(humanize=True)
# 更慢更谨慎的预设
browser = launch(humanize=True, human_preset="careful")

# 2) 代理 + 从出口 IP 推断时区与语言（会自动注入 WebRTC IP 防泄漏）
browser = launch(proxy="http://user:pass@proxy:8080", geoip=True)

# 3) 固定指纹身份（同一 seed = 同一套设备特征，适合需要"回访用户"一致性的场景）
browser = launch(args=["--fingerprint=12345"])
```

### 持久化身份与多环境

- **持久化 profile**：`launch_persistent_context(user_data_dir=...)` 会把 seed 存进 `<profile>/.cloakbrowser-seed`，下次启动沿用同一身份；删掉这个文件就换新身份。
- **一个容器跑多个身份**：CDP 模式下按 seed 隔离进程，`http://localhost:9222?fingerprint=11111`，每个 seed 独立 Canvas 噪声与硬件参数。
- **Docker**：镜像 `cloakhq/cloakbrowser`，CI 里必须给 `CLOAKBROWSER_LICENSE_KEY`；无头环境跑激进站点还需要 Xvfb。

## 能力清单与被隐去的成本

官方 README 的能力表（**厂商自测，非独立复现**）：

| 检测项 | 官方标称结果 |
|---|---|
| reCAPTCHA v3 分数 | 0.9（人类水平，Pro/当前构建） |
| Cloudflare Turnstile | 通过（非交互式自动、管理式单击） |
| FingerprintJS | 通过 |
| BrowserScan | NORMAL 4/4 |
| `navigator.webdriver` | `false` |
| `window.chrome` | `object` |
| UA | `Chrome/156.0.0.0`，无 Headless 泄漏 |
| TLS 指纹（ja3n/ja4/akamai） | 与 Chrome 一致 |
| 检测站点总数 | 50+ |

这些数字要带着三个前提读：**Pro/当前构建、最近测试时间 2026 年 11 月、检测方规则每周在变。**

成本与门槛：

| 项目 | 实际情况 |
|---|---|
| 包装层 | MIT，永久免费 |
| 二进制 | 最新版需 key；免费 key 需邮箱，**1 个并发会话** |
| 并发扩容 | Pro 分 5 / 20 / 200 / 2000+ 档，按官网定价 |
| 磁盘 | 首次下载约 200MB，缓存在 `~/.cloakbrowser` |
| 免 key 的旧版 | `pip install "cloakbrowser<0.7"` 可跑 v146 旧构建，但不再更新，检测规则一变就失效 |
| macOS | 二进制为 ad-hoc 签名，首次需右键打开绕过 Gatekeeper |

**"免费开源"这句话对包装层成立，对二进制不成立。** 如果只是做实验，免费 key 的 1 并发够用；一旦要跑并发采集或 CI 矩阵，就必须按并发数付费。

## 适用与不适用

### 适合

- **自有站点的反爬/风控回归测试**：用它在受控环境里验证自己的检测规则能不能识别高级伪装，这是最正当也最有价值的用法。
- **浏览器指纹研究**：研究 Canvas/WebGL/Audio/字体等信号的稳定性和跨 API 一致性。
- **授权范围内的自动化**：客户明确授权、合同允许的数据采集与监控。
- **Agent 的稳定性问题排查**：区分"业务逻辑错"还是"被风控拦"，减少无谓调试。

### 不适合

- **任何未授权的目标**。绕过他人站点的访问控制、验证码与风控，通常直接违反服务条款，在多地也可能触及计算机犯罪与不正当竞争相关法律。
- **撞库、批量注册、刷单、抢购、虚假流量**。这些是明确的黑产用途，官方 FAQ 也写明禁止。
- **需要可审计供应链的场景**。二进制是闭源构建，你能验证"来源真实"（Ed25519 + GPG + Sigstore attestation），但无法验证"内部逻辑无害"。
- **对延迟极敏感的高频任务**。行为拟人会人为放慢操作节奏。

## 合规与防守视角

写这篇不是为了教怎么过检测，而是两件事都需要被看见。

**使用侧的底线**：

1. 只对**自有或已获书面授权**的站点使用。
2. 遵守 `robots.txt`、服务条款与数据合规要求；采集个人信息要评估《个人信息保护法》与《数据安全法》下的合法性基础。
3. 不用于身份伪造、欺诈、绕过付费墙或访问控制。
4. 记录用途与范围，便于事后说明。

**防守侧的启示**（这部分对做风控的读者更有用）：

- **单点指纹已经不够了**。当 `navigator.webdriver`、`window.chrome`、TLS 指纹都能被做到与真 Chrome 一致，继续堆这些单点特征只会持续误判。
- **要找的是"不自洽"而不是"异常值"**：跨 API 一致性（GPU 与渲染能力、屏幕与窗口、时区与 IP、字体与平台）、跨会话一致性、行为时序分布。
- **提高成本比追求绝对识别更现实**：限速、要求登录态、服务端风险评分、关键动作二次验证，都比"识别无头浏览器"稳。
- **把对抗当成长期运营**：这类工具的作者自己在 FAQ 里也承认"检测方最终可能会追上"，军备竞赛没有终局。

## 项目核验

| 项目 | 值（2026-11-30 核验） |
|---|---|
| 仓库 | `CloakHQ/CloakBrowser` |
| Star / Fork | 34,676 / 2,943 |
| 创建时间 | 2026-02-22 |
| 最近推送 | 2026-11-29 |
| 包装层许可证 | MIT（`pyproject.toml` 与 `LICENSE` 一致） |
| 二进制许可证 | 专有，`BINARY-LICENSE.md` v1.3，最新主版本需订阅 |
| PyPI | `cloakbrowser` 0.7.3，Python ≥ 3.9，85 个发布版本 |
| npm | `cloakbrowser` 0.7.3，MIT，Node `^20.19.0 || >=22.12.0` |
| 当前二进制 | Chromium 156.0.8078.47.8（Linux）/ 47.7（Windows）/ 47.1（macOS），87 项补丁 |

补丁数量的演进轨迹也能说明问题：v142 16 项 → v145 26 项 → v146 57 项 → v156 87 项。**这个数字不是营销指标，是"跟着 Chromium 升级不断重新移植"的工作量证明。**

同类项目的活跃度对比（同期核验）：

| 项目 | 许可证 | 最近推送 | 状态判断 |
|---|---|---|---|
| AtuboDad/playwright_stealth | MIT | 2024-07-29 | 基本停更 |
| berstend/puppeteer-extra | MIT | 2024-07-18 | 基本停更 |
| ultrafunkamsterdam/undetected-chromedriver | GPL-3.0 | 2025-07-05 | 低频维护 |
| CloakHQ/CloakBrowser | MIT（包装层） | 2026-11-29 | 高频迭代 |

这也解释了它为什么必然走向商业授权：**跟着 Chromium 每 6 周一个大版本重打 87 个补丁，是持续的人力投入，不是一次性开源贡献。**

## 结语

CloakBrowser 的价值不在"能不能过某个检测"，而在它示范了一条工程路径：**当上层补丁的特征无法消除时，把伪装下沉到编译期。** 这条路径有效，但也把成本结构从"写个脚本"变成了"订阅 + 持续跟版本"。

对大多数团队，我的建议是：**先用它验证自己的风控能不能被绕过，再用它加固检测逻辑。** 把它当红队工具，比把它当采集工具更安全，也更有长期价值。

## 参考资料

- 项目仓库：<https://github.com/CloakHQ/CloakBrowser>
- 官方网站：<https://cloakbrowser.dev/>
- 二进制许可：<https://github.com/CloakHQ/CloakBrowser/blob/main/BINARY-LICENSE.md>
- README（安装、API、平台支持）：<https://github.com/CloakHQ/CloakBrowser/blob/main/README.md>
- CHANGELOG（补丁数与版本演进）：<https://github.com/CloakHQ/CloakBrowser/blob/main/CHANGELOG.md>
- PyPI：<https://pypi.org/project/cloakbrowser/>
- npm：<https://www.npmjs.com/package/cloakbrowser>
- 同类项目：<https://github.com/AtuboDad/playwright_stealth>、<https://github.com/berstend/puppeteer-extra>、<https://github.com/ultrafunkamsterdam/undetected-chromedriver>

来源字段：2026-11-30｜GitHub（CloakHQ/CloakBrowser）与项目 README/CHANGELOG/BINARY-LICENSE｜https://github.com/CloakHQ/CloakBrowser ｜拆解其"MIT 包装层 + 专有 Chromium 二进制"的真实构成、87 项源码级补丁的演进与代价、以及合规使用边界｜适合浏览器自动化、Agent 基础设施建设与风控/反爬研究方向的读者，可作为技术评估与合规判断的参考。
