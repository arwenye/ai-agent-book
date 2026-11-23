# Chapter 3-5 · Sparse Embedding / BM25 实验笔记

> 实验路径：`chapter3/sparse-embedding/`  
> 对应书中：实验 3-5「稀疏向量搜索引擎（BM25）」

---

## 术语

**BM25（Best Match 25）**：结合 TF、IDF、文档长度归一化的相关性打分函数，信息检索领域的标准基线。

**TF（Term Frequency）**：词在当前文档中出现的次数，经过饱和处理（k1 控制），多次出现收益递减。

**IDF（Inverse Document Frequency）**：词在语料中出现的文档数越少，区分度越高，得分越高。

**倒排索引（Inverted Index）**：词 → 文档的映射表，检索时直接查词，不需要扫描所有文档。

**k1**：TF 饱和参数（默认 1.5），控制词频对得分的边际贡献递减速度。

**b**：文档长度归一化参数（默认 0.75），b=1 完全归一化，b=0 长文档天然得分高。

**SPLADE**：学习型稀疏检索，用掩码语言模型扩展词项权重，能弥补 BM25 的同义词盲区，需下载模型。

---

## 实验出发点

BM25 在精确关键词和稀有编码（`XK9-2B4-7Q1`）上表现极好，但查询 `cat` 无法命中只含 `kitten` / `feline` 的文档——词面不匹配，倒排索引里就没有候选集。这个实验量化这个边界，并通过 `--explain` 把打分过程完全透明化。

---

## 知识地图

```
稀疏检索（BM25）
├── 倒排索引       — 词 → 文档，O(1) 获取候选集
├── BM25 评分      — IDF × TF饱和项 × 长度归一化
│   ├── k1（词频饱和，默认 1.5）
│   └── b（长度惩罚，默认 0.75）
├── 同义词盲区     — 词面不匹配则根本进不了候选集
└── SPLADE         — 学习型词项扩展，弥补同义词问题（需模型）
```

---

## 架构

```
cli.py
    ↓ 查询
SparseSearchEngine（bm25_engine.py）
    ├── TextProcessor   — 分词（保留错误码、camelCase、技术术语）
    ├── InvertedIndex   — 词 → {doc_id: tf} 映射
    └── BM25
            ├── calculate_idf()      — RSJ IDF，负值 floor 到 1e-6
            ├── calculate_term_score() — IDF × TF饱和项
            └── score_document()     — 对所有查询词求和
```

---

## 核心机制

### BM25 打分公式（`bm25_engine.py` 第 319-321 行）

```python
numerator = tf * (self.k1 + 1)
denominator = tf + self.k1 * (1 - self.b + self.b * (dl / self.avgdl))
score = idf * (numerator / denominator)
```

TF 饱和：tf=1 和 tf=10 的差距远小于线性，k1 越小饱和越快。长文档归一化：dl/avgdl 越大分母越大，分数越低。

### IDF Floor（`bm25_engine.py` 第 294-295 行）

```python
raw_idf = self.calculate_raw_idf(term)
idf = max(raw_idf, 1e-6)
```

RSJ IDF 在小语料中当 df > N/2 时会变负（超过半数文档含该词）。负 IDF 会让匹配反而扣分，所以 floor 到 1e-6。这是个工程细节，小语料必须处理。

---

## 实验观察

**`--eval` 结果**：

```
查询 'model distillation'  recall@5=1.00  MRR=1.00
查询 'HTTP 404 error'       recall@5=1.00  MRR=1.00
查询 'XK9-2B4-7Q1'          recall@5=1.00  MRR=1.00
查询 'BM25 ranking function' recall@5=1.00  MRR=1.00
查询 'cat'                  recall@5=0.00  MRR=0.00  ← 同义词盲区
宏平均  recall@5=0.800  MRR=0.800
```

与稠密检索（3-4）对比：BM25 对精确词召回率 100%，`cat` 完全失败（0.00）；稠密检索对精确词略低（MRR=1.0 但 precision 不完美），但 `cat` 能正确召回 kitten/feline（recall=1.00）。两者互补。

**`--explain` 观察**：查询 `model distillation` 中，"model" 的 BM25 得分高于 "distillation"，原因是 TF 值更高（doc_3 中 "model" 出现 3 次，"distillation" 仅 1 次），TF 对最终分数的贡献盖过了 "distillation" 更高的 IDF。

---

## 检验题回答

**`distillation` vs `model` 的 IDF 哪个更高？**

`distillation` IDF 更高（文档频率低，区分度强），`model` 在语料中出现更普遍。但在 doc_3 上，`model` 的 TF=3 vs `distillation` 的 TF=1，TF 饱和后仍有优势，BM25 总得分中 `model` 贡献更大。这说明：**小语料 + 高 TF 可以盖过 IDF 劣势**。

**BM25 recall@5=0.800，稠密检索 recall@5=1.000，哪个更"好"？**

取决于场景。BM25 对精确词/产品编码/错误码天然准确且速度快（无模型依赖）；稠密检索对语义同义词更好但需要 embedding 服务。实验结果不代表通用结论——语料越大、同义词越多，稠密检索优势越大。

**电商拼写错误（`IPHON15` → iPhone 15）BM25 能召回吗？**

不能，倒排索引精确匹配，`IPHON15` 不在任何文档的词项里，候选集为空。改进方向：分词时加编辑距离（模糊匹配），或在索引层加 n-gram，或引入拼写纠错预处理。

---

## BM25 vs 稠密检索 核心差异

| | BM25（稀疏） | 稠密检索（Dense） |
|--|------------|---------------|
| 同义词 | ❌ 完全漏召回 | ✅ 语义理解 |
| 精确编码/专有名词 | ✅ 极佳 | 一般 |
| 模型依赖 | ❌ 无需模型 | ✅ 需要 embedding 服务 |
| 可解释性 | ✅ `--explain` 完全透明 | ❌ 向量距离难解释 |
| 冷启动 | ✅ 立即可用 | 需要预计算所有向量 |

---

## 个人项目参考

- **BM25 作为 Agent 检索基线**：无依赖、可离线、结果可解释，适合冷启动或工具调用日志检索 → 当语料有大量同义词/跨语言时不够用，此时混合检索（实验 3-6）是自然升级路径
- **`--explain` 模式作为调试工具**：生产检索系统出现"奇怪结果"时，暴露 TF/IDF/长度每个分量是最快的诊断路径 → 适合构建检索系统时内置逐词得分日志
- **小语料的 IDF 陷阱**：df > N/2 时 RSJ IDF 变负，需要 floor；小语料下 IDF 区分度低，k1/b 默认值未必最优 → 语料 < 1000 篇时考虑手动验证几条边界查询
