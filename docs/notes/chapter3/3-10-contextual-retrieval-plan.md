# 实验规划：Contextual Retrieval（实验 3-10）

> 路径：`chapter3/contextual-retrieval` | 预计专注时间：1.5-2 小时

---

## 术语

**孤立块（orphaned chunk）**：分块后失去了指代对象的文本——“该公司营收增长 3%”不知道是哪家公司、哪一年，字面上无可检索的特征词。

**上下文前缀（contextual prefix）**：为每个块单独生成的一句话定位信息（来自哪份文档、哪一章第几条、主体是什么），拼在块文本前一起建索引。

**双索引对照（dual indexing）**：同一批块建两个索引——`plain`（只用 `metadata.original_text`）和 `contextual`（`content` = 前缀 + 原文），只改这一个变量。

**recall@k**：gold 块是否出现在前 k 名；本实验的关键结论全在 **k=1**，k=3/5 基本不变。

**RRF 融合**：两路排名按 `1/(60+rank)` 相加；稀疏路排名差会把稠密路的好结果拽下来。

---

## 出发点（Why）

《宪法》里“国家的根本任务是什么”这句问的是序言，但序言原文没有“宪法”二字；「检察官法什么时候修订」同理。BM25 和 embedding 都只能靠字面/语义相似，块本身不带文档身份，于是正确答案沉到第 2 名以后——**前缀就是把“这份块属于谁、在讲什么”补回索引**。

---

## 知识地图（What）

```
Contextual Retrieval
├── 分块         — 2048 字符 / overlap 200（config.py:211-215）
├── 前缀生成     — 全文 + 目标块 → LLM → ≤100 token 定位句
│                   （contextual_chunking.py:389）
├── 双路建索引   — BM25（本实验）/ dense（Qwen3）/ RRF hybrid
└── 评测         — 15 查询 × recall@1/3/5 + MRR
```

---

## 实验目的（Goal）

跑完能回答：
1. 15 条查询里，哪几条在 plain 下 rank>1、加了前缀后升到第 1？提升是否集中在“查询词不在块内”的那类？
2. 为什么 BM25 的 recall@1 涨 20pp，dense 只涨 6.6pp，hybrid 涨 13.3pp？
3. 前缀如果注入源文没有的事实，检索变好算不算数？

---

## 高 ROI 实验步骤

> 先说明：`compare_retrieval.py` 默认读 `document_store.json`，**该文件不在仓库里**（被 gitignore）。所以第 1 步不能直接跑脚本，先读已归档的 canonical 产物，再用 receipts 离线重建语料。

| 步骤 | 操作 | 观察什么 |
|------|------|----------|
| 1 | `python -c "import json;d=json.load(open('validation/latest.json'));print(json.dumps(d['summary']['methods'],indent=1))"` | 六组数字：BM25 0.60→0.80，dense 0.867→0.933，hybrid 0.733→0.867（recall@1）；k=3/5 几乎不动 |
| 2 | `python -c "import json;e=json.load(open('validation/runs/20260729T205807Z-3_10-35531780/evidence.json'));[print(r['id'],r['rank'],r['gold_chunk_id'],r['query'][:24]) for r in e['results']['plain_bm25']['per_query']]"` | 找出 rank≥2 的 6 条（60% 命中），它们就是前缀要救的对象 |
| 3 | 同上换成 `contextual_bm25`，逐条对比 rank | 看是哪 3-4 条翻到第 1；`q01` 从 rank=2→1 就是“块里没有‘宪法’二字”的典型 |
| 4 | 用 receipts 重建语料（下方脚本），再 `python compare_retrieval.py --per-query` | 本地复现 canonical 的 0.60/0.80，确认前缀就是那三句 |
| 5 | `python compare_retrieval.py --query "国家主席有哪些职权？" --top-k 5` | 并排看 plain vs contextual 的 top-5，以及被打印出来的前缀原文 |

重建语料（22 条 receipt 里存着真实前缀，零 API）：

```bash
python - <<'PY'
import json
run='validation/runs/20260729T205807Z-3_10-35531780/'
store={}
for rec in json.load(open(run+'receipts.json')):
    cid=rec['purpose'].split()[-1]
    chunk=rec['request']['messages'][-1]['content'].split('<chunk>')[-1].split('</chunk>')[0].strip()
    prefix=rec['response']['choices'][0]['message']['content'].strip()
    store[cid]={'content':f'{prefix}\n\n{chunk}','metadata':{'original_text':chunk}}
json.dump(store,open('document_store.json','w'),ensure_ascii=False,indent=1)
print(len(store),'chunks')
PY
```

**值得读的代码**：

| 文件 | 读哪里 | 为什么 |
|------|--------|--------|
| `compare_retrieval.py` | `load_corpus()` 75-100 | 靠 `content.endswith(original_text)` 反切前缀——这个约定决定了“前缀存在哪” |
| `compare_retrieval.py` | `recall_at_k()` 141-160 | 指标只有名次，没有阈值；`MRR` 由 `1/rank` 算 |
| `contextual_chunking.py` | `_generate_chunk_context()` 389-440 | 生产用 prompt：全文 + 块，`max_tokens=100`，`temperature=0.3`，强制同语言 |
| `contextual_chunking.py` | `_generate_document_summary()` 376-387 | 被显式弃用、直接 `return ""`，注释说明“摘要没帮助，给全文” |
| `campaign.py` | `metrics()` 130-153、`rrf()` 122 | canonical 结果口径，RRF 常量 60 与 3-6 一致 |

**跳过**：`agent.py` / `contextual_agent.py` / `contextual_tools.py` 的 Agent 编排、`laws/` 法条正文、`README_LEGAL_INDEXING.md`、`validation/` 的哈希校验逻辑

---

## 设计决策

1. **每块都塞全文，而不是文档摘要**：摘要会丢掉“这一块需要的那一个锚点”（第几条第几款）；代价是 token 量 `O(块数 × 全文)`——22 块花了 228,734 token / $0.034
2. **前缀只进索引，不进最终回复**：`content` 用于建索引，`metadata.original_text` 用于展示与引用；否则用户看到的“原文”里混进了模型生成的字
3. **`max_tokens=100` + 温度 0.3 + 强制同语言**：前缀的职责是定位，不是发挥；短前缀也不会把 BM25 的文档长度归一化打乱太多
4. **离线只验 BM25**：不需要 embedding API 就能看方向；dense/hybrid 的结论来自 canonical run（`campaign.py`），README 明确 `compare_retrieval.py` 不是 canonical 结果
5. **同一批块、同一批查询，只换索引文本**：单变量；`retrieval_eval.json` 的 gold 是人工标注，不是用某个模型跑出来的

---

## 失败模式

1. **前缀注入源文没有的事实**：检索分变高，但用户按前缀去原文找依据时找不到——canonical 的 system prompt 已写死“不得添加源文没有的事实”，但这条只能靠抽查
2. **前缀同质化**：同一文档所有块都以“《中华人民共和国宪法》第三章…”开头，这些词的 IDF 被压到接近 0，前缀等于没写；更糟的是同文档块互相挤占 top-k
3. **前缀只救字面不救语义**：BM25 +20pp，dense 只 +6.6pp，说明前缀给的主要是**身份 token**，不是“语义理解”
4. **RRF 被弱路拖累**：plain hybrid 的 recall@1（73.3%）**低于** plain dense（86.7%）——稀疏路排名太差时，融合反而稀释了稠密路（和 3-6 同一个病）
5. **增量写入绕过前缀生成**：新块直接写 `original_text`，新旧块不同质，检索偏置到旧块
6. **小样本**：15 条、22 块，一条翻转就是 6.7pp；结论方向可信，幅度不可搬家

---

## 思考题

**机制层**
- 哪几条查询在 plain 下 rank>1？加了前缀后 rank 变成几？它们的问句里有没有词是 gold 块里根本不含的？
- 把前缀截成只剩“《中华人民共和国宪法》”四个字，重跑 BM25，能拿回多少提升？剩下的提升来自哪里？

**设计层**
- 为什么 recall@3/@5 一点没变（86.7%/93.3%）？这说明了前缀作用的边界在哪？
- 前缀给的是“文档身份”，那为什么不直接在每个块前拼文件名（零成本）？两者的差距能测出来吗？

**工程层**
- 22 块 228K token。10 万块怎么算？缓存（Anthropic 的 prompt caching 把全文缓存、只换块）能省多少？前缀改版后旧索引怎么办？
- 稠密端只涨 6.6pp——如果预算只够做一件事，你会先做前缀还是先做 rerank？用实验 3-6 的结论支撑你的选择。

---

## 要跳过的陷阱

- [ ] 不要直接跑 `python compare_retrieval.py`：`document_store.json` 不存在，会 FileNotFoundError
- [ ] 不要用 README 的 86.7% 当基准：canonical run 的 contextual BM25 recall@1 是 **80.0%**，两者不一致（README 的 22 块/分块参数可能不同），以 `validation/latest.json` 为准
- [ ] 不要纠结 `--method embedding` 的离线回退，稠密结论直接读 canonical 产物
- [ ] 不要因为 recall@3/5 没涨就认为实验失败——结论本来就是“提升全在 top-1”

---

## 实验观察（实验后填写）

[待填写]

---

## 检验题答案（实验后填写）

[待填写]
