# Agent Skills 项目概览

> 用于复习学习的项目文档

## 项目简介

这是 **OpenAI 的 Agent Skills 仓库**，是一个 **AI Agent 能力目录**，用于打包、组织和分发可被 AI 代理（如 Codex）发现和使用的指令、脚本和资源。

### 核心理念

- **Write once, use everywhere**：一次编写，处处使用
- 将各种任务能力封装成可复用的 Skills，供团队和个人在 Codex 中完成特定任务
- 遵循 [Agent Skills 开放标准](https://agentskills.io)

### 相关链接

- [Using skills in Codex](https://developers.openai.com/codex/skills)
- [Create custom skills in Codex](https://developers.openai.com/codex/skills/create-skill)
- [Agent Skills open standard](https://agentskills.io)

---

## 目录结构

### 根目录

| 路径 | 说明 |
|------|------|
| `skills/` | 所有 skill 的根目录 |
| `README.md` | 项目说明与安装指引 |
| `contributing.md` | 贡献指南 |

### Skills 分级目录

| 目录 | 用途 | 安装方式 |
|------|------|----------|
| **`skills/.system/`** | 系统级 skills，核心基础能力 | **自动安装**（随 Codex 内置） |
| **`skills/.curated/`** | 精选 skills，经过审核的成熟能力 | 通过 `$skill-installer` 手动安装 |
| **`skills/.experimental/`** | 实验性 skills，正在测试的创新 ideas | 通过 `$skill-installer` 手动安装，需指定 `.experimental` 路径 |

---

## 各目录详解

### `.system/` 系统技能

随 Codex 自动预装，无需手动安装。

| Skill | 功能 |
|-------|------|
| `skill-installer` | 安装 skills：从 curated 列表或 GitHub 仓库安装 |
| `skill-creator` | 创建 skills： scaffolding 和验证工具 |

### `.curated/` 精选技能

需使用 `$skill-installer` 安装，例如：

```
$skill-installer gh-address-comments
```

**部分精选 skills 示例：**

| Skill | 功能 |
|-------|------|
| `gh-address-comments` | 处理 GitHub PR 评论 |
| `gh-fix-ci` | 修复 CI 问题 |
| `vercel-deploy` / `netlify-deploy` / `cloudflare-deploy` / `render-deploy` | 各类部署 |
| `playwright` | 端到端自动化测试 |
| `notion-meeting-intelligence` / `notion-spec-to-implementation` | Notion 相关能力 |
| `sentry` | 错误监控集成 |
| `imagegen` / `sora` | 图像生成 |
| `speech` / `transcribe` | 语音与转录 |
| `security-best-practices` / `security-threat-model` | 安全相关 |
| `spreadsheet` / `pdf` / `doc` | 文档与表格处理 |
| `figma` / `figma-implement-design` | Figma 设计相关 |
| `jupyter-notebook` | Jupyter 笔记本 |
| `linear` | Linear 项目管理 |
| `openai-docs` | OpenAI 文档查询 |
| `screenshot` | 截图能力 |

### `.experimental/` 实验技能

需指定 `.experimental` 路径安装，例如：

```
$skill-installer install the create-plan skill from the .experimental folder
```

或使用 GitHub 目录 URL：

```
$skill-installer install https://github.com/openai/skills/tree/main/skills/.experimental/create-plan
```

---

## 单个 Skill 的结构

每个 skill 通常包含以下子目录/文件：

| 文件/目录 | 说明 |
|-----------|------|
| **`SKILL.md`** | 核心说明文档，含 frontmatter（name、description 等）和使用指南 |
| **`agents/`** | Agent 配置，如 `openai.yaml` |
| **`scripts/`** | 可执行脚本（Python、Shell 等） |
| **`assets/`** | 图标、图片等资源（.svg、.png） |
| **`references/`** | 参考文档、API 说明等 |
| **`examples/`** | 示例（部分 skill 有） |
| **`evaluations/`** | 评估/测试（部分 skill 有） |
| **`LICENSE.txt`** | 许可证 |

---

## 安装与使用

### 安装 curated skill

```bash
$skill-installer gh-address-comments
```

### 安装 experimental skill

```bash
$skill-installer install the create-plan skill from the .experimental folder
```

### 安装后

**需重启 Codex 以加载新 skills。**

---

## 小结

- **项目定位**：AI Agent 能力目录，将任务能力封装成可安装、可复用的 skills
- **三大分级**：`.system`（自动）、`.curated`（精选）、`.experimental`（实验）
- **使用场景**：部署、GitHub、Notion、安全、图像、语音、文档等各类任务
- **标准**：遵循 Agent Skills 开放标准，便于扩展和协作
