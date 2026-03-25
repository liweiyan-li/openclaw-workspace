# OpenClaw 定时任务完整指南

**整理日期**: 2026-03-23  
**版本**: v2.0

---

## 📍 配置位置

### 系统目录

```
~/.openclaw/cron/
├── jobs.json                  # 主配置文件
├── jobs.json.bak              # 备份配置
├── ai-daily-report.json       # AI 日报任务
├── ai-knowledge-card.json     # 知识卡片任务
└── ...
```

### 系统配置

**文件**: `~/.openclaw/openclaw.json`

```json
{
  "cron": {
    "enabled": true  // 启用定时任务
  }
}
```

---

## 📋 当前定时任务清单

### 1. AI 每日日报

**配置**: `~/.openclaw/cron/ai-daily-report.json`

```json
{
  "id": "ai-daily-report",
  "name": "AI 每日日报",
  "schedule": "0 10 * * *",
  "timezone": "Asia/Shanghai",
  "enabled": true,
  "task": {
    "type": "subagent",
    "runtime": "subagent",
    "mode": "run",
    "instruction": "## AI 每日日报任务\n\n### 任务要求\n1. 搜索 AI 领域最新动态\n2. 总结分析（3-5 条）\n3. 发送报告到多渠道",
    "model": "dashscope/qwen3.5-plus"
  },
  "notification": {
    "enabled": true,
    "channel": "webchat",
    "onSuccess": true,
    "onFailure": true
  },
  "retry": {
    "maxAttempts": 3,
    "delaySeconds": 60
  },
  "timeout": {
    "seconds": 300
  }
}
```

**执行时间**: 每天 10:00 (北京时间)

**功能**:
- 搜索 AI 领域最新动态
- 总结 3-5 条重要动态
- 发送到 Web 控制台和钉钉

---

### 2. AI 知识卡片

**配置**: `~/.openclaw/cron/ai-knowledge-card.json`

```json
{
  "id": "ai-knowledge-card",
  "name": "AI 知识卡片",
  "schedule": "0 12 * * *",
  "timezone": "Asia/Shanghai",
  "enabled": true,
  "task": {
    "type": "subagent",
    "runtime": "subagent",
    "mode": "run",
    "instruction": "生成 AI 知识卡片"
  }
}
```

**执行时间**: 每天 12:00 (北京时间)

---

## 🔧 管理命令

### 查看定时任务

```bash
# 列出所有定时任务
openclaw cron list

# 查看任务详情
openclaw cron show <task-id>

# 查看任务状态
openclaw cron status
```

### 添加定时任务

**方法 1: 使用 CLI**

```bash
openclaw cron add \
  --id "my-task" \
  --name "我的任务" \
  --schedule "0 10 * * *" \
  --instruction "执行任务说明" \
  --model "dashscope/qwen3.5-plus"
```

**方法 2: 手动创建文件**

```bash
# 创建任务配置
cat > ~/.openclaw/cron/my-task.json << 'EOF'
{
  "id": "my-task",
  "name": "我的任务",
  "schedule": "0 10 * * *",
  "timezone": "Asia/Shanghai",
  "enabled": true,
  "task": {
    "type": "subagent",
    "runtime": "subagent",
    "mode": "run",
    "instruction": "任务执行说明",
    "model": "dashscope/qwen3.5-plus"
  }
}
EOF

# 注册到 jobs.json
openclaw cron reload
```

### 启用/禁用任务

```bash
# 禁用任务
openclaw cron disable my-task

# 启用任务
openclaw cron enable my-task

# 或者直接编辑配置
nano ~/.openclaw/cron/my-task.json
# 修改 "enabled": false
```

### 删除任务

```bash
# 删除任务
openclaw cron remove my-task

# 手动删除文件
rm ~/.openclaw/cron/my-task.json
openclaw cron reload
```

### 立即执行任务

```bash
# 手动触发任务
openclaw cron run my-task
```

### 重新加载配置

```bash
# 重新加载定时任务配置
openclaw cron reload
```

---

## 📝 Cron 表达式详解

### 格式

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

### 特殊字符

| 字符 | 说明 | 示例 |
|------|------|------|
| `*` | 任意值 | `* * * * *` 每分钟 |
| `,` | 分隔多个值 | `0 9,17 * * *` 9 点和 17 点 |
| `-` | 范围 | `0 9-17 * * *` 9 点到 17 点 |
| `/` | 间隔 | `*/5 * * * *` 每 5 分钟 |

### 常用示例

```bash
# 每分钟
* * * * *

# 每小时
0 * * * *

# 每天 00:00
0 0 * * *

# 每天 10:00
0 10 * * *

# 每周一 09:00
0 9 * * 1

# 每月 1 号 00:00
0 0 1 * *

# 每 3 天 08:00
0 8 */3 * *

# 每 30 分钟
*/30 * * * *

# 工作日 9:00-18:00 每小时
0 9-18 * * 1-5
```

---

## 🤖 创建 AI 助手定时任务

### 示例 1: 代码维护 (每 3 天)

**文件**: `~/.openclaw/cron/code-maintenance.json`

```json
{
  "id": "code-maintenance",
  "name": "代码维护",
  "schedule": "0 8 */3 * *",
  "timezone": "Asia/Shanghai",
  "enabled": true,
  "task": {
    "type": "subagent",
    "runtime": "subagent",
    "mode": "run",
    "instruction": "## 代码维护任务\n\n### 任务\n1. 运行 Ruff 检查\n2. 运行 Black 格式化\n3. 运行测试\n4. 清理无用代码\n5. 提交维护记录",
    "model": "dashscope/qwen3.5-plus",
    "cwd": "/home/admin/.openclaw/workspace/modelica-platform"
  },
  "notification": {
    "enabled": true,
    "channel": "dingtalk",
    "onSuccess": true,
    "onFailure": true
  }
}
```

**执行时间**: 每 3 天 08:00

---

### 示例 2: GitHub CI 监控

**文件**: `~/.openclaw/cron/github-ci-monitor.json`

```json
{
  "id": "github-ci-monitor",
  "name": "GitHub CI 监控",
  "schedule": "0 9 */3 * *",
  "timezone": "Asia/Shanghai",
  "enabled": true,
  "task": {
    "type": "subagent",
    "runtime": "subagent",
    "mode": "run",
    "instruction": "## GitHub CI 监控\n\n### 任务\n1. 检查 GitHub Actions 运行状态\n2. 查看测试覆盖率\n3. 记录运行日志\n4. 发送状态报告",
    "model": "dashscope/qwen3.5-plus"
  },
  "notification": {
    "enabled": true,
    "channel": "dingtalk"
  }
}
```

**执行时间**: 每 3 天 09:00 (CI 运行后)

---

### 示例 3: 工作日志 (每日)

**文件**: `~/.openclaw/cron/work-log.json`

```json
{
  "id": "work-log",
  "name": "工作日志",
  "schedule": "0 18 * * *",
  "timezone": "Asia/Shanghai",
  "enabled": true,
  "task": {
    "type": "subagent",
    "runtime": "subagent",
    "mode": "run",
    "instruction": "## 工作日志\n\n### 任务\n1. 记录当日完成的工作\n2. 跟踪 CICD 状态\n3. 记录问题和解决\n4. 制定明日计划",
    "model": "dashscope/qwen3.5-plus",
    "cwd": "/home/admin/.openclaw/workspace/.ai-workflow"
  }
}
```

**执行时间**: 每天 18:00

---

## 📊 任务配置说明

### 完整配置结构

```json
{
  "id": "task-id",                    // 任务唯一标识
  "name": "任务名称",                 // 任务显示名称
  "schedule": "0 10 * * *",           // Cron 表达式
  "timezone": "Asia/Shanghai",        // 时区
  "enabled": true,                    // 是否启用
  "task": {
    "type": "subagent",               // 任务类型
    "runtime": "subagent",            // 运行时
    "mode": "run",                    // 模式 (run/session)
    "instruction": "任务说明",        // 执行指令
    "model": "dashscope/qwen3.5-plus", // 使用的模型
    "cwd": "/path/to/workspace",      // 工作目录
    "timeoutSeconds": 300             // 超时时间 (秒)
  },
  "notification": {
    "enabled": true,                  // 启用通知
    "channel": "dingtalk",            // 通知渠道
    "onSuccess": true,                // 成功时通知
    "onFailure": true                 // 失败时通知
  },
  "retry": {
    "maxAttempts": 3,                 // 最大重试次数
    "delaySeconds": 60                // 重试间隔 (秒)
  },
  "metadata": {
    "created": "2026-03-23",          // 创建日期
    "creator": "user",                // 创建者
    "description": "任务描述"         // 任务描述
  }
}
```

---

## 🔍 故障排查

### 任务未执行

**检查步骤**:

```bash
# 1. 检查 Cron 是否启用
cat ~/.openclaw/openclaw.json | grep cron

# 2. 查看任务配置
cat ~/.openclaw/cron/jobs.json

# 3. 查看任务状态
openclaw cron status

# 4. 查看日志
openclaw logs | grep cron

# 5. 手动执行测试
openclaw cron run my-task
```

### 常见问题

1. **Cron 未启用**
   ```json
   // ~/.openclaw/openclaw.json
   {
     "cron": {
       "enabled": true
     }
   }
   ```

2. **配置格式错误**
   ```bash
   # 验证 JSON 格式
   cat ~/.openclaw/cron/my-task.json | python -m json.tool
   ```

3. **时区问题**
   ```json
   {
     "timezone": "Asia/Shanghai"  // 确保时区正确
   }
   ```

4. **权限问题**
   ```bash
   chmod 644 ~/.openclaw/cron/*.json
   ```

---

## 📈 监控和日志

### 查看执行历史

```bash
# 查看任务执行日志
openclaw logs | grep "ai-daily-report"

# 查看最近执行
cat ~/.openclaw/cron/jobs.json | jq '.jobs[] | {id, name, lastRun}'
```

### 任务状态

```bash
# 查看所有任务状态
openclaw cron status

# 输出示例:
# Task: ai-daily-report
# Status: enabled
# Next Run: 2026-03-24 10:00:00
# Last Run: 2026-03-23 10:00:00
# Last Status: success
```

---

## 📚 相关文档

| 文档 | 位置 |
|------|------|
| Cron Jobs | `/opt/openclaw/docs/automation/cron-jobs.md` |
| Cron vs Heartbeat | `/opt/openclaw/docs/automation/cron-vs-heartbeat.md` |
| CLI Cron | `/opt/openclaw/docs/cli/cron.md` |
| 任务配置 | `~/.openclaw/cron/` |

---

*OpenClaw 定时任务完整指南版本：v2.0*  
*最后更新：2026-03-23*
