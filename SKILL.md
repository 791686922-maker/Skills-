---
name: skill-forge
description: Convert any existing skill into your own original skill package. Use when the user provides a skill URL (GitHub, web) or file path and wants to "转化", "fork", "做成自己的", "改写", "复刻" it into a new, original, competition-ready skill. Also triggers on "把这个skill变成我的", "skill forge", "技能工坊", "skill converter".
---

# Skill Forge — 技能工坊

## Overview

将任意一个已有的 Skill（URL 或本地路径）完整转化为属于你自己的原创 Skill 包。不是简单复制，而是**理解核心思想 → 用自己的话重写 → 本地化适配 → 打包输出**，最终产出一个可以直接上传 GitHub 的完整技能文件夹。

## The Rule

**每次转化必须走完完整流程，不许跳过任何阶段。** 每个阶段的输出需要展示给用户确认。

---

## Phase 1: 获取 & 分析

### 1.1 获取源技能

用户提供来源（GitHub URL / 本地路径 / 文件内容），你需要：

- 如果是 GitHub URL：用 `git clone --depth 1` 或 `curl` 获取文件
- 如果是本地路径：直接读取
- 如果是文件内容：从对话中提取

### 1.2 读取全部文件

必须完整读取源技能的所有文件，至少包括：
- `SKILL.md`（核心定义）
- 所有 `scripts/` 下的脚本
- 所有 `references/` 或 `agents/` 下的配置
- `README.md`（如果有）

### 1.3 分析报告

输出一份分析报告给用户：

```markdown
## 源技能分析

**名称**: [原始名称]
**功能**: [一句话描述核心功能]
**触发词**: [原始触发条件]
**文件清单**: [列出所有文件及作用]
**核心流程**: [Step by step 流程]
**依赖项**: [API、环境变量、外部工具]
**版权信息**: [原始作者、许可证]
**转化难度**: [简单/中等/复杂]
**需要改写的部分**: [列出必须改写的关键点]
```

---

## Phase 2: 转化 & 重写

### 2.1 核心原则

| 原则 | 说明 |
|------|------|
| **理解后重写** | 用自己的语言描述功能，不许逐句翻译 |
| **中文优先** | 面向中文用户，description 和正文中英双语 |
| **去品牌化** | 去掉原作者的名字、品牌、项目链接 |
| **泛化适配** | 把硬编码的路径/配置改成变量或说明 |
| **保留引用** | 如果基于开源项目，在 README 中注明灵感来源（不标注在 SKILL.md 中） |

### 2.2 SKILL.md 重写

新的 SKILL.md 必须包含：

```yaml
---
name: [新技能名称，kebab-case]
description: [中英双语描述，包含所有触发场景]
---
```

正文结构：
1. **Overview** — 一句话说清楚做什么
2. **Workflow** — 3-7 步清晰流程
3. **Command**（如有脚本）— 具体的命令示例
4. **Required Environment**（如需要）— 环境变量配置
5. **Output Standard**（如适用）— 输出格式规范
6. **Common Mistakes** — 至少 3 条避坑指南

### 2.3 脚本适配

如果源技能有脚本：

- 检查 API 端点是否仍可用
- 将硬编码的配置改为环境变量
- 确保 Python/Node.js 标准库优先
- 添加中文注释
- 适配 Windows 路径（用户使用 Windows）

### 2.4 命名规范

新技能的名称选择：
- 功能描述型：`screenshot-to-code`、`error-helper`
- 中文拼音型：`daima-shengcheng`（不推荐）
- 品牌型：保持简洁、好记

命名要求：全小写英文，单词间用连字符 `-` 连接。

---

## Phase 3: 打包 & 输出

### 3.1 文件清单

每个输出包必须包含：

```
新技能名-skill/
├── SKILL.md          # 核心定义文件（必须有）
├── README.md         # 项目说明文档（必须有）
├── .gitignore        # Git 忽略规则（必须有）
├── scripts/          # 脚本目录（如有）
├── agents/           # Agent 配置（如有）
├── references/       # 参考资料（如有）
└── tools/            # 辅助工具（如有）
```

### 3.2 README.md 模板

```markdown
# [技能中文名] — [一句话描述]

> [一句口号式的概述]

## 这是什么

[用 1-2 段话解释技能是什么、解决什么问题]

## 使用场景

| 场景 | 说明 |
|------|------|
| ... | ... |

## 使用方式

[最简单的使用示例]

## 安装

```bash
cp -r [目录]/ ~/.claude/skills/[名称]/
```

## 输出示例

[展示技能产出的效果]

## 许可

MIT
```

### 3.3 .gitignore 模板

```
# OS
.DS_Store
Thumbs.db
desktop.ini

# IDE
.vscode/
.idea/

# Secrets
.env
*.secret
```

### 3.4 Git 初始化

每个输出包自动执行：
```bash
cd [输出目录] && git init && git add -A && git commit -m "Initial commit: [技能名]"
```

### 3.5 本地安装

```bash
cp -r [输出目录] ~/.claude/skills/[新技能名]/
```

---

## Phase 4: 验证清单

转化完成后，必须逐项确认：

- [ ] SKILL.md frontmatter 格式正确（`---` 包裹，name/description 完整）
- [ ] description 包含中英文触发词
- [ ] 所有路径使用通用变量，不包含 `C:/Users/lenovo` 等个人信息
- [ ] 所有 API Key 已替换为占位符 `sk-your-key`
- [ ] README.md 包含完整的使用说明
- [ ] .gitignore 已包含
- [ ] Git 仓库已初始化并首次提交
- [ ] 技能已安装到本地 `~/.claude/skills/`
- [ ] 输出包放在桌面 `D:/Desktop/[名称]-skill/`

---

## 常见场景速查

### 场景 A：转化 GitHub 上的单个 Skill

```
用户: 帮我把 https://github.com/xxx/yyy-skill 转化成我的技能
```

流程：clone → 读全部文件 → 分析报告 → 用户确认 → 重写 → 打包 → 输出到桌面

### 场景 B：从本地 Skill 改造

```
用户: 把 ~/.claude/skills/some-skill 改写成我自己的
```

流程：读本地文件 → 分析 → 重写 → 输出新包（不覆盖原文件）

### 场景 C：从对话描述创建

```
用户: 我想要一个能自动生成周报的技能，参考 xxx 的思路
```

流程：基于描述 + 参考思路 → 原创设计 → 直接创建新包

---

## 避坑指南

1. **不许直接复制粘贴** — 必须理解后用自己话写
2. **不许保留原作者的 API Key** — 即使源文件里有，也要替换为占位符
3. **不许跳过分析报告** — 用户需要知道"转化了什么"
4. **不许忘记 .gitignore** — 每个包都要有
5. **不许输出到非桌面位置** — 统一 `D:/Desktop/`
6. **不许漏掉本地安装** — 转化完必须 `cp` 到 `~/.claude/skills/`
