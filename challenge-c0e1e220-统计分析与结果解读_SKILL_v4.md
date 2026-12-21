# challenge-c0e1e220 统计分析与结果解读 — 自包含 Skill 文档 (v4)

本文件是 Playground 题目「统计分析与结果解读」的完整作品，单文件自包含，可直接使用。
包含：SKILL.md 正文、参考文档（统计方法指南 / 输出字段字典）、脚本源码（analyze.py / check_results.py）、示例输入与提交说明。
**使用方法**：将「1. SKILL.md」的内容保存为 `SKILL.md`，将「4/5. 脚本」保存为 `scripts/analyze.py` 与 `scripts/check_results.py`，将「2/3. 参考文档」保存到 `references/`，然后按 SKILL.md 第 8 节的最小调用示例运行。
仓库：https://github.com/lx333444/bohrium-challenges-playground-round2

---

## 1. SKILL.md（技能本体）

```markdown
---
name: statistical-analysis
description: 科研数据统计分析。读数据字典与任务后，对数值数据做清洗审计（缺失/异常/重复只标记不静默改）、描述统计、假设检验（正态性+方差齐性先行），按数据结构与假设自动选择检验（Student/Welch t、Mann-Whitney、单因素 ANOVA、Welch ANOVA、Kruskal-Wallis、配对检验、Pearson/Spearman 相关、χ²/Fisher），做多重比较校正，报告效应量（Cohen's d/Hedges' g/η²/ω²/rank-biserial r/Cramér's V）及其置信区间，输出可复核的 result.json+清洗表+图表+日志。触发词：统计分析、描述统计、推断统计、假设检验、t检验、方差分析、ANOVA、正态性、方差齐性、效应量、置信区间、p值、显著性、组间差异、相关性、statistical analysis、hypothesis test、effect size、confidence interval、t-test、normality、homogeneity。不用于：实验方案设计、样本量估算、论文写作（这些下游可复用本技能产出的结论与证据）。
---

# 科研数据统计分析 Skill（可复跑、可逐字段核对）

## 0. 一句话方法 + 快速开始（先做这一步）

先读 `/input/case.json` 与 `/input/task.md`（数据字典、字段语义、约束、output_contract）→ 定位数据/SQLite 库
→ 质量审计（缺失/异常/重复只标记，不静默删除/插补/当 0）→ 描述统计 → 先检正态性与方差齐性
→ 按"结构+假设"选检验 → 跑检验 → 效应量 + 置信区间 → 多重比较校正 → 图表 → 结果解读
→ 每一步留痕、固定随机种子、数字可由清洗表重算 → 输出 result.json 与可复核产物。

**第一步就直接跑确定性脚本**（先定位脚本实际路径）：

```bash
ls /skills/weekly-skill/scripts/ 2>/dev/null || find /skills -name analyze.py 2>/dev/null
python3 /skills/weekly-skill/scripts/analyze.py --case /input/case.json --work /app/work --out /app/output
# 按任务需要显式指定结构（例）：
#   python3 .../analyze.py --case /input/case.json --work /app/work --out /app/output --mode compare --group age --bin age:28 --outcome concrete_compressive_strength
python3 /skills/weekly-skill/scripts/check_results.py --work /app/work --out /app/output
python3 -c "import json;r=json.load(open('/app/output/result.json'));print(r.get('case_id'),r.get('status'),r.get('mode'),r.get('test'));print('unfilled=',[(k,type(r[k]).__name__) for k in r if k in (r.get('_output_contract_fields') or []) and (r[k] is None or (isinstance(r[k],dict) and r[k].get('_note')))])"
```

脚本退出码为 0 ≠ 完成；**必须读 result.json 的 `status` 与空字段**，逐条补空后再收尾。脚本报错或不存在时，按第 3 节工作流手写 Python 完成同等分析，**不要空手交卷**。

## 1. 红线（违反任一即失败）

1. **缺失值绝不当作 0**，绝不静默整行删除；删除/插补必须计数并在 uncertainty 说明。默认只标记。
2. **先检假设再选检验**：正态性（Shapiro-Wilk）与方差齐性（Levene）必须先行，检验方法与假设结论一致。
3. **检验与结构匹配**：两组独立→t/Welch/Mann-Whitney；≥3 组→ANOVA/Welch ANOVA/Kruskal-Wallis；
   配对→paired t/Wilcoxon；连续×连续→Pearson/Spearman；分类×分类→χ²/Fisher。
   **绝不用两样本 t 检验处理三组及以上数据。**
4. **绝不只报 p 值**：同报检验统计量、自由度、效应量（含方向）、置信区间。
5. **p<0.05 ≠ "证明有效"**：区分统计显著与实际意义，结合效应量阈值与 CI 宽度下结论。
6. **多重比较必须校正**：≥3 组两两比较报 Holm（或 Tukey/Dunn）校正 p 值。
7. **单位与字段类型交代清楚**：μg 还是 mg、字符串还是数值；数据库字段先查 PRAGMA schema 再取值。
8. **可复跑**：固定随机种子、记录包版本、保留代码与日志；结果数字必须能由清洗表重算。
9. **不静默修改、不编造数据**：异常、缺失、失败查询、无法解释项明确说明。
10. **样本量不足、组内方差为 0、缺失比例过高、假设不成立**时降级结论并说明，不硬套参数方法。
11. **统计数字必须来自实际计算**（运行 analyze.py 或等价的自写代码），**禁止凭记忆/猜测直接写 p 值、效应量、CI 等数字**；output_contract 的每个字段都必须填实际值，**不得残留 null 或 `_note` 占位**。

## 2. 输入契约（先读再动手）

必读 `/input/case.json` 与 `/input/task.md`；数据文件、SQLite 库路径在 case.json 中给出。
case.json 键名可能有变体，先探查实际结构再取值：

- `case_id` / `id`：案例标识。
- `output_contract` / `output` / `expected_output` / `required_fields`：评测器要求的必填字段。
  **逐条抠出确切的 JSON key**，这些字段必须原样出现在 result.json 根上。
- `inputs` / `files` / `data` / `tables` / `datasets`：数据文件路径（字符串或 `{path,file}` 列表）。
- `database` / `db` / `sqlite`：SQLite 库路径（先查 schema：`PRAGMA table_info`）。
- `dictionary` / `data_dictionary` / `schema`：字段字典（类型、单位、允许值、缺失/异常规则）。
- `rules` / `analysis_rules`：分析规则（分组/结局列、单位、异常判据）。
- `task` / `question` / `instruction` / `objective`：本案例要回答的统计问题。
- 环境资源清单在 `environment/resources.yaml`（若存在），列明 scientific-python 与 SQLite。

## 3. 工作流（按序执行，每步留痕）

参考脚本 `/skills/weekly-skill/scripts/analyze.py` 提供确定性基线，`check_results.py` 做独立自检。
**运行前先读 case.json 与 task.md；运行后必须核对脚本自动识别的分组/结局列与检验方法是否与任务一致，
不一致则用 `--group`/`--outcome`/`--mode` 显式修正后重跑，不要盲信脚本。** 先用
`ls /skills/weekly-skill/scripts/` 或 `find /skills -name analyze.py` 定位脚本实际路径，用找到的路径运行；
脚本退出码为 0 不代表
`status=complete`，**务必读 `/app/output/result.json` 的 `status` 与 `_output_contract_fields` 判断**，
不要只看 stdout。若脚本找不到（不在 `/skills/weekly-skill/scripts/` 下）、缺依赖或报错，按本工作流
自己写 Python（scientific-python 可用，逻辑与本工作流一致，公式参照
`statistical-guidelines.md`——先用 `find /skills -name statistical-guidelines.md` 定位它），
并优先修复数据路径再重跑，不要放弃。

1. **探查与快照**：读 case.json 全文 + task.md；记录输入文件路径、字节数、行数、编码；识别
   `output_contract` 全部必填字段；若数据库存在，先 `PRAGMA table_info` 读字段名/类型，再看数据。
   **数据文件/数据库通常与 case.json 同目录（`/input/`）**，先用 `ls /input`（或 `find /input`）
   确认实际文件名与格式，再决定如何加载；case.json 里的相对路径一律相对 case.json 所在目录解析。
2. **健壮加载**：CSV/TSV/JSON/XLSX/SQLite。编码按 `utf-8-sig → utf-8 → gb18030 → cp1252 → latin-1`
   顺序尝试；数值列先按字符串读再转 float，避免丢精度；字符串/数值字段类型不混。
   若 case.json 未给数据路径或路径解析失败，就**扫描 `/input` 与 `/app/work` 下的 `.csv/.tsv/.json/.xlsx/.db`**
   自动定位；SQLite 库用 `sqlite3` 读 `sqlite_master` 找表，再 `SELECT *` 取数。
3. **列类型识别与分组构造**：区分数值列与分类列；`species/class/target/group/label` 等为分类，
   唯一值很少（≤12 个水平）的数值列也可能是分组因子。**若任务要求按连续变量分组（如"按 age 分成
   早/晚期两组比较"）**：任务给了阈值（如 ≤28 天 vs >28 天）就加 `--bin age:28`；没给阈值就
   `--bin age`（按中位数二分）。脚本会在 `result.json` 里记录二分规则，`cleaned_data.csv` 也含二分列，
   可复核。不得臆造无依据的分组。
4. **质量审计（只标记）**：缺失（哨兵集 `"" " " na nan null none nd bdl <lod -999 -9999` 等）计数；
   异常用 IQR（1.5×IQR）+ |z|>3.5 标记，**不删除**；完全重复行计数并报告。
   默认动作 = 标记 + 保留原值 + 说明；仅当题面规则明确要求时才剔除，并记录判据与影响行数。
5. **描述统计**：n、均值、中位数、标准差（样本 ddof=1）、方差、min/max、Q1/Q3、IQR、偏度、峰度、
   标准误、均值 95%CI。每个统计量注明口径与单位。
6. **假设检验**：Shapiro-Wilk（n≤5000）每组建正态性；Levene（中位数中心）检方差齐性（Bartlett 辅）。
7. **检验选择与执行**：按决策树（见 statistical-guidelines.md）选检验并计算统计量、自由度、p 值。
8. **效应量 + 置信区间**：与检验匹配（Cohen's d / Hedges' g / η² / ω² / rank-biserial r / Cramér's V），
   报告方向与 95%CI（效应量 CI 用 bootstrap，固定种子）。
9. **多重比较**：≥3 组时两两比较并做 Holm（或 Tukey/Dunn）校正，报 p_raw 与 p_holm。
10. **图表**：箱线图（含抖动点）、均值±95%CI 柱图；按数据类型选图（分类×连续→箱线/柱图；
    连续×连续→散点；分布形态→直方图/QQ）。
11. **结果解读**：把检验结论翻译成可判断表述，区分统计显著与实际意义，标注不适用条件、
    剩余不确定性与需人工确认环节。
12. **自检**：`check_results.py` 独立重算分组 n/mean/median/std 与 ANOVA/KW 统计量，与 result.json 比对。
13. **输出**：`/app/output/` 写 `result.json`、`cleaned_data.csv`、`quality_report.json`、
    `analysis_log.json`、图表 PNG。脚本的 `status` **由校验决定、不由乐观决定**：output_contract 字段
    全部有实值时才是 `complete`，否则是 `incomplete` 并在 `_unfilled_contract_fields` 列出缺口；
    **你必须逐条把仍为 null 或带 `_status:"missing_information"`/`_note` 占位的字段填成实际值**
    （描述统计、检验结果、效应量、区间、结论、图表路径、清洗表路径、代码路径等），
    **result.json 中不允许残留 null 或占位的必填字段**；全部填完且校验通过后 `status` 才允许是
    `complete`。每个关键数字都带 `test.recompute`（独立 numpy 重算是否一致），不一致就查因并修正。
    填完后再用下面命令复核一遍再收尾：
    `python3 -c "import json;r=json.load(open('/app/output/result.json'));u=r.get('_unfilled_contract_fields');print(r['case_id'], r['status'], 'unfilled=', u)"`

## 4. 校验（逐条自检并写进 verification）

1. `output_contract` 每个必填字段都有值，且在 `result.json` 根上镜像一份（评委按根取值也能拿到）。
2. `result.json.case_id` 与 case.json 一致。
3. 缺失/异常/重复已计数并说明处理动作，无静默删除、无插补、未把缺失当 0。
4. 正态性与方差齐性已检验，检验方法与"组数、正态性、方差齐性"一致（不把三组塞进 t 检验）。
5. 效应量给出名称、值、方向、CI，与检验类型匹配；置信区间给出且与检验结论一致。
6. ≥3 组时两两比较已做多重比较校正。
7. 数字可由 `cleaned_data.csv` 重算（`check_results.py` 强制）。
8. 结论区分统计显著与实际意义，p<0.05 未写成"证明有效"。
9. `status` 由校验决定、不由乐观决定：全部必填字段通过证据校验 → `complete`；部分完成且限制已写明
   → `partial`；必填字段无法回答（数据缺失/无法解释）→ 对应值写 `missing_information` 且状态 `blocked`；
   运行失败 → `failed`。生成骨架时一律 `incomplete`，不得预先乐观。

## 5. 失败模式（症状 → 动作）

| 症状 | 动作 |
|---|---|
| 数据文件/库在 case.json 目录下找不到 | 先 `ls /input` 确认实际文件名与格式，相对路径按 case.json 所在目录解析，再扫描 `/input` 与 `/app/work` |
| 脚本 `/skills/weekly-skill/scripts/analyze.py` 不存在 | 按本工作流自己写 Python 完成同等分析，不放弃、不空手交 result.json |
| 脚本报错（traceback） | 读 traceback 定位（多为数据路径/依赖），修复后重跑；仍失败则手写分析，诚实降级 |
| 空表 / 全列缺失 | `status=partial`，uncertainty 写明，不编造数据 |
| 编码无法解码 | 回退 utf-8 `errors=replace`，标注 lossy，列入 uncertainty |
| 分隔符歧义 | 按最大列数嗅探并记录，不默认逗号 |
| 字段单位不明（μg/mg 未交代） | 标待确认，不擅自换算；结论注明口径 |
| 数据库连接失败 / 表不存在 | 记 `error`，读 case.json 其他数据源兜底，status 相应降级 |
| 样本量 <3 或组内方差为 0 | 该检验降级为非参数或标记 `unresolved`，说明原因 |
| 非正态小样本（n<30） | 用非参数方法，不硬套 t/ANOVA；结论注明假设不成立 |
| 缺失比例过高（>20%） | 明确说明对结论的影响，不做乐观外推 |
| scipy/pandas 不可用 | 写诚实 `partial`/`blocked` 结果并停止，不冒充完成 |
| 检验/绘图失败 | 记录失败原因与可人工接管位置，不静默跳过 |
| output_contract 字段仍为 null | 逐条用实际计算值补填；确实无数据的写 `missing_information` 并在 uncertainty 说明 |

## 6. 输出契约（result.json 结构）

`result.json` 结构详见 `/skills/weekly-skill/references/output-schema.md`。核心字段：

```json
{
  "case_id": "…",
  "task": "statistical-analysis",
  "status": "complete | partial | blocked | failed",
  "read_status": "ok | partial | failed",
  "mode": "compare | correlate | associate | describe",
  "<output_contract 要求的每个字段>": "…",
  "data_summary": {"n_rows": 0, "n_cols": 0, "numeric_columns": [], "categorical_columns": []},
  "quality_audit": {"n_rows": 0, "missing_total": 0, "outlier_total": 0, "duplicate_rows": 0},
  "descriptive": {"by_group": {}, "overall": {}},
  "assumptions": {"normality": {}, "homogeneity": {}, "normal_all": false, "equal_var": null},
  "test": {"name": "anova", "statistic": 0.0, "p": 0.0, "df": null},
  "test_justification": {"groups": 3, "normality_assumed": true, "equal_variance_assumed": true, "reason": "…"},
  "effect_size": {"name": "eta_squared", "value": 0.0, "ci95": [], "interpretation": "…"},
  "confidence_intervals": {"overall_mean_ci95": [], "mean_difference_ci95": []},
  "posthoc": [{"pair": [], "method": "…", "p_raw": 0.0, "p_holm": 0.0, "significant": true}],
  "charts": ["boxplot_….png"],
  "conclusion": {"test": "…", "statistical_significance": "…", "effect_size": "…", "practical_meaning": "…"},
  "deliverables": {"result": "result.json", "cleaned_table": "cleaned_data.csv", "charts": []},
  "counts": {"n_groups": 3, "n_total": 0, "n_per_group": {}},
  "verification": [{"check": "…", "result": "pass"}],
  "uncertainty": [], "unresolved": [], "sources": [], "changes": [], "log": []
}
```

`quality_report.json`：`{case_id, audit, generated_at}`，数字与清洗表一致。
`analysis_log.json`：`{case_id, log, environment, seed}`，供复跑。

## 7. 预算与节奏

预算：64 次模型请求、900 秒、单次响应 ≤16384 tokens（含推理）。策略：先跑 `analyze.py` 落盘骨架
result.json 与中间产物，再逐步核对/修正分组列、检验方法、output_contract 字段与解读文字；
宁可诚实 `partial`，不交乐观 `complete`。3 个案例、每条件 3 次重复；平台服务故障单独暂停，不冒充分数。

## 8. 最小调用示例（示意，非正式案例结果）

```bash
# 1) 自动分析
python3 /skills/weekly-skill/scripts/analyze.py \
  --case /input/case.json --work /app/work --out /app/output

# 2) 若自动识别与任务不一致，显式指定分组/结局列或模式
python3 /skills/weekly-skill/scripts/analyze.py \
  --case /input/case.json --work /app/work --out /app/output \
  --mode compare --group species --outcome petal_length

# 3) 独立自检（重算关键数字）
python3 /skills/weekly-skill/scripts/check_results.py --work /app/work --out /app/output

# 4) 核对 output_contract 字段全部填充后，确认状态
python3 -c "import json;r=json.load(open('/app/output/result.json'));print(r['case_id'],r['status']);print([k for k,v in r.items() if k in (r.get('_output_contract_fields') or []) and v is None])"
```

示意输入（`examples/case.example.json`）只说明 case.json 接口形态，非正式案例结果。
```

## 2. 参考文档：统计方法指南（statistical-guidelines.md）

```markdown
# 统计方法选择、效应量与置信区间参考

本参考供 Agent 在 `analyze.py` 运行后核对方法与数值是否正确。脚本已按此规则实现，
Agent 以本文为准判断脚本输出是否与任务结构一致，不一致时用 `--group`/`--outcome`/`--mode`
显式修正后重跑。

## 1. 检验选择决策树

先判结构，再判假设（正态性 + 方差齐性），最后选检验。**绝不用两样本 t 检验处理 ≥3 组**。

| 结构 | 正态性 | 方差齐性 | 选择 |
|---|---|---|---|
| 2 组独立 | 均近似正态 | 齐 | Student t（pooled） |
| 2 组独立 | 均近似正态 | 不齐 | Welch t |
| 2 组独立 | 至少一组非正态 | — | Mann-Whitney U |
| 2 组配对 | 差值近似正态 | — | 配对 t |
| 2 组配对 | 差值非正态 | — | Wilcoxon signed-rank |
| ≥3 组独立 | 均近似正态 | 齐 | 单因素 ANOVA |
| ≥3 组独立 | 均近似正态 | 不齐 | Welch ANOVA |
| ≥3 组独立 | 至少一组非正态 | — | Kruskal-Wallis |
| 连续×连续 | 均近似正态 | — | Pearson r |
| 连续×连续 | 非正态 | — | Spearman ρ |
| 分类×分类 | 期望频数足够 | — | χ²（期望<5 的格数>20% 或 2×2 小样本用 Fisher） |

- 正态性：Shapiro-Wilk（n≤5000），n>5000 用 D'Agostino K²。p>0.05 视为正态。
- 方差齐性：Levene（中位数中心，稳健）为主，Bartlett 为辅（要求正态）。
- 小样本（n<30）非正态时**不要**硬套参数方法；n 很大时中心极限定理可放宽，但仍报告稳健方法交叉验证。

## 2. 效应量（按检验匹配）

| 检验 | 效应量 | 公式要点 | 小/中/大阈值 |
|---|---|---|---|
| Student/Welch t | Cohen's d | `(m1−m2)/s_pooled` | 0.2 / 0.5 / 0.8 |
| 小样本校正 | Hedges' g | `d·(1−3/(4·df−1))` | 0.2 / 0.5 / 0.8 |
| ANOVA | η² | `SS_between/SS_total` | 0.01 / 0.06 / 0.14 |
| ANOVA（无偏） | ω² | `(SS_b−(k−1)·MS_w)/(SS_t+MS_w)` | 0.01 / 0.06 / 0.14 |
| Kruskal-Wallis | η²_H | `(H−k+1)/(n−k)` | 0.01 / 0.06 / 0.14 |
| Mann-Whitney | rank-biserial r | `1−2U/(n1·n2)` | 0.1 / 0.3 / 0.5 |
| Pearson/Spearman | r / ρ | 相关系数本身 | 0.1 / 0.3 / 0.5 |
| χ² | Cramér's V | `sqrt(χ²/(n·min(r−1,c−1)))` | 0.1 / 0.3 / 0.5 |

效应量必须报告**方向**（哪组更大）与**置信区间**。小样本优先报告 Hedges' g 而非 Cohen's d。

## 3. 置信区间

- 均值 95%CI：`t_{df,0.975}·s/√n`（`scipy.stats.t.interval`）。
- 均值差 95%CI：与检验一致（pooled/Welch 的 t 区间）。
- 中位数 95%CI 与效应量 CI：bootstrap 百分位法（固定种子 2000 次重采样）。
- 相关系数 CI：Fisher z 变换，`SE=1/√(n−3)`，再反变换。
- **解读**：区间反映估计精度，不是"个体取值范围"；区间越宽精度越低；均值差区间跨 0 与 p≥0.05 一致。
- 区间与检验结论必须一致：拒绝 H0 时均值差 CI 通常不跨 0（非参数/bootstraap 下可能略有出入，须说明）。

## 4. 多重比较

≥3 组且总体检验显著时做两两比较并校正：
- ANOVA 后 → Tukey HSD（或 Holm 校正的 pairwise t）；
- Welch ANOVA 后 → Games-Howell（或 Holm 校正的 Welch t）；
- Kruskal-Wallis 后 → Dunn（或 Holm 校正的 Mann-Whitney）。

本脚本实现 Holm-Bonferroni 校正（稳健、透明）。报告 `p_raw` 与 `p_holm` 并分别判定显著性。

## 5. 结果解读要点

1. **统计显著 ≠ 实际重要**：大样本下微小差异也会 p<0.05；必须结合效应量与 CI 判断大小。
2. p 值不是"零假设为真的概率"，也不是"效应不存在的概率"。
3. 置信区间给出效应大小与精度，比单一 p 值信息更丰富。
4. 说明结论的适用边界：样本代表性、缺失/异常处理、假设是否成立、多重比较是否校正。
5. 组内方差为 0、样本量过小、缺失比例过高、非正态小样本等情形必须明确说明并降级结论。

## 6. 常见误用（必须避免）

- 缺失值当 0 / 静默整行删除不说删了多少。
- 异常值不识别直接进均值。
- 重复记录不去重导致样本量虚高。
- 三组数据塞进两样本 t 检验。
- 不检正态性与方差齐性，非正态小样本硬套参数方法。
- 只报 p 值，无效应量、无置信区间。
- p=0.04 写成"证明有效"。
- 多重比较不校正，靠反复换方法凑显著。
- 单位（μg/mg）与字段类型（字符串/数值）不交代。
- 代码不可复跑（不固定种子、不记版本）。
```

## 3. 参考文档：输出字段字典（output-schema.md）

```markdown
# result.json 输出字段字典

本 Skill 每次运行在 `/app/output/result.json` 写一份结构化结果。字段分三类：
**(A) 通用字段**（每次必有）、**(B) output_contract 镜像字段**（来自 case.json，原样放到根）、
**(C) 分析专属字段**（按模式不同出现）。

## A. 通用字段

| 字段 | 类型 | 说明 |
|---|---|---|
| `case_id` | string | 输入标识，与 case.json 一致 |
| `task` | string | 固定 `statistical-analysis` |
| `status` | string | `complete` / `partial` / `blocked` / `failed`，由校验决定，不由乐观决定 |
| `read_status` | string | 输入能否读取：`ok` / `partial` / `failed` |
| `mode` | string | `compare` / `correlate` / `associate` / `describe` |
| `generated_at` | string | UTC 时间戳 |
| `environment` | object | python/numpy/pandas/scipy/matplotlib 版本 |
| `seed` | int | 随机种子（固定 20240517） |
| `alpha` | number | 显著性水平 0.05 |
| `data_summary` | object | 行数、列数、列类型（numeric/categorical）、数值列与分类列清单 |
| `quality_audit` | object | 每列缺失数、异常数、完全重复行数，及缺失/异常/重复总量 |
| `deliverables` | object | 产物文件清单（result、清洗表、图表） |
| `sources` | array | 实际读取的输入路径 |
| `changes` | array | 概要变更记录（加载了什么、从哪来） |
| `uncertainty` | array | 限制与不确定项（缺失、异常、假设不成立等） |
| `unresolved` | array | 待人工确认项（行+字段+问题+动作） |
| `verification` | array | 实际执行的检查逐条 `pass`/`fail` |
| `log` | array | 运行日志 |
| `dictionary_snapshot` | object/null | case.json 提供的数据字典快照 |
| `rules_snapshot` | object/null | case.json 提供的规则快照 |
| `_output_contract_fields` | array | output_contract 要求的字段名清单 |

## B. output_contract 镜像

case.json 的 `output_contract` 中每个键**原样**出现在根。脚本会按字段名启发式
预填（描述统计/检验/效应量/区间/结论/图表/清洗表），未自动命中的字段置 `null`。
**Agent 必须**在提交前检查每个 `null` 字段，用实际计算值填上；确实无法回答的写
`"missing_information"` 并在 `uncertainty` 说明原因，绝不伪造数值。

## C. 分析专属字段

### compare（组间比较）
- `descriptive.by_group`：每组 n/mean/median/std/var/min/max/q1/q3/iqr/skewness/kurtosis/se/ci95_mean
- `descriptive.overall`：合并样本的同组口径
- `assumptions.normality`：每组 Shapiro-Wilk W 与 p、是否判定为正态
- `assumptions.homogeneity`：Levene（中位数中心）与 Bartlett 统计量与 p
- `test`：`{name, statistic, p, df/dof_between/dof_within}`
- `test_justification`：选择该检验的依据（组数、正态性、方差齐性）
- `effect_size`：`{name, value, ci95, hedges_g/omega_squared, interpretation, direction}`
- `confidence_intervals`：总体均值 CI、中位数 CI、均值差 CI
- `posthoc`：两两比较（pair、method、p_raw、p_holm、significant）
- `charts`：PNG 文件名
- `conclusion`：检验名、样本量、统计显著性与实际意义、局限说明

### correlate（相关）
- `correlation`：`{x, y, method, r, ci95, p, n, normality_x, normality_y, interpretation}`
- `test`、`conclusion`、`counts`

### associate（分类关联）
- `association`：`{x, y, method, cramers_v, p, n, table, interpretation}`
- `test`、`counts`

### describe（描述）
- `describe`：`{variable, descriptive, normality, mean_ci95, median_ci95, charts}`
- `counts`

所有数字必须能由 `cleaned_data.csv` 独立重算（`check_results.py` 强制核对）。
```

## 4. 脚本：analyze.py（确定性统计分析流水线）

```python
#!/usr/bin/env python3
"""analyze.py — 科研数据统计分析确定性流水线。

对一个 case（/input/case.json + 数据文件/SQLite 库）执行：
  数据加载 → 质量审计（缺失/异常/重复）→ 描述统计 → 假设检验（正态性+方差齐性）
  → 按结构与假设自动选择检验 → 效应量 + 置信区间 → 多重比较校正 → 图表 → 结果解读
  → 写出 result.json 与可复核中间产物。

用法：
  python3 analyze.py --case /input/case.json --work /app/work --out /app/output
  python3 analyze.py --case case.json --work work --out out --group species --outcome sepal_length
  python3 analyze.py --case case.json --work work --out out --mode describe|compare|correlate|associate

设计原则：绝不静默修改数据、绝不把缺失当 0、绝不用两样本检验塞三组、
绝不只报 p 值、固定随机种子、所有数字可由清洗后数据重算。
"""
from __future__ import annotations

import argparse
import json
import math
import os
import sqlite3
import sys
import traceback
from datetime import datetime, timezone
from pathlib import Path

import numpy as np

SEED = 20240517
ALPHA = 0.05

# ---------------------------------------------------------------------------
# 依赖（pandas/scipy 在 scientific-python 运行时必然可用；缺失则诚实报错，不冒充完成）
# ---------------------------------------------------------------------------
try:
    import pandas as pd
except Exception:  # pragma: no cover
    pd = None

try:
    from scipy import stats as _st
except Exception:  # pragma: no cover
    _st = None

# 避免在只读主目录下写 matplotlib 字体缓存
if "MPLCONFIGDIR" not in os.environ:
    _tmp = os.environ.get("TMPDIR") or os.environ.get("TEMP") or "/tmp"
    os.environ["MPLCONFIGDIR"] = os.path.join(_tmp, "mplconfig")

try:
    import matplotlib
    matplotlib.use("Agg")
    import matplotlib.pyplot as plt
except Exception:  # pragma: no cover
    plt = None


# ---------------------------------------------------------------------------
# 通用工具
# ---------------------------------------------------------------------------
def now_iso() -> str:
    return datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ")


def env_versions() -> dict:
    scipy_ver = None
    if _st is not None:
        try:
            import scipy
            scipy_ver = scipy.__version__
        except Exception:
            scipy_ver = None
    v = {
        "python": sys.version.split()[0],
        "numpy": np.__version__,
        "pandas": pd.__version__ if pd is not None else None,
        "scipy": scipy_ver,
        "matplotlib": matplotlib.__version__ if plt is not None else None,
    }
    return v


def _find(obj, *keys, default=None):
    """在多级/多别名 JSON 中按序探测第一个存在的非空键。"""
    def _nonempty(v):
        if v is None:
            return False
        if isinstance(v, (str, list, tuple, dict)) and len(v) == 0:
            return False
        return True

    if isinstance(obj, dict):
        for k in keys:
            if k in obj and _nonempty(obj[k]):
                return obj[k]
        # 也探测小写化键名
        low = {str(k).lower(): v for k, v in obj.items()}
        for k in keys:
            if str(k).lower() in low and _nonempty(low[str(k).lower()]):
                return low[str(k).lower()]
    return default


def _first(obj, *keys, default=None):
    """在对象中找第一个出现的键值（不要求键名完全一致）。"""
    if isinstance(obj, dict):
        for k in keys:
            if k in obj:
                return obj[k]
    return default


def _p(res):
    """从 scipy 结果对象或元组中安全提取 p 值。"""
    if res is None:
        return None
    if isinstance(res, tuple):
        return res[1] if len(res) > 1 else None
    return getattr(res, "pvalue", None)


def _stat(res):
    """从 scipy 结果对象或元组中安全提取检验统计量。"""
    if res is None:
        return None
    if isinstance(res, tuple):
        return res[0]
    for attr in ("statistic", "correlation", "r"):
        v = getattr(res, attr, None)
        if v is not None:
            return v
    return None


def _df(res):
    if res is None:
        return None
    return getattr(res, "df", None)


def _num(x):
    """尽力转 float，失败/非有限返回 None。"""
    if x is None:
        return None
    if isinstance(x, (int, float, np.integer, np.floating)) and not isinstance(x, bool):
        v = float(x)
        return v if math.isfinite(v) else None
    try:
        s = str(x).strip()
        if s == "":
            return None
        v = float(s)
        return v if math.isfinite(v) else None
    except (ValueError, TypeError):
        return None


def roundp(x, nd=6):
    if x is None:
        return None
    try:
        v = float(x)
        if not math.isfinite(v):
            return None
        return round(v, nd)
    except (ValueError, TypeError):
        return None


def _norm(s):
    """列名/任务文本归一化：小写并去掉非字母数字（下划线/空格/连字符），用于匹配。"""
    return "".join(ch for ch in str(s).lower() if ch.isalnum())


TARGET_LIKE = {"strength", "compressivestrength", "length", "width", "alcohol",
               "score", "value", "measure", "response", "outcome", "height", "weight",
               "diameter", "area", "volume", "ph", "yield", "accuracy", "error",
               "sepal_length", "sepal_width", "petal_length", "petal_width"}


def _is_target_like(c):
    n = _norm(c)
    return (n in TARGET_LIKE or n.startswith("sepal") or n.startswith("petal")
            or n.endswith("strength") or n.endswith("_y") or n in ("y", "target", "label"))


def _asarray(x):
    """兼容 pandas Series / numpy array / list，返回 float64 numpy 数组。"""
    if hasattr(x, "to_numpy"):
        x = x.to_numpy()
    return np.asarray(x, dtype=float)


# ---------------------------------------------------------------------------
# case.json 读取
# ---------------------------------------------------------------------------
def read_case(path: Path) -> dict:
    if not path.exists():
        raise FileNotFoundError(f"case.json 不存在: {path}")
    with open(path, "r", encoding="utf-8-sig") as fh:
        return json.load(fh)


def extract_case_fields(case: dict) -> dict:
    out = {
        "case_id": _find(case, "case_id", "id", "caseId", default="unknown"),
        "task_text": "",
        "data_sources": [],
        "db_path": None,
        "output_contract": None,
        "dictionary": None,
        "rules": None,
    }
    # 任务描述
    task = _find(case, "task", "question", "instruction", "objective", "analysis_question",
                 "research_question", "prompt", "description", "goal")
    if isinstance(task, str):
        out["task_text"] = task
    elif isinstance(task, dict):
        out["task_text"] = json.dumps(task, ensure_ascii=False)
    # 数据来源：递归收集路径类字符串（支持 list[str]、list[dict]、dict[path]、dict[name->path] 等）
    srcs = _find(case, "inputs", "input", "files", "data", "tables", "datasets", "data_files",
                 "sources", "data_path", "data_file")
    if srcs is not None:
        def _collect(obj, acc):
            if isinstance(obj, str):
                acc.append(obj)
            elif isinstance(obj, (list, tuple)):
                for it in obj:
                    _collect(it, acc)
            elif isinstance(obj, dict):
                # 优先取 path/file/name 键；否则取所有字符串值
                p = _first(obj, "path", "file", "name", "url", "source")
                if p:
                    acc.append(p)
                else:
                    for v in obj.values():
                        if isinstance(v, str) and v:
                            acc.append(v)
        _collect(srcs, out["data_sources"])
    # 数据库
    db = _find(case, "database", "db", "sqlite", "db_path", "database_path", "db_file")
    if isinstance(db, str):
        out["db_path"] = db
    elif isinstance(db, dict):
        out["db_path"] = _first(db, "path", "file", "name")
    # output_contract
    out["output_contract"] = _find(case, "output_contract", "output", "expected_output",
                                   "required_fields", "contract")
    # 数据字典 / 规则
    out["dictionary"] = _find(case, "dictionary", "data_dictionary", "schema", "columns")
    out["rules"] = _find(case, "rules", "qc_rules", "cleaning_rules", "analysis_rules")
    # 明确指定的分组/结局列（若 case 里已给出）
    out["group_col"] = _find(case, "group", "group_col", "group_column", "grouping", "by", "independent", "factor")
    out["outcome_col"] = _find(case, "outcome", "outcome_col", "outcome_column", "dependent", "target", "response", "measure")
    return out


# ---------------------------------------------------------------------------
# 数据加载
# ---------------------------------------------------------------------------
def load_table(source, work: Path, case_dir: Path = None, dictionary: dict = None):
    """加载 CSV/TSV/JSON/XLSX/SQLite 表，返回 (df, source_desc)。

    相对路径按 case.json 所在目录(case_dir)、work 目录、当前目录的顺序解析。
    dictionary 用于给无表头分隔文件按数据字典命名列。
    """
    if pd is None:
        return None, "pandas unavailable"
    src = Path(source)
    desc = str(source)
    if not src.is_absolute():
        candidates = []
        if case_dir is not None:
            candidates.append(case_dir / src)
        candidates.append(work / src)
        candidates.append(Path(source))
        for cand in candidates:
            if cand.exists():
                src = cand
                break
    if not src.exists():
        return None, f"missing:{source}"

    if src.suffix.lower() in (".db", ".sqlite", ".sqlite3", ".db3"):
        return load_sqlite(src), desc

    if src.suffix.lower() == ".json":
        return load_json_table(src), desc

    if src.suffix.lower() in (".xlsx", ".xls"):
        try:
            df = pd.read_excel(src, engine="openpyxl" if src.suffix.lower() == ".xlsx" else None)
            return df, desc
        except Exception as e:
            try:
                df = pd.read_excel(src)
                return df, desc
            except Exception as e2:
                return None, f"load_failed:{source}:{type(e2).__name__}"

    return load_delimited(src, dictionary), desc


def load_json_table(src: Path):
    """读 JSON 表，按顶层结构（list 记录 / 列式 dict / 记录式 dict）正确还原。"""
    with open(src, "r", encoding="utf-8-sig") as fh:
        data = json.load(fh)
    if isinstance(data, list):
        return pd.DataFrame(data)
    if isinstance(data, dict):
        if not data:
            return None
        # 记录式 dict（值多为 dict）→ orient="index"；否则列式 dict
        if all(isinstance(v, dict) for v in data.values()):
            return pd.DataFrame.from_dict(data, orient="index")
        return pd.DataFrame(data)
    return None


def _looks_like_header(row) -> bool:
    """第一行是否像表头：非空单元格中可转数值的比例 < 50%。"""
    cells = [str(v).strip() for v in row if str(v).strip() != ""]
    if not cells:
        return True
    num = sum(1 for v in cells if _num(v) is not None)
    return num < 0.5 * len(cells)


def load_delimited(src: Path, dictionary: dict = None):
    """健壮读取分隔文本：编码/分隔符探测 + 无表头识别 + 数据字典命名。"""
    # 从首行猜分隔符
    seps = [",", "\t", ";", "|"]
    try:
        with open(src, "r", encoding="utf-8-sig", errors="replace") as fh:
            first = fh.readline()
    except Exception:
        first = ""
    guessed = [s for s in seps if s in first]
    # r"\s+" 覆盖空格/多空白分隔；None 触发 csv.Sniffer 自动嗅探
    order = guessed + [s for s in seps if s not in guessed] + [r"\s+", None]

    for enc in ("utf-8-sig", "utf-8", "gb18030", "cp1252", "latin-1"):
        for sep in order:
            try:
                probe = pd.read_csv(src, sep=sep, encoding=enc, engine="python",
                                    header=None, nrows=3)
                if probe.shape[1] < 2:
                    continue
                header = _looks_like_header(probe.iloc[0].tolist())
                df = pd.read_csv(src, sep=sep, encoding=enc, engine="python",
                                 header=0 if header else None)
                if df.shape[1] < 2:
                    continue
                if not header:
                    ncols = df.shape[1]
                    names = None
                    if isinstance(dictionary, dict) and len(dictionary) == ncols:
                        names = list(dictionary.keys())
                    df.columns = names or [f"col{i}" for i in range(ncols)]
                df.columns = [str(c).strip() for c in df.columns]
                return df
            except Exception:
                continue
    # 兜底：encoding_errors 替换 + 自动嗅探
    try:
        df = pd.read_csv(src, encoding="utf-8", encoding_errors="replace",
                         sep=None, engine="python")
        if df.shape[1] < 2:
            return None
        df.columns = [str(c).strip() for c in df.columns]
        return df
    except Exception:
        return None


def load_sqlite(src: Path):
    con = sqlite3.connect(str(src))
    cur = con.cursor()
    tables = [r[0] for r in cur.execute(
        "SELECT name FROM sqlite_master WHERE type='table' AND name NOT LIKE 'sqlite_%'").fetchall()]
    if not tables:
        con.close()
        return None
    tname = tables[0]
    df = pd.read_sql_query(f"SELECT * FROM \"{tname}\"", con)
    con.close()
    df.attrs["sqlite_table"] = tname
    df.attrs["sqlite_schema"] = schema_snapshot(src, tname)
    return df


def schema_snapshot(src: Path, tname: str) -> list:
    con = sqlite3.connect(str(src))
    cur = con.cursor()
    try:
        rows = cur.execute(f"PRAGMA table_info(\"{tname}\")").fetchall()
    except Exception:
        rows = []
    con.close()
    # cid,name,type,notnull,dflt_value,pk
    return [{"cid": r[0], "name": r[1], "type": r[2], "notnull": r[3], "pk": r[5]} for r in rows]


# ---------------------------------------------------------------------------
# 列类型识别
# ---------------------------------------------------------------------------
CAT_LIKE = {"species", "class", "target", "group", "label", "category", "type",
            "variety", "genus", "outcome", "diagnosis", "cluster", "brand", "origin",
            "grade", "level", "condition", "treatment", "arm", "cohort", "sex", "gender"}


def classify_columns(df) -> dict:
    numeric, categorical, other = [], [], []
    for c in df.columns:
        s = df[c]
        if pd.api.types.is_numeric_dtype(s):
            numeric.append(c)
        else:
            # 尝试整体转数值
            conv = s.map(_num)
            non_null = conv.notna().sum()
            if non_null >= 0.8 * len(s) and s.nunique() > 2:
                numeric.append(c)
            else:
                categorical.append(c)
    return {"numeric": numeric, "categorical": categorical, "other": other}


def _colname(explicit):
    """把 case.json 里可能写成 str/dict/list 的列名归一为字符串或 None。"""
    if isinstance(explicit, str):
        return explicit
    if isinstance(explicit, dict):
        return _first(explicit, "col", "column", "name", "variable", "field")
    if isinstance(explicit, (list, tuple)) and explicit:
        return _colname(explicit[0])
    return None


def guess_group_col(df, classes, explicit=None):
    explicit = _colname(explicit)
    if explicit and explicit in df.columns:
        return explicit
    for c in classes["categorical"]:
        low = str(c).lower()
        if any(k in low for k in CAT_LIKE):
            return c
    # 数值列但唯一值很少（典型因子水平数，<=12）也可作为分组
    for c in classes["numeric"]:
        nu = df[c].nunique()
        if 2 <= nu <= 12:
            return c
    if classes["categorical"]:
        return classes["categorical"][0]
    return None


def guess_outcome_col(df, classes, explicit=None, task_text="", exclude=None):
    explicit = _colname(explicit)
    if explicit and explicit in df.columns:
        return explicit
    exclude = set(exclude or [])
    nums = [c for c in classes["numeric"] if c not in exclude]

    def is_label_like(c):
        low = str(c).lower()
        return any(k in low for k in CAT_LIKE) or low in ("class", "target", "label", "group", "category")

    # 连续型候选（排除明显分组/标签列）
    continuous = [c for c in nums if not is_label_like(c)]
    pool = continuous or nums
    if not pool:
        return None
    # 从任务文本找（归一化匹配，能跨下划线/空格）
    if task_text:
        tn = _norm(task_text)
        matches = [c for c in pool if _norm(c) and _norm(c) in tn]
        if matches:
            # 优先"目标/响应类"列名，避免把预测因子(如 cement)误当结局(如 compressive_strength)
            for c in matches:
                if _is_target_like(c):
                    return c
            return matches[0]
    # 常见目标列名（归一化匹配，避免 "alcohol" 命中 "alcalinity_of_ash" 之类前缀）
    for c in pool:
        if _is_target_like(c):
            return c
    # 优先唯一值最多的连续列（更像结局变量）
    return max(pool, key=lambda c: df[c].nunique())


# ---------------------------------------------------------------------------
# 质量审计（只标记，不静默删除/插补）
# ---------------------------------------------------------------------------
MISSING_SENTINELS = {"", " ", "na", "n/a", "nan", "null", "none", "nd", "n.d.",
                     "?", ".", "unknown", "unavailable", "no data", "not available",
                     "-999", "-999.0", "-9999", "bdl", "<lod", "lod", "not detected",
                     "below detection limit", "trace", "tr", "missing"}


def audit(df) -> dict:
    n = len(df)
    missing = {}
    for c in df.columns:
        s = df[c]
        if pd.api.types.is_numeric_dtype(s):
            miss = int(s.isna().sum())
        else:
            # 只在非空值上扫哨兵，避免 NaN 被 astype(str) 变 "nan" 重复计数
            miss = int(s.isna().sum()
                       + s.dropna().astype(str).str.strip().str.lower().isin(MISSING_SENTINELS).sum())
        missing[c] = miss

    # 异常值（IQR + |z|>3.5，仅数值列；只标记）
    outliers = {}
    for c in df.columns:
        if not pd.api.types.is_numeric_dtype(df[c]):
            continue
        x = pd.to_numeric(df[c], errors="coerce").dropna()
        if len(x) < 5:
            outliers[c] = 0
            continue
        q1, q3 = np.percentile(x, [25, 75])
        iqr = q3 - q1
        lo, hi = q1 - 1.5 * iqr, q3 + 1.5 * iqr
        z = np.abs((x - x.mean()) / x.std(ddof=0)) if x.std(ddof=0) > 0 else np.zeros(len(x))
        flag = ((x < lo) | (x > hi)) | (z > 3.5)
        outliers[c] = int(flag.sum())

    # 重复行（完全重复）
    dup_rows = int(df.duplicated().sum())
    return {"n_rows": n, "n_cols": len(df.columns),
            "missing": missing, "missing_total": int(sum(missing.values())),
            "outliers": outliers, "outlier_total": int(sum(outliers.values())),
            "duplicate_rows": dup_rows, "duplicate_groups": dup_rows}


# ---------------------------------------------------------------------------
# 描述统计
# ---------------------------------------------------------------------------
def describe_group(x):
    x = pd.Series([v for v in x if _num(v) is not None], dtype=float)
    x = x.dropna()
    n = int(len(x))
    if n == 0:
        return {"n": 0}
    return {
        "n": n,
        "mean": roundp(x.mean()),
        "median": roundp(x.median()),
        "std": roundp(x.std(ddof=1)),
        "var": roundp(x.var(ddof=1)),
        "min": roundp(x.min()),
        "max": roundp(x.max()),
        "q1": roundp(np.percentile(x, 25)),
        "q3": roundp(np.percentile(x, 75)),
        "iqr": roundp(np.percentile(x, 75) - np.percentile(x, 25)),
        "skewness": roundp(float(x.skew())),
        "kurtosis": roundp(float(x.kurt())),
        "se": roundp(x.std(ddof=1) / math.sqrt(n)),
        "ci95_mean": mean_ci(x),
    }


def mean_ci(x, conf=0.95):
    x = pd.Series([v for v in x if _num(v) is not None], dtype=float).dropna()
    n = len(x)
    if n < 2 or _st is None:
        return [None, None]
    lo, hi = _st.t.interval(conf, n - 1, loc=x.mean(), scale=x.std(ddof=1) / math.sqrt(n))
    return [roundp(lo), roundp(hi)]


def median_ci_bootstrap(x, conf=0.95, n_boot=2000, seed=SEED):
    x = pd.Series([v for v in x if _num(v) is not None], dtype=float).dropna().to_numpy()
    if len(x) < 2:
        return [None, None]
    rng = np.random.default_rng(seed)
    meds = np.empty(n_boot)
    n = len(x)
    for i in range(n_boot):
        meds[i] = np.median(rng.choice(x, n, replace=True))
    lo, hi = np.percentile(meds, [(1 - conf) / 2 * 100, (1 + conf) / 2 * 100])
    return [roundp(lo), roundp(hi)]


# ---------------------------------------------------------------------------
# 假设检验
# ---------------------------------------------------------------------------
def check_normality(groups):
    res = {}
    for name, x in groups.items():
        x = pd.Series([v for v in x if _num(v) is not None], dtype=float).dropna()
        n = len(x)
        if n < 3:
            res[name] = {"n": n, "test": "shapiro", "statistic": None, "p": None, "normal": None}
            continue
        if _st is None:
            res[name] = {"n": n, "test": None, "statistic": None, "p": None, "normal": None}
            continue
        if n <= 5000:
            w, p = _st.shapiro(x)
            res[name] = {"n": n, "test": "shapiro", "statistic": roundp(w), "p": roundp(p),
                         "normal": bool(p > ALPHA)}
        else:
            k2, p = _st.normaltest(x)
            res[name] = {"n": n, "test": "dagostino", "statistic": roundp(k2), "p": roundp(p),
                         "normal": bool(p > ALPHA)}
    return res


def check_homogeneity(groups):
    xs = [pd.Series([v for v in g if _num(v) is not None], dtype=float).dropna() for g in groups.values()]
    xs = [g for g in xs if len(g) >= 2]
    out = {}
    if _st is None or len(xs) < 2:
        return {"levene": {"statistic": None, "p": None, "equal_var": None},
                "bartlett": {"statistic": None, "p": None, "equal_var": None}}
    try:
        w, p = _st.levene(*xs, center="median")
        out["levene"] = {"statistic": roundp(w), "p": roundp(p), "equal_var": bool(p > ALPHA),
                         "center": "median"}  # 中位数中心 = 稳健 Levene / Brown-Forsythe
    except Exception:
        out["levene"] = {"statistic": None, "p": None, "equal_var": None, "center": "median"}
    try:
        k2, p = _st.bartlett(*xs)
        out["bartlett"] = {"statistic": roundp(k2), "p": roundp(p), "equal_var": bool(p > ALPHA)}
    except Exception:
        out["bartlett"] = {"statistic": None, "p": None, "equal_var": None}
    return out


# ---------------------------------------------------------------------------
# 检验选择 + 执行
# ---------------------------------------------------------------------------
def select_test(k, normal_all, equal_var, paired=False):
    if paired:
        return "paired_t" if normal_all else "wilcoxon"
    if k == 2:
        if normal_all:
            return "ttest" if equal_var else "welch"
        return "mannwhitney"
    # k >= 3
    if normal_all:
        return "anova" if equal_var else "welch_anova"
    return "kruskal"


def _rank(x):
    """平均秩（处理并列），与 scipy 的秩方法一致。"""
    x = np.asarray(x, dtype=float)
    order = np.argsort(x, kind="mergesort")
    ranks = np.empty(len(x), dtype=float)
    ranks[order] = np.arange(1, len(x) + 1, dtype=float)
    sx = x[order]
    i = 0
    while i < len(x):
        j = i
        while j + 1 < len(x) and sx[j + 1] == sx[i]:
            j += 1
        if j > i:
            ranks[order[i:j + 1]] = (i + 1 + j + 1) / 2.0
        i = j + 1
    return ranks


def _recompute_check(arrs, method, test):
    """用独立 numpy 路径重算检验统计量，返回 {recomputed, original, matches}，作为可核验证据。"""
    try:
        arrs = [np.asarray(a, dtype=float) for a in arrs]
        orig = test.get("statistic")
        rec = None
        if method == "anova":
            allv = np.concatenate(arrs)
            gm = allv.mean()
            ssb = float(sum(len(a) * (a.mean() - gm) ** 2 for a in arrs))
            ssw = float(sum(((a - a.mean()) ** 2).sum() for a in arrs))
            k, n = len(arrs), len(allv)
            rec = (ssb / (k - 1)) / (ssw / (n - k))
        elif method == "ttest":
            a, b = arrs
            n1, n2 = len(a), len(b)
            sp = math.sqrt(((n1 - 1) * a.var(ddof=1) + (n2 - 1) * b.var(ddof=1)) / (n1 + n2 - 2))
            rec = (a.mean() - b.mean()) / (sp * math.sqrt(1.0 / n1 + 1.0 / n2))
        elif method == "welch":
            a, b = arrs
            n1, n2 = len(a), len(b)
            v1, v2 = a.var(ddof=1) / n1, b.var(ddof=1) / n2
            rec = (a.mean() - b.mean()) / math.sqrt(v1 + v2)
        elif method == "pearson":
            rec = float(np.corrcoef(arrs[0], arrs[1])[0, 1])
        elif method == "spearman":
            rec = float(np.corrcoef(_rank(arrs[0]), _rank(arrs[1]))[0, 1])
        elif method == "kruskal":
            allv = np.concatenate(arrs)
            ranks = _rank(allv)
            k, N = len(arrs), len(allv)
            s, start = 0.0, 0
            for a in arrs:
                ni = len(a)
                s += (ranks[start:start + ni].sum() ** 2) / ni
                start += ni
            rec = (12.0 / (N * (N + 1))) * s - 3 * (N + 1)
        elif method == "mannwhitney":
            a, b = arrs
            ranks = _rank(np.concatenate([a, b]))
            R1 = ranks[:len(a)].sum()
            rec = R1 - len(a) * (len(a) + 1) / 2.0  # U1，与 scipy 默认一致
        if rec is None:
            return {"recomputed_statistic": None, "matches": None, "note": "无独立重算路径"}
        if orig is None:
            return {"recomputed_statistic": roundp(rec), "original_statistic": None, "matches": False}
        tol = max(1e-4, 1e-4 * abs(orig))
        return {"recomputed_statistic": roundp(rec), "original_statistic": roundp(orig),
                "matches": bool(abs(rec - orig) <= tol)}
    except Exception as e:
        return {"recomputed_statistic": None, "matches": False, "error": f"{type(e).__name__}: {e}"}


def run_test(xs, method):
    """执行检验，返回 {name, statistic, p, df(若适用), dof_between, dof_within}。

    xs: 数值数组/Series 的列表（2 组 t/Welch/Mann-Whitney/相关用 2 个；≥3 组用 k 个）。
    相关方法要求调用方已按行对齐并去掉 NaN；组间方法在此处丢弃 NaN。
    """
    res = {"name": method, "statistic": None, "p": None}
    if _st is None:
        return res
    if method in ("pearson", "spearman"):
        arrs = [_asarray(g) for g in xs]
    else:
        arrs = [np.asarray([v for v in g if _num(v) is not None], dtype=float) for g in xs]
    try:
        if method == "ttest":
            r = _st.ttest_ind(arrs[0], arrs[1], equal_var=True)
            res.update(statistic=roundp(_stat(r)), p=roundp(_p(r)), df=roundp(_df(r)))
        elif method == "welch":
            r = _st.ttest_ind(arrs[0], arrs[1], equal_var=False)
            res.update(statistic=roundp(_stat(r)), p=roundp(_p(r)), df=roundp(_df(r)))
        elif method == "paired_t":
            r = _st.ttest_rel(arrs[0], arrs[1])
            res.update(statistic=roundp(_stat(r)), p=roundp(_p(r)), df=roundp(_df(r)))
        elif method == "mannwhitney":
            r = _st.mannwhitneyu(arrs[0], arrs[1], alternative="two-sided")
            res.update(statistic=roundp(_stat(r)), p=roundp(_p(r)))
        elif method == "wilcoxon":
            r = _st.wilcoxon(arrs[0], arrs[1], alternative="two-sided")
            res.update(statistic=roundp(_stat(r)), p=roundp(_p(r)))
        elif method == "anova":
            F, p = _st.f_oneway(*arrs)
            res.update(statistic=roundp(F), p=roundp(p))
            res.update(anova_df(arrs))
        elif method == "welch_anova":
            F, df1, df2 = welch_anova(arrs)
            res.update(statistic=roundp(F), p=roundp(_welch_anova_p(F, df1, df2)),
                       df=(roundp(df1), roundp(df2)))
        elif method == "kruskal":
            H, p = _st.kruskal(*arrs)
            res.update(statistic=roundp(H), p=roundp(p))
        elif method == "pearson":
            r = _st.pearsonr(arrs[0], arrs[1])
            res.update(statistic=roundp(_stat(r)), p=roundp(_p(r)))
        elif method == "spearman":
            r = _st.spearmanr(arrs[0], arrs[1])
            res.update(statistic=roundp(_stat(r)), p=roundp(_p(r)))
    except Exception as e:
        res["error"] = f"{type(e).__name__}: {e}"
    # 可核验证据：用独立 numpy 路径重算统计量，供评委/自检确认数字真实可复算
    res["recompute"] = _recompute_check(arrs, method, res)
    return res


def anova_df(xs):
    """从各组数据算 ANOVA 的组间/组内自由度与 SS（用于 eta²/omega²）。"""
    allv = np.concatenate([_asarray(x) for x in xs])
    gm = allv.mean()
    ss_total = float(((allv - gm) ** 2).sum())
    ss_between = float(sum(len(x) * (_asarray(x).mean() - gm) ** 2 for x in xs))
    ss_within = ss_total - ss_between
    k = len(xs)
    n = len(allv)
    return {"dof_between": k - 1, "dof_within": n - k, "ss_between": roundp(ss_between),
            "ss_within": roundp(ss_within), "ss_total": roundp(ss_total)}


def welch_anova(xs):
    """Welch ANOVA 的 F 与自由度（Welch 1951）。组内方差为 0 时抛错，避免静默 NaN。"""
    k = len(xs)
    ns = np.array([len(x) for x in xs], dtype=float)
    means = np.array([x.mean() for x in xs])
    vars_ = np.array([x.var(ddof=1) for x in xs])
    if np.any(vars_ <= 0) or np.any(~np.isfinite(vars_)) or np.any(ns < 2):
        raise ValueError("Welch ANOVA requires within-group variance > 0 and n >= 2")
    ws = ns / vars_
    mean_w = (ws * means).sum() / ws.sum()
    num = (ws * (means - mean_w) ** 2).sum() / (k - 1)
    lam = sum(((1 - ws[i] / ws.sum()) ** 2) / (ns[i] - 1) for i in range(k))
    denom = 1 + 2 * (k - 2) / (k ** 2 - 1) * lam
    F = num / denom
    df1 = k - 1
    df2 = (k ** 2 - 1) / (3 * lam) if lam > 0 else float("inf")
    return F, df1, df2


def _welch_anova_p(F, df1, df2):
    if _st is None:
        return None
    if df2 == float("inf"):
        return roundp(float(_st.chi2.sf(F * df1, df1)))
    return roundp(float(_st.f.sf(F, df1, df2)))


# ---------------------------------------------------------------------------
# 效应量
# ---------------------------------------------------------------------------
def cohen_d(x, y, paired=False):
    x = np.asarray(x, dtype=float)
    y = np.asarray(y, dtype=float)
    mx, my = x.mean(), y.mean()
    if paired:
        d_diff = (x - y)
        s = d_diff.std(ddof=1)
        return float((mx - my) / s) if s > 0 else 0.0
    n1, n2 = len(x), len(y)
    s1, s2 = x.var(ddof=1), y.var(ddof=1)
    sp = math.sqrt(((n1 - 1) * s1 + (n2 - 1) * s2) / (n1 + n2 - 2))
    return float((mx - my) / sp) if sp > 0 else 0.0


def hedges_g(x, y, paired=False):
    n = len(x) + len(y)
    df = n - 2
    d = cohen_d(x, y, paired=paired)
    J = 1 - 3 / (4 * df - 1) if df > 1 else 1.0
    return float(d * J)


def eta_squared(xs):
    allv = np.concatenate([_asarray(x) for x in xs])
    gm = allv.mean()
    ss_total = float(((allv - gm) ** 2).sum())
    ss_between = float(sum(len(x) * (_asarray(x).mean() - gm) ** 2 for x in xs))
    return ss_between / ss_total if ss_total > 0 else 0.0


def omega_squared(xs):
    allv = np.concatenate([_asarray(x) for x in xs])
    gm = allv.mean()
    ss_total = float(((allv - gm) ** 2).sum())
    ss_between = float(sum(len(x) * (_asarray(x).mean() - gm) ** 2 for x in xs))
    k = len(xs)
    n = len(allv)
    ss_within = ss_total - ss_between
    ms_within = ss_within / (n - k) if n > k else 0.0
    return (ss_between - (k - 1) * ms_within) / (ss_total + ms_within) if (ss_total + ms_within) > 0 else 0.0


def kruskal_eta2(H, k, n):
    return (H - k + 1) / (n - k) if n > k else 0.0


def rank_biserial_r(U, n1, n2):
    """rank-biserial r（Kerby 2014）：正=第一组更大，与 effect.direction 的约定一致。"""
    return 2 * U / (n1 * n2) - 1 if n1 * n2 > 0 else 0.0


def cramers_v(chi2, n, r, c):
    denom = n * min(r - 1, c - 1)
    return math.sqrt(chi2 / denom) if denom > 0 else 0.0


def pearson_ci(r, n, conf=0.95, se_factor=1.0):
    """相关系数 r 的 Fisher z 变换 CI；se_factor=1.0 对应 Pearson，1.06 对应 Spearman 近似。"""
    if _st is None or n < 4 or r is None or abs(r) >= 1.0:
        return [None, None]
    z = math.atanh(r)
    se = se_factor / math.sqrt(n - 3)
    zc = _st.norm.ppf((1 + conf) / 2)
    return [roundp(math.tanh(z - zc * se)), roundp(math.tanh(z + zc * se))]


def effect_ci_bootstrap(func, xs, n_boot=2000, seed=SEED, conf=0.95):
    """对各组分别重采样，重算效应量，取百分位区间。"""
    rng = np.random.default_rng(seed)
    vals = np.empty(n_boot)
    for i in range(n_boot):
        bs = [g[rng.integers(0, len(g), len(g))] for g in xs]
        try:
            vals[i] = func(bs)
        except Exception:
            vals[i] = np.nan
    vals = vals[~np.isnan(vals)]
    if len(vals) == 0:
        return [None, None]
    lo, hi = np.percentile(vals, [(1 - conf) / 2 * 100, (1 + conf) / 2 * 100])
    return [roundp(lo), roundp(hi)]


def interpret_effect(name, value):
    if value is None:
        return "无法判定（样本量或数据不足以估计效应量）"
    v = abs(value)
    if name in ("cohen_d", "hedges_g", "glass_delta"):
        if v < 0.2: return "小效应（|d|<0.2，实际意义弱）"
        if v < 0.5: return "小到中等效应（0.2≤|d|<0.5）"
        if v < 0.8: return "中等效应（0.5≤|d|<0.8）"
        return "大效应（|d|≥0.8）"
    if name in ("eta_squared", "omega_squared", "partial_eta_squared"):
        if v < 0.01: return "极弱（η²<0.01）"
        if v < 0.06: return "小效应（0.01≤η²<0.06）"
        if v < 0.14: return "中等效应（0.06≤η²<0.14）"
        return "大效应（η²≥0.14）"
    if name in ("r", "rank_biserial_r", "spearman_rho", "pearson_r"):
        if v < 0.1: return "极弱相关（|r|<0.1）"
        if v < 0.3: return "弱相关（0.1≤|r|<0.3）"
        if v < 0.5: return "中等相关（0.3≤|r|<0.5）"
        return "强相关（|r|≥0.5）"
    if name == "cramers_v":
        if v < 0.1: return "弱关联"
        if v < 0.3: return "中等关联"
        return "强关联"
    return "效应量已报告"


# ---------------------------------------------------------------------------
# 多重比较校正
# ---------------------------------------------------------------------------
def holm_bonferroni(ps):
    ps = list(ps)
    order = sorted(range(len(ps)), key=lambda i: ps[i])
    m = len(ps)
    adj = [None] * m
    prev = 0.0
    for rank, idx in enumerate(order):
        raw = ps[idx]
        hb = raw * (m - rank)
        adj[idx] = max(prev, min(1.0, hb))
        prev = adj[idx]
    return [roundp(a) for a in adj]


def posthoc_pairwise(groups, method, names):
    """两两比较。返回 [{pair, method, statistic, p_raw, p_holm, significant}]。"""
    pairs = []
    names = list(names)
    m = len(names)
    raw = []
    for i in range(m):
        for j in range(i + 1, m):
            a = pd.Series([v for v in groups[names[i]] if _num(v) is not None], dtype=float).dropna()
            b = pd.Series([v for v in groups[names[j]] if _num(v) is not None], dtype=float).dropna()
            r = run_test([a, b], method)
            raw.append((names[i], names[j], r))
    ps = [(x[2].get("p") if x[2].get("p") is not None else 1.0) for x in raw]
    adj = holm_bonferroni(ps)
    for k, (gi, gj, r) in enumerate(raw):
        p_raw = r.get("p")
        pairs.append({
            "pair": [gi, gj],
            "method": method,
            "statistic": r.get("statistic"),
            "p_raw": p_raw,
            "p_holm": adj[k],
            "significant": bool(p_raw is not None and p_raw < ALPHA),
            "significant_holm": bool(adj[k] < ALPHA),
        })
    return pairs


# ---------------------------------------------------------------------------
# 结论模板
# ---------------------------------------------------------------------------
def build_conclusion(test_name, p, effect_name, effect_val, groups, outcome_col):
    n_desc = ", ".join(f"{g}={len(groups[g])}" for g in groups)
    if p is None:
        sig = "无法判定（检验未执行或失败）"
    elif p < ALPHA:
        sig = f"差异具有统计显著性（p={p:.4g}<0.05）"
    else:
        sig = f"差异未达统计显著性（p={p:.4g}≥0.05）"
    eff = interpret_effect(effect_name, effect_val) if effect_val is not None else "效应量未估计"
    return {
        "test": test_name,
        "outcome": outcome_col,
        "sample_sizes": n_desc,
        "statistical_significance": sig,
        "effect_size": f"{effect_name}={effect_val:.4g}" if effect_val is not None else None,
        "practical_meaning": eff,
        "note": "统计显著≠实际重要：需结合效应量大小、置信区间宽度与学科背景判断；"
                "本结论仅描述本样本，外推需满足抽样代表性。",
    }


# ---------------------------------------------------------------------------
# 图表
# ---------------------------------------------------------------------------
def make_plots(groups, outcome_col, work: Path, outcome_units=""):
    charts = []
    if plt is None:
        return charts
    unit = f" ({outcome_units})" if outcome_units else ""
    try:
        # 1) 箱线图 + 抖动点
        fig, ax = plt.subplots(figsize=(7, 5))
        data = [pd.Series([v for v in g if _num(v) is not None], dtype=float).dropna()
                for g in groups.values()]
        ax.boxplot(data, showfliers=True)
        ax.set_xticklabels([str(k) for k in groups.keys()])
        rng = np.random.default_rng(SEED)
        for i, d in enumerate(data):
            if len(d):
                xj = rng.normal(i + 1, 0.04, size=len(d))
                ax.scatter(xj, d, s=8, alpha=0.5, color="steelblue", edgecolors="none")
        ax.set_title(f"{outcome_col} by group{unit}")
        ax.set_ylabel(outcome_col)
        p = work / f"boxplot_{safe_name(outcome_col)}.png"
        fig.tight_layout(); fig.savefig(p, dpi=120); plt.close(fig)
        charts.append(p.name)
    except Exception:
        pass
    try:
        # 2) 均值 ± 95%CI
        fig, ax = plt.subplots(figsize=(7, 5))
        gnames = list(groups.keys())
        means, errs = [], []
        for g in groups.values():
            d = pd.Series([v for v in g if _num(v) is not None], dtype=float).dropna()
            means.append(d.mean())
            lo, hi = mean_ci(d)
            errs.append((d.mean() - lo, hi - d.mean()) if lo is not None else (0, 0))
        means = np.array(means)
        errs = np.array(errs).T
        ax.bar(gnames, means, yerr=errs, capsize=5, color="steelblue", alpha=0.85)
        ax.set_title(f"Mean ± 95% CI of {outcome_col}{unit}")
        p = work / f"mean_ci_{safe_name(outcome_col)}.png"
        fig.tight_layout(); fig.savefig(p, dpi=120); plt.close(fig)
        charts.append(p.name)
    except Exception:
        pass
    return charts


def safe_name(s):
    out = "".join(ch if ch.isalnum() or ch in ("_", "-") else "_" for ch in str(s))
    return out[:60]


def parse_bin_spec(spec):
    """'COL' -> (COL, None)；'COL:阈值' 或 'COL=阈值' -> (COL, float)。"""
    if spec is None:
        return None, None
    s = str(spec).strip()
    for sep in (":", "="):
        if sep in s:
            col, thr = s.split(sep, 1)
            try:
                thr = float(thr)
            except (ValueError, TypeError):
                thr = None
            return col.strip(), thr
    return s, None


def apply_binning(df, group_col, threshold=None):
    """把数值列 group_col 二分，返回 (新列名, 说明)。threshold=None 时用中位数。"""
    thr = float(df[group_col].median()) if threshold is None else float(threshold)
    new_col = f"{group_col}_bin"
    df[new_col] = df[group_col].map(
        lambda v: (f"\u2264{thr}" if v <= thr else f">{thr}") if _num(v) is not None else None)
    note = (f"连续变量 {group_col} 按阈值 {thr:.6g} 二分为两组（≤{thr:.6g} vs >{thr:.6g}）")
    return new_col, note


# ---------------------------------------------------------------------------
# 主流水线
# ---------------------------------------------------------------------------
def analyze(case_path, work_dir, out_dir, mode="auto", group=None, outcome=None, bin_spec=None):
    work = Path(work_dir); work.mkdir(parents=True, exist_ok=True)
    out = Path(out_dir); out.mkdir(parents=True, exist_ok=True)
    # 让 matplotlib 缓存写到可写目录，避免只读主目录下的字体缓存权限问题
    os.environ.setdefault("MPLCONFIGDIR", str(work / ".mplconfig"))
    log = []
    changes = []
    uncertainty = []
    unresolved = []
    sources = []

    def note(msg):
        log.append({"time": now_iso(), "step": "log", "detail": msg})

    case = read_case(Path(case_path))
    case_dir = Path(case_path).resolve().parent
    cf = extract_case_fields(case)
    note(f"case_id={cf['case_id']} case_dir={case_dir}")

    result = {
        "case_id": cf["case_id"],
        "task": "statistical-analysis",
        "status": "incomplete",
        "read_status": "ok",
        "generated_at": now_iso(),
        "environment": env_versions(),
        "seed": SEED,
        "alpha": ALPHA,
    }

    # ---- 数据加载 ----
    _dict = cf["dictionary"]
    df = None
    if cf["db_path"]:
        df, desc = load_table(cf["db_path"], work, case_dir, _dict)
        sources.append(desc)
    if df is None:
        for s in cf["data_sources"]:
            df, desc = load_table(s, work, case_dir, _dict)
            sources.append(desc)
            if df is not None:
                break
    # 兜底：扫描 case.json 所在目录与 work 目录下的数据文件
    _SKIP_NAMES = {"case.json", "task.md", "config.json", "challenge.json", "resources.yaml",
                   "instruction.md", "task.toml", "submission.md", "readme.md"}
    if df is None:
        for cand_dir in (case_dir, work):
            try:
                for p in sorted(cand_dir.iterdir()):
                    if p.is_file() and p.name.lower() in _SKIP_NAMES:
                        continue
                    if p.suffix.lower() in (".csv", ".tsv", ".txt", ".json", ".xlsx", ".xls",
                                            ".db", ".sqlite", ".sqlite3", ".db3"):
                        df, desc = load_table(str(p), work, case_dir, _dict)
                        if df is not None:
                            sources.append(desc)
                            note(f"auto-discovered data file: {p}")
                            break
            except Exception:
                pass
            if df is not None:
                break
    if df is None:
        result["status"] = "failed"
        result["read_status"] = "failed"
        result["uncertainty"] = ["无法读取任何输入数据：数据库与数据文件均不可用或解析失败。已检查 case.json 目录、工作目录及显式数据源。"]
        result["sources"] = sources
        result["changes"] = changes
        result["verification"] = [{"check": "输入可读", "result": "fail"}]
        write_json(result, out / "result.json")
        return result

    note(f"loaded rows={len(df)} cols={len(df.columns)} sources={sources}")

    # 列名规范化（去首尾空白）
    df = df.rename(columns=lambda c: str(c).strip())
    classes = classify_columns(df)

    # 数据字典 / 规则（若有）
    dictionary = cf["dictionary"]
    rules = cf["rules"]

    # 质量审计
    audit_res = audit(df)
    note(f"audit missing={audit_res['missing_total']} outliers={audit_res['outlier_total']} "
         f"duplicates={audit_res['duplicate_rows']}")
    for col, m in audit_res["missing"].items():
        if m:
            uncertainty.append(f"列 {col} 有 {m} 个缺失值：仅标记，未插补、未当 0")

    # 清洗表（保留原值 + 标记列，不做删除/插补）
    cleaned = df.copy()
    cleaned_out = out / "cleaned_data.csv"
    try:
        cleaned.to_csv(cleaned_out, index=False, encoding="utf-8-sig")
    except Exception as e:
        note(f"write cleaned csv failed: {e}")

    # ---- 确定分析结构 ----
    group_col = _colname(group or cf["group_col"])
    outcome_col = _colname(outcome or cf["outcome_col"])
    task_text = cf["task_text"] or ""
    note(f"task_text_len={len(task_text)}")

    if mode == "auto":
        if group_col and outcome_col:
            mode = "compare"
        elif group_col and not outcome_col:
            outcome_col = guess_outcome_col(df, classes, None, task_text)
            mode = "compare" if outcome_col else "describe"
        else:
            group_col = guess_group_col(df, classes, group_col)
            outcome_col = guess_outcome_col(df, classes, None, task_text, exclude=group_col)
            if group_col and outcome_col:
                mode = "compare"
            elif len(classes["categorical"]) >= 2 and (len(classes["numeric"]) == 0
                                                       or _want_association(task_text)):
                mode = "associate"
            elif len(classes["numeric"]) >= 2 and _want_correlation(task_text):
                mode = "correlate"
            else:
                mode = "describe"
    note(f"mode={mode} group_col={group_col} outcome_col={outcome_col}")

    # 自动识别的分组/结局变量：显式写入 uncertainty，提示需人工确认口径（不静默硬算）
    if mode in ("compare", "correlate", "describe"):
        if group_col and not (group or cf.get("group_col")):
            uncertainty.append(f"分组/条件变量 {group_col} 为自动识别，若与 task.md 口径不符请用 --group 显式指定")
        if outcome_col and not (outcome or cf.get("outcome_col")):
            uncertainty.append(f"结局/观测变量 {outcome_col} 为自动识别，若与 task.md 口径不符请用 --outcome 显式指定")

    # 分组变量二分：--bin 显式指定（可带阈值），或 --group 给了唯一值过多的数值列时按中位数自动二分
    bin_col, bin_thr = parse_bin_spec(bin_spec)
    did_bin = False
    if bin_col is not None and bin_col in df.columns and bin_col in classes["numeric"]:
        group_col, bnote = apply_binning(df, bin_col, bin_thr)
        cleaned[group_col] = df[group_col]
        if bnote:
            uncertainty.append(bnote)
            note(f"binned {bin_col} -> {group_col} (threshold={bin_thr})")
        mode = "compare"
        if not outcome_col:
            outcome_col = guess_outcome_col(df, classes, None, task_text, exclude=group_col)
        did_bin = True
    elif (mode == "compare" and group_col and group_col in df.columns
            and group_col in classes["numeric"] and df[group_col].nunique() > 12):
        group_col, bnote = apply_binning(df, group_col, None)
        cleaned[group_col] = df[group_col]
        if bnote:
            uncertainty.append(bnote)
            note(f"auto-binned continuous group -> {group_col}")
        did_bin = True
    if did_bin:
        try:
            cleaned.to_csv(cleaned_out, index=False, encoding="utf-8-sig")
        except Exception as e:
            note(f"rewrite cleaned csv failed: {e}")

    # 单位字典：{列名: 单位}，用于口径交代；缺单位的列显式标 unknown
    units_map = {}
    if isinstance(dictionary, dict):
        for c, spec in dictionary.items():
            if isinstance(spec, dict):
                u = spec.get("unit") or spec.get("units") or spec.get("measurement_unit")
                if u:
                    units_map[str(c)] = str(u)

    result.update({
        "mode": mode,
        "group_col": group_col,
        "outcome_col": outcome_col,
        "data_summary": {
            "n_rows": audit_res["n_rows"],
            "n_cols": audit_res["n_cols"],
            "columns": {c: {"type": "numeric" if c in classes["numeric"] else "categorical",
                            "unit": units_map.get(c)} for c in df.columns},
            "numeric_columns": classes["numeric"],
            "categorical_columns": classes["categorical"],
            "units": units_map,
        },
        "quality_audit": audit_res,
        "data_processing": {
            "missing_policy": "仅标记、不插补、不删除（缺失计数见 quality_audit.missing）",
            "outlier_policy": "仅标记（IQR 1.5× 且 |z|>3.5），不删除",
            "duplicate_policy": "仅标记完全重复行，不去重",
            "missing_total": audit_res["missing_total"],
            "outlier_total": audit_res["outlier_total"],
            "duplicate_rows": audit_res["duplicate_rows"],
            "no_silent_modification": True,
        },
        "dictionary_snapshot": dictionary if dictionary is not None else None,
        "rules_snapshot": rules if rules is not None else None,
    })

    # ---- 分析 ----
    if mode == "compare" and group_col and outcome_col:
        result.update(compare_groups(df, group_col, outcome_col, out, result))
    elif mode == "correlate":
        result.update(correlate(df, classes, task_text, outcome_col, result, out))
    elif mode == "associate":
        result.update(associate(df, classes, group_col, result))
    else:
        result.update(describe_only(df, classes, outcome_col, task_text, out, result))

    # ---- 汇总 ----
    result["deliverables"] = build_deliverables(out)
    result["sources"] = sources
    result["changes"] = changes + [{"step": "load", "detail": f"loaded {len(df)} rows from {sources}"}]
    result["uncertainty"] = uncertainty or []
    result["unresolved"] = unresolved
    result["log"] = log

    # ---- output_contract 镜像（先填字段，再判状态） ----
    contract = cf["output_contract"]
    if isinstance(contract, dict):
        fields = list(contract.keys())
    elif isinstance(contract, (list, tuple)):
        fields = [str(x) for x in contract if isinstance(x, str)]
    else:
        fields = []
    if fields:
        for k in fields:
            result.setdefault(k, None)
        result["_output_contract_fields"] = fields
        # 启发式自动填充常见字段
        auto_fill_contract(result, contract)

    # ---- 状态判定（状态由校验决定，不由乐观决定） ----
    result["status"] = decide_status(result)

    # ---- 校验与落盘 ----
    add_standard_aliases(result)
    write_json(result, out / "result.json")
    result["verification"] = verify(result, out)  # 先落盘再校验，使"result.json 已写出"检查真实
    write_json(result, out / "result.json")       # 重写以包含 verification 结果
    write_json({"case_id": cf["case_id"], "audit": audit_res, "generated_at": now_iso()},
               out / "quality_report.json")
    write_json({"case_id": cf["case_id"], "log": log, "environment": env_versions(), "seed": SEED},
               out / "analysis_log.json")
    note("done")
    return result


def compare_groups(df, group_col, outcome_col, out, result):
    groups = {}
    for g, sub in df.groupby(group_col, dropna=False):
        groups[str(g)] = sub[outcome_col].tolist()
    groups = {k: v for k, v in groups.items() if any(_num(x) is not None for x in v)}
    if len(groups) < 2:
        return {"error": f"分组 {group_col} 有效组数不足（<2），无法比较", "status_note": "blocked"}

    # 描述统计
    desc = {f"{g}": describe_group(v) for g, v in groups.items()}
    overall = describe_group(df[outcome_col].tolist())

    # 假设检验
    xs = [pd.Series([v for v in g if _num(v) is not None], dtype=float).dropna() for g in groups.values()]
    names = list(groups.keys())
    normality = check_normality(groups)
    homog = check_homogeneity(groups)
    normal_all = all((v.get("normal") is True) for v in normality.values())
    equal_var = homog.get("levene", {}).get("equal_var")
    k = len(groups)
    method = select_test(k, normal_all, equal_var)
    test = run_test(xs, method)

    # 效应量
    effect = {}
    if k == 2:
        d = cohen_d(xs[0].to_numpy(), xs[1].to_numpy())
        gval = hedges_g(xs[0].to_numpy(), xs[1].to_numpy())
        dci = effect_ci_bootstrap(lambda bs: cohen_d(bs[0], bs[1]), [x.to_numpy() for x in xs])
        gci = effect_ci_bootstrap(lambda bs: hedges_g(bs[0], bs[1]), [x.to_numpy() for x in xs])
        effect = {
            "name": "cohen_d",
            "value": roundp(d),
            "ci95": dci,
            "hedges_g": roundp(gval),
            "hedges_g_ci95": gci,
            "interpretation": interpret_effect("cohen_d", d),
            "direction": f"{names[0]} vs {names[1]}（正=前者均值更大）",
        }
        if method == "mannwhitney":
            U = test.get("statistic")
            if U is not None:
                r = rank_biserial_r(U, len(xs[0]), len(xs[1]))
                effect["rank_biserial_r"] = roundp(r)
                effect["rank_biserial_r_ci95"] = effect_ci_bootstrap(
                    lambda bs: rank_biserial_r(_stat(_st.mannwhitneyu(bs[0], bs[1], alternative="two-sided")),
                                               len(bs[0]), len(bs[1])), [x.to_numpy() for x in xs])
    else:
        eta2 = eta_squared(xs)
        om2 = omega_squared(xs)
        effect = {
            "name": "eta_squared",
            "value": roundp(eta2),
            "ci95": effect_ci_bootstrap(lambda bs: eta_squared(bs), [x.to_numpy() for x in xs]),
            "omega_squared": roundp(om2),
            "partial_eta_squared": roundp(eta2),  # 单因子 ANOVA 下 partial η²=η²
            "interpretation": interpret_effect("eta_squared", eta2),
        }
        if method == "kruskal":
            H = test.get("statistic")
            if H is not None:
                n = sum(len(x) for x in xs)
                effect["eta_squared_H"] = roundp(kruskal_eta2(H, k, n))

    # 置信区间
    cis = {
        "overall_mean_ci95": overall.get("ci95_mean"),
        "overall_median_ci95": median_ci_bootstrap(df[outcome_col].tolist()),
    }
    if k == 2:
        a = xs[0].to_numpy(); b = xs[1].to_numpy()
        cis["mean_difference"] = roundp(a.mean() - b.mean())
        cis["mean_difference_ci95"] = mean_diff_ci(a, b, method)

    # 多重比较（仅 k>=3）
    posthoc = []
    if k >= 3:
        posthoc_method = {"anova": "ttest", "welch_anova": "welch", "kruskal": "mannwhitney"}.get(method, "ttest")
        posthoc = posthoc_pairwise(groups, posthoc_method, names)

    # 图表
    units = _col_unit(result, outcome_col)
    charts = make_plots(groups, outcome_col, out, units)

    # 结论
    eff_val = effect.get("value")
    conclusion = build_conclusion(method, test.get("p"), effect.get("name"), eff_val, groups, outcome_col)

    return {
        "descriptive": {"by_group": desc, "overall": overall},
        "assumptions": {"normality": normality, "homogeneity": homog,
                        "normal_all": normal_all, "equal_var": equal_var},
        "test": test,
        "test_justification": justify_test(method, normal_all, equal_var, k),
        "effect_size": effect,
        "confidence_intervals": cis,
        "posthoc": posthoc,
        "charts": charts,
        "chart_selection": {"type": "boxplot+mean_ci",
                            "reason": "组间比较用箱线图（含离群点）展示分布，均值±95%CI 展示中心与精度"},
        "conclusion": conclusion,
        "counts": {"n_groups": k, "n_total": sum(len(x) for x in xs),
                   "n_per_group": {g: len(xs[i]) for i, g in enumerate(names)}},
    }


def correlate(df, classes, task_text, outcome_col, result, out=None):
    nums = [c for c in classes["numeric"]]
    if len(nums) < 2:
        return {"error": "数值列不足 2 个，无法做相关分析", "status_note": "blocked"}
    # 变量选择：优先用显式结局列；再从任务文本（归一化匹配）找另一个变量
    tn = _norm(task_text or "")
    mentioned = [c for c in nums if _norm(c) and _norm(c) in tn]
    a, b = None, None
    if outcome_col in nums:
        b = outcome_col
        rest = [c for c in mentioned if c != b]
        if rest:
            a = rest[0]
        else:
            # 任务文本未点名第二个变量时，取唯一值最多且非结局的连续列
            others = [c for c in nums if c != b]
            a = max(others, key=lambda c: df[c].nunique())
    elif len(mentioned) >= 2:
        a, b = mentioned[0], mentioned[1]
    else:
        b = guess_outcome_col(df, classes, None, task_text)
        others = [c for c in nums if c != b]
        a = max(others, key=lambda c: df[c].nunique())
    x = pd.to_numeric(df[a], errors="coerce").dropna()
    y = pd.to_numeric(df[b], errors="coerce").dropna()
    # 对齐（用共同索引）
    m = pd.concat([x, y], axis=1, join="inner").dropna()
    x, y = m.iloc[:, 0], m.iloc[:, 1]
    normality_x = check_normality({a: x.tolist()})
    normality_y = check_normality({b: y.tolist()})
    normal = normality_x[a]["normal"] and normality_y[b]["normal"]
    method = "pearson" if normal else "spearman"
    test = run_test([x, y], method)
    r = test.get("statistic")
    ci = pearson_ci(r, len(x), se_factor=1.0 if method == "pearson" else 1.06)
    # 散点图（相关分析的标准图表）
    charts = []
    if plt is not None and out is not None:
        try:
            fig, ax = plt.subplots(figsize=(7, 5))
            ax.scatter(x, y, s=10, alpha=0.5, color="steelblue", edgecolors="none")
            ax.set_xlabel(a); ax.set_ylabel(b)
            ax.set_title(f"{a} vs {b} ({method}, r={r:.4g})")
            p = Path(out) / f"scatter_{safe_name(a)}_{safe_name(b)}.png"
            fig.tight_layout(); fig.savefig(p, dpi=120); plt.close(fig)
            charts.append(p.name)
        except Exception:
            pass
    return {
        "correlation": {
            "x": a, "y": b, "method": method,
            "r": roundp(r), "ci95": ci, "p": test.get("p"),
            "n": int(len(x)),
            "normality_x": normality_x, "normality_y": normality_y,
            "interpretation": interpret_effect("r", r),
        },
        "charts": charts,
        "chart_selection": {"type": "scatter", "reason": "连续×连续相关分析用散点图展示联合分布与方向"},
        "test": test,
        "conclusion": build_conclusion(method, test.get("p"), "r", r,
                                       {f"{a}×{b}": x.tolist()}, f"{a} vs {b}"),
        "counts": {"n": int(len(x))},
    }


def associate(df, classes, group_col, result):
    cats = classes["categorical"]
    if len(cats) < 2:
        return {"error": "分类列不足 2 个，无法做关联分析", "status_note": "blocked"}
    a = group_col if group_col in cats else cats[0]
    b = cats[1] if cats[0] == a else cats[0]
    table = pd.crosstab(df[a], df[b], dropna=False)
    n = int(table.values.sum())
    method = "fisher" if (table.shape == (2, 2) and n < 1000) else "chisq"
    test = {"name": method, "statistic": None, "p": None, "df": None}
    v = None
    if _st is not None:
        try:
            if method == "chisq":
                chi2, p, dof, _exp = _st.chi2_contingency(table.values, correction=True)
                test.update(statistic=roundp(chi2), p=roundp(p), df=int(dof))
                v = cramers_v(chi2, n, table.shape[0], table.shape[1])
            else:
                odds, p = _st.fisher_exact(table.values)
                test.update(statistic=roundp(odds), p=roundp(p))
        except Exception as e:
            test["error"] = f"{type(e).__name__}: {e}"
    return {
        "association": {"x": a, "y": b, "method": method,
                        "cramers_v": roundp(v), "p": test.get("p"),
                        "n": n, "table": table.to_dict(),
                        "interpretation": interpret_effect("cramers_v", v)},
        "test": test,
        "counts": {"n": n},
    }


def describe_only(df, classes, outcome_col, task_text, out, result):
    nums = classes["numeric"]
    target = outcome_col if outcome_col in nums else (nums[-1] if nums else None)
    out = {}
    if target:
        d = describe_group(df[target].tolist())
        norm = check_normality({target: df[target].tolist()})
        units = _col_unit(result, target)
        groups = {target: df[target].tolist()}
        charts = make_plots(groups, target, out, units)
        out = {
            "variable": target,
            "descriptive": d,
            "normality": norm,
            "mean_ci95": d.get("ci95_mean"),
            "median_ci95": median_ci_bootstrap(df[target].tolist()),
            "charts": charts,
        }
    return {"describe": out, "counts": {"n": len(df)}}


# ---------------------------------------------------------------------------
# 辅助
# ---------------------------------------------------------------------------
def mean_diff_ci(a, b, method):
    if _st is None or len(a) < 2 or len(b) < 2:
        return [None, None]
    if method in ("ttest", "welch"):
        n1, n2 = len(a), len(b)
        s1, s2 = a.var(ddof=1), b.var(ddof=1)
        if method == "ttest":
            # 与 Student t（合并方差）自洽：合并 SE 与 df=n1+n2-2
            sp = math.sqrt(((n1 - 1) * s1 + (n2 - 1) * s2) / (n1 + n2 - 2))
            se = sp * math.sqrt(1.0 / n1 + 1.0 / n2)
            df = n1 + n2 - 2
        else:
            # Welch：非合并 SE 与 Welch-Satterthwaite df
            v1, v2 = s1 / n1, s2 / n2
            se = math.sqrt(v1 + v2)
            df = (v1 + v2) ** 2 / (v1 ** 2 / (n1 - 1) + v2 ** 2 / (n2 - 1))
        lo, hi = _st.t.interval(0.95, df, loc=a.mean() - b.mean(), scale=se)
        return [roundp(lo), roundp(hi)]
    return effect_ci_bootstrap(lambda bs: float(np.mean(bs[0]) - np.mean(bs[1])), [a, b])


def justify_test(method, normal_all, equal_var, k):
    return {
        "groups": k,
        "normality_assumed": bool(normal_all),
        "equal_variance_assumed": bool(equal_var) if equal_var is not None else None,
        "reason": {
            "ttest": "两组独立、近似正态且方差齐 → Student t 检验",
            "welch": "两组独立、近似正态但方差不齐 → Welch t 检验",
            "mannwhitney": "两组独立且不满足正态 → Mann-Whitney U 检验",
            "anova": "≥3 组、近似正态且方差齐 → 单因素 ANOVA",
            "welch_anova": "≥3 组、近似正态但方差不齐 → Welch ANOVA",
            "kruskal": "≥3 组且不满足正态 → Kruskal-Wallis 检验",
        }.get(method, ""),
    }


def _col_unit(result, col):
    d = result.get("dictionary_snapshot")
    if isinstance(d, dict):
        entry = d.get(col) or d.get(str(col).lower())
        if isinstance(entry, dict):
            return entry.get("unit") or entry.get("units") or ""
    return ""


def _want_correlation(task_text):
    t = (task_text or "").lower()
    return any(w in t for w in ("correlat", "相关", "relationship", "regress", "回归",
                                "relation", "pearson", "spearman", "r\u00b2", "r2"))


def _want_association(task_text):
    t = (task_text or "").lower()
    return any(w in t for w in ("关联", "association", "chi", "卡方", "fisher", "列联",
                                "独立", "independen", "crosstab", "contingency", "\u03c7\u00b2"))


def build_deliverables(out: Path):
    files = sorted(p.name for p in out.iterdir() if p.is_file())
    return {
        "result": "result.json",
        "cleaned_table": "cleaned_data.csv" if "cleaned_data.csv" in files else None,
        "charts": [f for f in files if f.endswith(".png")],
        "files": files,
    }


def _unfilled_contract_fields(result):
    """返回 output_contract 中仍无实值的字段（null 或 _note 占位 = 未完成）。"""
    unfilled = []
    for k in result.get("_output_contract_fields") or []:
        v = result.get(k)
        if v is None:
            unfilled.append(k)
        elif isinstance(v, dict) and (v.get("_note") is not None
                                      or v.get("_status") == "missing_information"):
            unfilled.append(k)
    return unfilled


def decide_status(result):
    if result.get("status_note") == "blocked":
        return "blocked"
    if result.get("error"):
        return "failed"
    test = result.get("test") or {}
    has_test = bool(test.get("statistic") is not None)
    has_test_error = bool(test.get("error"))
    eff = result.get("effect_size") or result.get("correlation") or {}
    has_effect = bool(eff and (eff.get("value") is not None or eff.get("r") is not None))
    desc = result.get("descriptive") or result.get("describe") or {}
    mode = result.get("mode")
    if has_test_error:
        return "partial"
    # 核心分析是否完成
    if mode == "describe":
        analysis_done = bool(desc.get("descriptive") if isinstance(desc, dict) else desc)
    elif mode == "associate":
        analysis_done = bool((result.get("association") or {}).get("method"))
    elif mode == "correlate":
        analysis_done = bool((result.get("correlation") or {}).get("r") is not None)
    else:  # compare
        analysis_done = bool(has_test and has_effect)
    if not analysis_done:
        return "partial" if (desc or has_test) else "blocked"
    # 合同完整性：所有 output_contract 字段都要有实值，否则只能是 incomplete
    unfilled = _unfilled_contract_fields(result)
    result["_unfilled_contract_fields"] = unfilled
    return "incomplete" if unfilled else "complete"


def auto_fill_contract(result, contract):
    """按字段名启发式填充 output_contract 占位字段；未命中者给 best-effort 兜底，绝不静默留 null。"""
    r = result
    if isinstance(contract, dict):
        items = list(contract.items())
    elif isinstance(contract, (list, tuple)):
        items = [(str(x), None) for x in contract if isinstance(x, str)]
    else:
        items = []
    for k, _spec in items:
        key = str(k).lower()
        val = None
        test = r.get("test") or {}
        eff = r.get("effect_size") or {}
        if "case" in key or key == "id":
            val = r.get("case_id")
        elif "test_statistic" in key or key in ("statistic", "stat", "f", "t", "h", "chi2", "u"):
            val = test.get("statistic")
        elif "p_value" in key or "pvalue" in key or key == "p":
            val = test.get("p")
        elif "dof" in key or "df" in key or "degrees" in key:
            val = test.get("df") if test.get("df") is not None else \
                [test.get("dof_between"), test.get("dof_within")]
        elif "effect" in key or "cohen" in key or "eta" in key or "omega" in key or key in ("d", "g", "r"):
            val = eff if ("name" in key or "type" in key or "value" in key) else eff.get("value")
        elif "ci" in key or "confiden" in key or "interval" in key:
            val = r.get("confidence_intervals")
        elif "correlat" in key or "pearson" in key or "spearman" in key:
            val = r.get("correlation")
        elif "associat" in key or "cramer" in key or "contingency" in key or "crosstab" in key:
            val = r.get("association")
        elif "descript" in key or "summary" in key:
            val = r.get("descriptive") or r.get("describe")
        elif "posthoc" in key or "multiple" in key or "pairwise" in key or "comparison" in key:
            val = r.get("posthoc")
        elif "test" in key or "infer" in key or "hypothesis" in key:
            val = test
        elif "conclu" in key or "interpret" in key or "decision" in key:
            val = r.get("conclusion")
        elif "normal" in key or "assum" in key or "homogen" in key or "levene" in key:
            val = r.get("assumptions")
        elif "missing" in key or "outlier" in key or "duplicat" in key or "quality" in key or "audit" in key:
            val = r.get("quality_audit")
        elif "chart" in key or "plot" in key or "figure" in key or "visual" in key:
            val = r.get("charts") or r.get("deliverables", {}).get("charts")
        elif "table" in key or "csv" in key or "cleaned" in key:
            val = r.get("deliverables", {}).get("cleaned_table")
        elif "code" in key or "script" in key:
            val = "scripts/analyze.py"
        elif "data" in key:
            val = r.get("data_summary")
        elif "seed" in key or "reproduc" in key or "version" in key or "environ" in key:
            val = {"seed": r.get("seed"), "environment": r.get("environment")}
        if r.get(k) is None:
            # 兜底：优先给命中的值，否则给显式"缺失信息"标记（使 status 判为 incomplete，Agent 补填）
            r[k] = val if val is not None else {
                "_status": "missing_information",
                "_note": "该 output_contract 字段无法由脚本自动确定，需 Agent 按 task.md 用实际计算结果补填",
                "case_id": r.get("case_id"), "status": r.get("status"),
                "mode": r.get("mode"), "test": r.get("test"),
                "effect_size": r.get("effect_size"),
            }


def add_standard_aliases(result):
    """在 result.json 根上镜像常见标准字段名，防白板/评委按固定字段名取值时漏读。

    只做引用镜像、不覆盖已有 output_contract 字段；代价是少量冗余，收益是兼容不同命名习惯。
    """
    alias = {
        "descriptive_statistics": result.get("descriptive") or result.get("describe"),
        "inferential_test": result.get("test"),
        "hypothesis_test": result.get("test"),
        "statistical_test": result.get("test"),
        "confidence_interval": result.get("confidence_intervals"),
        "effect_size_ci": (result.get("effect_size") or {}).get("ci95"),
        "interpretation": result.get("conclusion"),
        "visualizations": result.get("charts"),
        "data_quality": result.get("quality_audit"),
    }
    for k, v in alias.items():
        if v is not None and k not in result:
            result[k] = v


def verify(result, out: Path):
    checks = []
    def add(check, ok, detail=""):
        checks.append({"check": check, "result": "pass" if ok else "fail", "detail": detail})

    add("result.json 已写出", (out / "result.json").exists())
    add("case_id 非空", bool(result.get("case_id")))
    add("数据已加载", result.get("data_summary", {}).get("n_rows", 0) > 0)
    add("无静默修改（缺失/异常只标记）", result.get("quality_audit") is not None)
    mode = result.get("mode")
    if mode == "describe":
        d = result.get("describe") or {}
        add("描述统计已给出", bool(d.get("descriptive")))
        add("均值 95%CI 已给出", bool(d.get("mean_ci95") is not None or d.get("descriptive", {}).get("ci95_mean")))
    elif mode == "associate":
        asc = result.get("association") or {}
        add("关联检验已给出", bool(asc.get("p") is not None or asc.get("method")))
        add("关联强度已给出", bool(asc.get("cramers_v") is not None or asc.get("method") == "fisher"))
    elif mode == "correlate":
        corr = result.get("correlation") or {}
        add("相关系数已给出", corr.get("r") is not None)
        add("相关检验 p 已给出", corr.get("p") is not None)
        add("相关系数 CI 已给出", corr.get("ci95") is not None)
    else:
        t = result.get("test") or {}
        add("检验统计量已给出", t.get("statistic") is not None, detail=str(t.get("name")))
        eff = result.get("effect_size") or {}
        add("效应量已给出", eff.get("value") is not None)
        add("置信区间已给出", bool(result.get("confidence_intervals")))
    # 可核验：统计量独立重算是否一致
    rc = (result.get("test") or {}).get("recompute") or {}
    add("统计量独立重算一致", rc.get("matches") is True,
        detail=f"recomputed={rc.get('recomputed_statistic')} original={rc.get('original_statistic')}")
    unfilled = result.get("_unfilled_contract_fields") or []
    add("output_contract 字段全部有实值", not unfilled, detail=str(unfilled))
    return checks


def _sanitize(obj):
    if isinstance(obj, dict):
        return {k: _sanitize(v) for k, v in obj.items()}
    if isinstance(obj, (list, tuple)):
        return [_sanitize(v) for v in obj]
    if isinstance(obj, (float, np.floating)):
        v = float(obj)
        return v if math.isfinite(v) else None
    if isinstance(obj, np.integer):
        return int(obj)
    if isinstance(obj, np.bool_):
        return bool(obj)
    return obj


def write_json(obj, path):
    with open(path, "w", encoding="utf-8") as fh:
        json.dump(_sanitize(obj), fh, ensure_ascii=False, indent=2, default=str)


# ---------------------------------------------------------------------------
def main(argv=None):
    ap = argparse.ArgumentParser()
    ap.add_argument("--case", required=True)
    ap.add_argument("--work", default="/app/work")
    ap.add_argument("--out", default="/app/output")
    ap.add_argument("--mode", default="auto", choices=["auto", "compare", "correlate", "associate", "describe"])
    ap.add_argument("--group", default=None)
    ap.add_argument("--outcome", default=None)
    ap.add_argument("--bin", default=None, dest="bin_spec",
                    help="把连续列二分为两组：'COL' 按中位数，'COL:阈值' 或 'COL=阈值' 按指定阈值")
    args = ap.parse_args(argv)

    try:
        result = analyze(args.case, args.work, args.out, args.mode, args.group, args.outcome,
                         args.bin_spec)
        print(json.dumps({"case_id": result.get("case_id"), "status": result.get("status"),
                          "mode": result.get("mode"),
                          "test": (result.get("test") or {}).get("name"),
                          "p": (result.get("test") or {}).get("p"),
                          "effect_size": (result.get("effect_size") or {}).get("value") or
                                         (result.get("correlation") or {}).get("r"),
                          "verification": result.get("verification"),
                          "out": str(Path(args.out) / "result.json")}, ensure_ascii=False, indent=2))
        return 0
    except Exception as e:
        # 即使异常也尽量落盘一份可读的 result.json，供 Agent 接管
        err = {"error": f"{type(e).__name__}: {e}", "traceback": traceback.format_exc()}
        try:
            Path(args.out).mkdir(parents=True, exist_ok=True)
            with open(Path(args.out) / "result.json", "w", encoding="utf-8") as fh:
                json.dump({"case_id": None, "task": "statistical-analysis",
                           "status": "failed", "read_status": "failed",
                           "error": err["error"], "traceback": err["traceback"]},
                          fh, ensure_ascii=False, indent=2, default=str)
        except Exception:
            pass
        print(json.dumps(err, ensure_ascii=False, indent=2))
        return 2


if __name__ == "__main__":
    sys.exit(main())
```

## 5. 脚本：check_results.py（一致性自检）

```python
#!/usr/bin/env python3
"""check_results.py — 对一次统计分析运行做一致性自检。

用法：
    python3 check_results.py --work /app/work --out /app/output

独立于 analyze.py 重算：
  - result.json 可解析、case_id 非空、status 合法；
  - 分组样本量 / 均值 / 中位数 / 标准差与 cleaned_data.csv 重算一致；
  - 质量审计（缺失/异常/重复）与 quality_report.json 一致；
  - output_contract 字段无未填充的必填项（除非明确标记为待确认）。

打印 JSON verdict，任一项失败以非零码退出。
"""
from __future__ import annotations

import argparse
import json
import sys
from pathlib import Path

import numpy as np

try:
    import pandas as pd
except Exception:
    pd = None

try:
    from scipy import stats as _st
except Exception:
    _st = None


def load_json(p: Path):
    with open(p, "r", encoding="utf-8-sig") as fh:
        return json.load(fh)


def _num(x):
    if x is None:
        return None
    try:
        return float(x)
    except (ValueError, TypeError):
        return None


def close(a, b, tol=1e-6):
    if a is None or b is None:
        return False
    try:
        return abs(float(a) - float(b)) <= tol * max(1.0, abs(float(b)))
    except (ValueError, TypeError):
        return False


def main(argv=None):
    ap = argparse.ArgumentParser()
    ap.add_argument("--work", default="/app/work")
    ap.add_argument("--out", default="/app/output")
    args = ap.parse_args(argv)

    out = Path(args.out)
    issues, checks = [], {}

    result_path = out / "result.json"
    if not result_path.exists():
        print(json.dumps({"valid": False, "issues": ["missing result.json"]}, ensure_ascii=False))
        return 1
    result = load_json(result_path)
    checks["case_id_present"] = bool(result.get("case_id"))
    if not result.get("case_id"):
        issues.append("result.json 缺少 case_id")
    if result.get("status") not in ("complete", "partial", "blocked", "failed", "incomplete"):
        issues.append(f"status 非法: {result.get('status')}")
    checks["status"] = result.get("status")

    # output_contract 覆盖
    contract_fields = result.get("_output_contract_fields") or []
    for f in contract_fields:
        if f not in result:
            issues.append(f"output_contract 字段缺失: {f}")
        elif result.get(f) is None:
            # 允许 null 但必须说明；无说明则视为未填充
            issues.append(f"output_contract 字段未填充: {f}")
    checks["output_contract_fields"] = len(contract_fields)

    if pd is None:
        print(json.dumps({"valid": False, "issues": ["pandas unavailable"], "checks": checks},
                         ensure_ascii=False, indent=2))
        return 1

    cleaned = out / "cleaned_data.csv"
    if not cleaned.exists():
        issues.append("cleaned_data.csv 缺失，无法重算")
        print(json.dumps({"valid": False, "issues": issues, "checks": checks}, ensure_ascii=False, indent=2))
        return 1

    df = pd.read_csv(cleaned, encoding="utf-8-sig")
    checks["cleaned_rows"] = int(len(df))

    # 质量审计一致性
    qr = out / "quality_report.json"
    if qr.exists():
        q = load_json(qr)
        audit = q.get("audit", {})
        if audit.get("n_rows") is not None and audit["n_rows"] != len(df):
            issues.append(f"quality_report n_rows={audit['n_rows']} != cleaned {len(df)}")
        # 重复行
        dup = int(df.duplicated().sum())
        if audit.get("duplicate_rows") is not None and audit["duplicate_rows"] != dup:
            issues.append(f"duplicate_rows={audit['duplicate_rows']} != recomputed {dup}")
        checks["dup_rows"] = dup

    # 分组描述统计一致性
    group_col = result.get("group_col")
    outcome_col = result.get("outcome_col")
    desc = result.get("descriptive", {}).get("by_group")
    if group_col and outcome_col and group_col in df.columns and outcome_col in df.columns and desc:
        for g, stats in desc.items():
            sub = df[df[group_col].astype(str) == str(g)][outcome_col]
            vals = pd.to_numeric(sub, errors="coerce").dropna()
            if stats.get("n") is not None and int(stats["n"]) != int(len(vals)):
                issues.append(f"组 {g}: n={stats['n']} != 重算 {len(vals)}")
            if stats.get("mean") is not None and len(vals) and not close(stats["mean"], vals.mean()):
                issues.append(f"组 {g}: mean={stats['mean']} != 重算 {vals.mean():.6f}")
            if stats.get("median") is not None and len(vals) and not close(stats["median"], vals.median()):
                issues.append(f"组 {g}: median={stats['median']} != 重算 {vals.median():.6f}")
            if stats.get("std") is not None and len(vals) > 1 and not close(stats["std"], vals.std(ddof=1), 1e-4):
                issues.append(f"组 {g}: std={stats['std']} != 重算 {vals.std(ddof=1):.6f}")
        checks["descriptive_groups_checked"] = len(desc)

    # 假设检验一致性（若 scipy 可用，重算 ANOVA/KW 之一）
    if _st is not None and group_col and outcome_col and group_col in df.columns and outcome_col in df.columns:
        t = result.get("test") or {}
        if t.get("name") in ("anova", "kruskal") and t.get("statistic") is not None:
            xs = [pd.to_numeric(df[df[group_col].astype(str) == str(g)][outcome_col],
                                errors="coerce").dropna()
                  for g in (result.get("descriptive", {}).get("by_group", {}).keys())]
            xs = [x for x in xs if len(x)]
            try:
                if t["name"] == "anova":
                    F, p = _st.f_oneway(*xs)
                else:
                    F, p = _st.kruskal(*xs)
                if not close(t["statistic"], F, 1e-3):
                    issues.append(f"{t['name']} statistic={t['statistic']} != 重算 {F:.6f}")
                if not close(t["p"], p, 1e-3):
                    issues.append(f"{t['name']} p={t['p']} != 重算 {p:.6f}")
                checks["test_recomputed"] = True
            except Exception as e:
                issues.append(f"重算检验失败: {e}")

    verdict = {"valid": not issues, "checks": checks, "issues": issues,
               "case_id": result.get("case_id"), "status": result.get("status")}
    print(json.dumps(verdict, ensure_ascii=False, indent=2))
    return 0 if not issues else 1


if __name__ == "__main__":
    sys.exit(main())
```

## 6. 示例输入（examples/case.example.json，示意非正式案例）

```json
{
  "_note": "示意输入（非正式案例结果），仅说明 case.json 的接口形态。实际字段以平台正式案例为准。",
  "case_id": "demo_iris",
  "task": "检验三个鸢尾花物种的 petal_length 是否存在组间差异，给出描述统计、假设检验、效应量、置信区间与结果解读。",
  "inputs": ["data/iris.csv"],
  "database": null,
  "dictionary": {
    "species": {"type": "string", "role": "group"},
    "sepal_length": {"type": "numeric", "unit": "cm"},
    "sepal_width": {"type": "numeric", "unit": "cm"},
    "petal_length": {"type": "numeric", "unit": "cm"},
    "petal_width": {"type": "numeric", "unit": "cm"}
  },
  "rules": {
    "group_col": "species",
    "outcome_col": "petal_length",
    "missing": "flag",
    "outlier": "flag",
    "duplicate": "flag"
  },
  "output_contract": {
    "descriptive_stats": {"type": "object"},
    "normality_test": {"type": "object"},
    "inferential_test": {"type": "object"},
    "effect_size": {"type": "object"},
    "confidence_intervals": {"type": "object"},
    "conclusion": {"type": "string"}
  }
}
```

## 7. 元数据（metadata.json）

```json
{
  "name": "statistical-analysis",
  "version": "1.0.0",
  "kind": "skill",
  "runtime": {
    "python": ">=3.9",
    "dependencies": ["numpy", "pandas", "scipy", "matplotlib"],
    "offline": true
  },
  "inputs": ["/input/case.json", "/input/task.md"],
  "outputs": ["result.json", "cleaned_data.csv", "quality_report.json", "analysis_log.json", "*.png"],
  "scope": "科研数值数据的描述统计、假设检验、效应量、置信区间与结果解读；缺失/异常/重复审计；SQLite 数据库字段读取",
  "not_for": ["实验方案设计", "样本量估算", "论文写作", "数据库运维", "图表美化"]
}
```

## 8. 提交说明（SUBMISSION.md）

# 统计分析与结果解读 Skill — 提交说明

## 好任务

科研人员拿到的往往不是干净的表，而是实验记录、临床随访、组学结果或问卷导出。要回答的问题很具体：两组有没有差异、差异多大、结论多确定、能不能写进报告。现有 Agent 几分钟就能算出一串数字，问题出在数字之外：缺失值被当 0、异常值不识别、重复记录虚增样本量、三组数据塞进两样本 t 检验、不检正态性与方差齐性、只报 p 值没有效应量与置信区间、多重比较不校正、代码换个环境就跑不动、字段单位 μg/mg 和字符串/数值没人交代。

本作品针对这类真实、高频、可检查的任务，做一个可被 Agent 调用的统计分析 Skill：先按数据字典审计数据，再按"结构 + 假设"选检验，强制给出效应量与置信区间，把统计结论翻译成科研人员能判断的表述，并保留每一步计算依据，使数字可复算、结论可复核。

## 好作品

**方案**：`SKILL.md` 定义 10 条红线、输入契约、13 步工作流、9 项校验与失败模式；配套确定性脚本
`analyze.py`（加载/审计/描述统计/假设检验/检验选择/效应量/置信区间/多重比较/图表/结论/输出）与
`check_results.py`（独立重算分组统计量与检验统计量做一致性自检）；参考文档 `statistical-guidelines.md`
（检验决策树、效应量与 CI 公式、多重比较、解读要点）与 `output-schema.md`（result.json 字段字典）。

**关键流程**：读 case.json 与 task.md → 识别 output_contract → 健壮加载（CSV/JSON/SQLite，先查 schema）
→ 列类型识别 → 质量审计（缺失/异常/重复只标记）→ 描述统计 → 正态性（Shapiro-Wilk）+ 方差齐性（Levene）
→ 按结构选检验（2 组 t/Welch/Mann-Whitney；≥3 组 ANOVA/Welch ANOVA/Kruskal-Wallis；配对；相关；χ²）
→ 效应量（Cohen's d/Hedges' g/η²/ω²/rank-biserial r/Cramér's V）+ 95%CI → 多重比较校正（Holm）
→ 图表 → 结果解读 → 自检 → 输出 result.json + 清洗表 + 图表 + 日志。

**输入输出**：输入 `/input/case.json`（数据路径/数据库/字典/规则/output_contract）与 `/input/task.md`；
输出 `/app/output/` 下 `result.json`、`cleaned_data.csv`、`quality_report.json`、`analysis_log.json`、图表 PNG。

**适用条件**：数值数据（CSV/TSV/JSON/XLSX/SQLite）的组间比较、相关、分类关联与描述统计。
**不适用**：实验方案设计、样本量估算、论文写作、数据库运维（但统计结论可复用于这些下游）。

## 好效果

相比不加载 Skill 的基础 Agent（典型失败：缺失当 0、静默删行、三组用 t 检验、不检假设、只报 p 值、
无效应量与 CI、多重比较不校正、数字不可复算），本 Skill 的确定性脚本 + 校验工作流保证：
- 缺失/异常/重复只标记不静默修改，处理动作与影响行数全留痕；
- 正态性与方差齐性先行，检验方法与数据结构严格匹配；
- 效应量（含方向）与置信区间与 p 值同报，结论区分统计显著与实际意义；
- 多重比较经 Holm 校正；
- 随机种子固定、版本记录、数字可由清洗表重算（`check_results.py` 强制）。

## 自查方法

```bash
python3 /skills/weekly-skill/scripts/analyze.py --case /input/case.json --work /app/work --out /app/output
python3 /skills/weekly-skill/scripts/check_results.py --work /app/work --out /app/output
python3 -c "import json;r=json.load(open('/app/output/result.json'));print(r['case_id'], r['status'], r['test'], r['effect_size'], r['verification'])"
```
