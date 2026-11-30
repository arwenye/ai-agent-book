# Chapter 3-4 · Dense Embedding 实验笔记

> 实验路径：`chapter3/dense-embedding/`  
> 对应书中：实验 3-4「稠密向量相似性搜索」

---

## 术语

**稠密向量（Dense Embedding）**：文本被编码成高维浮点向量（本实验 1024 维），语义相近的文本向量距离近。

**ANN（Approximate Nearest Neighbor）**：近似最近邻搜索，以一定召回损失换取速度，不保证找到距离最近的向量。

**ANNOY**：树结构 ANN 索引，`n_trees` 控精度，建索引快、内存低，删除需重建。

**HNSW**：图结构 ANN 索引，`ef_search` 控搜索深度，召回高但内存大，支持增量更新。

**recall@k**：前 k 个结果中，真正相关文档占所有相关文档的比例。

**MRR（Mean Reciprocal Rank）**：第一个相关结果排名的倒数均值。

**表示误差**：嵌入模型把语义不相关的文本编码到相近位置，即使 ANN 精确找到了最近邻，结果仍然不相关。

**近似误差**：ANN 索引没找到真正最近的向量，属于索引算法层面的精度损失。

---

## 实验出发点

关键词检索（BM25）遇到同义词就漏召回——`kitten` 和 `feline` 对 BM25 而言和 `cat` 毫无关系。稠密检索通过向量语义弥补这个缺陷，但引入了两层新误差：**嵌入模型能否正确表示语义**（表示误差），以及 **ANN 索引是否真找到了最近邻**（近似误差）。这个实验把两层误差分开观察。

---

## 知识地图

```
稠密检索
├── 文本 → 向量（嵌入模型，BGE-M3）
│   └── 表示误差：模型语义理解能力的上限
│
└── 向量 → 相似文档（ANN 索引）
    ├── ANNOY（树，静态，n_trees 控精度）
    └── HNSW（图，动态，ef_search 控精度）
        └── 近似误差：ANN vs 精确搜索的召回差
```

---

## 架构

```
cli.py（实验入口）
    ├── --eval          → DenseEncoder.encode() → 精确暴力检索 → recall@k / MRR
    ├── --compare-ann   → 合成向量 → ANNOY / HNSW → recall vs 精确搜索
    └── -q <query>      → DenseEncoder.encode() → ANN 检索 → top-k 结果

main.py（FastAPI HTTP 服务，实验不需要启动）
```

---

## 核心机制

### `DenseEncoder.encode()`（`cli.py` 第 85-118 行）

BGE-M3 用 CLS 池化（`[0]` 位置的 token），多数 sentence-transformers 模型用 mean 池化。`pooling=auto` 通过模型名自动判断：

```python
pooling = "cls" if "bge" in model_name.lower() else "mean"
```

输出向量经 L2 归一化，使余弦相似度等价于点积，简化后续距离计算。

### `--compare-ann` 合成向量实验（`cli.py`）

用随机生成的向量测索引性能，完全离线，剥离表示误差干扰。ground truth = 精确暴力检索结果，recall = ANN 找回的精确邻居比例。这个设计专门测近似误差，不混入语义质量。

### 内置语料设计（`cli.py` 第 34-72 行）

12 篇文档，5 条标注查询，刻意加入了同义表达：
- `doc_7`（kitten）、`doc_8`（feline）不含字面 "cat"——考验语义召回
- `doc_3`/`doc_4` 是 distillation 两种写法——测同义表达

这些文档正是 BM25（实验 3-5）会漏召回的场景。

---

## 实验观察

**语义召回验证**（BGE-M3，`a cat playing`）：

```
#1  doc_7  cos=0.6590  A Playful Kitten   ← 含 kitten，无字面 cat
#2  doc_8  cos=0.5158  Silent Hunter      ← 含 feline，无字面 cat
#3  doc_12 cos=0.4255  Gradient Descent   ← 不相关，表示误差
```

top-2 正确召回同义词文档（recall=1.0），但第 3 位出现了 Gradient Descent——这是**表示误差**的直接证据：模型把 "gradient descent" 编码到了与 "cat playing" 较近的位置，ANN 精确找到了最近邻，但结果不相关。

**--eval 结果**（BGE-M3，5 条查询）：

```
宏平均  recall@5=1.000  precision@5=0.320  MRR=1.000
```

5 条查询全部精确召回，相关文档均排在 top-1。内置语料设计偏简单，模型效果接近上限。

**ef_search 对 HNSW recall 的影响**（3000 条 128 维合成向量，top-10）：

| ef_search | recall@10 | 平均查询延迟 |
|-----------|-----------|------------|
| 20        | 0.564     | 0.060 ms   |
| 100       | 0.945     | 0.135 ms   |
| 200       | 0.991     | 0.218 ms   |
| 2000      | 1.000     | 0.894 ms   |

- ef_search 20→200：召回从 0.564 → 0.991，延迟从 0.06 → 0.22 ms（约 3.6×）
- ef_search 20→2000：召回从 0.564 → 1.000，延迟从 0.06 → 0.89 ms（约 15×）
- 召回提升是非线性的——从 20→200 收益最大，200 之后边际递减

---

## 检验题回答

**ef_search 从 20 → 200 召回和延迟各增长多少，增速是否线性？**

召回 0.564 → 0.991（+75.7%），延迟 0.060 → 0.218 ms（+263%）。非线性——延迟增长比召回快，高 ef_search 时边际收益急剧下降（200→2000 召回只涨 0.9%，延迟增 4×）。

**合成向量实验证明 HNSW 比 ANNOY 召回高，这个结论在真实文本上一定成立吗？**

不一定。合成向量是随机均匀分布，真实文本向量有聚类结构（相似文档聚在一起）。HNSW 的图结构在聚类数据上导航效率更高，但 ANNOY 树在某些分布下表现相当。合成向量实验只测索引算法本身，不代表真实文本场景。

**ANNOY vs HNSW 选型**：
- 语料静态、写少读多 → ANNOY（建索引快，内存低）
- 语料动态更新 → HNSW（增量插入，不需重建）
- 追求高召回 → HNSW（ef_search 可调）

**两种误差如何区分**：
- 近似误差：同一语料，ANN recall vs 精确搜索 recall 的差值（`--compare-ann` 测的就是这个）
- 表示误差：精确搜索 recall = 1.0，但 top-k 中仍出现不相关文档（如 Gradient Descent 出现在 "cat playing" 结果里）

---

## Bug 记录

**BGE-M3 本地路径识别失败**

根因：本地模型按 HuggingFace Hub 缓存格式存储，实际模型文件在 `snapshots/master/` 子目录，直接传父目录 `BAAI--bge-m3/` 时 `config.json` 不存在。

修复：路径改为 `/data/ai-model/ywh/BAAI_bge-m3/models/BAAI--bge-m3/snapshots/master`

---

## 个人项目参考

- **合成向量剥离误差**：测 ANN 索引性能时用随机向量而非真实 embedding，可以单独衡量近似误差，不被模型质量干扰 → 适合索引参数调优阶段 → 记得最终要在真实 embedding 上验证
- **ef_search 甜点区**：HNSW ef_search=200 时 recall@10=0.991，延迟 0.22ms；ef_search=2000 才到 1.000，延迟 0.89ms——最后 0.9% 的召回需要 4× 延迟代价，生产环境一般选 100-200 → 具体值取决于语料分布，要在真实数据上标定
- **表示误差是天花板**：再好的 ANN 索引无法修复模型把不相关文档编码到相近位置的问题；优化检索质量优先换更好的 embedding 模型，其次才是调索引参数
- **HuggingFace 本地缓存路径**：本地模型路径需要指到 `snapshots/<hash 或 branch>/` 一层，不能停在 `models/BAAI--bge-m3/`
