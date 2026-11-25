# 实验规划：Agentic RAG for User Memory（实验 3-9）

> 路径：`chapter3/agentic-rag-for-user-memory` | 预计专注时间：2-3 小时

---

## 术语

**用户记忆（User Memory）**：把用户多轮、多会话的对话历史当作知识库——偏好、预约、变更散落在不同对话里，回答问题时需要跨会话检索。

**对话分块（Conversation Chunking）**：按"轮"切分长对话（默认约 20 轮一段），相邻块重叠 2 轮，并附带前后 `contextual_window=2` 轮上下文——检索单元是"一段对话"而不是"一句话"。

**决定性证据（Decisive Evidence）**：回答某问题必须覆盖的事实（如本田预约确认号 `FS-447291`、第二辆车 Model 3 存在），召回率按这些事实是否被检索到计算。

**消歧（Disambiguation）**：多会话场景下，用户提到"我的车"可能指两辆车；正确回答必须同时覆盖两者的服务状态，而不是随便选一辆。

**L1 / L2 / L3 用例层**：L1 单会话可答，L2 跨多会话（如多辆车/多套房），L3 更复杂（时间变更、冲突信息）。共 60 条 YAML，位于 `../user-memory-evaluation/test_cases`。

**检索后端 backend**：`auto`（4242 流水线可达则用，否则本地 BM25）/ `local`（纯离线 BM25）/ `pipeline`（强依赖 4242）。

**证据召回 ≠ 回答正确**：检索到片段只是必要条件；还要检查是否混入其他用户的记忆、旧信息是否被新信息覆盖、模型是否理解了返回内容。

---

## 出发点（Why）

用户问"按我上次的偏好安排吧"，相关偏好可能散落在多次对话里——单次检索的 top-k 只能命中其中一处，系统就会把一半事实当成全部。这个实验要在用户记忆上量化：**多轮迭代检索相比单次检索能补回多少缺失证据，以及怎么判断"补够了"**。

---

## 知识地图（What）

```
Agentic RAG for User Memory
├── 对话分块     — 20 轮/块、overlap 2 轮、上下文增强
├── 索引与检索
│   ├── local BM25（离线，默认回退）
│   └── 4242 混合流水线（稠密+稀疏+融合，可选）
├── 记忆工具（3 个）
│   ├── search_memory(query, top_k)       — 片段检索
│   ├── get_conversation_context(chunk)   — 读前后若干轮
│   └── get_full_conversation(conv_id)    — 读整通对话
├── ReAct Agent  — Reason → Act → Observe，max_iterations=10
└── 评测         — 证据召回（离线）/ LLM 打分 0-1，≥0.6 通过
```

---

## 实验目的（Goal）

运行完这个实验，你应该能回答：
1. `layer2_01_multiple_vehicles` 上 naive 与 agentic 的证据召回各是多少？agentic 第二个查询问了什么？
2. L1 用例上多轮检索还有收益吗？L2 的收益从哪来？
3. 回答错时，如何区分是"没写入 / 没召回 / 召回但没理解"？

---

## 高 ROI 实验步骤

> 原则：`offline-demo` 零 Key 零服务先跑，看检索结构；LLM 生成与评测是可选加深。

| 步骤 | 操作 | 观察什么 |
|------|------|----------|
| 1 | `python main.py --mode offline-demo` | 默认用例的 naive vs agentic 召回（50% → 100%），agentic 靠哪次查询补上第二条证据 |
| 2 | `python offline_demo.py --output results/offline_demo.json` | 落盘结果，逐条对照"决定性事实 → 命中块" |
| 3 | 读 `offline_demo.py` 的 gold markers + `../user-memory-evaluation/test_cases/layer2/01_multiple_vehicles.yaml` | 用例怎么构造跨会话信息，两条事实分别在哪通对话里 |
| 4 | `python main.py --mode batch --category layer1 --backend local` | L1 上 naive 与 agentic 差距是否消失（对比步骤 1 的 L2） |
| 5 | 若有 Key：`python main.py --mode demo` 或 `campaign.py` | 真实 ReAct 轨迹：提出的查询、工具调用顺序、是否停在证据齐备处 |

**值得读的代码**：

| 文件 | 读哪里 | 为什么 |
|------|--------|--------|
| `offline_demo.py` | `DEFAULT_GOLD_MARKERS` + naive/agentic 两段检索逻辑（前 60 行与主流程） | 召回率如何计算、agentic 如何"模拟"多轮，规则完全透明 |
| `chunker.py` | 分块循环与 `contextual` 增强 | 20 轮/块 + overlap 2 + 上下文窗口如何影响可检索性 |
| `tools.py` | `search_memory()` / `get_conversation_context()` / `get_full_conversation()` | 三件工具的粒度差异：片段 → 邻域 → 全文，为什么需要三层 |
| `agent.py` | ReAct 主循环与工具调用解析 | 停止条件、`max_iterations` 截断、轨迹记录方式 |

**跳过**：`demo_agent_logging.py`、`demo_ui_improvements.py`、`verify_test_loading.py`、`validation/`、`LLM_EVALUATION.md` 的评分细节（第一遍不需要）

---

## 设计决策（Design Decisions）

1. **按"轮"分块而非按 token 切**：对话的语义单元是一问一答，按轮切保证块内对话完整；overlap 2 轮防止答案被切在边界上。代价是块较长，需要 top_k 配合
2. **三层工具而非只有 search**：`search` 只给片段，`get_conversation_context` 补邻域，`get_full_conversation` 读全文——先广泛检索、再聚焦读取，避免一开始就灌整通对话
3. **后端 `auto` 回退本地 BM25**：让离线可复现成为默认路径，4242 只是可选增强；实验结论不依赖是否启动服务
4. **评测分两层**：离线算证据召回（零 Key、可复现、是回答质量的上界），LLM 打分（0-1，≥0.6 通过）只在有 Key 时跑

---

## 失败模式（Failure Modes）

1. **记忆污染**：检索跨到其他用户的对话，答案混入他人信息——`filter_test_id` 就是为此存在；离线看是"命中但内容不对"
2. **过时记忆**：用户先说喜欢海边、后来取消旅行，系统仍按旧偏好建议——新信息没有覆盖旧信息，检索召回了旧块
3. **只补齐一半**：多会话问题只召回其中一段对话（如只有本田、没有特斯拉），naive 50% 就是这个现象
4. **空转到迭代上限**：没有停止条件，重复检索同一内容 10 轮后被迫结束
5. **召回正确但理解错误**：块里有答案，模型却读错了适用条件——召回率 100% 但回答仍错，问题在生成不在检索

---

## 思考题（Think）

**机制层**（跑一下就能验证）
- `layer2_01` 上 naive 漏掉的是哪条事实？agentic 的第二次检索用什么查询补上的？

**设计层**（需要想清楚才能回答）
- 用户先说喜欢海边、后来取消旅行，系统应保留哪些记忆，怎样避免给出过时建议？
- 回答错误时，"没写入 / 没召回 / 召回没理解"三个环节如何用现有输出逐一定位？

**工程层**（上线时会遇到的）
- 对话每天增长，分块与索引如何增量更新？overlap 2 轮是否足够防止答案跨块切断？

---

## 要跳过的陷阱

- [ ] 不要先启动 4242 流水线，`--backend local` / `offline-demo` 完全离线，先拿到检索层结论
- [ ] 不要一上来跑 60 条 `campaign.py`（需要 Key，耗时长），先跑单条默认用例把机制看透
- [ ] 不要纠结 `indexer.py` 的持久化格式，关注"块 → 检索 → 工具 → 轨迹"这条主线

---

## 实验观察（实验后填写）

results/report_20261124_174726.txt


---

## 检验题答案（实验后填写）

[待填写]
