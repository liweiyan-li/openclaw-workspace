# AI 助手任务管理

**说明**: 这些是项目功能，由 AI 助手执行和管理

---

## 📋 任务清单

### 项目定时任务 (Celery)

这些是**项目功能**，配置在 `backend/app/celery.py`，由 AI 助手监控执行：

| 任务 | 频率 | 时间 | 说明 |
|------|------|------|------|
| **每日文献检索** | 每天 | 09:00 | 检索和保存学术论文 |
| **每日实验运行** | 每天 | 02:00 | 运行对比实验 |
| **性能监控** | 每 4 小时 | - | 收集系统性能指标 |
| **数据备份** | 每天 | 03:00 | 备份重要数据 |
| **周报生成** | 每周一 | 08:00 | 生成项目周报 |
| **健康检查** | 每小时 | - | 检查系统健康 |

---

## 🤖 AI 助手职责

### 任务执行

- ✅ 监控 Celery 任务运行状态
- ✅ 检查任务执行日志
- ✅ 处理任务失败和重试
- ✅ 记录任务执行结果

### 任务管理

- ✅ 配置定时任务调度
- ✅ 优化任务执行效率
- ✅ 清理任务产生的数据
- ✅ 生成任务执行报告

### 工作流记录

AI 助手的执行记录保存在：
```
.ai-workflow/
├── daily-logs/           # 每日工作日志
├── maintenance/          # 维护记录
└── task-logs/            # 任务执行日志
```

---

## 📊 任务状态监控

### 查看任务状态

```bash
# 查看活跃任务
celery -A app.celery inspect active

# 查看已注册任务
celery -A app.celery inspect registered

# 查看任务统计
celery -A app.celery inspect stats
```

### 查看任务日志

```bash
# Celery Worker 日志
docker-compose logs -f celery-worker

# Celery Beat 日志
docker-compose logs -f celery-beat

# 特定任务日志
docker-compose logs -f celery-worker | grep daily_paper_search
```

---

## 📝 执行记录模板

```markdown
# 任务执行日志 - YYYY-MM-DD

## 每日文献检索 (09:00)
- 状态：✅/❌
- 检索论文数：X 篇
- 保存论文数：X 篇

## 每日实验运行 (02:00)
- 状态：✅/❌
- 运行实验数：X 个
- 生成报告：✅/❌

## 性能监控 (每 4 小时)
- 状态：✅/❌
- 告警数：X 个

## 健康检查 (每小时)
- 状态：✅/❌
- 系统状态：healthy/unhealthy
```

---

## 🔧 故障处理

### 任务失败

```bash
# 查看失败原因
celery -A app.celery inspect active

# 手动触发任务
celery -A app.celery call app.tasks.scheduled_tasks.daily_paper_search

# 查看 Worker 状态
celery -A app.celery inspect stats
```

### 任务积压

```bash
# 查看队列长度
celery -A app.celery inspect active

# 增加 Worker 数量
docker-compose up -d --scale celery-worker=3

# 清理积压任务
celery -A app.celery purge
```

---

## 📈 任务统计

### 每日统计

- 文献检索：X 篇/天
- 实验运行：X 个/天
- 性能监控：6 次/天
- 健康检查：24 次/天

### 每周统计

- 周报生成：1 次/周
- 代码维护：2-3 次/周
- CICD 运行：2-3 次/周

---

*AI 助手任务管理版本：v1.0*  
*最后更新：2026-03-23*
