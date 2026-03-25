# AI 助手工作流配置

**创建日期**: 2026-03-23  
**目的**: 记录 AI 助手的项目维护工作流，与项目仓库分离

---

## 📋 工作流说明

### 工作流内容 (AI 助手职责)

这些是 AI 助手的日常工作，**不上传到项目仓库**：

1. **每日工作记录**
   - 工作日志
   - 进度跟踪
   - 问题记录

2. **CICD 维护**
   - GitHub Actions 配置
   - 测试运行监控
   - 构建状态跟踪

3. **定期维护**
   - 每 3 天代码整理
   - 无用代码清理
   - 文档更新

4. **项目文档维护**
   - 技术文档更新
   - API 文档同步
   - 变更日志记录

---

## 📁 目录结构

```
.ai-workflow/
├── cicd/                  # CICD 配置和记录
│   ├── workflows/         # GitHub Actions 配置
│   ├── logs/              # 构建日志
│   └── status.md          # 状态跟踪
├── daily-logs/            # 每日工作日志
│   ├── 2026-03-23.md
│   └── ...
├── maintenance/           # 定期维护
│   ├── code-cleanup.md    # 代码清理记录
│   ├── refactoring.md     # 重构记录
│   └── schedule.md        # 维护计划
└── docs/                  # 工作流文档
    ├── workflow-guide.md  # 工作流指南
    └── checklists.md      # 检查清单
```

---

## 🔄 CICD 流程

### GitHub Actions 工作流

```yaml
# .github/workflows/ci.yml
name: Python CI

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main, develop ]

jobs:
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
    
    - name: Lint with ruff
      run: |
        ruff check backend/app/
    
    - name: Test with pytest
      run: |
        pytest backend/ -v --cov=app --cov-report=xml
    
    - name: Upload coverage
      uses: codecov/codecov-action@v3

  build-docker:
    runs-on: ubuntu-latest
    needs: test
    
    steps:
    - uses: actions/checkout@v4
    
    - name: Build Docker images
      run: |
        cd docker
        docker-compose build

  deploy-docs:
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    needs: test
    
    steps:
    - uses: actions/checkout@v4
    
    - name: Deploy documentation
      run: |
        echo "Deploying documentation..."
```

---

## 📅 维护计划

### 每日任务

- [ ] 检查工作流状态
- [ ] 记录工作日志
- [ ] 监控 CICD 运行
- [ ] 更新进度跟踪

### 每 3 天任务

- [ ] 代码整理和维护
- [ ] 清理无用代码
- [ ] 更新技术文档
- [ ] 检查依赖更新
- [ ] 运行完整测试套件

### 每周任务

- [ ] 周工作总结
- [ ] 项目进度报告
- [ ] 代码质量审查
- [ ] 安全扫描
- [ ] 性能分析

---

## 🧹 代码清理流程

### 清理步骤

1. **识别无用代码**
   ```bash
   # 查找未使用的导入
   ruff check backend/app/ --select=F401
   
   # 查找未使用的变量
   ruff check backend/app/ --select=F841
   
   # 查找复杂代码
   ruff check backend/app/ --select=C901
   ```

2. **清理测试**
   ```bash
   # 运行测试覆盖率
   pytest --cov=app --cov-report=html
   
   # 查看未覆盖的代码
   open htmlcov/index.html
   ```

3. **文档同步**
   ```bash
   # 检查文档更新
   git diff docs/
   
   # 更新 API 文档
   python -m pydoc_markdown
   ```

4. **提交清理**
   ```bash
   git add -A
   git commit -m "chore: 代码清理和维护
   
   - 移除未使用的导入
   - 修复代码格式
   - 更新文档
   - 优化性能"
   ```

---

## 📊 状态跟踪

### CICD 状态

| 工作流 | 状态 | 最后运行 |
|--------|------|----------|
| Python CI | ✅ 运行中 | 2026-03-23 |
| Docker Build | ✅ 运行中 | 2026-03-23 |
| Docs Deploy | ✅ 运行中 | 2026-03-23 |

### 维护记录

| 日期 | 类型 | 说明 |
|------|------|------|
| 2026-03-23 | 初始化 | 建立工作流配置 |
| 2026-03-26 | 代码清理 | 第一次定期维护 |
| 2026-03-29 | 代码清理 | 第二次定期维护 |

---

## 🔧 工具配置

### Ruff 配置

```toml
# pyproject.toml
[tool.ruff]
line-length = 100
target-version = "py39"

select = [
    "E",   # pycodestyle errors
    "W",   # pycodestyle warnings
    "F",   # pyflakes
    "I",   # isort
    "B",   # flake8-bugbear
    "C4",  # flake8-comprehensions
    "UP",  # pyupgrade
]

ignore = [
    "E501",  # line too long
    "B008",  # function calls in defaults
]
```

### Pytest 配置

```ini
# pytest.ini
[pytest]
testpaths = tests
python_files = test_*.py
python_functions = test_*
addopts = 
    -v
    --tb=short
    --cov=app
    --cov-report=term-missing
    --cov-report=html
    --cov-report=xml
```

---

## 📝 工作日志模板

```markdown
# 工作日志 - YYYY-MM-DD

## ✅ 完成的任务

1. 
2. 
3. 

## 🐛 遇到的问题

1. 
   - 原因:
   - 解决:

## 📊 CICD 状态

- Python CI: ✅/❌
- Docker Build: ✅/❌
- Tests: ✅/❌

## 📋 明日计划

1. 
2. 
3. 
```

---

## 🔗 相关链接

- [GitHub Actions 文档](https://docs.github.com/en/actions)
- [Ruff 文档](https://beta.ruff.rs/docs/)
- [Pytest 文档](https://docs.pytest.org/)
- [Codecov 文档](https://docs.codecov.com/)

---

*工作流配置版本：v1.0*  
*最后更新：2026-03-23*
