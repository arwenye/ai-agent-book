# 实验规划：Hybrid Retrieval Pipeline（实验 3-6）

> 路径：`chapter3/retrieval-pipeline` | 预计专注时间：2-3 小时

---

## 术语

**RRF（Reciprocal Rank Fusion）**：倒数排名融合，每路检索结果按排名而不是分数融合，公式 `1/(k+r)`，k=60 防止头名垄断，k 越大分数差距越小。

**加权融合（Weighted Fusion）**：直接对各路检索的分数加权求和，依赖两路分数在同一尺度上可比，尺度差异会影响结果。

**神经重排（Neural Reranking）**：用交叉编码器（cross-encoder）对候选集重新打分，计算代价高，只处理已进入候选集的文档——不能召回从未进入候选集的文档。

**候选集（Candidate Pool）**：融合后进入重排阶段的文档集合，由 `top_k` 参数控制大小；候选集之外的文档即使相关也永远不会出现在最终结果中。

**bge-reranker-base**：BGE 系列交叉编码器，输入 (query, doc) 对直接输出相关性分数，精度高但耗时约 100-200ms（20 文档）。

**BM25 baseline**：纯稀疏检索，`--no-dense --no-rerank` 完全离线，零模型依赖，作为混合流水线的对比基准。

---

## 出发点（Why）

BM25 和稠密检索各有盲区——BM25 漏同义词，稠密检索误召回语义相近但不精确的文档。这个实验要回答：**融合能否弥补单路检索的弱点，重排在什么条件下才有增益**。

---

## 知识地图（What）

```
Hybrid Retrieval Pipeline（4 阶段）
├── 1. Chunk     — 文档切块
├── 2. Retrieve  — 双路并行
│   ├── BM25（稀疏）  — 精确词/编码强
│   └── BGE-M3（稠密）— 语义同义词强
├── 3. Fuse      — 候选集合并
│   ├── RRF（rank-based，不依赖分数尺度）
│   └── Weighted（score-based，依赖尺度对齐）
└── 4. Rerank    — 神经重排（bge-reranker-base）
        ⚠ 只能提升排名，不能找回候选集外的文档
```

---

## 实验目的（Goal）

运行完这个实验，你应该能回答：
1. 纯 BM25 和 Hybrid-RRF 在同一组查询上，recall@5 / MRR 各是多少？差值从哪里来？
2. 重排把哪条查询的 MRR 提升了，哪条没变？为什么？
3. 加权融合和 RRF 在分数尺度差异大时，哪个更稳定？

---

## 高 ROI 实验步骤

> 原则：先跑起来看输出，再提问题，再动手验证，不要先读代码。

| 步骤 | 操作 | 观察什么 |
|------|------|----------|
| 1 | `python evaluate.py --no-dense --no-rerank` | 纯 BM25 baseline，recall@5 / MRR；哪条查询漏召回？ |
| 2 | `python evaluate.py --no-rerank` | 加入稠密后，哪些漏召回被修复？哪些没变？ |
| 3 | `python evaluate.py` | 完整流水线（含重排），MRR 对比步骤 2 是否提升？ |
| 4 | `python evaluate.py --query "XR-7003"` | 单查询追踪：BM25/Dense/Hybrid 各排到什么位置 |
| 5 | `python evaluate.py --embed-model /data/ai-model/ywh/BAAI_bge-m3/models/BAAI--bge-m3/snapshots/master --pooling cls` | 结果表里同时输出 RRF 和 Weighted 两列，直接对比 |

**值得读的代码**：

| 文件 | 读哪里 | 为什么 |
|------|--------|--------|
| `fusion.py` | `rrf_fusion()` 和 `weighted_fusion()` | RRF k=60 如何影响分数，rank vs score 的核心区别 |
| `reranker.py` | 主打分函数 | 交叉编码器的输入格式，以及为什么只处理候选集 |
| `stage_evaluator.py` | 各阶段 recall 计算 | 看"候选集大小 vs 最终 recall"的关系，定位瓶颈在融合还是重排 |

**跳过**：`main.py`（FastAPI 服务层）、`server.py`（HTTP 入口）、Docker 相关配置


python evaluate.py --no-dense --no-rerank
耗时: 1.06s
------------------------------------------------------------------------------
Stage / Method            Recall@3         MRR      nDCG@3
------------------------------------------------------------------------------
BM25 (sparse)               0.8333      0.7917      0.8026
------------------------------------------------------------------------------
读表：从上到下逐步加入 稠密检索 / 融合 / 重排 阶段，观察指标的变化。
==============================================================================

逐条查询 MRR 明细（1.00=正确文档排在第 1 位；粗看哪一路在哪类查询上翻车）
------------------------------------------------------------------------------
Query                                        BM25  Dense    RRF    Wgt Rerank
------------------------------------------------------------------------------
XR-7003                                      1.00      -      -      -      -
XR-7005                                      1.00      -      -      -      -
HTTP-403                                     1.00      -      -      -      -
HTTP-400                                     1.00      -      -      -      -
Alexander Humphrey                           1.00      -      -      -      -
a beginner friendly language with tidy...    1.00      -      -      -      -
reclaiming unused heap space without p...    0.00      -      -      -      -
how vegetation turns light into food         0.50      -      -      -      -
hiding a note so eavesdroppers cannot ...    1.00      -      -      -      -
植物如何把阳光转化为食物                                 0.00      -      -      -      -
how does water move between the ocean ...    1.00      -      -      -      -
how are volcanoes formed from molten rock    1.00      -      -      -      -
==============================================================================

python evaluate.py --no-rerank \
  --embed-model /data/ai-model/ywh/BAAI_bge-m3/models/BAAI--bge-m3/snapshots/master \
  --pooling cls

耗时: 1.17s
------------------------------------------------------------------------------
Stage / Method            Recall@3         MRR      nDCG@3
------------------------------------------------------------------------------
BM25 (sparse)               0.8333      0.7917      0.8026
Dense                       1.0000      1.0000      1.0000
Hybrid-RRF                  1.0000      1.0000      1.0000
Hybrid-Weighted             1.0000      0.9583      0.9692
------------------------------------------------------------------------------
读表：从上到下逐步加入 稠密检索 / 融合 / 重排 阶段，观察指标的变化。
==============================================================================

逐条查询 MRR 明细（1.00=正确文档排在第 1 位；粗看哪一路在哪类查询上翻车）
------------------------------------------------------------------------------
Query                                        BM25  Dense    RRF    Wgt Rerank
------------------------------------------------------------------------------
XR-7003                                      1.00   1.00   1.00   1.00      -
XR-7005                                      1.00   1.00   1.00   1.00      -
HTTP-403                                     1.00   1.00   1.00   1.00      -
HTTP-400                                     1.00   1.00   1.00   1.00      -
Alexander Humphrey                           1.00   1.00   1.00   1.00      -
a beginner friendly language with tidy...    1.00   1.00   1.00   1.00      -
reclaiming unused heap space without p...    0.00   1.00   1.00   1.00      -
how vegetation turns light into food         0.50   1.00   1.00   0.50      -
hiding a note so eavesdroppers cannot ...    1.00   1.00   1.00   1.00      -
植物如何把阳光转化为食物                                 0.00   1.00   1.00   1.00      -
how does water move between the ocean ...    1.00   1.00   1.00   1.00      -
how are volcanoes formed from molten rock    1.00   1.00   1.00   1.00      -
==============================================================================

python evaluate.py \
  --embed-model /data/ai-model/ywh/BAAI_bge-m3/models/BAAI--bge-m3/snapshots/master \
  --pooling cls \
  --reranker-model /data/ai-model/ywh/BAAI_bge-reranker-base

耗时: 1.32s
------------------------------------------------------------------------------
Stage / Method            Recall@3         MRR      nDCG@3
------------------------------------------------------------------------------
BM25 (sparse)               0.8333      0.7917      0.8026
Dense                       1.0000      1.0000      1.0000
Hybrid-RRF                  1.0000      1.0000      1.0000
Hybrid-Weighted             1.0000      0.9583      0.9692
Hybrid-RRF+Rerank           1.0000      0.9583      0.9692
------------------------------------------------------------------------------
读表：从上到下逐步加入 稠密检索 / 融合 / 重排 阶段，观察指标的变化。
==============================================================================

逐条查询 MRR 明细（1.00=正确文档排在第 1 位；粗看哪一路在哪类查询上翻车）
------------------------------------------------------------------------------
Query                                        BM25  Dense    RRF    Wgt Rerank
------------------------------------------------------------------------------
XR-7003                                      1.00   1.00   1.00   1.00   1.00
XR-7005                                      1.00   1.00   1.00   1.00   1.00
HTTP-403                                     1.00   1.00   1.00   1.00   1.00
HTTP-400                                     1.00   1.00   1.00   1.00   0.50
Alexander Humphrey                           1.00   1.00   1.00   1.00   1.00
a beginner friendly language with tidy...    1.00   1.00   1.00   1.00   1.00
reclaiming unused heap space without p...    0.00   1.00   1.00   1.00   1.00
how vegetation turns light into food         0.50   1.00   1.00   0.50   1.00
hiding a note so eavesdroppers cannot ...    1.00   1.00   1.00   1.00   1.00
植物如何把阳光转化为食物                                 0.00   1.00   1.00   1.00   1.00
how does water move between the ocean ...    1.00   1.00   1.00   1.00   1.00
how are volcanoes formed from molten rock    1.00   1.00   1.00   1.00   1.00
==============================================================================

python evaluate.py \
  --embed-model /data/ai-model/ywh/BAAI_bge-m3/models/BAAI--bge-m3/snapshots/master \
  --pooling cls \
  --reranker-model /data/ai-model/ywh/BAAI_bge-reranker-base --query "XR-7003"

==============================================================================
单条查询逐阶段排名追踪   query = 'XR-7003'
语料 20 篇 → 22 chunk   设备=cuda
==============================================================================

[BM25 (sparse)]
  1. xr_7003        score=  3.3578  Product model XR-7003 is a smartphone available now.

[Dense]
  1. xr_7003        score=  0.7470  Product model XR-7003 is a smartphone available now.
  2. xr_7006        score=  0.6884  Product model XR-7006 is a smartphone available now.
  3. xr_7002        score=  0.6873  Product model XR-7002 is a smartphone available now.
  4. xr_7005        score=  0.6775  Product model XR-7005 is a smartphone available now.
  5. xr_7004        score=  0.6771  Product model XR-7004 is a smartphone available now.

[Hybrid-RRF]
  1. xr_7003        score=  0.0328  Product model XR-7003 is a smartphone available now.
  2. xr_7006        score=  0.0161  Product model XR-7006 is a smartphone available now.
  3. xr_7002        score=  0.0159  Product model XR-7002 is a smartphone available now.
  4. xr_7005        score=  0.0156  Product model XR-7005 is a smartphone available now.
  5. xr_7004        score=  0.0154  Product model XR-7004 is a smartphone available now.

[Hybrid-Weighted]
  1. xr_7003        score=  2.0000  Product model XR-7003 is a smartphone available now.
  2. xr_7006        score=  0.8603  Product model XR-7006 is a smartphone available now.
  3. xr_7002        score=  0.8577  Product model XR-7002 is a smartphone available now.
  4. xr_7005        score=  0.8343  Product model XR-7005 is a smartphone available now.
  5. xr_7004        score=  0.8334  Product model XR-7004 is a smartphone available now.

[Hybrid-RRF+Rerank]
  1. xr_7003        score=  7.2404  Product model XR-7003 is a smartphone available now.
  2. xr_7004        score=  4.2298  Product model XR-7004 is a smartphone available now.
  3. xr_7002        score=  3.1281  Product model XR-7002 is a smartphone available now.
  4. xr_7006        score=  0.4864  Product model XR-7006 is a smartphone available now.
  5. xr_7001        score=  0.3830  Product model XR-7001 is a smartphone available now.
==============================================================================

---

## 设计决策（Design Decisions）

1. **RRF k=60 而非 k=1**：k 越小，第 1 名分数越高（1/(1+1)=0.5 vs 1/(60+1)≈0.016），导致第一名垄断优势放大。k=60 是经验值，让中间排名也有实质权重，融合更均衡

2. **重排在融合之后而非每路检索之后**：交叉编码器计算代价 O(n×query)，对全量文档重排不可行；先融合把候选集压到 20-50 个，再重排才实际——代价是候选集外的文档永远进不来

3. **默认用 MiniLM-L6-v2 而非 BGE-M3**：MiniLM ~90MB 且大概率已缓存，实验可完全离线；BGE-M3 路径已知（`/data/ai-model/ywh/BAAI_bge-m3/models/BAAI--bge-m3/snapshots/master`），需要时用 `--embedding-model` 切换

---

## 失败模式（Failure Modes）

1. **候选集瓶颈**：召回没提升时先看候选集大小——如果正确文档在融合后就不在 top_k 里，重排无法修复；应先检查召回再分析排序
2. **加权融合分数尺度不对齐**：BM25 分数可能在 0-10，稠密分数在 0-1，直接加权 BM25 会压制稠密——需要归一化或用 RRF 绕过这个问题
3. **重排无增益**：如果候选集已经按相关性很好地排列，重排 MRR 不变甚至下降——说明融合质量已经够好，或重排模型和语料不匹配

---

## 思考题（Think）

**机制层**（跑一下就能验证）
- 步骤 2 对比步骤 1，哪条查询的 recall 从 0 变成了 1？（找出稠密检索的贡献）

**设计层**（需要想清楚才能回答）
- RRF k=60 和 k=1 在这组语料上，哪个 Hybrid 指标更高？为什么 k 值影响融合效果？
- 如果稠密检索的 top_k=5，BM25 的 top_k=20，融合后候选集有多少个文档（考虑重叠）？

**工程层**（上线时会遇到的）
- 重排 100-200ms/次，如果需要 p99 < 50ms，可以做哪些取舍？（提示：候选集大小、批处理）

---

## 要跳过的陷阱

- [ ] 不要先启动服务（port 4242/4240/4241），`evaluate.py` 完全离线，等实验跑完再看 API 层
- [ ] 不要纠结 bge-reranker 的权重初始化，重点是输入格式和候选集大小对结果的影响

---

## 实验观察（实验后填写）

[待填写]

---

## 检验题答案（实验后填写）

[待填写]
