# 实验规划：Structured Knowledge Extraction（实验 3-12）

> 路径：`chapter3/structured-knowledge-extraction` | 预计专注时间：2.5-3 小时

---

## 实验简介（知识地图）

```
Structured Knowledge Extraction
├── discovery.py     — 两段式 LLM：分批让 LLM 自由命名因子 → 第二次调用归并重复 → 输出 schema.json
│                      schema = { core: [通用因子], extensions: { 罪名: [专用因子] } }
├── archetypes.py    — 对每个罪名做 KMeans 聚类，用轮廓系数选 k（原型数量）
│                      产出：每个原型的簇心向量 + 两级重要性分数
├── advisor_agent.py — 给新案件匹配最近原型，生成量刑建议（追问缺失的高重要性因子）
└── campaign.py      — 完整流水线（需要 984MB 官方归档）；demo.py 是简化演示版
```

**主要产出（`validation/runs/*/evidence.json` 存有完整产物，可离线读取）**：
- `discovered_schema`：LLM 发现的因子字段表
- `extractions`：420 条案件的因子抽取结果
- `prototype_model`：三个罪名（盗窃/故意伤害/诈骗）各自的原型 + 重要性
- `heldout_advice`：30 条测试案件的建议 + Judge 四维评分（0-5）

---

## 术语

**隐性知识（latent knowledge）**：判决书里真实影响量刑、但从未被人工标注的情节——"退赃退赔""持械""取保候审期间又犯事"。

**自下而上因子发现（bottom-up discovery）**：不预设字段表，让 LLM 从分批案例里自由列出因子，再用第二次 LLM 调用归并成 schema。与 top-down 相对。

**模块化 schema**：`{core: [...通用因子], extensions: {罪名: [...专用因子]}}`。

**案件原型（archetype）**：在单个罪名内部做 KMeans，聚出的典型模式。k 由轮廓系数挑。

**两级重要性**：全局 = 簇心加权方差占比（跨原型差异大不大）；原型内定义性 = 标准化簇心 |z| 最大的非罪名维。

---

## 旧方案的缺陷 → 新方案的机制 → 核心假设

> 这三个连起来才是理解。

**旧方案在什么场景下出什么问题**：Top-down 先拍字段表再抽取，漏掉的因子永远不出现在结果里，也不会报错——系统会安静地给出"完整"的答案，不知道它从没见过"勒索恐吓型诈骗"这个因子。

**新方案靠什么工作**：LLM 在未见字段表的情况下，从案例文本里自由命名因子，然后由第二次调用把重复 / 近义的因子归并成 schema——字段从数据里长出来，而不是从人脑里拍出来。

**核心假设与失效后果**：

| 假设 | 假设被打破时 → 哪一步先失效 |
|------|--------------------------|
| LLM 在不同批次里对同一因子的命名足够相似，归并能找到它们 | 归并后 schema 出现大量重复因子，同一实体被分裂成两个 key |
| 训练集的案件分布能代表待建议的新案 | 匹配到的原型是少数极端案例，建议偏离常见情形 |
| 判决书的文字包含足够的隐性信息，让 LLM 自由发现有意义的因子 | discovery 只发现了判决书白纸黑字写明的法定情节，没有"发现"任何东西 |

---

## 掌握深度（先定边界，再决定读什么）

> 把每个核心模块分到三档，不在 [委托] 层的东西上花深读时间。

| 模块 / 组件 | 深度 | 因为 |
|------------|------|------|
| 两段式发现的设计理由；one-hot 编码边界；全局重要性指标缺陷；held-out judge 的评测标准 | `[掌握]` | 这些是你在自己项目里要改或要设计边界的地方 |
| KMeans k 选择机制；vectorize 的 known 掩码；advisor 追问顺序 | `[理解]` | 要能预测"样本减少 / 换语料"时哪里先变 |
| campaign.py 归档解压；demo.py 打印排版；CLI 参数；cases.jsonl 合成数据 | `[委托]` | 知道接口就够，agent 可执行 |

**这个实验里不需要掌握的**：`campaign.py` 的 sample 建立细节、`generate_data.py` 的合成逻辑、`config.py` 的 OpenRouter 适配层、序列化格式

---

## 实验目的

**跑完这个实验，你要能决定**：在自己的项目里，bottom-up 因子发现适不适合作为字段表生成的第一步（还是继续人工定义）。

支撑这个决定需要三类证据：

| 证据 | 要拿到什么 | 为什么必须 |
|------|-----------|-----------|
| 机制 | 一个能复现的数字——归档的聚类结果能不能用离线工具重现 `[校验]` | 看不懂数字怎么来的，就做不了 evaluation |
| 边界 | 结论在样本量减半时是否仍然成立 `[待测]` | 决定不能只在 120 条/罪名这一个点上成立 |
| 代价 | 117 次 API、95.8 万 token 用在了哪一步 `[校验]`；哪一步可以砍 `[待测]` | taste 的核心是知道什么值得测 |

---

## 事前判断（跑之前填，跑完对，错了写原因，不许改预测）

| # | 预测什么 | 你的预测 | 把握 | 实际 | 差在哪 |
|---|---------|---------|------|------|--------|
| 1 | 离线重跑聚类，三个罪名各自选中的 k 是什么 | 10 | 中 | | |
| 2 | 全局重要性排名前 5 里，`charge=` 类的列占几个 | 3 | 低 | | |
| 3 | 判断下面这个现象：4 个候选 k 的轮廓系数分别是 0.0553/0.0397/0.0577/0.0614，这个差距是数据支撑的还是噪声 | 噪声 | 高 | | |

---

## 环境准备（照着敲，不需要查任何东西）

**已在 2026-11-25 实测通过**，你只需要确认，不需要安装：

```bash
cd /data/ywh/agent-book/ai-agent-book
source .venv/bin/activate          # Python 3.11.11
python3 -c "import sklearn,numpy,openai,dotenv;print('deps ok')"
```

| 项目 | 状态 | 说明 |
|------|------|------|
| venv | 存在 | `/data/ywh/agent-book/ai-agent-book/.venv` |
| scikit-learn / numpy / openai / python-dotenv | 已装 | 1.9.0 / 1.26.4 / 2.48.0 / 有 |
| pytest | **未装，且 venv 里没有 pip** | 不影响——步骤 5 给了零依赖的内联执行器 |
| `.env` / API key | **不需要** | 全部步骤走离线重放，零 API |
| `data/official/cail2018_sample_seed37.jsonl` | 存在 | 420 条 sample |
| 984MB 官方归档 | **不存在** | 所以不要跑 `campaign.py` |
| `validation/runs/*/evidence.json` | 存在 | 完整产物，本实验的数据源 |

**三条不能碰的命令**（不是代码坏了）：

- `python demo.py` — 无 `data/schema.json` 缓存时会调 LLM，没 key 报认证错
- `python campaign.py` — `campaign.py:136` 无条件校验 984MB 归档，必抛错
- `python -m pytest` — venv 没装 pytest

---

## 高 ROI 实验步骤

| 步骤 | 操作 | 看哪个维度（不给结论） |
|------|------|----------------------|
| 1 | `python3 -c "import json;print(json.dumps(json.load(open('validation/latest.json'))['summary'],indent=1,ensure_ascii=False))"` | 比照事前判断第 1、2 条；`[校验]` 11 个原型、3.75/3.583/3.75/3.583 |
| 2 | 脚本 A（见下）：打印 schema 的 core 和扩展 | 多少个因子是你在实验前想不到的 `[待测]` |
| 3 | 脚本 B（见下）：离线重跑聚类，`save=False` | 重放得到的 k 和 canonical 的差在哪；比照事前判断第 1 条 |
| 4 | 脚本 C（见下）：打印 held-out 建议与 judge 明细 | `numeric_fidelity` 和 `heldout_usefulness` 和另外两维比是高还是低 `[待测]` |
| 5 | 内联执行器（见下方脚本 D） | 跑通的 9 个用例覆盖了哪类失效；被跳过的那 1 个文件为什么依赖 pytest |

**脚本 A**
```bash
python3 -c "
import json,glob
s=json.load(open(glob.glob('validation/runs/*/evidence.json')[0]))['discovered_schema']
print('core', len(s['core']), [f['key'] for f in s['core']])
for ch,fs in s['extensions'].items(): print(ch, len(fs), [f['key'] for f in fs])
"
```

**脚本 B（离线重放聚类，零 API，不落盘）**
```bash
python3 - <<'PY'
import json, glob, sys
sys.path.insert(0, '.')
import archetypes
ev = json.load(open(glob.glob('validation/runs/*/evidence.json')[0]))
model = archetypes.fit(ev['discovered_schema'], ev['extractions'], save=False, verbose=True)
print('prototypes', model['n_archetypes'], 'mean sil', round(model['silhouette_mean'], 4))
for it in model['global_importance'][:6]: print(' ', it.get('label'), round(it['score'], 4))
PY
```

**脚本 C**
```bash
python3 -c "
import json,glob
a=json.load(open(glob.glob('validation/runs/*/evidence.json')[0]))['heldout_advice']
for x in a: print(x['id'], x['prototype']['prototype_size'], x['judge']['prototype_grounding'], x['judge']['numeric_fidelity'], x['judge']['unsupported_claim'])
"
```

**脚本 D（跑测试，零依赖——venv 里没有 pytest）**
```bash
python3 - <<'PY'
import glob, importlib.util, traceback
for path in sorted(glob.glob('test_*.py')):
    spec = importlib.util.spec_from_file_location(path[:-3], path)
    mod = importlib.util.module_from_spec(spec)
    try:
        spec.loader.exec_module(mod)
    except ModuleNotFoundError as e:
        print('skip', path, '-', e); continue
    for name in sorted(dir(mod)):
        if name.startswith('test_'):
            try:
                getattr(mod, name)(); print('PASS', path, name)
            except Exception:
                print('FAIL', path, name); traceback.print_exc(limit=1)
PY
```

**值得读的代码**（只列 [掌握] 和 [理解] 层的）：

| 文件 | 读哪里 | 深度 | 为什么 |
|------|--------|------|--------|
| `discovery.py` | `discover_schema()` 64-100 | `[掌握]` | 两段式的分工在这里——看它为什么分开 |
| `archetypes.py` | `build_columns()` 33-55 | `[掌握]` | one-hot 编码的边界条件在这里决定 |
| `archetypes.py` | `fit()` 140-185 | `[掌握]` | 全局重要性公式；`charge=` 列怎么参与 |
| `advisor_agent.py` | `missing_important_questions()` 37-57 | `[掌握]` | `charge=` 列的跳过逻辑；与全局重要性设计的接口 |
| `archetypes.py` | `vectorize()` 57-80 | `[理解]` | `known` 掩码；`math.log(v)` 的选择 |

**跳过（委托层）**：`generate_data.py`、`demo.py` 的打印排版、`campaign.py` 526-560 的归档解压与缓存键、`data/cases.jsonl` 合成案例正文、`config.py` 的 OpenRouter 适配

---

## 失败模式

**写条件，不写判决。**

- 当单个罪名的训练样本 ≤ k_range.min 时，循环直接 `break`，该罪名没有原型 → `test_archetypes_small_charge.py` 覆盖了这条吗 `[待测]`
- 当 `charge=` 列在标准化后跨罪名满分时，全局重要性排名被它们占满，真正需要追问的因子被挤到后面——这条的触发条件不是某个参数，是 `build_columns` 的编码选择
- 当抽取结果里某个分类取值在训练集里只出现一两次时，该列的标准差趋近 0，标准化后 z 值爆炸——看 `cat:theft_tool=筷子` 在 evidence.json 里的 z 值 `[校验]`
- 当 `heldout_advice` 里某条建议对应的 `prototype_size=1` 时，"典型模式"实际上是一个个案——这个条件在 `evidence.json` 里出现了几次 `[待测]`

---

## 思考题

**审查（AI 产出对不对）**
- `evidence.json` 的 `prototype_model.importance` 里所有条目的 `label` 字段值是什么？把这个字段喂给 `advisor_agent.py` 的 `missing_important_questions()` 看会发生什么。用什么证据判定这是问题还是设计意图 `[待测]`

**判断（taste：二选一）**
- 预算只够加一步：给建议 agent 增加"追问后追加历史并重匹配原型"，还是增加"对罕见取值标注低置信度警告"？你会先测哪个量来决定

**迁移（泛化）**
- 把这套流程用到你的项目语料（或换成 10 倍样本量的法律文书），假设清单里的哪一条最先失效？是在 discovery 步骤、归并步骤还是聚类步骤坏掉，坏成什么样子

---

## 要跳过的陷阱

- [ ] 不要直接 `python demo.py`：没缓存会调 LLM，没 key 就报认证错——不是代码坏了
- [ ] 不要直接 `python campaign.py`：缺 984MB 归档，`campaign.py:136` 会抛错
- [ ] 不要把脚本 B 的原型数量当 canonical 结果：它和归档产物用的 k 搜索范围、n_init 都不同
- [ ] 不要在事前判断里写"应该差不多"——没有判定标准就是不填

---

## 实验观察（实验后填写）

[待填写]

---

## 检验题答案（实验后填写）

[待填写]

---

## 实验后审稿（填完检验题答案后触发）

把整份笔记（含你的答案）发给 Claude，说：

> "扮演审稿人，专门挑我逻辑里的漏洞和没说清的地方。对我给出的每个结论，连问三个为什么，直到我答不上来或者答出了底层假设为止。"

Claude 审稿要查：
- 有没有"这说明 X"但没说"怎么证明 X"的结论
- 有没有把"相关"说成"因果"
- 有没有忽略样本量不够或数字不稳定的问题
- 有没有把"这个实验里成立"扩展到"一般情况下成立"
- 有没有在假设被打破时仍然引用同一个结论
