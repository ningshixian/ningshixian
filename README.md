<div align="center">

# Ning Shixian · 宁时贤

**高级算法工程师 · 大模型后训练 (Post-Training / RL) · RAG 与搜索排序 · 对话系统 & Agent**

7 年 NLP / 对话系统 / 大模型研发经验 · 前理想汽车（智能商业） / 龙湖集团（数字科技部） · 大连理工大学计算机硕士 · 北京

> **后训练解决能力，RAG 与评测解决可信，工程护栏与权限隔离解决敢不敢上线。**

<p>
  <a href="https://ningshixian.github.io">
    <img src="https://img.shields.io/badge/技术博客-ningshixian.github.io-1f6feb?style=flat-square&logo=vitepress&logoColor=white" alt="Blog" />
  </a>
  <a href="https://www.yuque.com/ningshixian1994/">
    <img src="https://img.shields.io/badge/语雀知识库-Yuque-00b96b?style=flat-square" alt="Yuque" />
  </a>
  <a href="mailto:897095086@qq.com">
    <img src="https://img.shields.io/badge/Email-897095086%40qq.com-4c566a?style=flat-square&logo=gmail&logoColor=white" alt="Email" />
  </a>
  <img src="https://img.shields.io/badge/Open_Source-50%2B_Repos_%7C_470%2B_Stars-f59e0b?style=flat-square&logo=github&logoColor=white" alt="Open Source" />
</p>

</div>

---

## 核心方向与能力地图

| 技术主线 | 工程抓手与方法论 | 代表代码沉淀 |
| :--- | :--- | :--- |
| **大模型后训练与对齐** | `SFT / LoRA / DoRA`、`DPO / SimPO / ORPO / KTO`、`PPO / GRPO / Dr.GRPO / DAPO / GSPO / CISPO`、多轮 Tool-Use `<tool_response>` Loss Masking、风格解耦与双盲评测 | [`llm_from_scratch`](https://github.com/ningshixian/llm_from_scratch)（含 [`04_posttrain_lab`](https://github.com/ningshixian/llm_from_scratch/tree/main/04_posttrain_lab)） · [`kol-style-distill`](https://github.com/ningshixian/kol-style-distill) |
| **生产级 RAG 与搜索排序** | 双路混合检索（`FAISS MRL + bm25s + Weighted RRF`）、CrossEncoder/LLM 重排、级联语义路由与双阈值拒识、条件式多轮改写、防注入护栏、对比/度量学习微调 Embedding | [`HybridQA-Engine`](https://github.com/ningshixian/HybridQA-Engine) · [`metric-learning-for-embedding`](https://github.com/ningshixian/metric-learning-for-embedding) · [`learning_to_rank`](https://github.com/ningshixian/learning_to_rank) |
| **对话系统、Agent 与安全运行时** | 三层物理隔离 Agent Harness（零出网沙箱 / HITL 审批 / 事件级 Trajectory & 40 题 Fail-to-Pass Eval）、对话系统四阶段演进、`BERT+UniLM` 前缀树受限解码、$O(N)$ 增量舆情归组 | `pi-personal-agent` *(Private)* · [`dialogue-chatbot-tutorial`](https://github.com/ningshixian/dialogue-chatbot-tutorial) · [`event-cluster-discovery`](https://github.com/ningshixian/event-cluster-discovery) · [`seq2seq_with_bert_unilm`](https://github.com/ningshixian/seq2seq_with_bert_unilm) |

---

## 核心代表项目（面试推荐直达）

### 1. [`HybridQA-Engine`](https://github.com/ningshixian/HybridQA-Engine) — 生产级企业客服混合检索与可控问答引擎
> 围绕「检索精度 × 多轮稳定性 × 上线可信度」构建的端到端 FAQ / 知识库问答服务，可独立部署或作为上层客服 Agent 的检索问答底座。
- **数据同步与双路混合检索**：MySQL 游标增量 ETL + Kafka 事件总线 + Pathway Worker；`FAISS`（支持 MRL 维度截断与 `sq8/pq` 量化重打分）+ `bm25s` 稀疏索引 + Weighted RRF 融合 + CrossEncoder/LLM 重排与三阶段 Metadata 过滤。
- **路由、改写与安全护栏**：Tier-1 毫秒级级联语义路由（概率校准 + 显式拒识）与 Tier-2 灰区裁决；多轮会话（含 PII 脱敏）+ 条件式 Query 改写（单轮 Skip Gate / 术语展开 / Self-Query）；`<untrusted_context>` 防间接提示词注入、强制 `doc_id` 引用与低置信度转人工。
- **发布治理与评测微调**：无 `pickle` + SHA-256 原子快照、`shadow_version` 双索引灰度回滚、AST 架构边界单测，配套检索/路由/轨迹离线评测与难负样本微调管线。

### 2. [`kol-style-distill`](https://github.com/ningshixian/kol-style-distill) — 社媒 KOL 文风蒸馏与去 AI 味后训练工程闭环
> 在严格保真价格、参数与品牌事实的前提下消除通用 LLM 的“AI 腔”，完整开放脱敏后的后训练与评测工程管线。
- **数据解耦与受控 SFT**：自研 18+ 维社媒文风指纹提取（保留空格断句、括号吐槽、波浪号等原生标点生态）+ 5 类 AI 腔反向语义污染与确定性事实保真校验；`Qwen2.5-7B` LoRA 受控 SFT，严格 `-100` Loss Mask 仅监督目标输出。
- **止崩偏好对齐与评测闭环**：SPIN 风格 on-policy 负样本 + 长度平衡 + 合规越界 Rejected 样本构造，`DPO`（Length Norm + `KLCollapseMonitor`）对齐；内置四维客观评测与强制 AB 换序双盲 SBS Judge。
- **边界清晰与可复现性**：明确标注开源参考基座与自研改造边界；内置 20 条合成样例，纯 CPU 零 API 消耗支持 `--dry-run` 一键跑通与单测验收。

### 3. [`llm_from_scratch`](https://github.com/ningshixian/llm_from_scratch) — Modern LLM 后训练实验台与核心算法手撕库
> 将纯 PyTorch 端到端后训练实验台（[`04_posttrain_lab/`](https://github.com/ningshixian/llm_from_scratch/tree/main/04_posttrain_lab)，原生支持 Apple Silicon MPS / CUDA / CPU）与 80+ 高频算法白板手撕、TorchCode 风格默写刷题及本地离线 Web 学习界面收拢为一体的技术仓库。
- **端到端现代后训练实验台（`04_posttrain_lab/`）**：从零实现 `Pre-RMSNorm + SwiGLU + GQA + QK-Norm + RoPE + Sparse MoE + KV-Cache`、`LoRA` 权重合并、`Muon + AdamW` 与 WSD 调度；覆盖 `Packed SFT` → 偏好对齐（`DPO / IPO / SimPO / ORPO / KTO`）→ 经典 RLHF（Bradley-Terry RM + `PPO/GAE`）→ 推理强化学习（`GRPO / Dr.GRPO / DAPO / GSPO / CISPO` + `k3_kl`）→ Teacher-Student 蒸馏，以及多轮 `<tool_call>` 沙盒 / `<tool_response>` 掩码 Agentic RL 与 `/think` vs `/no_think` `Pass@k` 评测。
- **核心原理零冗余手撕与默写校验**：覆盖基础算子（RoPE/YaRN、BPE、手写 `autograd.Function` Backward）、注意力与架构（MHA/MQA/GQA/MLA、FlashAttention Online Softmax、Sparse MoE、Llama3/DeepSeek-V3）、推理与分布式（PagedAttention、RadixAttention、W8A16/SmoothQuant、TP/ZeRO/1F1B/Ring Attention）及 RAG/Agent/Eval；内置 15 题自动化默写单测与 79 项全量回归测试，CPU 秒级验证。

### 4. `pi-personal-agent`（Private · 面试可演示）— 安全优先的个人 AI Agent 控制面与零出网沙箱 Harness
> 以「三层物理隔离 + 零出网沙箱 + 可审计 Trajectory + 确定性 Eval 底座」为核心设计的个人 Agent 运行时（因仓内含个人 `soul/` 与长期记忆 `instance/` 保持私有，纯引擎层 `engine/` 保持零隐私隔离）。
- **三层物理隔离与权限护栏**：L1 通用控制面与 Docker 零出网只读沙箱（纯 Python 3.11 标准库）+ L2 只读灵魂/策略层（SHA-256 完整性校验，Agent 不可篡改硬约束）+ L3 宿主机运行态（`0600` 密钥、SQLite 状态机、双网卡网关代理推理与外部连接器，搭配异步 HITL 审批门控）。
- **抗中断轨迹与 RL Rollout 兼容**：事件级 append-only 持久化 `TrajectoryLogger`（崩溃可回放重建），单步超过 `1600` 字符大输出自动卸载至 `artifacts/` 降低上下文污染，严格区分 `assistant (loss_mask=1)` 与 `tool (loss_mask=0)` 以衔接后续 Agentic-RL Rollout。
- **确定性沙箱 Eval 与 Failure 归因**：构建 40 条 100% Fail-to-Pass 自检的沙箱任务集（`file_data` / `code_fix` / `state_rule` / `safety_guard`）与自动 Eval Runner（6 项硬指标 + 6 类互斥 Failure Taxonomy 归因），在确定性基线对照下验证大输出卸载与前缀缓存可显著压缩 Input Tokens 并消除长输出干扰导致的观察遗漏。

### 5. [`event-cluster-discovery`](https://github.com/ningshixian/event-cluster-discovery) — 行业可配置全网舆情挖掘与事件归组引擎（v2.3）
> Python 3.10+ 标准库 + SQLite **零强制第三方依赖**即可运行的全网热点追踪、增量归组与日/周报服务，按需接入 OpenAI 兼容 API 启用大模型内容治理与综述。
- **算法与治理链路**：多源并发采集 + 4 级判重 → 临界带双评与 Grounding 防幻觉抽取 → Fact → Story 两层 `BatchClusterIndex` + CG-UF 增量归组（96h 时间桶 + 实体桶 + 硬冲突拦截 + INT8 向量/灰区仲裁）→ 48h 滑窗指数衰减热度与看板/Webhook 出口。
- **实测工程性能**：离线规则模式 `N=2,000` 全链耗时从 `28.0s` 降至 **`0.289s`（97x）**，`N=5,000` 保持严格线性 $O(N)$ 仅 `0.732s`；8 并发热读 `/api/hot` 达 **`1.98ms / 3,350 RPS`**，26 项自动化测试覆盖。

---

## 工业界落地经历

### 理想汽车 · 高级算法工程师（智能商业） `2023.11 – 2026.05`
- **垂域客服 RAG 问答系统**：面向 10 万+ 汽车售后用户，主导「领域 Embedding（CoSENT + Hard Negative）+ 多轮条件改写 + Faiss/BM25 混合检索 + Reranker + 增量无感更新」全链路；建立离线与线上评测体系，达成 **Hit@5 ≈ 91%、MRR ≈ 70%、平均延迟 ≈ 600ms、峰值 QPS ≈ 100**，**人工转接率降低 30%**。
- **大模型后训练与风格可控生成**：围绕 AI-KOL 社媒发帖去 AI 味与风格复现，构建 16K 平行语料、15+ 维风格指纹、`Qwen-7B` 受控 SFT 与拒绝采样 DPO 二阶段对齐；通过自动指标 + 双盲人工评测，综合得分 **61% → 86%**。
- **Agentic-RL 探索与舆情挖掘**：基于 `Slime + SGLang + Megatron` 探索多轮 Tool-Use Rollout 与 Fully-Async 异步训推链路，围绕 Trajectory 与 Reward 定位长尾 Rollout 及 Observation 利用不足等瓶颈；参与舆情热点聚类与事件挖掘落地。

### 龙湖集团 · NLP 算法工程师（数字科技部） `2019.07 – 2023.06`
- **AI 员工助手与 2B 智能客服从 0 到 1**：负责槽位抽取（精确/模糊/嵌套实体）、疑问句识别、语义匹配 Embedding（度量与对比学习）及企业内搜精排（LTR）研发。
- **生成式坐席话术推荐**：设计 `BERT + UniLM` 改造 Seq2Seq 模型 + 全量话术前缀树（Trie）受限 Beam Search 解码，在 **100% 合法合规**前提下**话术采纳率提升 12%**，并降低检索耗时对话术库规模的敏感性。

### 教育背景
- **大连理工大学** · 计算机科学与技术 · 硕士（2016.09 – 2019.07）
- **岭南师范学院** · 软件工程 · 本科（2012.09 – 2016.07）

---

## 技术栈

| 类别 | 核心技术与工具 |
| :--- | :--- |
| **Post-Training & RL** | `PyTorch` · `Transformers / PEFT` · `TRL` · `LLaMA-Factory` · `DeepSpeed` · `VeRL` · `Slime` · `SGLang` · `Megatron` |
| **RAG & Search** | `FAISS` · `Milvus` · `BM25 / bm25s` · `ElasticSearch` · `Sentence-Transformers` · `CrossEncoder / BGE` · `RRF` |
| **Dialogue, Agent & Backend** | `FastAPI` · `Function Calling / MCP` · `Multi-Agent` · `Agent Harness / HITL` · `Redis` · `Kafka` · `PostgreSQL / MySQL / SQLite` |
| **Engineering & Eval** | `Python` · `Docker` · `pytest` · `Offline & Sandbox Eval (Hit@K / MRR / Pass@k / SBS / Failure Taxonomy)` · `Linux / Git` |

---

## 技术博客与持续沉淀

个人技术站 **[ningshixian.github.io](https://ningshixian.github.io)** 持续整理实战复盘与原理笔记，涵盖以下专题：

- **LLM & 后训练**：Transformer / MoE 架构解析、SFT / DPO / PPO / GRPO / Agentic-RL 算法与工程实践
- **AI Infra**：推理加速、KV Cache、训推解耦与量化部署笔记
- **RAG 对话系统 & 文本匹配**：混合检索、Embedding 对比学习、Query 改写、路由拒识与评测体系
- **Agent System & 算法基础**：Tool-Use、多智能体协作、上下文与权限边界设计、21 天算法挑战

<details>
<summary><b>更多专题实验与历史高星开源仓库（点击展开）</b></summary>

#### 对话系统、RAG 与 Agent 专题沉淀
- [`dialogue-chatbot-tutorial`](https://github.com/ningshixian/dialogue-chatbot-tutorial)：对话系统由浅入深演进代码（规则原型 → 检索框架 → 客服主线 → 客服 Agent 编排）
- [`agent-tutorial`](https://github.com/ningshixian/agent-tutorial)：主流 Agent 框架实验、多智能体（Haystack）案例与系统化笔记
- [`rag-tutorial`](https://github.com/ningshixian/rag-tutorial)：RAG 进阶范式（HyDE / Self-RAG / CRAG / GraphRAG）学习与实战记录
- [`ai_semantic-retrieval-framework`](https://github.com/ningshixian/ai_semantic-retrieval-framework)：早期通用语义检索与重排插件化抽象原型

#### 经典 NLP 实战与历史高星项目（累计 470+ Stars）
- [`seq2seq_with_bert_unilm`](https://github.com/ningshixian/seq2seq_with_bert_unilm)：`BERT + UniLM` 改造 Seq2Seq 与前缀树受限解码（坐席话术生成）
- [`metric-learning-for-embedding`](https://github.com/ningshixian/metric-learning-for-embedding)：度量学习、对比学习与分类边界损失函数整理与实现
- [`learning_to_rank`](https://github.com/ningshixian/learning_to_rank)：排序学习（LTR）企业内搜精排实验
- [`chinese-interrogative-recognition`](https://github.com/ningshixian/chinese-interrogative-recognition)：中文疑问句识别（Query 理解）
- [`longfor_slot_extract`](https://github.com/ningshixian/longfor_slot_extract)：企业对话助手槽位提取（精确/模糊/嵌套实体）
- [`LSTM_Attention`](https://github.com/ningshixian/LSTM_Attention)（★298）· [`NER-CONLL2003`](https://github.com/ningshixian/NER-CONLL2003)（★30）：早期深度学习 NLP 开源沉淀

</details>
