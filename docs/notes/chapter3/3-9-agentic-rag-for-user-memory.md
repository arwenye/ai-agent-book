# Chapter 3-9 · Agentic RAG for User Memory 实验笔记

> 实验路径：`chapter3/agentic-rag-for-user-memory/`  
> 对应书中：实验 3-9「面向用户记忆的 Agentic RAG」  
> 实验报告：`results/report_20261124_174726.txt`

---

## 术语

**用户记忆（User Memory）**：把用户多轮、多会话的对话历史当作知识库——偏好、预约、变更散落在不同对话里，回答时需要跨会话检索。

**对话分块（Conversation Chunking）**：按轮切分长对话，相邻块有重叠，并附带前后若干轮上下文。

**决定性证据（Decisive Evidence）**：回答必须覆盖的事实（如预约确认号、第二辆车存在），召回率按这些事实是否被检索到计算。

**消歧（Disambiguation）**：用户说"我的车"可能指多辆，正确回答必须覆盖全部对象。

**ReAct 循环**：Reason → Act（调工具）→ Observe → 再 Reason，上限 `max_iterations=10`。

**L1/L2/L3 用例层**：L1 单会话可答、L2 跨多会话、L3 时间冲突与综合推理；共 60 条 YAML。

---

## 实验出发点

用户问"帮我的车约保养，我约了哪些服务"，答案散落在两通不同电话里——单次检索只能命中其中一处，系统会把一半事实当成全部。这个实验要在用户记忆上量化多轮检索的价值，并且练习**如何从轨迹里定位失败**。

---

## 知识地图

```
Agentic RAG for User Memory
├── 对话分块     — 按轮切块 + overlap + 上下文增强
├── 检索后端     — local BM25（默认回退）/ 4242 混合流水线
├── 三件记忆工具
│   ├── search_memory(query, top_k)
│   ├── get_conversation_context(chunk_id)
│   └── get_full_conversation(conversation_id)
├── ReAct Agent  — 工具调用循环，max_iterations=10
└── 评测         — 离线证据召回 / LLM 打分（≥0.6 通过）
```

---

## 架构

```
YAML 用例（60 条，3 层）
    ↓ ConversationChunker.chunk_test_case_conversations()
chunks（每块约 20 轮）
    ↓ MemoryIndexer.add_chunks() → LocalBM25Backend
indexer
    ↓ UserMemoryRAGAgent.query()
ReAct 循环 ── tool_calls ──→ search_memory / get_conversation_context / get_full_conversation
    ↓
AgentTrajectory { iterations[], tool_calls[], final_answer, success }
    ↓
evaluator.py → report（含 iterations / tool_calls 逐条统计）
```

---

## 核心机制

### ReAct 主循环（`agent.py:231-360`）

每轮把消息列表发给 LLM；有 `tool_calls` 就执行并 append 工具结果，`continue`；没有则视为最终答案，`success=True` 并退出。超过 `max_iterations` 时 `success=False`：

```python
if message.tool_calls:
    for tool_call in message.tool_calls:
        result = self._execute_tool(tool_name, arguments)
        messages.append({"role": "tool", "content": json.dumps(result)})
    trajectory.iterations.append(iteration_data)
    continue           # 下一轮
else:
    trajectory.final_answer = message.content
    trajectory.success = True
```

**没有显式的"证据已齐"判断**——唯一的退出信号就是"这一轮 LLM 没再调工具"。上限 10 轮只是兜底。

### 轨迹结构（`agent.py:41-63`）

```python
AgentTrajectory:
  iterations: [{iteration, llm_response, tool_calls: [{tool, arguments, result}]}]
  final_answer, tool_calls, total_time, success
```

每次工具调用的 `arguments`（查询原文）和 `result`（块列表，含 `test_id` / `conversation_id` / `rounds` / `score`）都完整留存——这是诊断失败模式的全部依据，不需要读模型自由文本。

### 三件工具的分工（`tools.py:46-250`）

`search_memory` 返回片段（完整内容不截断）、`get_conversation_context` 读块前后若干轮、`get_full_conversation` 读整通对话。粒度：片段 → 邻域 → 全文，先广搜再聚焦，避免一开始就灌整通对话。

---

## 实验观察

**批量运行（20 条 layer1 用例）**：

```
Total: 20        Successful: 11/20 (55.0%)
Iterations/test: 7.30    Tool calls/test: 1.65
Chunks/test: 3.2         Processing: 27.21s/test
```

**两种失败签名，直接从结构化字段区分**：

| 签名 | 用例 | 含义 |
|------|------|------|
| 10 轮 + 2 次工具调用 | layer1_02/03/04/11/12/13/14 | 在检索和推理之间反复打转，从未满足退出条件 |
| 10 轮 + 0 次工具调用 | layer1_08/15/17 | 一次检索都没发起，纯靠模型自行推理直到上限 |

第二种最值得注意：**0 次工具调用意味着问题出在规划层，不在检索层**。检索质量再好也救不了——因为根本没查。这两类失败如果只看最终答案，表现完全一样（"回答缺信息"），但修法相反：前者要改停止条件或收敛提示，后者要改工具调用引导。

**成功的分布也是双峰的**：

```
2 轮 + 2 次调用：layer1_07/16/18/19/20   ← 首查命中，立即作答
5-10 轮 + 2 次调用：layer1_01/05/06/09/10/14 ← 兜了几圈才收敛
```

说明轮数本身不是质量指标：2 轮可能是又快又准，也可能是过早停止；10 轮可能是穷尽检索，也可能是空转。必须结合"工具调用参数 + 结果覆盖"才能判断。

**L1 层只有 55%**，而 L1 是单会话、理论上一次检索就够的最简单用例——瓶颈明显在 Agent 循环行为，不在检索或分块。这也侧面印证了 README 的判断：区分"写入 / 召回 / 理解"三个环节，比盯着总分更有用。

**成本**：27s/用例 × 60 条 ≈ 27 分钟（L2/L3 还会更长，因为需要更多轮次）。`max_iterations=10` 是主要成本来源，7 个用例跑满 10 轮。

---

## 检验题回答

**L2 跨会话用例上，naive 和 agentic 的召回率差多少？**

离线演示（`offline_demo.py`，默认用例 `layer2_01_multiple_vehicles`）：naive 证据召回 50%，agentic 100%。naive 只命中本田那通电话，漏掉特斯拉；agentic 从首轮结果提取出"还有一辆 Tesla Model 3"这个线索，追加聚焦查询补齐。差距来自**分解查询**，不是 top_k 不够。

**回答错误时，如何区分"没写入 / 没召回 / 召回没理解"？**

按固定顺序查轨迹，前一步失败会掩盖后一步：
1. 写入：把决定性标记（如 `FS-447291`）拿去原始对话文本和分块文本里搜——原文有、块里没有 = 分块切断了
2. 召回：看 `trajectory.tool_calls[*].result` 里有没有该标记——没有则看查询参数，`arguments.query` 里都没出现过相关实体 = 规划失败；出现过但没命中 = 检索失败
3. 理解：标记在某个工具结果里，但 `final_answer` 没用到——生成环节的问题（截断 / 位置 / 冲突事实）

上文的两种失败签名就是这个框架的粗糙版：0 次工具调用直接定位到第 2 步的规划层。

**模型凭什么判断"证据已齐"？**

当前实现没有这个机制——退出条件只是"LLM 这一轮没调工具"，上限 10 轮兜底。这正是 55% 通过率的直接原因之一。更可靠的做法是显式检查：问题涉及的对象/属性清单是否都已被工具结果覆盖，覆盖不全就继续查。本实验的 `offline_demo.py` 用规则模拟了这个过程（发现实体 → 逐个追查）。

---

## 个人项目参考

- **用结构化字段分失败模式，不读自由文本**：`iterations` 和 `tool_calls` 两个数字就能区分"打转"和"没检索"，成本为零；LLM judge 只留给语义正确性判断
- **0 次工具调用是规划层红旗**：任何 Agent 跑满上限且没调用过关键工具，先查 system prompt 和工具描述，而不是换检索模型
- **轮数不是质量指标**：2 轮和 10 轮都可能成功或失败，判定要落在"覆盖了哪些事实"上
- **上限即成本**：跑满 10 轮的用例耗时是快速收敛用例的数倍；收敛提示或显式停止条件既提质量也降成本
- **断言先行**：给每个用例写"必须覆盖的事实列表"（`offline_demo.py` 的 `DEFAULT_GOLD_MARKERS` 模式），失败时直接定位是哪个事实没拿到，比看总分快得多

---

## 未完成

`assertions/` 下已建两个断言文件（`layer2_01_multiple_vehicles.yaml`、`layer3_01_travel_coordination.yaml`），用于"先写断言再跑"的检查流程；对应的检查器脚本（写入 → 召回 → 污染三阶段）尚未实现。
