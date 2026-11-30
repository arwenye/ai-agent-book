# 实验规划：Agentic RAG（实验 3-8）

> 路径：`chapter3/agentic-rag` | 预计专注时间：2-3 小时

---

## 术语

**Agentic RAG**：让模型在检索循环里自主决策——看到当前证据后决定再检索、改写查询还是停止；和"单次检索→直接回答"的非 Agentic RAG 相对。

**ReAct 循环**：Reason → Act（调用工具）→ Observe（读结果）→ 再 Reason 的迭代模式；本实验每轮最多 10 次迭代（`config.py:221`）。

**证据召回率（evidence recall）**：金标准法条中被检索结果覆盖的比例——回答质量的上界，检索不到证据生成阶段无从谈起。

**子查询分解（subquery decomposition）**：把复杂问题拆成多个可独立检索的子问题，逐一检索后取并集；离线对比中用预写的 `subqueries` 模拟这一行为。

**停止条件（stop condition）**：Agent 判断"证据已齐"的依据；没有它的 Agent 只会空转到 `max_iterations`。

**金标准法条（gold_articles）**：回答某问题所必需的法条编号列表，作为召回率的评测基准。

**离线 BM25 知识库**：`KB_TYPE=offline` 时用进程内 BM25 检索本地 `laws/` 法条语料，零服务零 API。

---

## 出发点（Why）

一次检索往往只能回答问题的一部分。复杂司法问题（如"醉酒过失致人重伤且有盗窃前科如何量刑"）需要同时命中多条法条，单次检索的 top-k 根本覆盖不全。这个实验要量化：**多轮分解检索相比单次检索，证据召回率差多少；以及 Agent 凭什么决定"找齐了"**。

---

## 知识地图（What）

```
Agentic RAG
├── 检索范式对比
│   ├── Non-Agentic — 原问题单次检索，top-k 注入 prompt
│   └── Agentic     — ReAct 多轮：分解/改写 → 检索 → 观察 → 决定下一步
├── 工具层
│   ├── knowledge_base_search(query) — 返回 top-matching chunks
│   └── get_document(doc_id)         — 取回完整文档
├── 停止条件
│   └── max_iterations=10（硬上限）——理想是"证据缺口已补齐"（软判断）
└── 评测
    ├── 离线：证据召回率（无需 LLM）
    └── 端到端：evaluation/evaluate.py（需要 LLM API）
```

---

## 实验目的（Goal）

运行完这个实验，你应该能回答：
1. 7 条离线用例（3 easy / 4 hard）中，简单题和复杂题两范式的证据召回率各是多少？
2. 复杂题单次检索为什么只有个位数召回？缺的是"更多条数"还是"不同的查询"？
3. Agent 该凭什么判断证据已齐，而不是数迭代次数？

---

## 高 ROI 实验步骤

> 原则：`compare_offline.py` 零依赖先跑，建立"检索范式差距"的直觉；LLM 生成路径可选。

| 步骤 | 操作 | 观察什么 |
|------|------|----------|
| 1 | `python compare_offline.py` | 逐题 naive vs agentic 召回率，easy 和 hard 的差距在哪 |
| 2 | `python main.py --kb-type offline --query "醉酒过失致人重伤且有盗窃前科如何量刑" --mode compare` | Agent 轨迹里每轮查了什么、补了哪条法条；非 Agent 只查一次 |
| 3 | 读 `evaluation/offline_qa.json` | 4 条 hard 用例的 `subqueries` 是怎么把一个复杂问题拆开的 |
| 4 | `python main.py --kb-type offline --query "故意杀人罪判几年" --mode compare` | easy 题两范式是否接近 100%——多轮在简单题上有没有额外收益 |
| 5 | 若有 API Key：`python main.py --kb-type offline --query "..." --mode agentic` | 真实 ReAct 轨迹：几轮停止、是否重复检索同一内容 |

**值得读的代码**：

| 文件 | 读哪里 | 为什么 |
|------|--------|--------|
| `compare_offline.py` | `run_case()`（第 41-75 行） | 离线如何"模拟" agent 分解：预写 subqueries + 并集去重，把检索范式和 LLM 规划质量分开 |
| `agent.py` | `query()` 主循环（第 231-360 行） | ReAct 循环结构、tool 调用解析、`max_iterations` 截断 |
| `tools.py` | `knowledge_base_search()` + `get_tool_definitions()` | 工具 schema 如何约束 LLM 的输出，`get_document` 解决什么场景 |

**跳过**：`api_service.py` 外的 HTTP 层、`campaign.py`、`README_LEGAL_INDEXING.md` 的法条索引细节、`validation/`

---

## 设计决策（Design Decisions）

1. **离线对比用手写 subqueries 而非真跑 LLM**：把"多轮检索范式本身的价值"和"LLM 规划能力"两个变量解耦——离线结果代表 Agent 规划完美的上界；替代方案是直接跑 LLM，但结果会混入模型质量和 API 稳定性
2. **证据召回率而非答案正确率做离线指标**：检索层不需要 LLM，完全可复现；且召回是生成的上界——召回不够，答案一定不对；召回够了答案也可能错（生成幻觉），所以它只是必要条件
3. **两条工具而非一条**：`search` 返回片段、`get_document` 返回完整文档——复杂法条（篇幅长、被分块切断）需要先搜到再完整读取，单靠 search 会拿不到全文
4. **max_iterations=10 硬上限**：防死循环的兜底，不是停止条件；真正的停止应由模型判断"证据已齐"

---

## 失败模式（Failure Modes）

1. **无停止条件空转**：模型反复检索同一内容直到用完 10 轮，token 和时延都浪费——轨迹里表现为多条查询高度相似
2. **过早停止**：只找到部分法条就回答，比如量刑题只查到定性条款没查量刑幅度——离线看是 recall < 1.0
3. **对无关片段的过度解释**：检索到的片段和问题无关，模型仍然硬编进答案
4. **子查询分解质量差**：拆出的子问题互相重叠或遗漏关键维度——离线的手写 subqueries 不暴露这个问题，真实 Agent 会出现

---

## 思考题（Think）

**机制层**（跑一下就能验证）
- easy 和 hard 用例上，naive 与 agentic 的召回率各是多少？hard 上 naive 缺的法条长什么样？

**设计层**（需要想清楚才能回答）
- 模型应凭什么判断"证据已齐"，而不是输出长度或调用次数到了上限就结束？
- 离线对比中 agentic 是"预写 subqueries 取并集"，真实 Agent 的轨迹和这个模拟差在哪？模拟高估了什么？

**工程层**（上线时会遇到的）
- 10 轮 × 每轮检索+生成的成本是多少？如何设计一个低成本但可靠的停止条件？

---

## 要跳过的陷阱

- [ ] 不要先跑需要 API 的 `main.py`（agentic 模式需要 LLM key），`compare_offline.py` 零依赖，先用它看检索层差距
- [ ] 不要纠结 `index_local_laws.py` 的法条解析细节，离线 BM25 已经能覆盖实验目的
- [ ] 不要一上来读 `agent.py` 全文（400+ 行），先跑 CLI 看轨迹，再针对性地读主循环

---

## 实验观察（实验后填写）

[待填写]

---

## 检验题答案（实验后填写）

[待填写]
