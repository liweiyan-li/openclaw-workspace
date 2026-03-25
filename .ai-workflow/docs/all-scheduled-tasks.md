# 所有定时任务清单

**整理日期**: 2026-03-23  
**分类**: GitHub Actions / Celery / AI 工作流

---

## 📊 任务总览

| 类型 | 数量 | 频率 | 说明 |
|------|------|------|------|
| **GitHub Actions** | 1 | 每 3 天 | CICD 自动测试 |
| **Celery 任务** | 5 | 每日/每小时 | 后台任务调度 |
| **AI 工作流** | 3 | 每 3 天/每日 | 维护工作流 |
| **总计** | 9 | - | - |

---

## ⚙️ GitHub Actions 定时任务

### 1. Python CI 自动测试

**文件**: `.github/workflows/ci.yml`

**触发时间**:
```yaml
schedule:
  - cron: '0 0 */3 * *'  # 每 3 天 UTC 00:00
```

**北京时间**: 08:00 (UTC+8)

**执行内容**:
```yaml
✅ 代码检查 (Ruff/Black/MyPy)
✅ Python 测试 (3.9/3.10/3.11)
✅ 测试覆盖率 (Codecov)
✅ Docker 构建测试
✅ 前端测试和构建
✅ 安全扫描 (Safety)
```

**下次运行**: 2026-03-26 08:00

---

## 🕐 Celery 定时任务

**文件**: `backend/app/celery.py`

### 2. 每日文献检索

**配置**:
```python
'daily-paper-search': {
    'task': 'app.tasks.scheduled_tasks.daily_paper_search',
    'schedule': crontab(hour=9, minute=0),  # 每天 09:00
}
```

**执行内容**:
- 检索 arXiv 论文
- 检索 Semantic Scholar
- 筛选高价值论文
- 保存到文献库

**状态**: ⚠️ 已移除 (AI 助手工作流)

---

### 3. 每日实验运行

**配置**:
```python
'daily-experiment-run': {
    'task': 'app.tasks.scheduled_tasks.daily_experiment_run',
    'schedule': crontab(hour=2, minute=0),  # 每天 02:00
}
```

**执行内容**:
- 运行对比实验
- 保存实验结果
- 生成对比报告

**状态**: ⚠️ 已移除 (AI 助手工作流)

---

### 4. 性能监控

**配置**:
```python
'performance-monitoring': {
    'task': 'app.tasks.scheduled_tasks.performance_monitoring',
    'schedule': crontab(minute=0, hour='*/4'),  # 每 4 小时
}
```

**执行内容**:
- 收集 CPU/内存/磁盘使用率
- 收集 API 延迟
- 检查阈值告警

**状态**: ✅ 保留 (项目功能)

---

### 5. 每日数据备份

**配置**:
```python
'daily-backup': {
    'task': 'app.tasks.scheduled_tasks.daily_backup',
    'schedule': crontab(hour=3, minute=0),  # 每天 03:00
}
```

**执行内容**:
- 备份数据库
- 备份实验结果
- 清理旧备份 (保留 7 天)

**状态**: ✅ 保留 (项目功能)

---

### 6. 周报生成

**配置**:
```python
'weekly-report': {
    'task': 'app.tasks.scheduled_tasks.weekly_report',
    'schedule': crontab(hour=8, minute=0, day_of_week=1),  # 每周一 08:00
}
```

**执行内容**:
- 收集上周数据
- 生成周报
- 发送通知

**状态**: ⚠️ 已移除 (AI 助手工作流)

---

### 7. 健康检查

**配置**:
```python
'health-check': {
    'task': 'app.tasks.scheduled_tasks.health_check',
    'schedule': crontab(minute=0),  # 每小时
}
```

**执行内容**:
- 检查 API 健康
- 检查数据库健康
- 检查 Redis 健康
- 检查 Celery 健康
- 检查磁盘空间

**状态**: ✅ 保留 (项目功能)

---

## 🤖 AI 工作流定时任务

**位置**: `.ai-workflow/maintenance/schedule.md`

### 8. 代码整理和维护

**频率**: 每 3 天一次

**执行内容**:
```bash
✅ 运行 Ruff 检查
✅ 运行 Black 格式化
✅ 运行 MyPy 类型检查
✅ 运行完整测试套件
✅ 清理无用代码
✅ 更新依赖
✅ 更新文档
```

**下次执行**: 2026-03-26

**记录位置**: `.ai-workflow/maintenance/code-cleanup.md`

---

### 9. 每日工作日志

**频率**: 每日

**执行内容**:
```markdown
✅ 记录当日工作
✅ 跟踪 CICD 状态
✅ 记录问题和解决
✅ 制定明日计划
```

**记录位置**: `.ai-workflow/daily-logs/YYYY-MM-DD.md`

---

### 10. 周工作总结

**频率**: 每周

**执行内容**:
```markdown
✅ 周工作汇总
✅ 项目进度报告
✅ 代码质量审查
✅ 安全扫描
✅ 性能分析
```

**记录位置**: `.ai-workflow/daily-logs/weekly-summary-YYYY-MM-DD.md`

---

## 📅 定时任务日程表

### 每日任务

| 时间 (北京) | 任务 | 类型 | 状态 |
|------------|------|------|------|
| 08:00 | GitHub Actions CI | GitHub | ✅ 每 3 天 |
| 09:00 | 文献检索 | Celery | ❌ 已移除 |
| 每小时 | 健康检查 | Celery | ✅ 运行中 |
| 每 4 小时 | 性能监控 | Celery | ✅ 运行中 |

### 每周任务

| 时间 | 任务 | 类型 | 状态 |
|------|------|------|------|
| 周一 08:00 | 周报生成 | Celery | ❌ 已移除 |
| 周日 | 周工作总结 | AI 工作流 | ✅ 运行中 |

### 定期任务

| 周期 | 任务 | 类型 | 下次执行 |
|------|------|------|----------|
| 每 3 天 | 代码整理维护 | AI 工作流 | 2026-03-26 |
| 每 3 天 | GitHub CI 测试 | GitHub | 2026-03-26 |

---

## 📊 任务状态汇总

### 运行中 (✅)

| 任务 | 频率 | 说明 |
|------|------|------|
| GitHub Actions CI | 每 3 天 | CICD 自动测试 |
| 性能监控 | 每 4 小时 | 系统性能监控 |
| 数据备份 | 每天 03:00 | 数据备份 |
| 健康检查 | 每小时 | 系统健康检查 |
| 代码维护 | 每 3 天 | AI 工作流维护 |
| 工作日志 | 每日 | AI 工作日志 |

### 已移除 (❌)

| 任务 | 原频率 | 移除原因 |
|------|--------|----------|
| 文献检索 | 每天 09:00 | AI 助手工作流 |
| 实验运行 | 每天 02:00 | AI 助手工作流 |
| 周报生成 | 每周一 08:00 | AI 助手工作流 |

---

## 🔧 管理命令

### GitHub Actions

```bash
# 查看工作流
gh workflow list

# 查看运行
gh run list

# 手动触发
gh workflow run ci.yml

# 查看日志
gh run view <run-id> --log
```

### Celery 任务

```bash
# 查看任务状态
celery -A app.celery inspect active

# 查看已注册任务
celery -A app.celery inspect registered

# 查看统计
celery -A app.celery inspect stats
```

### AI 工作流

```bash
# 查看维护计划
cat .ai-workflow/maintenance/schedule.md

# 查看工作日志
cat .ai-workflow/daily-logs/YYYY-MM-DD.md

# 查看 CICD 指南
cat .ai-workflow/docs/cicd-guide.md
```

---

## 📈 监控指标

### GitHub Actions

| 指标 | 目标 | 监控 |
|------|------|------|
| 运行成功率 | 100% | GitHub Actions |
| 平均运行时间 | <10 分钟 | GitHub Actions |
| 测试覆盖率 | >80% | Codecov |

### Celery 任务

| 指标 | 目标 | 监控 |
|------|------|------|
| 任务执行率 | 100% | Celery Flower |
| 任务失败率 | <1% | Celery Flower |
| 平均执行时间 | <5 分钟 | Celery Flower |

### AI 工作流

| 指标 | 目标 | 监控 |
|------|------|------|
| 维护执行率 | 100% | 工作日志 |
| 代码质量 | A 级 | Ruff/Black |
| 文档完整度 | 100% | 文档检查 |

---

## 📝 下次执行时间

| 任务 | 下次执行时间 | 时区 |
|------|-------------|------|
| GitHub Actions CI | 2026-03-26 00:00 | UTC |
| GitHub Actions CI | 2026-03-26 08:00 | 北京 |
| 性能监控 | 每 4 小时 | UTC |
| 健康检查 | 每小时 | UTC |
| 数据备份 | 每天 03:00 | UTC |
| 代码维护 | 2026-03-26 | 任意时间 |

---

## 🔗 相关文档

- [GitHub Actions 配置](modelica-platform/.github/workflows/ci.yml)
- [Celery 配置](modelica-platform/backend/app/celery.py)
- [AI 工作流配置](.ai-workflow/README.md)
- [维护计划](.ai-workflow/maintenance/schedule.md)
- [CICD 指南](.ai-workflow/docs/cicd-guide.md)

---

*定时任务清单版本：v1.0*  
*最后更新：2026-03-23 18:50*
