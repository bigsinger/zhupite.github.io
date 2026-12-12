---
layout: post
title: "54 个 Android 逆向工具：一份逐条核过链接的清单"
categories: [tool]
description: "androidre.beacon.host 收录了 54 个 Android 逆向工程工具，分 13 类，标注了 12 件入门必装、31 条可直接抄的命令，并声明无联盟链接。本文只做介绍：它包含什么、怎么用、有哪些局限与合规边界。"
tags:
  - Android 逆向
  - 工具清单
  - Frida
  - jadx
  - 移动安全
---

> **本文定位**：只介绍这份清单的结构与用法，不展开任何逆向技术原理，也不提供绕过防护的操作步骤。

## 一句话结论

这是一个**按"每件事只用最好的一个工具"组织的 Android 逆向工具目录**：54 个工具、13 个类别、12 件入门必装，每个工具都配了平台、价格、开源状态和一条取自项目官方文档的命令。对刚进这个方向的人，它省掉的不是搜索时间，而是"该用哪个"的决策成本。

## 它是什么

| 项目 | 说明 |
|---|---|
| 站点 | `androidre.beacon.host` |
| 作者 | MAX（[@MAXdeg0](https://x.com/MAXdeg0)） |
| 定位 | Android 逆向工程工具精选目录 |
| 链接核对时间 | 2026 年 11 月 27 日 |
| 商业模式 | 声明**无联盟链接**，纯目录 |
| 附加格式 | 提供 `llms.txt`，方便 AI 助手直接读取整份清单 |
| 合规声明 | 明确限定"自己的应用、CTF、练习靶场、有书面授权的项目" |

它不像 Awesome 列表那样铺几百个条目，而是**每个任务只留一个首选**，并给每条标注 `Essential`（必装）、`Free / OSS`（免费开源）、`Free / Paid`、`Paid`。这种取舍对新手更友好，代价是覆盖面窄——某些冷门场景它不给备选。

## 数据核验

我按页面结构与 `llms.txt` 逐项统计，与页面自述一致：

| 指标 | 页面自述 | 实测 |
|---|---|---|
| 工具总数 | 54 | 54 ✔ |
| 类别数 | 13 | 13 ✔ |
| 完全免费 | 48 | 48（40 个 Free·OSS + 8 个 Free）✔ |
| 带命令 | 31 | 31 ✔ |
| 入门必装 | 12 | 12 ✔ |

另外抽查了 10 个外链，全部可正常访问。

## 12 件套：从打开 APK 到看它运行

页面的 "Start with these cartridges" 区块把入口工具做成了卡带式展示，这 12 个是它的推荐起步组合：

| # | 工具 | 类别 | 一句话用途 |
|---|---|---|---|
| 01 | jadx | 反编译 | DEX 转 Java，带 GUI 与交叉引用，第一站 |
| 02 | Apktool | 反编译 | 还原资源与 manifest，输出 smali，可回编译 |
| 03 | Frida | 动态插桩 | 运行时注入脚本，观察与改写行为 |
| 04 | objection | 动态插桩 | Frida 的免写脚本封装，常用操作一条命令 |
| 05 | Magisk | Root | 主流的 systemless root 与模块体系 |
| 06 | MobSF | 静态扫描 | 一站式扫描与报告，自带 Web UI |
| 07 | HTTP Toolkit | 流量 | 一键接管 Android 流量，装证书即用 |
| 08 | reFlutter | 特殊框架 | Flutter 应用的专用工具 |
| 09 | Ghidra | 原生分析 | 免费反编译套件，处理 `.so` 的默认选择 |
| 10 | adb | 设备 | 装包、拉包、日志、shell、端口转发 |
| 11 | UnCrackable | 练习 | OWASP 官方的分级破解靶场 |
| 12 | MASTG | 学习 | 移动应用安全测试指南 |

它的建议使用顺序是：**取包 → 判断用了什么框架 → 静态阅读 → 动态观察 → 抓流量**。这条路径是给"自己的应用"做第一轮自测用的，不是攻击流程。

## 13 个类别速览

| 类别 | 数量 | 代表工具 |
|---|---|---|
| 反编译与反汇编 | 4 | jadx、Apktool、JEB、APKLab |
| Frida 与动态插桩 | 5 | Frida、objection、CodeShare、Medusa、drozer |
| Root、Xposed 与 Hook | 4 | Magisk、KernelSU、LSPosed(Vector)、LSPatch |
| 静态扫描 | 5 | MobSF、apkleaks、APKiD、Androguard、Quark-Engine |
| 流量与证书固定 | 6 | HTTP Toolkit、mitmproxy、Burp、apk-mitm 等 |
| 脱壳与反混淆 | 2 | frida-dexdump、simplify |
| 特殊框架 | 5 | reFlutter、Blutter、hermes-dec、Il2CppDumper、ILSpy |
| 原生 `.so` 分析 | 5 | Ghidra、IDA Free、radare2、jnitrace、unidbg |
| 模拟器与设备 | 5 | adb、Android Studio 模拟器、scrcpy、rootAVD、uber-apk-signer |
| 恶意样本与取证 | 3 | MVT、VirusTotal、Triage |
| 固件与系统镜像 | 2 | payload-dumper-go、unblob |
| 练习靶场 | 4 | OWASP UnCrackable、DIVA、InsecureBankv2、Allsafe |
| 学习资源 | 4 | MASTG、Android App RE 101、HackTricks、Learn Frida |

两类值得单独提一句：

- **特殊框架**这一类是很多人踩坑的地方。Flutter、React Native、Unity、Xamarin 编出来的包，用 jadx 打开基本看不到业务逻辑，得换对应工具——这份清单把这条分支单独列出来了。
- **练习靶场**被放在和工具同等的位置，这是个好设计。逆向是手上功夫，没有可合法拆的靶子，学不动。

## 怎么用这份清单

### 1. 先只装 12 件套里的东西

不要一上来把 54 个全装。`jadx + Apktool + adb + Frida + objection` 这五个就能覆盖大部分日常；再按需补 `MobSF`（要报告）或 `Ghidra`（有 `.so`）。

### 2. 先判断框架，再选工具

打开 APK 先看两件事：有没有 `lib/` 下的 `.so`、`assets/` 里有没有框架特征文件。这一步决定你后面用 jadx 还是 reFlutter / hermes-dec / Il2CppDumper。清单里每个工具都标了"适合什么"，按这个匹配比按名气选靠谱。

### 3. 命令可以直接抄，但要先改参数

31 条命令都取自项目官方文档，多数是 macOS 的 `brew` 写法。Windows / Linux 要换包管理器；示例里的 `app.apk`、`com.example.app` 也都是占位符。

### 4. 注意 `Archived` 标记

清单对停更工具有明确标注，例如 `frida-dexdump` 标了 "Archived but still works"。这类工具能用，但别指望修 bug 或跟进新系统版本，生产流程里要留替代方案。

## 五个值得注意的细节

1. **`Essential` 只给 12 个**，说明作者确实在做取舍，而不是把热门项目都标一遍。
2. **每条命令都标了出处**，且都来自项目自己的文档——这比二手博客里的命令可靠。
3. **价格分四档**：Free·OSS / Free / Free-Paid / Paid / Freemium。商用前要看清楚，尤其 JEB、IDA 这类。
4. **提供 `llms.txt`**，意味着这份清单可直接被 AI 编程助手读取，适合让 Agent 按需检索工具。
5. **无联盟链接**，这一点在同类"工具推荐站"里并不常见。

## 局限

- **单人维护**：更新节奏取决于作者，链接核对时间停在 11 月 27 日。
- **只给首选，不给备选**：遇到不支持的场景（比如某些企业定制壳），它没有 Plan B。
- **命令未经你的环境验证**：能抄不等于能跑，版本差异会导致参数失效。
- **部分工具长期停更**：清单会标注，但不会替你评估风险。
- **覆盖面偏"标准路径"**：企业级加固、定制 ROM、车机与 IoT 分支基本没涉及。

## 合规边界

页面自己写得很清楚，值得原样执行：

> 仅用于自己的应用、CTF、练习靶场，以及获得书面授权的项目。对他人应用打补丁、去掉证书固定或再分发，可能违反其服务条款，也可能违反你所在地的法律。分析恶意样本时，只在无账号关联的虚拟机里进行。

补一句实操建议：**所有动态分析放在独立测试机上，不要用日常手机、不要登录真实账号。**

## 结语

这份清单最大的价值不是"54 个工具"，而是它把一件事讲明白了：**Android 逆向不是一个工具，而是一条流水线**——取包、识别、静态、动态、抓包、原生分析，每一段都有对应的专用工具，选错段落会白费很多时间。

如果你刚入门，按它的 12 件套走一遍，再用 UnCrackable 练手，比收藏一堆仓库管用。

## 参考资料

- 清单主页：<https://androidre.beacon.host/>
- 机器可读版（llms.txt）：<https://androidre.beacon.host/llms.txt>
- 作者：<https://x.com/MAXdeg0>
- OWASP MASTG：<https://mas.owasp.org/MASTG/>
- OWASP UnCrackable 靶场：<https://mas.owasp.org/crackmes/>

来源字段：2026-12-03｜androidre.beacon.host｜https://androidre.beacon.host/ ｜54 个 Android 逆向工具的精简目录，13 类、12 件入门必装、31 条官方命令，链接核对至 2026-11-27，声明无联盟链接｜适合刚进入 Android 逆向/移动安全的工程师作为工具选型入口，也可作为团队工具链基线参考。文中不含任何绕过防护的操作步骤。
