# OpenClaw 定时机制说明

**整理日期**: 2026-03-23  
**来源**: OpenClaw 系统配置

---

## 📍 配置位置

### 系统配置

**文件**: `~/.openclaw/openclaw.json`

```json
{
  "cron": {
    "enabled": true
  }
}
```

### 定时任务目录

**路径**: `~/.openclaw/cron/`

```
~/.openclaw/cron/
├── jobs.json                  # 定时任务配置
├── jobs.json.bak              # 备份配置
├── ai-daily-report.json       # AI 日报任务
├── ai-knowledge-card.json     # 知识卡片任务
├── xiaohongshu-auto-post.json # 小红书自动发布
└── xiaohongshu-publish.json   # 小红书发布任务
```

---

## 📋 定时任务配置

### jobs.json - 主配置文件

**位置**: `~/.openclaw/cron/jobs.json`

**内容**:
```json
{
  "jobs": [
    {
      "name": "AI Daily Report",
      "schedule": "0 20 * * *",
      "command": "ai-daily-report",
      "enabled": true
    },
    {
      "name": "Xiaohongshu Auto Post",
      "schedule": "0 9 * * *",
      "command": "xiaohongshu-auto-post",
      "enabled": true
    }
  ]
}
```

**格式说明**:
- `name`: 任务名称
- `schedule`: Cron 表达式
- `command`: 执行的命令/技能
- `enabled`: 是否启用

---

### Cron 表达式格式

```
┌───────────── 分钟 (0 - 59)
│ ┌───────────── 小时 (0 - 23)
│ │ ┌───────────── 日期 (1 - 31)
│ │ │ ┌───────────── 月份 (1 - 12)
│ │ │ │ ┌───────────── 星期几 (0 - 6)
│ │ │ │ │
│ │ │ │ │
* * * * *
```

**示例**:
```bash
0 20 * * *    # 每天 20:00
0 9 * * *     # 每天 09:00
0 */3 * * *   # 每 3 小时
0 0 * * 1     # 每周一 00:00
*/5 * * * *   # 每 5 分钟
```

---

## 🤖 AI 助手定时任务示例

### ai-daily-report.json

**位置**: `~/.openclaw/cron/ai-daily-report.json`

**内容**:
```json
{
  "name": "AI Daily Report",
  "description": "AI 助手每日工作报告",
  "schedule": "0 20 * * *",
  "command": "ai-daily-report",
  "enabled": true,
  "config": {
    "channel": "dingtalk",
    "recipient": "user",
    "format": "markdown"
  }
}
```

**执行时间**: 每天 20:00

**功能**:
- 生成当日工作总结
- 发送到指定频道
- 包含代码提交、文档更新等

---

### ai-knowledge-card.json

**位置**: `~/.openclaw/cron/ai-knowledge-card.json`

**内容**:
```json
{
  "name": "AI Knowledge Card",
  "description": "AI 知识卡片生成",
  "schedule": "0 9 * * 1",
  "command": "ai-knowledge-card",
  "enabled": true,
  "config": {
    "channel": "dingtalk",
    "format": "card"
  }
}
```

**执行时间**: 每周一 09:00

**功能**:
- 生成知识卡片
- 发送到群组

---

## 🔧 管理命令

### 查看定时任务

```bash
# 查看所有定时任务
cat ~/.openclaw/cron/jobs.json

# 查看特定任务
cat ~/.openclaw/cron/ai-daily-report.json
```

### 添加定时任务

**步骤**:

1. **创建任务配置**
   ```bash
   cat > ~/.openclaw/cron/my-task.json << 'EOF'
   {
     "name": "My Task",
     "description": "我的定时任务",
     "schedule": "0 10 * * *",
     "command": "my-command",
     "enabled": true,
     "config": {
       "channel": "dingtalk"
     }
   }
   EOF
   ```

2. **注册到 jobs.json**
   ```bash
   # 编辑 jobs.json，添加任务
   nano ~/.openclaw/cron/jobs.json
   ```

3. **重启 OpenClaw**
   ```bash
   openclaw restart
   ```

### 启用/禁用任务

```bash
# 编辑任务配置
nano ~/.openclaw/cron/my-task.json

# 修改 enabled 字段
{
  "enabled": false  # 禁用
}
```

### 删除任务

```bash
# 删除任务配置
rm ~/.openclaw/cron/my-task.json

# 从 jobs.json 移除注册
nano ~/.openclaw/cron/jobs.json
```

---

## 📊 现有定时任务清单

| 任务 | 配置文件 | 频率 | 时间 | 说明 |
|------|---------|------|------|------|
| **AI Daily Report** | `ai-daily-report.json` | 每日 | 20:00 | AI 日报 |
| **AI Knowledge Card** | `ai-knowledge-card.json` | 每周 | 周一 09:00 | 知识卡片 |
| **Xiaohongshu Auto** | `xiaohongshu-auto-post.json` | 每日 | 09:00 | 小红书发布 |

---

## 🛠️ OpenClaw Cron 工具

### cron-tool.ts

**位置**: `/opt/openclaw/src/tools/cron-tool.ts`

**功能**:
- 定时任务管理
- Cron 表达式解析
- 任务调度执行

**代码结构**:
```typescript
// cron-tool.ts
export class CronTool {
  // 添加定时任务
  async addJob(config: JobConfig): Promise<void>
  
  // 移除定时任务
  async removeJob(name: string): Promise<void>
  
  // 启用/禁用任务
  async toggleJob(name: string, enabled: boolean): Promise<void>
  
  // 列出所有任务
  async listJobs(): Promise<JobConfig[]>
  
  // 立即执行任务
  async runJob(name: string): Promise<void>
}
```

---

## 📝 创建 AI 助手定时任务

### 示例：代码维护任务

**文件**: `~/.openclaw/cron/code-maintenance.json`

```json
{
  "name": "Code Maintenance",
  "description": "AI 助手代码维护 (每 3 天)",
  "schedule": "0 8 */3 * *",
  "command": "code-maintenance",
  "enabled": true,
  "config": {
    "channel": "dingtalk",
    "workspace": "/home/admin/.openclaw/workspace/modelica-platform",
    "actions": [
      "ruff check",
      "black format",
      "pytest",
      "git commit"
    ]
  }
}
```

**执行时间**: 每 3 天 08:00

---

### 示例：GitHub CI 监控

**文件**: `~/.openclaw/cron/github-ci-monitor.json`

```json
{
  "name": "GitHub CI Monitor",
  "description": "GitHub Actions 状态监控",
  "schedule": "0 9 */3 * *",
  "command": "github-ci-monitor",
  "enabled": true,
  "config": {
    "channel": "dingtalk",
    "repo": "liweiyan-li/modelica-graphrag-platform",
    "notify": "on_failure"
  }
}
```

**执行时间**: 每 3 天 09:00 (CI 运行后)

---

### 示例：工作日志生成

**文件**: `~/.openclaw/cron/work-log.json`

```json
{
  "name": "Work Log",
  "description": "AI 助手工作日志",
  "schedule": "0 18 * * *",
  "command": "work-log",
  "enabled": true,
  "config": {
    "channel": "dingtalk",
    "workspace": "/home/admin/.openclaw/workspace/.ai-workflow",
    "format": "markdown"
  }
}
```

**执行时间**: 每天 18:00

---

## 🔍 故障排查

### 任务未执行

**检查步骤**:

```bash
# 1. 检查 OpenClaw 配置
cat ~/.openclaw/openclaw.json | grep cron

# 2. 检查任务配置
cat ~/.openclaw/cron/jobs.json

# 3. 检查任务文件
cat ~/.openclaw/cron/my-task.json

# 4. 查看 OpenClaw 日志
openclaw logs | grep cron
```

### 常见问题

1. **Cron 不启用**
   ```json
   // openclaw.json
   {
     "cron": {
       "enabled": true  // 确保为 true
     }
   }
   ```

2. **任务配置错误**
   ```bash
   # 验证 JSON 格式
   cat ~/.openclaw/cron/my-task.json | python -m json.tool
   ```

3. **权限问题**
   ```bash
   # 确保文件可读
   chmod 644 ~/.openclaw/cron/*.json
   ```

---

## 📈 监控和日志

### 查看执行日志

```bash
# OpenClaw 日志
openclaw logs

# 筛选 Cron 相关
openclaw logs | grep cron

# 查看特定任务
openclaw logs | grep "AI Daily Report"
```

### 任务执行状态

```bash
# 查看最近执行
cat ~/.openclaw/cron/jobs.json | jq '.jobs[] | {name, last_run, status}'
```

---

## 📚 相关文档

| 文档 | 位置 |
|------|------|
| OpenClaw 文档 | `/opt/openclaw/docs/` |
| Cron 工具 | `/opt/openclaw/src/tools/cron-tool.ts` |
| 定时任务配置 | `~/.openclaw/cron/` |
| 系统配置 | `~/.openclaw/openclaw.json` |

---

*OpenClaw 定时机制说明版本：v1.0*  
*整理日期：2026-03-23*
