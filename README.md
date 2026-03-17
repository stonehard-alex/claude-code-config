# Claude Code 配置备份

本仓库用于备份和分享 Claude Code 的配置文件。

## 包含内容

- `CLAUDE.md` - 全局指导文件（工作规范、常用技能、搜索规范等）
- `skills/` - 自定义 Skills 目录
- `commands/` - 自定义命令
- `mcp-config-template.json` - MCP 服务器配置模板（已脱敏）
- `skills-list.md` - 已安装的 Skills 清单

## 使用方法

### 1. 克隆配置到本地

```bash
# 克隆本仓库到 ~/.claude 目录（需要先备份原有配置）
git clone <本仓库URL> ~/.claude_backup
```

### 2. 复制文件

```bash
# 复制 CLAUDE.md
cp ~/.claude_backup/CLAUDE.md ~/.claude/CLAUDE.md

# 复制 skills
cp -r ~/.claude_backup/skills/* ~/.claude/skills/
```

### 3. 配置 MCP

编辑 `mcp-config-template.json`，填入你的 API Keys，然后配置到项目中。

## 注意事项

- **不要提交** `.claude.json` 文件到仓库（包含 API Keys）
- **MCP 配置模板** 中的 `env` 字段需要手动填入 API Keys
- 项目路径需要根据你的实际情况修改

## 同步更新

```bash
# 拉取最新配置
git pull

# 提交你的配置变更
git add .
git commit -m "update config"
git push
```
