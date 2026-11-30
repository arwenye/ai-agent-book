# 实验规划：Dense Embedding（实验 3-4）

> 路径：`chapter3/dense-embedding` | 预计专注时间：2-3 小时

---

## 术语

**稠密向量（Dense Embedding）**：文本被编码成一个高维浮点向量（本实验 1024 维），语义相近的文本向量距离近。

**ANN（Approximate Nearest Neighbor）**：近似最近邻搜索，不保证找到距离最近的向量，以一定召回损失换取速度。

**ANNOY**：Spotify 开源的树结构 ANN 索引，`n_trees` 控制精度，建索引快、内存低，删除需重建。

**HNSW**：图结构 ANN 索引，`ef_search` 控制搜索深度，召回高但内存更大，支持增量更新。

**recall@k**：前 k 个结果中，真正相关文档占所有相关文档的比例。

**MRR（Mean Reciprocal Rank）**：第一个相关结果排名的倒数均值，越高说明相关结果越靠前。

**BGE-M3**：百川开源多语言嵌入模型，1024 维，支持长文本（8192 token），本地路径 `/data/ai-model/ywh/BAAI_bge-m3/models/BAAI--bge-m3/snapshots/master`。

**表示误差 vs 近似误差**：前者是模型编码语义的能力问题，后者是 ANN 索引没找到真正最近邻的问题——两者独立，需分开衡量。

---

## 出发点（Why）

关键词检索（BM25）遇到同义词就漏召回，稠密检索通过向量语义弥补这个缺陷。但向量检索引入了两层误差：**嵌入模型能否正确表示语义**，以及 **ANN 索引是否真的找到了最近邻**。这个实验要把两层误差分开观察。

---

## 知识地图（What）

```
稠密检索
├── 文本 → 向量（嵌入模型）
│   ├── BGE-M3（本地，1024维，多语言）
│   └── MiniLM（小，离线快速验证用）
│
└── 向量 → 相似文档（ANN 索引）
    ├── ANNOY（树，静态，n_trees 控精度）
    └── HNSW（图，动态，ef_search 控精度）
        ↓
    两种误差独立
    ├── 表示误差：模型语义理解能力
    └── 近似误差：ANN vs 精确搜索的召回差
```

---

## 实验目的（Goal）

运行完这个实验，你应该能回答：
1. `ef_search` 从 20 调到 200，HNSW recall@10 变化多少？延迟增加多少？
2. 查询 `a cat playing` 能召回只含 `kitten` 的文档吗？（语义 vs 关键词对比）
3. ANNOY 和 HNSW 哪个在相同召回下延迟更低？

---

## 高 ROI 实验步骤

> 原则：先跑起来看输出，再提问题，再动手验证，不要先读代码。

| 步骤 | 操作 | 观察什么 |
|------|------|----------|
| 1 | `python cli.py --compare-ann -k 10` | ANNOY vs HNSW 的 recall / 延迟；看 ef_search=20 的召回损失有多大 |
| 2 | `python cli.py --compare-ann --backend hnsw --hnsw-ef-search 200 -k 10` | ef_search 翻 10 倍，延迟和召回各变多少 |
| 3 | `python cli.py --embedding-model /data/ai-model/ywh/BAAI_bge-m3/models/BAAI--bge-m3/snapshots/master --eval` | recall@5 / MRR，看语义检索对同义词的效果 |
| 4 | `python cli.py --embedding-model /data/ai-model/ywh/BAAI_bge-m3/models/BAAI--bge-m3/snapshots/master -q "a cat playing" -k 3` | 查看 top-3 结果，是否召回了只含 kitten/feline 的文档 |

**值得读的代码**：

| 文件 | 读哪里 | 为什么 |
|------|--------|--------|
| `indexing.py` | ANNOY/HNSW 的 `build()` 和 `search()` | 超参数如何影响精度 vs 速度的具体实现 |
| `cli.py` | `compare_ann()` 函数 | 如何把 ANN 召回和精确搜索对比，recall 计算逻辑 |
| `cli.py` | `evaluate_retrieval()` | recall@k / MRR 的计算方式 |

**跳过**：`main.py`（FastAPI HTTP 服务，实验不需要启动）、`test_client.py`、`logger.py`、`docker_annoy_runner.py`

---

## 设计决策（Design Decisions）

1. **合成向量做 ANN 对比**：用随机生成的向量测索引性能，完全离线，剥离了模型质量的干扰——替代方案是用真实 embedding，但结果会混入表示误差，无法单独评估索引
2. **两种索引互补而非替代**：ANNOY 适合静态语料（构建快，删除代价高），HNSW 适合动态更新场景（增量插入，软删除）——选型取决于写入频率
3. **ef_search 运行时可调**：HNSW 建索引时 `M` 和 `ef_construction` 固定，但 `ef_search` 每次查询可以不同，可以在延迟和召回之间实时权衡

---

## 失败模式（Failure Modes）

1. **ANN 召回悬崖**：`ef_search` 过低（如 20）时 HNSW recall 可能跌到 0.56，但延迟只有 0.05ms；误以为延迟达标就代表效果好
2. **表示误差被近似误差掩盖**：ANN 召回 100% 但结果仍不相关——问题在模型，不在索引，换索引解决不了
3. **维度灾难边缘**：超高维（如 1024d）时余弦距离分布收窄，所有向量距离趋于相同，检索退化——BGE-M3 通过训练缓解但不消除

---

## 思考题（Think）

**机制层**（跑一下就能验证）
- `ef_search` 从 20 → 100 → 200，recall 和延迟各增长多少，增速是否线性？

**设计层**（需要想清楚才能回答）
- 合成向量实验证明了 HNSW 比 ANNOY 召回高，这个结论在真实文本上一定成立吗？为什么？
- 如果语料每天增量更新 10%，选 ANNOY 还是 HNSW？

**工程层**（上线时会遇到的）
- 1000 万文档场景下，HNSW `M=32` 的内存占用估算是多少？

---

## 要跳过的陷阱

- [ ] 不要花时间启动 FastAPI 服务（`main.py`），cli.py 离线就能跑完所有实验
- [ ] 不要纠结 BGE-M3 的模型架构，关注输出向量和检索效果就够了

---

## 实验观察（实验后填写）

[待填写]

---

## 检验题答案（实验后填写）

[待填写]
