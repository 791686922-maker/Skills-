# Skill Forge — 技能工坊

> 把任何别人的 Skill 转化成你自己的原创 Skill 包，4 步完成，直接上传 GitHub 参赛。

## 这是什么

Skill Forge 是一个**元技能（Meta-Skill）**——它能帮你把网上找到的任何 Claude Code Skill（GitHub、本地文件、对话描述）完整转化为属于你自己的原创技能包。

不只是改名，而是完整走完：**获取 → 分析 → 重写 → 打包 → 验证** 全流程，最终产出一个可以直接上传 GitHub 的文件夹。

## 为什么需要它

- 看到别人的好 Skill，想学习思路但不想直接抄 → Skill Forge 帮你理解后重写
- 需要快速量产多个参赛 Skill → 标准化流程，30 分钟一个
- 不了解 Skill 开发规范 → 内置全套模板，自动生成 SKILL.md + README + .gitignore
- 不想每次手动建目录、写文档 → 全自动打包输出

## 使用方式

```
帮我把这个转化成我的技能：https://github.com/xxx/yyy-skill
```

或者：

```
把这个本地技能改写成我自己的：~/.claude/skills/some-skill
```

或者从零设计：

```
我需要一个自动生成周报的 Skill，参考 xxx 的思路
```

## 转化流程

```
Phase 1: 获取 & 分析
  ├── 读取源技能全部文件
  └── 输出分析报告 → 用户确认

Phase 2: 转化 & 重写
  ├── 理解后用自己话重写 SKILL.md
  ├── 适配脚本（环境变量化、Windows 兼容）
  └── 中文优先，去品牌化

Phase 3: 打包 & 输出
  ├── 生成 README.md + .gitignore
  ├── git init + 首次提交
  ├── 安装到本地 ~/.claude/skills/
  └── 输出到桌面 D:/Desktop/

Phase 4: 验证
  └── 逐项检查清单
```

## 安装

```bash
cp -r skill-forge-skill/ ~/.claude/skills/skill-forge/
```

## 示例

输入一个 GitHub Skill → 30 分钟后，桌面上出现一个全新文件夹：

```
D:/Desktop/my-new-skill/
├── SKILL.md          # 重写过的核心定义
├── README.md         # 完整的项目说明
├── .gitignore        # Git 配置
└── scripts/          # 适配过的脚本
```

直接用 GitHub Desktop 发布即可参赛。

## 许可

MIT
