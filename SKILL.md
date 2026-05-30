---
name: skill-forge
description: Convert any existing skill into your own original skill. Use whenever the user mentions converting, forking, adapting, or "扒取" a skill — whether from a GitHub URL, local path, or verbal description. Triggers on: "转化skill", "把这个skill变成我的", "扒取别人的技能", "改写技能", "fork skill", "skill forge", "技能工坊", "skill converter", "做成我自己的", "复刻这个skill". Also use when the user wants to batch-convert multiple skills or needs a competition-ready skill package. This skill produces both the skill file package AND a usage manual.
---

# Skill Forge — 技能工坊

> 将别人的 Skill 转化为你自己的原创作品。完整走完：分析 → 重写 → 打包 → 验证。每次转化产出两个交付物：技能文件包 + 使用说明书。

## Overview

Skill Forge 是一个元技能（Meta-Skill）。你把任何一个源 Skill 交给它，它自动帮你走完整条转化流水线：**把 Batch（源技能原料）加工为你自己的原创 Skill（成品）**。

它和 skill-creator 的区别：
- **skill-creator**：从零设计一个新技能（强调测试、评估、迭代）
- **skill-forge**：把已有技能转化为你自己的版本（强调分析、重写、打包）

---

## Skill Anatomy（技能文件结构）

理解 Skill 的标准结构有助于你判断源技能的各部分作用：

```
skill-name/
├── SKILL.md (必需)
│   ├── YAML frontmatter（name + description 必需）
│   └── Markdown 正文（工作流指令）
└── Bundled Resources (可选)
    ├── scripts/    - 可执行脚本（Python/Node.js/Shell）
    ├── references/ - 参考文档（按需加载到上下文）
    ├── agents/     - 子代理指令文件
    └── tools/      - 辅助工具（如 PowerShell 脚本）
```

**Progressive Disclosure（三级加载机制）**：
1. **Metadata**（name + description）— 始终在上下文中，约 100 词
2. **SKILL.md body** — 技能触发时加载，建议 < 500 行
3. **Bundled resources** — 按需加载，无限制

---

## The Rule

**每次转化每一阶段都不可跳过。每阶段输出必须展示给用户确认后方可进入下一阶段。**

转化的本质不是复制粘贴，而是：
- 理解源技能的核心思想
- 用你自己的语言重新表达
- 适配你的使用环境
- 加上你自己的创意改进

---

## Phase 1: Capture Intent（捕获意图）

在动手之前，先搞清楚用户想要什么。不要假设——

### 1.1 问清楚这四个问题

向用户确认（如果对话历史中已有答案则跳过）：

1. **源是什么？** — GitHub URL？本地路径？还是纯描述？
2. **想改成什么风格？** — 中文为主？面向什么用户群？什么场景用？
3. **要保留什么？** — 源技能中哪些功能/流程是你特别想保留的？
4. **输出到哪里？** — 默认桌面 `D:/Desktop/`，是否需要改？

### 1.2 获取源技能

- **GitHub URL**：用 `git clone --depth 1` 到 `/tmp/` 或直接用 `curl` 逐文件下载
- **本地路径**：直接 `Read` 工具读取
- **Claude Code 已安装技能**：路径 `~/.claude/skills/<name>/`
- **纯文字描述**：直接进入 Phase 2（无需分析源文件）

### 1.3 读取全部文件

完整读取源技能的所有文件，不许遗漏：

- `SKILL.md` — 核心定义
- `scripts/` 下所有脚本 — 逐文件阅读
- `references/` 或 `agents/` 下所有配置
- `README.md` — 如有则阅读
- `.claude-plugin/` 或 `plugin.json` — 如有则检查

### 1.4 输出分析报告

用这个模板，展示给用户确认：

```markdown
## 源技能分析

**名称**: [原始技能名]
**功能**: [一句话核心功能]
**触发词**: [原始 description 中的触发条件]
**文件清单**:
  - SKILL.md (xxx行) — [作用]
  - scripts/xxx.py — [作用]
  - ...
**核心工作流**: [分步骤描述源技能的工作流程]
**依赖项**: [API 服务、环境变量、外部工具、npm/pip 包]
**版权信息**: [作者、许可证类型]
**转化难度**: 🔴复杂 / 🟡中等 / 🟢简单
**必须改写的关键点**:
  1. [需要去品牌化的内容]
  2. [需要中文化的部分]
  3. [需要泛化的硬编码配置]
  4. [需要适配 Windows 的脚本]
**建议的新名称**: [kebab-case 格式]
```

用户确认后方可进入 Phase 2。

---

## Phase 2: Transform & Rewrite（转化 & 重写）

### 2.1 转化原则（Why，不只是 What）

| 原则 | 原因 |
|------|------|
| **理解后重写** | 逐句翻译 = 抄袭。理解核心思想后用自己语言组织才是原创 |
| **中文优先** | 目标用户是中文开发者，description 中英双语，正文中文为主 |
| **去品牌化** | 原作者名称/项目链接/品牌词全部替换，这是你的作品 |
| **泛化配置** | 硬编码路径 → `$HOME/.claude/`，API Key → `sk-your-key` |
| **保留灵感来源** | README 中注明灵感来源（尊重开源），SKILL.md 中不标注 |
| **pushy description** | 多写触发场景，宁可多触发不要漏触发 |

### 2.2 SKILL.md 重写规范

**Frontmatter**：

```yaml
---
name: [kebab-case]
description: [功能描述 + 所有触发场景。写"pushy"一点 — 列出具体的触发短语、上下文、用户意图。中文触发词和英文触发词都要覆盖。参考 skill-creator 的建议：宁可过度触发也不要漏触发。]
---
```

**正文结构**（按顺序）：
1. `# [技能名]` — 标题
2. `> [一句口号]` — 引用块概述
3. `## Overview` — 1-2 段讲清做什么、为什么需要它
4. `## Workflow` — 3-7 步清晰流程，每步有输入输出
5. `## Command`（如有脚本）— 具体可运行的命令示例
6. `## Required Environment`（如需要）— 环境变量表格
7. `## Output Standard`（如适用）— 输出格式模板
8. `## Common Mistakes` — 至少 3 条实际的避坑建议

**写作风格（取自 skill-creator 最佳实践）**：
- 用祈使句（"读取文件"而非"你应该读取文件"）
- 解释 **为什么** 而不仅是 **做什么** — LLM 是聪明的，理解原因后执行更好
- 少用 `ALWAYS`/`NEVER` 全大写 — 解释原因比强制命令更有效
- 包含具体示例 — "比如用户说 X，你应该做 Y"

### 2.3 脚本适配

如果源技能有脚本，逐文件检查：

- [ ] API 端点是否可用（curl 测试）
- [ ] 硬编码 API Key → `os.getenv("KEY")`
- [ ] 硬编码路径 → `Path.home() / ".claude"` 或 `~/`
- [ ] Linux/Mac 路径 → 同时兼容 Windows（`pathlib.Path`）
- [ ] 第三方依赖 → 优先标准库，注释说明外部依赖
- [ ] 英文注释 → 关键部分添加中文注释
- [ ] 脚本权限 → 确保可执行

### 2.4 命名规范

新技能名称必须满足：
- 全小写英文字母
- 单词间用连字符 `-` 连接
- 功能描述型优先（如 `screenshot-to-code`）
- 不要用中文拼音（如 `jiantuzhuandaima`）
- 不要太长（3-4 个单词为佳）

---

## Phase 3: Package & Output（打包 & 输出）

### 3.1 输出物 A：技能文件包

在 `D:/Desktop/[技能名]-skill/` 下创建：

```
[技能名]-skill/
├── SKILL.md          # 重写后的核心定义
├── README.md         # 项目说明（用模板）
├── .gitignore        # Git 忽略规则
├── scripts/          # 适配后的脚本（如有）
├── agents/           # 子代理配置（如有）
├── references/       # 参考文档（如有）
└── tools/            # 辅助工具（如有）
```

### 3.2 输出物 B：使用说明书

生成一份 Word 文档 `D:/Desktop/[技能名]使用说明书.docx`，包含：
- 封面（名称、一句话描述、平台、版本）
- 产品介绍（解决什么问题、核心亮点）
- 安装指南（前置条件、步骤、环境变量）
- 使用流程（触发方式、操作步骤）
- 输出示例
- 常见问题（FAQ）

用 `docx-js` 生成（参考 skill-forge 之前的做法）。A4 排版，微软雅黑字体。

### 3.3 README.md 模板

```markdown
# [技能中文名] — [一句话描述]

> [口号式概述]

## 这是什么
[1-2 段讲清技能是什么、解决什么问题]

## 使用场景
| 场景 | 说明 |
|------|------|
| ... | ... |

## 使用方式
[最简单的触发示例]

## 安装
\`\`\`bash
cp -r [目录]/ ~/.claude/skills/[名称]/
\`\`\`

## 许可
MIT

## 灵感来源
[注明基于哪个开源项目（如有），尊重原作者]
```

### 3.4 .gitignore 模板

```
# OS
.DS_Store
Thumbs.db
desktop.ini

# IDE
.vscode/
.idea/

# Secrets (never commit API keys)
.env
*.secret
```

### 3.5 Git 初始化

```bash
cd D:/Desktop/[技能名]-skill/
git init
git add -A
git commit -m "Initial commit: [技能名] - [一句话描述]"
```

### 3.6 本地安装

```bash
cp -r D:/Desktop/[技能名]-skill/ ~/.claude/skills/[技能名]/
```

---

## Phase 4: Verify & Deliver（验证 & 交付）

### 4.1 验证清单（逐项打勾）

- [ ] SKILL.md frontmatter 格式正确（`---` 包裹，`name` + `description` 完整）
- [ ] description 包含中英文触发词，覆盖所有触发场景
- [ ] description 写得够"pushy"（宁可多触发不漏触发）
- [ ] 所有路径使用通用变量（无 `C:/Users/lenovo` 等个人信息）
- [ ] 所有 API Key 已替换为 `sk-your-key`
- [ ] `name` 字段是 kebab-case 格式
- [ ] 正文用祈使句，解释了"为什么"而不只是"做什么"
- [ ] README.md 包含完整章节（使用场景、安装、使用方式）
- [ ] .gitignore 存在且包含至少 OS/IDE/Secrets 三类
- [ ] Git 仓库已初始化并首次提交
- [ ] 技能已安装到 `~/.claude/skills/`
- [ ] 输出物 A 在 `D:/Desktop/[技能名]-skill/`
- [ ] 输出物 B 在 `D:/Desktop/[技能名]使用说明书.docx`

### 4.2 最终交付报告

```markdown
## 转化完成

**源技能**: [原始名称/URL]
**新技能名称**: [技能名]
**输出位置**:
  - 技能包: D:/Desktop/[技能名]-skill/
  - 说明书: D:/Desktop/[技能名]使用说明书.docx
**下一步**: 用 GitHub Desktop 发布到 GitHub
**验证清单**: 13/13 ✓
```

---

## 常见场景

### 场景 A：GitHub URL → 我的技能
```
用户: 帮我把 https://github.com/xxx/yyy-skill 扒取成我的技能
```
→ clone → 全读 → 分析报告 → 确认 → 重写 → 打包 → 输出

### 场景 B：本地已安装 → 我的版本
```
用户: ~/.claude/skills/some-skill 改写成我自己的
```
→ 读本地 → 分析 → 重写 → 新包（不覆盖原文件）

### 场景 C：纯描述 → 从零创作
```
用户: 我需要一个自动生成周报的技能，参考 xxx 的思路
```
→ 理解需求 → 借鉴参考 → 原创设计 → 直接创建

### 场景 D：批量转化
```
用户: 帮我把这两个 skill 都转成我的：url1, url2
```
→ 逐个走完整流程，互不干扰

---

## 避坑指南

1. **不许直接复制粘贴** — 理解后用自己话写。查重意识：如果大段文字和源文件一样，那就是抄袭
2. **不许保留原作者的 API Key** — 即使源文件里有，也要替换为占位符
3. **不许跳过分析报告** — 用户有权知道"转化了什么"，这也是你自己的参赛材料
4. **不许忘记 .gitignore** — 每个包都要有，这是 Git 项目的基本素养
5. **不许输出到非桌面位置** — 统一 `D:/Desktop/`，方便用户找到
6. **不许漏掉本地安装** — 转化完必须 `cp` 到 `~/.claude/skills/`，让用户立刻能用
7. **不许写只告诉做什么不告诉为什么** — 参考 skill-creator 的哲学：LLM 理解原因后执行更好
8. **不许漏掉输出物 B（说明书）** — 参赛/分享都需要，这是你和"随手写个 Skill"的区别
