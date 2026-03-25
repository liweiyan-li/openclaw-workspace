# CICD 配置指南

**版本**: v1.0  
**更新日期**: 2026-03-23

---

## 📋 工作流说明

### CI/CD 流程

```
推送代码
  ↓
代码检查 (Ruff/Black/MyPy)
  ↓
单元测试 (Python 3.9/3.10/3.11)
  ↓
测试覆盖率 (Codecov)
  ↓
Docker 构建测试
  ↓
前端测试和构建
  ↓
安全扫描
  ↓
文档部署 (仅 main 分支)
```

---

## 🔧 工作流配置

### Python CI

**触发条件**:
- Push 到 main/develop 分支
- Pull Request
- 每 3 天定时运行
- 手动触发

**工作流**:
```yaml
name: Python CI

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main, develop ]
  schedule:
    - cron: '0 0 */3 * *'  # 每 3 天
  workflow_dispatch:
```

---

## 📊 工作流列表

| 工作流 | 文件 | 说明 | 频率 |
|--------|------|------|------|
| **Python CI** | ci.yml | Python 测试和 lint | 每次推送 + 每 3 天 |
| **Docker Build** | ci.yml | Docker 镜像构建 | 每次推送 |
| **Frontend Test** | ci.yml | 前端测试和构建 | 每次推送 |
| **Security Scan** | ci.yml | 依赖安全扫描 | 每次推送 |
| **Docs Deploy** | ci.yml | 文档部署 | main 分支推送 |

---

## 🧪 测试配置

### Python 测试

```yaml
test:
  runs-on: ubuntu-latest
  strategy:
    matrix:
      python-version: ["3.9", "3.10", "3.11"]
  
  steps:
  - uses: actions/checkout@v4
  
  - name: Set up Python
    uses: actions/setup-python@v5
    with:
      python-version: ${{ matrix.python-version }}
  
  - name: Install dependencies
    run: |
      pip install -r backend/requirements.txt
  
  - name: Test with pytest
    run: |
      pytest backend/ -v --cov=backend/app --cov-report=xml
```

### 前端测试

```yaml
frontend-test:
  runs-on: ubuntu-latest
  
  steps:
  - uses: actions/checkout@v4
  
  - name: Set up Node
    uses: actions/setup-node@v4
    with:
      node-version: '20'
  
  - name: Install dependencies
    run: cd frontend && npm ci
  
  - name: Run tests
    run: cd frontend && npm test
```

---

## 📈 覆盖率报告

### Codecov 配置

```yaml
- name: Upload coverage to Codecov
  uses: codecov/codecov-action@v3
  with:
    file: ./coverage.xml
    flags: unittests
    name: codecov-umbrella
```

### 覆盖率目标

| 模块 | 目标 | 当前 |
|------|------|------|
| 后端核心 | >90% | 待测试 |
| API 端点 | >85% | 待测试 |
| Agent | >80% | 待测试 |

---

## 🔒 安全扫描

### Safety 检查

```yaml
security-scan:
  steps:
  - name: Install safety
    run: pip install safety
  
  - name: Check dependencies
    run: safety check -r backend/requirements.txt
```

### 检查内容

- 依赖漏洞
- 已知安全问题
- 版本过期提醒

---

## 📦 Docker 构建

### 构建配置

```yaml
build-docker:
  steps:
  - name: Set up Docker Buildx
    uses: docker/setup-buildx-action@v3
  
  - name: Build Docker images
    run: cd docker && docker-compose build
  
  - name: Test Docker containers
    run: |
      docker-compose up -d
      sleep 10
      docker-compose ps
```

### 多阶段构建

```dockerfile
# 构建阶段
FROM python:3.11-slim as builder
RUN pip install --user --no-cache-dir -r requirements.txt

# 运行阶段
FROM python:3.11-slim
COPY --from=builder /root/.local /root/.local
```

---

## 📝 工作流状态

### 查看状态

```bash
# 查看工作流运行
gh run list

# 查看特定工作流
gh run list --workflow ci.yml

# 查看日志
gh run view <run-id> --log
```

### 状态徽章

```markdown
[![Python CI](https://github.com/liweiyan-li/modelica-graphrag-platform/actions/workflows/ci.yml/badge.svg)](https://github.com/liweiyan-li/modelica-graphrag-platform/actions/workflows/ci.yml)
```

---

## 🔧 手动触发

### GitHub CLI

```bash
# 触发工作流
gh workflow run ci.yml

# 触发特定分支
gh workflow run ci.yml --ref develop
```

### GitHub 界面

1. 访问 Actions 标签
2. 选择工作流
3. 点击 "Run workflow"
4. 选择分支
5. 点击 "Run workflow"

---

## 📊 维护计划

### 每 3 天自动运行

```yaml
schedule:
  - cron: '0 0 */3 * *'  # UTC 时间 00:00
```

**北京时间**: 08:00

**运行内容**:
- 完整测试套件
- 代码质量检查
- 安全扫描
- Docker 构建测试

### 维护日志

每次自动运行后，在 `.ai-workflow/maintenance/` 记录：

```markdown
# 维护日志 - YYYY-MM-DD

## CICD 状态
- Python CI: ✅/❌
- Docker Build: ✅/❌
- Security Scan: ✅/❌

## 发现的问题
1. 

## 修复内容
1. 
```

---

## 🐛 故障排查

### 工作流失败

**检查步骤**:
1. 查看运行日志
2. 检查错误信息
3. 本地复现问题
4. 修复并重新推送

**常用命令**:
```bash
# 查看运行列表
gh run list

# 查看运行详情
gh run view <run-id>

# 下载日志
gh run view <run-id> --log
```

### 测试失败

**排查流程**:
```bash
# 本地运行测试
pytest backend/ -v

# 查看覆盖率
pytest --cov=app --cov-report=html
open htmlcov/index.html

# 检查代码质量
ruff check backend/app/
black --check backend/app/
```

---

## 📈 性能优化

### 缓存依赖

```yaml
- name: Cache pip dependencies
  uses: actions/cache@v3
  with:
    paths: ~/.cache/pip
    key: ${{ runner.os }}-pip-${{ hashFiles('**/requirements.txt') }}
    restore-keys: |
      ${{ runner.os }}-pip-
```

### 并行执行

```yaml
# 多个作业并行运行
jobs:
  test-python:
    ...
  
  test-frontend:
    ...
  
  build-docker:
    needs: test-python
    ...
```

---

## 🔗 相关资源

- [GitHub Actions 文档](https://docs.github.com/en/actions)
- [Codecov 文档](https://docs.codecov.com/)
- [pytest 文档](https://docs.pytest.org/)
- [Ruff 文档](https://beta.ruff.rs/docs/)

---

*CICD 配置指南版本：v1.0*  
*最后更新：2026-03-23*
