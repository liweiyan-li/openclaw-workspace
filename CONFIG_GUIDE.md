# OpenClaw 配置指南

## ✅ 已完成配置

### 1. 技能安装
- **Workspace 技能**: 7 个 (Agent Browser, find-skills, searxng, proactive-agent, self-improvement, skill-vetter, github)
- **Bundled 技能**: 5 个 (github-bundled, notion-bundled, gog-bundled, obsidian-bundled, himalaya-bundled)
- **系统技能**: 6 个 (qqbot-cron, qqbot-media, clawhub, healthcheck, mcporter, skill-creator, weather)

### 2. MCP 配置
配置文件：`/home/admin/.openclaw/workspace/config/mcporter.json`
- filesystem (待修复 npm 依赖)
- memory (待修复 npm 依赖)

### 3. 已安装 CLI 工具
- `mcporter` v0.7.3 (MCP 客户端)
- `clawhub` (技能管理)

---

## ⚠️ 待完成配置

### 1. CLI 依赖安装 (需要 sudo)
```bash
# GitHub CLI
sudo yum install -y gh

# 或使用 npm (可能需要权限)
npm install -g gh
```

### 2. API 密钥配置

#### Notion
1. 访问 https://notion.so/my-integrations
2. 创建新 Integration
3. 复制 API Key
4. 存储到 `~/.config/notion/api_key`

```bash
mkdir -p ~/.config/notion
echo "ntn_your_key_here" > ~/.config/notion/api_key
chmod 600 ~/.config/notion/api_key
```

#### Google Workspace (gog)
```bash
# 需要 OAuth 凭据
gog auth credentials /path/to/client_secret.json
gog auth add you@gmail.com --services gmail,calendar,drive
```

#### GitHub
```bash
gh auth login
# 按提示完成认证
```

### 3. MCP 服务器修复
MCP 服务器有 npm 依赖问题，需要：
```bash
rm -rf ~/.npm/_npx
npm cache clean --force
# 然后重新测试
```

---

## 📁 配置文件位置

| 配置 | 路径 |
|------|------|
| MCP 配置 | `/home/admin/.openclaw/workspace/config/mcporter.json` |
| 系统 MCP | `/home/admin/.mcporter/mcporter.json` |
| Notion Key | `~/.config/notion/api_key` |
| GitHub Auth | `~/.config/gh/hosts.yml` |
| Google OAuth | `~/.config/gog/` |

---

生成时间：2026-03-23

---

## ✅ 已完成 (2026-03-23 12:45)

### GitHub CLI 安装
- ✅ gh v2.65.0 已安装到 `~/bin/gh`
- ✅ PATH 已配置
- ✅ github 技能现在可用
- ✅ gh-issues 技能现在可用

### 当前可用技能总数：15+
