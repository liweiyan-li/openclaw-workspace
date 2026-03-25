# 定时任务快速启动指南

**目的**: 快速启动所有定时任务

---

## 🚀 一键启动 (推荐)

### Docker Compose

```bash
# 进入目录
cd /home/admin/.openclaw/workspace/modelica-platform/docker

# 启动所有服务
docker-compose up -d

# 查看状态
docker-compose ps

# 查看日志
docker-compose logs -f celery-worker celery-beat
```

---

## 📋 验证启动

### 1. 检查服务状态

```bash
cd /home/admin/.openclaw/workspace/modelica-platform/docker
docker-compose ps
```

**预期输出**:
```
NAME                      STATUS
docker-backend            Up
docker-redis              Up
docker-celery-worker      Up
docker-celery-beat        Up
docker-frontend           Up
```

### 2. 检查任务注册

```bash
docker-compose exec backend celery -A app.celery inspect registered
```

**预期输出**:
```
app.tasks.scheduled_tasks.daily_paper_search
app.tasks.scheduled_tasks.daily_code_update
app.tasks.scheduled_tasks.daily_experiment_run
app.tasks.scheduled_tasks.performance_monitoring
app.tasks.scheduled_tasks.daily_backup
app.tasks.scheduled_tasks.weekly_report
app.tasks.scheduled_tasks.health_check
```

### 3. 检查定时任务调度

```bash
docker-compose exec backend celery -A app.celery inspect scheduled
```

**预期输出**:
```
daily-paper-search: crontab(hour=9, minute=0)
daily-code-update: crontab(hour=10, minute=0)
daily-experiment-run: crontab(hour=2, minute=0)
performance-monitoring: crontab(minute=0, hour='*/4')
daily-backup: crontab(hour=3, minute=0)
weekly-report: crontab(hour=8, minute=0, day_of_week=1)
health-check: crontab(minute=0)
```

---

## 🔍 监控任务

### 查看实时日志

```bash
# Celery Worker 日志
docker-compose logs -f celery-worker

# Celery Beat 日志
docker-compose logs -f celery-beat

# 特定任务日志
docker-compose logs -f celery-worker | grep daily_paper_search
```

### 使用 Flower 监控

```bash
# 访问 Flower (如果已配置)
open http://localhost:5555
```

---

## 🛑 停止服务

```bash
# 停止所有服务
docker-compose down

# 停止并清理数据卷
docker-compose down -v

# 重启服务
docker-compose up -d
```

---

## 📊 下次执行时间

| 任务 | 下次执行 (北京) |
|------|----------------|
| 健康检查 | 每小时整点 |
| 性能监控 | 每 4 小时 |
| 实验运行 | 每天 02:00 |
| 数据备份 | 每天 03:00 |
| GitHub CI | 2026-03-26 08:00 |
| 文献检索 | 每天 09:00 |
| 代码更新 | 每天 10:00 |

---

## 🐛 故障排查

### 问题 1: Celery Beat 未启动

**症状**: 定时任务不执行

**解决**:
```bash
# 重启 Beat
docker-compose restart celery-beat

# 查看 Beat 日志
docker-compose logs celery-beat
```

### 问题 2: Worker 未连接

**症状**: 任务不执行

**解决**:
```bash
# 重启 Worker
docker-compose restart celery-worker

# 查看 Worker 日志
docker-compose logs celery-worker
```

### 问题 3: Redis 连接失败

**症状**: Celery 无法启动

**解决**:
```bash
# 重启 Redis
docker-compose restart redis

# 测试 Redis 连接
docker-compose exec redis redis-cli ping
```

---

## 📝 手动触发测试

```bash
# 手动触发文献检索
docker-compose exec backend celery -A app.celery call app.tasks.scheduled_tasks.daily_paper_search

# 手动触发代码更新
docker-compose exec backend celery -A app.celery call app.tasks.code_update.daily_code_update

# 查看任务结果
docker-compose logs -f celery-worker
```

---

*快速启动指南版本：v1.0*  
*最后更新：2026-03-23*
