# 工作区整体规划与维护方案

**版本**: v1.0  
**日期**: 2026-03-25  
**目标**: 建立可持续、长期、规范的项目维护体系

---

## 📁 工作区结构优化

### 当前问题

1. **目录混乱**: 133 个 Markdown 文件分散各处
2. **命名不一**: 中英文混用，无统一规范
3. **重复内容**: 相似文档多处存在
4. **缺乏索引**: 没有统一的导航和说明

### 优化方案

```
workspace/
├── .git/                      # Git 版本控制
├── .github/                   # GitHub 配置 (新建)
│   ├── workflows/             # CI/CD
│   └── ISSUE_TEMPLATE/        # Issue 模板
│
├── modelica-platform/         # 主项目仓库
│   ├── backend/               # FastAPI 后端
│   ├── frontend/              # React 前端
│   ├── docker/                # Docker 配置
│   ├── docs/                  # 项目文档
│   ├── tests/                 # 测试 (新建)
│   ├── experiments/           # 实验 (新建)
│   └── README.md
│
├── thesis/                    # 毕业论文 (重命名)
│   ├── chapters/              # 论文章节
│   ├── references/            # 参考文献
│   ├── figures/               # 图表
│   ├── data/                  # 数据
│   ├── logs/                  # 写作日志
│   └── README.md
│
├── research/                  # 研究资料 (新建)
│   ├── papers/                # 收集的论文
│   ├── notes/                 # 文献笔记
│   ├── datasets/              # 数据集
│   └── experiments/           # 实验记录
│
├── docs/                      # 通用文档 (新建)
│   ├── guides/                # 指南
│   ├── standards/             # 规范
│   └── templates/             # 模板
│
├── memory/                    # 会话记忆
├── config/                    # 配置文件
└── WORKSPACE_PLAN.md          # 本文件
```

---

## 📝 文档规范

### 命名规范

**文件名**:
- 英文小写，连字符分隔：`file-name.md`
- 中文文档：`中文名称.md` (仅限面向中文用户的文档)
- 日期格式：`YYYY-MM-DD`

**目录名**:
- 英文小写，连字符分隔
- 简洁明了，反映内容

### 文档结构

**标准模板**:
```markdown
# 标题

**元信息**:
- 版本：v1.0
- 日期：2026-03-25
- 作者：xxx
- 状态：草稿/审核中/已发布

## 概述

[简短说明]

## 目录

1. [章节 1](#章节 1)
2. [章节 2](#章节 2)

## 正文

[内容]

## 参考文献

[引用]

## 更新日志

- 2026-03-25: 初始版本
```

### 文档分类

| 类别 | 位置 | 说明 |
|------|------|------|
| 项目文档 | `modelica-platform/docs/` | 项目相关 |
| 论文文档 | `thesis/` | 毕业论文 |
| 研究文档 | `research/` | 研究资料 |
| 通用文档 | `docs/` | 跨项目文档 |
| 临时文档 | `memory/` | 会话记忆 |

---

## 🔬 研究规范

### 文献管理

**工具**: Zotero + Markdown 笔记

**流程**:
1. 收集论文 → `research/papers/`
2. 阅读笔记 → `research/notes/`
3. 提取方法 → `research/methods/`
4. 实验验证 → `research/experiments/`

**笔记模板**:
```markdown
# 文献笔记：[论文标题]

## 元信息
- 作者：
- 会议/期刊：
- 年份：
- 链接：
- 引用：[BibTeX]

## 研究问题

## 核心方法

## 实验结果

## 启发与应用

## 批判性思考
```

### 实验规范

**实验设计**:
1. 明确假设
2. 设计对照
3. 选择指标
4. 准备数据
5. 执行实验
6. 分析结果
7. 记录结论

**实验记录模板**:
```markdown
# 实验：[名称]

## 假设

## 设置
- 数据集：
- 模型：
- 参数：

## 结果

## 分析

## 结论

## 后续改进
```

---

## 💻 代码规范

### 项目结构

```
modelica-platform/
├── backend/
│   ├── app/
│   │   ├── __init__.py
│   │   ├── main.py
│   │   ├── core/          # 核心配置
│   │   ├── api/           # API 路由
│   │   ├── models/        # 数据模型
│   │   ├── services/      # 业务逻辑
│   │   ├── search/        # 搜索模块
│   │   ├── modeling/      # 建模模块
│   │   └── agent/         # LLM Agent
│   ├── tests/             # 测试
│   └── requirements.txt
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   └── services/
│   └── package.json
│
├── tests/                 # 集成测试
├── experiments/           # 实验脚本
├── data/                  # 数据
│   ├── raw/               # 原始数据
│   ├── processed/         # 处理后的数据
│   └── splits/            # 数据集划分
│
└── docs/                  # 文档
```

### 代码质量

**工具链**:
- Python: ruff + black + mypy
- TypeScript: eslint + prettier
- 测试：pytest + vitest

**CI/CD**:
```yaml
# .github/workflows/ci.yml
name: CI

on: [push, pull_request]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Lint
        run: |
          pip install ruff black mypy
          ruff check backend/
          black --check backend/
  
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Test
        run: |
          pip install pytest pytest-cov
          pytest backend/tests/ -v --cov=backend/app
```

---

## 📊 数据集规范

### 数据集设计

**Modelica 知识图谱**:
```
数据集名称：Modelica-KG
版本：v1.0
规模：5,480 节点，1,719 边
来源：Modelica Standard Library v4.1.0
格式：JSON + RDF
许可：MIT
```

**数据划分**:
- 训练集：70%
- 验证集：15%
- 测试集：15%

**评估基准**:
```python
class ModelicaBench:
    """Modelica 评估基准"""
    
    tasks = {
        'text_search': 200,      # 文搜图
        'graph_search': 100,     # 图搜图
        'component_rec': 150,    # 组件推荐
        'code_gen': 50,          # 代码生成
    }
    
    metrics = {
        'retrieval': ['recall@k', 'precision@k', 'mrr'],
        'generation': ['exact_match', 'bleu', 'executable'],
    }
```

---

## 📅 维护计划

### 日常维护

| 频率 | 任务 | 负责人 |
|------|------|--------|
| 每日 | 代码提交、日志记录 | AI |
| 每周 | 文档更新、问题清理 | AI |
| 每月 | 依赖更新、性能评估 | AI + 人工 |
| 每季度 | 架构审查、技术债务 | AI + 人工 |

### 版本管理

**语义化版本**:
```
MAJOR.MINOR.PATCH
  │      │      │
  │      │      └─ Bug 修复
  │      └──────── 新功能 (向后兼容)
  └─────────────── 重大变更 (不向后兼容)
```

**发布流程**:
1. 创建 release 分支
2. 更新版本号
3. 更新 CHANGELOG
4. 测试验证
5. 合并到 main
6. 打标签
7. 发布

---

## 🎯 长期目标

### 项目目标

1. **学术目标**
   - 完成毕业论文 (2026-06)
   - 发表 1-2 篇论文
   - 开源项目

2. **技术目标**
   - Recall@10 ≥ 90%
   - 代码生成成功率 ≥ 90%
   - 响应时间 < 100ms

3. **工程目标**
   - 测试覆盖率 ≥ 80%
   - 文档完整度 ≥ 90%
   - CI/CD 自动化

### 可持续性

**知识传承**:
- 详细文档
- 代码注释
- 示例代码
- 教程指南

**自动化**:
- CI/CD 流水线
- 自动化测试
- 自动化部署
- 自动化监控

---

## ✅ 立即行动

### 阶段 1 (本周)

- [ ] 整理工作区目录
- [ ] 建立文档规范
- [ ] 创建必要模板
- [ ] 清理重复文件

### 阶段 2 (下周)

- [ ] 完善代码结构
- [ ] 建立测试框架
- [ ] 设计评估基准
- [ ] 准备数据集

### 阶段 3 (本月)

- [ ] 实施优化方案
- [ ] 执行系统实验
- [ ] 撰写论文章节
- [ ] 准备论文投稿

---

*规划版本：v1.0*  
*创建日期：2026-03-25*  
*下次审查：2026-04-01*
