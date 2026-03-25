# 定时任务维护指南

**版本**: v1.0  
**更新日期**: 2026-03-23

---

## 📍 任务配置位置

### 1. Celery 定时任务

**配置文件**: `backend/app/celery.py`

```python
# 定时任务配置
celery_app.conf.beat_schedule = {
    # 每日文献检索 (每天上午 9:00)
    'daily-paper-search': {
        'task': 'app.tasks.scheduled_tasks.daily_paper_search',
        'schedule': crontab(hour=9, minute=0),
        'args': (),
    },
    
    # 每日代码更新 (每天上午 10:00)
    'daily-code-update': {
        'task': 'app.tasks.scheduled_tasks.daily_code_update',
        'schedule': crontab(hour=10, minute=0),
        'args': (),
    },
    
    # ... 其他任务
}

celery_app.conf.timezone = 'Asia/Shanghai'
```

**任务实现**: `backend/app/tasks/`

```
backend/app/tasks/
├── scheduled_tasks.py    # 定时任务实现
└── code_update.py        # 代码更新任务实现
```

---

### 2. GitHub Actions 定时任务

**配置文件**: `.github/workflows/ci.yml`

```yaml
name: Python CI

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main, develop ]
  schedule:
    # 每 3 天运行一次 (UTC 时间 00:00)
    - cron: '0 0 */3 * *'
  workflow_dispatch:
```

---

### 3. OpenClaw 系统任务

**配置位置**: OpenClaw 系统自动管理

```
~/.openclaw/
├── openclaw.json       # 系统配置
├── cron/               # 定时任务
└── logs/               # 日志
```

---

## 🚀 启动执行

### 方式 1: Docker Compose (推荐)

```bash
# 进入 docker 目录
cd /home/admin/.openclaw/workspace/modelica-platform/docker

# 启动所有服务 (包括 Celery)
docker-compose up -d

# 查看运行状态
docker-compose ps

# 查看 Celery 日志
docker-compose logs -f celery-worker
docker-compose logs -f celery-beat
```

**服务组成**:
```yaml
services:
  backend:        # FastAPI 后端
  redis:          # Redis 缓存/消息队列
  celery-worker:  # Celery 工作进程 (执行任务)
  celery-beat:    # Celery 调度器 (触发定时任务)
  frontend:       # React 前端
```

---

### 方式 2: 本地启动

#### 步骤 1: 启动 Redis

```bash
# 使用 Docker 启动 Redis
docker run -d --name redis -p 6379:6379 redis:7-alpine

# 或使用系统 Redis
sudo systemctl start redis
```

#### 步骤 2: 启动 Celery Worker

```bash
cd /home/admin/.openclaw/workspace/modelica-platform/backend

# 启动 Worker (执行任务)
celery -A app.celery worker --loglevel=info --pool=solo

# 后台运行
celery -A app.celery worker --loglevel=info --detach
```

#### 步骤 3: 启动 Celery Beat (定时调度器)

```bash
cd /home/admin/.openclaw/workspace/modelica-platform/backend

# 启动 Beat (触发定时任务)
celery -A app.celery beat --loglevel=info

# 后台运行
celery -A app.celery beat --loglevel=info --detach
```

#### 步骤 4: 启动 FastAPI 后端

```bash
cd /home/admin/.openclaw/workspace/modelica-platform/backend

# 启动 API
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

---

### 方式 3: 生产环境 (Supervisor)

#### 配置 Supervisor

```ini
# /etc/supervisor/conf.d/celery-worker.conf
[program:celery-worker]
command=/path/to/venv/bin/celery -A app.celery worker --loglevel=info
directory=/home/admin/.openclaw/workspace/modelica-platform/backend
user=admin
autostart=true
autorestart=true
stdout_logfile=/var/log/celery-worker.log
stderr_logfile=/var/log/celery-worker-error.log

# /etc/supervisor/conf.d/celery-beat.conf
[program:celery-beat]
command=/path/to/venv/bin/celery -A app.celery beat --loglevel=info
directory=/home/admin/.openclaw/workspace/modelica-platform/backend
user=admin
autostart=true
autorestart=true
stdout_logfile=/var/log/celery-beat.log
stderr_logfile=/var/log/celery-beat-error.log
```

#### 启动服务

```bash
# 重新加载配置
sudo supervisorctl reread
sudo supervisorctl update

# 启动服务
sudo supervisorctl start celery-worker
sudo supervisorctl start celery-beat

# 查看状态
sudo supervisorctl status
```

---

## 📊 任务监控

### 查看任务状态

```bash
# 查看活跃任务
celery -A app.celery inspect active

# 查看已注册任务
celery -A app.celery inspect registered

# 查看 Worker 统计
celery -A app.celery inspect stats

# 查看队列
celery -A app.celery inspect active_queues
```

### 查看任务日志

```bash
# Docker 方式
docker-compose logs -f celery-worker
docker-compose logs -f celery-beat

# 本地方式
tail -f /var/log/celery-worker.log
tail -f /var/log/celery-beat.log
```

### 使用 Flower 监控

```bash
# 启动 Flower
celery -A app.celery flower --port=5555

# 访问 http://localhost:5555
```

**Flower 功能**:
- 实时监控任务执行
- 查看任务历史
- Worker 状态监控
- 任务统计图表

---

## 🔧 任务管理

### 手动触发任务

```bash
# 手动触发文献检索
celery -A app.celery call app.tasks.scheduled_tasks.daily_paper_search

# 手动触发代码更新
celery -A app.celery call app.tasks.code_update.daily_code_update

# 手动触发实验运行
celery -A app.celery call app.tasks.scheduled_tasks.daily_experiment_run
```

### 通过 API 触发

```bash
# 触发文献检索
curl -X POST http://localhost:8000/api/v1/tasks/run \
  -H "Content-Type: application/json" \
  -d '{"task_name": "daily_paper_search"}'

# 触发代码更新
curl -X POST http://localhost:8000/api/v1/tasks/run \
  -H "Content-Type: application/json" \
  -d '{"task_name": "daily_code_update"}'
```

---

## 📝 修改任务配置

### 添加新任务

#### 1. 创建任务实现

```python
# backend/app/tasks/my_task.py
from celery import current_app

@current_app.task(bind=True)
def my_new_task(self):
    """我的新任务"""
    logger.info("执行新任务...")
    # 任务逻辑
    return {"status": "success"}
```

#### 2. 注册定时任务

```python
# backend/app/celery.py
celery_app.conf.beat_schedule = {
    # ... 现有任务
    
    # 新任务
    'my-new-task': {
        'task': 'app.tasks.my_task.my_new_task',
        'schedule': crontab(hour=12, minute=0),  # 每天 12:00
        'args': (),
    },
}
```

#### 3. 重启服务

```bash
# Docker 方式
docker-compose restart celery-beat celery-worker

# 本地方式
# 先停止
celery -A app.celery control shutdown

# 再启动
celery -A app.celery worker --loglevel=info --detach
celery -A app.celery beat --loglevel=info --detach
```

---

## 🐛 故障排查

### 任务不执行

**检查步骤**:

```bash
# 1. 检查 Celery Beat 是否运行
ps aux | grep celery-beat

# 2. 检查 Celery Worker 是否运行
ps aux | grep celery-worker

# 3. 查看 Beat 日志
tail -f /var/log/celery-beat.log

# 4. 查看 Worker 日志
tail -f /var/log/celery-worker.log

# 5. 检查 Redis 连接
redis-cli ping
```

**常见问题**:

1. **Beat 未启动**
   ```bash
   celery -A app.celery beat --loglevel=info --detach
   ```

2. **Worker 未启动**
   ```bash
   celery -A app.celery worker --loglevel=info --detach
   ```

3. **Redis 未运行**
   ```bash
   docker run -d --name redis -p 6379:6379 redis:7-alpine
   ```

---

### 任务执行失败

**检查步骤**:

```bash
# 查看错误日志
docker-compose logs celery-worker | grep ERROR

# 查看任务状态
celery -A app.celery inspect active

# 查看失败任务
celery -A app.celery inspect revoked
```

**解决方法**:

1. **查看任务日志**
   ```bash
   docker-compose logs -f celery-worker
   ```

2. **手动执行任务**
   ```bash
   celery -A app.celery call app.tasks.scheduled_tasks.daily_paper_search
   ```

3. **检查依赖**
   ```bash
   cd backend
   pip install -r requirements.txt
   ```

---

## 📋 快速启动清单

### Docker 方式 (推荐)

```bash
# 1. 进入目录
cd /home/admin/.openclaw/workspace/modelica-platform/docker

# 2. 启动所有服务
docker-compose up -d

# 3. 验证服务
docker-compose ps

# 应该看到:
# NAME                      STATUS
# backend                   Up
# redis                     Up
# celery-worker             Up
# celery-beat               Up
# frontend                  Up

# 4. 查看任务日志
docker-compose logs -f celery-worker celery-beat
```

### 本地方式

```bash
# 1. 启动 Redis
docker run -d --name redis -p 6379:6379 redis:7-alpine

# 2. 启动 Celery Worker
cd /home/admin/.openclaw/workspace/modelica-platform/backend
celery -A app.celery worker --loglevel=info --detach

# 3. 启动 Celery Beat
celery -A app.celery beat --loglevel=info --detach

# 4. 启动 FastAPI
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload

# 5. 验证
celery -A app.celery inspect active
```

---

## 📈 监控面板

### Flower (推荐)

```bash
# 启动 Flower
celery -A app.celery flower --port=5555

# 访问 http://localhost:5555
```

**功能**:
- ✅ 实时任务监控
- ✅ Worker 状态
- ✅ 任务历史
- ✅ 统计图表
- ✅ 任务撤销/重试

### Grafana + Prometheus

```yaml
# docker-compose.yml 添加
services:
  prometheus:
    image: prom/prometheus
    ports:
      - "9090:9090"
  
  grafana:
    image: grafana/grafana
    ports:
      - "3001:3000"
```

---

## 🔗 相关文档

| 文档 | 位置 |
|------|------|
| Celery 配置 | `backend/app/celery.py` |
| 任务实现 | `backend/app/tasks/` |
| Docker 配置 | `docker/docker-compose.yml` |
| 任务清单 | `.ai-workflow/docs/openclaw-all-tasks.md` |

---

*定时任务维护指南版本：v1.0*  
*最后更新：2026-03-23*
