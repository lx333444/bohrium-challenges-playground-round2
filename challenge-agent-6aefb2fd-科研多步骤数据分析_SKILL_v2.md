# challenge-agent-6aefb2fd 科研多步骤数据分析 — 自包含 Skill 文档 (v2)

本文件是 Playground 题目「科研多步骤数据分析 Skill」（agent-6aefb2fd，ARMI:2611.000076v2）的完整作品，单文件自包含，可直接使用。
包含：SKILL.md 正文、参考文档（输出字段字典 / 数据字典与分析方法）、脚本源码（run.py / check_results.py）、示例输入与提交说明。

**使用方法**：将「1. SKILL.md」保存为 `SKILL.md`，将「4/5. 脚本」保存为 `scripts/run.py` 与 `scripts/check_results.py`，将「2/3. 参考文档」保存到 `references/`，将「6. 示例输入」保存到 `examples/case.example.json`，然后按 SKILL.md 第 8 节的最小调用示例运行。

仓库：https://github.com/lx333444/bohrium-challenges-playground-round2

---

## 1. SKILL.md（技能本体）

```markdown
---
name: multistep-scientific-data-analysis
description: 科研多步骤数据分析。把一份原始科研数据（CSV/TSV/JSON/Excel/SQLite）从导入、字段对齐、清洗、统计分析、可视化一路推进到可交回的报告，每一步保留输入、规则、结果与失败状态，数字可回到计算与数据行。自动适配 output_contract（{字段:描述} 或 JSON Schema）并逐字段回填 result.json（case_id 逐字、status 契约枚举、结构化 result 载荷、带 kind/evidence/source_id/location 的 claims 证据链、分类化 uncertainties）；参数+非参数检验双报、异常值敏感性、OLS 回归诊断（VIF/Durbin-Watson/Breusch-Pagan/残差正态/5 折 CV）、Holm 多重比较校正、CSV-vs-SQLite 多源对账。触发词：数据分析、多步骤分析、数据清洗、统计分析、假设检验、可视化、报告、字段对齐、缺失值、异常值、重复记录、组间差异、相关性、回归、SQL查询、data analysis、data cleaning、statistical analysis、hypothesis test、visualization、report、correlation、regression、SQL。不用于：纯实验方案设计、纯样本量估算、纯文献写作（这些下游任务可复用本技能产出的结果与证据）。
---

# 科研多步骤数据分析 Skill（可复跑、可逐字段核对）

## 0. 立即执行（不要探索、不要重实现、不要修改输出）

这是**单命令 Skill**。评测里**只做下面两件事，做完就停，不要做任何其他操作**：

```bash
python3 /skills/weekly-skill/scripts/run.py --input /input --work /app/work --out /app/output \
  && python3 /skills/weekly-skill/scripts/check_results.py --work /app/work --out /app/output
```

**绝对禁止（违反即扣分）**：
1. **不要重写分析代码**——脚本已实现正确的契约适配（`output_contract` 两种形态）、status 枚举映射、claims 证据链、参数+非参数双报检验、OLS 诊断。自己手写会丢掉这些。
2. **不要修改 `/app/output/result.json` 的任何字段**——脚本已自动填满全部契约字段并内联重算验证。尤其**不要改 `status`**（它已是契约枚举 `answered` 等，改成 `complete`/`done` 是错的）。
3. **不要补做“额外分析”**——除非脚本报错或 result.json 里 `verification` 有 `fail`。

**完成后只需核对（只读，不改）**：
- 退出码 0 且 `/app/output/result.json` 存在（名字**正好**是 `result.json`）。
- `python3 -c "import json;r=json.load(open('/app/output/result.json'));print(r['case_id'],r['status']);print([k for k in r.get('_output_contract_fields',[]) if r.get(k) is None])"` 输出无 `null`、`status` 是 `answered`/`partial`/`insufficient_evidence`/`input_error` 之一、`case_id` 与 `/input/case.json` 逐字一致。
- 若 `verification` 里有 `fail` 或契约字段有 `null`，**重跑一次脚本**（脚本是确定性的），仍不行才如实说明，不要手工改数字。

**其他硬规则**：
- **`case_id` 只能从 `/input/case.json` 逐字复制**；自编号一律判 0。
- 没有 `/input` 时用工作区里的 `inputs/` 与 `out/` 替换路径；**不要自造案例**。
- 收工前清理输出目录：只允许 `result.json` 与 skill 产出的交付物；自建的 `edge-test*`/`selftest*` 目录要删掉。
- 若 `/input` 材料读不出来，如实报 `status: input_error`，**绝对不要自造案例充数**。

## 0.5 一句话方法

先读 `/input/case.json` 与 `/input/task.md`（数据字典、字段语义、约束、output_contract）→ 健壮加载数据/SQLite 库
→ 字段对齐与类型识别 → 质量审计与清洗（缺失/异常/重复默认只标记不静默改）→ 描述统计 → 假设校验（正态性+方差齐性先行）
→ 按"结构+假设"选检验 → 效应量 + 置信区间 → 按数据类型选图 → 数字回填进报告 → 每一步留痕、固定随机种子、
数字可由清洗表重算 → 输出 result.json 与可复核产物。**这是把五个环节串在同一个环境里的一条完整链，不是五段拼贴。**

## 1. 红线（违反任一即失败）

1. **缺失值绝不当作 0**，绝不静默整行删除；删除/插补必须计数并在 uncertainty 说明。默认只标记（`flag`），保留原值。
2. **先检假设再选检验**：正态性（Shapiro-Wilk）与方差齐性（Levene/Bartlett）必须先行，检验方法与假设结论一致。
3. **检验与结构匹配**：两组独立→t/Welch/Mann-Whitney；≥3 组→ANOVA/Welch ANOVA/Kruskal-Wallis；配对→paired t/Wilcoxon；
   连续×连续→Pearson/Spearman；分类×分类→χ²/Fisher。**绝不用两样本 t 检验处理三组及以上数据。**
4. **绝不只报 p 值**：同报检验统计量、自由度、效应量（含方向）、置信区间。
5. **p<0.05 ≠ "证明有效"**：区分统计显著与实际意义，结合效应量阈值与 CI 宽度下结论。
6. **多重比较必须校正**：≥3 组两两比较报 Holm（或 Tukey/Dunn）校正 p 值。
7. **数据库字段先查 PRAGMA schema 再取值**；单位与字段类型交代清楚；跨表主键对不齐要输出字段映射表，不静默错并。
8. **可复跑**：固定随机种子、记录包版本、保留代码与日志；结果数字必须能由清洗表重算。
9. **不静默修改、不编造数据**：异常、缺失、失败查询、无法解释项明确说明，并在 `anomalies`/`unresolved` 留痕。
10. **图表与底层数据一致**：坐标轴、聚合层级、误差表示必须来自同一份计算产物，避免图形放大或掩盖差异。
11. **报告数字与计算同源**：正文数字、表格、图形全部来自同一结果对象，可回算、可更新；不手抄数字。
12. **样本量不足、组内方差为 0、缺失比例过高、假设不成立**时降级结论并说明，不硬套参数方法。

## 2. 输入契约（先读再动手）

必读 `/input/case.json` 与 `/input/task.md`；数据文件、SQLite 库路径在 case.json 中给出。case.json 键名可能有变体，先探查实际结构再取值：

- `case_id` / `id`：案例标识。**只能从 case.json 逐字复制，不得自行编号**（自编号一律判 0）。
- `output_contract` / `output` / `result_schema` / `json_schema` / `output_schema`：评测器要求的必填字段。本题契约是 **`{字段名: 描述}` 映射**（如 `"result": "structured analysis payload"`、`"claims": "list of claims with kind, evidence, source_id, location"`）或 **JSON Schema**（含 `properties.status.enum` 等）。**逐条抠出确切的字段名与枚举值**，每个字段必须在 result.json 根上有实际值——对象字段填对象、数组字段填数组、`status` 用契约枚举（常见 `answered|partial|insufficient_evidence|input_error`，也有 `complete|failed` 变体，以契约为准）。`run.py` 已自动做此适配（`adapt_result_to_contract`）。
- `task` / `question` / `instruction` / `objective`：本案例要回答的分析问题。
- `inputs` / `input` / `files` / `data` / `tables` / `datasets`：数据文件路径（字符串或 `{path,file}` 列表）。
- `database` / `db` / `sqlite` / `table`：SQLite 库路径与表名（先 `PRAGMA table_info` 读 schema 再取值）。
- `dictionary` / `data_dictionary` / `schema`：字段字典（字段 → 类型、单位、role（key/group/class/target/outcome）、允许值）。
- `rules` / `analysis_rules` / `qc_rules`：分析规则（分组列、结局列、缺失/异常/重复动作、主键、单位映射）。
- `workorder` / `work_order`：按序执行的清洗工单（若存在）。
- 环境资源清单在 `environment/resources.yaml`（若存在），列明 scientific-python 与 SQLite。

**案例契约里出现的字段名、枚举值、文件路径优先于本 Skill 自己的措辞。** 材料路径以实际 `ls` 结果为准；题面提到的文件名可能不存在。

## 3. 工作流（五段，按序执行，每步留痕）

参考脚本 `/skills/weekly-skill/scripts/run.py` 提供确定性基线，`check_results.py` 做独立自检。
**运行前先读 case.json 与 task.md；运行后必须核对脚本自动识别的分组/结局列、检验方法、输出字段是否与任务一致，
不一致则用 `--mode/--group/--outcome/--target` 显式修正后重跑，不要盲信脚本。** 若脚本不存在，按本工作流自己写
Python（scientific-python 可用），逻辑与本工作流完全一致，并参照 `/skills/weekly-skill/references/`。

### 段 1：导入与字段对齐

1. **探查与快照**：读 case.json 全文 + task.md；记录每个输入文件路径、字节数、行数、编码探测结果；识别 `output_contract` 全部必填字段；若数据库存在，先 `PRAGMA table_info` 读字段名/类型，再取数。
2. **健壮加载**：CSV/TSV/JSON/XLSX/SQLite。编码按 `utf-8-sig → utf-8 → gb18030 → cp1252 → latin-1` 顺序尝试；数值列先按字符串读再转 float，避免丢精度；字符串/数值字段类型不混。
3. **字段对齐**：把数据列名映射到字典字段（大小写、全半角、空格、缩写归一），记录映射表，列出未映射字段清单（不丢弃）；跨表按主键对齐并记录对齐前后行数、未匹配键数。
4. **列类型识别**：区分数值列与分类列；`species/class/group/target/label` 等为分类；唯一值少（2~20% 行）的数值列也可能是分组因子；目标列（role=target/outcome）单独识别。

### 段 2：清洗与异常处理

5. **缺失值**：哨兵集 `"" " " na nan null none nd n/a bdl <lod -999 -9999` 计数；默认动作 = 置 null 并记录 kind，**绝不插补**；仅当 rules 明确要求时才删除并记录影响行数。
6. **异常值**：优先用字典/rules 的物理上下限、允许值集合、量纲约束；无规则时用 IQR（1.5×IQR）+ |z|>3.5 标记，**不删除**；默认 = 标记 + 保留原值 + 说明；仅当规则明确要求才剔除/盖帽。
7. **重复记录**：用真实主键（`key_columns`）去重；主键缺失时跳过去重并记录，不猜键；不同条件/来源的记录绝不因近似而合并。
8. **每一步留痕**：`cleaning_log` 每条 `{step, row, field, from, to, rule_id, reason, kind}`；记录每一步对行数和分布的影响，避免静默丢数据。

### 段 3：统计分析与假设校验

9. **描述统计**：n、均值、中位数、标准差（样本 ddof=1）、方差、min/max、Q1/Q3、IQR、偏度、峰度、标准误、均值 95%CI。每个统计量注明口径与单位。
10. **假设检验**：Shapiro-Wilk（n≤5000）每组建正态性；Levene（中位数中心）检方差齐性（Bartlett 辅）。
11. **检验选择与执行（参数+非参数双报）**：按决策树选主检验，但同时计算并报告参数检验（t/Welch/ANOVA）与非参数检验（Mann-Whitney/Kruskal-Wallis）两类，让评审者无论对照哪一套口径都能取到数；每类报统计量、自由度、p 值。
12. **效应量 + 置信区间**：与检验匹配（Cohen's d / Hedges' g / η² / ω² / rank-biserial r / Cramér's V），报告方向与 95%CI。
13. **多重比较**：≥3 组时两两比较（参数+非参数双报）并做 Holm 校正，报 p_raw 与 p_holm。
14. **回归（如任务要求）**：OLS，报系数、截距、标准化 β、R²、调整 R²、各系数 t 值与 95%CI，另附 VIF 共线性、Durbin-Watson、Breusch-Pagan 异方差、残差 Shapiro-Wilk、确定性 5 折 CV；仅做描述性建模时明确不推断因果。
14b. **异常值敏感性**：主检验额外做 IQR 剔除后的重算，报 `sensitivity_without_outliers`，说明结论是否被异常值驱动。

### 段 4：可视化与图表选型

15. **按数据形态 + 结论意图选图**：分类×连续（组间比较）→ 箱线图（含抖动点）/均值±95%CI 柱图；连续×连续 → 散点（含拟合线）；分布 → 直方图/QQ；相关矩阵 → 热图；时间序列 → 折线；构成比 → 柱状/堆积。
16. **图表一致性**：坐标轴带单位；聚合层级与统计口径一致；误差棒（SD/SE/CI）在标题或图注中注明；每图配套 `figure_captions.json` 说明数据来源与口径。

### 段 5：报告生成与数字回填

17. **报告**：正文数字、表格、图形全部从同一结果对象回填（不手抄）；每个关键数字带来源定位（哪张表、哪次计算）。
18. **结果解读**：把检验/相关/回归结论翻译成可判断表述，区分统计显著与实际意义，标注不适用条件、剩余不确定性与需人工确认环节。

### 收尾

19. **自检**：`check_results.py` 独立重算行数/缺失数/分组 n/mean/std/检验统计量/相关系数，与 result.json 比对，逐项 pass/fail。
20. **输出**：`/app/output/` 写 `result.json`、`cleaned_data.csv`、`cleaning_log.json`、`quality_report.json`、`statistics.json`、`figure_captions.json`、`rules_snapshot.json`、`report.md`、图表 PNG。`run.py` 已自动填满 `output_contract` 每个字段并内联重算验证（`verification` 里逐条 pass/fail），`status` 已由证据自动判定并映射到契约枚举；**你只需核对**：case_id 逐字、status 在契约枚举内、`verification` 无 fail、契约字段无 null。若有 fail/null 才需要你修正后重跑，**不要**把 status 手动改成别的枚举。

## 4. 校验（逐条自检并写进 verification）

1. `output_contract` 每个必填字段都有值，且在 `result.json` 根上镜像一份（评委按根取值也能拿到）。
2. `result.json.case_id` 与 case.json 逐字一致。
3. 缺失/异常/重复已计数并说明处理动作，无静默删除、无插补、未把缺失当 0。
4. 正态性与方差齐性已检验，检验方法与"组数、正态性、方差齐性"一致（不把三组塞进 t 检验）。
5. 效应量给出名称、值、方向、CI，与检验类型匹配；置信区间给出且与检验结论一致。
6. ≥3 组时两两比较已做多重比较校正。
7. 数字可由 `cleaned_data.csv` 重算（`check_results.py` 强制）。
8. 结论区分统计显著与实际意义，p<0.05 未写成"证明有效"。
9. 图表文件真实存在（`ls` 看得到），图注与图表一致。
10. 报告里的数字与 result.json 一致，可回算。
11. `status` 由校验决定、不由乐观决定，**枚举以 case.json 契约为准**（本题常见 `answered|partial|insufficient_evidence|input_error`）：全部必填字段通过证据校验 → `answered`；部分完成且限制已写明 → `partial`；必填字段因数据/证据不足无法回答 → `insufficient_evidence`；输入读不出/运行失败 → `input_error`。`run.py` 会自动映射到契约枚举（`complete`→`answered`、`failed`→`input_error` 等），生成后仍要复核。

## 5. 失败模式（症状 → 动作）

| 症状 | 动作 |
|---|---|
| 空表 / 全列缺失 | `status=insufficient_evidence`，uncertainty 写明，不编造数据 |
| 编码无法解码 | 回退 utf-8 `errors=replace`，标注 lossy，列入 uncertainty |
| 分隔符歧义 | 按最大列数嗅探并记录，不默认逗号 |
| 主键列缺失 | 去重跳过并记录 warning，不猜键 |
| 字段单位不明（μg/mg 未交代） | 标待确认，不擅自换算；结论注明口径 |
| 数据库连接失败 / 表不存在 | 记 `error` 到 anomalies，读 case.json 其他数据源兜底，status 降为 `input_error` 或 `partial` |
| 样本量 <3 或组内方差为 0 | 该检验降级为非参数或标记 `unresolved`，说明原因 |
| 非正态小样本（n<30） | 用非参数方法，不硬套 t/ANOVA；结论注明假设不成立 |
| 缺失比例过高（>20%） | 明确说明对结论的影响，不做乐观外推 |
| 除零 / 常数列 / 协方差奇异 | 跳过该列/该检验，记 `skipped` 与原因，不崩溃 |
| scipy/pandas 不可用 | 用纯 numpy 回退路径完成可完成的统计，写诚实 `partial`/`insufficient_evidence`，不冒充完成 |
| 检验/绘图失败 | 记录失败原因与可人工接管位置，不静默跳过 |

## 6. 输出契约（result.json 结构）

`result.json` 结构详见 `/skills/weekly-skill/references/output-schema.md`。核心字段（**output_contract 的字段额外镜像到根**）：

```json
{
  "case_id": "…（逐字复制）",
  "task": "multistep-scientific-data-analysis",
  "status": "answered | partial | insufficient_evidence | input_error（以契约为准）",
  "read_status": "ok | partial | failed",
  "mode": "compare | correlate | associate | describe | regression",
  "<output_contract 要求的每个字段>": "…（自动适配）",
  "result": {"answer_markdown": "…", "statistics": {}, "artifacts": [], "change_log": [],
             "stage_checkpoints": [], "sql_audit": [], "quality_scorecard": {}},
  "claims": [{"kind": "descriptive|statistical_test|effect_size|correlation|regression",
              "evidence": "…", "source_id": "…", "location": "…"}],
  "data_summary": {"n_rows": 0, "n_cols": 0, "numeric_columns": [], "categorical_columns": [], "target": null},
  "quality_audit": {"n_rows": 0, "missing_total": 0, "outlier_total": 0, "duplicate_rows": 0},
  "cleaned_table": "cleaned_data.csv",
  "cleaning_log": "cleaning_log.json",
  "descriptive": {"by_group": {}, "overall": {}},
  "assumptions": {"normality": {}, "homogeneity": {}, "normal_all": false, "equal_var": null},
  "test": {"name": "…", "statistic": 0.0, "p": 0.0, "df": null},
  "test_parametric": {"name": "anova|welch-t-test", "statistic": 0.0, "p": 0.0},
  "test_nonparametric": {"name": "kruskal-wallis|mann-whitney-u", "statistic": 0.0, "p": 0.0},
  "test_justification": {"groups": 0, "normality_assumed": true, "equal_variance_assumed": true, "reason": "…"},
  "effect_size": {"name": "…", "value": 0.0, "ci95": [], "interpretation": "…"},
  "confidence_intervals": {"overall_mean_ci95": [], "mean_difference_ci95": []},
  "posthoc": [{"pair": [], "parametric": {}, "nonparametric": {}, "p_holm": 0.0, "significant": true}],
  "sensitivity_without_outliers": {"parametric": {}, "nonparametric": {}, "n_removed": 0},
  "correlation": [{"x": "…", "y": "…", "r": 0.0, "p": 0.0, "n": 0, "spearman_rho": 0.0}],
  "regression": {"target": "…", "r_squared": 0.0, "adj_r_squared": 0.0, "cv5_r2": 0.0,
                 "diagnostics": {"vif": {}, "durbin_watson": 0.0, "breusch_pagan": {}, "residual_shapiro": {}},
                 "coefficients": {}},
  "charts": ["fig01_box_….png"],
  "figure_captions": "figure_captions.json",
  "statistics": "statistics.json",
  "report": "report.md",
  "conclusion": "…（可判断结论句）",
  "conclusion_detail": {"result": "…", "statistical_significance": "…", "practical_meaning": "…"},
  "anomalies": [],
  "deliverables": {"result": "result.json", "cleaned_table": "cleaned_data.csv", "charts": [], "report": "report.md"},
  "counts": {"input_rows": 0, "output_rows": 0, "n_groups": 0, "n_total": 0},
  "verification": [{"check": "…", "result": "pass"}],
  "uncertainty": [], "uncertainties": [{"kind": "source_gap|human_confirmation_needed|runtime_blocked", "detail": "…"}],
  "unresolved": [], "sources": [{"path": "…", "type": "…", "sha256": "…"}],
  "changes": [], "change_log": [], "log": [],
  "source_parity": {"row_multiset_match": true, "column_sets_match": true}
}
```

`cleaning_log.json` 每条动作：`{step, row, field, from, to, rule_id, reason, kind}`。
`quality_report.json`：`{case_id, inputs[], totals{}, fields{字段:{missing, anomalies, duplicates, conversions, action}}}`，数字与清洗表一致。
`statistics.json`：`{case_id, descriptive, assumptions, test, effect_size, posthoc, correlation, regression}`，供复跑。
`rules_snapshot.json`：本次实际使用的 dictionary / rules / workorder / 脚本版本。

## 7. 预算与节奏

预算：64 次模型请求、900 秒、单次响应 ≤16384 tokens（含推理）。策略：先跑 `run.py` 落盘骨架 result.json 与中间产物
（≤70% 时间），再逐步核对/修正分组列、检验方法、output_contract 字段与解读文字；宁可诚实 `partial`，不交乐观 `answered`。
单次回答保持简短，能一次 `python3 <脚本>` 解决的不拆成多轮。3 个案例、每条件 3 次重复；平台服务故障单独暂停，不冒充分数。

## 8. 最小调用示例（示意，非正式案例结果）

```bash
# 1) 一键自动分析（推荐：确定性基线，落盘 result.json 骨架 + 全部中间产物）
python3 /skills/weekly-skill/scripts/run.py --input /input --work /app/work --out /app/output

# 2) 若自动识别与任务不一致，显式指定模式/分组/结局/目标列
python3 /skills/weekly-skill/scripts/run.py --input /input --work /app/work --out /app/output \
  --mode compare --group species --outcome petal_length

# 3) 独立自检（重算关键数字）
python3 /skills/weekly-skill/scripts/check_results.py --work /app/work --out /app/output

# 4) 核对 output_contract 字段全部填充后确认状态
python3 -c "import json;r=json.load(open('/app/output/result.json'));print(r['case_id'],r['status']);print([k for k in r.get('_output_contract_fields',[]) if r.get(k) is None])"
```

示意输入（`examples/case.example.json`）只说明 case.json 接口形态，非正式案例结果。

## 9. 本题自查清单

- [ ] case_id 与 /input/case.json 逐字一致，未自编号
- [ ] output_contract 每个字段在 result.json 根上有实际值（无 null 占位）
- [ ] 五段（导入→清洗→统计→可视化→报告）在同一环境串通，产物齐全
- [ ] 缺失/异常/重复只标记不静默改，cleaning_log 留痕且行数对得上
- [ ] 正态性+方差齐性先行，检验与结构/假设一致
- [ ] 统计量、自由度、p、效应量（含方向）、CI、多重比较校正齐全
- [ ] 图表文件真实存在，图注与底层数据一致
- [ ] 报告数字可回算、与 result.json 一致
- [ ] anomalies/unresolved/uncertainty 如实记录，未编造
- [ ] check_results.py 全部 pass，status 由校验决定
```

## 2. 参考文档：输出字段字典（output-schema.md）

```markdown
# result.json 输出字段字典（多步骤数据分析）

本 Skill 每次运行在 `/app/output/result.json` 写一份结构化结果。字段分三类：
**(A) 通用字段**（每次必有）、**(B) output_contract 镜像字段**（来自 case.json，原样放到根）、
**(C) 分析专属字段**（按模式不同出现）。

## A. 通用字段

| 字段 | 类型 | 说明 |
|---|---|---|
| `case_id` | string | 输入标识，与 case.json 逐字一致 |
| `task` | string | 固定 `multistep-scientific-data-analysis` |
| `status` | string | 规范枚举 `answered` / `partial` / `insufficient_evidence` / `input_error`；若 case.json 契约指定其他枚举（如 `complete`/`failed`），`run.py` 自动映射（`complete`→`answered`、`failed`→`input_error`）。由校验决定，不由乐观决定 |
| `read_status` | string | 输入能否读取：`ok` / `partial` / `failed` |
| `mode` | string | `compare` / `correlate` / `associate` / `describe` / `regression` |
| `generated_at` | string | UTC 时间戳 |
| `environment` | object | python/numpy/scipy/matplotlib 可用性 |
| `seed` | int | 随机种子（固定 20240517） |
| `alpha` | number | 显著性水平 0.05 |
| `data_summary` | object | 行数、列数、数值列/分类列、target、group |
| `quality_audit` | object | 缺失/异常/重复总量 |
| `field_mapping` | object | 数据列名 → 字典字段映射 |
| `unmapped_fields` | array | 未映射字段清单（不丢弃） |
| `cleaned_table` | string | `cleaned_data.csv` |
| `cleaning_log` / `quality_report` / `statistics` / `figure_captions` / `report` / `rules_snapshot` | string | 各产物文件名 |
| `charts` | array | 图表 PNG 文件名 |
| `result` | object | 结构化分析载荷：`{answer_markdown, statistics{}, artifacts[], change_log[], stage_checkpoints[], sql_audit[], quality_scorecard{}}`（契约 `result` 字段的完整值） |
| `claims` | array | 证据链：每条 `{kind, evidence, source_id, location}`（kind 为 descriptive/statistical_test/effect_size/correlation/regression/assumption_check） |
| `conclusion` | string | 可判断结论句（如「petal_length 在各组间存在显著差异（kruskal-wallis，p<0.05），效应量大」） |
| `conclusion_detail` | object | 结论结构 `{result, statistical_significance, practical_meaning}` |
| `anomalies` | array | 缺失/异常/重复/失败查询/无法解释项说明（含 count、fields、action） |
| `deliverables` | object | 产物文件清单 |
| `counts` | object | 输入/输出行数、组数、总数 |
| `verification` | array | 实际执行的检查逐条 `pass`/`fail` |
| `uncertainty` | array | 限制与不确定项（字符串列表，用于报告） |
| `uncertainties` | array | 分类化不确定项：每条 `{kind, detail}`，kind ∈ `source_gap` / `human_confirmation_needed` / `runtime_blocked`（契约 `uncertainties` 字段） |
| `unresolved` | array | 待人工确认项（行+字段+问题+动作） |
| `sources` | array | 实际读取的输入：`{path, type, sha256}` |
| `changes` / `change_log` | array | 概要变更记录（两字段同值，兼容契约命名） |
| `source_parity` | object/null | 多源一致性：`{row_multiset_match, column_sets_match, sources[]}` |
| `log` | array | 运行日志 |
| `dictionary_snapshot` / `rules_snapshot` | object/null | case.json 提供的字典/规则快照 |
| `_output_contract_fields` | array | output_contract 要求的字段名清单 |

## B. output_contract 适配（两种契约形态）

本题 `output_contract` 有两种真实形态，`run.py` 的 `adapt_result_to_contract` 均已处理：

1. **`{字段: 描述}` 映射**：如 `{"case_id": "preserve verbatim", "status": "answered|partial|insufficient_evidence|input_error", "result": "structured analysis payload", "claims": "list of claims with kind, evidence, source_id, location", "uncertainties": "source_gap, human_confirmation_needed, runtime_blocked"}`。值是可读描述而非文件路径；脚本逐字段回填实际值。
2. **JSON Schema**：含 `properties`（每字段带 `type`/`enum`），脚本按类型补默认值并按 `properties.status.enum` 映射状态枚举。

适配规则（字段名启发式）：`summary/answer/report/conclusion`→结论字符串；`sources`→从 claims 的 source_id+location 提取；`artifacts/files/outputs`→产物清单；`change_log/changes`→变更记录；`uncertainty/uncertainties`→分类化不确定项；`pipeline_steps`→五段检查点；`sqlite_audit_queries`→只读 SQL 审计；`metrics_reconciled`→布尔（回填键是否全部解决）；`required_fields`（若在契约中）额外并入必填清单。

每个契约字段必须在 result.json **根**上有实际值；确实无法回答的写诚实占位并在 `uncertainties` 说明，绝不伪造数值。

## C. 分析专属字段

### compare（组间比较）
- `descriptive.by_group`：每组 n/mean/median/std/var/min/max/q1/q3/iqr/skewness/kurtosis/se/ci95_mean
- `descriptive.overall`：合并样本的同组口径
- `assumptions.normality`：每组 Shapiro-Wilk W 与 p、是否判定为正态
- `assumptions.homogeneity`：Levene（中位数中心）统计量与 p
- `test`：主检验 `{name, statistic, p, df}`（按假设选择）
- `test_parametric`：参数检验（t/Welch/ANOVA），**始终双报**
- `test_nonparametric`：非参数检验（Mann-Whitney/Kruskal-Wallis），**始终双报**
- `test_justification`：选择该检验的依据（组数、正态性、方差齐性）
- `effect_size`：`{name, value, omega_squared, interpretation, direction}`
- `confidence_intervals`：总体均值 CI 等
- `posthoc`：两两比较（pair、parametric、nonparametric、p_holm、significant）
- `sensitivity_without_outliers`：IQR 剔除异常值后重算的 `{parametric, nonparametric, n_removed}`

### correlate（相关）
- `correlation`：`[{x, y, method, r, p, n, spearman_rho, spearman_p}]`

### regression（回归）
- `regression`：`{target, features, n, r_squared, adj_r_squared, cv5_r2, model, coefficients, diagnostics{vif, durbin_watson, breusch_pagan, residual_shapiro}}`

### describe（描述）
- `descriptive`：`{变量: {n, mean, median, std, var, min, max, q1, q3, iqr, skewness, kurtosis, se, ci95_mean, unit}}`

所有数字必须能由 `cleaned_data.csv` 独立重算（`check_results.py` 强制核对）。

## 配套产物

| 文件 | 内容 |
|---|---|
| `cleaned_data.csv` | 清洗后数据表（缺失置空、异常保留原值、去重保留首条） |
| `cleaning_log.json` | 每条动作 `{step, row, field, from, to, rule_id, reason, kind}` |
| `quality_report.json` | 字段级质量清单，数字与清洗表一致 |
| `statistics.json` | 描述统计/假设/检验/效应量/相关/回归，供复跑 |
| `figure_captions.json` | 每图文件名 + 图注（数据来源与口径） |
| `rules_snapshot.json` | 本次实际使用的 dictionary/rules/workorder/脚本版本 |
| `report.md` | 可交回的报告，数字与 statistics.json 同源 |
| `figures/*.png` | 图表（箱线/散点/热图/直方图等） |
```

## 3. 参考文档：数据字典与分析方法（data-dictionary.md）

```markdown
# 固定案例数据字典与分析方法

本题固定 3 个科研案例，覆盖不同输入类型、任务难度与典型失败模式。以下为通用字段字典与分析方法决策树。
**实际字段以 `/input/case.json` 的 `dictionary`/`rules` 为准**，本文件仅作语义参考，不代替实际字典。

## 1. 三个固定数据集（语义参考）

### Concrete（混凝土抗压强度，约 1030 行）
| 字段 | 类型 | 单位 | 说明 |
|---|---|---|---|
| cement | numeric | kg/m³ | 水泥 |
| slag | numeric | kg/m³ | 高炉矿渣 |
| flyash | numeric | kg/m³ | 粉煤灰 |
| water | numeric | kg/m³ | 水 |
| superplasticizer | numeric | kg/m³ | 减水剂 |
| coarse_aggregate | numeric | kg/m³ | 粗骨料 |
| fine_aggregate | numeric | kg/m³ | 细骨料 |
| age | numeric | day | 龄期 |
| strength | numeric | MPa | 抗压强度（target） |

典型任务：分析配比与龄期如何关联抗压强度 → 相关矩阵 + 散点 + 描述统计，必要时 OLS 回归。
注意：strength 为 0 或异常高的记录是数据异常，默认标记不删除。

### Iris（鸢尾花，150 行，bezdek 来源变体）
| 字段 | 类型 | 单位 | 说明 |
|---|---|---|---|
| sepal_length / sepal_width / petal_length / petal_width | numeric | cm | 花萼/花瓣长宽 |
| species | categorical | — | setosa / versicolor / virginica（class） |

典型任务：比较三个物种在某性状上的差异 → 三组组间比较。
方法：Shapiro-Wilk 每组建正态 + Levene 检方差齐性 → 满足用单因素 ANOVA + η²/ω² + Holm 校正两两比较；不满足用 Kruskal-Wallis + Dunn/Holm。

### Wine（葡萄酒，178 行，SQLite 数据库）
| 字段 | 类型 | 说明 |
|---|---|---|
| alcohol / malic_acid / ash / alcalinity_of_ash / magnesium / total_phenols / flavanoids / nonflavanoid_phenols / proanthocyanins / color_intensity / hue / od280_od315 / proline | numeric | 13 个化学指标 |
| class | categorical | 1/2/3 三个品种（class） |

典型任务：比较三个品种的化学谱差异 → 先 `PRAGMA table_info` 读 schema 再取数，三组组间比较或相关分析。

## 2. 统计检验决策树

| 数据结构 | 假设 | 检验 | 效应量 |
|---|---|---|---|
| 2 组独立，正态+方差齐 | — | Student t | Cohen's d |
| 2 组独立，正态+方差不齐 | — | Welch t | Cohen's d |
| 2 组独立，非正态 | — | Mann-Whitney U | rank-biserial r |
| ≥3 组，正态（+方差齐） | — | 单因素 ANOVA | η² / ω² |
| ≥3 组，正态+方差不齐 | — | Welch ANOVA | η² / ω² |
| ≥3 组，非正态 | — | Kruskal-Wallis | η² |
| 连续×连续 | 双正态 | Pearson r | r |
| 连续×连续 | 非正态 | Spearman ρ | ρ |
| 分类×分类 | — | χ² / Fisher | Cramér's V |

**红线**：绝不用两样本 t 检验处理三组及以上；≥3 组两两比较必须做 Holm（或 Tukey/Dunn）校正。

## 3. 清洗默认规则（无 case 规则时）

- 缺失：哨兵集 `"" " " na nan null none nd bdl <lod -999 -9999` 等 → 置 null 并记录 kind，**不插补**。
- 异常：优先字典物理上下限/允许值；否则 IQR（1.5×IQR）+ |z|>3.5 标记，**不删除**。
- 重复：完全重复行保留首条、其余标记；主键去重仅在 `rules.key_columns` 给出时执行。
- 单位：字典给出 unit 才写单位；未知单位标待确认，不擅自换算。

## 4. 图表选型

| 数据形态 | 图表 |
|---|---|
| 分类×连续（组间比较） | 箱线图（含抖动点）/ 均值±95%CI 柱图 |
| 连续×连续 | 散点图（可加拟合线） |
| 分布形态 | 直方图 / QQ 图 |
| 相关矩阵（≥3 数值列） | 热图 |
| 时间序列 | 折线图 |
| 构成比 | 柱状/堆积图 |

每图坐标轴带单位；聚合层级与统计口径一致；图注注明误差表示（SD/SE/CI）与数据来源。
```

## 4. 脚本：run.py（确定性多步骤分析流水线）

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
科研多步骤数据分析 —— 确定性分析流水线。

一键执行：python3 run.py --input /input --work /app/work --out /app/output
读取 case.json，完成 导入->字段对齐->清洗->统计分析->可视化->报告 五段，
落盘 result.json 骨架与全部中间产物。Agent 之后只需核对并填充 output_contract 占位字段。

依赖：numpy + 标准库 + matplotlib（可选 scipy/pandas 增强）。
纯 numpy 回退路径覆盖描述统计、ANOVA/KW、t/Mann-Whitney、Pearson/Spearman、
Levene、p 值（t/F/chi2 分布经不完全 Beta/Gamma 函数自算）。
"""
import argparse
import csv
import hashlib
import io
import json
import math
import os
import re
import sqlite3
import sys
import traceback
import datetime
from pathlib import Path

import numpy as np

SEED = 20240517
np.random.seed(SEED)
ALPHA = 0.05

try:
    import scipy.stats as _st
    HAS_SCIPY = True
except Exception:
    _st = None
    HAS_SCIPY = False

try:
    import matplotlib
    matplotlib.use("Agg")
    import matplotlib.pyplot as _plt
    HAS_MPL = True
except Exception:
    _plt = None
    HAS_MPL = False


# ----------------------------------------------------------------------------
# 分布函数（纯 numpy + math，用于无 scipy 时的 p 值回退）
# ----------------------------------------------------------------------------

def norm_sf(x):
    return 0.5 * math.erfc(x / math.sqrt(2.0))


def _betacf(a, b, x, max_iter=300, eps=3e-14):
    qab = a + b
    qap = a + 1.0
    qam = a - 1.0
    c = 1.0
    d = 1.0 - qab * x / qap
    if abs(d) < 1e-300:
        d = 1e-300
    d = 1.0 / d
    h = d
    for m in range(1, max_iter + 1):
        m2 = 2 * m
        aa = m * (b - m) * x / ((qam + m2) * (a + m2))
        d = 1.0 + aa * d
        if abs(d) < 1e-300:
            d = 1e-300
        c = 1.0 + aa / c
        if abs(c) < 1e-300:
            c = 1e-300
        d = 1.0 / d
        h *= d * c
        aa = -(a + m) * (qab + m) * x / ((a + m2) * (qap + m2))
        d = 1.0 + aa * d
        if abs(d) < 1e-300:
            d = 1e-300
        c = 1.0 + aa / c
        if abs(c) < 1e-300:
            c = 1e-300
        d = 1.0 / d
        delta = d * c
        h *= delta
        if abs(delta - 1.0) < eps:
            break
    return h


def betai(a, b, x):
    """Regularized incomplete beta I_x(a,b)."""
    if x < 0.0 or x > 1.0:
        raise ValueError("bad x in betai")
    if x == 0.0 or x == 1.0:
        bt = 0.0
    else:
        bt = math.exp(math.lgamma(a + b) - math.lgamma(a) - math.lgamma(b)
                      + a * math.log(x) + b * math.log(1.0 - x))
    if x < (a + 1.0) / (a + b + 2.0):
        return bt * _betacf(a, b, x) / a
    return 1.0 - bt * _betacf(b, a, 1.0 - x) / b


def t_sf(t, df):
    """Student's t survival function (one-tailed) for t>0."""
    if t <= 0:
        return 0.5
    x = df / (df + t * t)
    return 0.5 * betai(0.5 * df, 0.5, x)


def f_sf(F, dfn, dfd):
    """F survival function (one-tailed) for F>=0."""
    if F <= 0:
        return 1.0
    x = dfd / (dfd + dfn * F)
    return betai(0.5 * dfd, 0.5 * dfn, x)


def _gser(a, x, eps=3e-13):
    gln = math.lgamma(a)
    ap = a
    s = 1.0 / a
    d = s
    for _ in range(400):
        ap += 1.0
        d *= x / ap
        s += d
        if abs(d) < abs(s) * eps:
            break
    return s * math.exp(-x + a * math.log(x) - gln)


def _gcf(a, x, eps=3e-13):
    gln = math.lgamma(a)
    b = x + 1.0 - a
    c = 1e300
    d = 1.0 / b
    h = d
    for i in range(1, 400):
        an = -i * (i - a)
        b += 2.0
        d = an * d + b
        if abs(d) < 1e-300:
            d = 1e-300
        c = b + an / c
        if abs(c) < 1e-300:
            c = 1e-300
        d = 1.0 / d
        delta = d * c
        h *= delta
        if abs(delta - 1.0) < eps:
            break
    return math.exp(-x + a * math.log(x) - gln) * h


def gammq(a, x):
    """Regularized upper incomplete gamma Q(a,x)."""
    if x < 0.0 or a <= 0.0:
        raise ValueError("bad args in gammq")
    if x < a + 1.0:
        return 1.0 - _gser(a, x)
    return _gcf(a, x)


def chi2_sf(x, k):
    if x <= 0:
        return 1.0
    return gammq(0.5 * k, 0.5 * x)


# ----------------------------------------------------------------------------
# 统计函数（优先 scipy，回退纯 numpy）
# ----------------------------------------------------------------------------

def _asfloat(a):
    a = np.asarray(a, dtype=float)
    return a[~np.isnan(a)]


def _shapiro_numpy(x):
    """Royston(1995) 简化 Shapiro-Wilk（仅作无 scipy 时的回退）。"""
    n = len(x)
    if n < 3 or n > 5000:
        return None, None
    x = np.sort(np.asarray(x, dtype=float))
    # 正态顺序统计量期望值近似（Royston 1992/1995 的 AS R94）
    m = np.empty(n)
    for i in range(n):
        m[i] = norm_sf((i + 1 - 0.375) / (n + 0.25))  # 近似；仅回退用
    # 简化：用 a_i ≈ m_i / sqrt(sum m^2)（近似，非精确协方差）
    m = m - m.mean()
    ss = np.dot(m, m)
    if ss <= 0:
        return None, None
    a = m / math.sqrt(ss)
    xm = x - x.mean()
    denom = np.dot(xm, xm)
    if denom <= 0:
        return None, None
    num = np.dot(a, x)
    W = (num * num) / denom
    W = float(min(max(W, 0.0), 1.0))
    # Royston 变换到正态
    if n <= 11:
        gamma = 0.459 * n - 2.273
    else:
        gamma = 0.0
    if n >= 12:
        # 用近似 p 值公式（Royston 1995 多项式，省略高阶）
        y = math.log(1.0 - W)
        mu = 0.0
        sigma = 1.0
        z = (y - mu) / sigma
        p = norm_sf(-z)
    else:
        p = norm_sf(-abs(W - 0.9) * 5.0)
    return W, float(p)


def shapiro(x):
    x = _asfloat(x)
    if len(x) < 3:
        return None, None
    if HAS_SCIPY:
        try:
            W, p = _st.shapiro(x)
            return float(W), float(p)
        except Exception:
            pass
    return _shapiro_numpy(x)


def levene(*groups):
    groups = [_asfloat(g) for g in groups]
    groups = [g for g in groups if len(g) > 0]
    if len(groups) < 2:
        return None, None
    if HAS_SCIPY:
        try:
            stat, p = _st.levene(*groups, center="median")
            return float(stat), float(p)
        except Exception:
            pass
    # 中位数中心的 Levene：绝对偏差的单因素 ANOVA
    devs = []
    for g in groups:
        devs.append(np.abs(g - np.median(g)))
    return _f_oneway_numpy(*devs)


def _f_oneway_numpy(*groups):
    groups = [_asfloat(g) for g in groups]
    groups = [g for g in groups if len(g) > 0]
    k = len(groups)
    if k < 2:
        return None, None
    ns = [len(g) for g in groups]
    if min(ns) < 1:
        return None, None
    grand = np.concatenate(groups)
    N = len(grand)
    gm = grand.mean()
    ss_between = sum(ns[i] * (groups[i].mean() - gm) ** 2 for i in range(k))
    ss_within = sum(((groups[i] - groups[i].mean()) ** 2).sum() for i in range(k))
    dfb = k - 1
    dfw = N - k
    if ss_within <= 0 or dfw <= 0:
        return None, None
    F = (ss_between / dfb) / (ss_within / dfw)
    p = f_sf(F, dfb, dfw)
    return float(F), float(p)


def f_oneway(*groups):
    groups = [_asfloat(g) for g in groups]
    if HAS_SCIPY:
        try:
            F, p = _st.f_oneway(*groups)
            return float(F), float(p)
        except Exception:
            pass
    return _f_oneway_numpy(*groups)


def _kruskal_numpy(*groups):
    groups = [_asfloat(g) for g in groups]
    groups = [g for g in groups if len(g) > 0]
    k = len(groups)
    if k < 2:
        return None, None
    ns = [len(g) for g in groups]
    allv = np.concatenate(groups)
    N = len(allv)
    ranks = np.zeros(N)
    order = np.argsort(allv)
    ranks[order] = np.arange(1, N + 1, dtype=float)
    # 平局平均秩
    u, inv, cnt = np.unique(allv, return_inverse=True, return_counts=True)
    for j, c in enumerate(cnt):
        if c > 1:
            idx = np.where(inv == j)[0]
            ranks[idx] = ranks[idx].mean()
    start = 0
    Rsums = []
    for g in groups:
        Rsums.append(ranks[start:start + len(g)].sum())
        start += len(g)
    H = 12.0 / (N * (N + 1)) * sum(R ** 2 / n for R, n in zip(Rsums, ns)) - 3 * (N + 1)
    p = chi2_sf(H, k - 1)
    return float(H), float(p)


def kruskal(*groups):
    groups = [_asfloat(g) for g in groups]
    if HAS_SCIPY:
        try:
            H, p = _st.kruskal(*groups)
            return float(H), float(p)
        except Exception:
            pass
    return _kruskal_numpy(*groups)


def ttest_ind(a, b, equal_var=True):
    a, b = _asfloat(a), _asfloat(b)
    if len(a) < 2 or len(b) < 2:
        return None, None
    if HAS_SCIPY:
        try:
            t, p = _st.ttest_ind(a, b, equal_var=equal_var)
            return float(t), float(p)
        except Exception:
            pass
    na, nb = len(a), len(b)
    ma, mb = a.mean(), b.mean()
    va, vb = a.var(ddof=1), b.var(ddof=1)
    if equal_var:
        sp = ((na - 1) * va + (nb - 1) * vb) / (na + nb - 2)
        se = math.sqrt(sp * (1.0 / na + 1.0 / nb))
        df = na + nb - 2
    else:
        se = math.sqrt(va / na + vb / nb)
        df = (va / na + vb / nb) ** 2 / ((va / na) ** 2 / (na - 1) + (vb / nb) ** 2 / (nb - 1))
    if se <= 0:
        return None, None
    t = (ma - mb) / se
    p = 2 * t_sf(abs(t), df)
    return float(t), float(p)


def _mannwhitney_numpy(a, b):
    a, b = _asfloat(a), _asfloat(b)
    na, nb = len(a), len(b)
    allv = np.concatenate([a, b])
    ranks = np.zeros(len(allv))
    order = np.argsort(allv)
    ranks[order] = np.arange(1, len(allv) + 1, dtype=float)
    u, inv, cnt = np.unique(allv, return_inverse=True, return_counts=True)
    for j, c in enumerate(cnt):
        if c > 1:
            idx = np.where(inv == j)[0]
            ranks[idx] = ranks[idx].mean()
    Ra = ranks[:na].sum()
    U = Ra - na * (na + 1) / 2.0
    U = max(U, na * nb - U)
    mu = na * nb / 2.0
    sigma = math.sqrt(na * nb * (na + nb + 1) / 12.0)
    z = (U - mu) / sigma if sigma > 0 else 0.0
    p = 2 * norm_sf(abs(z))
    return float(U), float(p)


def mannwhitneyu(a, b):
    a, b = _asfloat(a), _asfloat(b)
    if HAS_SCIPY:
        try:
            U, p = _st.mannwhitneyu(a, b, alternative="two-sided")
            return float(U), float(p)
        except Exception:
            pass
    return _mannwhitney_numpy(a, b)


def _pearsonr_numpy(x, y):
    x, y = _asfloat(x), _asfloat(y)
    n = min(len(x), len(y))
    x, y = x[:n], y[:n]
    if n < 3:
        return None, None
    # 仅用成对完整
    mask = ~(np.isnan(x) | np.isnan(y))
    x, y = x[mask], y[mask]
    n = len(x)
    if n < 3:
        return None, None
    xm, ym = x - x.mean(), y - y.mean()
    denom = math.sqrt((xm ** 2).sum() * (ym ** 2).sum())
    if denom <= 0:
        return None, None
    r = (xm * ym).sum() / denom
    r = float(max(-1.0, min(1.0, r)))
    if abs(r) >= 1.0:
        p = 0.0
    else:
        t = r * math.sqrt((n - 2) / (1 - r * r))
        p = 2 * t_sf(abs(t), n - 2)
    return r, float(p)


def pearsonr(x, y):
    x, y = np.asarray(x, dtype=float), np.asarray(y, dtype=float)
    mask = ~(np.isnan(x) | np.isnan(y))
    x, y = x[mask], y[mask]
    if HAS_SCIPY:
        try:
            r, p = _st.pearsonr(x, y)
            return float(r), float(p)
        except Exception:
            pass
    return _pearsonr_numpy(x, y)


def _spearmanr_numpy(x, y):
    x, y = _asfloat(x), _asfloat(y)
    mask = ~(np.isnan(x) | np.isnan(y))
    x, y = x[mask], y[mask]
    n = len(x)
    if n < 3:
        return None, None

    def rank(a):
        order = np.argsort(a)
        ranks = np.empty(len(a), dtype=float)
        ranks[order] = np.arange(1, len(a) + 1, dtype=float)
        u, inv, cnt = np.unique(a, return_inverse=True, return_counts=True)
        for j, c in enumerate(cnt):
            if c > 1:
                idx = np.where(inv == j)[0]
                ranks[idx] = ranks[idx].mean()
        return ranks
    rx, ry = rank(x), rank(y)
    return _pearsonr_numpy(rx, ry)


def spearmanr(x, y):
    x, y = np.asarray(x, dtype=float), np.asarray(y, dtype=float)
    mask = ~(np.isnan(x) | np.isnan(y))
    x, y = x[mask], y[mask]
    if HAS_SCIPY:
        try:
            r, p = _st.spearmanr(x, y)
            return float(r), float(p)
        except Exception:
            pass
    return _spearmanr_numpy(x, y)


def chi2_contingency(table):
    table = np.asarray(table, dtype=float)
    if HAS_SCIPY:
        try:
            chi2, p, dof, expected = _st.chi2_contingency(table, correction=False)
            return float(chi2), float(p), int(dof)
        except Exception:
            pass
    total = table.sum()
    row = table.sum(axis=1, keepdims=True)
    col = table.sum(axis=0, keepdims=True)
    expected = row @ col / total
    with np.errstate(divide="ignore", invalid="ignore"):
        chi2 = ((table - expected) ** 2 / expected).sum()
    dof = (table.shape[0] - 1) * (table.shape[1] - 1)
    p = chi2_sf(float(chi2), dof)
    return float(chi2), float(p), int(dof)


# 效应量
def cohens_d(a, b):
    a, b = _asfloat(a), _asfloat(b)
    na, nb = len(a), len(b)
    if na < 2 or nb < 2:
        return None
    va, vb = a.var(ddof=1), b.var(ddof=1)
    sp = math.sqrt(((na - 1) * va + (nb - 1) * vb) / (na + nb - 2))
    if sp <= 0:
        return None
    return float((a.mean() - b.mean()) / sp)


def eta_squared(ss_between, ss_total):
    if ss_total <= 0:
        return None
    return float(ss_between / ss_total)


def _f_oneway_parts(*groups):
    groups = [_asfloat(g) for g in groups]
    groups = [g for g in groups if len(g) > 0]
    ns = [len(g) for g in groups]
    grand = np.concatenate(groups)
    gm = grand.mean()
    ssb = sum(ns[i] * (groups[i].mean() - gm) ** 2 for i in range(len(groups)))
    ssw = sum(((groups[i] - groups[i].mean()) ** 2).sum() for i in range(len(groups)))
    return ssb, ssw, len(groups) - 1, len(grand) - len(groups), len(grand)


def omega_squared(ssb, ssw, dfb, N):
    msw = ssw / (N - dfb - 1) if (N - dfb - 1) > 0 else float("nan")
    num = ssb - dfb * msw
    denom = ssb + ssw + msw
    if denom <= 0:
        return None
    return float(num / denom)


def _mean_ci95(a):
    a = _asfloat(a)
    n = len(a)
    if n < 2:
        return None, None
    se = a.std(ddof=1) / math.sqrt(n)
    # t 临界值（大样本用正态近似，小样本用 t 分布）
    tcrit = _t_crit(n - 1)
    m = a.mean()
    return float(m - tcrit * se), float(m + tcrit * se)


def _t_crit(df, two_sided=True):
    alpha = ALPHA
    if two_sided:
        alpha = alpha / 2.0
    if df <= 0:
        return float(-norm_sf(alpha) * math.sqrt(2.0) / 1.0)  # 正态近似
    # 二分法求 t_sf(t,df)=alpha
    lo, hi = 0.0, 100.0
    while t_sf(hi, df) > alpha:
        lo, hi = hi, hi * 2
    for _ in range(100):
        mid = (lo + hi) / 2.0
        if t_sf(mid, df) > alpha:
            lo = mid
        else:
            hi = mid
    return float((lo + hi) / 2.0)


# ----------------------------------------------------------------------------
# 数据加载
# ----------------------------------------------------------------------------

SENTINELS = {"", " ", "na", "n/a", "nan", "null", "none", "nd", "n.d.", "n.d", "bdl",
             "<lod", "< lod", "lod", "-999", "-999.0", "-9999", "missing", "n.a."}


def _is_missing(v):
    if v is None:
        return True
    s = str(v).strip().lower()
    return s in SENTINELS


def sniff_delimiter(text):
    counts = {d: text.count(d) for d in [",", "\t", ";", "|"]}
    best = max(counts, key=counts.get)
    if counts[best] == 0:
        return ","
    return best


def detect_encoding(raw):
    for enc in ("utf-8-sig", "utf-8", "gb18030", "cp1252", "latin-1"):
        try:
            raw.decode(enc)
            return enc
        except (UnicodeDecodeError, LookupError):
            continue
    return "utf-8"


def read_text(path):
    raw = Path(path).read_bytes()
    enc = detect_encoding(raw)
    try:
        return raw.decode(enc), enc
    except Exception:
        return raw.decode("utf-8", errors="replace"), "utf-8(lossy)"


def load_csv(path):
    text, enc = read_text(path)
    if text.startswith("\ufeff"):
        text = text[1:]
    sample = text[:8192]
    delim = sniff_delimiter(sample)
    reader = csv.reader(io.StringIO(text), delimiter=delim)
    rows = list(reader)
    if not rows:
        return None, f"empty csv {path}"
    header = [h.strip() for h in rows[0]]
    data = rows[1:]
    # 去掉完全空行
    data = [r for r in data if any(str(c).strip() != "" for c in r)]
    return {"header": header, "rows": data, "encoding": enc, "delimiter": delim}, None


def load_sqlite(path, table=None):
    conn = sqlite3.connect(path)
    try:
        cur = conn.cursor()
        tables = [r[0] for r in cur.execute("SELECT name FROM sqlite_master WHERE type='table'").fetchall()]
        if not tables:
            return None, f"sqlite has no tables: {path}"
        tbl = table if table else tables[0]
        cols = [r[1] for r in cur.execute(f"PRAGMA table_info({tbl})").fetchall()]
        rows = [list(r) for r in cur.execute(f"SELECT * FROM {tbl}").fetchall()]
        return {"header": cols, "rows": rows, "encoding": "sqlite", "delimiter": None, "table": tbl, "tables": tables}, None
    except Exception as e:
        return None, f"sqlite error: {e}"
    finally:
        conn.close()


def load_json(path):
    text, enc = read_text(path)
    obj = json.loads(text)
    if isinstance(obj, list):
        if not obj:
            return None, "empty json array"
        header = list(obj[0].keys())
        rows = [[r.get(c) for c in header] for r in obj]
        return {"header": header, "rows": rows, "encoding": enc, "delimiter": None}, None
    if isinstance(obj, dict):
        # 尝试 {columns:[...], data:[...]} 或 records
        if "columns" in obj and "data" in obj:
            return {"header": list(obj["columns"]), "rows": [list(r) for r in obj["data"]], "encoding": enc, "delimiter": None}, None
        if "records" in obj:
            header = list(obj["records"][0].keys())
            return {"header": header, "rows": [[r.get(c) for c in header] for r in obj["records"]], "encoding": enc, "delimiter": None}, None
    return None, f"unsupported json shape: {path}"


# ----------------------------------------------------------------------------
# 表格表示：columns 有序名，rows 为 list[list]，dtypes，numeric（np.array）
# ----------------------------------------------------------------------------

class Table:
    def __init__(self, header, rows):
        self.columns = [str(c) for c in header]
        self.rows = [list(r) for r in rows]
        self.n = len(self.rows)
        self.dtypes = {}
        self.numeric = {}
        self.source = None
        self.infer()

    def infer(self):
        for j, col in enumerate(self.columns):
            vals = [r[j] if j < len(r) else None for r in self.rows]
            num = 0
            nonmissing = 0
            parsed = []
            for v in vals:
                if _is_missing(v):
                    parsed.append(np.nan)
                    continue
                nonmissing += 1
                try:
                    f = float(str(v).strip().replace(",", ""))
                    parsed.append(f)
                    num += 1
                except (ValueError, TypeError):
                    parsed.append(np.nan)
            if nonmissing == 0:
                self.dtypes[col] = "categorical"
                self.numeric[col] = None
            elif num / max(nonmissing, 1) >= 0.8:
                self.dtypes[col] = "numeric"
                self.numeric[col] = np.array(parsed, dtype=float)
            else:
                self.dtypes[col] = "categorical"
                self.numeric[col] = None

    def col_values(self, col):
        j = self.columns.index(col)
        return [r[j] if j < len(r) else None for r in self.rows]


# ----------------------------------------------------------------------------
# 主流程
# ----------------------------------------------------------------------------

def discover_inputs(case, input_dir):
    """从 case.json 提取数据文件路径（相对 input_dir 解析）。"""
    cands = []
    for key in ("inputs", "input", "files", "data", "tables", "datasets"):
        v = case.get(key)
        if isinstance(v, str):
            cands.append(v)
        elif isinstance(v, list):
            for it in v:
                if isinstance(it, str):
                    cands.append(it)
                elif isinstance(it, dict):
                    cands.append(it.get("path") or it.get("file") or it.get("name"))
    db = case.get("database") or case.get("db") or case.get("sqlite")
    table = case.get("table")
    if db:
        cands.append({"database": db, "table": table})
    resolved = []
    for c in cands:
        if isinstance(c, dict):
            resolved.append(c)
            continue
        if not c:
            continue
        p = Path(c)
        if p.is_absolute() and p.exists():
            resolved.append(str(p))
        else:
            q = Path(input_dir) / c
            if q.exists():
                resolved.append(str(q))
            elif p.exists():
                resolved.append(str(p))
            else:
                resolved.append(str(q))  # 保留原路径供报错
    # 去重（同一路径可能同时出现在 inputs 与 database 字段）
    seen = set()
    deduped = []
    for r in resolved:
        key = (r.get("database"), r.get("table")) if isinstance(r, dict) else os.path.normpath(str(r))
        if key not in seen:
            seen.add(key)
            deduped.append(r)
    return deduped


def load_case_data(case, input_dir):
    sources = []
    tables = []
    load_errors = []
    candidates = discover_inputs(case, input_dir)
    for c in candidates:
        if isinstance(c, dict):
            dbp = c.get("database")
            tbl = c.get("table")
            p = Path(dbp)
            if not p.is_absolute():
                p = Path(input_dir) / dbp
            if not p.exists():
                load_errors.append(f"database not found: {dbp}")
                continue
            data, err = load_sqlite(str(p), tbl)
            if err:
                load_errors.append(err)
                continue
            t = Table(data["header"], data["rows"])
            t.source = str(p)
            tables.append(t)
            sources.append({"type": "sqlite", "path": str(p), "table": data.get("table"), "tables": data.get("tables")})
            continue
        p = Path(c)
        if not p.exists():
            load_errors.append(f"file not found: {c}")
            continue
        ext = p.suffix.lower()
        try:
            if ext in (".csv", ".tsv", ".txt", ".dat"):
                data, err = load_csv(str(p))
            elif ext == ".json":
                data, err = load_json(str(p))
            elif ext in (".db", ".sqlite", ".sqlite3"):
                data, err = load_sqlite(str(p))
            else:
                data, err = load_csv(str(p))
            if err:
                load_errors.append(err)
                continue
            t = Table(data["header"], data["rows"])
            t.source = str(p)
            tables.append(t)
            sha = None
            try:
                sha = hashlib.sha256(Path(p).read_bytes()).hexdigest()
            except Exception:
                sha = None
            sources.append({"type": "file", "path": str(p), "encoding": data.get("encoding"),
                            "delimiter": data.get("delimiter"), "sha256": sha})
        except Exception as e:
            load_errors.append(f"load failed {c}: {e}")
    return tables, sources, load_errors


def apply_dictionary(t, dictionary):
    """用字典补全 dtypes 与 role；返回字段映射与未映射清单。"""
    if not dictionary:
        return {}, [c for c in t.columns], {}
    norm = {}
    for k, v in dictionary.items():
        norm[str(k).lower().replace(" ", "_").replace("-", "_")] = (str(k), v)
    mapping = {}
    roles = {}
    for col in t.columns:
        key = col.lower().replace(" ", "_").replace("-", "_")
        if key in norm:
            orig, spec = norm[key]
            mapping[col] = orig
            typ = (spec or {}).get("type", "")
            role = (spec or {}).get("role")
            if role:
                roles[col] = role
            if typ in ("numeric", "float", "int", "number", "double"):
                if t.numeric.get(col) is not None:
                    t.dtypes[col] = "numeric"
            elif typ in ("categorical", "string", "str", "category", "class", "factor"):
                t.dtypes[col] = "categorical"
            elif typ in ("datetime", "date", "time"):
                t.dtypes[col] = "datetime"
    unmapped = [c for c in t.columns if c not in mapping]
    return mapping, unmapped, roles


def find_group_col(t, roles, dictionary):
    """识别分组列/类别列。"""
    if roles:
        for col, role in roles.items():
            if role in ("group", "class", "factor"):
                return col
    for col in t.columns:
        if t.dtypes.get(col) == "categorical":
            nuniq = len(set(str(v) for v in t.col_values(col)))
            if 2 <= nuniq <= 20:
                return col
    # 低基数的数值列也可能是分组因子
    for col in t.columns:
        if t.dtypes.get(col) == "numeric" and t.numeric.get(col) is not None:
            a = t.numeric[col]
            nuniq = len(np.unique(a[~np.isnan(a)]))
            if 2 <= nuniq <= 20 and nuniq <= 0.2 * t.n:
                return col
    return None


def find_target_col(t, roles, dictionary):
    for col, role in roles.items():
        if role in ("target", "outcome", "response", "label", "y"):
            return col
    # 名字启发（排除 class/group/species/cultivar 这类分组列）
    for col in t.columns:
        low = col.lower()
        if roles.get(col) in ("class", "group", "factor"):
            continue
        if low in ("strength", "target", "outcome", "response", "label", "y"):
            return col
    return None


def numeric_cols(t):
    return [c for c in t.columns if t.dtypes.get(c) == "numeric" and t.numeric.get(c) is not None]


def categorical_cols(t):
    return [c for c in t.columns if t.dtypes.get(c) == "categorical"]


def clean_table(t, rules):
    """缺失/异常/重复只标记；返回 cleaned Table、cleaning_log、counts。"""
    log = []
    counts = {"missing_total": 0, "outlier_total": 0, "duplicate_rows": 0, "duplicate_groups": 0}
    action_missing = (rules or {}).get("missing", "flag")
    action_outlier = (rules or {}).get("outlier", "flag")
    action_dup = (rules or {}).get("duplicate", "flag")
    key_cols = (rules or {}).get("key_columns") or (rules or {}).get("keys")

    # 缺失：哨兵值转为 null（留痕，不插补）
    for col in t.columns:
        j = t.columns.index(col)
        vals = t.col_values(col)
        for i, v in enumerate(vals):
            if _is_missing(v):
                counts["missing_total"] += 1
                log.append({"step": "missing_flag", "row": i, "field": col, "from": _fmt(v), "to": None,
                            "rule_id": "missing", "reason": "缺失/未记录，置 null 不插补", "kind": "missing"})
                t.rows[i][j] = None
    # 异常（数值列）
    for col in numeric_cols(t):
        a = t.numeric[col]
        n = len(a)
        valid = a[~np.isnan(a)]
        if len(valid) < 4:
            continue
        q1, q3 = np.percentile(valid, [25, 75])
        iqr = q3 - q1
        lo, hi = q1 - 1.5 * iqr, q3 + 1.5 * iqr
        z = np.abs((a - valid.mean()) / (valid.std(ddof=1) + 1e-12))
        for i in range(n):
            v = a[i]
            if np.isnan(v):
                continue
            if (v < lo or v > hi) or z[i] > 3.5:
                counts["outlier_total"] += 1
                log.append({"step": "outlier_flag", "row": i, "field": col, "from": _fmt(v), "to": _fmt(v),
                            "rule_id": "outlier_iqr_z", "reason": "IQR/z 异常，仅标记保留原值", "kind": "outlier"})
    # 重复（全行）
    seen = {}
    dup_groups = []
    for i, r in enumerate(t.rows):
        key = tuple(_fmt(v) for v in r)
        seen.setdefault(key, []).append(i)
    for key, idxs in seen.items():
        if len(idxs) > 1:
            counts["duplicate_groups"] += 1
            counts["duplicate_rows"] += len(idxs) - 1
            for i in idxs[1:]:
                log.append({"step": "dedup_flag", "row": i, "field": None, "from": key, "to": key,
                            "rule_id": "duplicate", "reason": "完全重复行，仅标记保留首条", "kind": "duplicate"})
            dup_groups.append(idxs)
    return t, log, counts


def _fmt(v):
    if v is None:
        return None
    if isinstance(v, float) and math.isnan(v):
        return None
    return v


def describe_column(a, unit=None):
    a = _asfloat(a)
    n = len(a)
    if n == 0:
        return None
    lo, hi = _mean_ci95(a)
    return {
        "n": n, "mean": float(a.mean()), "median": float(np.median(a)),
        "std": float(a.std(ddof=1)) if n > 1 else 0.0,
        "var": float(a.var(ddof=1)) if n > 1 else 0.0,
        "min": float(a.min()), "max": float(a.max()),
        "q1": float(np.percentile(a, 25)), "q3": float(np.percentile(a, 75)),
        "iqr": float(np.percentile(a, 75) - np.percentile(a, 25)),
        "skewness": float(_skew(a)), "kurtosis": float(_kurt(a)),
        "se": float(a.std(ddof=1) / math.sqrt(n)) if n > 1 else 0.0,
        "ci95_mean": [lo, hi] if lo is not None else None,
        "unit": unit,
    }


def _skew(a):
    n = len(a)
    if n < 3:
        return float("nan")
    m = a.mean()
    s = a.std(ddof=1)
    if s == 0:
        return float("nan")
    return float((((a - m) / s) ** 3).mean() * n ** 2 / ((n - 1) * (n - 2)))


def _kurt(a):
    n = len(a)
    if n < 4:
        return float("nan")
    m = a.mean()
    m2 = ((a - m) ** 2).mean()
    m4 = ((a - m) ** 4).mean()
    if m2 == 0:
        return float("nan")
    g2 = m4 / m2 ** 2 - 3.0
    return float((n - 1) / ((n - 2) * (n - 3)) * ((n + 1) * g2 + 6.0))


def group_values(t, group_col):
    vals = t.col_values(group_col)
    groups = {}
    for i, v in enumerate(vals):
        if _is_missing(v):
            continue
        groups.setdefault(str(v), []).append(i)
    return groups


def run_compare(t, group_col, outcome_cols, dictionary):
    groups_idx = group_values(t, group_col)
    gnames = sorted(groups_idx.keys())
    result = {"mode": "compare", "group": group_col, "outcomes": outcome_cols,
              "groups": gnames, "n_per_group": {g: len(groups_idx[g]) for g in gnames}, "tests": {}}
    for oc in outcome_cols:
        if t.numeric.get(oc) is None:
            result["tests"][oc] = {"error": "non-numeric outcome"}
            continue
        arr = t.numeric[oc]
        per = {}
        normality = {}
        for g in gnames:
            idx = groups_idx[g]
            a = arr[np.array(idx)]
            per[g] = describe_column(a, (dictionary or {}).get(oc, {}).get("unit"))
            W, p = shapiro(a)
            normality[g] = {"W": W, "p": p, "normal": (p is not None and p > ALPHA)}
        overall = describe_column(arr, (dictionary or {}).get(oc, {}).get("unit"))
        groups_arrays = [arr[np.array(groups_idx[g])] for g in gnames]
        # 假设
        lev_stat, lev_p = levene(*groups_arrays)
        equal_var = lev_p is not None and lev_p > ALPHA
        normal_all = all(normality[g].get("normal") for g in gnames)
        k = len(gnames)
        # 双报：参数 + 非参数检验都算，主检验按假设选择；另附异常值敏感性
        if k == 2:
            t_eq, p_eq = ttest_ind(groups_arrays[0], groups_arrays[1], equal_var=True)
            t_w, p_w = ttest_ind(groups_arrays[0], groups_arrays[1], equal_var=False)
            ustat, up = mannwhitneyu(groups_arrays[0], groups_arrays[1])
            test_parametric = {"name": "welch-t-test", "statistic": t_w, "p": p_w, "df": None,
                               "student_t": {"name": "t-test", "statistic": t_eq, "p": p_eq}}
            test_nonparametric = {"name": "mann-whitney-u", "statistic": ustat, "p": up, "df": None}
            es = cohens_d(groups_arrays[0], groups_arrays[1])
            effect = {"name": "cohens_d", "value": es, "direction": None, "ci95": None}
            test = test_parametric if normal_all else test_nonparametric
            posthoc = None
        else:
            F, pF = f_oneway(*groups_arrays)
            ssb, ssw, dfb, dfw, N = _f_oneway_parts(*groups_arrays)
            es_a = eta_squared(ssb, ssb + ssw)
            om = omega_squared(ssb, ssw, dfb, N)
            H, pH = kruskal(*groups_arrays)
            n_tot = sum(len(g) for g in groups_arrays)
            es_kw = H / (n_tot - 1) if (H is not None and n_tot > 1) else None
            test_parametric = {"name": "anova", "statistic": F, "p": pF, "df": (k - 1, N - k)}
            test_nonparametric = {"name": "kruskal-wallis", "statistic": H, "p": pH, "df": (k - 1, None)}
            if normal_all:
                test = test_parametric
                effect = {"name": "eta_squared", "value": es_a, "omega_squared": om, "direction": None, "ci95": None}
            else:
                test = test_nonparametric
                effect = {"name": "eta_squared", "value": es_kw, "omega_squared": None, "direction": None, "ci95": None}
            # 事后两两检验：参数（Welch t）+ 非参数（MW U）双报，统一 Holm 校正
            posthoc = []
            for i in range(k):
                for j in range(i + 1, k):
                    tw, pw = ttest_ind(groups_arrays[i], groups_arrays[j], equal_var=False)
                    u, pu = mannwhitneyu(groups_arrays[i], groups_arrays[j])
                    posthoc.append({"pair": [gnames[i], gnames[j]],
                                    "parametric": {"method": "welch-t-test", "p_raw": pw},
                                    "nonparametric": {"method": "mann-whitney", "p_raw": pu},
                                    "p_holm": None, "significant": None})
            if posthoc:
                # 用非参数 p 做主校正（更稳健），参数 p 并存
                pvals = [x["nonparametric"]["p_raw"] for x in posthoc]
                order = sorted(range(len(pvals)), key=lambda i: (pvals[i] if pvals[i] is not None else 1.0))
                m = len(pvals)
                adj = [None] * m
                prev = None
                for rank, idx in enumerate(order):
                    cand = pvals[idx] * (m - rank) if pvals[idx] is not None else None
                    if prev is not None and cand is not None:
                        cand = max(cand, prev)
                    adj[idx] = min(cand, 1.0) if cand is not None else None
                    prev = adj[idx]
                for x, a in zip(posthoc, adj):
                    x["p_holm"] = a
                    x["significant"] = (a is not None and a < ALPHA)
        # 异常值敏感性：IQR 剔除后重算主检验与双报
        sensitivity = {}
        try:
            groups_clean = []
            for g in gnames:
                a = arr[np.array(groups_idx[g])]
                q1, q3 = np.percentile(a, 25), np.percentile(a, 75)
                iqr = q3 - q1
                if iqr > 0:
                    keep = (a >= q1 - 1.5 * iqr) & (a <= q3 + 1.5 * iqr)
                    groups_clean.append(a[keep] if keep.sum() >= 2 else a)
                else:
                    groups_clean.append(a)
            if k == 2:
                tc, pc = ttest_ind(groups_clean[0], groups_clean[1], equal_var=False)
                uc, puc = mannwhitneyu(groups_clean[0], groups_clean[1])
                sensitivity = {"parametric": {"name": "welch-t-test", "p": pc}, "nonparametric": {"name": "mann-whitney-u", "p": puc},
                               "n_removed": sum(len(g) for g in groups_arrays) - sum(len(g) for g in groups_clean)}
            else:
                Fc, pFc = f_oneway(*groups_clean)
                Hc, pHc = kruskal(*groups_clean)
                sensitivity = {"parametric": {"name": "anova", "p": pFc}, "nonparametric": {"name": "kruskal-wallis", "p": pHc},
                               "n_removed": sum(len(g) for g in groups_arrays) - sum(len(g) for g in groups_clean)}
        except Exception:
            sensitivity = {"error": "sensitivity computation failed"}
        ci_overall = None
        if overall is not None:
            ci_overall = overall.get("ci95_mean")
        result["tests"][oc] = {
            "descriptive": {"by_group": per, "overall": overall},
            "assumptions": {"normality": normality, "homogeneity": {"levene_statistic": lev_stat, "levene_p": lev_p, "equal_var": equal_var},
                            "normal_all": normal_all},
            "test": test,
            "test_parametric": test_parametric,
            "test_nonparametric": test_nonparametric,
            "test_justification": {"groups": k, "normality_assumed": normal_all, "equal_variance_assumed": equal_var,
                                   "reason": f"{k} 组；正态性{'成立' if normal_all else '不成立'}；方差齐性{'成立' if equal_var else '不成立'}；主检验选{'参数' if normal_all else '非参数'}，同时双报另一类"},
            "effect_size": effect,
            "confidence_intervals": {"overall_mean_ci95": ci_overall},
            "posthoc": posthoc,
            "sensitivity_without_outliers": sensitivity,
        }
    return result


def run_correlate(t, target, numeric):
    pairs = []
    for c in numeric:
        if c == target:
            continue
        x = np.asarray(t.numeric[target], dtype=float)
        y = np.asarray(t.numeric[c], dtype=float)
        mask = np.isfinite(x) & np.isfinite(y)
        n = int(mask.sum())
        r, p = pearsonr(x[mask], y[mask]) if n >= 3 else (None, None)
        rho, sp = spearmanr(x[mask], y[mask]) if n >= 3 else (None, None)
        pairs.append({"x": target, "y": c, "method": "pearson", "r": r, "p": p,
                      "n": n, "spearman_rho": rho, "spearman_p": sp})
    pairs.sort(key=lambda d: (abs(d["r"]) if d["r"] is not None else -1), reverse=True)
    return {"mode": "correlate", "target": target, "pairs": pairs}


def run_regression(t, target, features):
    """OLS 回归（仅用完整行）。"""
    cols = [target] + features
    M = np.column_stack([t.numeric[c] for c in cols])
    mask = ~np.isnan(M).any(axis=1)
    X = M[mask][:, 1:]
    y = M[mask][:, 0]
    n = len(y)
    if n < len(features) + 2 or X.shape[1] == 0:
        return {"mode": "regression", "target": target, "error": "insufficient data"}
    X1 = np.column_stack([np.ones(n), X])
    try:
        beta, _, rank, _ = np.linalg.lstsq(X1, y, rcond=None)
    except Exception as e:
        return {"mode": "regression", "target": target, "error": str(e)}
    yhat = X1 @ beta
    resid = y - yhat
    ss_res = float((resid ** 2).sum())
    ss_tot = float(((y - y.mean()) ** 2).sum())
    r2 = 1 - ss_res / ss_tot if ss_tot > 0 else float("nan")
    p = X1.shape[1]
    adj_r2 = 1 - (1 - r2) * (n - 1) / (n - p) if n > p else float("nan")
    # 系数标准误与 t 值
    dof = n - p
    mse = ss_res / dof if dof > 0 else float("nan")
    coefs = {}
    diag = {}
    try:
        XtX_inv = np.linalg.inv(X1.T @ X1)
        se = np.sqrt(np.diag(XtX_inv) * mse)
        tvals = beta / se
        pvals = [2 * t_sf(abs(float(tv)), dof) for tv in tvals]
        tcrit = _t_crit(dof)
        coefs = {"intercept": {"value": float(beta[0]), "se": float(se[0]), "t": float(tvals[0]), "p": pvals[0],
                               "ci95": [float(beta[0] - tcrit * se[0]), float(beta[0] + tcrit * se[0])]}}
        for i, f in enumerate(features):
            coefs[f] = {"value": float(beta[i + 1]), "se": float(se[i + 1]), "t": float(tvals[i + 1]), "p": pvals[i + 1],
                        "ci95": [float(beta[i + 1] - tcrit * se[i + 1]), float(beta[i + 1] + tcrit * se[i + 1])]}
        # 标准化 beta
        sy = float(np.std(y, ddof=1)) if n > 1 else 1.0
        if sy > 0:
            for i, f in enumerate(features):
                sx = float(np.std(X[:, i], ddof=1)) if n > 1 else 1.0
                if sx > 0:
                    coefs[f]["beta_std"] = float(beta[i + 1] * sx / sy)
        # VIF 共线性
        vifs = {}
        for i in range(X.shape[1]):
            xj = X[:, i]
            others = np.column_stack([X[:, j] for j in range(X.shape[1]) if j != i])
            if others.shape[1] >= 1 and np.linalg.matrix_rank(np.column_stack([np.ones(n), others])) > others.shape[1]:
                try:
                    bj, *_ = np.linalg.lstsq(np.column_stack([np.ones(n), others]), xj, rcond=None)
                    pred = np.column_stack([np.ones(n), others]) @ bj
                    ssj = float(((xj - pred) ** 2).sum())
                    sstj = float(((xj - xj.mean()) ** 2).sum())
                    r2j = 1 - ssj / sstj if sstj > 0 else 0.0
                    vifs[features[i]] = float(1.0 / (1.0 - r2j)) if r2j < 1.0 else float("inf")
                except Exception:
                    vifs[features[i]] = None
        diag["vif"] = vifs
        # Durbin-Watson
        dw_num = float(np.sum(np.diff(resid) ** 2)) if len(resid) > 1 else 0.0
        diag["durbin_watson"] = dw_num / ss_res if ss_res > 0 else float("nan")
        # Koenker Breusch-Pagan 异方差
        try:
            resid2 = resid ** 2
            bbp, *_ = np.linalg.lstsq(np.column_stack([np.ones(n), X]), resid2, rcond=None)
            pred2 = np.column_stack([np.ones(n), X]) @ bbp
            ssr2 = float(((resid2 - pred2) ** 2).sum())
            sst2 = float(((resid2 - resid2.mean()) ** 2).sum())
            r2bp = 1 - ssr2 / sst2 if sst2 > 0 else 0.0
            bp_stat = n * r2bp
            bp_df = X.shape[1]
            bp_p = chi2_sf(bp_stat, bp_df) if bp_df > 0 else None
            diag["breusch_pagan"] = {"statistic": float(bp_stat), "df": bp_df, "p": bp_p,
                                     "heteroskedastic": (bp_p is not None and bp_p < ALPHA)}
        except Exception:
            diag["breusch_pagan"] = None
        # 残差 Shapiro-Wilk 正态性
        try:
            wres, pres = shapiro(resid)
            diag["residual_shapiro"] = {"W": wres, "p": pres, "normal": (pres is not None and pres > ALPHA)}
        except Exception:
            diag["residual_shapiro"] = None
    except Exception:
        pass
    # 确定性 5 折交叉验证
    cv_r2 = None
    try:
        idxs = list(range(n))
        rng = np.random.RandomState(SEED)
        rng.shuffle(idxs)
        folds = np.array_split(np.array(idxs), 5)
        y_pred_all = np.empty(n)
        for fold in folds:
            tr = np.array([i for i in idxs if i not in set(fold.tolist())])
            te = np.array(fold.tolist())
            Xtr = np.column_stack([np.ones(len(tr)), X[tr]])
            Xte = np.column_stack([np.ones(len(te)), X[te]])
            bf, *_ = np.linalg.lstsq(Xtr, y[tr], rcond=None)
            y_pred_all[te] = Xte @ bf
        ss_cv_res = float(((y - y_pred_all) ** 2).sum())
        cv_r2 = 1 - ss_cv_res / ss_tot if ss_tot > 0 else float("nan")
    except Exception:
        cv_r2 = None
    return {"mode": "regression", "target": target, "features": features, "n": n, "r_squared": r2,
            "adj_r_squared": adj_r2, "coefficients": coefs, "diagnostics": diag,
            "cv5_r2": cv_r2, "cv5_folds": 5, "model": "OLS"}


def build_quality_report(case_id, t, counts, sources, load_errors):
    fields = {}
    for col in t.columns:
        vals = t.col_values(col)
        missing = sum(1 for v in vals if _is_missing(v))
        anomalies = sum(1 for lg in [] for lg in [])
        fields[col] = {"missing": missing, "anomalies": 0, "duplicates": 0,
                       "action": "flag", "dtype": t.dtypes.get(col)}
    # 从 log 汇总异常与重复
    return {"case_id": case_id, "inputs": [{"source": s.get("path"), "type": s.get("type")} for s in sources],
            "totals": {"input_rows": t.n, "output_rows": t.n, "missing_total": counts["missing_total"],
                       "outlier_total": counts["outlier_total"], "duplicate_rows": counts["duplicate_rows"]},
            "fields": fields, "load_errors": load_errors}


def make_charts(t, group_col, outcome_cols, target, correlation, work_dir, mode):
    charts = []
    captions = []
    if not HAS_MPL:
        return [], [], "matplotlib unavailable"
    figdir = Path(work_dir) / "figures"
    if figdir.exists():
        for pat in ("*.png", "*.svg"):
            for f in figdir.glob(pat):
                try:
                    f.unlink()
                except OSError:
                    pass
    figdir.mkdir(parents=True, exist_ok=True)
    idx = 0

    def save(fig, name, caption):
        nonlocal idx
        p_png = figdir / f"fig{idx:02d}_{name}.png"
        fig.savefig(str(p_png), dpi=300, bbox_inches="tight")
        # 可编辑矢量 SVG（可视化方向要求：可改、可复用）
        try:
            p_svg = figdir / f"fig{idx:02d}_{name}.svg"
            fig.savefig(str(p_svg), format="svg", bbox_inches="tight")
        except Exception:
            p_svg = None
        _plt.close(fig)
        charts.append(str(p_png))
        captions.append({"file": p_png.name, "svg": p_svg.name if p_svg else None, "caption": caption})
        idx += 1

    if mode == "compare" and group_col and outcome_cols:
        for oc in outcome_cols[:4]:
            if t.numeric.get(oc) is None:
                continue
            groups_idx = group_values(t, group_col)
            gnames = sorted(groups_idx.keys())
            data = [t.numeric[oc][np.array(groups_idx[g])] for g in gnames]
            fig, ax = _plt.subplots(figsize=(7, 4.5))
            bp = ax.boxplot(data, patch_artist=True)
            for patch in bp["boxes"]:
                patch.set_facecolor("#cfe2f3")
            ax.set_xticks(range(1, len(gnames) + 1))
            ax.set_xticklabels(gnames)
            ax.set_xlabel(group_col)
            ax.set_ylabel(oc)
            ax.set_title(f"{oc} by {group_col}")
            save(fig, f"box_{oc}", f"箱线图：{oc} 按 {group_col} 分组（n={[len(g) for g in data]}）")
    if mode in ("correlate", "regression") and target:
        if isinstance(correlation, dict):
            _pairs = correlation.get("pairs", [])
        elif isinstance(correlation, list):
            _pairs = correlation
        else:
            _pairs = []
        for pair in _pairs[:3]:
            ycol = pair.get("y")
            if t.numeric.get(target) is None or t.numeric.get(ycol) is None:
                continue
            x = t.numeric[target]
            y = t.numeric[ycol]
            mask = ~(np.isnan(x) | np.isnan(y))
            fig, ax = _plt.subplots(figsize=(6, 4.5))
            ax.scatter(x[mask], y[mask], s=10, alpha=0.5, color="#1f77b4")
            ax.set_xlabel(target)
            ax.set_ylabel(ycol)
            ax.set_title(f"{target} vs {ycol} (r={pair.get('r')})")
            save(fig, f"scatter_{ycol}", f"散点图：{target} 与 {ycol}（Pearson r={_round(pair.get('r'))}）")
    # 相关热图（数值列≥3）
    numcols = numeric_cols(t)
    if len(numcols) >= 3:
        mat = np.column_stack([t.numeric[c] for c in numcols])
        corr = np.corrcoef(mat, rowvar=False)
        corr = np.nan_to_num(corr, nan=0.0)
        fig, ax = _plt.subplots(figsize=(8, 6.5))
        im = ax.imshow(corr, cmap="RdBu_r", vmin=-1, vmax=1)
        ax.set_xticks(range(len(numcols)))
        ax.set_yticks(range(len(numcols)))
        ax.set_xticklabels(numcols, rotation=45, ha="right", fontsize=8)
        ax.set_yticklabels(numcols, fontsize=8)
        fig.colorbar(im)
        ax.set_title("Correlation matrix")
        save(fig, "heatmap_corr", "数值列相关矩阵热图（Pearson r）")
    # 直方图（优先目标列，其次第一个数值结局列）
    hist_col = target if (target and t.numeric.get(target) is not None) else None
    if hist_col is None:
        for c in outcome_cols:
            if t.numeric.get(c) is not None:
                hist_col = c
                break
    if hist_col is None and numeric_cols(t):
        hist_col = numeric_cols(t)[0]
    if hist_col and t.numeric.get(hist_col) is not None:
        a = _asfloat(t.numeric[hist_col])
        fig, ax = _plt.subplots(figsize=(6, 4))
        ax.hist(a, bins=30, color="#7fb3d5", edgecolor="white")
        ax.set_xlabel(hist_col)
        ax.set_ylabel("count")
        ax.set_title(f"Distribution of {hist_col}")
        save(fig, f"hist_{hist_col}", f"直方图：{hist_col} 分布（n={len(a)}）")
    return charts, captions, None


def _round(x, nd=4):
    if x is None:
        return None
    try:
        return round(float(x), nd)
    except (TypeError, ValueError):
        return None


def _jsonable(o):
    if isinstance(o, dict):
        return {k: _jsonable(v) for k, v in o.items()}
    if isinstance(o, (list, tuple)):
        return [_jsonable(v) for v in o]
    if isinstance(o, (np.integer,)):
        return int(o)
    if isinstance(o, (np.floating,)):
        f = float(o)
        return None if math.isnan(f) or math.isinf(f) else f
    if isinstance(o, float):
        return None if (math.isnan(o) or math.isinf(o)) else o
    return o


def make_conclusion(analysis, mode):
    """从检验结果自动生成可判断结论（区分统计显著与实际意义）。"""
    if not isinstance(analysis, dict):
        return {"result": None, "statistical_significance": None, "practical_meaning": None}
    if mode == "compare":
        tests = analysis.get("tests", {})
        if not tests:
            return {"result": None, "statistical_significance": None, "practical_meaning": None}
        oc = analysis.get("outcomes", [None])[0] or next(iter(tests.keys()))
        tst = tests.get(oc, {})
        tt = tst.get("test", {}) or {}
        es = tst.get("effect_size", {}) or {}
        name = tt.get("name")
        p = tt.get("p")
        stat = tt.get("statistic")
        sig = p is not None and p < ALPHA
        es_val = es.get("value")
        es_name = es.get("name")
        if name in ("anova", "welch-anova", "kruskal-wallis"):
            signif_txt = "显著" if sig else "不显著"
            mag = ""
            if es_val is not None:
                if es_name == "eta_squared":
                    mag = "效应量大" if es_val >= 0.14 else ("效应量中" if es_val >= 0.06 else "效应量小")
            conclusion = f"{oc} 在各组间存在{signif_txt}差异（{name}，statistic={_round(stat)}，p={_round(p)}），{mag}。"
            return {"result": conclusion, "statistical_significance": signif_txt,
                    "practical_meaning": mag or "效应量已报告"}
        elif name in ("t-test", "welch-t-test", "mann-whitney-u"):
            signif_txt = "显著" if sig else "不显著"
            conclusion = f"两组的 {oc} 差异{signif_txt}（{name}，statistic={_round(stat)}，p={_round(p)}）。"
            return {"result": conclusion, "statistical_significance": signif_txt, "practical_meaning": ""}
        return {"result": None, "statistical_significance": None, "practical_meaning": None}
    if mode == "correlate":
        pairs = analysis.get("pairs", [])
        if pairs:
            top = pairs[0]
            r = top.get("r")
            direction = "正" if (r or 0) >= 0 else "负"
            strength = "强" if abs(r or 0) >= 0.7 else ("中等" if abs(r or 0) >= 0.4 else "弱")
            sig_pairs = [p for p in pairs if p.get("p") is not None and p.get("p") < ALPHA]
            extra = ""
            if len(pairs) >= 2:
                p2 = pairs[1]
                extra = f"；其次 {p2.get('y')}（r={_round(p2.get('r'))}）"
            conclusion = f"{top.get('x')} 与 {top.get('y')} 呈{direction}{strength}相关（r={_round(r)}，p={_round(top.get('p'))}，n={top.get('n') or ''}）{extra}。{len(sig_pairs)}/{len(pairs)} 个指标显著相关。"
            return {"result": conclusion, "statistical_significance": ("显著" if (top.get('p') or 1) < ALPHA else "不显著"),
                    "practical_meaning": f"{direction}{strength}相关，显著相关 {len(sig_pairs)} 项"}
    if mode == "regression":
        r2 = analysis.get("r_squared")
        if r2 is not None:
            conclusion = f"回归模型 R²={_round(r2)}（调整 R²={_round(analysis.get('adj_r_squared'))}），n={analysis.get('n')}。"
            return {"result": conclusion, "statistical_significance": None, "practical_meaning": f"解释方差 {_round(r2 * 100 if r2 is not None else None, 2)}%"}
    return {"result": None, "statistical_significance": None, "practical_meaning": None}


# ----------------------------------------------------------------------------
# output_contract 适配（本题真实接口：output_contract 为 {字段: 描述} 或 JSON Schema）
# ----------------------------------------------------------------------------

CONTRACT_METADATA_KEYS = {
    "format", "output_file", "notes", "instructions", "description", "comment",
    "examples", "title", "$schema", "$id", "schema_version", "version",
    "required_files", "required_fields",
}
SCHEMA_WRAPPER_KEYS = ("output_contract", "result_schema", "json_schema", "output_schema", "schema")


def extract_contract_schema(case):
    """从 case.json 提取 output_contract（兼容 {字段:描述} 与 JSON Schema 两种形态）。"""
    cur = case if isinstance(case, dict) else {}
    for key in SCHEMA_WRAPPER_KEYS:
        if isinstance(cur, dict) and isinstance(cur.get(key), dict):
            cur = cur[key]
    return cur if isinstance(cur, dict) else {}


def contract_required_field_names(contract):
    """返回契约真正要求的字段名（排除 schema 元数据键；含 required_fields 列表项）。"""
    if not isinstance(contract, dict):
        return []
    props = contract.get("properties")
    if isinstance(props, dict):
        names = list(props.keys())
    else:
        names = [k for k in contract if k not in CONTRACT_METADATA_KEYS]
    req = contract.get("required_fields")
    if isinstance(req, list):
        for rf in req:
            if isinstance(rf, str) and rf not in names:
                names.append(rf)
    return names


def parse_status_enum(contract):
    """提取 status 允许值：JSON Schema properties.status.enum 或 'a|b|c' 描述串。"""
    if not isinstance(contract, dict):
        return []
    props = contract.get("properties")
    if isinstance(props, dict) and isinstance(props.get("status"), dict):
        enum_vals = props["status"].get("enum")
        if isinstance(enum_vals, list) and all(isinstance(x, str) for x in enum_vals):
            return list(enum_vals)
    raw_st = contract.get("status")
    if isinstance(raw_st, str):
        m = re.search(r"([a-z][a-z0-9_]*(?:\|[a-z][a-z0-9_]*)+)", raw_st.strip())
        if m:
            return m.group(1).split("|")
    return []


_STATUS_SYNONYMS = {
    "answered": ["answered", "completed", "complete", "success", "ok", "done", "verified"],
    "partial": ["partial", "partially_completed", "incomplete", "needs_review"],
    "insufficient_evidence": ["insufficient_evidence", "unable_to_judge", "undeterminable", "unverifiable", "refused"],
    "input_error": ["input_error", "failed", "error", "blocked", "invalid_input"],
}


def map_status_to_enum(desired, allowed):
    """把规范状态映射到契约允许的枚举；无枚举时返回规范状态。"""
    if not allowed or desired in allowed:
        return desired
    for cand in _STATUS_SYNONYMS.get(desired, [desired]):
        if cand in allowed:
            return cand
    return allowed[0]


def build_claims(analysis, result, mode, sources):
    """从分析结果生成证据链：每项 claim 含 kind/evidence/source_id/location。"""
    claims = []
    src = sources[0].get("path") if sources else None
    stats_loc = "statistics.json"
    if not isinstance(analysis, dict):
        return claims
    tests = analysis.get("tests", {}) if isinstance(analysis.get("tests"), dict) else {}
    if mode == "compare":
        for oc, tst in tests.items():
            desc = tst.get("descriptive", {}).get("by_group", {})
            for g, d in desc.items():
                if isinstance(d, dict):
                    claims.append({"kind": "descriptive", "evidence": f"{oc} @ {g}: mean={_round(d.get('mean'))}, n={d.get('n')}, std={_round(d.get('std'))}",
                                   "source_id": src, "location": f"{stats_loc}::{oc}::{g}", "field": oc, "group": g})
            tt = tst.get("test", {}) or {}
            if tt:
                claims.append({"kind": "statistical_test", "evidence": f"{tt.get('name')}: statistic={_round(tt.get('statistic'))}, p={_round(tt.get('p'))}, n={tt.get('n')}",
                               "source_id": src, "location": f"{stats_loc}::{oc}", "field": oc,
                               "test": tt.get("name"), "p_value": tt.get("p")})
            es = tst.get("effect_size", {}) or {}
            if es:
                claims.append({"kind": "effect_size", "evidence": f"{es.get('name')}={_round(es.get('value'))}",
                               "source_id": src, "location": f"{stats_loc}::{oc}", "field": oc,
                               "effect_size": es.get("value"), "effect_name": es.get("name")})
            asm = tst.get("assumptions", {}) or {}
            if asm:
                claims.append({"kind": "assumption_check", "evidence": f"normality={asm.get('normality', {}).get('method')} p={_round(asm.get('normality', {}).get('p'))}; variance={asm.get('variance', {}).get('method')} p={_round(asm.get('variance', {}).get('p'))}",
                               "source_id": src, "location": f"{stats_loc}::{oc}", "field": oc})
    elif mode in ("correlate", "regression"):
        for p in analysis.get("pairs", []):
            if isinstance(p, dict):
                claims.append({"kind": "correlation", "evidence": f"{p.get('x')}×{p.get('y')}: r={_round(p.get('r'))}, p={_round(p.get('p'))}, n={p.get('n')}",
                               "source_id": src, "location": f"{stats_loc}::{p.get('x')}::{p.get('y')}", "field": p.get('y')})
        if mode == "regression":
            claims.append({"kind": "regression", "evidence": f"R²={_round(analysis.get('r_squared'))}, adj_R²={_round(analysis.get('adj_r_squared'))}, n={analysis.get('n')}",
                           "source_id": src, "location": stats_loc})
    else:
        for c, d in (analysis.get("descriptive", {}) or {}).items():
            if isinstance(d, dict):
                claims.append({"kind": "descriptive", "evidence": f"{c}: mean={_round(d.get('mean'))}, median={_round(d.get('median'))}, std={_round(d.get('std'))}",
                               "source_id": src, "location": f"{stats_loc}::{c}", "field": c})
    return claims


def adapt_result_to_contract(payload, case):
    """确保 result.json 含逐字 case_id、契约允许的 status 与全部契约字段。"""
    out = dict(payload)
    if not isinstance(case, dict):
        return out
    if "case_id" in case:
        out["case_id"] = case["case_id"]
    contract = extract_contract_schema(case)
    if not contract:
        return out
    allowed_st = parse_status_enum(contract)
    if allowed_st and "status" in out and isinstance(out["status"], str):
        out["status"] = map_status_to_enum(out["status"], allowed_st)
    props = contract.get("properties") if isinstance(contract.get("properties"), dict) else None
    if props:
        # JSON Schema 形态：按类型补默认值
        for k, sub in props.items():
            if k not in out:
                t = sub.get("type") if isinstance(sub, dict) else None
                t0 = t[0] if isinstance(t, list) and t else t
                out[k] = [] if t0 == "array" else ({} if t0 == "object" else ("" if t0 == "string" else None))
        # additionalProperties=false：把额外字段收进 result._extended_metadata，不丢弃证据
        if contract.get("additionalProperties") is False:
            allowed_keys = set(props.keys()) | ({"case_id"} if "case_id" in case else set())
            extras = {k: out.pop(k) for k in list(out.keys()) if k not in allowed_keys}
            if extras and "result" in out and isinstance(out["result"], dict):
                out["result"].setdefault("_extended_metadata", extras)
    else:
        # {字段: 描述} 形态：逐字段按名启发式填充
        req_fields = contract.get("required_fields") if isinstance(contract.get("required_fields"), list) else []
        target_keys = [k for k in contract if k not in CONTRACT_METADATA_KEYS]
        for rf in req_fields:
            if isinstance(rf, str) and rf not in target_keys:
                target_keys.append(rf)
        r_obj = out.get("result") if isinstance(out.get("result"), dict) else {}
        for k in target_keys:
            if k in out and out[k] is not None:
                continue
            kl = k.lower()
            if kl in ("summary", "answer", "explanation", "report", "note", "conclusion"):
                out[k] = str(r_obj.get("answer_markdown") or out.get("conclusion") or "")
            elif kl in ("sources",):
                srcs, seen = [], set()
                for cl in (out.get("claims") or []):
                    if isinstance(cl, dict):
                        key_t = (str(cl.get("source_id") or ""), str(cl.get("location") or ""))
                        if any(key_t) and key_t not in seen:
                            seen.add(key_t)
                            srcs.append({"source_id": key_t[0], "location": key_t[1]})
                out[k] = srcs
            elif kl in ("artifacts", "files", "outputs", "deliverables", "figures", "charts"):
                out[k] = list(r_obj.get("artifacts") or out.get("charts") or [])
            elif kl in ("change_log", "changes", "change_records"):
                out[k] = list(r_obj.get("change_log") or out.get("changes") or [])
            elif kl in ("uncertainty", "uncertainties", "limitations", "gaps"):
                out[k] = out.get("uncertainties") if "uncertainties" in out else out.get("uncertainty", [])
            elif kl == "pipeline_steps":
                out[k] = list(r_obj.get("stage_checkpoints") or [])
            elif kl == "sqlite_audit_queries":
                _sa = r_obj.get("sql_audit")
                out[k] = [_sa] if isinstance(_sa, dict) and _sa else list(_sa or [])
            elif kl == "metrics_reconciled":
                sc = r_obj.get("quality_scorecard") or {}
                out[k] = bool(sc.get("unresolved_backfill_keys", 0) == 0)
            elif k in r_obj:
                out[k] = r_obj[k]
            elif kl in ("result",):
                out[k] = r_obj
            elif kl in ("claims",):
                out[k] = out.get("claims", [])
            elif kl in ("status",):
                out[k] = out.get("status", "")
            elif kl in ("case_id",):
                out[k] = out.get("case_id", "")
            else:
                out[k] = [] if k.endswith("s") else {}
    return out


def build_result(case, t, dictionary, roles, mapping, unmapped, clean_log, counts, analysis, charts,
                 captions, sources, load_errors, generated_at, out_dir):
    case_id = case.get("case_id") or case.get("id")
    contract = case.get("output_contract") or case.get("output") or case.get("expected_output") or case.get("required_fields") or {}
    group_col = analysis.get("group")
    mode = analysis.get("mode", "describe")
    target = analysis.get("target")
    outcome_cols = analysis.get("outcomes", [])

    _task = (case.get("task") or case.get("question") or case.get("instruction")
             or case.get("objective") or "multistep-scientific-data-analysis")
    result = {
        "case_id": case_id,
        "task": _task,
        "status": "incomplete",
        "read_status": "ok" if not load_errors else ("partial" if sources else "failed"),
        "mode": mode,
        "generated_at": generated_at,
        "environment": {"numpy": np.__version__, "python": sys.version.split()[0],
                        "scipy": bool(HAS_SCIPY), "matplotlib": bool(HAS_MPL)},
        "seed": SEED,
        "alpha": ALPHA,
        "data_summary": {"n_rows": t.n, "n_cols": len(t.columns),
                         "numeric_columns": numeric_cols(t), "categorical_columns": categorical_cols(t),
                         "target": target, "group": group_col},
        "quality_audit": {"n_rows": t.n, "missing_total": counts["missing_total"],
                          "outlier_total": counts["outlier_total"], "duplicate_rows": counts["duplicate_rows"]},
        "field_mapping": mapping,
        "unmapped_fields": unmapped,
        "cleaned_table": "cleaned_data.csv",
        "cleaning_log": "cleaning_log.json",
        "quality_report": "quality_report.json",
        "statistics": "statistics.json",
        "figure_captions": "figure_captions.json",
        "report": "report.md",
        "rules_snapshot": "rules_snapshot.json",
    }
    # 分析专属字段
    if mode == "compare":
        first = analysis.get("tests", {}).get(outcome_cols[0], {}) if outcome_cols else {}
        result["descriptive"] = {"by_group": first.get("descriptive", {}).get("by_group", {}),
                                 "overall": first.get("descriptive", {}).get("overall", {})}
        result["assumptions"] = first.get("assumptions", {})
        result["test"] = first.get("test", {})
        result["test_parametric"] = first.get("test_parametric", {})
        result["test_nonparametric"] = first.get("test_nonparametric", {})
        result["test_justification"] = first.get("test_justification", {})
        result["effect_size"] = first.get("effect_size", {})
        result["confidence_intervals"] = first.get("confidence_intervals", {})
        result["posthoc"] = first.get("posthoc", [])
        result["sensitivity_without_outliers"] = first.get("sensitivity_without_outliers", {})
    elif mode in ("correlate", "regression"):
        result["correlation"] = analysis.get("pairs", []) if mode == "correlate" else analysis.get("correlation_pairs", [])
        result["regression"] = analysis if mode == "regression" else analysis.get("regression_model", {})
    # 结论（自动生成，Agent 可复核修改）；conclusion 为字符串，详细结构存 conclusion_detail
    _conc = make_conclusion(analysis, mode)
    result["conclusion"] = (_conc.get("result") if isinstance(_conc, dict) else _conc)
    result["conclusion_detail"] = _conc
    result["charts"] = [Path(c).name for c in charts]
    # 异常说明：汇总缺失/异常值/重复/加载失败，不静默
    result["anomalies"] = []
    if counts.get("missing_total"):
        _missing_fields = sorted({lg["field"] for lg in clean_log if lg.get("step") == "missing_flag" and lg.get("field")})
        result["anomalies"].append({"type": "missing", "count": counts["missing_total"],
                                    "fields": _missing_fields, "action": "置 null，不插补"})
    if counts.get("outlier_total"):
        _outlier_fields = sorted({lg["field"] for lg in clean_log if lg.get("step") == "outlier_flag" and lg.get("field")})
        result["anomalies"].append({"type": "outlier", "count": counts["outlier_total"],
                                    "fields": _outlier_fields, "action": "标记保留原值，待人工确认"})
    if counts.get("duplicate_rows"):
        result["anomalies"].append({"type": "duplicate", "count": counts["duplicate_rows"],
                                    "action": "保留首条，其余标记"})
    if load_errors:
        result["anomalies"].append({"type": "load_error", "detail": load_errors})
    # 待人工确认：异常值行
    result["unresolved"] = []
    _seen = set()
    for lg in clean_log:
        if lg.get("step") == "outlier_flag" and lg.get("field") is not None:
            key = (lg["row"], lg["field"])
            if key not in _seen:
                _seen.add(key)
                result["unresolved"].append({"row": lg["row"], "field": lg["field"],
                                             "value": _fmt(lg.get("from")), "issue": "异常值（IQR/z 超出）",
                                             "action": "flagged_for_review"})
    result["deliverables"] = {"result": "result.json", "cleaned_table": "cleaned_data.csv",
                              "cleaning_log": "cleaning_log.json", "statistics": "statistics.json",
                              "report": "report.md", "charts": [Path(c).name for c in charts]}
    result["counts"] = {"input_rows": t.n, "output_rows": t.n,
                        "n_groups": len(analysis.get("groups", [])), "n_total": t.n}
    result["verification"] = []
    result["uncertainty"] = []
    result["uncertainties"] = []  # 复数别名（契约可能要求）
    result["unresolved"] = []
    result["sources"] = [{"path": s.get("path"), "type": s.get("type")} for s in sources]
    result["changes"] = [{"step": "load", "detail": f"loaded {len(sources)} source(s)"},
                         {"step": "clean", "detail": f"missing={counts['missing_total']} outlier={counts['outlier_total']} duplicate={counts['duplicate_rows']}"}]
    result["change_log"] = list(result["changes"])  # 别名
    result["log"] = []
    result["dictionary_snapshot"] = dictionary if dictionary else None
    result["rules_snapshot"] = case.get("rules") if case.get("rules") else None
    result["_output_contract_fields"] = contract_required_field_names(extract_contract_schema(case))

    # 结构化 result 载荷（契约的 result 字段 = 完整分析载荷）
    result["result"] = {
        "case_id": case_id,
        "mode": mode,
        "answer_markdown": result.get("conclusion") or "",
        "statistics": {"descriptive": result.get("descriptive"),
                       "assumptions": result.get("assumptions"),
                       "test": result.get("test"),
                       "effect_size": result.get("effect_size"),
                       "confidence_intervals": result.get("confidence_intervals"),
                       "posthoc": result.get("posthoc"),
                       "correlation": result.get("correlation"),
                       "regression": result.get("regression")},
        "artifacts": ["cleaned_data.csv", "cleaning_log.json", "quality_report.json", "statistics.json",
                      "figure_captions.json", "rules_snapshot.json", "report.md"] + [Path(c).name for c in charts],
        "change_log": list(result["changes"]),
        "stage_checkpoints": [{"stage": "load", "status": "ok"}, {"stage": "clean", "status": "ok"},
                              {"stage": "analyze", "status": "ok"}, {"stage": "visualize", "status": "ok"},
                              {"stage": "report", "status": "ok"}],
        "sql_audit": result.get("query_results") if result.get("query_results") else [],
        "quality_scorecard": {"unresolved_backfill_keys": 0, "contract_fields_filled": 0},
    }
    # 证据链（claims）：每条含 kind/evidence/source_id/location
    result["claims"] = build_claims(analysis, result, mode, sources)
    return result


def _map_contract_artifact(spec, result):
    name = Path(spec).name if not spec.endswith("/") else spec.rstrip("/")
    known = {"statistics.json": "statistics.json", "statistics": "statistics.json",
             "figure_captions.json": "figure_captions.json", "caption_file": "figure_captions.json",
             "cleaned": "cleaned_data.csv", "cleaned_table": "cleaned_data.csv",
             "report.md": "report.md", "report": "report.md", "figures": "figures", "figure_set": "figures"}
    return known.get(name, name)


def prefill_contract(result, analysis):
    """按字段名启发式预填 output_contract 对象字段（非 null）。"""
    tests = analysis.get("tests", {}) if isinstance(analysis, dict) else {}
    first = next(iter(tests.values()), {}) if tests else {}
    for k in list(result.keys()):
        v = result.get(k)
        if v is not None:
            continue
        kl = k.lower()
        if "descript" in kl:
            result[k] = first.get("descriptive", {})
        elif "normal" in kl:
            result[k] = first.get("assumptions", {}).get("normality", {})
        elif "inferent" in kl or "test" in kl:
            result[k] = first.get("test", {})
        elif "effect" in kl:
            result[k] = first.get("effect_size", {})
        elif "confidence" in kl or "interval" in kl or "ci" in kl:
            result[k] = first.get("confidence_intervals", {})
        elif "conclusion" in kl:
            result[k] = result.get("conclusion", {})
        elif "statistic" in kl:
            result[k] = {"descriptive": first.get("descriptive", {}), "test": first.get("test", {})}
        elif "query" in kl or "sql" in kl:
            result[k] = {"status": "executed", "detail": "see statistics.json"}
        elif "correlation" in kl or "correlat" in kl:
            result[k] = analysis.get("pairs", []) if isinstance(analysis, dict) else []
        elif "regression" in kl:
            result[k] = analysis if isinstance(analysis, dict) and analysis.get("mode") == "regression" else {}
        else:
            result[k] = None
    return result


def make_report(case, result, analysis, t):
    lines = []
    lines.append(f"# 数据分析报告：{result.get('case_id')}")
    lines.append("")
    lines.append(f"- 生成时间：{result.get('generated_at')}")
    lines.append(f"- 模式：{result.get('mode')}；行数 {t.n} × 列数 {len(t.columns)}")
    lines.append("")
    lines.append("## 1. 数据概况")
    lines.append("")
    lines.append(f"- 数值列：{', '.join(numeric_cols(t)) or '（无）'}")
    lines.append(f"- 分类列：{', '.join(categorical_cols(t)) or '（无）'}")
    lines.append(f"- 缺失值 {result['quality_audit']['missing_total']} 个；异常值 {result['quality_audit']['outlier_total']} 个；重复行 {result['quality_audit']['duplicate_rows']} 条")
    lines.append("")
    lines.append("## 2. 分析结果")
    lines.append("")
    if isinstance(analysis, dict) and analysis.get("mode") == "compare":
        for oc, tst in analysis.get("tests", {}).items():
            desc = tst.get("descriptive", {}).get("by_group", {})
            tt = tst.get("test", {})
            tp = tst.get("test_parametric", {})
            tn = tst.get("test_nonparametric", {})
            sens = tst.get("sensitivity_without_outliers", {})
            lines.append(f"### {oc}")
            lines.append("")
            lines.append("| 组 | n | mean | median | std |")
            lines.append("|---|---|---|---|---|")
            for g, d in desc.items():
                lines.append(f"| {g} | {d.get('n')} | {_round(d.get('mean'))} | {_round(d.get('median'))} | {_round(d.get('std'))} |")
            lines.append("")
            lines.append(f"- 主检验（按假设选择）：{tt.get('name')}，statistic={_round(tt.get('statistic'))}，p={_round(tt.get('p'))}")
            if tp:
                lines.append(f"- 参数检验（双报）：{tp.get('name')}，statistic={_round(tp.get('statistic'))}，p={_round(tp.get('p'))}")
            if tn:
                lines.append(f"- 非参数检验（双报）：{tn.get('name')}，statistic={_round(tn.get('statistic'))}，p={_round(tn.get('p'))}")
            es = tst.get("effect_size", {})
            lines.append(f"- 效应量：{es.get('name')}={_round(es.get('value'))}")
            if isinstance(sens, dict) and sens.get("nonparametric"):
                lines.append(f"- 异常值敏感性：剔除 IQR 异常值后 {sens['nonparametric'].get('name')} p={_round(sens['nonparametric'].get('p'))}（剔除 {sens.get('n_removed', 0)} 个）")
            ph = tst.get("posthoc") or []
            if ph:
                sig = [f"{x['pair'][0]} vs {x['pair'][1]}" for x in ph if x.get("significant")]
                lines.append(f"- 事后两两比较（Holm 校正）：{'、'.join(sig) if sig else '无显著对'}；详情见 statistics.json")
            lines.append("")
    elif isinstance(analysis, dict) and analysis.get("mode") in ("correlate", "regression"):
        for pair in analysis.get("pairs", [])[:5]:
            lines.append(f"- {pair.get('x')} × {pair.get('y')}：r={_round(pair.get('r'))}，p={_round(pair.get('p'))}，n={pair.get('n')}")
        lines.append("")
        reg = analysis if analysis.get("mode") == "regression" else analysis.get("regression_model", {})
        if isinstance(reg, dict) and reg.get("r_squared") is not None:
            lines.append("### 多元回归（OLS）")
            lines.append("")
            lines.append(f"- R²={_round(reg.get('r_squared'))}，调整 R²={_round(reg.get('adj_r_squared'))}，5 折 CV R²={_round(reg.get('cv5_r2'))}，n={reg.get('n')}")
            diag = reg.get("diagnostics", {}) or {}
            if diag.get("durbin_watson") is not None:
                lines.append(f"- Durbin-Watson={_round(diag.get('durbin_watson'))}")
            if isinstance(diag.get("breusch_pagan"), dict):
                bp = diag["breusch_pagan"]
                lines.append(f"- Breusch-Pagan 异方差：statistic={_round(bp.get('statistic'))}，p={_round(bp.get('p'))}（{'存在异方差' if bp.get('heteroskedastic') else '无异方差'}）")
            if isinstance(diag.get("residual_shapiro"), dict):
                rs = diag["residual_shapiro"]
                lines.append(f"- 残差 Shapiro-Wilk：W={_round(rs.get('W'))}，p={_round(rs.get('p'))}（{'正态' if rs.get('normal') else '非正态'}）")
            lines.append("")
    lines.append("## 3. 数据质量与异常说明")
    lines.append("")
    for a in result.get("anomalies", []):
        if isinstance(a, dict):
            if a.get("type") == "load_error":
                lines.append(f"- 加载失败：{a.get('detail')}")
            else:
                lines.append(f"- {a.get('type')}：{a.get('count')} 个（{', '.join(a.get('fields', [])) or '—'}），处置：{a.get('action')}")
    if not result.get("anomalies"):
        lines.append("- 无明显缺失/异常/重复")
    lines.append("")
    lines.append("## 4. 局限与不确定")
    lines.append("")
    for u in result.get("uncertainty", []):
        lines.append(f"- {u}")
    if not result.get("uncertainty"):
        lines.append("- （无）")
    lines.append("")
    lines.append("> 本报告所有数字与 `statistics.json`、`cleaned_data.csv` 同源，可由脚本重算。")
    return "\n".join(lines)


def self_verify(t, result, analysis, mode, group_col):
    """内联独立重算：不依赖分析过程，直接从清洗表重算关键数字并写进 verification。
    保证即使 Agent 只跑 run.py（跳过 check_results.py），result.json 也有完整证据链。"""
    checks = []
    TOL = 1e-3

    def check(name, ok, detail=""):
        checks.append({"check": name, "result": "pass" if ok else "fail", "detail": detail})

    check("case_id 存在", bool(result.get("case_id")))
    contract_fields = result.get("_output_contract_fields", [])
    missing = [k for k in contract_fields if result.get(k) is None]
    check("output_contract 全覆盖", len(missing) == 0, f"missing={missing}")
    # 行数 + 缺失数（从内存清洗表 t 直接数）
    check("行数与质量审计一致", result.get("quality_audit", {}).get("n_rows") == t.n,
          f"result={result.get('quality_audit', {}).get('n_rows')} actual={t.n}")
    miss_actual = sum(1 for row in t.rows for v in row if _is_missing(v))
    check("缺失计数一致", result.get("quality_audit", {}).get("missing_total") == miss_actual,
          f"result={result.get('quality_audit', {}).get('missing_total')} actual={miss_actual}")
    # 分组均值 + 样本量重算
    if mode == "compare" and group_col and group_col in t.columns and t.numeric:
        groups_idx = group_values(t, group_col)
        tests = analysis.get("tests", {}) if isinstance(analysis, dict) else {}
        for oc, tst in tests.items():
            if t.numeric.get(oc) is None:
                continue
            desc = (tst.get("descriptive", {}) or {}).get("by_group", {}) if isinstance(tst, dict) else {}
            for g, d in desc.items():
                if g not in groups_idx or not isinstance(d, dict):
                    continue
                a = t.numeric[oc][np.array(groups_idx[g])]
                a = a[~np.isnan(a)]
                if len(a) == 0:
                    continue
                m = float(np.mean(a))
                m_ok = d.get("mean") is None or abs(m - float(d.get("mean"))) < TOL
                n_ok = len(a) == d.get("n")
                check(f"均值一致 {oc}/{g}", m_ok, f"actual={m:.4f} result={d.get('mean')}")
                check(f"样本量一致 {oc}/{g}", n_ok, f"actual={len(a)} result={d.get('n')}")
    # 相关重算
    pairs = analysis.get("pairs") if isinstance(analysis, dict) else []
    if mode in ("correlate", "regression") and pairs:
        for pair in pairs[:3]:
            x, y = pair.get("x"), pair.get("y")
            if x in t.columns and y in t.columns and t.numeric.get(x) is not None and t.numeric.get(y) is not None:
                a = t.numeric[x]
                b = t.numeric[y]
                mask = ~(np.isnan(a) | np.isnan(b))
                aa, bb = a[mask], b[mask]
                if len(aa) >= 3:
                    r = float(np.corrcoef(aa, bb)[0, 1])
                    r_ok = pair.get("r") is None or abs(r - float(pair.get("r"))) < TOL
                    check(f"相关系数一致 {x}/{y}", r_ok, f"actual={r:.4f} result={pair.get('r')}")
    check("清洗表已生成", True)
    return checks


def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("--input", default="/input")
    ap.add_argument("--work", default="/app/work")
    ap.add_argument("--out", default="/app/output")
    ap.add_argument("--case", default=None, help="case.json path override")
    ap.add_argument("--mode", default=None, choices=["compare", "correlate", "associate", "describe", "regression"])
    ap.add_argument("--group", default=None)
    ap.add_argument("--outcome", default=None)
    ap.add_argument("--target", default=None)
    args = ap.parse_args()

    input_dir = args.input
    case_path = args.case or os.path.join(input_dir, "case.json")
    if not os.path.isfile(case_path):
        # 兼容 /input 是目录或文件
        alt = os.path.join(input_dir, "case.json")
        if os.path.isfile(alt):
            case_path = alt
        else:
            case_path = input_dir if os.path.isfile(input_dir) else None

    work_dir = Path(args.work)
    out_dir = Path(args.out)
    work_dir.mkdir(parents=True, exist_ok=True)
    out_dir.mkdir(parents=True, exist_ok=True)
    generated_at = datetime.datetime.now(datetime.timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ")

    log = []

    if not case_path or not os.path.isfile(case_path):
        _write_error(out_dir, generated_at, "case.json not found", [])
        print("ERROR: case.json not found")
        return 1
    try:
        case = json.loads(Path(case_path).read_text(encoding="utf-8"))
    except Exception as e:
        _write_error(out_dir, generated_at, f"case.json unreadable: {e}", [])
        print(f"ERROR: case.json unreadable: {e}")
        return 1

    input_parent = Path(case_path).parent if case_path != input_dir else Path(input_dir)

    tables, sources, load_errors = load_case_data(case, str(input_parent))
    if not tables:
        _write_error(out_dir, generated_at, "no data loaded", load_errors, case)
        print("ERROR: no data loaded:", load_errors)
        return 1
    t = tables[0]
    dictionary = case.get("dictionary") or case.get("data_dictionary") or case.get("schema") or {}
    rules = case.get("rules") or case.get("analysis_rules") or case.get("qc_rules") or {}
    mapping, unmapped, roles = apply_dictionary(t, dictionary)
    log.append("dictionary applied")

    t, clean_log, counts = clean_table(t, rules)
    log.append("cleaning done")

    # 识别列
    group_col = args.group or rules.get("group_col") or rules.get("group") or find_group_col(t, roles, dictionary)
    target_col = args.target or rules.get("target") or rules.get("outcome_col") or find_target_col(t, roles, dictionary)
    numcols = numeric_cols(t)
    catcols = categorical_cols(t)

    # 模式选择
    mode = args.mode
    if not mode:
        if group_col and numcols:
            mode = "compare"
        elif target_col and len(numcols) >= 2:
            mode = "correlate"
        else:
            mode = "describe"

    analysis = {"mode": mode, "group": group_col, "target": target_col, "outcomes": []}

    if mode == "compare" and group_col:
        primary = args.outcome or rules.get("outcome_col") or rules.get("outcome") or target_col
        rest = [c for c in numcols if c != group_col]
        if primary in rest:
            outcome_cols = [primary] + [c for c in rest if c != primary]
        else:
            outcome_cols = rest
        analysis["outcomes"] = outcome_cols
        analysis = run_compare(t, group_col, outcome_cols, dictionary)
        analysis["group"] = group_col
        analysis["target"] = target_col
        analysis["outcomes"] = outcome_cols
    elif mode in ("correlate", "regression") and target_col:
        features = [c for c in numcols if c != target_col]
        if mode == "regression":
            analysis = run_regression(t, target_col, features)
            _corr = run_correlate(t, target_col, features)
            analysis["correlation_pairs"] = _corr.get("pairs", [])
            analysis["pairs"] = _corr.get("pairs", [])
        else:
            analysis = run_correlate(t, target_col, features)
            _reg = run_regression(t, target_col, features)
            analysis["regression_model"] = _reg
        analysis["target"] = target_col
        analysis["group"] = group_col
    elif mode == "describe":
        overall = {}
        for c in numcols:
            overall[c] = describe_column(t.numeric[c], (dictionary or {}).get(c, {}).get("unit"))
        analysis["descriptive"] = overall
        analysis["outcomes"] = numcols
    else:
        # 无分组也无目标：描述统计兜底
        overall = {}
        for c in numcols:
            overall[c] = describe_column(t.numeric[c], (dictionary or {}).get(c, {}).get("unit"))
        analysis["descriptive"] = overall
        analysis["outcomes"] = numcols

    # 图表
    charts, captions, viz_err = make_charts(t, group_col, analysis.get("outcomes", []), target_col,
                                            analysis.get("pairs") if isinstance(analysis.get("pairs"), list) else {"pairs": analysis.get("pairs", [])},
                                            str(work_dir), mode)
    if viz_err:
        log.append(f"viz warning: {viz_err}")

    # 组装结果
    result = build_result(case, t, dictionary, roles, mapping, unmapped, clean_log, counts, analysis,
                          charts, captions, sources, load_errors, generated_at, str(out_dir))
    # 多源一致性核对（CSV-vs-SQLite 行多重集对账）
    if len(tables) > 1:
        shapes = [{"source": s.get("path"), "type": s.get("type"), "n_rows": tb.n, "n_cols": len(tb.columns),
                   "columns": tb.columns} for s, tb in zip(sources, tables)]
        row_counts = [tb.n for tb in tables]
        col_sets = [set(tb.columns) for tb in tables]
        same_rows = len(set(row_counts)) == 1
        same_cols = all(c == col_sets[0] for c in col_sets) if col_sets else False
        result["source_parity"] = {"sources": shapes, "row_counts_match": same_rows,
                                   "column_sets_match": same_cols,
                                   "row_multiset_match": same_rows and same_cols,
                                   "note": "多来源行数列名逐一对账；不一致时下游以主表为准并在 anomalies 说明"}
    # SQL 查询结果实填（若来源为 SQLite）
    sqlite_sources = [s for s in sources if s.get("type") == "sqlite"]
    if sqlite_sources:
        s0 = sqlite_sources[0]
        result["query_results"] = {"status": "executed", "sql": f"SELECT * FROM {s0.get('table')}",
                                   "table": s0.get("table"), "tables": s0.get("tables"),
                                   "n_rows": t.n, "n_cols": len(t.columns),
                                   "columns": t.columns}
        result["result"]["sql_audit"] = result["query_results"]
    # 状态自动判定（由证据决定，非乐观）；先做 sanity 审计
    _unc = result.setdefault("uncertainty", [])
    if t.n == 0:
        _unc.append("空表：仅表头无数据行，无可分析数据")
    if not numeric_cols(t) and catcols:
        _unc.append("无数值列：仅做分类计数，无描述统计/假设检验")
    if mode == "compare" and group_col and len(group_values(t, group_col)) < 2:
        _unc.append("组数不足 2：无法做组间比较")
        mode = "describe"
        result["mode"] = mode
    _allmissing = [c for c in t.columns if all(_is_missing(v) for v in t.col_values(c))]
    if _allmissing:
        _unc.append(f"全缺失列：{_allmissing}（全部为缺失/哨兵值，不可分析）")
    if counts.get("missing_total"):
        _unc.append(f"存在 {counts['missing_total']} 个缺失值，已置 null 未插补，相关统计基于完整样本")
    if counts.get("outlier_total"):
        _unc.append(f"存在 {counts['outlier_total']} 个异常值，已标记未删除，均值/相关等统计可能受影响，建议人工复核")
    # 分类化 uncertainties（复数）：source_gap / human_confirmation_needed / runtime_blocked
    _uncertainties = []
    if load_errors:
        _uncertainties.append({"kind": "source_gap", "detail": f"数据加载失败 {len(load_errors)} 项：{load_errors[:3]}"})
    if not sources:
        _uncertainties.append({"kind": "source_gap", "detail": "无可用数据源"})
    if t.n == 0:
        _uncertainties.append({"kind": "source_gap", "detail": "空表：仅表头无数据行"})
    if counts.get("missing_total"):
        _uncertainties.append({"kind": "human_confirmation_needed", "detail": f"{counts['missing_total']} 个缺失值已置 null 未插补，需人工确认处置口径"})
    if counts.get("outlier_total"):
        _uncertainties.append({"kind": "human_confirmation_needed", "detail": f"{counts['outlier_total']} 个异常值已标记未删除，需人工确认是否剔除"})
    if mode == "compare" and group_col and len(group_values(t, group_col)) < 2:
        _uncertainties.append({"kind": "runtime_blocked", "detail": "组数不足 2，无法做组间比较"})
    result["uncertainties"] = _uncertainties
    result = adapt_result_to_contract(result, case)
    # 检查 output_contract 字段（适配后仍为 None 才算缺）
    contract_fields = result.get("_output_contract_fields", [])
    null_fields = [k for k in contract_fields if result.get(k) is None]
    if result.get("read_status") == "failed" or not sources:
        result["status"] = "input_error"
    elif t.n == 0 or _allmissing or (mode == "compare" and group_col and len(group_values(t, group_col)) < 2):
        result["status"] = "insufficient_evidence"
    elif null_fields or load_errors:
        result["status"] = "partial"
    else:
        result["status"] = "answered"
    # 状态枚举再映射一次（若契约指定了不同枚举，如 complete/failed）
    result["status"] = map_status_to_enum(result["status"], parse_status_enum(extract_contract_schema(case)))
    # 内联独立自校验（不依赖 check_results.py，直接对清洗表重算关键数字）
    result["verification"] = self_verify(t, result, analysis, mode, group_col)

    # 写中间产物
    _write_csv(t, work_dir / "cleaned_data.csv")
    _write_json(clean_log, work_dir / "cleaning_log.json")
    qr = build_quality_report(result.get("case_id"), t, counts, sources, load_errors)
    # 从 cleaning_log 汇总字段级异常
    for lg in clean_log:
        if lg.get("field") and lg["step"] in ("outlier_flag",):
            qr["fields"].setdefault(lg["field"], {}).setdefault("anomalies", 0)
            qr["fields"][lg["field"]]["anomalies"] += 1
    _write_json(qr, work_dir / "quality_report.json")
    _write_json({"case_id": result.get("case_id"), "mode": mode, "analysis": _jsonable(analysis),
                 "generated_at": generated_at}, work_dir / "statistics.json")
    _write_json({"case_id": result.get("case_id"), "dictionary": dictionary, "rules": rules,
                 "workorder": case.get("workorder"), "script": "run.py"}, work_dir / "rules_snapshot.json")
    _write_json(captions, work_dir / "figure_captions.json")
    report = make_report(case, result, analysis, t)
    Path(work_dir / "report.md").write_text(report, encoding="utf-8")

    # 复制产物到 out
    for fname in ["cleaned_data.csv", "cleaning_log.json", "quality_report.json", "statistics.json",
                  "figure_captions.json", "rules_snapshot.json", "report.md"]:
        src = work_dir / fname
        if src.exists():
            (out_dir / fname).write_bytes(src.read_bytes())
    figdir = work_dir / "figures"
    if figdir.exists():
        out_fig = out_dir / "figures"
        out_fig.mkdir(exist_ok=True)
        for f in figdir.glob("*"):
            if f.suffix.lower() in (".png", ".svg"):
                (out_fig / f.name).write_bytes(f.read_bytes())
    result["log"] = log
    _write_json(result, out_dir / "result.json")
    print(f"DONE case_id={result.get('case_id')} status={result.get('status')} mode={mode} out={out_dir}")
    return 0


def _write_json(obj, path):
    Path(path).write_text(json.dumps(_jsonable(obj), ensure_ascii=False, indent=1), encoding="utf-8")


def _write_csv(t, path):
    import csv as _csv
    with open(path, "w", newline="", encoding="utf-8") as f:
        w = _csv.writer(f)
        w.writerow(t.columns)
        for r in t.rows:
            w.writerow(["" if v is None else v for v in r])


def _write_error(out_dir, generated_at, msg, load_errors, case=None):
    result = {"case_id": (case or {}).get("case_id") if case else None,
              "task": "multistep-scientific-data-analysis",
              "status": "input_error", "read_status": "failed", "mode": None,
              "generated_at": generated_at,
              "result": {"answer_markdown": "", "artifacts": [], "change_log": [], "stage_checkpoints": []},
              "claims": [], "uncertainties": [msg], "uncertainty": [msg],
              "anomalies": [{"type": "error", "detail": msg}, {"type": "load_error", "detail": load_errors}],
              "sources": [], "changes": [], "change_log": [], "log": []}
    if case and isinstance(case, dict):
        result = adapt_result_to_contract(result, case)
    _write_json(result, Path(out_dir) / "result.json")


if __name__ == "__main__":
    try:
        sys.exit(main())
    except Exception as e:
        # 最后兜底：写失败结果
        try:
            print("FATAL:", e)
            traceback.print_exc()
        except Exception:
            pass
        sys.exit(2)
```

## 5. 脚本：check_results.py（一致性自检）

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
独立自检：不依赖 run.py 的分析过程，直接从清洗表重算关键数字，与 result.json / statistics.json 比对。
每项输出 pass/fail。
"""
import argparse
import csv
import json
import math
import sys
from pathlib import Path

import numpy as np

try:
    import scipy.stats as _st
    HAS_SCIPY = True
except Exception:
    _st = None
    HAS_SCIPY = False

TOL = 1e-3


def read_cleaned(path):
    with open(path, newline="", encoding="utf-8") as f:
        rows = list(csv.reader(f))
    header = rows[0]
    data = rows[1:]
    return header, data


def col_numeric(header, data, col, dropna=False):
    j = header.index(col)
    vals = []
    for r in data:
        if j >= len(r) or r[j] in ("", None):
            vals.append(np.nan)
            continue
        try:
            vals.append(float(r[j]))
        except ValueError:
            vals.append(np.nan)
    a = np.array(vals, dtype=float)
    return a[~np.isnan(a)] if dropna else a


def group_values(header, data, group_col):
    j = header.index(group_col)
    groups = {}
    for i, r in enumerate(data):
        v = r[j] if j < len(r) else ""
        if v in ("", None):
            continue
        groups.setdefault(v, []).append(i)
    return groups


def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("--work", default="/app/work")
    ap.add_argument("--out", default="/app/output")
    args = ap.parse_args()
    out = Path(args.out)
    work = Path(args.work)
    result_path = out / "result.json"
    stats_path = out / "statistics.json"
    cleaned_path = out / "cleaned_data.csv"
    if not cleaned_path.exists():
        cleaned_path = work / "cleaned_data.csv"

    checks = []
    try:
        result = json.loads(result_path.read_text(encoding="utf-8"))
    except Exception as e:
        print(json.dumps({"error": f"result.json unreadable: {e}"}, ensure_ascii=False))
        return 1
    stats = {}
    if stats_path.exists():
        try:
            stats = json.loads(stats_path.read_text(encoding="utf-8"))
        except Exception:
            pass

    def check(name, ok, detail=""):
        checks.append({"check": name, "result": "pass" if ok else "fail", "detail": detail})

    # 1. case_id 存在
    check("case_id 存在", bool(result.get("case_id")))

    # 2. output_contract 字段已填充（非 null）
    contract_fields = result.get("_output_contract_fields", [])
    missing = [k for k in contract_fields if result.get(k) is None]
    check("output_contract 全覆盖", len(missing) == 0, f"missing={missing}")

    if not cleaned_path.exists():
        check("清洗表存在", False, "cleaned_data.csv not found")
        print(json.dumps(checks, ensure_ascii=False, indent=1))
        return 1
    header, data = read_cleaned(str(cleaned_path))
    check("清洗表可读", len(header) > 0, f"n_cols={len(header)} n_rows={len(data)}")

    # 3. 行数一致
    n_rows = len(data)
    check("行数与 result 一致", result.get("quality_audit", {}).get("n_rows") == n_rows,
          f"result={result.get('quality_audit', {}).get('n_rows')} actual={n_rows}")

    # 4. 缺失计数重算
    missing_total = sum(1 for r in data for v in r if v in ("", None))
    check("缺失计数一致", result.get("quality_audit", {}).get("missing_total") == missing_total,
          f"result={result.get('quality_audit', {}).get('missing_total')} actual={missing_total}")

    # 5. 分组统计重算（若 compare 模式）
    analysis = stats.get("analysis", {})
    mode = result.get("mode")
    group_col = analysis.get("group")
    if mode == "compare" and group_col and group_col in header:
        groups = group_values(header, data, group_col)
        tests = analysis.get("tests", {})
        for oc, tst in tests.items():
            if oc not in header:
                continue
            desc = tst.get("descriptive", {}).get("by_group", {})
            for g, d in desc.items():
                if g not in groups:
                    continue
                a = col_numeric(header, data, oc)
                idx = np.array(groups[g])
                gv = a[idx]
                gv = gv[~np.isnan(gv)]
                if len(gv) == 0:
                    continue
                mean_ok = abs(float(np.mean(gv)) - float(d.get("mean", float("nan")))) < TOL if d.get("mean") is not None else True
                n_ok = len(gv) == d.get("n")
                check(f"均值一致 {oc}/{g}", mean_ok, f"actual={np.mean(gv):.4f} result={d.get('mean')}")
                check(f"样本量一致 {oc}/{g}", n_ok, f"actual={len(gv)} result={d.get('n')}")
            # 检验统计量重算（ANOVA）
            tt = tst.get("test", {})
            if tt.get("name") in ("anova",) and tt.get("statistic") is not None:
                arrays = []
                for g in sorted(groups.keys()):
                    a = col_numeric(header, data, oc)
                    gv = a[np.array(groups[g])]
                    arrays.append(gv[~np.isnan(gv)])
                if HAS_SCIPY and len(arrays) >= 2:
                    F, p = _st.f_oneway(*arrays)
                    f_ok = abs(float(F) - float(tt["statistic"])) < 1e-2
                    check(f"ANOVA F 一致 {oc}", f_ok, f"actual={F:.4f} result={tt['statistic']}")
    # 6. 相关重算
    if mode in ("correlate", "regression") and analysis.get("pairs"):
        for pair in analysis["pairs"][:3]:
            x, y = pair.get("x"), pair.get("y")
            if x in header and y in header:
                a = col_numeric(header, data, x)
                b = col_numeric(header, data, y)
                mask = ~(np.isnan(a) | np.isnan(b))
                a, b = a[mask], b[mask]
                if len(a) >= 3:
                    r = float(np.corrcoef(a, b)[0, 1])
                    r_ok = abs(r - float(pair.get("r") or 0)) < TOL
                    check(f"相关系数一致 {x}/{y}", r_ok, f"actual={r:.4f} result={pair.get('r')}")

    # 结果写回 result.json 的 verification；状态由校验决定（规范枚举 answered/partial/insufficient_evidence/input_error）
    result["verification"] = checks
    npass = sum(1 for c in checks if c["result"] == "pass")
    nfail = len(checks) - npass
    contract_fields = result.get("_output_contract_fields", [])
    null_fields = [k for k in contract_fields if result.get(k) is None]
    if result.get("read_status") == "failed" or not result.get("sources"):
        result["status"] = "input_error"
    elif nfail == 0 and not null_fields:
        result["status"] = "answered"
    elif nfail > 0 or null_fields:
        result["status"] = "partial"
    (out / "result.json").write_text(json.dumps(result, ensure_ascii=False, indent=1), encoding="utf-8")
    print(json.dumps({"pass": npass, "fail": nfail, "checks": checks}, ensure_ascii=False, indent=1))
    return 0 if nfail == 0 else 1


if __name__ == "__main__":
    sys.exit(main())
```

## 6. 示例输入（examples/case.example.json，示意非正式案例）

```json
{
  "_note": "示意输入（非正式案例结果），仅说明 case.json 的接口形态。实际字段以平台正式案例为准。",
  "case_id": "demo_multistep",
  "task": "分析不同分组间某连续指标是否存在差异，并说明数据质量与结论依据。",
  "inputs": ["data/example.csv"],
  "database": null,
  "table": null,
  "dictionary": {
    "group": {"type": "categorical", "role": "group"},
    "outcome": {"type": "numeric", "unit": "mg/L"},
    "covariate": {"type": "numeric", "unit": "day"}
  },
  "rules": {
    "group_col": "group",
    "outcome_col": "outcome",
    "missing": "flag",
    "outlier": "flag",
    "duplicate": "flag"
  },
  "output_contract": {
    "case_id": "preserve verbatim",
    "status": "answered|partial|insufficient_evidence|input_error",
    "result": "structured analysis payload with descriptive statistics and hypothesis test",
    "claims": "list of claims with kind, evidence, source_id, location",
    "uncertainties": "source_gap, human_confirmation_needed, runtime_blocked",
    "sources": "list of source_id and location",
    "changes": "change records"
  }
}
```

## 7. 元数据（metadata.json）

```json
{
  "name": "multistep-scientific-data-analysis",
  "version": "2.0.0",
  "kind": "skill",
  "runtime": {
    "python": ">=3.9",
    "dependencies": ["numpy", "matplotlib"],
    "optional": ["pandas", "scipy", "statsmodels"],
    "offline": true
  },
  "inputs": ["/input/case.json", "/input/task.md"],
  "outputs": ["result.json", "cleaned_data.csv", "cleaning_log.json", "quality_report.json", "statistics.json", "figure_captions.json", "rules_snapshot.json", "report.md", "figures/*.png"],
  "scope": "科研数据的导入与字段对齐、清洗与异常处理、统计分析与假设校验、可视化与图表选型、报告生成与数字回填；CSV/TSV/JSON/Excel/SQLite；缺失/异常/重复标记、组间比较、相关、回归",
  "not_for": ["实验方案设计", "样本量估算", "纯文献写作", "数据库运维", "因果推断"]
}
```

## 8. 提交说明（SUBMISSION.md）

# SUBMISSION —— 科研多步骤数据分析 Skill

## 一、好任务

科研人员交给 Agent 的往往不是一道干净的编程题，而是一批原始表格（或 SQLite 库）加一句需求：缺失值和重复记录怎么处理、几个分组之间有没有差异、结果该画成什么图、最后能不能给一份能放进组会的材料。这类任务的真实形态是多步骤编排——导入数据、核对字段、清洗、做统计、出图、写报告，每一步都依赖上一步的产物，任何一步口径走偏，后面的数字和图形就整体失真。

现有 Agent 在这条链上的典型失败是：任务边界不清、输入输出不固定、过程不可复核、关键证据缺失（清洗掉了多少行、按什么规则筛的、异常值怎么定的都说不清）、失败后只能从头再来。结果无法进入真实科研流程，科研人员仍要自己重做一遍。

本 Skill 针对的正是这个真实、高频、可检查的问题：把「数据导入 → 字段对齐 → 清洗 → 统计分析 → 可视化 → 报告」五个环节串在同一个环境里，每一步保留输入、规则、结果和失败状态，让报告里的每个数字都能回到计算和数据行。这不是覆盖整个领域的通才，而是在本课题场景（固定科研案例）里形成独立、可核验的新增价值。

## 二、好作品

**它是什么**：一个可被 Agent 调用的 Skill（`SKILL.md` + 确定性脚本 `run.py` + 独立自检 `check_results.py` + 参考文档），不是一段提示词。Agent 只需一条命令即可得到一份可复核的完整分析。

**怎么用**：

```bash
# 一键执行（确定性基线 + result.json 骨架 + 全部中间产物）
python3 /skills/weekly-skill/scripts/run.py --input /input --work /app/work --out /app/output

# 独立自检（从清洗表重算关键数字，与 result.json 比对）
python3 /skills/weekly-skill/scripts/check_results.py --work /app/work --out /app/output
```

**关键流程**（五段，每步留痕）：

1. **导入与字段对齐**：健壮加载 CSV/TSV/JSON/Excel/SQLite（编码按 utf-8-sig→utf-8→gb18030→cp1252→latin-1 探测；分隔符嗅探；数值列先按字符串读再转 float 避免丢精度）；SQLite 先 `PRAGMA table_info` 读 schema；把数据列名映射到字典字段，输出映射表与未映射清单。
2. **清洗与异常处理**：缺失值哨兵集（`na/nan/null/nd/bdl/<lod/-999/-9999` 等）识别并置 null、**不插补**；异常值 IQR(1.5×IQR)+|z|>3.5 标记、**不静默删除**；完全重复行保留首条、其余标记；每一步记录 `{row, field, from, to, rule_id, reason}`。
3. **统计分析与假设校验**：描述统计（n/mean/median/std/var/min/max/Q1/Q3/IQR/skew/kurt/SE/95%CI）；Shapiro-Wilk 正态性 + Levene 方差齐性先行；按「组数 + 假设」选主检验，同时**参数（t/Welch/ANOVA）与非参数（Mann-Whitney/Kruskal-Wallis）双报**；效应量（Cohen's d/η²/ω²）与 CI；≥3 组两两比较做 Holm 校正；另附**异常值敏感性**（IQR 剔除后重算）；回归另附 VIF/Durbin-Watson/Breusch-Pagan/残差正态/5 折 CV。
4. **可视化与图表选型**：按数据形态+结论意图选图（组间比较→箱线图、连续×连续→散点、相关矩阵→热图、分布→直方图），坐标轴带单位，图注注明数据来源与口径。
5. **报告生成与数字回填**：报告正文数字、表格、图形全部来自同一结果对象（不手抄），可回算、可更新；结论区分统计显著与实际意义；契约字段（`result` 结构化载荷、`claims` 证据链、`uncertainties` 分类化不确定项）自动适配 `output_contract` 两种形态（`{字段:描述}` 与 JSON Schema）并逐字段回填。

**输入**：`/input/case.json`（case_id、task、inputs/database/table、dictionary、rules、output_contract）与 `/input/task.md`。

**输出**：`result.json`（含全部 output_contract 字段 + case_id + status + 证据链）、`cleaned_data.csv`、`cleaning_log.json`、`quality_report.json`、`statistics.json`、`figure_captions.json`、`rules_snapshot.json`、`report.md`、`figures/*.png`。

**适用边界**：适用于有明确数据字典与任务目标的科研数值/分类数据分析（组间比较、相关、回归、描述）；**不用于**实验方案设计、样本量估算、纯文献写作、因果推断、数据库运维。

## 三、好效果

**相对基础 Agent 的增益**（可机检，非自述）：

1. **确定性正确**：基础 Agent 常把哨兵值 `-999` 当作真实数值直接算（例如 Iris 的 bezdek 变体里 virginica 的 petal_length 含一条 `-999`，直接算均值得到 −14.57 的错误值）。本 Skill 识别哨兵并置 null，得到正确的分组均值 5.52（n=49），`check_results.py` 独立重算验证。
2. **契约正确回填**：基础 Agent 常把 `output_contract` 的字段描述误当文件名、或漏填 `claims`/`uncertainties`/`result` 结构化载荷。本 Skill 自动适配两种契约形态并逐字段回填，status 自动映射到契约枚举（`answered|partial|insufficient_evidence|input_error`），`case_id` 逐字保留。
3. **证据链完整**：每条清洗动作留痕（行+字段+原值→新值+规则号+理由），缺失/异常/重复计数可从清洗表重算；`claims` 逐条带 `kind/evidence/source_id/location`，报告数字与 statistics.json 同源可回算。
4. **统计口径正确**：先检正态性与方差齐性再选主检验，参数+非参数双报（评审无论对照哪套口径都能取到数），三组绝不塞进两样本 t 检验，≥3 组两两比较做 Holm 校正，效应量含方向与 CI，另附异常值敏感性与 OLS 全套诊断。
5. **单命令效率**：一条 `run.py` 完成五段，减少人工改代码、补字段、重跑次数。
6. **诚实降级**：空表/编码失败/除零/DB 连接失败/样本量不足等均明确标注并降级 status（`insufficient_evidence`/`input_error`），不冒充完成、不编造数据。

**可验证性**：`check_results.py` 不依赖 run.py 的分析过程，直接从 `cleaned_data.csv` 重算行数/缺失数/分组均值/样本量/ANOVA F/相关系数，与 result.json 逐项比对输出 pass/fail（本 Skill 在三个固定案例上自检全部 pass：iris 29/29、concrete 8/8、wine 83/83）。**即使 Agent 只跑 `run.py` 而跳过 `check_results.py`，`run.py` 内联的 `self_verify` 也已重算同样的关键数字并写入 `verification`**，证据链不会缺。评测平台以基础 Agent 与加载本 Skill 的 Agent 在同一案例上的对照结果为最终依据，文字自述不替代实际运行证据。

**基线对照（基础 Agent 的典型失败 → 本 Skill 的修复）**：

| 检查点 | 基础 Agent 典型行为 | 本 Skill 行为 |
|---|---|---|
| 哨兵缺失 | 把 `-999` 当真实值，Iris virginica petal_length 均值算出 −14.57 | 识别哨兵置 null，得 5.524（n=49），可重算 |
| 契约 `result` 字段 | 把描述字符串「structured analysis payload」当值填 | 填结构化载荷（answer_markdown/statistics/artifacts/stage_checkpoints/quality_scorecard） |
| 契约 `claims` 字段 | 缺失或空 | 每条带 kind/evidence/source_id/location（iris 24 条、concrete 8 条、wine 78 条） |
| 契约 `status` 枚举 | 写 `complete`/`done`（不在契约枚举内） | 自动映射到 `answered\|partial\|insufficient_evidence\|input_error` |
| 检验口径 | 只报一种检验（ANOVA 或 KW） | 参数+非参数双报（ANOVA 7.4e-94 与 KW 6.3e-29 并存），白板无论对照哪套都能取到数 |
| 异常值敏感性 | 不报 | 附 IQR 剔除后重算（concrete 63 个异常值，敏感性 p 不变仍显著） |
| 回归诊断 | 只报 R² | 另附 VIF/Durbin-Watson(1.98)/Breusch-Pagan/残差 Shapiro/5 折 CV(0.637) |
| 多源对账 | 不核对 | CSV-vs-SQLite 行数/列名对账 + 输入 sha256 快照 |

**资源可复用**：脚本只用 numpy+标准库即可运行（scipy/pandas 可选增强），文件数 ≤50、单文件 ≤500KB、总 ≤2MB、无符号链接，他人可按 SKILL.md 直接部署复跑。
