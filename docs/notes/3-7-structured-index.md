# Chapter 3-7 · Structured Indexing / RAPTOR & GraphRAG 实验笔记

> 实验路径：`chapter3/structured-index/`  
> 对应书中：实验 3-7「结构化索引：RAPTOR 与 GraphRAG」

---

## 实验出发点

平坦分块在"这个函数定义在哪里"这类单点查找上够用，但"SSE 指令集的整体设计思路"或"ADDPS 和寄存器控制位之间有什么依赖链"这类问题，需要跨片段综合或沿关系链推导——扁平检索找不到这些答案。RAPTOR 通过层次摘要树解决跨片段综合，GraphRAG 通过知识图谱解决多跳关系推理。

---

## 知识地图

```
结构化索引（vs 扁平检索）
├── RAPTOR（层次摘要树）
│   ├── 叶节点   — 原始分块（level=0）
│   ├── 聚类     — GMM 把语义相近的块软分配到聚类
│   └── 父节点   — LLM 为每组生成摘要，递归向上到根节点
│       查询时：对全树所有节点做 cosine 相似度，粒度自动匹配
│
└── GraphRAG（知识图谱）
    ├── 实体/关系  — LLM 从文本抽取，构建有向图
    ├── 社区       — 图分割，紧密相关实体聚成组并生成摘要
    └── 多跳遍历   — BFS 从锚点实体出发，枚举 N 跳内所有路径
        查询时：embedding 找锚点 → BFS 穷举路径
```

---

## 架构

```
main.py
  ├── demo    → structured_vs_flat_demo.py（纯 Python + networkx，完全离线）
  ├── build   → raptor_indexer.py / graphrag_indexer.py（需要 LLM API）
  └── query   → 加载已构建索引 → search() + multi_hop_search()

构建阶段（build）：
  文档 → 分块 → LLM 抽取实体/关系 或 LLM 生成摘要 → 存储索引（.pkl）

查询阶段（query）：
  查询 → embedding → cosine 相似度（RAPTOR 全节点 / GraphRAG 实体）
                   → BFS 多跳（GraphRAG）
```

---

## 核心机制

### RAPTOR 检索（`raptor_indexer.py:223`）

```python
for node_id, node in self.nodes.items():   # 全部节点，不区分层
    sim = cosine_similarity([query_embedding], [node.embedding])
similarities.sort(reverse=True)
```

**不显式选层**——对树里所有节点（叶子、中间层、根）统一做 cosine 相似度排序。层次结构的作用在构建阶段：宏观摘要节点的 embedding 自然和宏观查询更近，细节叶节点和细节查询更近。查询时粒度匹配是语义相似度的副产品，不是主动路由。

### GraphRAG 检索（`graphrag_indexer.py:390 + 466`）

**两步走**：

```python
# Step 1: embedding 相似度找锚点实体
score = cosine_similarity([query_embedding], [entity.embedding])
# → 锚点：ADDPS

# Step 2: BFS 从锚点穷举路径
queue = [(start_id, [])]
while queue:
    node_id, path = queue.pop(0)
    for neighbor in self.graph.neighbors(node_id):   # 枚举所有边
        results.append(path + [step])
        queue.append((neighbor, path + [step]))
```

**不知道往哪跳**——BFS 枚举所有 ≤ max_hops 的可达路径，全部返回。`ADDPS→SSE→CR4.OSFXSR` 和 `ADDPS→SSE→CR0.EM` 在 max_hops=2 时同时出现。关系边的标签（"属于"、"需要启用"）是 LLM 在构建阶段抽取的，图的质量完全取决于这一步——LLM 抽出假关系，BFS 就会忠实沿假边走出错误答案。

---

## 实验观察

**demo 输出（Intel x86 SIMD 知识库，10 个实体，13 条关系）**：

**查询 1：多跳关系推理**（"运行 ADDPS 前，OS 必须把哪个控制寄存器位置 1？"）

```
扁平检索：
  1. CR4.OSFXSR (score=0.459)   ← 词面相近但不知道和 ADDPS 的连接
  2. XMM (score=0.319)
  ✗ 召回了相关片段，但无法说明「为什么是 CR4.OSFXSR 而不是其他控制位」

图检索：
  ADDPS --属于--> SSE --需要启用--> CR4.OSFXSR
  ADDPS --属于--> SSE --要求清零--> CR0.EM
  ✓ 答案明确：CR4.OSFXSR（2 跳可达），且展示了推导路径
```

**查询 2：跨节点对比**（"SSE 与 AVX 寄存器的区别"）

```
扁平检索：分别召回 YMM、XMM 片段，但不会主动对齐"谁用哪种寄存器"
图检索：
  SSE --使用寄存器--> XMM：128 位
  AVX --使用寄存器--> YMM：256 位，低 128 位与 XMM 共享
  ✓ 沿同一关系边遍历两个实体，直接综合出对比
```

**查询 3：宏观概述**（"概述 x86 SIMD 指令集"）

```
扁平检索：召回 CR4.OSFXSR、CR0.EM 等细节片段，太碎
RAPTOR 树检索：
  [父节点摘要] x86 SIMD 自 MMX 起步，SSE 引入 128 位 XMM，
  AVX 扩展至 256 位 YMM，使用前需通过 CR0/CR4 控制位使能
  ✓ 宏观摘要切入，需要细节时再向下钻取到叶节点
```

---

## 检验题回答

**"某功能在哪里定义"和"几种功能有什么共同设计"分别适合哪种入口？**

- 单点查找（"ADDPS 指令定义"）→ 扁平检索或 GraphRAG 实体搜索，直接命中叶节点
- 关系推理（"ADDPS 和控制寄存器的依赖链"）→ GraphRAG 多跳，沿关系边追踪
- 跨片段综合（"概述 SSE 指令集"）→ RAPTOR 上层摘要节点，宏观查询自然匹配高层 embedding

**GraphRAG 多跳深度 3 比 2 一定更好吗？**

不一定。深度越大，BFS 返回的路径数指数增长，噪声路径增多。同时 LLM 抽取的关系不保证正确，hop 越多错误累积越大。实际取决于问题类型——需要长依赖链才用 3+，否则 2 跳噪声更可控。

**语料每天更新 10%，能增量更新吗？**

RAPTOR 层次树聚类基于全量数据，新增文档改变聚类分布，严格来说需要重建（代价高）。GraphRAG 知识图是节点+边的结构，新文档抽取的实体/关系可以增量插入，但社区检测依赖全图拓扑，社区摘要需要重算受影响的社区。两者都不支持"完全"增量更新，GraphRAG 的增量成本相对低。

---

## 失败模式补充

**LLM 幻觉边**是 GraphRAG 最大的系统性风险：构建阶段 LLM 可能抽出"X 依赖 Y"这样不存在的关系，而 BFS 会忠实地沿假边返回错误的推导路径。demo 用手工知识库绕开了这个问题，真实 build 需要人工抽查样本节点验证图的质量。

---

## 个人项目参考

- **RAPTOR 的层次不需要显式路由**：查询时对全树做 embedding 相似度，粒度匹配是语义相似的副产品——宏观查询自然命中上层摘要，细节查询命中叶节点；不需要先判断"这个问题需要哪一层"
- **GraphRAG 的多跳是 BFS 穷举，不是智能导航**：max_hops 越大返回路径越多，噪声越多；生产环境建议 max_hops=2，配合 relation_filter 缩小范围
- **两者互补，不互替**：同一语料可同时构建两个索引，单点查找走实体检索，关系推理走多跳，宏观概述走 RAPTOR 树——查询路由由问题类型决定
- **build 阶段的 LLM 质量是天花板**：RAPTOR 摘要质量 = LLM 摘要能力，GraphRAG 图质量 = LLM 实体抽取精度；底层模型差，结构化索引的优势就会被幻觉抵消
