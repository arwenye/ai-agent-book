# Chapter 3-6 · Hybrid Retrieval Pipeline 实验笔记

> 实验路径：`chapter3/retrieval-pipeline/`  
> 对应书中：实验 3-6「稠密 + 稀疏 + 融合 + 重排」

---

## 实验出发点

BM25 漏语义同义词，稠密检索误召回语义相近但文字不同的文档——两路检索互补。这个实验把"BM25 + Dense → 融合 → 重排"串成一条流水线，用分阶段指标验证：每加一个阶段指标提升多少，以及什么条件下增益为零甚至变负。

---

## 知识地图

```
Hybrid Retrieval Pipeline（4 阶段）
├── Chunk       — 文档切块（字符级滑窗，overlap 保留上下文）
├── Retrieve    — 双路并行
│   ├── BM25（稀疏）  — 精确词/编码强，同义词 recall=0
│   └── BGE-M3（稠密）— 语义同义词强，近似编码难辨
├── Fuse        — 候选集合并
│   ├── RRF    — rank-based，不依赖分数尺度，k=60
│   └── Weighted — score-based，依赖 min-max 归一化
└── Rerank      — 神经重排（bge-reranker-base）
        ⚠ 只排序候选集，不能召回候选集外的文档
```

---

## 架构

```
evaluate.py（实验入口）
    ↓ chunk_text()
文档 chunks（22 chunk / 20 篇文档）
    ↓ 双路并行
BM25Engine.search()   DenseEncoder.encode() + ANN search
    ↓ fuse()（fusion.py）
Hybrid-RRF  /  Hybrid-Weighted
    ↓ CrossEncoderReranker.rerank()（reranker.py）
Hybrid-RRF+Rerank
    ↓ stage_evaluator.py（内部调用，无独立 CLI）
Recall@k / MRR / nDCG@k 分阶段对比表
```

---

## 核心机制

### RRF 融合（`fusion.py` `reciprocal_rank_fusion()`）

```python
score(d) = Σ_r  1 / (k + rank_r(d))   # k=60
```

只用排名，完全丢弃原始分数。BM25 分数 0-10、余弦相似度 0-1，不同尺度的分数无法直接比较，RRF 通过只看排名绕开了这个问题。k=60 压缩了头名的分数优势，让第 2-5 名也有实质权重。

### Weighted 融合（`fusion.py` `weighted_score_fusion()`）

```python
score(d) = Σ_r  w_r * min_max_normalize(score_r(d))
```

先对每路结果做 min-max 归一化到 [0,1]，再加权求和。保留了原始相关性信号，但归一化本身受极值影响——语料里有一个极高分文档，会把其他文档全部压缩到低分区。

### 交叉编码器重排（`reranker.py` 第 171 行）

```python
pairs = [[query, text] for text in texts]
scores = self.model.compute_score(pairs)
```

输入是 `[query, doc]` 配对，模型内部做 full attention——query 的每个 token 都能看到 doc 的 token。比双塔模型精度高，但每篇文档要单独跑一次前向，只能处理已进入候选集的文档。

---

## 实验观察

**各阶段指标（BGE-M3 + bge-reranker-base，12 条查询，Recall@3）**：

```
Stage / Method            Recall@3         MRR      nDCG@3
----------------------------------------------------------------
BM25 (sparse)               0.8333      0.7917      0.8026
Dense                       1.0000      1.0000      1.0000
Hybrid-RRF                  1.0000      1.0000      1.0000
Hybrid-Weighted             1.0000      0.9583      0.9692
Hybrid-RRF+Rerank           1.0000      0.9583      0.9692
```

**关键现象 1：Dense=1.00 但 Hybrid-Weighted MRR=0.9583**

查询 `how vegetation turns light into food`，Dense MRR=1.00，但 Weighted 融合后 MRR=0.50。根因：min-max 归一化受语料里其他文档分数分布的影响，BM25 的强匹配文档拉高了稀疏端的归一化上限，导致 `sem_photo` 的加权分数相对位置下滑，被另一篇文档超过。RRF 因为只用排名，不受这个影响，MRR=1.00。

**关键现象 2：Hybrid-RRF=1.00 但 RRF+Rerank MRR=0.9583（重排反而降分）**

查询 `HTTP-400`，RRF 融合后正确文档 `http_400` 在第 1 位，重排后 MRR 降到 0.50——说明 `bge-reranker-base` 在这组相似度极高的文档（HTTP 错误码簇，文本几乎完全相同只有编号不同）上判断力弱，把 `http_401` 或类似文档打到了更高分。这是交叉编码器在近重复语料上的典型失效场景。

**单查询追踪 `XR-7003`**：

```
[BM25]   1. xr_7003  score=3.36  ← 精确词匹配一击命中
[Dense]  1. xr_7003  score=0.747；2. xr_7006(0.688)；3. xr_7002(0.687) ← 相邻型号分数极近
[RRF]    1. xr_7003  score=0.033 ← BM25 的第1名拉到 1/(60+1)，仍排第1
[Rerank] 1. xr_7003  score=7.24  ← 交叉编码器确认精确编码匹配，分数拉开
```

BM25 精确命中 → Dense 混入近似型号 → RRF 通过 BM25 的排名信号修正 → Rerank 确认。四阶段分工清晰。

---

## 检验题回答

**哪条查询从 BM25 漏召回到稠密修复？**

`reclaiming unused heap space without programmer effort`（垃圾回收）：BM25 MRR=0.00，Dense MRR=1.00。文档含 "Automatic memory management"，查询含 "heap space"/"programmer effort"，词面完全不重叠，BM25 候选集为空，稠密靠语义向量命中。同理，`植物如何把阳光转化为食物` BM25 MRR=0.00（中英文词面不同），Dense MRR=1.00。

**RRF 和 Weighted 在这组语料上哪个更稳定？**

RRF 更稳定：Hybrid-RRF MRR=1.000，Hybrid-Weighted MRR=0.9583。Weighted 在"how vegetation turns light into food"查询上因归一化受干扰而下滑，RRF 完全绕开了分数尺度问题。

**重排在什么条件下会变负？**

语料内部文档高度相似（如 HTTP 错误码簇，文本只有编号不同）时，交叉编码器难以区分细微差异，把近重复文档排到正确文档前面，MRR 下降。这类场景 RRF 融合已经够好，不需要重排。

**重排时延取舍（p99 < 50ms）**：
- 减小 `--rerank-pool`（候选集从 10 降到 5，时延约减半）
- 换更轻量的交叉编码器（如 cross-encoder/ms-marco-MiniLM-L-6-v2 ~80MB）
- 批处理多条查询共享一次前向

---

## 核心差异对比

| | BM25 | Dense | Hybrid-RRF | Hybrid-Weighted |
|--|------|-------|-----------|----------------|
| 精确编码（XR-7003） | ✅ | 一般（邻居混入） | ✅ | ✅ |
| 语义同义词 | ❌ 0.00 | ✅ | ✅ | ✅ |
| 多语言（中→英） | ❌ 0.00 | ✅ | ✅ | ✅ |
| 分数尺度敏感 | — | — | ❌ 不敏感 | ✅ 敏感（归一化易受干扰） |
| 近重复文档 | ✅ 精确 | 差（向量接近） | 中 | 中 |

---

## 个人项目参考

- **重排的前提是候选集质量**：先用 `--no-rerank` 确认 recall 够高，再加重排看 MRR 变化；召回不够时扩 `--top-k` 而不是换更强的重排模型
- **RRF 优先于 Weighted**：Weighted 需要两路分数在同一尺度，小语料 min-max 归一化受极值干扰大；RRF 只用排名，健壮性更好——Weighted 的优势仅在分数本身就包含重要信号（如置信度）时才体现
- **交叉编码器在近重复语料上失效**：编号/代码类文档（XR-7001 ~ XR-7006）文本相差极小，交叉编码器无法区分，重排反而降分；这类语料用 BM25 精确匹配就够，不需要重排
- **stage_evaluator.py 是库而非 CLI**：没有独立入口，`evaluate.py` 在内部调用；不需要单独运行
