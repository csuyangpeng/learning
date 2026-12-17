# AI Engineer 学习路线梳理(roadmap.sh)

> 记录日期:2026-12-17 · 环境:Windows 11 / VS Code / Node v24
>
> 来源:https://roadmap.sh/ai-engineer (页面上标注为 "Step by step guide to becoming an AI Engineer in 2026")。本文按路线图的节点与分组整理,内容用中文归纳,术语保留英文原文。

## 1. 什么是 AI Engineer

路线图对 AI Engineer 的定位:

- AI Engineer **使用预训练模型(pre-trained models)和现成 AI 工具**来改善用户体验、解决实际问题,重点在**应用层**;
- 与 AI Researcher / ML Engineer 不同:后两者更关注**从零训练新模型**、研究模型算法与 AI 理论;
- 核心能力偏向:理解 LLM 的能力与边界、写 Prompt / 管 Context、选模型、搭 RAG 与 Agent、做评测与可观测性,而不是自己造模型。

路线图给出的前置条件:**Frontend / Backend / Full-Stack 任选其一**(三条路线任一即可作为起点)。

相关/延伸路线(页面上的 Related Roadmaps 与后续 tracks):

| 路线 | 说明 |
|------|------|
| Prompt & Context Engineering | Prompt 与上下文工程 |
| AI Agents | AI Agent 专题 |
| Vibe Coding / Claude Code | AI 辅助编码 |
| Inference Engineering | 推理工程(模型的部署、性能与成本) |
| Forward Deployed Engineer | 面向客户落地的 AI 工程角色 |
| ai-data-scientist / data-analyst / python | 其他相关基础路线 |

## 2. 学习路线总览

按路线图从上到下的主要阶段:

1. **Introduction** — AI Engineer 的角色与职责
2. **Working With LLMs** — LLM 基础概念与核心元素(Tokens、上下文、采样参数等)
3. **AI Models** — 模型类型、选型、厂商/开源模型、平台与 API
4. **Prompt Engineering** — Prompt 结构与提示技巧
5. **Context Engineering** — 上下文工程、上下文安全与评估
6. **AI Safety and Ethics** — AI 安全、伦理与防护实践
7. **Embeddings & Vector Databases** — 向量表示、Embedding 模型与向量数据库
8. **RAGs** — 检索增强生成的原理与实现
9. **AI Agents & MCP** — Agent 构建、工具调用、多 Agent 与 MCP
10. **Multimodal AI** — 多模态任务与 API
11. **AI 开发工具 / AI Assisted Coding** — AI 辅助开发工具与 Vibe Coding
12. **Evaluation & Observability** — LLM 可观测性、评测与回归测试
13. **Other AI Applications** — 其他应用方向

---

## 3. 各阶段详细内容

### 3.1 Introduction(入门)

主题:**Introduction**

- What is an AI Engineer?
- AI Engineer vs ML Engineer
- Roles and Responsibilities(职责:设计与实现 AI 系统、数据管线、集成到业务应用等)
- Impact on Product Development(对产品开发的影响:自动化任务、数据驱动决策、个性化体验、缩短设计周期等)

### 3.2 Working With LLMs(理解 LLM)

相关主题:**Working With LLMs**、**How LLMs Work**

#### 核心 LLM 元素(Core LLM Elements)

- **Tokens** — 模型处理文本的基本单位
- **Context / Context Window** — 上下文与上下文窗口
- **Sampling Parameters** — 采样参数
  - Repetition Penalties(重复惩罚)
  - Temperature
  - Top-K
  - Top-P

#### 常见术语(Common Terminology)

- AI vs AGI
- Large Language Model (LLM)
- Pre-trained Models(预训练模型)
- Inference(推理)
- Training(训练)
- Fine-tuning(微调)
- Embeddings(嵌入)
- Vector DBs(向量数据库)
- RAG & Dynamic Filters / RAGs
- AI Agents
- Prompt Engineering / Context Engineering / Inference Engineering / Harness Engineering

> Harness Engineering:围绕模型构建 Agent 运行所需的"外围系统"——Agent 循环、工具定义、上下文与记忆管理、权限等,让模型能在长任务中可靠工作。
> Inference Engineering:让生成式模型在生产环境中更快、更便宜、更可靠(从 GPU/CUDA 到 Kubernetes 扩缩容)。

### 3.3 AI Models(模型)

主题:**Type of Models**、**Choosing the Right Model**

- **Type of Models**(模型类型)
  - Pre-trained Models
  - Closed vs Open Source Models(闭源 vs 开源)
  - Self-Hosted Models(自托管)
- **Choosing the Right Model**(如何选型):综合考虑任务复杂度、预算、性能要求;简单任务用小的模型,复杂任务用更强的模型。

#### 模型厂商与生态

- **Closed Models(闭源模型)**:Anthropic Claude、Google Gemini、OpenAI (GPT, o-series)、Mistral、Cohere、DeepSeek
- **Open Source Models(开源模型)**:Meta Llama、Gemma、Qwen、Mistral、DeepSeek
- **Platforms & Ecosystem(平台与生态)**
  - Hugging Face — 模型与工具平台
    - Hugging Face Tasks(文本分类、NER、问答、摘要、翻译、VQA 等多模态任务)
    - Hugging Face Hub
    - Hugging Face Inference SDK
    - Transformers.js
  - Ollama — 本地运行 LLM
  - LM Studio — 本地运行/体验模型
  - OpenRouter — 统一 API 访问多家模型
- **APIs & SDKs**
  - Claude Messages API
  - OpenAI Response API
  - Google Gemini API
  - OpenAI-compatible APIs(兼容 OpenAI 协议的接口)

### 3.4 Prompt Engineering(Prompt 工程)

主题:**Prompt Engineering**

- **Prompt Anatomy(Prompt 结构)**
  - System Prompting
  - Role & Behavior
  - Constraints
  - Input Format
- **Prompting Techniques(提示技巧)**
  - Zero-Shot
  - Few-Shot
  - CoT(Chain-of-Thought)
  - ReAct
- **Model Interaction(与模型交互)**
  - Structured Output(结构化输出)
  - Function Calling(函数调用)
  - Prompt Caching(Prompt 缓存)
  - Streaming Responses(流式响应)
- 延伸阅读节点:**Context vs Prompt Engineering**(Prompt 工程 vs 上下文工程)

### 3.5 Context Engineering(上下文工程)

主题:**Context Engineering**

- **Fundamentals(基础)**
  - Context vs Prompt Eng.
  - What is a Context Layer?
- **Context Eng. Techniques(上下文工程技术)**
  - Context Sources(上下文来源)
  - MCP(Model Context Protocol)
  - Context Isolation(上下文隔离)
  - Context Compaction(上下文压缩)
  - Memory Systems(记忆系统)
  - Long-Context Processing(长上下文处理)
  - State & Historical Context(状态与历史上下文)
  - Multi-agent Context Sharing(多 Agent 上下文共享)
- **Context Security**(上下文安全)
- **Context Evaluation**(上下文评估)
- **Context Failure Modes**(上下文失效模式)
- **Tools & Context Warehouses(上下文仓库类工具)**:modus、DataHub、Atlan、PostHog

### 3.6 AI Safety and Ethics(安全与伦理)

主题:**AI Safety and Ethics**

- **Understanding AI Safety Issues(理解安全问题)**
  - Prompt Injection Attacks(Prompt 注入攻击)
  - Security and Privacy Concerns(安全与隐私)
  - Bias and Fairness(偏见与公平性)
- **Safety Best Practices(安全最佳实践)**
  - Content Moderation APIs(内容审核 API)
  - Adding end-user IDs in prompts(在 Prompt 中加入终端用户 ID)
  - Conducting adversarial testing(对抗性测试)
  - Robust prompt engineering(稳健的 Prompt 设计)
  - Know your Customers / Usecases(了解客户与使用场景)
  - Constraining outputs and inputs(约束输入与输出)

### 3.7 Embeddings & Vector Databases(嵌入与向量数据库)

主题:**What are Embeddings**、**Embedding Models**、**Vector Databases**

- **What are Embeddings**:把文本/图片/音频转成稠密向量的数值表示,捕捉语义关系。
- **Embedding Models**:把数据映射到向量空间的模型。
- **Use Cases for Embeddings(用途)**
  - Semantic Search(语义搜索)
  - Data Classification(数据分类)
  - Recommendation Systems(推荐系统)
  - Anomaly Detection(异常检测)
- **Embedding 模型选择**
  - Proprietary Models(商用/闭源):OpenAI Embeddings API、Cohere、Gemini Embedding、Jina
  - Open Source Models(开源):Sentence Transformers、Models on Hugging Face
- **Vector Databases(向量数据库)**
  - Purpose and Functionality(用途与原理)
  - Popular Vector DBs(选一个上手):Chroma、Pinecone、Weaviate、FAISS、LanceDB、Qdrant、Supabase、MongoDB Atlas
- **Implementing Vector Search(实现向量检索)**
  - Indexing Embeddings(建立索引)
  - Performing Similarity Search(相似度检索)

### 3.8 RAGs(检索增强生成)

主题:**What are RAGs?**

- RAG = 检索(retriever) + 生成(generator),让回答基于外部知识、更准确且带上下文。
- **RAG Usecases**(RAG 应用场景)
- **RAG vs Fine-tuning**(RAG 与微调的取舍)
- **Implementing RAG(实现流程)**
  - Chunking(切块)
  - Embedding(向量化)
  - Vector Database(向量库)
  - Retrieval Process(检索流程)
  - Generation(生成)
- **Ways of Implementing RAG(实现方式)**
  - Manual Implementation(手动实现)
  - Using SDKs Directly(直接调用 SDK)
  - 框架:LangChain、Haystack、LlamaIndex、RAGFlow

### 3.9 AI Agents & MCP(智能体与模型上下文协议)

主题:**AI Agents**、**Model Context Protocol (MCP)**

#### AI Agents 基础

- Agents Usecases(Agent 应用场景:客服、流程自动化、安全、金融、营销、销售等)
- ReAct Prompting
- Tools & Function Calling(工具与函数调用)
- Multi-agents(多 Agent 系统:协作/竞争)

#### Building AI Agents(构建 Agent)

- Manual Implementation(从零手写 Agent 逻辑)
- 框架 / SDK:
  - OpenAI AgentKit & Agent SDK
  - Claude Agent SDK
  - Vertex AI Agent Builder
  - Google ADK

#### Model Context Protocol (MCP)

- **Core Components(核心组件)**
  - MCP Host
  - MCP Client
  - MCP Server
  - Data Layer(数据层)
  - Transport Layer(传输层)
- **Building an MCP Server(构建 MCP Server)**
  - Building an MCP Client(构建 MCP Client)
  - Connect to Local Server(连接本地 Server)
  - Connect to Remote Server(连接远程 Server)
- 相关节点:**Developing with MCP**、**Skills**、**Apps**

### 3.10 Multimodal AI(多模态)

主题:**Multimodal AI**

- **Multimodal AI Usecases(任务类型)**
  - Image Understanding(图像理解)
  - Image Generation(图像生成)
  - Video Understanding(视频理解)
  - Audio Processing(音频处理)
  - Text-to-Speech(TTS)
  - Speech-to-Text(STT)
- **Implementing Multimodal AI(实现工具/API)**
  - OpenAI Vision API
  - DALL-E API
  - Whisper API
  - Hugging Face Models
  - LangChain for Multimodal Apps
  - LlamaIndex for Multimodal Apps
  - NanoBanana API

### 3.11 Development Tools & AI Assisted Coding(开发工具)

主题:**Development Tools**

- AI 驱动的开发工具:内置 AI 的 IDE(如 Cursor)、上下文捕获工具(Pieces)、浏览器类工具(V0、Claude 等)。
- **AI Assisted Coding Tools(AI 辅助编码工具)**
  - Claude Code
  - Grok Build
  - Codex
  - Gemini
  - OpenCode
  - Replit
- 关联节点:**Vibe Coding**(以自然语言驱动编码的工作方式)

### 3.12 Evaluation & Observability(评测与可观测性)

主题:**LLM Observability**、**LLM Evaluations**、**Regression Testing**

- **LLM Observability(可观测性)**
  - Tracing & logging(链路追踪与日志)
  - Cost/latency monitoring(成本/延迟监控)
  - Production monitoring(生产环境监控)
  - 工具:LangSmith、Langfuse、Helicone、Arize AI
- **LLM Evaluations(评测)**
  - Evaluation Types(评测类型):Deterministic Evals(确定性评测)、Model-Based Evals(模型评测)、Human Evals(人工评测)
  - Evaluation Metrics(评测指标)
  - 工具:DeepEval、RAGAS
- **Regression Testing(回归测试)**:确保修改 Prompt、模型版本、检索策略等之后,之前正常的用例不会退化(LLM 回归测试关注的是"语义失败"——答案仍返回,但事实错误、质量下降或前后不一致)。

### 3.13 Other AI Applications(其他应用)

- 路线图末尾以 **AI Assisted Coding Tools + Vibe Coding** 作为其他 AI 应用的代表。
- 页面提示可继续学习相关专题:Forward Deployed Engineer、Inference Engineering、Prompt Engineering。

---

## 4. 页面 FAQ 摘要

| 问题 | 要点 |
|------|------|
| What is an AI Engineer? | 用预训练模型和现成 AI 工具做应用、改善体验,不从零造模型;区别于 AI Researcher / ML Engineer |
| Is AI engineering a good career choice? | 是。AI 正在改变医疗、金融、交通、娱乐等行业,对 AI 工程师需求持续增长 |
| What is reinforcement learning? | 通过与环境交互、根据奖励/惩罚反馈学习决策策略的机器学习方式,常用于机器人、游戏 AI、自动驾驶等 |
| Do AI Engineers need a degree? | 相关学位有帮助但不是必须,很多人通过在线课程、认证和动手项目自学成才 |
| What is regression testing? | 用测试捕获功能失败;在 AI 场景中特指捕获语义层面的退化(模型更新、Prompt 修改、RAG 变更后答案变差/不一致) |
| What is AI observability? | 观察 LLM 与 AI Agent 的内部行为、性能及输出质量,帮助定位幻觉、token 消耗过高、响应慢等问题 |

## 5. 怎么用这份路线图

- **主线**:先建立 LLM 基础概念 → 学 Prompt 与 Context 工程 → 再进入 Embeddings / RAG / Agents 这三块核心应用能力。
- **贯穿全流程**:AI Safety(尤其 Prompt 注入)与 Evaluation/Observability 不是可选项,要跟着应用一起做。
- **动手项**:向量库"pick one"、Embedding 模型选择、RAG 实现方式、Agent 框架、模型 API 都是给了多个选项——挑一个跑通即可,不必全学。
- 本笔记只做内容梳理;每个节点在 roadmap.sh 页面上还有对应的官方推荐阅读/视频资源列表,需要深入某个主题时回到页面或对应 `content` 文档查看。
