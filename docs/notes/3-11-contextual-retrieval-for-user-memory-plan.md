# 实验规划：Contextual Retrieval for User Memory（实验 3-11）

> 路径：`chapter3/contextual-retrieval-for-user-memory` | 预计专注时间：2-3 小时

---

## 术语

**双层记忆（Dual-Layer Memory）**：常驻的 JSON 卡片（稳定事实，永远在上下文里）+ 按需检索的对话块（原始证据，用到才取）。

**记忆卡片（Advanced JSON Card）**：`{category, card_key, backstory, person, relationship, date_created, ...}`——不只是事实，还记录“从哪来、谁的事、什么时候”。

**情境锚定前缀**：为每个对话块生成的背景摘要（时间、人物、意图），如“本段承接上文，用户确认预订西雅图凯悦酒店三晚”。

**孤立片段（Orphan Chunk）**：“好的，就订这个吧”、“可以，帮我订下来”——脱离上文后不含任何可检索的实体。

**三臂消融（plain / contextual / dual_layer）**：同一批 60 用例，分别只给原始块、给带前缀的块、给“前缀块 + 卡片”。

**LLM Judge**：独立模型对回答打 0-1 分，≥0.6 判通过；另设 hallucination 标记。

---

## 出发点（Why）

3-10 证明前缀能救“块内缺主题词”的法律条文。对话记忆比法条更难：确认句本身**不含任何实体**，而卡片又容易在用户改主意后变成过时事实。这个实验要回答的不是“前缀有没有用”，而是**前缀和结构化卡片各自修哪一类失败，叠加后还能不能继续涨**。

---

## 知识地图（What）

```
Contextual Retrieval for User Memory
├── 对话分块       — 固定窗口 + overlap（三臂共用同一批块）
├── 情境锚定前缀   — LLM 为每块生成时间/人物/意图摘要
├── Advanced JSON Cards
│   ├── 提取       — LLM 从对话抽卡片，失败降级关键词
│   ├── 更新       — update_card 处理改期/改口（不是追加）
│   └── 常驻       — get_context_string() 注入 system prompt
├── Agent          — 卡片先过一遍，再按需调检索工具
└── 评测           — 60 用例 × 3 层 × 3 臂，LLM Judge + 幻觉率
```

---

## 实验目的（Goal）

跑完能回答：
1. 离线 8 条查询里，哪几条 plain 召回失败？前缀把 `hotel_confirm` 从第 3 挪到第 1，补的是什么词？
2. 为什么 contextual 在 L2（跨会话）一点没涨，而 dual_layer 从 75% 跳到 100%？
3. L1 上三臂全是 95%——这说明这项技术的适用边界在哪？

---

## 高 ROI 实验步骤

> 原则：`--mode compare` 零 Key 零服务先跑，把“前缀救什么”看透；三臂结论直接读已归档的 canonical 结果，不必重跑 448 次 API。

| 步骤 | 操作 | 观察什么 |
|------|------|----------|
| 1 | `python main.py --mode compare` | plain 0.625/1.000/0.792 vs contextual 0.750/1.000/0.875——和 3-10 一样，只有 Recall@1 涨 |
| 2 | `python main.py --mode compare --query '我订的西雅图酒店确认了吗，是哪家？'` | gold 块原文只有“可以，帮我订下来”；前綴写进了“凯悦酒店三晚 840 美元” |
| 3 | `python main.py --mode compare --output results/compare.json` | 逐查询名次，找出 rank 从 3→1 的那几条 |
| 4 | `python -c "import json;d=json.load(open('validation/latest.json'));print(json.dumps(d['summary']['aggregate'],indent=1))"` | 三臂 × 三层：L1 95/95/95，L2 75/75/100，L3 65/90/90——**增益是分层的，不是整体的** |
| 5 | 读 `memory_qa_eval.json` 的 12 个块 | 找出哪些块是“孤立片段”，它们的 `context` 补了哪些实体 |

**值得读的代码**：

| 文件 | 读哪里 | 为什么 |
|------|--------|--------|
| `contextual_compare.py` | `evaluate()` 96-135 | 离线对照的口径：同一批块、只换索引文本，BM25 作嵌入代理 |
| `contextual_chunking.py` | 对话块前缀生成 | 前缀里到底放了时间/人物/意图中的哪几项 |
| `advanced_memory_manager.py` | `add_card()` 141、`update_card()` 177、`get_context_string()` 269 | 卡片怎么去重、改口怎么覆盖、注入上下文时怎么截断 |
| `contextual_indexer.py` | `_generate_summary_cards()` 246、`_fallback_extraction()` 385 | LLM 抽卡 + 离线降级，抽取失败时退化成什么 |
| `contextual_agent.py` | `_build_system_prompt()` 151、`_find_relevant_memory_cards()` 465 | 卡片是全量注入还是先筛一遍 |

**跳过**：`main.py` 的交互式菜单、`test_*.py`（13 个）、`demo_agent_logging.py`、`demo_ui_improvements.py`、`contextual_evaluator.py` 的 Judge prompt 细节、`validation/` 的哈希校验

---

## 设计决策

1. **双层而不是二选一**：卡片小、稳定、永远在上下文；对话块大、原始、按需取。卡片回答“是什么”，检索回答“当时怎么说的”——后者是前者的证据
2. **卡片带 `backstory` + `date_created` + `person` + `relationship`**：一条事实必须能追回来源和时点，否则冲突时无法判断谁更新；`update_card()` 覆盖而不是追加，避免同一 key 多条并存
3. **LLM 抽卡 + 关键词降级**：没 Key 时 `_fallback_extraction()` 仍能跑，保证离线可复现；代价是降级路径抽出的卡片质量差很多
4. **三臂共用同一批块**（`fixed_window_indexing: true`）：只改“索引文本”和“喂不喂卡片”两个变量，避免分块差异污染结论
5. **离线用 BM25、在线用神经嵌入**：前者只验方向，后者才是生产口径；README 明确两者不可互换

---

## 失败模式

1. **卡片幻觉是常驻污染**：LLM 抽出一条对话里没有的事实，它会在**每一次**回答里出现；而检索幻觉只污染一次查询。危害量级不同
2. **改口未覆盖**：用户先说周三、后改周五，`update_card` 没触发就变成两张卡并存，模型随机选一张
3. **前缀锚错上文**：确认句的上一块是另一趟行程（用户同期订了机票和酒店），前缀把“就订这个”锚到错误场景——召回率涨了，但排第一的是错答案
4. **前缀同质化**：同一通对话所有块共享“本次通话关于……”的开头，IDF 塌陷（3-10 已实测章节标题前缀收益为 0）
5. **L1 过度设计**：单会话可答的用例上三臂都是 95%，多出来的卡片和前缀只是成本
6. **卡片截断**：`get_context_string(max_cards)` 到上限后按顺序截，可能恰好丢掉与本问相关的那张

---

## 思考题

**机制层**
- 8 条查询里 plain 漏掉哪几条？`hotel_confirm`、`bank_confirm` 的前缀分别补了哪个实体？
- contextual 的 Recall@3 仍是 1.000——这和 3-10 的结论是同一个现象吗？

**设计层**
- 为什么卡片能在 L2 从 75%→100%，前缀却一点不动？L2 缺的是“实体名”还是“说法”？
- 卡片与原始对话冲突时信谁？`date_created` 够不够，还缺什么字段？
- 一条错误卡片的危害为什么大于一条错误检索结果？

**工程层**
- 60 用例 × 3 臂 = 448 次 API、223 万 token。卡片更新与前缀重建，哪个是持续成本？
- 用户有 500 张卡时怎么选进上下文？按类别、按时间还是按问题相关度？

---

## 要跳过的陷阱

- [ ] 不要先跑 `--mode evaluate`：需要 LLM Key + 4242 检索服务；`--mode compare` 完全离线
- [ ] 不要只看 overall 的 95%：分层结构才是结论（L1 无增益、L2 靠卡片、L3 靠前缀）
- [ ] 不要指望 L1 有提升：已经封顶 95%，剩下的 5% 不是检索问题
- [ ] 不要忽略 `hallucination_rate` 那条线：8.3% → 6.7% → 3.3%，双层对幻觉的抑制比通过率更显著
- [ ] 不要把离线 BM25 的 +12.5pp 当成生产收益，3-10 已见 BM25 与 dense 的敏感度差一倍以上

---

## 实验观察（实验后填写）

[待填写]

---

## 检验题答案（实验后填写）

[待填写]
