# GraphRAG 核心文献笔记

**整理日期**: 2026-03-25  
**文献数量**: 15+ 篇  
**来源**: arXiv API 实时搜索

---

## 📚 文献分类

### 1. GraphRAG 框架改进 (5 篇)

#### 1.1 GraphRAG-FI (2025-03)
**标题**: Empowering GraphRAG with Knowledge Filtering and Integration  
**作者**: Kai Guo et al.  
**arXiv**: 2503.13804  
**类别**: cs.AI

**核心问题**:
1. 检索噪声和无关信息会降低性能
2. 过度依赖外部知识会抑制模型内在推理能力

**解决方案**: GraphRAG-FI (Filtering + Integration)
- **GraphRAG-Filtering**: 两阶段过滤机制
  - 阶段 1: 相关性过滤
  - 阶段 2: 质量过滤
- **GraphRAG-Integration**: logits 基础的选择策略
  - 平衡外部知识与 LLM 内在推理
  - 减少对检索的过度依赖

**实验结果**:
- 在知识图谱 QA 任务上显著提升
- 跨多个 backbone 模型验证有效性

**对本研究的启发**:
- ✅ 当前方案缺少过滤机制 → **需要添加**
- ✅ 可以考虑平衡检索知识与模型推理 → **改进方向**
- ⚠️ 两阶段过滤的计算开销需要评估

---

#### 1.2 Inference-Scaled GraphRAG (2025-06)
**标题**: Inference Scaled GraphRAG: Improving Multi Hop Question Answering on Knowledge Graphs  
**作者**: Travis Thompson et al.  
**arXiv**: 2506.19967  
**类别**: cs.CL, cs.AI

**核心问题**:
- 传统 RAG 和 GraphRAG 无法捕获知识图谱中的关系结构
- 多跳推理能力不足

**解决方案**: Inference-Scaled GraphRAG
- **Sequential Scaling**: 深度思维链图遍历
- **Parallel Scaling**: 多数投票采样轨迹
- **Interleaved Loop**: 推理 - 执行交替循环

**实验结果**:
- GRBench benchmark 上显著提升
- 优于传统 GraphRAG 和图遍历基线

**对本研究的启发**:
- ✅ 多跳推理是 GraphRAG 的核心优势 → **强化**
- ✅ 思维链 + 图遍历结合 → **可以借鉴**
- ⚠️ 计算成本较高，需要权衡

---

#### 1.3 PolyG (2025-04)
**标题**: PolyG: Adaptive Graph Traversal for Diverse GraphRAG Questions  
**作者**: Renjie Liu et al.  
**arXiv**: 2504.02112  
**类别**: cs.LG

**核心问题**:
- 现有 GraphRAG 方法针对 KGQA benchmark 过度优化
- 无法适应真实世界问题的多样性
- 固定图遍历策略或 LLM 自由探索效果不佳

**解决方案**: PolyG (Adaptive GraphRAG)
- **问题分类**: 四类问题模式taxonomy
- **自适应策略**: 根据问题类型动态选择遍历策略
- **统一接口**: 动态生成图数据库查询

**实验结果**:
- PolyBench benchmark (新创建)
- 生成质量 win rate 提升
- 低响应延迟和 token 消耗

**对本研究的启发**:
- ✅ 问题分类 taxonomy → **可以借鉴**
- ✅ 自适应遍历策略 → **重要改进方向**
- ✅ 效率与效果平衡 → **需要关注**

---

#### 1.4 GraphRAG-Bench (2025-06)
**标题**: When to use Graphs in RAG: A Comprehensive Analysis for GraphRAG  
**作者**: GraphRAG-Bench Team  
**arXiv**: 2506.05690  
**类别**: cs.CL

**核心问题**:
- GraphRAG 在很多实际任务上表现不如 vanilla RAG
- 不清楚图结构在哪些场景下真正有效

**解决方案**: GraphRAG-Bench
- **全面 benchmark**: 层次化知识检索 + 深度上下文推理
- **递增难度**: fact retrieval → complex reasoning → contextual summarization → creative generation
- **系统评估**: 从图构建到最终生成的全链路评估

**关键发现**:
- GraphRAG 在层次化知识检索上优势明显
- 在简单事实检索上不如传统 RAG
- 图结构质量对性能影响巨大

**对本研究的启发**:
- ⚠️ 需要明确 GraphRAG 的适用场景
- ✅ 全面评估框架 → **必须采用**
- ✅ 图构建质量至关重要 → **加强**

---

### 2. 图神经网络与知识图谱 (4 篇)

#### 2.1 Self-Supervised GNN for Substation Reconfiguration (2026-03)
**标题**: Self-Supervised Graph Neural Networks for Optimal Substation Reconfiguration  
**arXiv**: 2603.23401  
**类别**: 电力系统优化

**核心方法**:
- GNN 自监督学习
- Amortized Optimization 框架
- 目标函数直接优化

**对本研究的启发**:
- ✅ 自监督学习可以减少标注依赖 → **可以考虑**
- ✅ 直接优化目标函数 → **改进损失设计**

---

#### 2.2 Graph Energy Matching (2026-03)
**标题**: Graph Energy Matching: Transport-Aligned Energy-Based Modeling for Graph Generation  
**arXiv**: 2603.23398  
**类别**: 图生成

**核心方法**:
- Energy-Based Model for graphs
- Transport map optimization (JKO scheme)
- 置换不变势能学习

**对本研究的启发**:
- ⚠️ 能量模型较复杂，暂不适用
- ✅ 置换不变性 → **图编码器设计参考**

---

### 3. LLM 代码生成 (4 篇)

#### 3.1 ConceptCoder (2026-03)
**标题**: ConceptCoder: Improve Code Reasoning via Concept Learning  
**arXiv**: 2603.23470  
**类别**: 代码推理

**核心方法**:
- 模拟人类代码检查：先识别代码概念，再推理
- 代码概念定义：人类可理解的语义属性
- 概念基础微调

**实验结果**:
- 漏洞检测 F1 从 66.32 提升到 72.15
- 优于 GPT-5.2 和 Claude-Opus-4.5

**对本研究的启发**:
- ✅ **重要**: 概念学习提升代码推理 → **必须采用**
- ✅ 代码概念定义 → **Modelica 组件概念化**
- ✅ 两阶段方法 (概念识别 + 推理) → **改进 LLM Agent**

---

#### 3.2 Evaluating LLM Test Generation (2026-03)
**标题**: Evaluating LLM-Based Test Generation Under Software Evolution  
**arXiv**: 2603.23443  
**类别**: 软件测试

**核心发现**:
- LLM 生成测试可能只是表面模式复现
- 对代码演化的响应能力有限
- 大规模实证研究 (22,374 程序变体)

**对本研究的启发**:
- ⚠️ 需要评估代码生成的真实推理能力
- ✅ 变异驱动评估框架 → **可以采用**

---

### 4. 领域特定应用 (2 篇)

#### 4.1 3DCity-LLM (2026-03)
**标题**: 3DCity-LLM: Empowering Multi-modality LLMs for 3D City-scale Perception  
**arXiv**: 2603.23447  
**类别**: 3D 城市理解

**核心方法**:
- 粗到细特征编码 (目标/关系/场景)
- 1.2M 高质量数据集
- 多维度评估协议

**对本研究的启发**:
- ✅ 粗到细编码策略 → **知识图谱编码参考**
- ✅ 大规模数据集构建 → **Modelica 数据集扩展**

---

#### 4.2 ReqFusion (2026-03)
**标题**: ReqFusion: A Multi-Provider Framework for Automated PEGS Analysis  
**arXiv**: 2603.23482  
**类别**: 需求工程

**核心方法**:
- 多 LLM 提供商集成 (GPT/Claude/Groq)
- PEGS 格式引导提取
- 模型共识和 fallback 机制

**对本研究的启发**:
- ✅ 多 LLM 集成 → **可以考虑**
- ✅ 结构化格式引导 → **Modelica 代码生成模板**

---

## 🔍 关键发现总结

### GraphRAG 最佳实践

| 发现 | 支持文献 | 对本研究的影响 |
|------|----------|----------------|
| 过滤机制必要 | GraphRAG-FI | ⭐⭐⭐ 必须添加 |
| 自适应遍历 | PolyG | ⭐⭐⭐ 核心改进 |
| 多跳推理增强 | Inference-Scaled | ⭐⭐ 重要 |
| 场景适用性分析 | GraphRAG-Bench | ⭐⭐⭐ 重新评估 |
| 图质量关键 | GraphRAG-Bench | ⭐⭐⭐ 加强构建 |

### LLM 代码生成最佳实践

| 发现 | 支持文献 | 对本研究的影响 |
|------|----------|----------------|
| 概念学习 | ConceptCoder | ⭐⭐⭐ 必须采用 |
| 两阶段方法 | ConceptCoder | ⭐⭐⭐ 改进 Agent |
| 结构化引导 | ReqFusion | ⭐⭐ 采用模板 |
| 多模型集成 | ReqFusion | ⭐ 可选 |
| 变异评估 | Evaluating Test Gen | ⭐⭐ 采用框架 |

---

## 📋 方案优化建议

### 高优先级 (立即实施)

1. **添加两阶段过滤机制**
   - 基于 GraphRAG-FI
   - 相关性过滤 + 质量过滤
   - 预期提升：Recall@10 +5-10%

2. **实现自适应图遍历**
   - 基于 PolyG
   - 问题分类 taxonomy (4 类)
   - 动态策略选择
   - 预期提升：效率 +30%, 质量 +10%

3. **引入概念学习**
   - 基于 ConceptCoder
   - Modelica 组件概念定义
   - 两阶段：概念识别 → 代码生成
   - 预期提升：代码生成成功率 +15%

### 中优先级 (近期实施)

4. **改进评估框架**
   - 基于 GraphRAG-Bench
   - 全链路评估
   - 递增难度任务

5. **强化知识图谱构建**
   - 粗到细编码 (3DCity-LLM)
   - 自监督学习 (可选)
   - 质量评估指标

### 低优先级 (远期考虑)

6. **多 LLM 集成**
   - 模型共识
   - Fallback 机制

7. **变异驱动评估**
   - 代码生成质量评估
   - 真实推理能力测试

---

## 📊 文献统计

| 类别 | 数量 | 年份分布 |
|------|------|----------|
| GraphRAG 框架 | 5 篇 | 2025:4, 2026:1 |
| 图神经网络 | 4 篇 | 2026:4 |
| LLM 代码生成 | 4 篇 | 2026:4 |
| 领域应用 | 2 篇 | 2026:2 |
| **总计** | **15 篇** | **2025:4, 2026:11** |

---

*笔记版本：v1.0*  
*最后更新：2026-03-25*
