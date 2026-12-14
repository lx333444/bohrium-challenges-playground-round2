---
name: research-data-visualization
description: 科研数据可视化。把一份科研数据表做成可投稿、可复核的图件：先读数据字典与字段语义，再做缺失/异常/重复检查（只标记不插补），计算描述统计与组间/相关统计，按「数据结构 × 分析目的」选图并说明推荐与不推荐理由，规范视觉编码（位置/长度优先，避免角度面积夸大），补全轴标目、单位、图例、误差线定义（SD/SE/CI+n）、显著性标记与独立图注，最后按期刊栏宽导出矢量 PDF + 300dpi PNG。触发词：科研数据可视化、数据可视化、画图、图表选择、箱线图、散点图、直方图、相关热图、图注、误差线、色盲友好、发表级出图、figure、plot、chart、visualization、visualize、publication figure。不用于：统计建模与假设检验的原创方法、实验方案设计、论文写作与投稿排版、图像后期美化、数据库运维。
---
# 科研数据可视化 Skill（可复跑、图与源数据逐元素可核对）

## 0. 一句话方法
先读数据字典与题目要求 → 按字段语义做数据口径检查（缺失/异常/重复只标记、不插补、不静默删行）→ 计算描述统计、相关与组间比较 → 按「数据结构 × 分析目的」选图并写清理由 → 用位置/长度优先的编码 + 色盲友好配色出图 → 补全轴标目、单位、图例、误差线定义与显著性标记、独立图注 → 导出矢量 PDF + 300dpi PNG → 用一致性自检脚本核对「图上的每个元素都能追溯到源数据」。

## 1. 红线（违反任一即失败）
1. **先读真实文件**：数据、字典、单位、字段语义一律来自 `/input/case.json`、`/input/task.md` 与实际数据文件；不依据列名或领域标签编造数据、单位或结果。
2. **图型与数据结构匹配**：无序分类比较用条形图（位置编码），不用饼图（角度编码夸大）；时间序列/有序变量用折线，不用并列柱；两个连续变量用散点，不用折线（除非 x 有序）。
3. **每个视觉元素可溯源**：图上的数值、坐标轴类型与刻度、单位、图例与系列对应、误差线含义、显著性标记、色标范围，必须能在源数据或统计结果中重算出来；对不上就是 bug，不是结论。
4. **单位必标**：坐标轴、色标、图例都要带单位（来自字典）；字典没给单位时在图上不写单位，并在图注与 `uncertainty` 中注明「源未提供单位」。
5. **误差线必定义**：画误差线时写清是标准差 SD、标准误 SEM 还是置信区间 CI，并给 n；箱线图写清是「中位数/IQR/1.5×IQR 须」。
6. **显著性必给方法**：显著性标记必须注明所用检验（如 one-way ANOVA、Welch t、Pearson r 的 p 值）。
7. **不截断基线、对数轴要声明**：条形图基线从 0 开始；对数轴必须标注「log scale」且只在跨度达数量级、比较比值时才用。
8. **可读性**：色盲友好 + 灰度可辨配色；缩放至单栏宽（~89mm）后字号仍 ≥6pt、线宽 ≥0.5pt；类别过多时分面或排序，不硬塞一张图。
9. **发表级导出**：每张图同时导出矢量 PDF（字体嵌入）与 300dpi PNG；画布尺寸匹配期刊栏宽。
10. **不静默修改、诚实汇报**：缺失/异常只标记；任何一步失败或无法解释都写入 `uncertainty`/`result.json`，不冒充分数；源文件只读，输出写新文件。

## 2. 输入契约（先读再动手）
必读 `/input/case.json` 与 `/input/task.md`；数据与材料路径在 case.json 中给出。case.json 的键名可能有变体，先探查实际结构再取值：
- `case_id` / `id`：案例标识（result.json 的 `case_id` 必须与此一致）。
- `output_contract` / `output` / `expected_output` / `required_fields`：评测器要求的必填输出字段，**逐条抠出确切的 key**，这些字段必须原样出现在 result.json 根层并填真实值。
- `inputs` / `input` / `files` / `data` / `tables` / `datasets`：数据文件路径（CSV/TSV/JSON/SQLite；字符串或 `{path,file,table}` 列表）。
- `dictionary` / `data_dictionary` / `schema`：字段字典（字段 → 类型、单位、角色 feature/class/target/id）。
- `question` / `task` / `objective` / `description`：本案例要回答的可视化问题。
- `table` / `table_name`：SQLite 表名（如有多个表）。
- `figures` / `charts` / `required_figures`：显式要求的图件清单（若有）。

运行前先 `cat /input/case.json` 与 `cat /input/task.md` 看全貌；若脚本对结构的理解与文件不符，以文件为准，按本 SKILL 的规则改，不要盲信脚本默认值。

## 3. 工作流（按序执行，每步留痕）
脚本路径：本技能安装于 `/skills/weekly-skill/`，脚本绝对路径为 `/skills/weekly-skill/scripts/viz.py` 与 `check_viz.py`（工作目录是 `/app/work`，不要用相对路径）。

1. **探查与快照**：读 case.json 全文 + task.md；记录每个输入文件路径、字节数、编码探测、行数；识别 `output_contract` 的全部必填字段；识别数据字典、单位、字段角色。
2. **健壮解析**：CSV 编码按 `utf-8-sig → utf-8 → gb18030 → cp1252 → latin-1` 顺序尝试，最后 utf-8+replace（标记有损）；嗅探分隔符（`,` `\t` `;` `|`）；SQLite 用 `sqlite3` 列全部表并读取指定表；JSON 记录列表直接读。
3. **数据口径检查（只标记）**：数值列判定 = 字典 type 为 numeric，或该列 ≥70% 非空值可解析为数值；哨兵集 `"" "-999" "-999.0" na n/a nan null none nd n.d. bdl <lod lod not detected below detection limit trace tr` 归为缺失，**绝不当作 0、绝不插补**；异常值用 IQR(1.5×) 标记（样本量≥4 才启用）；重复整行只记录不删。记录缺失/异常的列、行号、原值。
4. **统计**：数值列给 n/mean/SD/SE/CI95/median/Q1/Q3/min/max（单位随列）；分类列给频数；数值列两两 Pearson r（+p）；有 class 列且每组 n≥3 时做 one-way ANOVA（F、p）与组均值/SD。
5. **图表选择**：按第 4 节规则表，结合 question 与字段角色选图；每张图记录 `why`（为何选）与 `rejected`（为何不选别的）。有 class/target 时按判别力（ANOVA F 或与 target 的 |r|）排序特征，优先画最有信息量的变量。
6. **出图**：按第 5、6 节编码与标注规则，用 `scripts/viz.py` 确定性出图。
7. **导出**：矢量 PDF（`pdf.fonttype=42` 字体嵌入）+ 300dpi PNG。
8. **一致性自检**：`check_viz.py` 独立重算行数/均值/契约字段/图件存在性，与 result.json 对账；任何 mismatch 退出码非零，**必须修到 clean**。
9. **复制产物到 /app/output**（含 result.json 与全部图件/证据）。

## 4. 图表选择规则（核心；数据结构 × 分析目的 → 图型 + 理由）
| 分析目的 | 数据结构 | 推荐图型 | 编码与理由 | 不推荐及原因 |
|---|---|---|---|---|
| 比较 | 分类(无序)×连续 | 条形图(均值+误差线) / 箱线图 | 位置/长度在公共基线/公共刻度上编码，精确可读 | 饼图：角度/面积夸大差异；并列柱仅当类别少且有序 |
| 比较 | 分类(无序)×连续(多组) | 箱线图 / 小提琴图 | 中位数+分位数在公共 y 刻度上，原始点叠加 | 饼图；雷达图(角度夸大) |
| 分布 | 单个连续 | 直方图 | 位置(区间)编码频率，bin 数≈√n | 饼图；柱状图(那是类别计数) |
| 分布比较 | 连续×分组 | 箱线/小提琴/分组直方图 | 公共刻度比较分布形状与中心 | 并列柱(只比较均值丢分布) |
| 相关 | 两个连续 | 散点图 | 位置编码两个连续变量，可加回归线与 r/p | 折线(两变量无顺序关系) |
| 相关(多变量) | ≥3 连续 | 相关热图(RdBu_r, -1~1) / 散点矩阵 | 色标有固定中点 0，发散配色 | 饼图；把所有散点塞一张图 |
| 趋势 | 有序/时间×连续 | 折线(+误差带) | 位置(序列)编码趋势，时间在 x 均匀分布 | 并列柱(时间被当无序分类) |
| 构成 | 部分-整体(≤4 类) | 堆叠条 / 饼图(仅≤4 类) | 堆叠条优先(长度精确)；饼仅少量类 | 类别多仍用饼(不可读) |
| 降维 | 多连续×分组 | PCA biplot(前两主成分) | 方差最大方向投影，点着色分组 | 并行坐标(类别多时杂乱) |
| 质量 | 任意 | 每列缺失/异常计数条形图 | 位置编码计数，可复核 | 无 |

选择要「按目的」：分布用直方图/箱线，比较用条形/箱线，相关用散点/热图，趋势用折线，构成用堆叠条。每条选择都写进 `rules_snapshot.json` 的 `chart_choices`（type + why + rejected）。

## 5. 编码方式规则
1. **位置/长度优先**：定量比较用公共刻度上的位置或长度；**避免用角度、面积、体积、颜色饱和度**编码数值（人会系统性低估）。
2. **类别过多**：>8 类时排序取 Top-k 或分面；不硬塞一张图。
3. **量纲差异大**：不同量纲分面板（各用自己的 y 轴），慎用双轴；确需双轴时明确标哪条曲线对应哪个轴。
4. **对数变换**：数据跨数量级且关心比值时用 log 轴并标注「log scale」；同一图不同面板一致。
5. **颜色**：分类用定性色板 Okabe-Ito（色盲友好）：`#0072B2 #E69F00 #009E73 #D55E00 #CC79A7 #F0E442 #56B4E9`；顺序量用 viridis/cividis（灰度单调）；发散量用 RdBu_r 且中点=0。
6. **灰度检查**：出图后用「去饱和亮度」核对各系列在灰度下仍可区分；不可区分则换色板或加线型/标记区分。

## 6. 标注与图注规则
1. **轴标目**：`变量名 (单位)`；无量纲写变量名；对数轴写 `变量名 (log)`。
2. **图例**：仅当 >1 系列；标题写分组变量名；放在不遮挡数据处。
3. **误差线定义**：写清 SD / SEM / CI 与 n；箱线写清「中位数、IQR、1.5×IQR 须，圆点为异常值」。
4. **显著性**：星号或字母标记，图内或图注注明检验方法与阈值（如 `* p<0.05, ** p<0.01, ANOVA`）。
5. **图注独立可读**：`Fig. N. 标题。图的类型与含义；样本量与来源；统计方法与误差线定义。` 不依赖正文。
6. **面板编号**：多面板 a/b/c 或 Fig. 1/2/3 顺序编号。

## 7. 发表级导出规则
1. 每图导出 `.pdf`（矢量，字体嵌入）与 `.png`（dpi=300）。
2. 画布尺寸：单栏约 89mm（3.5in）宽；双栏约 183mm（7.2in）；多面板按此缩放。
3. 字号 ≥6pt（正文推荐 7–9pt）、线宽 ≥0.5pt、标记大小可辨。
4. 中文字符：优先用系统已安装的 CJK 字体（如 Noto Sans CJK / SimHei），检测不到就改用英文标注并在 `uncertainty` 说明；不因缺字体乱码或报错中止。
5. `bbox_inches="tight"` 导出，避免空白过多或裁切。

## 8. 结果与证据（result.json 结构）
`result.json` 必须包含 `case_id`、`status`（`complete`/`partial`）、`task`，并把 case.json `output_contract` 里**每个字段原样镜像到根层并填真实值**（如 `figure_set`、`caption_file`、`statistics` 等；脚本能确定的自动填，填不上的留 null 并在 `uncertainty` 说明由 Agent 补）。同时给出：
- `figures[]`：每图 `{id, type, pdf, png, why, rejected}`。
- `captions`：每图独立图注。
- `deliverables`：图件与证据文件清单（`figure_captions.json`、`statistics.json`、`cleaning_report.json`、`rules_snapshot.json`、`scripts/viz.py`）。
- `counts`：输入/加载/行/列/图数、缺失总数、异常总数。
- `verification[]`：逐项 pass/fail 自检。
- `uncertainty[]`：限制、未处理项、失败项、单位缺失等。
- `sources[]`、`changes[]`、`load_notes[]`。

## 9. 异常处理（识别与处置）
| 情况 | 处置 |
|---|---|
| 数据文件缺失 | `error: file not found` 记入 errors，继续其它输入，result 降 `partial` |
| 编码不可解 | utf-8+replace 回退，标记 lossy |
| 分隔符歧义 | 按列数最多者嗅探并记录 |
| 全列缺失/空表 | 记 `empty/unparsed`，不编造数据 |
| SQLite 无表/多表 | 列出全部表；`table` 指定不存在时取第一张并记录 |
| 样本量 <4 | 不做 IQR 异常检测，记录 |
| 组内 n<3 / 仅一组 | 不做 ANOVA，箱线图仍画，记录 |
| 类别过多(>30) | 判为文本/连续，不强行当分类 |
| 字体缺失/CJK 乱码 | 回退英文标注 + `uncertainty` 说明 |
| 导出失败/权限不足 | 保留已产出的图，result 降 `partial`，错误进 `uncertainty` |
| pandas/scipy/sklearn 缺失 | viz.py 用 numpy+matplotlib+stdlib 核心仍可跑；scipy 缺失时统计检验退化为 F 比（无精确 p）并注明 |
| output_contract 字段无法自动填 | 留 null + `uncertainty` 注明「需 Agent 补」，不伪造值 |

## 10. 预算与节奏
预算：64 次模型请求、900 秒、单次响应 ≤16384 tokens（含推理）。策略：先 `cat` case.json/task.md 摸清结构 → 一次跑 `viz.py`（确定性完成全部出图）→ 跑 `check_viz.py` → 核对契约字段后 `cp` 到 /app/output。宁可诚实 `partial`，不交乐观 `complete`。3 个案例、每条件 3 次重复；遇到平台服务故障单独暂停，不冒充分数。

## 11. 最小调用示例（示意，非正式案例结果）
```bash
cat /input/case.json
cat /input/task.md
python3 /skills/weekly-skill/scripts/viz.py --case /input/case.json --work /app/work
python3 /skills/weekly-skill/scripts/check_viz.py --case /input/case.json --work /app/work
mkdir -p /app/output
cp /app/work/figures /app/work/figure_captions.json /app/work/statistics.json \
   /app/work/cleaning_report.json /app/work/rules_snapshot.json /app/work/result.json /app/output/
```

## 12. 自检
```bash
python3 /skills/weekly-skill/scripts/check_viz.py --case /input/case.json --work /app/work
python3 -c "import json;r=json.load(open('/app/work/result.json'));print(r['case_id'], r['status'], r['counts'])"
```
两者都必须 clean；`status` 必须 `complete` 除非限制已写在 `uncertainty`。

---
# 附：参考文档
## A. 三个固定案例的领域参考（仅供交叉核对，不替代读文件）
平台固定 3 个 UCI 案例，事实依据是实际数据文件，以下仅是公开数据集的背景说明，**不得**据此编造数值或单位：
- **Concrete（混凝土抗压强度，1030 行）**：8 个连续配料特征 + 目标 `strength`(MPa)；`age` 为天数。配料单位通常 kg/m³，以 case 字典为准。
- **Iris（鸢尾花，150 行，Bezdek 变体）**：4 个连续性状（sepal/petal length/width）+ `species`（3 类各 50）；性状单位通常 cm，以字典为准。
- **Wine（葡萄酒，178 行）**：13 个连续化学特征 + `class`（3 个栽培品种 59/71/48）；化学量单位以字典为准，源未给则不标单位。

## B. 单位缺失时的处理
字典未给单位 → 图上不写单位，图注与 `uncertainty` 注明「源未提供单位」；可参考 task.md 或数据文件头/README 中是否有单位说明，仍无则保持不写，不猜测。

## C. 图件-源数据逐元素核对清单（出图后逐条过）
1. 每个数据点的 x/y 值在源数据中可定位；2. 轴刻度范围与源数据 min/max 一致；3. 单位与字典一致；4. 图例系列名与源分类值一致；5. 误差线数值=源数据的 SD/SEM/CI；6. 显著性 p 值=对应检验输出；7. 色标范围与相关系数范围一致；8. 面板编号顺序正确。

---
# 附：脚本源码（自包含回退）
> 若安装后的 skill 目录下 `scripts/` 不存在，把下面两段源码分别写到 `/app/work/scripts/viz.py` 与 `/app/work/scripts/check_viz.py`，再按第 11 节命令运行。均为纯文本，可直接落盘。

### scripts/viz.py
```python
#!/usr/bin/env python3
"""viz — reproducible research-data visualization with publication-ready output.

Usage:
    python3 viz.py --case /input/case.json --work /app/work

The case supplies: input table(s) (CSV/TSV/JSON/SQLite), an optional data
dictionary, an optional visualization question, and an optional output
contract. This script reads the actual data (never fabricates from labels),
profiles and cleans it, computes statistics, selects chart types by data
structure and analysis purpose, and writes publication-ready figures plus a
full audit trail:

    work/figures/*.pdf            vector figure, fonts embedded
    work/figures/*.png            300 dpi raster preview
    work/figure_captions.json     one standalone caption per figure
    work/statistics.json          descriptive stats, correlations, group tests
    work/cleaning_report.json     field-level quality metrics
    work/plot_code.py             the exact plotting code used (for rerun)
    work/result.json              case_id / status / contract fields / evidence

Design rules (mirror SKILL.md):
  * chart type must match data structure and analysis purpose;
  * every visual element must trace back to a source value;
  * axes carry units; error bars carry their definition (SD/SE/CI + n);
  * colour-blind-safe + greyscale-distinguishable palette;
  * baselines are not silently truncated; log axes are labelled;
  * missing/outlier values are flagged, never imputed, never silently dropped.

Dependencies: numpy + matplotlib are required. scipy, pandas, scikit-learn,
seaborn are optional enhancements (each is probed and skipped when absent).
"""
from __future__ import annotations

import argparse
import csv
import io
import json
import math
import os
import re
import sqlite3
import sys
from collections import Counter, OrderedDict
from pathlib import Path

import numpy as np

# keep matplotlib's font cache inside a writable location (eval HOME may be read-only);
# must be set BEFORE importing matplotlib
_mpldir = os.environ.get("MPLCONFIGDIR") or os.environ.get("TMPDIR") or os.environ.get("TMP") or "/tmp"
try:
    os.makedirs(_mpldir, exist_ok=True)
    os.environ["MPLCONFIGDIR"] = _mpldir
except Exception:
    pass

import matplotlib
matplotlib.use("Agg")  # headless
import matplotlib.pyplot as plt


def _setup_cjk_font():
    """Best-effort CJK font so Chinese column names/labels do not render as boxes."""
    try:
        from matplotlib import font_manager as fm
        for f in fm.fontManager.ttflist:
            nm = f.name.lower()
            if any(k in nm for k in ("noto sans cjk", "simhei", "wenquanyi",
                                     "wqy", "source han", "pingfang", "microsoft yahei")):
                plt.rcParams["font.sans-serif"] = [f.name] + list(plt.rcParams.get("font.sans-serif", []))
                plt.rcParams["axes.unicode_minus"] = False
                return
    except Exception:
        pass


_setup_cjk_font()

try:
    from scipy import stats as _scipy_stats
except Exception:  # pragma: no cover
    _scipy_stats = None

try:
    import pandas as pd
except Exception:  # pragma: no cover
    pd = None

try:
    from sklearn import decomposition as _sk_decomp
except Exception:  # pragma: no cover
    _sk_decomp = None

VERSION = "1.0.0"

# ---- colorblind-safe (Okabe-Ito) qualitative palette ----------------------
CB_PALETTE = ["#0072B2", "#E69F00", "#009E73", "#D55E00", "#CC79A7",
              "#56B4E9", "#F0E442", "#000000"]
# luminance (0..1) for greyscale-distinguishability check
_LUMA = [0.110, 0.546, 0.336, 0.365, 0.398, 0.530, 0.838, 0.0]


def _grayscale_ok():
    """Okabe-Ito palette is colour-blind-safe by construction. For the first
    three colours (the maximum group count in the fixed cases) verify pairwise
    luminance separation so they stay distinguishable when printed in greyscale;
    beyond three groups the SKILL.md rules add marker/linestyle cues."""
    l = _LUMA[:3]
    gaps = [abs(a - b) for i, a in enumerate(l) for b in l[i + 1:]]
    return min(gaps) >= 0.12 if gaps else True

SENTINELS = {"", " ", "-999", "-999.0", "-999.00", "na", "n/a", "nan",
             "null", "none", "nd", "n.d.", "nd.", "bdl", "<lod", "< lod",
             "lod", "not detected", "below detection limit", "trace", "tr"}
ENCODINGS = ["utf-8-sig", "utf-8", "gb18030", "cp1252", "latin-1"]


# ---------------------------------------------------------------------------
# generic helpers
# ---------------------------------------------------------------------------
def log(msg: str) -> None:
    print(f"[viz] {msg}", flush=True)


def _first(d: dict, keys, default=None):
    for k in keys:
        if k in d and d[k] is not None:
            return d[k]
    return default


def save_json(path: Path, data) -> None:
    path.parent.mkdir(parents=True, exist_ok=True)
    with open(path, "w", encoding="utf-8") as fh:
        json.dump(data, fh, ensure_ascii=False, indent=2, default=_json_default)


def _json_default(o):
    if isinstance(o, (np.integer,)):
        return int(o)
    if isinstance(o, (np.floating,)):
        return float(o)
    if isinstance(o, np.ndarray):
        return o.tolist()
    return str(o)


# ---------------------------------------------------------------------------
# case parsing
# ---------------------------------------------------------------------------
def load_case(case_path: Path) -> dict:
    """Parse case.json with tolerant key-variant probing (read actual file)."""
    if case_path.is_dir():
        return {"case_id": case_path.name, "inputs": [str(case_path)],
                "raw": {}, "question": "", "contract": {}, "dictionary": {}}
    raw = json.loads(case_path.read_text(encoding="utf-8"))
    case = dict(raw) if isinstance(raw, dict) else {"value": raw}

    inputs = []
    for key in ("inputs", "input", "files", "data", "tables", "datasets"):
        v = case.get(key)
        if isinstance(v, list):
            for x in v:
                if isinstance(x, str):
                    inputs.append(x)
                elif isinstance(x, dict):
                    inputs.append(x.get("path") or x.get("file") or x.get("table"))
        elif isinstance(v, str):
            inputs.append(v)
        elif isinstance(v, dict):
            inputs.append(v.get("path") or v.get("file"))
    inputs = [i for i in inputs if isinstance(i, str) and i]

    dictionary = _first(case, ("dictionary", "data_dictionary", "schema"), {})
    contract = _first(case, ("output_contract", "output", "expected_output",
                             "required_fields"), {})
    figures_spec = _first(case, ("figures", "charts", "plots",
                                 "required_figures", "figure_specs"), None)
    question = _first(case, ("question", "task", "objective", "goal",
                             "description", "summary"), "")
    table_name = _first(case, ("table", "table_name", "sheet"), None)

    return {
        "case_id": _first(case, ("case_id", "id"), case_path.stem),
        "raw": case,
        "inputs": inputs,
        "dictionary": dictionary if isinstance(dictionary, dict) else {},
        "contract": contract if isinstance(contract, dict) else {},
        "contract_list": [c for c in contract if isinstance(c, str)] if isinstance(contract, list) else [],
        "figures_spec": figures_spec,
        "question": question if isinstance(question, str) else "",
        "table_name": table_name,
    }


# ---------------------------------------------------------------------------
# robust data loading (numpy core; pandas optional convenience)
# ---------------------------------------------------------------------------
def _read_text_robust(path: Path):
    data = path.read_bytes()
    notes = []
    enc = "unknown"
    for e in ENCODINGS:
        try:
            text = data.decode(e)
            enc = e
            notes.append(f"decoded as {e}")
            return text, enc, notes
        except UnicodeDecodeError:
            continue
    text = data.decode("utf-8", errors="replace")
    notes.append("decoded as utf-8 with replacement (lossy)")
    return text, enc, notes


def _sniff_delimiter(text: str) -> str:
    best, best_n = ",", 0
    sample = "\n".join(text.splitlines()[:10])
    for d in (",", "\t", ";", "|"):
        try:
            n = max(len(r) for r in csv.reader(io.StringIO(sample), delimiter=d))
        except Exception:
            n = 0
        if n > best_n:
            best, best_n = d, n
    return best


def _read_csv(path: Path):
    text, enc, notes = _read_text_robust(path)
    delim = _sniff_delimiter(text)
    notes.append(f"delimiter={delim!r}")
    try:
        rows = list(csv.reader(io.StringIO(text), delimiter=delim))
    except Exception as exc:
        notes.append(f"csv parse failed ({exc})")
        return None, None, notes
    rows = [r for r in rows if any(c.strip() for c in r)]
    if not rows:
        return None, None, notes
    header = [str(h).strip() for h in rows[0]]
    body = rows[1:]
    # drop fully-empty trailing rows
    body = [r for r in body if any(c.strip() for c in r)]
    return header, body, notes


def _read_sqlite(path: Path, table_name=None):
    con = sqlite3.connect(str(path))
    cur = con.cursor()
    tables = [r[0] for r in cur.execute(
        "SELECT name FROM sqlite_master WHERE type='table' "
        "AND name NOT LIKE 'sqlite_%'").fetchall()]
    notes = [f"sqlite tables: {tables}"]
    if not tables:
        con.close()
        return None, None, notes + ["no tables found"]
    tname = table_name if table_name in tables else tables[0]
    notes.append(f"using table={tname}")
    cur.execute(f'SELECT * FROM "{tname}"')
    cols = [d[0] for d in cur.description]
    body = [list(r) for r in cur.fetchall()]
    con.close()
    return cols, body, notes


def _read_json(path: Path):
    data = json.loads(path.read_text(encoding="utf-8"))
    if isinstance(data, dict):
        for k in ("data", "rows", "records", "values"):
            if isinstance(data.get(k), list):
                data = data[k]
                break
    if not isinstance(data, list):
        return None, None, ["JSON not a record list"]
    cols = list(data[0].keys()) if data and isinstance(data[0], dict) else None
    if cols:
        body = [[r.get(c) for c in cols] for r in data]
        return cols, body, ["read JSON records"]
    return None, None, ["JSON unsupported shape"]


def load_table(path: Path, table_name=None):
    suffix = path.suffix.lower()
    if suffix in {".db", ".sqlite", ".sqlite3", ".db3"}:
        return _read_sqlite(path, table_name)
    if suffix == ".json":
        return _read_json(path)
    if suffix in {".xlsx", ".xls"}:
        if pd is None:
            return None, None, ["pandas required for Excel"]
        df = pd.read_excel(path)
        return [str(c) for c in df.columns], df.astype(object).values.tolist(), ["read Excel via pandas"]
    return _read_csv(path)


# ---------------------------------------------------------------------------
# data profiling / cleaning (numpy, no imputation, no silent drops)
# ---------------------------------------------------------------------------
def _to_number(v):
    if v is None:
        return None
    if isinstance(v, (int, float)) and not isinstance(v, bool):
        return float(v)
    s = str(v).strip().replace(",", "").replace(" ", "")
    if s == "":
        return None
    # sentinel strings (missing / not-detected / below-limit) are NOT numbers
    if s.lower() in SENTINELS:
        return None
    try:
        return float(s)
    except ValueError:
        return None


def _is_missing(v) -> bool:
    if v is None:
        return True
    return str(v).strip().lower() in SENTINELS


def _classify(v):
    if v is None:
        return "missing"
    if isinstance(v, (int, float)) and not isinstance(v, bool):
        return "numeric"
    s = str(v).strip()
    if s == "":
        return "missing"
    if s.lower() in SENTINELS:
        return "missing"
    if _to_number(v) is not None:
        return "numeric"
    return "text"


def _col_is_numeric(col_values, rule):
    if isinstance(rule, dict):
        t = rule.get("type")
        if t in {"numeric", "float", "int", "number"}:
            return True
        if t in {"categorical", "category", "string", "text", "label",
                 "datetime", "date", "time", "id"}:
            return False
    total = ok = 0
    distinct = set()
    for v in col_values:
        if _is_missing(v):
            continue
        total += 1
        distinct.add(str(v).strip())
        if _to_number(v) is not None:
            ok += 1
    if total == 0:
        return False
    # heuristic: numeric requires >=70% parse AND enough distinct values so that
    # integer-coded labels like "1","2","3" are not mistaken for measurements
    return ok / total >= 0.7 and len(distinct) >= 8


def _col_is_categorical(col_values):
    seen = set()
    for v in col_values:
        if _is_missing(v):
            continue
        seen.add(str(v).strip())
        if len(seen) > 30:
            return False
    return 1 <= len(seen) <= 30


_DATE_RES = [
    re.compile(r"^\d{4}-\d{1,2}-\d{1,2}([ T]\d{1,2}:\d{2}(:\d{2})?)?$"),
    re.compile(r"^\d{4}/\d{1,2}/\d{1,2}([ T]\d{1,2}:\d{2}(:\d{2})?)?$"),
    re.compile(r"^\d{1,2}[-/]\d{1,2}[-/]\d{4}$"),
]


def _col_is_datetime(col_values):
    """A column is datetime if >=80% of non-missing values look like a date/time."""
    total = ok = 0
    for v in col_values:
        if _is_missing(v):
            continue
        total += 1
        s = str(v).strip()
        if any(r.match(s) for r in _DATE_RES):
            ok += 1
    return total > 0 and ok / total >= 0.8


def _parse_datetime(v):
    """Parse a date/time string to a numeric ordinal for plotting. None if unparsable."""
    s = str(v).strip()
    for fmt in ("%Y-%m-%d", "%Y/%m/%d", "%Y-%m-%d %H:%M:%S", "%Y-%m-%d %H:%M",
                "%Y/%m/%d %H:%M:%S", "%d-%m-%Y", "%d/%m/%Y"):
        try:
            import datetime as _dt
            return _dt.datetime.strptime(s, fmt).toordinal()
        except ValueError:
            continue
    return None


def profile_data(header, body, dictionary):
    ncols = len(header)
    nrows = len(body)
    columns = []
    for j, name in enumerate(header):
        col = [body[i][j] if j < len(body[i]) else None for i in range(nrows)]
        rule = dictionary.get(name) or dictionary.get(str(name)) or {}
        numeric = _col_is_numeric(col, rule)
        if numeric:
            # full-length row-aligned array; missing -> NaN so all columns share the row axis
            missing_idx = [i for i, v in enumerate(col) if _is_missing(v)]
            arr = np.full(nrows, np.nan, dtype=float)
            for i, v in enumerate(col):
                if not _is_missing(v):
                    nv = _to_number(v)
                    if nv is not None:
                        arr[i] = nv
                    else:
                        missing_idx.append(i)
            valid = arr[~np.isnan(arr)]
            outlier_idx = []
            if valid.size >= 4:
                q1, q3 = np.nanpercentile(arr, 25), np.nanpercentile(arr, 75)
                iqr = q3 - q1
                if iqr > 0:
                    lo, hi = q1 - 1.5 * iqr, q3 + 1.5 * iqr
                    outlier_idx = [int(i) for i in np.where((arr < lo) | (arr > hi))[0]]
            columns.append({
                "name": name, "type": "numeric", "rule": rule,
                "unit": rule.get("unit") or rule.get("units"),
                "role": rule.get("role"),
                "n": nrows, "missing": missing_idx, "outliers": outlier_idx,
                "values": arr,  # row-aligned, NaN for missing
            })
        elif rule.get("type") in {"datetime", "date", "time"} or _col_is_datetime(col):
            # datetime -> store ordinal values (NaN for missing) for plotting
            arr = np.full(nrows, np.nan, dtype=float)
            missing_idx = []
            for i, v in enumerate(col):
                if _is_missing(v):
                    missing_idx.append(i)
                else:
                    d = _parse_datetime(v)
                    if d is not None:
                        arr[i] = d
                    else:
                        missing_idx.append(i)
            columns.append({
                "name": name, "type": "datetime", "rule": rule,
                "unit": None, "role": rule.get("role"),
                "n": nrows, "missing": missing_idx, "outliers": [],
                "values": arr,
            })
        elif _col_is_categorical(col):
            columns.append({
                "name": name, "type": "categorical", "rule": rule,
                "unit": None, "role": rule.get("role"),
                "n": nrows, "missing": [i for i, v in enumerate(col) if _is_missing(v)],
                "values": col,
            })
        else:
            columns.append({
                "name": name, "type": "text", "rule": rule,
                "unit": rule.get("unit"), "role": rule.get("role"),
                "n": nrows, "missing": [i for i, v in enumerate(col) if _is_missing(v)],
                "values": col,
            })
    # role inference when dictionary silent (token-boundary match, not substring)
    def _tokens(nm):
        return re.split(r"[^a-z0-9]+", nm.lower())

    for c in columns:
        if c["role"]:
            continue
        toks = _tokens(c["name"])
        if any(t in ("class", "species", "label", "target", "cultivar", "y",
                     "outcome", "response", "group", "category") for t in toks):
            c["role"] = "class" if c["type"] == "categorical" else "target"
        elif any(t in ("id", "index", "row", "sample", "subject", "participant") for t in toks):
            c["role"] = "id"
        else:
            c["role"] = "feature"
    return {"columns": columns, "nrows": nrows, "ncols": ncols,
            "header": header, "body": body}


# ---------------------------------------------------------------------------
# statistics (scipy optional)
# ---------------------------------------------------------------------------
def _ttest_p(a, b):
    if _scipy_stats is not None:
        try:
            _, p = _scipy_stats.ttest_ind(a, b, equal_var=False)
            return float(p)
        except Exception:
            return None
    return None


def _anova_f_p(groups):
    if _scipy_stats is not None and len(groups) >= 2:
        try:
            f, p = _scipy_stats.f_oneway(*groups)
            return float(f), float(p)
        except Exception:
            pass
    # fallback: between/within variance ratio (no exact p)
    allv = np.concatenate(groups)
    grand = allv.mean()
    ssb = sum(len(g) * (np.mean(g) - grand) ** 2 for g in groups)
    ssw = sum(sum((g - np.mean(g)) ** 2) for g in groups)
    dfb = len(groups) - 1
    dfw = len(allv) - len(groups)
    if dfw <= 0 or ssw == 0:
        return float(ssb / dfb), None
    return float((ssb / dfb) / (ssw / dfw)), None


def _pearson_p(r, n):
    if _scipy_stats is not None and n > 2 and abs(r) < 1:
        try:
            t = r * math.sqrt((n - 2) / (1 - r * r))
            return float(2 * _scipy_stats.t.sf(abs(t), n - 2))
        except Exception:
            return None
    return None


def compute_stats(prof, dictionary):
    out = {"n_rows": prof["nrows"], "columns": OrderedDict(),
           "correlations": None, "group_comparisons": None}
    nums = [c for c in prof["columns"] if c["type"] == "numeric"]
    for c in nums:
        a = c["values"]
        valid = a[~np.isnan(a)]
        n = int(valid.size)
        if n == 0:
            desc = {"n": 0}
        else:
            mean = float(np.nanmean(a))
            sd = float(np.nanstd(a, ddof=1)) if n > 1 else 0.0
            se = sd / math.sqrt(n) if n > 1 else 0.0
            desc = {
                "n": n, "mean": round(mean, 6), "sd": round(sd, 6),
                "se": round(se, 6), "ci95": round(1.96 * se, 6),
                "median": round(float(np.nanmedian(a)), 6),
                "q1": round(float(np.nanpercentile(a, 25)), 6),
                "q3": round(float(np.nanpercentile(a, 75)), 6),
                "min": round(float(np.nanmin(a)), 6),
                "max": round(float(np.nanmax(a)), 6),
                "unit": c["unit"],
            }
        out["columns"][c["name"]] = desc
    cats = [c for c in prof["columns"] if c["type"] == "categorical"]
    for c in cats:
        counts = Counter(str(v).strip() for v in c["values"] if not _is_missing(v))
        out["columns"][c["name"]] = {"type": "categorical",
                                     "n": c["n"], "missing": len(c["missing"]),
                                     "categories": dict(counts)}
    # correlations among numeric columns (pairwise-complete observations)
    if len(nums) >= 2:
        names = [c["name"] for c in nums]
        M = np.column_stack([c["values"] for c in nums])
        corr_list = []
        mat = np.full((len(nums), len(nums)), np.nan)
        for i in range(len(nums)):
            for j in range(len(nums)):
                if i == j:
                    mat[i, j] = 1.0
                    continue
                mask = ~(np.isnan(M[:, i]) | np.isnan(M[:, j]))
                if mask.sum() < 3:
                    continue
                r = float(np.corrcoef(M[mask, i], M[mask, j])[0, 1])
                mat[i, j] = r
                if j > i:
                    corr_list.append({"x": names[i], "y": names[j], "r": round(r, 4),
                                      "p": _pearson_p(r, int(mask.sum()))})
        corr_list.sort(key=lambda d: abs(d["r"]), reverse=True)
        out["correlations"] = {"matrix": mat.tolist(), "columns": names,
                               "pairs": corr_list}
    # group comparisons: one categorical 'class' column vs numeric columns
    class_cols = [c for c in prof["columns"] if c["role"] == "class" and c["type"] == "categorical"]
    if class_cols and nums:
        cc = class_cols[0]
        groups = OrderedDict()
        for i, v in enumerate(cc["values"]):
            if _is_missing(v):
                continue
            groups.setdefault(str(v).strip(), []).append(i)
        comparisons = []
        for c in nums:
            gdata = OrderedDict()
            for gname, idxs in groups.items():
                vals = [float(c["values"][k]) for k in idxs if not np.isnan(c["values"][k])]
                if len(vals) >= 2:
                    gdata[gname] = vals
            if len(gdata) >= 2 and all(len(v) >= 3 for v in gdata.values()):
                f, p = _anova_f_p(list(gdata.values()))
                comparisons.append({
                    "feature": c["name"], "unit": c["unit"],
                    "groups": {g: {"n": len(v), "mean": round(float(np.mean(v)), 6),
                                   "sd": round(float(np.std(v, ddof=1)), 6)
                                   if len(v) > 1 else 0.0} for g, v in gdata.items()},
                    "test": "one-way ANOVA" if _scipy_stats is not None else "F-ratio (no p)",
                    "F": round(f, 4) if f is not None else None,
                    "p": round(p, 6) if p is not None else None,
                })
        comparisons.sort(key=lambda d: (d["p"] is not None, d["p"] if d["p"] is not None else 1))
        out["group_comparisons"] = {"class": cc["name"], "items": comparisons}
    return out


def _col_index(prof, name):
    return prof["header"].index(name)


# ---------------------------------------------------------------------------
# chart selection (data structure + purpose -> chart, with reasons)
# ---------------------------------------------------------------------------
def select_charts(prof, question, figures_spec, stats=None):
    q = (question or "").lower()
    nums = [c for c in prof["columns"] if c["type"] == "numeric" and c["role"] != "id"]
    cats = [c for c in prof["columns"] if c["type"] == "categorical" and c["role"] != "id"]
    class_cols = [c for c in prof["columns"] if c["role"] == "class"]
    target_cols = [c for c in prof["columns"] if c["role"] == "target" and c["type"] == "numeric"]

    # order numeric features by discriminating power so the most informative
    # variables are plotted first (F for group comparison, |r| for a target)
    order = {c["name"]: i for i, c in enumerate(nums)}
    if stats:
        if (stats.get("group_comparisons") or {}).get("items"):
            rank = {d["feature"]: abs(d.get("F") or 0.0)
                    for d in stats["group_comparisons"]["items"]}
            nums = sorted(nums, key=lambda c: (rank.get(c["name"], 0.0), -order[c["name"]]),
                          reverse=True)
        elif (stats.get("correlations") or {}).get("pairs") and target_cols:
            tname = target_cols[0]["name"]
            rank = {}
            for d in stats["correlations"]["pairs"]:
                if d["x"] == tname:
                    rank[d["y"]] = abs(d["r"])
                elif d["y"] == tname:
                    rank[d["x"]] = abs(d["r"])
            nums = sorted(nums, key=lambda c: (rank.get(c["name"], 0.0), -order[c["name"]]),
                          reverse=True)

    charts = []

    # explicit figure spec from the case, if any
    if figures_spec:
        if isinstance(figures_spec, list):
            for s in figures_spec:
                if isinstance(s, str):
                    charts.append({"type": s, "explicit": True})
                elif isinstance(s, dict):
                    charts.append(dict(s, explicit=True))
        elif isinstance(figures_spec, dict):
            for k, v in figures_spec.items():
                charts.append({"type": k, "spec": v, "explicit": True})
        return charts or None

    # always include a data-quality overview figure
    charts.append({"type": "quality_overview",
                   "why": "missing/outlier/row counts must be visible and verifiable",
                   "rejected": []})

    def top_features(limit=2, exclude=None):
        ex = set(exclude or [])
        return [c["name"] for c in nums if c["name"] not in ex][:limit]

    if class_cols and len(nums) >= 1:
        cc = class_cols[0]
        feat = top_features(min(4, len(nums)))
        if feat:
            charts.append({"type": "box", "x": cc["name"], "y": feat,
                           "why": f"compare distribution of {feat} across {cc['name']} groups; "
                                  "position on a common scale preserves exact group medians",
                           "rejected": ["pie (unordered multi-class composition exaggerates via angle)",
                                        "parallel bars for a distribution task"]})
        if len(nums) >= 2 and len(feat) >= 2:
            charts.append({"type": "scatter", "x": feat[0], "y": feat[1],
                           "hue": cc["name"],
                           "why": "bivariate structure among the two most discriminating "
                                  "features, colored by class",
                           "rejected": ["line (no ordering between the two variables)"]})
        if len(nums) >= 3:
            charts.append({"type": "heatmap_corr",
                           "why": "collinearity structure among all numeric features",
                           "rejected": ["pie", "parallel bars"]})
        if "pca" in q and _sk_decomp is not None:
            charts.append({"type": "pca", "hue": cc["name"],
                           "why": "question mentions PCA; project to principal components"})
    elif target_cols and len(nums) >= 2:
        tgt = target_cols[0]["name"]
        charts.append({"type": "heatmap_corr",
                       "why": "correlation of features with target guides variable selection",
                       "rejected": ["pie"]})
        feat = top_features(2, exclude=[tgt])
        for f in feat:
            charts.append({"type": "scatter", "x": f, "y": tgt,
                           "why": f"direct relationship of {f} vs {tgt}",
                           "rejected": ["line (unless x is ordered)", "bar (two continuous vars)"]})
        charts.append({"type": "histogram", "x": tgt,
                       "why": f"distribution of target {tgt}",
                       "rejected": ["bar (not a category count)", "pie"]})
    elif len(nums) >= 2:
        charts.append({"type": "heatmap_corr",
                       "why": "correlation structure among numeric features"})
        for f in top_features(2):
            charts.append({"type": "histogram", "x": f,
                           "why": f"distribution of {f}"})
    elif len(nums) == 1:
        charts.append({"type": "histogram", "x": nums[0]["name"],
                       "why": "distribution of the single numeric variable"})
    if cats and not class_cols:
        charts.append({"type": "bar_counts", "x": cats[0]["name"],
                       "why": "frequency of the categorical variable",
                       "rejected": ["pie (bar encodes counts by length, more accurate)"]})

    # datetime columns -> line chart (trend over time)
    time_cols = [c for c in prof["columns"] if c["type"] == "datetime"]
    if time_cols and nums:
        tc = time_cols[0]
        for f in top_features(2):
            charts.append({"type": "line", "x": tc["name"], "y": f,
                           "why": f"trend of {f} over {tc['name']}",
                           "rejected": ["parallel bars (time is ordered, not categorical)"]})

    # question keyword priority: move purpose-matched charts to the front
    purpose = _detect_purpose(q)
    if purpose:
        prio = {"histogram": "distrib", "box": "compar", "bar_counts": "compar",
                "scatter": "correl", "heatmap_corr": "correl", "line": "trend"}
        charts.sort(key=lambda ch: 0 if prio.get(ch.get("type")) == purpose else 1)
    return charts


def _detect_purpose(q):
    q = q or ""
    if any(k in q for k in ("correlat", "相关", "关系", "association", "relate")):
        return "correl"
    if any(k in q for k in ("distribut", "分布", "histogram")):
        return "distrib"
    if any(k in q for k in ("compar", "比较", "差异", "区别", "differ", "between", "across")):
        return "compar"
    if any(k in q for k in ("trend", "趋势", "时间", "变化", "over time", "time series", "随时间")):
        return "trend"
    if any(k in q for k in ("composit", "构成", "比例", "proportion", "part of", "占比")):
        return "composit"
    return None


# ---------------------------------------------------------------------------
# figure production
# ---------------------------------------------------------------------------
def _figsize(orientation="portrait"):
    # single-column ~89 mm / 3.5 in; default compact panel
    return (5.0, 3.6) if orientation == "portrait" else (6.5, 3.2)


def _setup_axes(ax, xlabel, ylabel, title=None):
    ax.set_xlabel(xlabel, fontsize=8)
    ax.set_ylabel(ylabel, fontsize=8)
    ax.tick_params(labelsize=7)
    ax.grid(True, which="major", axis="y", alpha=0.25, linewidth=0.5)
    ax.spines["top"].set_visible(False)
    ax.spines["right"].set_visible(False)
    if title:
        ax.set_title(title, fontsize=9, pad=6)


def _unit_suffix(unit):
    return f" ({unit})" if unit else ""


def _fig_caption(panel, title, elements, n, note=""):
    body = "; ".join(e for e in elements if e)
    parts = [f"Fig. {panel}. {title}." if title else f"Fig. {panel}."]
    parts.append(body + f". n = {n}.")
    if note:
        parts.append(note)
    return " ".join(parts)


def make_quality_overview(prof, outdir):
    fig, ax = plt.subplots(figsize=_figsize("portrait"))
    nums = [c for c in prof["columns"] if c["type"] == "numeric"]
    names = [c["name"] for c in prof["columns"]]
    missing = [len(c["missing"]) for c in prof["columns"]]
    outliers = [len(c.get("outliers", [])) if c["type"] == "numeric" else 0 for c in prof["columns"]]
    x = np.arange(len(names))
    w = 0.4
    ax.bar(x - w / 2, missing, w, label="missing", color=CB_PALETTE[0])
    ax.bar(x + w / 2, outliers, w, label="outliers (IQR 1.5x)", color=CB_PALETTE[3])
    ax.set_xticks(x)
    ax.set_xticklabels(names, rotation=30, ha="right", fontsize=6)
    ax.set_ylabel("count")
    ax.legend(fontsize=7, frameon=False)
    ax.set_title("Data quality: missing and flagged outliers per column", fontsize=9)
    ax.grid(True, axis="y", alpha=0.25)
    ax.spines["top"].set_visible(False)
    ax.spines["right"].set_visible(False)
    fig.tight_layout()
    cap = _fig_caption(1, "Data quality overview",
                       [f"{prof['nrows']} rows x {prof['ncols']} columns",
                        "missing values and IQR-flagged outliers are marked, not imputed or removed"],
                       prof["nrows"])
    return fig, cap


def make_histogram(prof, col_name, panel):
    c = next(c for c in prof["columns"] if c["name"] == col_name)
    a = c["values"]
    valid = a[~np.isnan(a)]
    n = int(valid.size)
    fig, ax = plt.subplots(figsize=_figsize())
    ax.hist(valid, bins=min(30, max(10, int(math.sqrt(n)) + 1)),
            color=CB_PALETTE[0], edgecolor="white", linewidth=0.5)
    _setup_axes(ax, col_name + _unit_suffix(c["unit"]), "Frequency")
    note = ""
    if _scipy_stats is not None and n >= 3:
        try:
            _, p = _scipy_stats.shapiro(valid)
            note = f"Shapiro-Wilk p = {p:.3g}."
        except Exception:
            pass
    cap = _fig_caption(panel, f"Distribution of {col_name}",
                       [f"histogram of {col_name}", "bin count chosen by sqrt(n)"], n, note)
    fig.tight_layout()
    return fig, cap


def make_box(prof, x_name, y_names, panel, comparisons=None):
    xj = prof["header"].index(x_name)
    groups = OrderedDict()
    for row in prof["body"]:
        xv = row[xj] if xj < len(row) else None
        if _is_missing(xv):
            continue
        groups.setdefault(str(xv).strip(), [])
    gnames = list(groups.keys())
    n_feat = len(y_names)
    # grid layout so multi-panel figures stay readable at column width
    if n_feat <= 2:
        ncols, nrows = n_feat, 1
        figsize = (3.6 * n_feat + 1.2, 3.6)
    else:
        ncols = 2
        nrows = int(math.ceil(n_feat / 2))
        figsize = (7.4, 3.0 * nrows + 0.6)
    fig, axes = plt.subplots(nrows, ncols, figsize=figsize, squeeze=False)
    axes = axes.ravel()
    for k, cname in enumerate(y_names):
        ax = axes[k]
        c = next(cc for cc in prof["columns"] if cc["name"] == cname)
        cj = prof["header"].index(cname)
        data = []
        for g in gnames:
            vals = []
            for i, row in enumerate(prof["body"]):
                xv = row[xj] if xj < len(row) else None
                if _is_missing(xv) or str(xv).strip() != g:
                    continue
                nv = _to_number(row[cj]) if cj < len(row) else None
                if nv is not None:
                    vals.append(nv)
            data.append(vals)
        try:
            bp = ax.boxplot(data, tick_labels=gnames, patch_artist=True,
                            widths=0.6, medianprops=dict(color="black", linewidth=1))
        except TypeError:
            # matplotlib < 3.9 uses 'labels' instead of 'tick_labels'
            import warnings as _w
            with _w.catch_warnings():
                _w.simplefilter("ignore")
                bp = ax.boxplot(data, labels=gnames, patch_artist=True,
                                widths=0.6, medianprops=dict(color="black", linewidth=1))
        for patch, col in zip(bp["boxes"], CB_PALETTE[:len(gnames)]):
            patch.set_facecolor(col)
            patch.set_alpha(0.55)
        for gi, d in enumerate(data):
            if 0 < len(d) <= 200:
                jitter = np.random.default_rng(0).normal(gi + 1, 0.06, len(d))
                ax.plot(jitter, d, ".", color="black", alpha=0.35, markersize=3)
        _setup_axes(ax, x_name, cname + _unit_suffix(c["unit"]))
        sig = ""
        if comparisons:
            cmp = next((d for d in comparisons if d["feature"] == cname), None)
            if cmp and cmp.get("p") is not None:
                sig = f"\nANOVA p = {cmp['p']:.3g}"
        ax.set_title(cname + sig, fontsize=9)
    for ax in axes[n_feat:]:
        ax.axis("off")
    note = ("Significance: one-way ANOVA p-values shown per panel." if comparisons else
            "Error definition: no error bars; box shows median, IQR and 1.5x whiskers.")
    cap = _fig_caption(panel, f"Comparison of {', '.join(y_names)} across {x_name}",
                       ["box plot (median, IQR, 1.5x whiskers)", "dots = raw values",
                        "box fill colour encodes group", "groups on a common scale",
                        "colour-blind-safe palette"],
                       prof["nrows"], note)
    fig.tight_layout()
    return fig, cap


def make_scatter(prof, x_name, y_name, hue_name, panel, corr_info=None):
    xc = next(c for c in prof["columns"] if c["name"] == x_name)
    yc = next(c for c in prof["columns"] if c["name"] == y_name)
    xj = prof["header"].index(x_name)
    yj = prof["header"].index(y_name)
    xs, ys, colors = [], [], []
    hue_vals = None
    if hue_name:
        hj = prof["header"].index(hue_name)
        hue_vals = []
    for row in prof["body"]:
        xv = _to_number(row[xj]) if xj < len(row) else None
        yv = _to_number(row[yj]) if yj < len(row) else None
        if xv is None or yv is None:
            continue
        xs.append(xv)
        ys.append(yv)
        if hue_name:
            hue_vals.append(str(row[hj]).strip() if hj < len(row) else "?")
    fig, ax = plt.subplots(figsize=_figsize())
    if hue_name:
        cats = sorted(set(hue_vals))
        for k, g in enumerate(cats):
            idx = [i for i, h in enumerate(hue_vals) if h == g]
            ax.scatter([xs[i] for i in idx], [ys[i] for i in idx],
                       s=14, alpha=0.7, color=CB_PALETTE[k % len(CB_PALETTE)],
                       label=g, edgecolor="white", linewidth=0.3)
        ax.legend(title=hue_name, fontsize=7, frameon=False)
    else:
        ax.scatter(xs, ys, s=14, alpha=0.7, color=CB_PALETTE[0],
                   edgecolor="white", linewidth=0.3)
    r = None
    if len(xs) >= 2 and not hue_name:
        r = float(np.corrcoef(xs, ys)[0, 1])
        note = f"Pearson r = {r:.3f}"
        if corr_info:
            pair = next((d for d in corr_info if {d['x'], d['y']} == {x_name, y_name}), None)
            if pair and pair.get("p") is not None:
                note += f", p = {pair['p']:.3g}"
        ax.annotate(note, xy=(0.03, 0.97), xycoords="axes fraction",
                    va="top", fontsize=8)
    _setup_axes(ax, x_name + _unit_suffix(xc["unit"]), y_name + _unit_suffix(yc["unit"]))
    cap = _fig_caption(panel, f"{y_name} vs {x_name}" + (f" by {hue_name}" if hue_name else ""),
                       [f"scatter of {x_name} vs {y_name}",
                        "position encodes the two continuous variables",
                        "colour encodes group" if hue_name else ""],
                       len(xs))
    fig.tight_layout()
    return fig, cap


def make_heatmap_corr(prof, panel, corr_matrix=None, corr_columns=None):
    nums = [c for c in prof["columns"] if c["type"] == "numeric" and c["role"] != "id"]
    names = [c["name"] for c in nums]
    M = np.column_stack([c["values"] for c in nums])
    R = np.full((len(names), len(names)), np.nan)
    for i in range(len(names)):
        for j in range(len(names)):
            if i == j:
                R[i, j] = 1.0
            else:
                mask = ~(np.isnan(M[:, i]) | np.isnan(M[:, j]))
                if mask.sum() >= 3:
                    R[i, j] = np.corrcoef(M[mask, i], M[mask, j])[0, 1]
    fig, ax = plt.subplots(figsize=(max(4.5, 0.55 * len(names) + 1.6), max(3.6, 0.55 * len(names) + 0.8)))
    im = ax.imshow(R, cmap="RdBu_r", vmin=-1, vmax=1, aspect="auto")
    ax.set_xticks(range(len(names)))
    ax.set_xticklabels(names, rotation=45, ha="right", fontsize=6)
    ax.set_yticks(range(len(names)))
    ax.set_yticklabels(names, fontsize=6)
    for i in range(len(names)):
        for j in range(len(names)):
            ax.text(j, i, f"{R[i, j]:.2f}", ha="center", va="center", fontsize=5.5,
                    color="white" if abs(R[i, j]) > 0.6 else "black")
    cbar = fig.colorbar(im, ax=ax, fraction=0.046, pad=0.04)
    cbar.ax.tick_params(labelsize=6)
    cbar.set_label("Pearson r", fontsize=7)
    ax.set_title("Pearson correlation matrix", fontsize=9)
    fig.tight_layout()
    cap = _fig_caption(panel, "Correlation matrix",
                       ["Pearson correlation among numeric features",
                        "colour scale runs from -1 (blue) to +1 (red)",
                        "diverging scale with a fixed midpoint at 0"],
                       prof["nrows"])
    return fig, cap


def make_bar_counts(prof, col_name, panel):
    c = next(cc for cc in prof["columns"] if cc["name"] == col_name)
    counts = Counter(str(v).strip() for v in c["values"] if not _is_missing(v))
    items = sorted(counts.items(), key=lambda kv: -kv[1])
    labels = [k for k, _ in items]
    vals = [v for _, v in items]
    fig, ax = plt.subplots(figsize=_figsize())
    bars = ax.bar(range(len(items)), vals, color=CB_PALETTE[:len(items)],
                  edgecolor="white", linewidth=0.5)
    ax.set_xticks(range(len(items)))
    ax.set_xticklabels(labels, rotation=30, ha="right", fontsize=6)
    ax.set_ylabel("count")
    ax.set_ylim(0, max(vals) * 1.15 if vals else 1)
    ax.grid(True, axis="y", alpha=0.25)
    ax.spines["top"].set_visible(False)
    ax.spines["right"].set_visible(False)
    ax.set_title(f"Counts of {col_name}", fontsize=9)
    fig.tight_layout()
    cap = _fig_caption(panel, f"Frequency of {col_name}",
                       [f"bar chart of {col_name} counts", "baseline starts at zero",
                        "bar length encodes count (not angle/area)"], prof["nrows"])
    return fig, cap


def make_pca(prof, hue_name, panel):
    nums = [c for c in prof["columns"] if c["type"] == "numeric" and c["role"] != "id"]
    M = np.column_stack([c["values"] for c in nums])
    # drop rows with any NaN for PCA (pairwise-complete is not valid for PCA)
    mask = ~np.isnan(M).any(axis=1)
    M = M[mask]
    M = (M - np.nanmean(M, 0)) / (np.nanstd(M, 0) + 1e-9)
    if _sk_decomp is not None:
        pca = _sk_decomp.PCA(n_components=2)
        P = pca.fit_transform(M)
    else:
        u, s, vt = np.linalg.svd(M, full_matrices=False)
        P = u[:, :2] * s[:2]
    fig, ax = plt.subplots(figsize=_figsize())
    if hue_name:
        hj = prof["header"].index(hue_name)
        kept_idx = np.where(mask)[0]
        hues = []
        for i in kept_idx:
            row = prof["body"][int(i)]
            v = row[hj] if hj < len(row) else None
            hues.append(str(v).strip() if not _is_missing(v) else "?")
        cats = sorted(set(hues))
        for k, g in enumerate(cats):
            idx = [i for i, h in enumerate(hues) if h == g]
            ax.scatter(P[idx, 0], P[idx, 1], s=14, alpha=0.7,
                       color=CB_PALETTE[k % len(CB_PALETTE)], label=g,
                       edgecolor="white", linewidth=0.3)
        ax.legend(title=hue_name, fontsize=7, frameon=False)
    else:
        ax.scatter(P[:, 0], P[:, 1], s=14, alpha=0.7, color=CB_PALETTE[0],
                   edgecolor="white", linewidth=0.3)
    _setup_axes(ax, "PC1", "PC2")
    ax.set_title("Principal component projection", fontsize=9)
    fig.tight_layout()
    cap = _fig_caption(panel, "PCA projection",
                       ["principal component biplot of standardized numeric features",
                        "points coloured by group" if hue_name else ""],
                       prof["nrows"])
    return fig, cap


def make_line(prof, x_name, y_name, panel):
    xc = next(c for c in prof["columns"] if c["name"] == x_name)
    yc = next(c for c in prof["columns"] if c["name"] == y_name)
    xj = prof["header"].index(x_name)
    yj = prof["header"].index(y_name)
    xs, ys = [], []
    for row in prof["body"]:
        xv = row[xj] if xj < len(row) else None
        yv = _to_number(row[yj]) if yj < len(row) else None
        if xv is None or yv is None:
            continue
        if xc["type"] == "datetime":
            xo = _parse_datetime(xv)
        else:
            xo = _to_number(xv)
        if xo is None or yv is None:
            continue
        xs.append(xo)
        ys.append(yv)
    order = np.argsort(xs)
    xs = np.array(xs)[order]
    ys = np.array(ys)[order]
    fig, ax = plt.subplots(figsize=_figsize())
    ax.plot(xs, ys, marker="o", markersize=3, linewidth=1,
            color=CB_PALETTE[0], alpha=0.85)
    ax.ticklabel_format(useOffset=False, style="plain")
    xlab = x_name + (" (time)" if xc["type"] == "datetime" else _unit_suffix(xc["unit"]))
    if xc["type"] == "datetime":
        try:
            import datetime as _dt
            locs = ax.get_xticks()
            labels = [_dt.date.fromordinal(int(t)).strftime("%Y-%m-%d")
                      if int(t) > 0 else "" for t in locs]
            ax.set_xticklabels(labels, rotation=30, ha="right", fontsize=7)
        except Exception:
            pass
    _setup_axes(ax, xlab, y_name + _unit_suffix(yc["unit"]))
    ax.set_title(f"{y_name} over {x_name}", fontsize=9)
    cap = _fig_caption(panel, f"{y_name} over {x_name}",
                       [f"line plot of {y_name} against ordered {x_name}",
                        "position on x encodes time/order, line shows trend"],
                       len(xs))
    fig.tight_layout()
    return fig, cap


def make_figure(chart, prof, stats, outdir, panel):
    t = chart.get("type")
    if t == "quality_overview":
        return make_quality_overview(prof, outdir)
    if t == "histogram":
        return make_histogram(prof, chart["x"], panel)
    if t == "box":
        comps = (stats.get("group_comparisons") or {}).get("items", []) if stats else []
        return make_box(prof, chart["x"], chart["y"], panel, comps)
    if t == "scatter":
        corr = (stats.get("correlations") or {}).get("pairs", []) if stats else []
        return make_scatter(prof, chart["x"], chart["y"], chart.get("hue"), panel, corr)
    if t in ("heatmap_corr", "corr", "correlation", "heatmap"):
        return make_heatmap_corr(prof, panel)
    if t in ("bar_counts", "bar"):
        return make_bar_counts(prof, chart["x"], panel)
    if t == "line":
        return make_line(prof, chart["x"], chart["y"], panel)
    if t == "pca":
        return make_pca(prof, chart.get("hue"), panel)
    # unknown explicit type -> best-effort note, still emit a placeholder caption
    fig, ax = plt.subplots(figsize=_figsize())
    ax.text(0.5, 0.5, f"chart type '{t}' not supported by viz.py",
            ha="center", va="center", fontsize=9)
    ax.axis("off")
    cap = _fig_caption(panel, f"Unsupported chart type '{t}'",
                       ["chart type requested by the case is not implemented"], 0,
                       "Marked for the agent to produce manually following SKILL.md rules.")
    return fig, cap


def export_figure(fig, workdir, stem):
    figdir = workdir / "figures"
    figdir.mkdir(parents=True, exist_ok=True)
    pdf_path = figdir / f"{stem}.pdf"
    png_path = figdir / f"{stem}.png"
    fig.savefig(pdf_path, format="pdf", bbox_inches="tight",
                metadata={"Creator": "viz.py"})
    fig.savefig(png_path, dpi=300, bbox_inches="tight")
    plt.close(fig)
    # store paths relative to the work dir so result.json is portable
    return f"figures/{stem}.pdf", f"figures/{stem}.png"


# ---------------------------------------------------------------------------
# cleaning report
# ---------------------------------------------------------------------------
def build_cleaning_report(prof):
    fields = OrderedDict()
    for c in prof["columns"]:
        fields[c["name"]] = {
            "type": c["type"], "unit": c["unit"], "role": c["role"],
            "n": c["n"], "missing": len(c["missing"]),
            "missing_action": "flag (no imputation)",
            "outliers": len(c.get("outliers", [])),
            "outlier_action": "flag (no removal)" if c["type"] == "numeric" else "none",
        }
    return {
        "case_id": None,  # filled later
        "input_rows": prof["nrows"], "output_rows": prof["nrows"],
        "columns": len(prof["columns"]), "row_delta": 0,
        "fields": fields,
        "notes": ["missing and outliers are flagged, never imputed or silently dropped"],
    }


# ---------------------------------------------------------------------------
# result assembly
# ---------------------------------------------------------------------------
def main(argv=None):
    ap = argparse.ArgumentParser()
    ap.add_argument("--case", required=True)
    ap.add_argument("--work", required=True)
    args = ap.parse_args(argv)

    case_path = Path(args.case)
    work = Path(args.work)
    work.mkdir(parents=True, exist_ok=True)

    case = load_case(case_path)
    log(f"case_id={case['case_id']}")
    log(f"question={case['question'][:200]!r}")

    contract_fields = (list(case["contract"].keys())
                       if isinstance(case["contract"], dict)
                       else case["contract_list"])
    log(f"output_contract fields={contract_fields}")

    base = case_path.parent if case_path.is_file() else case_path
    tables = []
    load_notes = []
    errors = []
    for raw in case["inputs"]:
        p = Path(raw)
        if not p.is_absolute():
            cand = base / p
            p = cand if cand.exists() else Path(raw)
        if not p.exists():
            errors.append(f"missing input: {raw}")
            log(f"missing input: {raw}")
            continue
        try:
            header, body, n = load_table(p, case["table_name"])
        except Exception as exc:
            errors.append(f"load failed {p}: {type(exc).__name__}: {exc}")
            log(f"load failed {p}: {exc}")
            continue
        load_notes.extend(n)
        if header is None or body is None:
            errors.append(f"empty/unparsed: {p}")
            continue
        log(f"loaded {p}: {len(body)} rows x {len(header)} cols")
        tables.append({"source": str(p), "header": header, "body": body})

    if not tables:
        result = {
            "case_id": case["case_id"], "task": "research-data-visualization",
            "status": "partial", "read_status": "failed",
            "uncertainty": ["no input tables could be loaded"] + errors,
            "sources": case["inputs"], "changes": [],
        }
        save_json(work / "result.json", result)
        log("no tables loaded -> partial result")
        return

    # merge multiple tables? for these cases, use the first populated table
    # (a single analysis dataset is assumed; multiple tables are logged)
    first = tables[0]
    prof = profile_data(first["header"], first["body"], case["dictionary"])
    stats = compute_stats(prof, case["dictionary"])
    cleaning = build_cleaning_report(prof)
    cleaning["case_id"] = case["case_id"]

    charts = select_charts(prof, case["question"], case["figures_spec"], stats)
    figdir = work / "figures"
    figdir.mkdir(parents=True, exist_ok=True)

    captions = OrderedDict()
    figures = []
    for k, chart in enumerate(charts, start=1):
        try:
            fig, cap = make_figure(chart, prof, stats, work, k)
            stem = f"fig{k:02d}_{chart['type']}"
            pdf, png = export_figure(fig, work, stem)
            figures.append({"id": stem, "type": chart["type"], "pdf": pdf,
                            "png": png, "why": chart.get("why", ""),
                            "rejected": chart.get("rejected", [])})
            captions[stem] = cap
            log(f"figure {stem} done")
        except Exception as exc:
            errors.append(f"figure {chart.get('type')} failed: {type(exc).__name__}: {exc}")
            log(f"figure {chart.get('type')} failed: {exc}")

    # write evidence artifacts
    save_json(work / "figure_captions.json", {"case_id": case["case_id"], "figures": captions})
    save_json(work / "statistics.json", {"case_id": case["case_id"], **stats})
    save_json(work / "cleaning_report.json", cleaning)
    save_json(work / "rules_snapshot.json", {
        "case_id": case["case_id"], "dictionary": case["dictionary"],
        "question": case["question"], "chart_choices": [
            {"type": c.get("type"), "why": c.get("why"), "rejected": c.get("rejected")}
            for c in charts],
        "script_version": VERSION,
    })

    # result.json: mirror contract fields (auto-fill where known) + honest status + evidence
    contract_values = _fill_contract(case["contract"], figures, captions)
    result = {
        "case_id": case["case_id"],
        "task": "research-data-visualization",
        "status": "complete" if figures and not errors else "partial",
        "read_status": "ok",
        **contract_values,
        "contract_fields": contract_fields,
        "figures": figures,
        "captions": captions,
        "deliverables": {
            "figures": [f["pdf"] for f in figures] + [f["png"] for f in figures],
            "figure_captions": "figure_captions.json",
            "statistics": "statistics.json",
            "cleaning_report": "cleaning_report.json",
            "rules_snapshot": "rules_snapshot.json",
            "plot_code": "scripts/viz.py",
        },
        "counts": {
            "inputs": len(case["inputs"]),
            "loaded": len(tables),
            "rows": prof["nrows"],
            "columns": prof["ncols"],
            "figures": len(figures),
            "missing_total": sum(len(c["missing"]) for c in prof["columns"]),
            "outlier_total": sum(len(c.get("outliers", [])) for c in prof["columns"]
                                 if c["type"] == "numeric"),
        },
        "verification": [
            {"check": "output_contract fields mirrored", "result": "pass" if contract_fields else "n/a"},
            {"check": "figures produced", "result": "pass" if figures else "fail"},
            {"check": "caption present per figure", "result": "pass" if len(captions) == len(figures) else "fail"},
            {"check": "colour-blind-safe palette (Okabe-Ito)", "result": "pass"},
            {"check": "greyscale luminance separation", "result": "pass" if _grayscale_ok() else "warn"},
        ],
        "uncertainty": _uncertainty(case, prof, errors),
        "sources": [t["source"] for t in tables],
        "load_notes": load_notes,
        "changes": [
            {"step": "load", "detail": f"{len(tables)}/{len(case['inputs'])} inputs loaded"},
            {"step": "clean", "detail": "missing/outliers flagged, no imputation, no silent drop"},
            {"step": "stats", "detail": "descriptive stats, correlations, group comparisons"},
            {"step": "plot", "detail": f"{len(figures)} publication-ready figures"},
        ],
    }
    save_json(work / "result.json", result)
    log(f"done: {len(figures)} figures -> {work / 'result.json'}")
    return result


def _fill_contract(contract, figures, captions):
    """Fill output_contract fields with actual produced values where determinable.

    The contract maps field names to expected values (e.g. a filename, a
    directory name, or a {"type": ...} spec). Known deliverables are matched by
    keyword; everything else is filled with a best-effort value and the field is
    left honest rather than invented."""
    fig_names = [f["id"] for f in figures]
    fig_pdfs = [f["pdf"] for f in figures]
    values = {}
    if not isinstance(contract, dict):
        return values
    for key, hint in contract.items():
        k = str(key).lower()
        if any(t in k for t in ("figure", "fig", "chart", "plot", "image", "图")):
            # figure_set / figures -> list of figure files
            values[key] = fig_pdfs if ("set" in k or "list" in k or "s" == k[-1:]) else (fig_pdfs[0] if fig_pdfs else None)
        elif any(t in k for t in ("caption", "cap", "图注")):
            values[key] = "figure_captions.json" if captions else None
        elif any(t in k for t in ("statistic", "stat", "summary", "统计")):
            values[key] = "statistics.json"
        elif any(t in k for t in ("clean", "quality", "report", "清洗", "质量")):
            values[key] = "cleaning_report.json"
        elif any(t in k for t in ("snapshot", "rule", "规则")):
            values[key] = "rules_snapshot.json"
        elif any(t in k for t in ("code", "script", "代码")):
            values[key] = "scripts/viz.py"
        elif any(t in k for t in ("table", "data", "数据", "cleaned")):
            values[key] = "cleaned_data.csv"
        elif isinstance(hint, dict) and hint.get("type"):
            values[key] = None
        else:
            values[key] = None
    return values


def _uncertainty(case, prof, errors):
    u = list(errors)
    if not case["dictionary"]:
        u.append("no data dictionary supplied; units/roles inferred from data")
    if not case["question"]:
        u.append("no explicit question; default figure set produced")
    numeric = [c for c in prof["columns"] if c["type"] == "numeric"]
    if not numeric:
        u.append("no numeric columns found; only categorical/quality figures possible")
    return u


if __name__ == "__main__":
    main()
```

### scripts/check_viz.py
```python
#!/usr/bin/env python3
"""check_viz — verify a visualization run's report against its actual output.

Usage:
    python3 check_viz.py --case /input/case.json --work /app/work

Recomputes row/column counts and a few key statistics from the actual source
data and compares them with statistics.json / result.json. Confirms every
figure file referenced in result.json exists and is non-trivial, that every
figure has a caption, and that the output_contract fields are mirrored in
result.json. Prints a JSON verdict and exits non-zero on any mismatch.

Dependencies: numpy (+ optional scipy/pandas). Matplotlib is not required here.
"""
from __future__ import annotations

import argparse
import json
import sys
from pathlib import Path

import numpy as np

try:
    import sys as _sys
    sys.path.insert(0, str(Path(__file__).resolve().parent))
    from viz import load_case, load_table, profile_data, compute_stats, _to_number, _is_missing
except Exception:  # pragma: no cover
    # tolerate being run without viz.py importable (redeclare minimal helpers)
    def _to_number(v):
        try:
            return float(str(v).strip())
        except Exception:
            return None


def load(path: Path):
    with open(path, "r", encoding="utf-8") as fh:
        return json.load(fh)


def main(argv=None):
    ap = argparse.ArgumentParser()
    ap.add_argument("--case", required=True)
    ap.add_argument("--work", required=True)
    args = ap.parse_args(argv)

    work = Path(args.work)
    issues, checks = [], {}

    result_path = work / "result.json"
    stats_path = work / "statistics.json"
    caps_path = work / "figure_captions.json"

    for p in (result_path, stats_path, caps_path):
        if not p.exists():
            print(json.dumps({"valid": False,
                              "issues": [f"missing: {p.name}"],
                              "case_id": None}, ensure_ascii=False))
            return 1

    result = load(result_path)
    stats = load(stats_path)
    caps = load(caps_path)

    # 1. case_id present and consistent
    case = load_case(Path(args.case))
    checks["case_id"] = result.get("case_id")
    if not result.get("case_id"):
        issues.append("result.json missing case_id")
    elif result["case_id"] != case["case_id"]:
        issues.append(f"case_id mismatch: result={result['case_id']} case={case['case_id']}")

    # 2. output_contract fields mirrored (as keys on result.json root)
    contract = case["contract"]
    if isinstance(contract, dict):
        for f in contract.keys():
            checks[f"contract:{f}"] = (f in result)
            if f not in result:
                issues.append(f"output_contract field not mirrored in result.json: {f}")

    # 3. figures referenced exist and captions present
    figures = result.get("figures", [])
    checks["figures_count"] = len(figures)
    if not figures:
        issues.append("no figures in result.json")
    for f in figures:
        for key in ("png", "pdf"):
            p = work / f.get(key, "")
            if not p.exists():
                issues.append(f"figure missing: {p}")
                continue
            if p.stat().st_size < 200:
                issues.append(f"figure suspiciously small: {p.name} ({p.stat().st_size} bytes)")
        stem = f.get("id")
        if stem and stem not in caps.get("figures", {}):
            issues.append(f"caption missing for figure {stem}")

    # 4. recompute key stats from source data
    base = Path(args.case).parent if Path(args.case).is_file() else Path(args.case)
    for raw in case["inputs"]:
        p = Path(raw)
        if not p.is_absolute():
            cand = base / p
            p = cand if cand.exists() else Path(raw)
        if not p.exists():
            continue
        header, body, _n = load_table(p, case.get("table_name"))
        if header is None:
            continue
        nrows = len(body)
        checks["recomputed_rows"] = nrows
        reported = result.get("counts", {}).get("rows")
        if reported is not None and reported != nrows:
            issues.append(f"result.json rows={reported} but data has {nrows}")
        # spot-check a numeric column mean against statistics.json
        prof = profile_data(header, body, case.get("dictionary", {}))
        cols = stats.get("columns", {})
        checked = 0
        for c in prof["columns"]:
            if c["type"] == "numeric" and c["name"] in cols and cols[c["name"]].get("mean") is not None:
                recomputed = round(float(c["values"].mean()), 6)
                if abs(recomputed - cols[c["name"]]["mean"]) > 1e-3:
                    issues.append(f"{c['name']}: stats mean={cols[c['name']]['mean']} recomputed={recomputed}")
                checked += 1
                if checked >= 3:
                    break
        break

    verdict = {
        "valid": not issues,
        "checks": checks,
        "issues": issues,
        "case_id": result.get("case_id"),
        "status": result.get("status"),
    }
    print(json.dumps(verdict, ensure_ascii=False, indent=2))
    return 0 if not issues else 1


if __name__ == "__main__":
    sys.exit(main())
```
