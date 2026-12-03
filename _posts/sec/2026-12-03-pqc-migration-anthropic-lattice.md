---
layout: post
title: "AI 找到格密码的理论弱点之后：八巨头联署 PQC 迁移，企业现在该做什么"
categories: [sec]
description: "Anthropic 用未发布的 Claude 发现针对模格问题的理论量子算法，CIRG 评估其成本「银河级」、对现行 ML-KEM 与 ML-DSA 无实际影响；但 NSA、CISA 与八家科技公司仍同声要求加速后量子迁移。本文拆解事件、官方口径差异与可执行的企业迁移清单。"
tags:
  - 后量子密码
  - PQC
  - ML-KEM
  - ML-DSA
  - 密码敏捷性
---

> **事件说明**：本文基于 TechWeb 2026-12-03 报道《亚马逊、Anthropic、苹果、谷歌、微软、OpenAI 等八家发表联合声明》，并对文中引用的原始文件（Anthropic 联合声明、CIRG 评估、NSA 新闻稿、CISA 联合声明、Anthropic 论文仓库）逐条核验。**核心结论先行：这不是"加密被攻破了"的消息，而是一次"长期信心被下调"的披露，叠加了监管层对迁移进度的一次强推。**

## 一句话结论

AI 找到的是一个**只在大参数下才成立、且需要大规模量子计算机**的渐近加速算法，对今天部署的 ML-KEM / ML-DSA 参数集没有实际威胁；但各国政府和企业把它当成了"不能再等"的信号——因为真正的风险从来不是"哪天能破解"，而是**今天被截获的数据，未来被解密**。

## 时间线：五天里发生了什么

| 时间（当地） | 事件 | 关键措辞 |
|---|---|---|
| 11 月 16 日 | Anthropic 向部分外部密码学家与美国政府提交草稿 | 负责任披露，先给评审方 |
| 11 月 30 日 | Anthropic 公开 4 篇论文 + Lean 4 形式化证明；CIRG 同步发布初步评估 | "对当今安全系统没有实际后果" |
| 12 月 2 日 | NSA 单独发布新闻稿 | "立即加速"向 PQC 迁移，称构成"重大威胁" |
| 12 月 2 日 | CISA 发布联合声明（与 ONCD 等协调） | "尚未构成即时且广泛的威胁" |
| 12 月 2 日 | 亚马逊、Anthropic、苹果、Cloudflare、谷歌、微软、OpenAI、甲骨文八家联署 | "强烈支持"并"尽快加速迁移" |
| 12 月 3 日 | 路透、TechWeb 等媒体集中报道 | 行业事件化 |

同一天出现两种口径，不是矛盾，而是**分工**：NSA 管国家安全系统（NSS），必须按最坏情况推；CISA 面向关键基础设施与公众，要避免恐慌。**两者都指向同一个动作：迁移要加速。**

## 研究本身：声称了什么，没声称什么

### 四篇论文

Anthropic 把结果放在 `anthropics/formal-math` 仓库的 `lattices` 目录，除论文 PDF 外还附了 Lean 4 形式化（132 条主定理 + 190 条细化的定理被 Comparator 与独立内核 `nanoda` 校验）：

| 编号 | 标题 | 方向 |
|---|---|---|
| 1 | Galactic quasi-polynomial quantum algorithms for integral and module lattices | 量子算法，针对整格与模格 |
| 2 | Approximate search SVP reduces to SIS and SIVP and, quantumly, to LWE and GapSVP | 归约关系 |
| 3 | A converse of the dual attack, and a quantum equivalence of SIVP and LWE at small noise rates | 对偶攻击的逆命题 |
| 4 | Public-key encryption from GapSVP within Õ(n), classically | 经典归约下的 PKE 构造 |

仓库 README 自己写得很克制：**"结果是渐近的，算法对 ML-KEM 与 ML-DSA 的参数集并不实用。"**

### 关键限制（决定它是不是"破解"）

| 维度 | 实际情况 |
|---|---|
| 攻击对象 | 模格（module lattice）上的部分 Module-LWE / Ring-LWE 问题，是 ML-KEM 密钥封装与 ML-DSA 签名所依赖的数学基础 |
| 攻击类型 | **量子**算法，需要大规模容错量子计算机；经典攻击无任何改进 |
| 时间复杂度 | 准多项式（quasi-polynomial），比已知方法在渐近意义上更快 |
| 生效条件 | 加速只在**环的度数 n 增大**时出现 |
| 现行标准 | ML-KEM / ML-DSA 保持 `n = 256` 不变，靠**提高秩 k** 提升安全等级——正好绕开了这个加速 |
| 实际代价 | CIRG：即使 2^1000 次量子操作，也远低于攻克最小参数集（ML-KEM-512、ML-DSA-44）所需成本，规模被形容为"**galactic（银河级）**" |
| 未覆盖 | ML-DSA 的 Module-SIS 部分未处理；非结构化格（unstructured lattice）的量子攻击也没有改进 |

CIRG（Cryptography Incident Review Group，21 位来自 Stanford、MIT、EPFL、IBM Research 等机构的密码学家，以个人身份参与）的判断可以压成三句：

1. 现行标准**没有**变得更不安全；
2. 变的是"如果按 n 扩展，安全性的增长速度比原先以为的慢"；
3. 但这**降低了对结构化格的长期信心**，值得继续评估。

而 Anthropic 另外三篇论文的结论方向相反：**提高了对非结构化格的信心**。这是一次"net 中性偏负面的长期信号"，不是"PQC 崩了"。

## 为什么监管层反应这么大

### 1. 先收集、后解密（HNDL）

迁移的紧迫性不取决于量子计算机哪年落地，而取决于数据的保密期限：

```text
今天被截获的密文  →  存储 N 年  →  量子计算机成熟  →  解密
```

对需要保密 10 年以上的数据（政府文件、金融记录、医疗数据、身份信息、源代码），**今天就在风险窗口内**。等能力出现再迁，等于把历史流量全部交出去。

### 2. 固件签名与硬件根信任不可后补

NSA 新闻稿特意点出这一条：固件签名和硬件信任根在设备生命周期内**很难甚至无法更新**。采购时没要求抗量子，后面只能换硬件。这是"现在就要动"的最硬理由——它不是软件升级，是采购决策。

### 3. 结构化格的长期信心被下调

Anthropic 自己说得很直白：结果"降低了我们对结构化格的长期信心"，是一个"结构化格未来可能被发现更多弱点"的有限信号。对一个要规划 10–20 年生命周期的系统，这种信号足以改变路线选择——这正是 CIRG 建议"选最高安全等级 + 混合方案"的原因。

## 官方口径对照：谁说了什么

| 发布方 | 定性 | 要求的动作 |
|---|---|---|
| Anthropic | 对现状无实际影响，但长期信心下降 | 继续迁移；用混合方案；保持敏捷可替换 |
| CIRG（21 位密码学家） | 攻击成本"银河级"，现行参数安全 | 继续迁移；选最高安全等级；混合不同数学基础；推动多样化标准 |
| NSA | "重大威胁"，措辞最强 | NSS 立即加速；落实 CNSA 2.0；盘点依赖；采购写进合同 |
| CISA / ONCD | "非即时、非广泛" | 加速升级数字基础设施；全政府协同 |
| 八家科技公司 | "强烈支持" | 帮助组织与政府落实迁移 |

八家公司的联合声明全文只有一段话，没有任何可核查的阶段目标——这是它最值得批评的地方。**它表达的是立场，不是承诺。**

## 企业迁移清单：从盘点开始，而不是从算法开始

### 阶段一：0–3 个月，先知道自己有什么

- **建密码资产清单（CBOM）**：哪些系统用了 RSA / ECC / ECDH / EdDSA / DH / DSA。
- **覆盖容易漏的地方**：
  - TLS 证书与私钥、mTLS、客户端证书
  - SSH 主机密钥与用户密钥
  - 代码签名、容器镜像签名、软件更新包
  - **固件签名与硬件信任根**（最不可后补）
  - HSM、KMS、数据库透明加密、备份加密
  - VPN / IPSec / 邮件加密（S/MIME、PGP）
  - JWT / JOSE 的签名与加密算法
  - 智能卡、门禁、工业设备等长生命周期资产
- **标注数据寿命**：每类数据需要保密多少年。这条决定优先级，比"哪个系统重要"更准。

### 阶段二：3–12 个月，做可逆的技术准备

| 层面 | 动作 |
|---|---|
| 传输层 | 支持**混合密钥交换**（经典 ECDH + ML-KEM），优先在客户端与服务端同时开启，保证降级兼容 |
| 身份与签名 | 评估 ML-DSA / SLH-DSA 支持情况；证书链改造是长周期项，先做试点 CA |
| 固件与更新 | 评估 LMS / XMSS 等哈希签名；新采购设备要求支持抗量子固件签名 |
| 库与依赖 | 盘点 OpenSSL / BoringSSL / JSSE / Go crypto 等底座版本与 PQC 支持情况 |
| 敏捷性 | 把算法、密钥长度、证书策略做成**可配置项**，而不是硬编码；预留算力与存储余量 |

注意：混合模式的意义不是"更强"，而是**不把安全性押在单一数学假设上**。如果某个 PQC 方案未来被攻破，混合方案里经典那一半还在（虽然对量子无效），而系统可以快速切换。

### 阶段三：1–3 年，改流程与合同

- **采购条款**：把"支持 PQC / 支持抗量子固件签名 / 支持 CNSA 2.0"写进招标与验收。
- **供应商问卷**：要求给出路线图与可验证的版本号，而不是"已支持"四个字。
- **测试**：在预发环境验证握手兼容性、性能开销（PQC 密钥与签名体积大得多，会影响 TLS 握手包大小与吞吐）、老客户端兼容。
- **应急切换演练**：假设某个算法被攻破，能否在 30 天内换掉？这才是"敏捷性"的验收标准。

### 可参照的时间表

| 对象 | 节点 | 要求 |
|---|---|---|
| 美国 NSS（CNSSP 15） | 2027-01-01 | 所有新采购必须支持 CNSA 2.0 |
| 美国 NSS | 2030-12-31 | 不支持 CNSA 2.0 的装备与服务必须淘汰 |
| 美国 NSS | 2031-12-31 | CNSA 2.0 算法强制使用 |
| 美国 NSS | 2035 | 全面抗量子（NSM-10 目标） |
| 美国 FCEB（EO 14412） | 2030 / 2031 | 先做机密性（密钥交换），再完成签名全覆盖 |

CNSA 2.0 的核心算法是 **ML-KEM-1024** 与 **ML-DSA-87**，固件签名走 **LMS / XMSS**（NIST SP 800-208）；注意 SLH-DSA 虽为哈希签名，但**不在 CNSA 2.0 许可范围内**（用于 NSS 时）。

对国内读者：具体合规口径以主管部门与行业规范为准；但从技术上看，**凡是依赖 RSA/ECC 的系统都在这条迁移曲线上**，早做盘点不会错。

## 五个常见误读

| 误读 | 事实 |
|---|---|
| "AI 破解了加密" | 破解的是**理论上的渐近复杂度**，需要不存在的量子计算机与"银河级"算力 |
| "RSA 已经被攻破" | 完全无关。这次针对的是格密码，RSA/ECC 的量子威胁仍是另一条线（Shor 算法） |
| "既然没影响，那不用迁" | 恰恰相反：HNDL 意味着**今天的数据已经在风险里**；且固件与硬件根信任无法后补 |
| "换掉 RSA 就完事了" | 迁移涉及证书体系、协议栈、HSM、供应链、固件签名，是一次系统性改造 |
| "PQC 已经成熟稳定" | 结构化格刚被下调长期信心；CIRG 建议混合方案 + 多样化标准，说明"别押单一方案" |

## 结语

这次事件最有价值的部分，不是那个量子算法，而是它暴露出的一个结构性事实：**AI 正在以"密码分析加速器"的身份进入安全领域**。Anthropic 用未发布的模型去搜数学反例，外部 21 位密码学家在一周内给出评估，政府两天内调整口径——这个协作速度本身，比任何单篇论文都更值得关注。

对企业的行动建议只有一句：**别等"量子计算机什么时候来"的答案，先算清楚"哪些数据必须保密到 2035 年以后"。** 答案会直接告诉你迁移的优先级。

## 参考资料

- TechWeb：《亚马逊、Anthropic、苹果、谷歌、微软、OpenAI 等八家发表联合声明》，2026-12-03，<https://www.techweb.com.cn/it/2026-12-03/2981059.shtml>
- Anthropic 联合声明原文（八家公司联署）：<https://www.anthropic.com/news/joint-statement-post-quantum-cryptography>
- CIRG：《Initial Assessment of Anthropic's Findings on Lattice Cryptography》，2026-11-30，<https://cirg.org/statements/1/>
- NSA 新闻稿，2026-12-02：<https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/>
- CISA 联合声明：<https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities>
- 论文与 Lean 4 形式化：<https://github.com/anthropics/formal-math/tree/main/lattices>
- NSA CNSA 2.0 与量子计算 FAQ（时间表）：<https://media.defense.gov/2022/Sep/07/2003071836/-1/-1/0/CSI_CNSA_2.0_FAQ_.PDF>
- NIST FIPS 203 / 204 / 205：<https://csrc.nist.gov/pubs/fips/203/final>、<https://csrc.nist.gov/pubs/fips/204/final>、<https://csrc.nist.gov/pubs/fips/205/final>

来源字段：2026-12-03｜TechWeb｜https://www.techweb.com.cn/it/2026-12-03/2981059.shtml ｜Anthropic 用未发布 Claude 发现针对模格问题的理论量子算法，CIRG 判定对现行 ML-KEM/ML-DSA 无实际影响；NSA 与 CISA 口径分化，八家科技公司联署要求加速 PQC 迁移｜适合需要评估后量子迁移优先级的安全负责人与工程团队，可作为事件梳理与行动清单参考。
