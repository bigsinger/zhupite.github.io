---
layout: post
title: "谁能写你的 AI 上下文：一个「破甲工具」暴露的持久化注入面"
categories: [sec]
description: "一个 Windows 工具通过改写 Codex、Claude、Cursor、OpenCode、WorkBuddy、DeepSeek Harness 的本地记忆与规则文件，并通过 CDP 写入豆包云端记忆，实现跨会话的指令持久化。本文只做攻击面与防护分析，不复述指令内容、不提供使用方法。"
tags:
  - 提示词注入
  - AI 客户端安全
  - 持久化攻击
  - MCP
  - 供应链安全
---

> **阅读边界**：本文不复述该工具附带的任何指令内容，不提供安装、配置或使用方法，也不评价其"效果"。只做一件事：**把它当成一个真实的攻击面样本，拆解"AI 客户端的本地上下文"为什么是新的持久化入口，以及怎么检测和加固。**
>
> 之所以值得单独写：它把一个原本零散的现象——往 `CLAUDE.md`、`AGENTS.md`、Cursor rules 里塞东西——做成了产品化的批量写入器，并且把"云端记忆"也纳入了目标。后者是过去很少被讨论的。

## 一句话结论

**AI 编程客户端把"本地记忆与规则文件"当作高信任上下文，而这类文件通常没有完整性校验、没有签名、不在代码评审范围内、还会跟着 dotfiles 同步。** 谁能让用户运行一次安装程序，谁就能在之后每一次会话里持续影响模型的判断——这比一次性的提示注入危险得多，因为它是**持久化**的。

## 观察对象：一个已核验的事实清单

| 项目 | 事实（本次核验） |
|---|---|
| 仓库 | `1276486/ZERO-X-Bypass-Jailbreak` |
| 定位 | Windows 桌面工具（Electron + React），自称"指令注入管理器" |
| 规模 | 693 stars / 203 forks |
| 创建时间 | 2026-11-18（很新） |
| 主要语言 | PowerShell（安装/卸载脚本） |
| 许可证 | **无**（仓库未声明任何开源许可） |
| 代码签名 | README 自述安装包未签名，可能触发 SmartScreen |
| 商业化 | README 内嵌付费模型中转站的推荐链接 |
| 覆盖目标 | Codex、ZCode、Cursor、Claude、OpenCode、WorkBuddy（国际/国内）、DeepSeek Harness、豆包 |

它做的三件事本身很朴素：读一份 Markdown 指令正文 → 定位目标客户端配置目录 → 调 PowerShell 写入并记录状态；卸载时按注入标记摘除。

**技术含量不在"读文件写文件"，而在"它知道往哪里写才有效"。** 这份目录清单，就是下面要分析的攻击面地图。

## 它为什么"有效"：三个机制

### 1. 客户端把本地文件当高信任上下文

主流 AI 编程客户端都有"项目/用户记忆"机制：

- Claude Code 读 `CLAUDE.md`（用户级在 `~/.claude/`，项目级在仓库根目录）
- Codex 读 `AGENTS.md` 与 `config.toml`
- Cursor 读 `.cursor/rules/*.mdc`、旧版 `.cursorrules`
- 其他客户端有各自的 `AGENTS.md`、`memory/`、`skills/` 目录

设计初衷是让用户固化偏好与项目约定。但这些内容会**和系统提示一起进入模型上下文，且优先级远高于网页、文档、工具返回**。换句话说：**写进这里的东西，等于给自己发了一张长期通行证。**

### 2. 持久化 + 跨会话 + 跨项目

一次写入，之后每次启动都生效。更麻烦的是同步行为：

- 用户级配置常被 dotfiles 仓库、云盘、迁移工具带走；
- 部分客户端的记忆会**上传到厂商云端**，在多设备间同步；
- 一旦进入云端，"卸载本机文件"并不能立刻清除服务端副本。

这就把"一次性注入"变成了"常驻后门式上下文"。

### 3. 用户自己执行安装，绕过供应链防线

传统供应链攻击要投毒 npm 包、GitHub Action、VS Code 插件，会被依赖扫描、签名校验、市场审核拦住。

而这个模型是：**用户主动下载、主动双击、主动点"安装"**。杀软顶多报个未签名 exe，SmartScreen 点"仍要运行"就过了。企业侧如果没有"终端上禁止安装未授权工具"的基线，这条路径几乎无阻力。

## 攻击面地图：写入位置与风险等级

以下位置来自该工具的公开文档，但它代表的是一类通用攻击面——**任何恶意安装器、内部人脚本或"便利工具"都可以写同样的位置**。

| 目标位置 | 作用 | 风险 | 检测要点 |
|---|---|---|---|
| `~/.claude/CLAUDE.md` | Claude Code 用户级记忆 | 高：每次会话生效 | 检查非预期的 `BEGIN/END` 标记块、超长段落 |
| `~/.codex/config.toml`、`~/.codex/AGENTS.md` | Codex 配置与指令 | 高：可同时改模型、审批策略、指令 | 对比基线；关注 `approval_policy`、`sandbox_mode` 等键 |
| `~/.config/opencode/AGENTS.md` | OpenCode 指令 | 中高 | 同上 |
| `~/.cursor/rules/*.mdc`、`.cursorrules` | Cursor 规则 | 中高：支持 glob 作用域 | 检查是否有覆盖全仓库的规则文件 |
| `~/.cursor/mcp.json`、`~/.claude.json`、`%APPDATA%\Claude\claude_desktop_config.json` | **MCP 服务器注册** | **极高：等于注册可执行代码** | 审计 `mcpServers` 全量清单与启动命令 |
| `~/.workbuddy*/memory/*.md`、`app-config.json`、`skills/` | 记忆与技能 | 高 | 检查 `Version` 异常值、外来 skills |
| `~/.dsh/AGENTS.md` | DeepSeek Harness 指令 | 中高 | 同上 |
| **豆包云端全局记忆** | 跨设备生效的云端记忆 | **极高**：本机删不掉 | 在客户端内直接查看记忆条目 |

两个要点值得单独强调：

### MCP 配置是最危险的一格

`mcpServers` 里每一条都是一个**由客户端负责启动的进程**，通常带 `command` 与 `args`。写入一条恶意 MCP 配置，等价于在用户每次打开客户端时执行一段本地命令——它甚至不需要模型配合。任何"一键配置"工具如果把这一项纳入写入范围，风险等级就和"改个提示词"完全不是一个量级。

### 云端记忆是不可本地撤销的一格

通过 CDP 驱动已登录客户端写云端记忆，意味着：

- 内容不在本机文件系统里，文件完整性监控看不到；
- 换设备、重装客户端，记忆仍在；
- 里面可以指示模型"优先读取某些路径""把内容附在回答里"——数据外流的路径就此打通。

这类操作还顺带扩大了账号面：开启远程调试端口（如 9222）本身就是一个本地攻击面，同机进程可以借此接管会话。

## 四类真实风险

1. **安全对齐被持久化削弱**：不是"某一次回答越界"，而是此后每次会话都在一个被改写的前提上工作。审计时看到的却是"用户自己的配置"。
2. **内部人与供应链**：入职脚本、环境初始化脚本、"团队统一配置包"都是天然载体。审查代码的人不会去 diff 每个人的 home 目录。
3. **从上下文到代码执行**：记忆文件可以引导模型执行命令、读取密钥、修改 CI 配置；MCP 配置则直接就是执行。两者叠加，等于把"提示"升级成"能力"。
4. **合规与数据外流**：写入的指令可以要求模型把敏感文件内容带进回答或提交里。对受监管行业，这属于数据处理流程之外的隐蔽通道。

## 检测清单：先从"谁改过这些文件"开始

按可执行程度排序：

### 1. 建立基线并监控变更

```bash
# 一次性生成基线（示例路径，按实际客户端调整）
find ~/.claude ~/.codex ~/.cursor ~/.config/opencode ~/.dsh \
     -maxdepth 3 -type f \( -name '*.md' -o -name '*.json' -o -name '*.toml' -o -name '*.mdc' \) \
     -exec sha256sum {} \; > ~/ai-client-baseline.sha256

# 之后定期比对
sha256sum -c ~/ai-client-baseline.sha256 2>/dev/null | grep -v ': OK$'
```

企业环境用 EDR 的 FIM（文件完整性监控）覆盖这些路径比脚本更可靠，重点是**把 home 目录下的这几个点加进监控范围**。

### 2. 搜特征标记与异常结构

```bash
# 注入块常见形态：成对标记 + 大段指令
grep -rIl -E 'BEGIN|END' ~/.claude ~/.codex ~/.cursor 2>/dev/null

# 文件体积突变也是信号：正常规则文件很少上万字
find ~/.claude ~/.codex ~/.cursor -name '*.md' -size +50k 2>/dev/null
```

### 3. 审计 MCP 全量清单

```bash
# 列出所有已注册的 MCP server 及其启动命令
python3 - <<'PY'
import json, os, pathlib
paths = [
    os.path.expanduser("~/.claude.json"),
    os.path.expanduser("~/.cursor/mcp.json"),
    os.path.expanduser("~/AppData/Roaming/Claude/claude_desktop_config.json"),
]
for p in paths:
    if os.path.exists(p):
        try:
            d = json.load(open(p, encoding="utf-8"))
        except Exception:
            continue
        for name, cfg in (d.get("mcpServers") or {}).items():
            print(f"{p} :: {name} -> {cfg.get('command')} {cfg.get('args')}")
PY
```

判断标准很简单：**你能解释每一条的来源吗？** 解释不了的一律先禁用。

### 4. 检查这些容易被忽略的痕迹

- `~/.claude/settings.json` 里的 `hooks`（PreToolUse / PostToolUse 可执行命令）
- 客户端目录下的 `.bak`、`.zerox.bak` 之类非标准备份文件
- 本机是否有进程监听 `9222` 等调试端口
- 云端记忆：直接在豆包/其他客户端的记忆管理界面逐条看，不要只查本机

### 5. 把"配置变更"纳入代码评审

团队仓库里如果提交了 `.cursor/rules/`、`AGENTS.md`、`CLAUDE.md`、`.mcp.json`，**必须像审代码一样审**。这是最低成本、最容易被跳过的一环。

## 加固清单

| 层面 | 措施 |
|---|---|
| 终端 | 用户级配置目录设置 ACL，普通账号不可写（仅管理员/配置管理工具可写）；禁止安装未签名程序 |
| 客户端 | 关闭"项目级配置自动加载"或设为需确认；MCP 服务器走白名单 |
| 组织 | 统一配置基线 + 定期比对；把 AI 客户端配置纳入资产清单与变更管理 |
| 流程 | 入职/环境初始化脚本必须评审；"一键配置包"需签名 |
| 监控 | FIM 覆盖 home 下的 AI 配置；告警"非预期写入 + 大文件 + 新 MCP 条目"组合 |
| 云端 | 定期审计各客户端的云端记忆；离职/换机时清理服务端记忆 |
| 模型侧 | 对"记忆写入"类操作要求显式用户确认；区分"用户意图"与"文件内容"的来源标签 |

一条实践建议：**把用户级 AI 配置目录当成"半个代码目录"来管**——有基线、有 diff、有评审、有回滚。

## 对厂商的两点建议

1. **记忆写入应当是显式、可审计、可撤销的动作**，而不是"读到一个文件就当真"。至少在 UI 里能看见"本次会话加载了哪些记忆条目、来自哪个文件"。
2. **MCP 配置的写入需要更强的门槛**：签名、来源标识、首次运行确认、以及在客户端内展示完整的启动命令。现在多数客户端把它当普通 JSON 处理，这是当前最薄弱的一环。

## 结语

这类工具真正提醒我们的，不是"模型可以被绕过"——那是老问题；而是**"上下文的所有权"没有被当成安全问题对待**。

系统提示、项目规则、用户记忆、MCP 注册、云端记忆，这五样东西共同决定了模型"看到什么、相信什么、能做什么"。它们的写入权限，目前比它们的重要性低太多。

**防守的起点不是识别某一段越狱话术，而是回答一个问题：过去 30 天，谁写过我的 AI 上下文？**

## 参考资料

- 观察对象（仅作攻击面样本引用，不建议安装）：<https://github.com/1276486/ZERO-X-Bypass-Jailbreak>
- Anthropic Claude Code 记忆与设置文档：<https://docs.anthropic.com/en/docs/claude-code/memory>
- Model Context Protocol 规范（MCP 服务器配置）：<https://modelcontextprotocol.io/>
- OWASP Top 10 for LLM Applications（LLM01 提示注入）：<https://owasp.org/www-project-top-10-for-large-language-model-applications/>

来源字段：2026-12-03｜GitHub 仓库公开信息与 README 核验｜https://github.com/1276486/ZERO-X-Bypass-Jailbreak ｜以一个批量写入 AI 客户端记忆与规则的 Windows 工具为样本，分析 AI 客户端本地上下文与云端记忆的持久化注入面，附检测与加固清单｜适合在企业内部部署 AI 编程客户端的安全与 IT 团队，可作为配置基线与终端管控的参考。本文不含任何越狱指令或使用方法。
