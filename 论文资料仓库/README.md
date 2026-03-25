# 论文资料仓库

**项目**: Modelica-GraphRAG-Agent 毕业论文  
**学生**: 李维研  
**创建日期**: 2026-03-25  
**更新日期**: 2026-03-25  

---

## 📁 目录结构

```
论文资料仓库/
├── README.md              # 本文件
├── 文献/                  # 收集的论文文献
│   ├── 必读文献.md        # 核心文献列表
│   └── 文献笔记/          # 文献阅读笔记
├── 数据集/                # 实验数据集
│   ├── Modelica-MSL/      # Modelica 标准库数据
│   ├── Simscape/          # Simscape 数据
│   └── 实验配置/          # 实验数据集配置
├── 实验数据/              # 实验结果数据
│   ├── 文搜图实验/
│   ├── 图搜图实验/
│   ├── 组件推荐实验/
│   └── 代码生成实验/
├── 图表/                  # 论文图表素材
│   ├── 架构图/
│   ├── 流程图/
│   ├── 结果图/
│   └── 表格/
├── 代码片段/              # 可复用的代码片段
│   ├── 数据处理/
│   ├── 算法实现/
│   └── 可视化/
└── 笔记/                  # 研究笔记
    ├── 周记/
    ├── 会议纪要/
    └── 灵感记录/
```

---

## 📚 文献管理

### 必读文献 (10 篇)

| # | 标题 | 会议/期刊 | 年份 | 重要性 | 状态 |
|---|------|----------|------|--------|------|
| 1 | GraphRAG: Retrieval-Augmented Generation with Knowledge Graph | arXiv | 2024 | ⭐⭐⭐ | 📖 阅读中 |
| 2 | Graph Neural Networks for Knowledge Graph Completion | AAAI | 2023 | ⭐⭐⭐ | ☑️ 已完成 |
| 3 | Large Language Models for Code Generation: A Survey | ACM Computing Surveys | 2024 | ⭐⭐ | 📖 阅读中 |
| 4 | Modelica Language Specification v4.1.0 | Modelica Association | 2025 | ⭐⭐⭐ | ☑️ 已完成 |
| 5 | Semantic Search over Knowledge Graphs | WWW | 2023 | ⭐⭐ | ⬜ 待阅读 |
| 6 | Neural Symbolic Learning for Program Synthesis | NeurIPS | 2023 | ⭐⭐ | ⬜ 待阅读 |
| 7 | Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks | NeurIPS | 2020 | ⭐⭐⭐ | ☑️ 已完成 |
| 8 | GraphSAGE: Inductive Representation Learning on Large Graphs | NeurIPS | 2017 | ⭐⭐⭐ | ☑️ 已完成 |
| 9 | Attention Is All You Need (Transformer) | NeurIPS | 2017 | ⭐⭐⭐ | ☑️ 已完成 |
| 10 | Domain-Specific Language Modeling with LLMs | EMNLP | 2024 | ⭐⭐ | ⬜ 待阅读 |

### 文献阅读笔记模板

```markdown
# 文献笔记：[论文标题]

## 基本信息
- **作者**: 
- **会议/期刊**: 
- **年份**: 
- **链接**: 

## 研究问题
[论文要解决什么问题]

## 核心方法
[主要方法和技术]

## 实验结果
[关键实验数据]

## 启发与思考
[对本研究的启发]

## 引用格式
[ BibTeX 格式 ]
```

---

## 📊 数据集说明

### Modelica-MSL v4.1.0

| 指标 | 数值 |
|------|------|
| 组件总数 | 5,480 |
| 关系总数 | 1,719 |
| 领域覆盖 | 电气、机械、热学、流体、控制 |
| 数据格式 | JSON + RDF |
| 更新时间 | 2026-03-23 |

### 实验数据集

| 数据集 | 用途 | 规模 | 状态 |
|--------|------|------|------|
| TextSearch-Bench | 文搜图评估 | 200 queries | ✅ 已完成 |
| GraphSearch-Bench | 图搜图评估 | 100 queries | ✅ 已完成 |
| ComponentRec-Bench | 组件推荐评估 | 150 tasks | ✅ 已完成 |
| CodeGen-Bench | 代码生成评估 | 50 tasks | ✅ 已完成 |

---

## 📈 图表清单

### 已完成的图表

| 编号 | 标题 | 类型 | 状态 | 文件 |
|------|------|------|------|------|
| Fig 3-1 | 系统整体架构图 | 架构图 | ✅ | `图表/架构图/system-architecture.png` |
| Fig 3-2 | 模块交互图 | 流程图 | ✅ | `图表/流程图/module-interaction.png` |
| Fig 4-1 | 文搜图算法流程 | 流程图 | ✅ | `图表/流程图/text2graph-algo.png` |
| Fig 5-1 | 文搜图性能对比 | 柱状图 | ✅ | `图表/结果图/text-search-comparison.png` |
| Tab 5-1 | 数据集统计 | 表格 | ✅ | `图表/表格/dataset-stats.tex` |

### 待完成的图表

| 编号 | 标题 | 类型 | 优先级 |
|------|------|------|--------|
| Fig 4-2 | 图搜图算法流程 | 流程图 | 高 |
| Fig 4-3 | LLM Agent 架构 | 架构图 | 高 |
| Fig 5-2 | 消融实验结果 | 柱状图 | 中 |
| Fig 5-3 | 案例研究 | 截图 | 中 |

---

## 🔧 使用指南

### 添加新文献

1. 将 PDF 放入 `文献/` 目录
2. 在 `文献/必读文献.md` 中更新列表
3. 创建阅读笔记 `文献/文献笔记/[标题].md`

### 添加实验数据

1. 创建实验目录 `实验数据/[实验名称]/`
2. 保存原始数据 `raw/`
3. 保存处理后的数据 `processed/`
4. 添加实验说明 `README.md`

### 添加图表

1. 源文件放入 `图表/源文件/` (可编辑格式)
2. 导出 PNG 放入对应目录
3. 在 `README.md` 中更新图表清单

---

## 📝 更新日志

### 2026-03-25
- ✅ 创建论文资料仓库
- ✅ 整理文献列表
- ✅ 添加数据集说明
- ✅ 创建图表清单

---

*最后更新：2026-03-25*
