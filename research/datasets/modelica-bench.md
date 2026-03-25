# Modelica-Bench 评估基准

**版本**: v1.0  
**日期**: 2026-03-25  
**目标**: 全面评估 GraphRAG 系统在 Modelica 领域的性能

---

## 📊 数据集概览

### 知识图谱

| 指标 | 数值 |
|------|------|
| 节点数 | 5,480 |
| 边数 | 1,719 |
| 领域 | 电气、机械、热学、流体、控制 |
| 来源 | Modelica Standard Library v4.1.0 |

### 评估任务

| 任务 | 数量 | 指标 |
|------|------|------|
| 文搜图 (Text Search) | 200 | Recall@k, MRR |
| 图搜图 (Graph Search) | 100 | Recall@k, Precision |
| 组件推荐 (Component Rec) | 150 | Accuracy, NDCG |
| 代码生成 (Code Gen) | 50 | Executable Rate, BLEU |
| **总计** | **500** | - |

---

## 📝 数据示例

### 文搜图任务

```json
{
  "id": "TS-001",
  "type": "text_search",
  "query": "查找 Modelica 中的电阻组件",
  "expected_results": [
    {"id": "Modelica.Electrical.Analog.Basic.Resistor", "score": 1.0},
    {"id": "Modelica.Electrical.Analog.Basic.VariableResistor", "score": 0.8}
  ],
  "domain": "electrical",
  "difficulty": "easy"
}
```

### 图搜图任务

```json
{
  "id": "GS-001",
  "type": "graph_search",
  "start_nodes": ["Modelica.Electrical.Analog.Basic.Resistor"],
  "expected_neighbors": [
    "Modelica.Electrical.Analog.Basic.Capacitor",
    "Modelica.Electrical.Analog.Basic.Inductor"
  ],
  "max_hops": 2
}
```

### 组件推荐任务

```json
{
  "id": "CR-001",
  "type": "component_recommendation",
  "context": "设计一个 RC 低通滤波器",
  "expected_components": [
    "Resistor",
    "Capacitor",
    "Ground"
  ],
  "domain": "electrical"
}
```

### 代码生成任务

```json
{
  "id": "CG-001",
  "type": "code_generation",
  "request": "创建一个包含 5V 电压源和 100Ω 电阻的简单电路",
  "expected_code": "model SimpleCircuit\n  import Modelica.Electrical.Analog.Basic.*;\n  ConstantVoltage source1(V=5);\n  Resistor resistor1(R=100);\nend SimpleCircuit;",
  "executable": true
}
```

---

## 📈 评估指标

### 检索指标

**Recall@k**:
```
Recall@k = |{相关项} ∩ {前 k 个结果}| / |{相关项}|
```

**MRR (Mean Reciprocal Rank)**:
```
MRR = 1/|Q| * Σ(1/rank_i)
```

**Precision@k**:
```
Precision@k = |{相关项} ∩ {前 k 个结果}| / k
```

### 生成指标

**Executable Rate**:
```
Executable Rate = |{可执行代码}| / |{总代码}|
```

**BLEU**:
```
BLEU = BP * exp(Σ w_n * log p_n)
```

---

## 🧪 实验设计

### 基线方法

| 方法 | 描述 |
|------|------|
| BM25 | 传统关键词检索 |
| Semantic-Only | 纯语义检索 (Sentence-BERT) |
| GraphRAG-Lite | 基础 GraphRAG (无优化) |
| **GraphRAG-Full** | 完整混合检索 (本文方法) |

### 对照实验

1. **检索性能对比**
   - 4 种方法 × 4 个指标
   - 统计显著性检验 (t-test)

2. **消融实验**
   - 移除过滤机制
   - 移除自适应遍历
   - 移除概念学习

3. **参数敏感性**
   - 阈值变化 (0.5-0.9)
   - 跳数变化 (1-5)
   - top_k 变化 (5-20)

---

## 📅 使用指南

### 加载数据集

```python
from modelica_bench import ModelicaBench

bench = ModelicaBench(data_path="data/modelica-bench/")

# 加载特定任务
text_search_tasks = bench.load_tasks("text_search")
graph_search_tasks = bench.load_tasks("graph_search")
```

### 运行评估

```python
from modelica_bench import Evaluator

evaluator = Evaluator(bench)

# 评估检索性能
retrieval_results = evaluator.evaluate_retrieval(
    system=my_system,
    tasks=text_search_tasks,
    metrics=["recall@10", "mrr"]
)

# 评估生成性能
generation_results = evaluator.evaluate_generation(
    system=my_system,
    tasks=code_gen_tasks,
    metrics=["executable_rate", "bleu"]
)
```

### 生成报告

```python
report = evaluator.generate_report(results)
report.save("results/report.md")
report.save("results/report.json")
```

---

## 🔗 数据获取

**下载地址**: [待发布]  
**许可**: MIT  
**引用**:
```bibtex
@dataset{modelica-bench-2026,
  title = {Modelica-Bench: A Benchmark for GraphRAG in Modelica Domain},
  author = {Li, Weiyan and others},
  year = {2026},
  url = {https://github.com/liweiyan-li/modelica-graphrag-platform}
}
```

---

*最后更新：2026-03-25*  
*版本：v1.0*
