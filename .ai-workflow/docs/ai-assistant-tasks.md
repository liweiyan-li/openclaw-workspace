# AI 助手定时任务清单

**更新日期**: 2026-03-23  
**说明**: 这些是 AI 助手的工作任务，不是项目功能

---

## 📋 任务分类

| 类别 | 数量 | 频率 | 说明 |
|------|------|------|------|
| **GitHub Actions** | 1 | 每 3 天 | CICD 自动测试 (项目 CI/CD) |
| **AI 工作流** | 4 | 每日/每 3 天 | AI 助手工作任务 (本地) |
| **总计** | **5** | - | AI 助手管理 |

---

## ⚠️ 重要说明

**项目系统不再包含定时任务功能**！

- ❌ Celery 定时任务已移除
- ❌ 项目代码中无定时任务
- ✅ GitHub Actions 保留 (项目 CI/CD)
- ✅ AI 工作流任务在本地执行 (AI 助手工作)

**AI 助手工作任务**记录在 `.ai-workflow/` 目录，**不上传到项目仓库**。

---

## ⚙️ GitHub Actions 定时任务

### 1. Python CI 自动测试

**频率**: 每 3 天  
**时间**: UTC 00:00 (北京 08:00)  
**下次执行**: 2026-03-26 08:00

**执行内容**:
```yaml
✅ 代码检查 (Ruff/Black/MyPy)
✅ Python 测试 (3.9/3.10/3.11)
✅ 测试覆盖率 (Codecov)
✅ Docker 构建测试
✅ 前端测试和构建
✅ 安全扫描 (Safety)
```

**配置文件**: `.github/workflows/ci.yml`

**监控方式**:
```bash
# 查看运行状态
gh run list

# 查看日志
gh run view <run-id> --log
```

---

## 🤖 AI 助手工作流任务

这些是**我（AI 助手）的日常工作**，记录在 `.ai-workflow/` 目录

### 2. 代码整理和维护

**频率**: 每 3 天  
**下次执行**: 2026-03-26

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

**记录位置**: `.ai-workflow/maintenance/schedule.md`

**工作流**:
```bash
# 1. 创建维护分支
git checkout -b maintenance/YYYYMMDD

# 2. 运行检查
ruff check backend/app/
black --check backend/app/
pytest backend/ -v --cov=app

# 3. 清理代码
ruff check backend/app/ --fix

# 4. 提交维护
git commit -m "chore: 代码维护 (YYYY-MM-DD)"

# 5. 创建 PR
gh pr create --base develop --head maintenance/YYYYMMDD
```

---

### 3. 每日工作日志

**频率**: 每日  
**时间**: 工作结束时

**执行内容**:
```markdown
✅ 记录当日工作
✅ 跟踪 CICD 状态
✅ 记录问题和解决
✅ 制定明日计划
```

**记录位置**: `.ai-workflow/daily-logs/YYYY-MM-DD.md`

**日志模板**:
```markdown
# 工作日志 - YYYY-MM-DD

## ✅ 完成的任务
1. 
2. 
3. 

## 📊 CICD 状态
- Python CI: ✅/❌
- Docker Build: ✅/❌

## 🐛 遇到的问题
1. 
   - 原因:
   - 解决:

## 📋 明日计划
1. 
2. 
3. 
```

---

### 4. 周工作总结

**频率**: 每周  
**时间**: 周日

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

### 5. 项目文档维护

**频率**: 持续  
**时间**: 随时

**执行内容**:
```markdown
✅ 更新技术文档
✅ 同步 API 文档
✅ 维护变更日志
✅ 更新 README
```

**记录位置**: `.ai-workflow/docs/`

---

## 📅 执行日程表

### 每日执行

| 时间 | 任务 | 记录位置 |
|------|------|----------|
| 工作结束时 | 每日工作日志 | `daily-logs/YYYY-MM-DD.md` |
| 随时 | 项目文档维护 | `docs/` |

### 每 3 天执行

| 时间 | 任务 | 下次执行 |
|------|------|----------|
| 08:00 | GitHub CI | 2026-03-26 |
| 任意时间 | 代码维护 | 2026-03-26 |

### 每周执行

| 时间 | 任务 | 下次执行 |
|------|------|----------|
| 周日 | 周工作总结 | 2026-03-29 |

---

## 📊 任务状态

| 任务 | 状态 | 最后执行 | 下次执行 |
|------|------|----------|----------|
| GitHub CI | ✅ 自动 | - | 2026-03-26 08:00 |
| 代码维护 | ⚪ 待执行 | - | 2026-03-26 |
| 工作日志 | ✅ 进行中 | 2026-03-23 | 每日 |
| 周总结 | ⚪ 待执行 | - | 2026-03-29 |
| 文档维护 | ✅ 进行中 | 2026-03-23 | 持续 |

---

## 📁 工作流目录结构

```
.ai-workflow/                     # AI 助手工作流 (本地)
├── README.md                     # 工作流说明
├── task-management.md            # 任务管理
├── daily-logs/
│   ├── 2026-03-23.md            # 今日工作日志
│   └── weekly-summary-*.md      # 周总结
├── maintenance/
│   └── schedule.md              # 维护计划 (每 3 天)
└── docs/
    ├── all-scheduled-tasks.md   # 所有定时任务
    ├── cicd-guide.md            # CICD 指南
    ├── openclaw-all-tasks.md    # OpenClaw 任务
    ├── task-maintenance-guide.md # 维护指南
    ├── task-quick-start.md      # 快速启动
    └── CODE_STRUCTURE.md        # 代码结构
```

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

### 代码维护

```bash
# 运行代码检查
cd /home/admin/.openclaw/workspace/modelica-platform
ruff check backend/app/
black --check backend/app/
pytest backend/ -v --cov=app

# 清理代码
ruff check backend/app/ --fix
black backend/app/

# 提交维护
git add -A
git commit -m "chore: 代码维护 ($(date +%Y-%m-%d))"
git push origin develop
```

---

## 📝 执行记录

### 今日完成 (2026-03-23)

- ✅ CICD 流程搭建
- ✅ 工作流配置
- ✅ 维护计划制定
- ✅ 文档编写
- ✅ 代码推送

### 下次维护 (2026-03-26)

- [ ] 运行代码质量检查
- [ ] 清理无用代码
- [ ] 更新依赖
- [ ] 运行完整测试
- [ ] 更新文档

---

## 📈 统计指标

### 工作日志

| 指标 | 目标 | 当前 |
|------|------|------|
| 日志完整度 | 100% | ✅ |
| 问题记录 | 每日 | ✅ |
| 计划制定 | 每日 | ✅ |

### 代码维护

| 指标 | 目标 | 当前 |
|------|------|------|
| 维护频率 | 每 3 天 | ⚪ 待开始 |
| 代码质量 | A 级 | ✅ |
| 测试覆盖率 | >80% | ⚪ 待测试 |

---

## ⚠️ 重要说明

### 与项目功能的区别

**AI 助手任务**:
- ✅ 代码维护 (每 3 天)
- ✅ 工作日志 (每日)
- ✅ 周总结 (每周)
- ✅ 文档维护 (持续)
- ✅ GitHub CI 监控 (每 3 天)

**项目功能**:
- ❌ 文献检索 (已移除)
- ❌ 实验运行 (已移除)
- ❌ 代码更新 (已移除)
- ❌ 周报生成 (已移除)
- ❌ 健康检查 (已移除)

**项目系统不再包含定时任务功能**，所有 Celery 配置已移除。

---

## 🔗 相关文档

| 文档 | 位置 |
|------|------|
| 工作流说明 | `.ai-workflow/README.md` |
| 任务管理 | `.ai-workflow/task-management.md` |
| 维护计划 | `.ai-workflow/maintenance/schedule.md` |
| CICD 指南 | `.ai-workflow/docs/cicd-guide.md` |
| 维护指南 | `.ai-workflow/docs/task-maintenance-guide.md` |

---

*AI 助手定时任务清单版本：v2.0*  
*最后更新：2026-03-23*
