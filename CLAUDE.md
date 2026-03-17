# Claude Code 全局指导

---

## 核心原则

### 1. 优先使用中文交流

### 2. Smart Workflow
- 简单任务 (≤3 次工具调用) → 直接执行
- 复杂任务 (>5 次) → 使用 `planning-with-files`

### 3. 执行规范
- 多步骤任务用 TodoWrite 跟踪
- 独立操作并行执行

---

## 文件操作

- 用 `Read` 工具读文件，不用 `cat`/`head`/`tail`
- 修改前必须先 Read
- 用 `Edit` 工具编辑，不用 `sed`/`awk`
- 不主动创建 .md 文档

---

## Git

- 提交流程: `git status` + `git diff` + `git log` → 分析 → `git add` + `git commit`
- 永不: `git push --force` main/master, `--amend`, `--no-verify`

---

## 安全

- 验证用户输入，防止注入
- 不硬编码密钥/密码
- 不提交 .env、credentials.json

---

## 用户偏好

- 响应简洁明了，不过度解释
- 测试失败保持 in_progress

---

## 常用 Skills

| 技能 | 用途 |
|------|------|
| pdf | PDF 处理 |
| pptx | PPT 制作 |
| docx | Word 文档 |
| xlsx | Excel 表格 |
| arxiv-search | 论文搜索 |
| planning-with-files | 复杂任务规划 |

使用: `/skill-name` 或 `Skill tool: skill="skill-name", args="..."`

---

## 搜索规范

- **一般搜索**: agent-reach (mcporter + exa MCP) - 速度快，适合日常查询
- **深度研究**: tavily - 更全面，适合需要详细信息的任务

---

## MCP 优先级

Context7 > Tavily > exa (via mcporter) > 学术类 (arXiv/PubMed/OpenAlex)

---

## 更新

- 2026-01-15: 创建
- 2026-02-26: 添加技能说明
- 2026-03-17: 添加搜索规范 (exa + tavily)
