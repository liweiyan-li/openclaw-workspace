# LLM Agent 架构设计文档

**版本**: v2.0  
**更新日期**: 2026-03-23  
**目标**: 打造科研级、可扩展、高性能的 LLM Agent 系统

---

## 🎯 设计原则

### 1. 模块化设计
- **职责单一**: 每个组件只负责一件事
- **松耦合**: 组件间通过接口通信
- **可替换**: 可轻松替换 LLM 提供商

### 2. 可扩展性
- **插件化**: 新工具/能力即插即用
- **水平扩展**: 支持多 Agent 协作
- **垂直扩展**: 支持复杂任务链

### 3. 可靠性
- **错误处理**: 完善的异常捕获和重试
- **降级策略**: LLM 失败时的备选方案
- **可观测性**: 完整的日志和追踪

### 4. 性能优化
- **缓存机制**: 避免重复调用
- **流式输出**: 降低首字延迟
- **批处理**: 合并相似请求

---

## 🏗️ 整体架构

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           LLM Agent System                               │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐                 │
│  │   User      │───▶│   Router    │───▶│   Planner   │                 │
│  │   Input     │    │  (意图识别)  │    │  (任务规划)  │                 │
│  └─────────────┘    └─────────────┘    └─────────────┘                 │
│                                              │                           │
│                    ┌─────────────────────────┼─────────────────────────┐│
│                    │                         │                         ││
│                    ▼                         ▼                         ▼│
│           ┌─────────────┐          ┌─────────────┐          ┌────────┐ │
│           │   Tool      │          │   Memory    │          │  LLM   │ │
│           │   Executor  │          │   Manager   │          │ Client │ │
│           │  (工具执行)  │          │  (上下文)   │          │        │ │
│           └─────────────┘          └─────────────┘          └────────┘ │
│                    │                         │                         ││
│                    └─────────────────────────┼─────────────────────────┘│
│                                              │                           │
│                                              ▼                           │
│                                     ┌─────────────┐                     │
│                                     │  Response   │                     │
│                                     │  Generator  │                     │
│                                     │  (响应生成)  │                     │
│                                     └─────────────┘                     │
│                                              │                           │
│                                              ▼                           │
│                                     ┌─────────────┐                     │
│                                     │   Output    │                     │
│                                     │  (结构化)   │                     │
│                                     └─────────────┘                     │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 📦 核心模块设计

### 1. LLM Client (统一接口层)

**职责**: 封装不同 LLM 提供商的 API，提供统一接口

**设计要点**:
- 支持多提供商 (OpenAI/GLM/Claude/本地)
- 自动降级和故障转移
- 请求/响应标准化
- Token 计数和成本统计

```python
class LLMClient:
    """统一 LLM 客户端接口"""
    
    def __init__(self, config: LLMConfig):
        self.config = config
        self.provider = self._init_provider(config.provider)
        self.cache = ResponseCache()
        self.rate_limiter = RateLimiter()
    
    async def chat(self, messages: List[Message], **kwargs) -> LLMResponse:
        """统一聊天接口"""
        # 1. 检查缓存
        if cache_hit := await self.cache.get(messages):
            return cache_hit
        
        # 2. 限流检查
        await self.rate_limiter.acquire()
        
        # 3. 调用 LLM
        response = await self.provider.chat(messages, **kwargs)
        
        # 4. 缓存结果
        await self.cache.set(messages, response)
        
        # 5. 统计 Token
        self._update_stats(response)
        
        return response
    
    async def chat_stream(self, messages: List[Message], **kwargs):
        """流式输出接口"""
        async for chunk in self.provider.chat_stream(messages, **kwargs):
            yield chunk
```

**支持的提供商**:
```python
PROVIDERS = {
    "openai": OpenAIClient,      # GPT-4, GPT-3.5
    "anthropic": AnthropicClient, # Claude
    "zhipu": ZhipuClient,        # GLM-4 (推荐国内)
    "dashscope": DashscopeClient, # Qwen
    "ollama": OllamaClient,      # 本地模型
}
```

---

### 2. Intent Router (意图识别与路由)

**职责**: 理解用户意图，路由到合适的处理模块

**设计要点**:
- 多级意图分类
- 置信度阈值
- 模糊意图处理
- 上下文感知

```python
class IntentRouter:
    """意图识别与路由"""
    
    INTENT_CLASSES = {
        "component_search": {
            "keywords": ["find", "search", "look for", "component"],
            "handler": SearchHandler,
            "confidence_threshold": 0.7,
        },
        "model_building": {
            "keywords": ["build", "create", "design", "model"],
            "handler": ModelingHandler,
            "confidence_threshold": 0.7,
        },
        "code_generation": {
            "keywords": ["generate", "code", "write"],
            "handler": CodeGenHandler,
            "confidence_threshold": 0.8,
        },
        "question_answering": {
            "keywords": ["what", "how", "explain", "why"],
            "handler": QAHandler,
            "confidence_threshold": 0.6,
        },
    }
    
    async def route(self, query: str, context: Context) -> RoutingResult:
        """路由用户请求"""
        # 1. 关键词匹配 (快速路径)
        intent = self._keyword_match(query)
        if intent and intent.confidence > 0.8:
            return RoutingResult(intent=intent, handler=intent.handler())
        
        # 2. LLM 分类 (备用路径)
        intent = await self._llm_classify(query, context)
        
        # 3. 置信度检查
        if intent.confidence < self._get_threshold(intent.type):
            # 低置信度：请求澄清
            return RoutingResult(
                intent=intent,
                needs_clarification=True,
                clarification_question=self._generate_clarification(query)
            )
        
        return RoutingResult(intent=intent, handler=intent.handler())
```

**意图类型**:
```python
class IntentType(Enum):
    # 搜索类
    COMPONENT_SEARCH = "component_search"      # 搜索组件
    GRAPH_SEARCH = "graph_search"              # 图检索
    
    # 建模类
    MODEL_BUILDING = "model_building"          # 创建模型
    COMPONENT_RECOMMENDATION = "recommendation" # 组件推荐
    CONNECTION_SUGGESTION = "connection"        # 连接建议
    
    # 代码类
    CODE_GENERATION = "code_generation"        # 代码生成
    CODE_EXPLANATION = "code_explanation"      # 代码解释
    
    # 问答类
    CONCEPT_QUESTION = "concept_question"      # 概念问答
    HOW_TO_QUESTION = "how_to"                 # 操作指导
    
    # 实验类
    EXPERIMENT_RUN = "experiment_run"          # 运行实验
    RESULT_ANALYSIS = "result_analysis"        # 结果分析
```

---

### 3. Task Planner (任务规划器)

**职责**: 将复杂任务分解为可执行的子任务

**设计要点**:
- Chain-of-Thought 推理
- 任务依赖图
- 并行执行优化
- 动态调整

```python
class TaskPlanner:
    """任务规划器"""
    
    async def plan(self, intent: Intent, context: Context) -> TaskPlan:
        """生成任务执行计划"""
        
        # 1. 使用 LLM 进行任务分解 (CoT)
        prompt = self._build_planning_prompt(intent, context)
        plan_response = await self.llm.chat(prompt)
        
        # 2. 解析任务序列
        tasks = self._parse_tasks(plan_response)
        
        # 3. 构建依赖图
        dependency_graph = self._build_dependency_graph(tasks)
        
        # 4. 优化执行顺序 (拓扑排序 + 并行化)
        optimized_tasks = self._optimize_execution(dependency_graph)
        
        return TaskPlan(
            tasks=optimized_tasks,
            estimated_time=self._estimate_time(optimized_tasks),
            dependencies=dependency_graph
        )
    
    def _build_planning_prompt(self, intent: Intent, context: Context) -> str:
        """构建规划提示词"""
        return f"""
You are a task planner for Modelica modeling assistance.

User Intent: {intent.type}
User Query: {intent.query}

Available Tools:
1. search_components(query, top_k) - Search for Modelica components
2. recommend_components(context, domain) - Recommend components
3. suggest_connections(components) - Suggest connections
4. generate_code(name, components, connections) - Generate Modelica code
5. run_experiment(config) - Run experiments

Break down the task into executable steps. For each step, specify:
- tool_name: Which tool to use
- parameters: Tool parameters
- depends_on: Which previous steps this depends on

Example format:
{{
  "tasks": [
    {{"id": 1, "tool": "search_components", "params": {{"query": "PID"}}}},
    {{"id": 2, "tool": "recommend_components", "params": {{"context": "..."}}, "depends_on": [1]}},
    {{"id": 3, "tool": "generate_code", "params": {...}, "depends_on": [2]}}
  ]
}}
"""
```

**任务示例**:
```python
# 用户："帮我设计一个温度 PID 控制系统"

TaskPlan(
    tasks=[
        Task(
            id=1,
            tool="search_components",
            params={"query": "PID controller temperature", "top_k": 10},
            depends_on=[]
        ),
        Task(
            id=2,
            tool="recommend_components",
            params={"context": "thermal control system", "domain": "thermal"},
            depends_on=[1]
        ),
        Task(
            id=3,
            tool="suggest_connections",
            params={"components": ["PID", "HeatCapacitor", "Sensor"]},
            depends_on=[2]
        ),
        Task(
            id=4,
            tool="generate_code",
            params={"name": "ThermalPIDControl", "components": "...", "connections": "..."},
            depends_on=[3]
        ),
    ],
    estimated_time=15.0,  # seconds
)
```

---

### 4. Tool Executor (工具执行器)

**职责**: 执行具体工具，处理错误和重试

**设计要点**:
- 工具注册表
- 超时控制
- 错误恢复
- 执行日志

```python
class ToolExecutor:
    """工具执行器"""
    
    def __init__(self):
        self.tools: Dict[str, BaseTool] = {}
        self.register_default_tools()
    
    def register_tool(self, tool: BaseTool):
        """注册工具"""
        self.tools[tool.name] = tool
        logger.info(f"Registered tool: {tool.name}")
    
    async def execute(self, task: Task, context: ExecutionContext) -> ToolResult:
        """执行单个任务"""
        tool = self.tools.get(task.tool_name)
        if not tool:
            return ToolResult(error=f"Unknown tool: {task.tool_name}")
        
        try:
            # 1. 参数验证
            validated_params = await tool.validate_params(task.params)
            
            # 2. 执行工具 (带超时)
            result = await asyncio.wait_for(
                tool.execute(validated_params, context),
                timeout=task.timeout or self.default_timeout
            )
            
            # 3. 记录执行日志
            self._log_execution(task, result)
            
            return result
            
        except asyncio.TimeoutError:
            logger.error(f"Tool {task.tool_name} timed out")
            return ToolResult(error="Execution timeout")
            
        except Exception as e:
            logger.error(f"Tool {task.tool_name} failed: {e}")
            # 重试逻辑
            if task.retry_count < task.max_retries:
                return await self._retry(task, context)
            return ToolResult(error=str(e))
    
    def register_default_tools(self):
        """注册默认工具"""
        from .tools import (
            SearchTool,
            RecommendationTool,
            ConnectionTool,
            CodeGenTool,
            ExperimentTool,
            KnowledgeGraphTool,
        )
        
        self.register_tool(SearchTool())
        self.register_tool(RecommendationTool())
        self.register_tool(ConnectionTool())
        self.register_tool(CodeGenTool())
        self.register_tool(ExperimentTool())
        self.register_tool(KnowledgeGraphTool())
```

**工具接口**:
```python
class BaseTool(ABC):
    """工具基类"""
    
    name: str
    description: str
    parameters: Dict  # JSON Schema
    
    @abstractmethod
    async def execute(self, params: Dict, context: ExecutionContext) -> ToolResult:
        """执行工具"""
        pass
    
    async def validate_params(self, params: Dict) -> Dict:
        """验证参数"""
        # 使用 JSON Schema 验证
        jsonschema.validate(params, self.parameters)
        return params
```

---

### 5. Memory Manager (上下文管理)

**职责**: 管理对话历史和长期记忆

**设计要点**:
- 短期记忆 (对话历史)
- 长期记忆 (向量数据库)
- 上下文压缩
- 相关性检索

```python
class MemoryManager:
    """记忆管理器"""
    
    def __init__(self, config: MemoryConfig):
        self.short_term = ConversationBuffer(max_turns=config.max_turns)
        self.long_term = VectorMemory(
            embedding_model=config.embedding_model,
            vector_store=config.vector_store,
        )
        self.working = WorkingMemory()  # 当前任务上下文
    
    async def add_message(self, role: str, content: str):
        """添加消息到短期记忆"""
        self.short_term.add(role, content)
        
        # 重要消息存入长期记忆
        if self._is_important(content):
            await self.long_term.add(content, metadata={"role": role})
    
    async def get_context(self, query: str = None) -> str:
        """获取相关上下文"""
        # 1. 获取短期记忆
        recent = self.short_term.get_recent(limit=5)
        
        # 2. 检索长期记忆 (如果有查询)
        if query:
            relevant = await self.long_term.search(query, top_k=3)
        else:
            relevant = []
        
        # 3. 合并上下文
        context = self._merge_context(recent, relevant)
        
        return context
    
    def _merge_context(self, recent: List[Message], relevant: List[Memory]) -> str:
        """合并上下文"""
        parts = []
        
        # 最近对话
        if recent:
            parts.append("=== Recent Conversation ===")
            for msg in recent:
                parts.append(f"{msg.role}: {msg.content[:200]}")
        
        # 相关记忆
        if relevant:
            parts.append("\n=== Relevant Memories ===")
            for mem in relevant:
                parts.append(f"- {mem.content[:200]}")
        
        return "\n".join(parts)
```

---

### 6. Response Generator (响应生成器)

**职责**: 生成结构化、格式化的响应

**设计要点**:
- 多模态输出 (文本/代码/图表)
- 引用来源
- 置信度标注
- 后续建议

```python
class ResponseGenerator:
    """响应生成器"""
    
    async def generate(
        self,
        intent: Intent,
        tool_results: List[ToolResult],
        context: Context
    ) -> AgentResponse:
        """生成最终响应"""
        
        # 1. 整合工具结果
        consolidated = self._consolidate_results(tool_results)
        
        # 2. 使用 LLM 生成自然语言响应
        prompt = self._build_response_prompt(intent, consolidated, context)
        llm_response = await self.llm.chat(prompt)
        
        # 3. 提取结构化数据
        structured = self._extract_structured(llm_response)
        
        # 4. 生成响应
        return AgentResponse(
            content=llm_response.content,
            intent=intent.type,
            recommendations=structured.get("recommendations", []),
            code=structured.get("code"),
            visualizations=structured.get("visualizations", []),
            sources=self._extract_sources(tool_results),
            confidence=self._calculate_confidence(tool_results),
            follow_up_suggestions=self._generate_follow_up(intent),
        )
```

---

## 🔄 完整执行流程

### 场景：用户请求建模辅助

```
用户输入："帮我设计一个温度 PID 控制系统"

┌─────────────────────────────────────────────────────────────┐
│ Step 1: Intent Recognition (意图识别)                        │
├─────────────────────────────────────────────────────────────┤
│ Input: "帮我设计一个温度 PID 控制系统"                         │
│ Output: IntentType.MODEL_BUILDING (confidence: 0.92)        │
│ Entities: ["temperature", "PID", "control system"]          │
│ Domain: "thermal"                                           │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│ Step 2: Task Planning (任务规划)                             │
├─────────────────────────────────────────────────────────────┤
│ Generated Plan:                                             │
│ 1. search_components("PID controller temperature")          │
│ 2. recommend_components(context="thermal control")          │
│ 3. suggest_connections([PID, HeatCapacitor, Sensor])        │
│ 4. generate_code(name="ThermalPIDControl", ...)             │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│ Step 3: Parallel Execution (并行执行)                        │
├─────────────────────────────────────────────────────────────┤
│ Task 1: Search Components                                   │
│   Query: "PID controller temperature"                       │
│   Results: [PID, PI, HeatCapacitor, TemperatureSensor...]   │
│                                                             │
│ Task 2: Recommend Components (depends on Task 1)            │
│   Context: "thermal control system"                         │
│   Results: [PID (0.95), HeatCapacitor (0.88)...]            │
│                                                             │
│ Task 3: Suggest Connections (depends on Task 2)             │
│   Components: [PID, HeatCapacitor, TemperatureSensor]       │
│   Results: [PID.y → HeatCapacitor.Q_flow, ...]              │
│                                                             │
│ Task 4: Generate Code (depends on Task 3)                   │
│   Name: "ThermalPIDControl"                                 │
│   Code: model ThermalPIDControl ... end ThermalPIDControl   │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│ Step 4: Response Generation (响应生成)                       │
├─────────────────────────────────────────────────────────────┤
│ Response:                                                   │
│ - Natural language explanation                              │
│ - Component recommendations with scores                     │
│ - Connection diagram                                        │
│ - Complete Modelica code                                    │
│ - Sources and references                                    │
│ - Follow-up suggestions                                     │
└─────────────────────────────────────────────────────────────┘
```

---

## 📊 性能优化策略

### 1. 缓存策略

```python
class ResponseCache:
    """多级缓存"""
    
    def __init__(self):
        self.l1 = LRUCache(max_size=1000)  # 内存缓存
        self.l2 = RedisCache(ttl=3600)     # Redis 缓存
    
    async def get(self, key: str) -> Optional[LLMResponse]:
        # L1 缓存命中
        if result := self.l1.get(key):
            return result
        
        # L2 缓存命中
        if result := await self.l2.get(key):
            self.l1.set(key, result)  # 回填 L1
            return result
        
        return None
```

### 2. 流式输出

```python
async def chat_stream(self, messages: List[Message]):
    """流式输出，降低首字延迟"""
    first_chunk = True
    
    async for chunk in self.provider.chat_stream(messages):
        if first_chunk:
            first_chunk = False
            # 立即发送第一个 chunk
        
        yield chunk
```

### 3. 批处理

```python
class BatchProcessor:
    """批处理优化"""
    
    def __init__(self, batch_size=10, max_wait_ms=100):
        self.batch_size = batch_size
        self.max_wait_ms = max_wait_ms
        self.queue = asyncio.Queue()
    
    async def process_batch(self):
        """批量处理请求"""
        while True:
            batch = []
            
            # 收集一批请求
            while len(batch) < self.batch_size:
                try:
                    request = await asyncio.wait_for(
                        self.queue.get(),
                        timeout=self.max_wait_ms / 1000
                    )
                    batch.append(request)
                except asyncio.TimeoutError:
                    break
            
            if batch:
                # 批量执行
                results = await self._execute_batch(batch)
                for request, result in zip(batch, results):
                    request.future.set_result(result)
```

---

## 🔒 安全与合规

### 1. 输入过滤

```python
class InputValidator:
    """输入验证器"""
    
    def validate(self, query: str) -> ValidationResult:
        # 1. 长度检查
        if len(query) > 1000:
            return ValidationResult(error="Query too long")
        
        # 2. 敏感词过滤
        if self._contains_sensitive_words(query):
            return ValidationResult(error="Inappropriate content")
        
        # 3. 注入攻击检测
        if self._detect_injection(query):
            return ValidationResult(error="Potential injection attack")
        
        return ValidationResult(valid=True)
```

### 2. 输出审核

```python
class OutputModerator:
    """输出审核"""
    
    async def moderate(self, response: str) -> ModerationResult:
        # 1. 内容安全检查
        safety = await self._check_safety(response)
        
        # 2. 事实核查 (可选)
        facts = await self._fact_check(response)
        
        # 3. 引用验证
        citations = self._verify_citations(response)
        
        return ModerationResult(
            safe=safety.safe,
            accurate=facts.accurate,
            citations_valid=citations.valid
        )
```

---

## 📈 监控与可观测性

### 1. 指标收集

```python
class MetricsCollector:
    """指标收集"""
    
    metrics = {
        "llm_latency": Histogram("llm_request_latency_seconds"),
        "tool_latency": Histogram("tool_execution_latency_seconds"),
        "token_usage": Counter("llm_tokens_total"),
        "error_rate": Counter("agent_errors_total"),
        "cache_hit_rate": Gauge("cache_hit_ratio"),
    }
    
    def record_llm_call(self, latency: float, tokens: int, model: str):
        self.metrics["llm_latency"].observe(latency)
        self.metrics["token_usage"].inc(tokens, {"model": model})
```

### 2. 分布式追踪

```python
from opentelemetry import trace

tracer = trace.get_tracer("agent")

@tracer.start_as_current_span("agent.process_request")
async def process_request(self, query: str):
    with tracer.start_as_current_span("intent_recognition"):
        intent = await self.router.route(query)
    
    with tracer.start_as_current_span("task_planning"):
        plan = await self.planner.plan(intent)
    
    with tracer.start_as_current_span("tool_execution"):
        results = await self.executor.execute(plan)
```

---

## 🎯 评估指标

| 指标 | 目标值 | 测量方法 |
|------|--------|----------|
| 意图识别准确率 | ≥95% | 人工标注测试集 |
| 任务规划成功率 | ≥90% | 任务完成比例 |
| 工具执行成功率 | ≥98% | 成功执行次数/总次数 |
| 平均响应延迟 | <3s | P95 延迟 |
| Token 使用效率 | >80% | 有效 Token/总 Token |
| 用户满意度 | ≥4.5/5 | 用户评分 |

---

*架构文档版本：v2.0*  
*最后更新：2026-03-23*
