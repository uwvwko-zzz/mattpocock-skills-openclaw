# Matt Pocock's Skills — OpenClaw Edition

> 将 [mattpocock/skills](https://github.com/mattpocock/skills) 转换为 [OpenClaw](https://github.com/nicepkg/openclaw) 兼容格式。

## 📦 包含的技能（18 个）

| 技能 | 说明 |
|------|------|
| `caveman` | 当 LLM 无法处理复杂任务时，简化问题逐步解决 |
| `diagnose` | 规范化的 Bug 诊断循环：复现 → 最小化 → 假设 → 埋点 → 修复 → 回归测试 |
| `grill-me` | 写代码之前先回答尖锐问题，确保思路正确 |
| `grill-with-docs` | 结合代码库文档（ADR、领域模型）进行深度质询 |
| `handoff` | 生成干净的会话交接文档 |
| `improve-codebase-architecture` | 系统性的架构改进方法（深化、接口设计、语言模式） |
| `migrate-to-shoehorn` | 使用 Shoehorn 模式安全迁移代码 |
| `prototype` | 快速一次性原型开发（UI/逻辑分离） |
| `scaffold-exercises` | 搭建编程练习脚手架 |
| `setup-matt-pocock-skills` | 所有技能的安装和使用指南 |
| `setup-pre-commit` | Pre-commit 钩子配置（lint、类型检查、测试） |
| `tdd` | 测试驱动开发工作流（含 mock、重构、接口设计指南） |
| `to-issues` | 将规格说明/PRD 转换为 GitHub Issues |
| `to-prd` | 将想法转换为产品需求文档（PRD） |
| `triage` | 问题分类与组织（含 Agent 简报模板） |
| `write-a-skill` | 编写新 OpenClaw 技能的指南 |
| `zoom-out` | 退后一步，看清全局架构 |
| `git-guardrails` | Git 安全防护，防止危险操作（替代原版 pdelete） |

## 🚀 安装方法

### 方法一：复制到 OpenClaw skills 目录

```bash
# 将整个 skills 文件夹的内容复制到你的 OpenClaw workspace skills 目录
cp -r skills/* ~/.openclaw/workspace/skills/
```

### 方法二：选择性安装

只需要复制你想要的技能文件夹：

```bash
# 例如只安装 diagnose 和 tdd
cp -r skills/diagnose ~/.openclaw/workspace/skills/
cp -r skills/tdd ~/.openclaw/workspace/skills/
```

### 方法三：Windows (cmd)

```cmd
xcopy /E /I /Y skills\* "%USERPROFILE%\.openclaw\workspace\skills\"
```

## 🔄 与原版的区别

| 项目 | 原版 (Claude Code) | 本版 (OpenClaw) |
|------|-------------------|-----------------|
| 格式 | 自定义 frontmatter | `name` + `description` YAML frontmatter |
| 命令引用 | `/skill-name` | `skill-name`（无前导斜杠） |
| Claude 专属字段 | `disable-model-invocation`, `argument-hint` 等 | 已移除 |
| `pdelete` | Bash 脚本，仅限 macOS/Linux | 替换为跨平台 `git-guardrails` |
| 兼容性 | 仅 Claude Code | OpenClaw / 通用 |

## 📄 License

原技能由 [Matt Pocock](https://github.com/mattpocock) 创作，遵循原仓库许可证。
本转换为 OpenClaw 适配版本。