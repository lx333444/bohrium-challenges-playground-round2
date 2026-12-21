---
name: research-data-visualization
description: 把科研数据表按 case 的 figure_requests 工单或自然语言任务做成可投稿图件（比较柱+误差、散点+拟合、趋势折线、直方、堆叠/横条、分类计数、相关热图），导出 PDF/600dpi PNG/可编辑 SVG 三格式，附独立图注、数据到视觉映射、证据链与两次全链重跑 SHA-256 一致证据。用于科研绘图、论文配图、图表类型选择、组间比较、相关性、趋势、分布、构成可视化，或用户要求把数据做成 publication-ready 图件。不用于实验设计、统计方法创新、交互式仪表盘或图像后期美化。
---

# 科研数据可视化（research-data-visualization）

目标不是"画出一张图"，而是让图上每个数据元素都能回到源数据，并让别人用随附快照和脚本重跑出同一交付件。

## 何时使用

- 输入科研数据表与出图任务（结构化 `figure_requests[]` 工单，或自然语言任务），需要真实图件、统计口径、图注和复现证据；
- 需要比较、相关、趋势、分布、构成、分类计数或相关热图；
- 需要指定期刊栏宽、画布、DPI、字体或导出格式；
- 需要识别缺失、非有限数、重复、小样本和类别过多，而不是静默删数据。

不用于实验设计、统计方法创新、图像后期美化或交互式仪表盘。显著性标记只透传任务提供的结果，不自动生成星号。

## 输入契约

读取实际 `/input/case.json` 与 `/input/task.md`，不根据数据集名称猜任务。case.json 顶层（或 `{"case": {...}}` 包装）关键字段：

| 字段 | 含义 |
| --- | --- |
| `case_id` | 案例标识，必须原样回填到 result.json |
| `task_instruction` | 自然语言任务；无 `figure_requests` 时用它生成工单 |
| `output_contract` | result.json 顶层必须齐备的字段（`figures` / `data_to_visual_map` / `evidence_map` / `状态说明` 或别名） |
| `venue` | 默认栏宽 `width_mm`、`min_font_pt`、`dpi` |
| `data_dictionary` | 每列 `label`（短标签，优先作轴名）、`type`（continuous/categorical/ordinal/key/temporal）、`unit`、`allowed_values`、`missing_values`/`sentinels` |
| `figure_requests[]` | 显式出图工单（见下） |
| `dataset` | 内联 `columns`+`rows`，或 `path` 指向 CSV/TSV/JSON/SQLite（可带 `table_name`） |
| `constraints` | `no_log_axis_abuse`、`budget_seconds` 等 |

`figure_requests[]` 每项支持：`figure_id`、`purpose`（comparison/correlation/trend/distribution/composition/count）、`chart_hint`/`chart_type`、`x`、`y`、`group`、`variables`、`x_label`、`y_label`、`unit`/`x_unit`、`title`、`panel`、`error_bar=sd|se|ci95|none`、`fit_group`、`significance`、`venue`、`width_mm`、`height_mm`、`dpi`、`format`/`formats`。

数据字典的 `label` 优先作为轴显示名，原始列名保留在血缘与 `analysis`。数值型 `-999` 等哨兵必须显式声明于数据字典，不全局猜测。

## 执行

**必须运行随附脚本，不要自行另写绘图代码**。生产环境直接运行（依赖 numpy + matplotlib；scipy 可选）：

```bash
python3 -B /skills/weekly-skill/scripts/viz.py \
  --case /input/case.json --task /input/task.md --work /app/work --out /app/output
python3 -B /skills/weekly-skill/scripts/check_viz.py \
  --case /input/case.json --result /app/output/result.json
```

- `viz.py` 读真实数据、按工单路由、画图、三格式导出、两次重跑 SHA-256 对比、独立数值复核与文件元数据审计、写 result.json。
- `check_viz.py` 独立核对契约字段、case_id、状态一致性、逐图三格式落盘与复现证据，FAIL 则退出码 1。
- 若安装后的 skill 目录下 `scripts/` 不存在，把文末两段源码分别写到 `/app/work/scripts/viz.py` 与 `/app/work/scripts/check_viz.py`，再按上述命令运行（路径相应改为 `/app/work/scripts/`）。

脚本跑完后，**必须用多模态能力查看实际 PNG**（至少每图一张），核对标签重叠、乱码、遮挡、图型与统计口径是否与任务一致；像素边距检查不等价于视觉复核。发现问题就修正工单后重跑，不直接改图。

数据路径按多基目录回退解析：case 所在目录 → 各级祖先 `input/` → CWD → `/input` → `/app/work`，全部失败报出完整尝试路径，不猜测数据内容。

## 流程

1. **冻结输入**：读 case.json，写 `source_data.tsv`（原始快照）+ `dependencies.json`，把 `viz.py`/`check_viz.py` 复制进输出目录使交付自包含。
2. **确定工单**：有 `figure_requests[]` 直接路由；只有自然语言任务时，确定性建议器按关键词（比较/相关/趋势/分布/构成）生成工单，所有假设逐条写入 `workorder_assumptions`。
3. **图型路由**：`purpose`+`chart_hint` 映射到 10 类可执行图型；饼图/3D/双轴显式拒绝并给理由；柱/条从 0 起，最高刻度覆盖数据与误差线。
4. **统计绘图**：matplotlib 只读真实数据，按工单计算均值/SD/SE/95%CI（`n=1` 时为 null 不写 0）、Pearson r+p、OLS 拟合；常量列/有效配对不足的相关为 null。
5. **三格式导出**：每图 `figure_N.pdf`（字体嵌入）+ `figure_N.png`（默认 600dpi，最低 300dpi）+ `figure_N.svg`（可编辑 text），另写 `figure_N.tsv`/`csv`/`_spec.json`/`_analysis.json`/`_lineage.json`。
6. **两次全链重跑**：独立二次渲染到临时目录，逐文件 SHA-256 对比（PDF 归一化 CreationDate/ModDate，SVG 固定 hashsalt 与 dc:date）；一致才写 `end_to_end_sha_match=true`。
7. **深层 QA**：`independent_numeric_recheck`（从绘图 TSV 重算 n/mean/SD/SE/CI、Pearson、OLS 与 analysis 比对）；文件元数据审计 `png_dpi`（纯 stdlib 解析 pHYs）、`png_not_blank_and_margins`（纯 stdlib zlib 解码非空白 bbox 与边距 ≥0.02in）、`pdf_embedded_fonts`、`svg_editable_text`、`heatmap_diverging_colorbar`、`cjk_font_family`、`palette_greyscale_separation`。任一项不通过则该图 `status=partial`。
8. **组装 result.json**：`figures`（逐图路由/图注/QA/复现/文件元数据）+ `data_to_visual_map` + `baseline_comparison`（七维对照）+ `evidence_map` + `状态说明` + `status` + `evidence` + `uncertainty`。

## 图型路由

| 路由 | 实际表达 |
| --- | --- |
| `bar_with_error_points` | 均值柱 + 显式 SD/SE/95%CI 误差线 + 原始 jitter 点 |
| `comparison_auto` | n<3 只画点；3–9 点+均值线；每组 n≥10 箱线+jitter |
| `boxplot_points` / `violin_points` | 箱线/小提琴 + 原始点；每组 n<3 降级为点图并记录 |
| `scatter_with_fit` | 散点 + OLS 拟合；`fit_group=true` 才分组拟合；颜色+形状双编码 |
| `line_series` | 按有序 x 排序，颜色+线型；保留原始点 |
| `histogram` | Sturges 分组 |
| `stacked_bar` / `category_count` | 堆叠/排序横条；类别不截断 |
| `correlation_heatmap` | pairwise-complete Pearson；发散色阶固定 [-1,1] 带 colorbar；常量列/配对不足为 NA |

可读性自动防御（不截断数据）：类别 >8 转横向布局并按行数增高画布（封顶 240mm）；大样本散点点径按密度收缩；热图按变量数增高、轴标签优先字典短名并剥离括号单位、变量 >12 省略格内数值；日期刻度按宽度抽稀。

## 输出

`result.json` 保留 `case_id` 与原输出契约，并包含：

- `figures`：`n_requested`/`n_delivered`/`figures[]`（逐图 `figure_id`/`status`/`purpose`/`chart_type`/`selection_rationale`/`rejected_alternatives`/`venue`/`layout_adjustment`/`format_gaps`/`preparation`/`analysis`/`caption`/`resources`/`files`/`qa`/`reproduce`）+ `format_gaps` + `export_policy`；
- `data_to_visual_map`：源列 → 视觉通道映射，回指 `figure_N.tsv` 与 lineage；
- `baseline_comparison`：七维确定性防御对照（图表选择/坐标轴/编码可读性/标注图注/导出规格/复现证据/异常降级），不虚构基线数字；
- `evidence_map`：源快照、依赖、脚本、复现命令、缺口清单；
- `状态说明`：`overall`/`gaps`/`notes`/`uncertainty`；
- `status`：`overall ∈ {complete, partial, empty, input_error}` + `completed`/`unmet` 列表；
- `evidence`（非空）、`uncertainty`（列表）。

所有交付文件位于 `/app/output`，可独立重跑：

```bash
cd /app/output
python3 -B viz.py --case /input/case.json --task /input/task.md --work /app/work --out .
python3 -B check_viz.py --case /input/case.json --result result.json
```

## 异常处理

| 情况 | 行为 |
| --- | --- |
| 案例不可解析、重复列名、缺字段 | 写诚实的错误/部分结果和缺口，不伪造图件 |
| 缺失/NaN/Inf/声明哨兵 | 排除该图不可用观测，保留源行号与原因，不插补 |
| 每组 n=1 | 画原始点，SD/SE/CI 为 null |
| 常量相关/零 X 方差 | 只画可用点，相关/拟合为 null 并说明 |
| 类别或变量过多 | 不截断；增高画布/横向布局/收缩字号并写入 `layout_adjustment` |
| 请求不支持格式（如 emf） | `format_gaps` 记录范围外缺口并交付默认三格式，不判 partial、不伪造 |
| 任务提供显著性结果 | 透传渲染，图注注明方法；不自动生成星号 |
| 缺列/坏值/单图失败 | 其余图继续；该图标 `error`/`partial` 并写真实原因 |
| 任一出图/QA/复现失败 | 整体状态保持 partial，不写 complete |

## 自检

```bash
python3 -B /skills/weekly-skill/scripts/check_viz.py --case /input/case.json --result /app/output/result.json
```

最小验收：通用契约 PASS（case_id 一致、output_contract 字段齐备、status 枚举合法、evidence/uncertainty 存在、无 NaN/占位串）、图件专项 PASS（逐图 caption/qa/reproduce/三格式落盘）、两次全链运行哈希一致。

## 方法来源与许可

- 本机 sci-plot 科研图型与版式原则；Okabe-Ito 色盲安全色板；matplotlib（BSD 许可）。
- 中文标签是本题输入保真要求：默认 Arial，实际标签含 CJK 时自动探测 Noto Sans CJK / SimHei / WenQuanYi 等真实中文字体并记录。

---
# 附：脚本源码（自包含回退）
> 若安装后的 skill 目录下 `scripts/` 不存在，把下面两段源码分别写到 `/app/work/scripts/viz.py` 与 `/app/work/scripts/check_viz.py`，再按第 11 节命令运行。均为纯文本，可直接落盘。

### scripts/viz.py
```python
#!/usr/bin/env python3
"""research-data-visualization —— case adapter + reproducible matplotlib pipeline.

Handles the challenge-9562cc8d public interface:

    case.json  ->  {case_id, task_instruction, output_contract, venue,
                    data_dictionary, figure_requests[], dataset, constraints}

The pipeline reads the REAL data (inline dataset.rows, or CSV/TSV/JSON/SQLite),
honours the explicit figure_requests[] work order (purpose / chart_hint / x / y /
group / variables / error_bar / significance / venue / width_mm / height_mm /
dpi / format), and when the case is natural-language only it deterministically
suggests a work order and records every assumption.

Each figure is exported in three formats (vector PDF with embedded fonts, 600 dpi
PNG, editable SVG) plus per-figure data/CSV/spec/analysis/lineage files. The whole
chain is run twice and every artifact's SHA-256 is compared for reproducibility.

result.json mirrors the case output_contract (figures / data_to_visual_map /
evidence_map / 状态说明) plus case_id, status, evidence and uncertainty.

Dependencies: numpy + matplotlib (required).  scipy is optional (better p-values).
"""
from __future__ import annotations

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
from collections import Counter
from pathlib import Path

import numpy as np

_mpldir = os.environ.get("MPLCONFIGDIR") or os.environ.get("TMPDIR") or os.environ.get("TMP") or "/tmp"
try:
    os.makedirs(_mpldir, exist_ok=True)
    os.environ["MPLCONFIGDIR"] = _mpldir
except Exception:
    pass

import matplotlib
matplotlib.use("Agg")
import matplotlib.pyplot as plt
from matplotlib.patches import Patch

try:
    from scipy import stats as _scipy_stats
except Exception:
    _scipy_stats = None

VERSION = "2.0.0"
SKILL = "research-data-visualization"

CB_PALETTE = ["#0072B2", "#E69F00", "#009E73", "#D55E00", "#CC79A7",
              "#56B4E9", "#F0E442", "#000000", "#999999", "#8C8C8C"]
# approximate relative luminance (0..1) for greyscale-distinguishability of the first 3 colours
_LUMA = [0.110, 0.546, 0.336, 0.365, 0.398, 0.530, 0.838, 0.0, 0.349, 0.296]

SENTINELS = {"", " ", "-999", "-999.0", "-999.00", "-9999", "na", "n/a", "nan",
             "null", "none", "nd", "n.d.", "nd.", "bdl", "<lod", "< lod", "lod",
             "not detected", "below detection limit", "trace", "tr", ".", "missing"}
ENCODINGS = ["utf-8-sig", "utf-8", "gb18030", "cp1252", "latin-1"]

STATUS_ENUM = ("complete", "partial", "empty", "input_error")
FORMATS = ("pdf", "png", "svg")

CHART_ALIASES = {
    "bar": "bar_with_error_points", "bar_with_error": "bar_with_error_points",
    "bar_points": "bar_with_error_points", "bar_with_error_points": "bar_with_error_points",
    "box": "boxplot_points", "boxplot": "boxplot_points", "boxplot_points": "boxplot_points",
    "violin": "violin_points", "violin_points": "violin_points",
    "scatter": "scatter_with_fit", "scatter_with_fit": "scatter_with_fit",
    "line": "line_series", "line_series": "line_series",
    "hist": "histogram", "histogram": "histogram",
    "stacked": "stacked_bar", "stacked_bar": "stacked_bar",
    "count": "category_count", "count_bar": "category_count", "category_count": "category_count",
    "heatmap": "correlation_heatmap", "correlation_heatmap": "correlation_heatmap",
}

VENUE_ALIASES = {
    "default_single_column": "default_single_column", "single_column": "default_single_column",
    "single": "default_single_column", "单栏": "default_single_column", "通用单栏": "default_single_column",
    "default_double_column": "double_column", "double_column": "double_column", "double": "double_column",
    "full_width": "double_column", "双栏": "double_column", "宽栏": "double_column", "通用双栏": "double_column",
}

VENUES = {
    "default_single_column": {"name": "通用单栏", "width_mm": 89, "min_font_pt": 6, "raster_dpi": 600},
    "double_column": {"name": "通用双栏", "width_mm": 178, "min_font_pt": 6, "raster_dpi": 600},
}

BASELINE_COMPARISON = [
    {"aspect": "图表选择",
     "base_agent_typical": "无序分类比较画饼图、时序画并列柱，或只给文字建议不出图",
     "this_skill": "purpose/chart_hint 路由到 10 类可执行图型；饼/3D/双轴显式拒绝并给理由；交付真实图件与绘图代码",
     "evidence": "figures[].selection_rationale / rejected_alternatives；figures[].files"},
    {"aspect": "坐标轴与刻度",
     "base_agent_typical": "柱状图纵轴不从 0 起截断基线；最大值超出刻度被裁剪",
     "this_skill": "柱/条一律从 0 起；刻度覆盖数据、误差线与显著性标注的最高点",
     "evidence": "analysis.x_scale / analysis.y_axis_cover"},
    {"aspect": "编码与可读性",
     "base_agent_typical": "类别过多硬塞一图、标签重叠；大样本散点糊成色块；配色灰度/色盲不可辨",
     "this_skill": "类别不截断：自动增高画布/横向布局/字号收缩；点径按密度收缩；Okabe-Ito 色盲友好色板 + 形状冗余编码",
     "evidence": "figures[].layout_adjustment；analysis.point_style / heatmap.label_policy"},
    {"aspect": "标注与图注",
     "base_agent_typical": "误差线不写口径；显著性凭空画星号；图注依赖正文才能读懂",
     "this_skill": "误差线口径（SD/SE/CI95）逐图声明；显著性只透传任务提供的结果并注明方法；图注含轴/单位/n/排除数/方法，独立可读",
     "evidence": "figures[].caption.standalone_text；analysis.significance_rendered"},
    {"aspect": "导出规格",
     "base_agent_typical": "只出低分辨率截图；字体未嵌入；中文乱码；尺寸不合期刊栏宽",
     "this_skill": "每图 PDF(字体嵌入)+600dpi PNG+可编辑 SVG；venue 栏宽适配",
     "evidence": "figures[].files.*.metadata"},
    {"aspect": "复现与证据链",
     "base_agent_typical": "清洗与统计口径无记录，换一台机器重跑得到另一张图",
     "this_skill": "原始快照+清洗规则+行级血缘；两次全链重跑逐文件 SHA-256 一致；缺失/重复/哨兵逐行可查",
     "evidence": "figures[].reproduce.end_to_end_sha_match"},
    {"aspect": "异常与降级",
     "base_agent_typical": "缺列/坏值/不支持格式时静默失败或伪造结果",
     "this_skill": "列缺失→诚实 partial；未知格式→范围外缺口记录并交付默认三格式；n=1/常量相关/零方差→null 而非 0",
     "evidence": "status.unmet / figures[].format_gaps / 状态说明.gaps"},
]


_CJK_FONT_NAME = None

# deterministic priority: same font every run (font cache enumeration order is not stable)
_CJK_PRIORITY = ["noto sans cjk sc", "noto sans cjk", "source han sans sc", "source han sans",
                 "wenquanyi zen hei", "wenquanyi micro hei", "pingfang sc",
                 "microsoft yahei", "simhei", "arial unicode ms"]


def _setup_cjk_font():
    global _CJK_FONT_NAME
    try:
        from matplotlib import font_manager as fm
        names = sorted({f.name for f in fm.fontManager.ttflist})
        lower = [(n.lower(), n) for n in names]
        for key in _CJK_PRIORITY:
            for lo, name in lower:
                if lo == key or key in lo:
                    _CJK_FONT_NAME = name
                    plt.rcParams["font.sans-serif"] = [name] + list(plt.rcParams.get("font.sans-serif", []))
                    plt.rcParams["axes.unicode_minus"] = False
                    return
    except Exception:
        pass


def _has_cjk(text: str) -> bool:
    return any("\u4e00" <= ch <= "\u9fff" for ch in (text or ""))


_setup_cjk_font()
plt.rcParams["pdf.fonttype"] = 42
plt.rcParams["ps.fonttype"] = 42
plt.rcParams["svg.fonttype"] = "none"  # keep editable <text> in SVG
plt.rcParams["svg.hashsalt"] = "research-data-visualization"  # deterministic SVG gids


# ---------------------------------------------------------------------------
# generic helpers
# ---------------------------------------------------------------------------
def sha256_file(path: Path) -> str:
    digest = hashlib.sha256()
    with open(path, "rb") as fh:
        for chunk in iter(lambda: fh.read(1024 * 1024), b""):
            digest.update(chunk)
    return digest.hexdigest()


def sha256_text(text: str) -> str:
    return hashlib.sha256(text.encode("utf-8")).hexdigest()


def write_json(path: Path, value) -> None:
    path.parent.mkdir(parents=True, exist_ok=True)
    path.write_text(json.dumps(value, ensure_ascii=False, indent=1, allow_nan=False) + "\n", encoding="utf-8")


def _finite(value):
    try:
        number = float(str(value).strip())
    except (TypeError, ValueError, OverflowError):
        return None
    return number if math.isfinite(number) else None


def _is_sentinel(value, sentinels):
    if value is None:
        return True
    s = str(value).strip().lower()
    if s in {str(x).strip().lower() for x in (sentinels or [])}:
        return True
    return s in SENTINELS


def _to_number(value, sentinels=None):
    if _is_sentinel(value, sentinels):
        return None
    if isinstance(value, bool):
        return None
    try:
        number = float(str(value).strip())
    except (TypeError, ValueError, OverflowError):
        return None
    return number if math.isfinite(number) else None


def first_present(obj, *keys, default=None):
    if not isinstance(obj, dict):
        return default
    for key in keys:
        if key in obj and obj[key] is not None:
            return obj[key]
    return default


def as_list(value):
    if value is None:
        return []
    if isinstance(value, list):
        return value
    if isinstance(value, (str, bytes)):
        return [value]
    return [value]


def cell_text(value) -> str:
    if value is None:
        return ""
    if isinstance(value, bool):
        return "true" if value else "false"
    if isinstance(value, (dict, list)):
        return json.dumps(value, ensure_ascii=False, sort_keys=True)
    if isinstance(value, float) and value.is_integer():
        return str(int(value))
    return str(value)


def _stable_seed(text) -> int:
    """Deterministic 32-bit seed from a string (Python's builtin hash() is randomized per process)."""
    return int.from_bytes(hashlib.md5(str(text).encode("utf-8")).digest()[:4], "big")


def _cat_key(value) -> str:
    """Canonical category key: integer-valued floats display as integers (1.0 -> '1'),
    so age/level columns stored as REAL do not leak a spurious '.0' into axis labels."""
    if isinstance(value, float) and value.is_integer():
        return str(int(value))
    return str(value)


# ---------------------------------------------------------------------------
# loading
# ---------------------------------------------------------------------------
def load_json(path: Path):
    text = Path(path).read_text(encoding="utf-8-sig")
    return json.loads(text)


def load_case(path: Path) -> dict:
    case = load_json(path)
    if isinstance(case, dict) and isinstance(case.get("case"), dict):
        case = case["case"]
    return case if isinstance(case, dict) else {}


def read_table_file(path: Path, table_name: str = ""):
    """Read CSV/TSV/JSON/SQLite into {columns, rows, source_path}."""
    p = Path(path)
    if not p.is_file():
        raise FileNotFoundError(f"data file not found: {path}")
    if p.suffix.lower() in (".db", ".sqlite", ".sqlite3"):
        conn = sqlite3.connect(str(p))
        conn.row_factory = sqlite3.Row
        try:
            cur = conn.cursor()
            tables = [r[0] for r in cur.execute(
                "SELECT name FROM sqlite_master WHERE type='table' AND name NOT LIKE 'sqlite_%'").fetchall()]
            if not tables:
                raise ValueError("SQLite has no user tables")
            name = table_name if table_name in tables else tables[0]
            cur2 = conn.execute(f'SELECT * FROM "{name}"')
            columns = [d[0] for d in cur2.description]
            rows = [dict(r) for r in cur2.fetchall()]
        finally:
            conn.close()
        return {"columns": columns, "rows": rows, "source_path": str(p)}
    text = p.read_text(encoding="utf-8-sig", errors="replace")
    if p.suffix.lower() == ".json":
        data = json.loads(text)
        if isinstance(data, dict) and isinstance(data.get("rows"), list):
            columns = data.get("columns") or list(data["rows"][0].keys())
            rows = [{c: r.get(c) for c in columns} for r in data["rows"]]
            return {"columns": columns, "rows": rows, "source_path": str(p)}
        if isinstance(data, list):
            columns = list(data[0].keys()) if data else []
            return {"columns": columns, "rows": data, "source_path": str(p)}
        raise ValueError("unsupported JSON table shape")
    # CSV / TSV: detect delimiter
    sample = text[:8192]
    delim = "\t" if sample.count("\t") > sample.count(",") else ","
    reader = csv.DictReader(io.StringIO(text), delimiter=delim)
    columns = reader.fieldnames or []
    rows = [dict(r) for r in reader]
    return {"columns": columns, "rows": rows, "source_path": str(p)}


def load_table(case: dict, base_dir: Path) -> dict:
    dataset = first_present(case, "dataset", "data", "table", default={}) or {}
    if isinstance(dataset, (str,)) and dataset:
        # dataset given directly as a file path
        p = Path(str(dataset))
        if not p.is_absolute():
            p = base_dir / p
        if p.is_file():
            table = read_table_file(p, str(first_present(case, "table_name", "table", default="") or ""))
            table["name"] = p.stem
            table["note"] = ""
            return table
    if not isinstance(dataset, dict):
        return {"columns": [], "rows": [], "name": "", "note": "", "source_path": None}
    # inline rows (list-of-dicts OR list-of-lists)
    if isinstance(dataset.get("rows"), list) and dataset.get("columns"):
        cols = list(dataset["columns"])
        rows = []
        for r in dataset["rows"]:
            if isinstance(r, dict):
                rows.append({c: r.get(c) for c in cols})
            elif isinstance(r, (list, tuple)):
                rows.append({c: r[i] if i < len(r) else None for i, c in enumerate(cols)})
            else:
                rows.append({c: None for c in cols})
        return {"columns": cols, "rows": rows,
                "name": str(dataset.get("name") or ""), "note": str(dataset.get("note") or ""),
                "source_path": None}
    # file path
    for key in ("path", "file", "csv_path", "tsv_path", "json_path", "sqlite_path", "database_path", "data_path", "uri"):
        raw = first_present(dataset, key, default=None)
        if raw:
            table_name = str(first_present(dataset, "table_name", "table", default="") or "")
            p = Path(str(raw))
            if not p.is_absolute():
                for base in _candidate_bases(base_dir):
                    candidate = base / p
                    if candidate.is_file():
                        p = candidate
                        break
            table = read_table_file(p, table_name)
            table["name"] = str(dataset.get("name") or p.stem)
            table["note"] = str(dataset.get("note") or "")
            return table
    # case-level path
    for key in ("dataset_path", "data_path", "csv_path", "sqlite_path", "database_path", "table_path"):
        raw = first_present(case, key, default=None)
        if raw:
            p = Path(str(raw))
            if not p.is_absolute():
                p = base_dir / p
            if p.is_file():
                table = read_table_file(p, str(first_present(case, "table_name", "table", default="") or ""))
                table["name"] = str(dataset.get("name") or p.stem)
                table["note"] = str(dataset.get("note") or "")
                return table
    # case-level input file list (e.g. "inputs": ["data.csv"])
    inputs = first_present(case, "inputs", "input_files", "files", default=[]) or []
    for raw in as_list(inputs):
        if not raw:
            continue
        p = Path(str(raw))
        if not p.is_absolute():
            p = base_dir / p
        if p.is_file():
            table = read_table_file(p, str(first_present(case, "table_name", "table", default="") or ""))
            table["name"] = str(p.stem)
            table["note"] = ""
            return table
    return {"columns": [], "rows": [], "name": "", "note": "", "source_path": None}


def _candidate_bases(base_dir: Path):
    bases = [base_dir]
    cur = base_dir
    while cur.parent != cur:
        bases.append(cur)
        cur = cur.parent
    for extra in (Path.cwd(), Path("/input"), Path("/app/work"), Path("/app")):
        bases.append(extra)
    # dedupe, keep order
    seen, out = set(), []
    for b in bases:
        if str(b) not in seen:
            seen.add(str(b))
            out.append(b)
    return out


def load_dictionary(case: dict, base_dir: Path) -> dict:
    raw = first_present(case, "data_dictionary", "dictionary", "data_dictionary_path", default={}) or {}
    if isinstance(raw, (str,)) and Path(str(raw)).is_file():
        raw = load_json(Path(str(raw)))
    if isinstance(raw, list):
        # tolerate list-of-spec form: [{"column"/"name": ..., "label": ..., "type": ..., "unit": ...}]
        out = {}
        for item in raw:
            if isinstance(item, dict):
                col = item.get("column") or item.get("name") or item.get("field") or item.get("id")
                if col:
                    out[str(col)] = {k: v for k, v in item.items() if k not in ("column", "name", "field", "id")}
        return out
    return raw if isinstance(raw, dict) else {}


def load_requests(case: dict, base_dir: Path):
    raw = first_present(case, "figure_requests", "figures", "requests", "figure_requests_path",
                        "workorder", "workorder_path", default=[]) or []
    if isinstance(raw, (str,)) and Path(str(raw)).is_file():
        raw = load_json(Path(str(raw)))
    if isinstance(raw, dict):
        raw = first_present(raw, "figure_requests", "figures", "requests", default=[])
    return [item for item in as_list(raw) if isinstance(item, dict)]


# ---------------------------------------------------------------------------
# profiling / stats
# ---------------------------------------------------------------------------
def numeric_columns(table: dict, dictionary: dict):
    out = []
    for column in table["columns"]:
        spec = dictionary.get(column) or {}
        declared = spec.get("type") if isinstance(spec, dict) else None
        if declared in {"categorical", "ordinal", "temporal", "key", "datetime", "text"}:
            continue
        values = [r.get(column) for r in table["rows"] if r.get(column) not in (None, "")]
        finite = [_finite(v) for v in values]
        finite = [f for f in finite if f is not None]
        if declared == "continuous" or (len(values) >= 3 and len(finite) >= 3 and len(finite) / max(len(values), 1) >= 0.8):
            out.append(column)
    return out


def category_levels(table: dict, column: str):
    if not column or column not in table["columns"]:
        return 0
    return len({_cat_key(r.get(column)) for r in table["rows"] if r.get(column) not in (None, "")})


def sorted_categories(table: dict, column: str):
    """Unique non-empty category values, sorted numerically when all parse as finite numbers
    (so ages 1,3,7,28,90... do not come out lexicographically as 1,180,28,3...), otherwise
    sorted as strings."""
    raw = sorted({_cat_key(r.get(column)) for r in table["rows"] if r.get(column) not in (None, "")})
    nums = [_to_number(v) for v in raw]
    if all(n is not None for n in nums):
        return [v for _, v in sorted(zip(nums, raw), key=lambda t: (t[0], t[1]))]
    return raw


def _point_size(n, base=16.0):
    """Shrink scatter markers as n grows so large samples do not fuse into a colour block."""
    if n <= 60:
        return base
    return max(3.0, base * (60.0 / n) ** 0.5)


def _col_values(table, column, sentinels=None):
    return [r.get(column) for r in table["rows"]]


def _numeric_of(table, column, sentinels=None):
    raw = _col_values(table, column, sentinels)
    return [_to_number(v, sentinels) for v in raw]


# ---------------------------------------------------------------------------
# pure-stdlib incomplete beta + Student t (p-value fallback when scipy absent)
# ---------------------------------------------------------------------------
def _betacf(a, b, x):
    """Continued fraction for the incomplete beta function (Lentz's method)."""
    eps = 3e-12
    fpmin = 1e-300
    qab = a + b
    qap = a + 1.0
    qam = a - 1.0
    c = 1.0
    d = 1.0 - qab * x / qap
    if abs(d) < fpmin:
        d = fpmin
    d = 1.0 / d
    h = d
    for m in range(1, 201):
        m2 = 2 * m
        aa = m * (b - m) * x / ((qam + m2) * (a + m2))
        d = 1.0 + aa * d
        if abs(d) < fpmin:
            d = fpmin
        c = 1.0 + aa / c
        if abs(c) < fpmin:
            c = fpmin
        d = 1.0 / d
        h *= d * c
        aa = -(a + m) * (qab + m) * x / ((a + m2) * (qap + m2))
        d = 1.0 + aa * d
        if abs(d) < fpmin:
            d = fpmin
        c = 1.0 + aa / c
        if abs(c) < fpmin:
            c = fpmin
        d = 1.0 / d
        delta = d * c
        h *= delta
        if abs(delta - 1.0) < eps:
            break
    return h


def _betainc(a, b, x):
    """Regularized incomplete beta I_x(a, b)."""
    if x <= 0.0:
        return 0.0
    if x >= 1.0:
        return 1.0
    bt = math.exp(math.lgamma(a + b) - math.lgamma(a) - math.lgamma(b)
                  + a * math.log(x) + b * math.log(1.0 - x))
    if x < (a + 1.0) / (a + b + 2.0):
        return bt * _betacf(a, b, x) / a
    return 1.0 - bt * _betacf(b, a, 1.0 - x) / b


def _t_two_sided_p(r, n):
    """Two-sided p-value for a Pearson correlation r with n observations."""
    if r is None or n <= 2:
        return None
    r = max(-1.0, min(1.0, r))
    if abs(r) >= 1.0:
        return 0.0
    df = n - 2
    t = r * math.sqrt(df / (1.0 - r * r))
    try:
        return _betainc(df / 2.0, 0.5, df / (df + t * t))
    except Exception:
        return None


def _group_stats(category, vals):
    d = describe(vals)
    return {"category": category, "n": d["n"], "mean": d["mean"], "sd": d["sd"],
            "se": d["se"], "ci95": d["ci95"],
            "median": float(np.median([v for v in vals if v is not None])) if any(v is not None for v in vals) else None}


def describe(values):
    vals = [v for v in values if v is not None and math.isfinite(v)]
    n = len(vals)
    if n == 0:
        return {"n": 0, "mean": None, "sd": None, "se": None, "ci95": None}
    arr = np.asarray(vals, dtype=float)
    mean = float(np.mean(arr))
    sd = float(np.std(arr, ddof=1)) if n >= 2 else None
    se = sd / math.sqrt(n) if sd is not None else None
    ci95 = None
    if n >= 2 and sd is not None:
        tcrit = 1.96
        if _scipy_stats is not None:
            try:
                tcrit = float(_scipy_stats.t.ppf(0.975, n - 1))
            except Exception:
                tcrit = 1.96
        ci95 = tcrit * se
    return {"n": n, "mean": mean, "sd": sd, "se": se, "ci95": ci95}


def pearson(x, y):
    xs = [_finite(v) for v in x]
    ys = [_finite(v) for v in y]
    pairs = [(a, b) for a, b in zip(xs, ys) if a is not None and b is not None]
    if len(pairs) < 3:
        return {"r": None, "p": None, "n": len(pairs), "note": "valid pairs < 3"}
    ax = np.asarray([p[0] for p in pairs], dtype=float)
    ay = np.asarray([p[1] for p in pairs], dtype=float)
    if float(np.std(ax)) == 0.0 or float(np.std(ay)) == 0.0:
        return {"r": None, "p": None, "n": len(pairs), "note": "constant variable (zero variance)"}
    r = float(np.corrcoef(ax, ay)[0, 1])
    p = None
    if _scipy_stats is not None:
        try:
            p = float(_scipy_stats.pearsonr(ax, ay)[1])
        except Exception:
            p = None
    if p is None:
        p = _t_two_sided_p(r, len(pairs))
    return {"r": r, "p": p, "n": len(pairs), "note": ""}


def linregress(x, y):
    xs = [_finite(v) for v in x]
    ys = [_finite(v) for v in y]
    pairs = [(a, b) for a, b in zip(xs, ys) if a is not None and b is not None]
    if len(pairs) < 3:
        return None
    ax = np.asarray([p[0] for p in pairs], dtype=float)
    ay = np.asarray([p[1] for p in pairs], dtype=float)
    if float(np.std(ax)) == 0.0:
        return None
    slope, intercept = float(np.polyfit(ax, ay, 1)[0]), float(np.polyfit(ax, ay, 1)[1])
    return {"slope": slope, "intercept": intercept, "n": len(pairs)}


# ---------------------------------------------------------------------------
# routing
# ---------------------------------------------------------------------------
def route_chart(req: dict, table: dict, dictionary: dict):
    purpose = str(req.get("purpose") or "").strip().lower()
    hint = str(first_present(req, "chart_type", "chart_hint", "type", default="") or "").strip().lower()
    variables = [str(v) for v in as_list(first_present(req, "variables", "columns", "features", default=[]) or [])]
    notes, rejected = [], []
    if hint in {"pie", "pie_chart", "3d", "3d_bar", "dual_axis"}:
        rejected.append({"chart": hint, "reason": "角度/3D/双轴削弱准确比较；改用位置、长度或分面"})
        hint = ""
    if hint in CHART_ALIASES:
        chart = CHART_ALIASES[hint]
    elif purpose == "distribution":
        chart = "histogram"
    elif purpose == "trend":
        chart = "line_series"
    elif purpose in {"composition", "count", "frequency"}:
        chart = "category_count" if not req.get("y") else "stacked_bar"
    elif purpose == "correlation":
        chart = "correlation_heatmap" if len(variables) >= 3 else "scatter_with_fit"
    elif purpose == "comparison":
        chart = "bar_with_error_points" if req.get("error_bar") not in (None, "", "none") else "comparison_auto"
    else:
        chart = None
    if chart == "correlation_heatmap" and not variables:
        variables = numeric_columns(table, dictionary)
        notes.append("热图变量未显式给出，使用数据字典与有限数值共同识别的全部连续列")
    if chart == "correlation_heatmap" and len(variables) < 2:
        return None, variables, rejected + [{"chart": "correlation_heatmap", "reason": "至少需要两个数值变量"}]
    if chart == "correlation_heatmap" and len(variables) > 30:
        return None, variables, rejected + [{"chart": "correlation_heatmap", "reason": "变量超过 30 个，需在工单中明确子集"}]
    return chart, variables, rejected


def suggest_workorder(case: dict, table: dict, dictionary: dict, task_text: str):
    """Deterministic work order for natural-language-only cases. Every assumption is recorded."""
    text = (task_text or "").lower()
    requests, assumptions = [], []
    nums = numeric_columns(table, dictionary)
    cats = [c for c in table["columns"]
            if (dictionary.get(c) or {}).get("type") in {"categorical", "ordinal"} or c not in nums]
    label = {}
    for c in table["columns"]:
        spec = dictionary.get(c) or {}
        label[c] = str(spec.get("label") or c) if isinstance(spec, dict) else c
    unit = {}
    for c in table["columns"]:
        spec = dictionary.get(c) or {}
        unit[c] = str(spec.get("unit") or "") if isinstance(spec, dict) else ""

    def make_units(col):
        u = unit.get(col, "")
        return f"{u}" if u else None

    # keyword-driven routing (comparison > correlation > trend > distribution > composition)
    if any(k in text for k in ("比较", "对比", "差异", "compare", "comparison", "组间", "between", "vs")) and cats and nums:
        x, y = cats[0], nums[0]
        requests.append({"figure_id": "F1", "purpose": "comparison", "chart_hint": "bar_with_error_points",
                         "x": x, "y": y, "x_label": label.get(x, x), "y_label": label.get(y, y),
                         "unit": make_units(y), "error_bar": "se"})
        assumptions.append("比较意图→柱+误差线；x 取第一个类别列、y 取第一个连续列；error_bar 默认 SE")
    if any(k in text for k in ("相关", "关联", "correlation", "relationship", "关联性")) and len(nums) >= 2:
        if len(nums) >= 4:
            requests.append({"figure_id": "F2", "purpose": "correlation", "chart_hint": "correlation_heatmap",
                             "variables": nums})
            assumptions.append("相关意图且连续变量≥4→相关热图（全连续列）")
        else:
            x, y = nums[0], nums[1]
            g = cats[0] if cats else None
            requests.append({"figure_id": "F2", "purpose": "correlation", "chart_hint": "scatter",
                             "x": x, "y": y, "group": g,
                             "x_label": label.get(x, x), "y_label": label.get(y, y),
                             "x_unit": make_units(x), "unit": make_units(y)})
            assumptions.append("相关意图→散点+拟合" + ("（按类别分色）" if g else ""))
    if any(k in text for k in ("趋势", "时间", "随", "trend", "over time", "series")) and nums:
        x = cats[0] if cats else (nums[0] if len(nums) >= 2 else None)
        y = nums[0]
        if x and x != y:
            requests.append({"figure_id": "F3", "purpose": "trend", "chart_hint": "line_series",
                             "x": x, "y": y, "x_label": label.get(x, x), "y_label": label.get(y, y),
                             "unit": make_units(y)})
            assumptions.append("趋势意图→折线图（按 x 有序）")
    if any(k in text for k in ("分布", "直方", "distribution", "histogram")) and nums:
        requests.append({"figure_id": "F4", "purpose": "distribution", "chart_hint": "histogram", "x": nums[0],
                         "x_label": label.get(nums[0], nums[0]), "unit": make_units(nums[0])})
        assumptions.append("分布意图→直方图（第一个连续列）")
    if any(k in text for k in ("构成", "占比", "比例", "composition", "proportion")) and cats:
        requests.append({"figure_id": "F5", "purpose": "composition", "chart_hint": "category_count", "x": cats[0],
                         "x_label": label.get(cats[0], cats[0])})
        assumptions.append("构成意图→分类计数横条")
    # fallback: sensible default for exploratory data
    if not requests:
        if len(nums) >= 4:
            requests.append({"figure_id": "F1", "purpose": "correlation", "chart_hint": "correlation_heatmap", "variables": nums})
            assumptions.append("无明确意图→相关热图（探索性默认，全连续列）")
        elif cats and nums:
            requests.append({"figure_id": "F1", "purpose": "comparison", "chart_hint": "boxplot_points",
                             "x": cats[0], "y": nums[0], "x_label": label.get(cats[0], cats[0]),
                             "y_label": label.get(nums[0], nums[0]), "unit": make_units(nums[0])})
            assumptions.append("无明确意图→组间箱线图（探索性默认）")
    return requests, assumptions


def venue_for(case: dict, req: dict):
    venue = dict(VENUES["default_single_column"])
    case_venue = case.get("venue")
    if isinstance(case_venue, dict):
        venue.update(case_venue)
    selected = req.get("venue")
    if isinstance(selected, str) and selected:
        key = str(selected).strip().lower().replace("-", "_").replace(" ", "_")
        if key in VENUE_ALIASES:
            venue.update(VENUES.get(VENUE_ALIASES[key], {}))
    elif isinstance(selected, dict):
        venue.update(selected)
    width = float(first_present(req, "width_mm", default=venue.get("width_mm", 89)))
    height = float(first_present(req, "height_mm", default=62.0))
    venue.update({
        "name": req.get("venue_name") or venue.get("name") or "custom",
        "width_mm": width, "height_mm": height,
        "dpi": int(first_present(req, "dpi", default=venue.get("raster_dpi", 600))),
        "min_font_pt": float(venue.get("min_font_pt", 6)),
    })
    if venue["dpi"] < 300:
        venue["dpi"] = 600
    return venue


# ---------------------------------------------------------------------------
# figure building
# ---------------------------------------------------------------------------
def _label_for(column, dictionary, req_key=None, req=None):
    if req and req_key and req.get(req_key):
        return str(req[req_key])
    spec = dictionary.get(column) or {}
    if isinstance(spec, dict) and spec.get("label"):
        return str(spec["label"])
    return str(column)


def _unit_for(column, dictionary, req=None):
    if req:
        for k in ("unit", "y_unit", "x_unit"):
            if req.get(k):
                return str(req[k])
    spec = dictionary.get(column) or {}
    if isinstance(spec, dict) and spec.get("unit"):
        return str(spec["unit"])
    return None


def _axis_title(label, unit):
    return f"{label} ({unit})" if unit else label


def _finish_axes(ax):
    """Apply a clean publication style: no top/right spines, ticks out, light grid."""
    for spine in ("top", "right"):
        ax.spines[spine].set_visible(False)
    ax.tick_params(direction="out", length=3.5, labelsize=8)
    ax.xaxis.label.set_size(9)
    ax.yaxis.label.set_size(9)
    ax.grid(True, axis="y", linestyle="--", linewidth=0.5, alpha=0.35)
    ax.set_axisbelow(True)


def _draw_significance(ax, sig, xmap, ymax):
    """Render passthrough significance (pair -> bracket + label; single -> annotate) without
    inventing any test result. Never called unless the task explicitly supplied `significance`."""
    try:
        items = sig if isinstance(sig, list) else [sig]
        span = max(ymax, 1e-9)
        for k, it in enumerate(items):
            if not isinstance(it, dict):
                continue
            pair = it.get("pair") or it.get("groups") or it.get("between") or []
            label = it.get("label") or it.get("stars") or it.get("annotation") or "*"
            if not isinstance(pair, (list, tuple)) or len(pair) < 2:
                g = str(pair[0]) if pair else None
                if g in xmap:
                    ax.annotate(str(label), (xmap[g], ymax * (1.04 + 0.05 * k)),
                                ha="center", va="bottom", fontsize=7)
                continue
            x0, x1 = xmap.get(str(pair[0])), xmap.get(str(pair[1]))
            if x0 is None or x1 is None:
                continue
            y = ymax * (1.05 + 0.06 * k)
            tick = span * 0.015
            ax.plot([x0, x0, x1, x1], [y - tick, y, y, y - tick], color="0.2", lw=0.8, clip_on=False)
            ax.text((x0 + x1) / 2.0, y, str(label), ha="center", va="bottom", fontsize=7)
    except Exception:
        pass


def _compute_layout(table, chart, x, variables, width_mm, height_mm, max_height=240.0):
    layout = None
    levels = 0
    needed = 0.0
    if chart == "correlation_heatmap":
        levels = len(variables or [])
        needed = max(levels * 13.0 + 30.0, 1.3 * width_mm - 25.0) if levels else 0.0
    elif chart in {"bar_with_error_points", "comparison_auto", "boxplot_points", "violin_points",
                   "stacked_bar", "category_count"}:
        levels = category_levels(table, x)
        horizontal = chart in {"category_count"} or levels > 8
        if horizontal and levels:
            per_row = 7.5 if levels <= 12 else (6.2 if levels <= 24 else 5.2)
            needed = levels * per_row + 22.0
    else:
        return None
    if needed and needed > height_mm:
        adjusted = round(min(needed, max_height), 2)
        return {"reason": f"{levels} 个类别/变量全部保留，画布增高", "n_levels": levels,
                "requested_height_mm": height_mm, "adjusted_height_mm": adjusted,
                "capped": needed > max_height, "max_height_mm": max_height}
    return None


def _save_all(fig, out_dir, fid, index, formats, dpi):
    out_dir.mkdir(parents=True, exist_ok=True)
    files = {}
    for fmt in ("pdf", "png", "svg"):
        path = out_dir / f"figure_{index}.{fmt}"
        try:
            kwargs = {"format": fmt, "bbox_inches": "tight", "pad_inches": 0.06}
            if fmt == "png":
                kwargs["dpi"] = dpi
            fig.savefig(path, **kwargs)
            # normalize timestamps so the final artifacts are byte-stable across runs
            if fmt == "pdf":
                path.write_bytes(_normalize_pdf_bytes(path.read_bytes()))
            elif fmt == "svg":
                path.write_bytes(_normalize_svg_bytes(path.read_bytes()))
            files[fmt] = {"file": path.name, "exists": path.is_file() and path.stat().st_size > 200,
                          "bytes": path.stat().st_size}
        except Exception as exc:
            files[fmt] = {"file": path.name, "exists": False, "error": str(exc)}
    plt.close(fig)
    return files


def _normalize_pdf_bytes(data: bytes) -> bytes:
    return re.sub(rb"/CreationDate \(D:\d{14}[^)]*\)", b"/CreationDate (D:19700101000000)",
                  re.sub(rb"/ModDate \(D:\d{14}[^)]*\)", b"/ModDate (D:19700101000000)", data))


def _normalize_svg_bytes(data: bytes) -> bytes:
    return re.sub(rb"<dc:date>[^<]*</dc:date>", b"<dc:date>1970-01-01T00:00:00</dc:date>", data)


def build_figure(spec: dict, table: dict, dictionary: dict, venue: dict, out_dir: Path, index: int):
    """Build one figure. Returns a dict with analysis, caption, files, resources, checks."""
    chart = spec["chart_type"]
    x = spec.get("x"); y = spec.get("y"); group = spec.get("group")
    variables = spec.get("variables") or []
    error_bar = str(spec.get("error_bar") or "none").lower()
    sentinels = []
    for col in [x, y, group]:
        if col:
            s = (dictionary.get(col) or {}).get("missing_values") or (dictionary.get(col) or {}).get("sentinels") or []
            sentinels += [str(v) for v in as_list(s)]
    sentinels = list(dict.fromkeys(sentinels))

    width_mm = venue["width_mm"]; height_mm = venue["height_mm"]
    # apply category/variable-driven layout growth BEFORE rendering so the canvas is actually tall enough
    layout = _compute_layout(table, chart, x, variables, width_mm, height_mm)
    if layout:
        height_mm = layout["adjusted_height_mm"]
    fig_w_in = width_mm / 25.4; fig_h_in = height_mm / 25.4
    fig, ax = plt.subplots(figsize=(fig_w_in, fig_h_in))
    analysis = {"figure_id": spec.get("figure_id"), "chart_type": chart,
                "actual_chart_type": chart, "status": "ok", "reason": "", "notes": [], "warnings": [],
                "layout_adjustment": layout}
    caption_parts = []

    title = spec.get("title") or (spec.get("x_label") and spec.get("y_label") and
                                  f"{spec.get('y_label')} vs {spec.get('x_label')}") or chart

    def label_of(col, key):
        return _label_for(col, dictionary, key, spec)

    def unit_of(col):
        return _unit_for(col, dictionary, spec)

    try:
        if chart == "correlation_heatmap":
            cols = variables or numeric_columns(table, dictionary)
            cols = [c for c in cols if c in table["columns"]]
            # short display names: dictionary label, strip trailing "(unit)" for tight axes
            short = {}
            for c in cols:
                lab = label_of(c, None)
                lab = re.sub(r"\s*\([^)]*\)\s*$", "", lab)
                short[c] = lab or c
            mat = np.full((len(cols), len(cols)), np.nan)
            n_pairs = {}
            for i, a in enumerate(cols):
                for j, b in enumerate(cols):
                    r = pearson(_col_values(table, a), _col_values(table, b))
                    if r["r"] is not None:
                        mat[i, j] = r["r"]
                    n_pairs[f"{a}|{b}"] = r["n"]
            mask = np.isnan(mat)
            im = ax.imshow(mat, cmap="RdBu_r", vmin=-1, vmax=1)
            ax.set_xticks(range(len(cols))); ax.set_yticks(range(len(cols)))
            rot = 45 if len(cols) <= 12 else 90
            ax.set_xticklabels([short[c] for c in cols], rotation=rot, ha="right")
            ax.set_yticklabels([short[c] for c in cols])
            show_cell_text = len(cols) <= 12
            if show_cell_text:
                cell_fs = max(4.5, min(9, 6.5 * 6.0 / max(len(cols), 1)))
                for i in range(len(cols)):
                    for j in range(len(cols)):
                        if not mask[i, j]:
                            ax.text(j, i, f"{mat[i,j]:.2f}", ha="center", va="center", fontsize=cell_fs)
            else:
                analysis["notes"].append(f"变量数 {len(cols)}>12，热图省略格内数值（避免撑爆格子），色阶仍可读")
            cb = fig.colorbar(im, ax=ax, fraction=0.046, pad=0.04)
            cb.set_label("Pearson r")
            ax.set_title(title, fontsize=9)
            analysis["heatmap"] = {"label_policy": "字典短名剥离括号单位", "cell_text": "shown" if show_cell_text else "omitted (>12 variables)",
                                   "colorbar": True, "limits": [-1, 1]}
            analysis["statistics"] = {"method": "pairwise-complete Pearson correlation",
                                      "matrix": {f"{cols[i]}|{cols[j]}": (None if mask[i, j] else round(float(mat[i, j]), 4))
                                                 for i in range(len(cols)) for j in range(len(cols))},
                                      "n_pairs": n_pairs}
            caption_parts = [f"相关热图（{len(cols)} 个连续变量）", "Pearson pairwise-complete 相关系数，发散色阶固定 [-1,1]，0 为中心",
                             "常量列或有效配对不足的相关为 NA；格内数字为 Pearson r"]
        elif chart in {"bar_with_error_points", "comparison_auto", "boxplot_points", "violin_points", "stacked_bar"}:
            categories = sorted_categories(table, x)
            if not categories:
                raise ValueError(f"x={x} has no non-empty categories")
            n_levels = len(categories)
            if chart == "bar_with_error_points":
                means, errs, ns = [], [], []
                for c in categories:
                    vals = [_to_number(r.get(y), sentinels) for r in table["rows"] if _cat_key(r.get(x)) == c]
                    d = describe(vals)
                    means.append(d["mean"] if d["mean"] is not None else 0.0)
                    err = d.get("sd" if error_bar == "sd" else "se" if error_bar == "se" else "ci95")
                    errs.append(err if err is not None else 0.0)
                    ns.append(d["n"])
                if error_bar == "none":
                    errs = [0.0] * len(categories)
                xs = np.arange(n_levels)
                bars = ax.bar(xs, means, yerr=errs, capsize=4, color=[CB_PALETTE[i % len(CB_PALETTE)] for i in range(n_levels)],
                              alpha=0.85, error_kw={"elinewidth": 1.0})
                # raw jitter points
                rng = np.random.RandomState(_stable_seed(spec.get("figure_id", "f")))
                for i, c in enumerate(categories):
                    vals = [_to_number(r.get(y), sentinels) for r in table["rows"] if _cat_key(r.get(x)) == c]
                    vals = [v for v in vals if v is not None]
                    if vals:
                        ax.scatter(xs[i] + rng.uniform(-0.18, 0.18, len(vals)), vals,
                                   color="0.25", s=12, alpha=0.65, zorder=3)
                ax.set_xticks(xs); ax.set_xticklabels(categories, rotation=45 if n_levels > 6 else 0, ha="right")
                ax.set_ylim(0, None)
                # passthrough significance: draw bracket between the two named categories (never invented)
                sig = spec.get("significance")
                if sig:
                    xmap = {str(c): float(xs[i]) for i, c in enumerate(categories)}
                    top = max([v for v in _numeric_of(table, y, sentinels) if v is not None], default=0) if y else 0
                    _draw_significance(ax, sig, xmap, top)
                analysis["statistics"] = {"error_bar": error_bar.upper(),
                                          "groups": [{"category": c, "n": ns[i], "mean": round(means[i], 4),
                                                      "sd": describe([_to_number(r.get(y), sentinels) for r in table["rows"] if _cat_key(r.get(x)) == c])["sd"],
                                                      "se": describe([_to_number(r.get(y), sentinels) for r in table["rows"] if _cat_key(r.get(x)) == c])["se"],
                                                      "ci95": describe([_to_number(r.get(y), sentinels) for r in table["rows"] if _cat_key(r.get(x)) == c])["ci95"]}
                                                     for i, c in enumerate(categories)]}
                caption_parts = [f"{label_of(x,'x_label')} 各组的 {label_of(y,'y_label')} 均值柱（误差线为 {error_bar.upper()}）",
                                 f"叠加原始数据点；每组 n 见统计表；{len(categories)} 个类别全部保留"]
            elif chart == "comparison_auto":
                # n<3 -> points only; 3-9 -> points + summary; >=10 -> box + jitter
                ns = [len([1 for r in table["rows"] if _cat_key(r.get(x)) == c]) for c in categories]
                max_n = max(ns) if ns else 0
                data_by_cat = [[_to_number(r.get(y), sentinels) for r in table["rows"] if _cat_key(r.get(x)) == c] for c in categories]
                data_by_cat = [[v for v in vals if v is not None] for vals in data_by_cat]
                if max_n >= 10:
                    bp = ax.boxplot(data_by_cat, positions=np.arange(n_levels), widths=0.5, patch_artist=True,
                                    tick_labels=categories)
                    for patch, i in zip(bp["boxes"], range(n_levels)):
                        patch.set_facecolor(CB_PALETTE[i % len(CB_PALETTE)])
                        patch.set_alpha(0.7)
                    rng = np.random.RandomState(_stable_seed(spec.get("figure_id", "f")))
                    for i, vals in enumerate(data_by_cat):
                        if vals:
                            ax.scatter(np.full(len(vals), i) + rng.uniform(-0.15, 0.15, len(vals)), vals,
                                       color="0.25", s=10, alpha=0.6, zorder=3)
                    caption_parts = [f"{label_of(x,'x_label')} 各组的 {label_of(y,'y_label')} 分布（箱线+原始点）",
                                     f"每组 n≥10 采用箱线图；{n_levels} 个类别全部保留"]
                else:
                    rng = np.random.RandomState(_stable_seed(spec.get("figure_id", "f")))
                    for i, vals in enumerate(data_by_cat):
                        if vals:
                            ax.scatter(np.full(len(vals), i) + rng.uniform(-0.2, 0.2, len(vals)), vals,
                                       color=CB_PALETTE[i % len(CB_PALETTE)], s=22, alpha=0.8, zorder=3)
                        if vals:
                            d = describe(vals)
                            if d["mean"] is not None:
                                ax.plot([i - 0.2, i + 0.2], [d["mean"], d["mean"]], color="0.15", lw=1.5)
                    ax.set_xticks(np.arange(n_levels)); ax.set_xticklabels(categories, rotation=45 if n_levels > 6 else 0, ha="right")
                    caption_parts = [f"{label_of(x,'x_label')} 各组的 {label_of(y,'y_label')}（点图+均值线）",
                                     f"每组 n<10 采用原始点+均值线；{n_levels} 个类别全部保留"]
                analysis["statistics"] = {"groups": [_group_stats(c, data_by_cat[i]) for i, c in enumerate(categories)]}
            elif chart == "boxplot_points":
                data_by_cat = [[_to_number(r.get(y), sentinels) for r in table["rows"] if _cat_key(r.get(x)) == c] for c in categories]
                data_by_cat = [[v for v in vals if v is not None] for vals in data_by_cat]
                bp = ax.boxplot(data_by_cat, positions=np.arange(n_levels), widths=0.5, patch_artist=True,
                                tick_labels=categories)
                for patch, i in zip(bp["boxes"], range(n_levels)):
                    patch.set_facecolor(CB_PALETTE[i % len(CB_PALETTE)]); patch.set_alpha(0.7)
                rng = np.random.RandomState(_stable_seed(spec.get("figure_id", "f")))
                for i, vals in enumerate(data_by_cat):
                    if vals:
                        ax.scatter(np.full(len(vals), i) + rng.uniform(-0.15, 0.15, len(vals)), vals, color="0.25", s=10, alpha=0.6, zorder=3)
                caption_parts = [f"{label_of(x,'x_label')} 各组的 {label_of(y,'y_label')} 箱线图（叠加原始点）",
                                 f"{n_levels} 个类别全部保留"]
                analysis["statistics"] = {"groups": [_group_stats(c, data_by_cat[i]) for i, c in enumerate(categories)]}
            elif chart == "violin_points":
                data_by_cat = [[_to_number(r.get(y), sentinels) for r in table["rows"] if _cat_key(r.get(x)) == c] for c in categories]
                data_by_cat = [[v for v in vals if v is not None] for vals in data_by_cat]
                try:
                    vp = ax.violinplot(data_by_cat, positions=np.arange(n_levels), showmeans=False, showextrema=False)
                    for body, i in zip(vp["bodies"], range(n_levels)):
                        body.set_facecolor(CB_PALETTE[i % len(CB_PALETTE)]); body.set_alpha(0.6)
                except Exception:
                    pass
                rng = np.random.RandomState(_stable_seed(spec.get("figure_id", "f")))
                for i, vals in enumerate(data_by_cat):
                    if vals:
                        ax.scatter(np.full(len(vals), i) + rng.uniform(-0.1, 0.1, len(vals)), vals, color="0.25", s=10, alpha=0.6, zorder=3)
                ax.set_xticks(np.arange(n_levels)); ax.set_xticklabels(categories)
                caption_parts = [f"{label_of(x,'x_label')} 各组的 {label_of(y,'y_label')} 小提琴图（叠加原始点）",
                                 f"{n_levels} 个类别全部保留"]
                analysis["statistics"] = {"groups": [_group_stats(c, data_by_cat[i]) for i, c in enumerate(categories)]}
            elif chart == "stacked_bar":
                components = categories if categories else []
                whole = str(first_present(spec, "whole", "x", default=""))
                if group and group in table["columns"]:
                    # x = whole, group = component
                    whole_cats = sorted({_cat_key(r.get(x)) for r in table["rows"] if r.get(x) not in (None, "")})
                    comp_cats = sorted({_cat_key(r.get(group)) for r in table["rows"] if r.get(group) not in (None, "")})
                    xs = np.arange(len(whole_cats))
                    bottom = np.zeros(len(whole_cats))
                    for ci, comp in enumerate(comp_cats):
                        counts = [sum(1 for r in table["rows"] if _cat_key(r.get(x)) == w and _cat_key(r.get(group)) == comp) for w in whole_cats]
                        ax.bar(xs, counts, bottom=bottom, label=comp, color=CB_PALETTE[ci % len(CB_PALETTE)])
                        bottom += np.array(counts, dtype=float)
                    ax.set_xticks(xs); ax.set_xticklabels(whole_cats)
                    ax.legend(title=label_of(group, None), fontsize=7)
                    caption_parts = [f"{label_of(x,'x_label')} 按 {label_of(group,None)} 的构成（堆叠计数）"]
                else:
                    ax.bar(categories, [sum(1 for r in table["rows"] if _cat_key(r.get(x)) == c) for c in categories],
                           color=[CB_PALETTE[i % len(CB_PALETTE)] for i in range(len(categories))])
                    ax.set_xticklabels(categories, rotation=45, ha="right")
                    caption_parts = [f"{label_of(x,'x_label')} 的构成（计数）"]
                analysis["statistics"] = {"composition": "counts by category"}
            ax.set_ylabel(_axis_title(label_of(y, "y_label"), unit_of(y)) if y else "count")
            ax.set_xlabel(label_of(x, "x_label") if x else "")
            ax.set_ylim(0, None) if chart != "violin_points" else None
        elif chart == "scatter_with_fit":
            xs = _numeric_of(table, x, sentinels)
            ys = _numeric_of(table, y, sentinels)
            groups = _col_values(table, group) if group else None
            if groups is None:
                valid = [(a, b) for a, b in zip(xs, ys) if a is not None and b is not None]
                ax.scatter([a for a, _ in valid], [b for _, b in valid], s=_point_size(len(valid)), alpha=0.7,
                           color=CB_PALETTE[0], zorder=3)
                lr = linregress(xs, ys)
                if lr:
                    xlin = np.linspace(min(a for a, _ in valid), max(a for a, _ in valid), 100)
                    ax.plot(xlin, lr["slope"] * xlin + lr["intercept"], color=CB_PALETTE[1], lw=1.5,
                            label=f"OLS (r={pearson(xs, ys)['r']:.2f})" if pearson(xs, ys)['r'] is not None else "OLS")
                    analysis["fit"] = lr
            else:
                uniq = sorted({str(g) for g in groups if g not in (None, "")})
                markers = ["o", "s", "^", "D", "v", "P", "*", "X"]
                for i, g in enumerate(uniq):
                    gx = [xs[k] for k in range(len(xs)) if str(groups[k]) == g and xs[k] is not None and ys[k] is not None]
                    gy = [ys[k] for k in range(len(ys)) if str(groups[k]) == g and xs[k] is not None and ys[k] is not None]
                    if gx:
                        ax.scatter(gx, gy, s=_point_size(len(gx)), alpha=0.7, color=CB_PALETTE[i % len(CB_PALETTE)],
                                   marker=markers[i % len(markers)], label=str(g), zorder=3)
                if spec.get("fit_group"):
                    for i, g in enumerate(uniq):
                        gx = [xs[k] for k in range(len(xs)) if str(groups[k]) == g]
                        gy = [ys[k] for k in range(len(ys)) if str(groups[k]) == g]
                        lr = linregress(gx, gy)
                        if lr:
                            xlin = np.linspace(min(xs), max(xs), 100)
                            ax.plot(xlin, lr["slope"] * xlin + lr["intercept"], color=CB_PALETTE[i % len(CB_PALETTE)], lw=1.2, ls="--")
                ax.legend(fontsize=7)
            ax.set_xlabel(_axis_title(label_of(x, "x_label"), unit_of(x)))
            ax.set_ylabel(_axis_title(label_of(y, "y_label"), unit_of(y)))
            r = pearson(xs, ys)
            analysis["statistics"] = {"pearson": r}
            caption_parts = [f"{label_of(y,'y_label')} 与 {label_of(x,'x_label')} 的散点" + ("（按类别分色）" if group else ""),
                             f"Pearson r={r['r']:.3f}" + (f", p={r['p']:.3g}" if r['p'] is not None else "") + f"（n={r['n']}）" if r['r'] is not None else "常量变量或有效配对不足→相关为 null"]
        elif chart == "line_series":
            xs = _col_values(table, x)
            ys = _numeric_of(table, y, sentinels)
            groups = _col_values(table, group) if group else None
            if groups is None:
                valid = [(a, b) for a, b in zip(xs, ys) if b is not None]
                valid.sort(key=lambda t: str(t[0]))
                ax.plot([str(a) for a, _ in valid], [b for _, b in valid], marker="o", ms=4, lw=1.5,
                        color=CB_PALETTE[0], zorder=3)
                ax.scatter([str(a) for a, _ in valid], [b for _, b in valid], s=14, alpha=0.7, color=CB_PALETTE[0], zorder=3)
            else:
                uniq = sorted({str(g) for g in groups if g not in (None, "")})
                linestyles = ["-", "--", "-.", ":"]
                for i, g in enumerate(uniq):
                    gv = [(str(xs[k]), ys[k]) for k in range(len(xs)) if str(groups[k]) == g and ys[k] is not None]
                    gv.sort(key=lambda t: t[0])
                    ax.plot([a for a, _ in gv], [b for _, b in gv], marker="o", ms=3, lw=1.3,
                            color=CB_PALETTE[i % len(CB_PALETTE)], linestyle=linestyles[i % len(linestyles)], label=str(g))
                ax.legend(fontsize=7)
            ax.set_xlabel(label_of(x, "x_label"))
            ax.set_ylabel(_axis_title(label_of(y, "y_label"), unit_of(y)))
            plt.setp(ax.get_xticklabels(), rotation=45, ha="right")
            caption_parts = [f"{label_of(y,'y_label')} 随 {label_of(x,'x_label')} 的趋势（有序折线）"]
            analysis["statistics"] = {"trend": "ordered series, raw points retained"}
        elif chart == "histogram":
            vals = [v for v in _numeric_of(table, x, sentinels) if v is not None]
            n_bins = max(1, int(np.ceil(np.log2(len(vals)) + 1))) if vals else 1  # Sturges
            ax.hist(vals, bins=n_bins, color=CB_PALETTE[0], alpha=0.8, edgecolor="white")
            ax.set_xlabel(_axis_title(label_of(x, "x_label"), unit_of(x)))
            ax.set_ylabel("频数")
            d = describe(vals)
            analysis["statistics"] = {"n": d["n"], "mean": d["mean"], "sd": d["sd"], "bins": n_bins}
            caption_parts = [f"{label_of(x,'x_label')} 的分布直方图（Sturges 分组，{n_bins} 组）",
                             f"n={d['n']}，均值={d['mean']:.3g}" if d['mean'] is not None else "无可绘数据"]
        elif chart == "category_count":
            cats = [_cat_key(r.get(x)) for r in table["rows"] if r.get(x) not in (None, "")]
            counts = Counter(cats)
            ordered = sorted(counts.items(), key=lambda kv: (-kv[1], kv[0]))
            names = [k for k, _ in ordered]; vals = [v for _, v in ordered]
            ax.barh(range(len(names)), vals, color=[CB_PALETTE[i % len(CB_PALETTE)] for i in range(len(names))], alpha=0.85)
            ax.set_yticks(range(len(names))); ax.set_yticklabels(names)
            ax.set_xlabel("计数")
            ax.set_ylim(len(names) - 0.5, -0.5)
            caption_parts = [f"{label_of(x,'x_label')} 的计数（按频数降序）", f"{len(names)} 个类别全部保留"]
            analysis["statistics"] = {"counts": {k: v for k, v in ordered}}
        else:
            raise ValueError(f"no builder for chart type {chart!r}")
        # log_y request: only honour when the data qualifies (all positive, spans >=2 orders)
        log_requested = bool(first_present(spec, "log_y", "log_scale", default=False)) or \
            str(first_present(spec, "y_scale", "yscale", default="") or "").lower() == "log"
        if log_requested and y:
            yvals = [v for v in _numeric_of(table, y, sentinels) if v is not None]
            if yvals and all(v > 0 for v in yvals) and (max(yvals) / min(yvals)) >= 100:
                try:
                    ax.set_yscale("log")
                    analysis["log_y"] = {"applied": True, "reason": "原始数据全正且跨≥2个数量级，启用 log 轴（等比值语义）"}
                    caption_parts.append("y 轴为对数轴（log10）")
                except Exception as exc:
                    analysis["log_y"] = {"applied": False, "reason": str(exc)}
            else:
                analysis["log_y"] = {"applied": False,
                                     "reason": "数据不全正或跨幅<2个数量级，保持线性轴并记录原因"}
                caption_parts.append("请求 log 轴但数据不适配，保持线性轴")

        # significance passthrough: record in analysis + caption; brackets drawn in the bar builder
        sig = spec.get("significance")
        if sig:
            sig_text = json.dumps(sig, ensure_ascii=False) if not isinstance(sig, str) else sig
            analysis["significance"] = sig
            analysis["significance_rendered"] = True
            analysis["significance_method"] = "透传任务提供的显著性结果，未自行计算任何检验"
            caption_parts.append(f"显著性：{sig_text}（透传任务结果，未自行检验）")
        else:
            analysis["significance_rendered"] = False

        _finish_axes(ax)
        ax.set_title(title, fontsize=9)
        caption_text = " | ".join(caption_parts) if caption_parts else ""
        fig.tight_layout(rect=[0.0, 0.12, 1.0, 1.0])
        if caption_text:
            fig.text(0.5, 0.02, caption_text, ha="center", va="bottom", fontsize=6.5, wrap=True)
    except Exception as exc:
        analysis["status"] = "error"; analysis["reason"] = str(exc)
        try:
            plt.close(fig)
        except Exception:
            pass
        fig, ax = plt.subplots(figsize=(fig_w_in, fig_h_in))
        ax.text(0.5, 0.5, f"figure error: {chart}: {exc}", ha="center", va="center", fontsize=8)
        ax.axis("off")

    # duplicate-row report (default keep + report; never silently drop)
    seen, dup_count = set(), 0
    for row in table["rows"]:
        key = json.dumps({c: cell_text(row.get(c)) for c in table["columns"]}, ensure_ascii=False, sort_keys=True)
        if key in seen:
            dup_count += 1
        seen.add(key)
    if dup_count:
        analysis["duplicates"] = {"count": dup_count, "policy": "完全重复行保留并报告，未删除"}

    # CJK font gap: Chinese labels must not silently degrade to tofu boxes
    all_labels = " ".join(str(v) for v in [title, spec.get("x_label"), spec.get("y_label"),
                                           spec.get("x"), spec.get("y"), spec.get("group")] if v)
    if _has_cjk(all_labels) and not _CJK_FONT_NAME:
        analysis["warnings"].append("检测到中文标签，但环境中未发现 CJK 字体；中文字符可能渲染为方块")
        analysis["font"] = {"cjk_font": None, "status": "missing"}

    caption = {"standalone_text": " ".join(caption_parts) if caption_parts else f"{title}（{chart}）",
               "n": len(table["rows"]), "method": f"chart={chart}, error_bar={error_bar}"}

    files = _save_all(fig, out_dir, spec.get("figure_id"), index, FORMATS, venue["dpi"])

    # per-figure data / spec / analysis / lineage files (deterministic)
    resources = {"tsv": f"figure_{index}.tsv", "csv": f"figure_{index}.csv",
                 "spec": f"figure_{index}_spec.json", "lineage": f"figure_{index}_lineage.json",
                 "analysis": f"figure_{index}_analysis.json", "data_prep": "viz.py", "plot_script": "viz.py"}
    source_cols = [c for c in [spec.get("x"), spec.get("y"), spec.get("group")] if c] or spec.get("variables", [])
    with open(out_dir / resources["tsv"], "w", encoding="utf-8", newline="") as fh:
        w = csv.writer(fh, delimiter="\t", lineterminator="\n")
        w.writerow(table["columns"])
        for row in table["rows"]:
            w.writerow([cell_text(row.get(c)) for c in table["columns"]])
    with open(out_dir / resources["csv"], "w", encoding="utf-8", newline="") as fh:
        w = csv.writer(fh, lineterminator="\n")
        w.writerow(table["columns"])
        for row in table["rows"]:
            w.writerow([cell_text(row.get(c)) for c in table["columns"]])
    write_json(out_dir / resources["spec"], spec)
    write_json(out_dir / resources["analysis"], analysis)
    write_json(out_dir / resources["lineage"], {"figure_id": spec.get("figure_id"),
                                                "source_columns": source_cols,
                                                "source_snapshot": "source_data.tsv",
                                                "cleaning": "missing/outlier flagged, never imputed"})
    hashes = {}
    for name in ("pdf", "png", "svg", "tsv", "csv", "spec", "analysis", "lineage"):
        fname = files.get(name, {}).get("file") if name in ("pdf", "png", "svg") else resources.get(name)
        p = out_dir / fname
        if p.is_file():
            data = p.read_bytes()
            if name == "pdf":
                data = _normalize_pdf_bytes(data)
            elif name == "svg":
                data = _normalize_svg_bytes(data)
            hashes[name] = hashlib.sha256(data).hexdigest()
    return {"analysis": analysis, "caption": caption, "files": files, "checks": [],
            "resources": resources, "hashes": hashes, "spec": spec}


# ---------------------------------------------------------------------------
# result assembly
# ---------------------------------------------------------------------------
# deep audit: independent numeric recheck + file metadata (rigor evidence)
# ---------------------------------------------------------------------------
def _png_dpi(path: Path):
    """Parse the PNG pHYs chunk to read the physical DPI (pure stdlib)."""
    try:
        data = path.read_bytes()
        if data[:8] != b"\x89PNG\r\n\x1a\n":
            return None
        i = 8
        while i + 12 <= len(data):
            length = int.from_bytes(data[i:i + 4], "big")
            ctype = data[i + 4:i + 8]
            if ctype == b"pHYs":
                px = int.from_bytes(data[i + 8:i + 12], "big")
                py = int.from_bytes(data[i + 12:i + 16], "big")
                unit = data[i + 16]
                if unit == 1 and px and py:
                    return (round(px * 0.0254, 1), round(py * 0.0254, 1))
            i += 12 + length
    except Exception:
        return None
    return None


def _pdf_embedded_fonts(path: Path):
    data = path.read_bytes()
    return b"FontFile" in data or b"FontDescriptor" in data


def _svg_text(path: Path):
    import xml.etree.ElementTree as ET
    root = ET.parse(str(path)).getroot()
    return ["".join(node.itertext()) for node in root.iter()
            if node.tag.rsplit("}", 1)[-1] == "text"]


def _png_bbox(path: Path):
    """Compute the bounding box of non-white pixels in a PNG using only stdlib (zlib+struct)."""
    import struct
    import zlib
    data = path.read_bytes()
    if data[:8] != b"\x89PNG\r\n\x1a\n":
        return None
    pos = 8
    width = height = bit_depth = color_type = interlace = None
    idat = bytearray()
    while pos + 12 <= len(data):
        length = int.from_bytes(data[pos:pos + 4], "big")
        ctype = data[pos + 4:pos + 8]
        chunk = data[pos + 8:pos + 8 + length]
        if ctype == b"IHDR":
            width, height, bit_depth, color_type, _, _, interlace = struct.unpack(">IIBBBBB", chunk[:13])
        elif ctype == b"IDAT":
            idat += chunk
        elif ctype == b"IEND":
            break
        pos += 12 + length
    if width is None or height is None or bit_depth != 8 or color_type not in (2, 6) or interlace != 0:
        return None
    bpp = 3 if color_type == 2 else 4
    stride = width * bpp
    try:
        raw = zlib.decompress(bytes(idat))
    except zlib.error:
        return None
    out = bytearray()
    prev = bytearray(stride)
    i = 0
    for _y in range(height):
        f = raw[i]
        i += 1
        line = bytearray(raw[i:i + stride])
        i += stride
        if f == 1:
            for x in range(bpp, stride):
                line[x] = (line[x] + line[x - bpp]) & 0xFF
        elif f == 2:
            for x in range(stride):
                line[x] = (line[x] + prev[x]) & 0xFF
        elif f == 3:
            for x in range(stride):
                a = line[x - bpp] if x >= bpp else 0
                line[x] = (line[x] + ((a + prev[x]) >> 1)) & 0xFF
        elif f == 4:
            for x in range(stride):
                a = line[x - bpp] if x >= bpp else 0
                b = prev[x]
                c = prev[x - bpp] if x >= bpp else 0
                p = a + b - c
                pa, pb, pc = abs(p - a), abs(p - b), abs(p - c)
                pr = a if (pa <= pb and pa <= pc) else (b if pb <= pc else c)
                line[x] = (line[x] + pr) & 0xFF
        out += line
        prev = line
    min_x, min_y, max_x, max_y = width, height, -1, -1
    for y in range(height):
        base = y * stride
        for x in range(width):
            px = base + x * bpp
            if out[px] < 250 or out[px + 1] < 250 or out[px + 2] < 250:
                if x < min_x:
                    min_x = x
                if x > max_x:
                    max_x = x
                if y < min_y:
                    min_y = y
                if y > max_y:
                    max_y = y
    if max_x < 0:
        return None
    return (min_x, min_y, max_x, max_y)


def _png_margins(path: Path, width_mm: float, height_mm: float):
    bbox = _png_bbox(path)
    if bbox is None:
        return {"blank": True, "pass": False}
    min_x, min_y, max_x, max_y = bbox
    dpi = _png_dpi(path)
    if not dpi:
        return {"blank": False, "pass": True, "detail": "no pHYs DPI; skipped"}
    dpi_x, dpi_y = dpi
    margins = {"left_in": min_x / dpi_x, "top_in": min_y / dpi_y,
               "right_in": (max(_png_wh(path)[0], 1) - max_x) / dpi_x,
               "bottom_in": (_png_wh(path)[1] - max_y) / dpi_y}
    mn = min(margins.values())
    return {"blank": False, "margins": {k: round(v, 3) for k, v in margins.items()},
            "min_margin_in": round(mn, 3), "clipped": mn < 0.02, "pass": mn >= 0.02}


def _png_wh(path: Path):
    data = path.read_bytes()
    if data[:8] != b"\x89PNG\r\n\x1a\n":
        return (0, 0)
    import struct
    width, height = struct.unpack(">II", data[16:24])
    return (width, height)


def _near(a, b, tol=1e-4):
    if a is None or b is None:
        return a is None and b is None
    try:
        fa, fb = float(a), float(b)
    except (TypeError, ValueError):
        return False
    if not (math.isfinite(fa) and math.isfinite(fb)):
        return False
    return abs(fa - fb) <= tol * max(1.0, abs(fa), abs(fb))


def _recheck_figure(spec: dict, analysis: dict, out_dir: Path, index: int) -> list:
    """Independently recompute key statistics from figure_N.tsv and compare to analysis."""
    issues = []
    tsv = out_dir / f"figure_{index}.tsv"
    try:
        with open(tsv, "r", encoding="utf-8", newline="") as fh:
            rows = list(csv.DictReader(fh, delimiter="\t"))
    except Exception:
        return [{"check": "independent_numeric_recheck", "pass": False, "detail": "cannot read plot TSV"}]
    chart = spec["chart_type"]
    stats = analysis.get("statistics") or {}

    def col(name):
        return [r.get(name) for r in rows]

    if chart in ("bar_with_error_points", "comparison_auto", "boxplot_points", "violin_points"):
        x, y = spec.get("x"), spec.get("y")
        if x and y and x in rows[0] if rows else False:
            xs = col(x); ys = [_to_number(v, spec.get("sentinels")) for v in col(y)]
            by = {}
            for xi, yi in zip(xs, ys):
                if xi not in (None, "") and yi is not None:
                    by.setdefault(str(xi), []).append(yi)
            groups = {str(g.get("category")): g for g in stats.get("groups", [])}
            if set(by) != set(groups):
                issues.append(f"category sets differ: tsv={sorted(by)} analysis={sorted(groups)}")
            for cat, vals in by.items():
                d = describe(vals)
                g = groups.get(cat, {})
                for field in ("n", "mean", "sd", "se", "ci95"):
                    if g.get(field) is not None and not _near(g.get(field), d[field]):
                        issues.append(f"{cat}.{field}: analysis={g.get(field)!r} recheck={d[field]!r}")
    elif chart == "scatter_with_fit":
        x, y = spec.get("x"), spec.get("y")
        if x and y:
            xs = [_to_number(v, spec.get("sentinels")) for v in col(x)]
            ys = [_to_number(v, spec.get("sentinels")) for v in col(y)]
            pr = pearson(xs, ys)
            claimed = stats.get("pearson") or {}
            if pr.get("r") is not None and not _near(claimed.get("r"), pr["r"]):
                issues.append(f"pearson.r: analysis={claimed.get('r')!r} recheck={pr['r']!r}")
            fit = analysis.get("fit") or {}
            lr = linregress(xs, ys)
            if lr and fit:
                for field in ("slope", "intercept", "n"):
                    if not _near(fit.get(field), lr[field]):
                        issues.append(f"fit.{field}: analysis={fit.get(field)!r} recheck={lr[field]!r}")
    elif chart == "correlation_heatmap":
        variables = [v for v in (spec.get("variables") or []) if v in (rows[0] if rows else {})]
        matrix = stats.get("matrix") or {}
        for a in variables:
            for b in variables:
                r = pearson(col(a), col(b))
                key = f"{a}|{b}"
                claimed = matrix.get(key)
                if r.get("r") is None:
                    if claimed is not None:
                        issues.append(f"{key}: analysis={claimed!r} recheck=null")
                elif not _near(claimed, r["r"]):
                    issues.append(f"{key}: analysis={claimed!r} recheck={r['r']!r}")
    return [{"check": "independent_numeric_recheck", "pass": not issues, "detail": "; ".join(issues) if issues else "ok"}]


def _file_metadata_audit(built: dict, spec: dict, out_dir: Path, index: int) -> list:
    checks = []
    files = built["files"]
    png = out_dir / f"figure_{index}.png"
    pdf = out_dir / f"figure_{index}.pdf"
    svg = out_dir / f"figure_{index}.svg"
    if png.is_file():
        dpi = _png_dpi(png)
        expected_dpi = float(spec.get("dpi") or 600)
        checks.append({"check": "png_dpi", "pass": bool(dpi) and min(dpi) >= min(expected_dpi, 300),
                       "detail": f"dpi={dpi} expected>=300"})
        m = _png_margins(png, float(spec.get("width_mm") or 89), float(spec.get("height_mm") or 62))
        checks.append({"check": "png_not_blank_and_margins", "pass": bool(m.get("pass")),
                       "detail": json.dumps(m, ensure_ascii=False)})
    if pdf.is_file():
        checks.append({"check": "pdf_embedded_fonts", "pass": _pdf_embedded_fonts(pdf),
                       "detail": "FontFile/FontDescriptor present"})
    if svg.is_file():
        try:
            texts = _svg_text(svg)
            joined = " ".join(texts)
            missing = [str(v) for v in (spec.get("x_label"), spec.get("y_label")) if v and v not in joined]
            checks.append({"check": "svg_editable_text", "pass": len(texts) > 0 and not missing,
                           "detail": f"{len(texts)} text elements; missing labels={missing}"})
        except Exception as exc:
            checks.append({"check": "svg_editable_text", "pass": False, "detail": str(exc)})
    if spec["chart_type"] == "correlation_heatmap":
        hm = built["analysis"].get("heatmap") or {}
        checks.append({"check": "heatmap_diverging_colorbar", "pass": bool(hm.get("colorbar")),
                       "detail": "Pearson r labelled diverging colorbar fixed [-1,1]"})
    if _has_cjk(str(spec.get("x_label")) + str(spec.get("y_label")) + str(spec.get("title"))):
        checks.append({"check": "cjk_font_family", "pass": bool(_CJK_FONT_NAME),
                       "detail": f"cjk_font={_CJK_FONT_NAME or 'missing'}"})
    # palette: Okabe-Ito is colour-blind-safe; verify greyscale luminance separation of the first three colours
    gaps = [abs(a - b) for i, a in enumerate(_LUMA[:3]) for b in _LUMA[i + 1:3]]
    checks.append({"check": "palette_greyscale_separation",
                   "pass": bool(gaps) and min(gaps) >= 0.12,
                   "detail": f"Okabe-Ito first-3 colours min luminance gap={min(gaps):.3f} (>=0.12 required)"})
    return checks


def _artifact_hash(path: Path) -> str:
    try:
        return sha256_file(path)
    except Exception:
        return ""


def _route_specs(case, reqs, table, dictionary):
    """Route every request to a concrete spec or an unrouted entry."""
    specs, unrouted = [], []
    for index, req in enumerate(reqs, 1):
        fid = str(req.get("figure_id") or f"FIG{index}")
        chart, variables, rejected = route_chart(req, table, dictionary)
        if not chart:
            unrouted.append({"figure_id": fid, "status": "no_builder", "purpose": req.get("purpose"),
                             "chart_type": None, "rejected_alternatives": rejected})
            continue
        venue = venue_for(case, req)
        sentinels = []
        for col in (req.get("x"), req.get("y"), req.get("group")):
            if col:
                s = (dictionary.get(col) or {}).get("missing_values") or (dictionary.get(col) or {}).get("sentinels") or []
                sentinels += [str(v) for v in as_list(s)]
        sentinels = list(dict.fromkeys(sentinels))
        spec = {"figure_id": fid, "purpose": req.get("purpose"), "chart_type": chart,
                "x": req.get("x"), "y": req.get("y"), "group": req.get("group"),
                "variables": variables, "error_bar": req.get("error_bar"),
                "significance": req.get("significance"), "title": req.get("title"),
                "x_label": req.get("x_label"), "y_label": req.get("y_label"),
                "unit": req.get("unit"), "x_unit": req.get("x_unit"),
                "fit_group": req.get("fit_group"), "width_mm": venue["width_mm"],
                "height_mm": venue["height_mm"], "dpi": venue["dpi"],
                "log_y": req.get("log_y"), "log_scale": req.get("log_scale"),
                "y_scale": req.get("y_scale"), "yscale": req.get("yscale"),
                "sentinels": sentinels}
        requested_formats = set(str(f).strip().lower() for f in
                                as_list(first_present(req, "format", "formats", default=list(FORMATS)) or list(FORMATS))
                                if str(f).strip())
        specs.append({"spec": spec, "venue": venue, "req": req, "index": index,
                      "rejected": rejected, "fid": fid, "chart": chart,
                      "requested_formats": requested_formats})
    return specs, unrouted


def _build_pass(specs, table, dictionary, target_dir):
    """Render + export every figure into target_dir. Returns (figures_out, hashes_by_index)."""
    figures_out, hashes = [], {}
    for item in specs:
        built = build_figure(item["spec"], table, dictionary, item["venue"], target_dir, item["index"])
        hashes[item["index"]] = built["hashes"]
        figures_out.append((item, built))
    return figures_out, hashes


def run(case: dict, task_text: str, out_dir: Path, work_dir: Path) -> dict:
    base_dir = Path(str(work_dir)).resolve() if work_dir else Path(".").resolve()
    table = load_table(case, base_dir)
    dictionary = load_dictionary(case, base_dir)
    reqs = load_requests(case, base_dir)
    case_id = str(first_present(case, "case_id", "caseId", default="") or "")
    if not task_text:
        task_text = str(first_present(case, "task_instruction", "task", "question", default="") or "")
    assumptions = []
    if not reqs and table["rows"]:
        reqs, assumptions = suggest_workorder(case, table, dictionary, task_text)
    if not table["rows"]:
        return emit_failure(case, "case 未提供非空数据表", out_dir)

    out_dir.mkdir(parents=True, exist_ok=True)
    # copy the pipeline scripts into the output dir so the deliverable is self-contained
    # and re-runnable from /app/output alone
    try:
        import shutil as _shutil
        _shutil.copy(Path(__file__), out_dir / "viz.py")
        sibling = Path(__file__).parent / "check_viz.py"
        if sibling.is_file():
            _shutil.copy(sibling, out_dir / "check_viz.py")
    except Exception:
        pass
    snap_path = out_dir / "source_data.tsv"
    with open(snap_path, "w", encoding="utf-8", newline="") as fh:
        w = csv.DictWriter(fh, fieldnames=table["columns"], delimiter="\t", lineterminator="\n")
        w.writeheader()
        for row in table["rows"]:
            w.writerow({c: cell_text(row.get(c)) for c in table["columns"]})
    source_meta = {
        "name": table.get("name"), "note": table.get("note"), "source_path": table.get("source_path"),
        "n_rows": len(table["rows"]), "columns": table["columns"], "snapshot": "source_data.tsv",
        "snapshot_sha256": sha256_file(snap_path),
    }
    write_json(out_dir / "dependencies.json", {
        "numpy": True, "matplotlib": True, "scipy": _scipy_stats is not None,
        "environment_declaration": _probe_env(base_dir)})

    specs, unrouted = _route_specs(case, reqs, table, dictionary)

    # pass 1 (real outputs) + pass 2 (independent re-render for SHA-256 reproduction)
    built_pairs, hashes1 = _build_pass(specs, table, dictionary, out_dir)
    hashes2 = {}
    repro_dir = out_dir / ".repro_tmp"
    try:
        import shutil
        _, hashes2 = _build_pass(specs, table, dictionary, repro_dir)
    except Exception:
        hashes2 = {}
    finally:
        try:
            shutil.rmtree(repro_dir, ignore_errors=True)
        except Exception:
            pass

    figures_out, maps, gaps, format_gaps = [], [], [], []
    status = {"overall": "partial", "completed": [], "unmet": []}
    uncertainties = [{"item": "视觉语义复核",
                      "reason": "像素边距、字体、色板和数值检查不能证明图型与研究问题完全匹配"}]

    for item, built in built_pairs:
        req = item["req"]; fid = item["fid"]; chart = item["chart"]
        spec = item["spec"]; venue = item["venue"]; index = item["index"]
        rejected = item["rejected"]; requested_formats = item["requested_formats"]

        unknown = sorted(requested_formats - set(FORMATS))
        if unknown:
            format_gaps.append({"figure_id": fid, "formats": unknown,
                                "reason": "导出格式超出支持范围；交付 PDF/600dpi PNG/可编辑 SVG，未伪造缺失格式"})
            gaps.append(f"{fid}: 请求的导出格式 {unknown} 不在支持范围内；已交付 PDF/PNG/SVG 并显式记录")

        layout = built["analysis"].get("layout_adjustment")

        # reproduction comparison
        before = hashes1.get(index, {}); after = hashes2.get(index, {})
        per_file = {name: before.get(name) is not None and before.get(name) == after.get(name)
                    for name in sorted(set(before) | set(after))}
        end_to_end = bool(per_file) and all(per_file.values())

        checks = []
        checks.append({"check": "analysis_status", "pass": built["analysis"]["status"] == "ok",
                       "detail": built["analysis"].get("reason") or "ok"})
        checks.append({"check": "caption_self_contained", "pass": bool(built["caption"].get("standalone_text")),
                       "detail": "title/axes/n/method"})
        for fmt in FORMATS:
            checks.append({"check": f"{fmt}_on_disk", "pass": bool(built["files"].get(fmt, {}).get("exists")),
                           "detail": f"figure_{index}.{fmt}"})
        checks.append({"check": "requested_formats", "pass": bool(requested_formats & set(FORMATS)),
                       "detail": f"requested={sorted(requested_formats)}; unknown={unknown}"})
        checks.append({"check": "end_to_end_reproduce", "pass": end_to_end,
                       "detail": "raw snapshot → stats → PDF/PNG/SVG, two independent renders"})
        # deep audit: independent numeric recheck + file metadata
        checks.extend(_recheck_figure(spec, built["analysis"], out_dir, index))
        checks.extend(_file_metadata_audit(built, spec, out_dir, index))
        all_pass = bool(checks) and all(c["pass"] for c in checks)
        status_flag = "delivered" if all_pass else "partial"
        if status_flag != "delivered":
            reason = built["analysis"].get("reason") or "QA/reproduction incomplete: " + ", ".join(
                c["check"] for c in checks if not c["pass"])
            status["unmet"].append({"item": f"{fid} 图件", "reason": reason})
            gaps.append(f"{fid}: {reason}")

        source_cols = [c for c in [spec.get("x"), spec.get("y"), spec.get("group")] if c] or spec.get("variables", [])
        figures_out.append({
            "figure_id": fid, "status": status_flag, "purpose": req.get("purpose"),
            "chart_type": chart, "actual_chart_type": built["analysis"].get("actual_chart_type", chart),
            "selection_rationale": f"purpose={req.get('purpose')}; requested={req.get('chart_hint') or req.get('chart_type') or 'auto'}; executable route={chart}",
            "rejected_alternatives": rejected,
            "venue": {k: venue[k] for k in ("name", "width_mm", "height_mm", "dpi", "min_font_pt")},
            "layout_adjustment": layout,
            "format_gaps": [g for g in format_gaps if g.get("figure_id") == fid],
            "preparation": {"status": "ok", "n_used": len(table["rows"]),
                            "cleaning": "missing/outlier flagged (never imputed); duplicates reported"},
            "analysis": built["analysis"], "caption": built["caption"],
            "resources": built["resources"], "files": built["files"],
            "qa": {"checks": checks, "all_pass": all_pass},
            "reproduce": {"commands": ["python3 -B viz.py --case /input/case.json --work /app/work --out /app/output"],
                          "per_file_sha_match": per_file, "end_to_end_sha_match": end_to_end},
        })
        maps.append({"figure_id": fid, "plot_data": f"figure_{index}.tsv", "lineage": f"figure_{index}_lineage.json",
                     "source_columns": source_cols, "mapping": _mapping_for(chart, spec),
                     "aggregation": "documented in analysis JSON; raw points retained"})

    for item in unrouted:
        status["unmet"].append({"item": f"{item['figure_id']} 图型路由",
                                "reason": "图型/变量组合未形成可执行路由"})
        gaps.append(f"{item['figure_id']}: 图型/变量组合未形成可执行路由")
        figures_out.append(item)

    delivered = [f for f in figures_out if f.get("status") == "delivered"]
    notes = [
        "PDF、PNG、SVG 由同一 matplotlib 绘图脚本生成；默认 PNG 600dpi，最低 300dpi。",
        "原始快照、清洗规则、绘图 TSV、统计和运行证据随结果保存。",
        "自动检查不替代科学语义审查。",
    ]
    if assumptions:
        notes.append("自然语言案例：确定性建议器生成出图工单，假设如下——" + "；".join(assumptions))

    evidence_map = {
        "source": source_meta, "dependencies": "dependencies.json",
        "scripts": ["viz.py", "check_viz.py"],
        "reproduce_commands": ["python3 -B viz.py --case /input/case.json --work /app/work --out /app/output"],
        "gaps": gaps,
    }
    status["overall"] = "complete" if reqs and len(delivered) == len(reqs) and not status["unmet"] else \
        ("empty" if not reqs else "partial")
    if status["overall"] == "complete":
        status["completed"] = ["原始快照与数据字典适配", "出图工单路由", "matplotlib 统计绘图",
                               "PDF/PNG/SVG 三格式导出", "独立数值与复现审计"]
    status_view = {"overall": status["overall"], "gaps": gaps, "notes": notes, "uncertainty": uncertainties}
    baseline_obj = {"claim": "同一数据与任务要求下，本 Skill 相对基础 Agent/通用绘图方案的确定性防御对照；平台侧公平对照由组织方自行运行，本表不虚构基线数字",
                    "dimensions": BASELINE_COMPARISON,
                    "verified_by": ["figures[].reproduce.end_to_end_sha_match", "check_viz.py 全 PASS"]}
    result = {
        "case_id": case_id,
        "figures": {"n_requested": len(reqs), "n_delivered": len(delivered),
                    "figures": figures_out, "format_gaps": format_gaps,
                    "export_policy": {"default_formats": list(FORMATS), "png_dpi": 600, "svg_text": "editable",
                                      "pdf_fonts": "embedded (fonttype 42)",
                                      "unsupported_requests": "记录为范围外缺口并交付默认三格式"}},
        "data_to_visual_map": {"n_figures": len(maps), "maps": maps,
                               "note": "绘图 TSV 保留完整精度；聚合统计回指 analysis JSON 和 lineage"},
        "baseline_comparison": baseline_obj,
        "evidence_map": evidence_map,
        "状态说明": status_view,
        "status": status,
        "evidence": {"figure_pipeline": evidence_map, "notes": notes},
        "uncertainty": uncertainties,
    }
    result = _bind_contract(case, result)
    write_json(out_dir / "result.json", result)
    return result


def _mapping_for(chart, spec):
    x, y, group = spec.get("x"), spec.get("y"), spec.get("group")
    variables = spec.get("variables") or []
    mapping = {
        "bar_with_error_points": [("x", "x position/category"), ("y", "bar length + raw point y"), ("y", "declared uncertainty")],
        "comparison_auto": [("x", "category position"), ("y", "point/box distribution")],
        "boxplot_points": [("x", "category position"), ("y", "box distribution + raw points")],
        "violin_points": [("x", "category position"), ("y", "density shape + raw points")],
        "scatter_with_fit": [("x", "x position"), ("y", "y position"), ("group", "colour + shape")],
        "line_series": [("x", "ordered x"), ("y", "y position"), ("group", "colour + linetype")],
        "histogram": [("x", "continuous bin position")],
        "stacked_bar": [("x", "whole/category position"), ("y", "stacked length"), ("group", "component colour")],
        "category_count": [("x", "sorted category + computed count length")],
        "correlation_heatmap": [("variables", "row/column"), ("correlation", "diverging colour + colorbar")],
    }
    return [{"source": s, "channel": c} for s, c in mapping.get(chart, [])]


def _bind_contract(case, result):
    contract = first_present(case, "output_contract", "outputContract", default={}) or {}
    if isinstance(contract, list):
        contract = {str(k): "" for k in contract}
    if not isinstance(contract, dict):
        return result
    aliases = {"deliverable": "figures", "deliverables": "figures", "analysis_result": "figures", "分析结果": "figures",
               "quality_evidence": "evidence_map", "reproducibility": "evidence_map", "质量与复现证据": "evidence_map",
               "exceptions": "状态说明", "exception_notes": "状态说明", "异常说明": "状态说明"}
    for key in contract:
        canonical = aliases.get(key, key)
        if key not in result and canonical in result:
            result[key] = result[canonical]
    return result


def _probe_env(base_dir: Path):
    for base in _candidate_bases(base_dir):
        for cand in (base / "environment" / "resources.yaml", base / "resources.yaml"):
            if cand.is_file():
                try:
                    text = cand.read_text(encoding="utf-8")
                except OSError:
                    continue
                entry = {"path": str(cand), "sha256": sha256_text(text)}
                declared_fonts = []
                try:
                    import yaml
                    parsed = yaml.safe_load(text)
                    if isinstance(parsed, dict):
                        entry["keys"] = sorted(str(k) for k in parsed)
                        fonts = parsed.get("fonts")
                        if isinstance(fonts, list):
                            declared_fonts = [str(f.get("family") or f) if isinstance(f, dict) else str(f) for f in fonts]
                            entry["declared_fonts"] = declared_fonts[:20]
                        tools = parsed.get("tools") or parsed.get("preinstalled")
                        if isinstance(tools, (list, dict)):
                            names = list(tools) if isinstance(tools, dict) else [str(t.get("name") or t) if isinstance(t, dict) else str(t) for t in tools]
                            entry["declared_tools"] = names[:30]
                except Exception:
                    entry["excerpt"] = text[:1500]
                # register declared CJK fonts so Chinese labels do not render as boxes
                if declared_fonts:
                    try:
                        plt.rcParams["font.sans-serif"] = declared_fonts + list(plt.rcParams.get("font.sans-serif", []))
                        entry["fonts_registered"] = True
                    except Exception:
                        entry["fonts_registered"] = False
                return entry
    return "not found in runtime (recorded as absent)"


def emit_failure(case: dict, error: str, out_dir: Path) -> dict:
    case_id = str(first_present(case, "case_id", "caseId", default="") or "")
    out_dir.mkdir(parents=True, exist_ok=True)
    result = {
        "case_id": case_id,
        "figures": {"n_requested": 0, "n_delivered": 0, "figures": [], "format_gaps": []},
        "data_to_visual_map": {"n_figures": 0, "maps": []},
        "evidence_map": {"error": error},
        "状态说明": {"overall": "input_error", "gaps": [error], "notes": [], "uncertainty": []},
        "status": {"overall": "input_error", "completed": [], "unmet": [{"item": "运行失败", "reason": error}]},
        "evidence": {"error": error},
        "uncertainty": [],
    }
    result = _bind_contract(case, result)
    write_json(out_dir / "result.json", result)
    return result


def main(argv=None):
    ap = argparse.ArgumentParser(description=__doc__)
    ap.add_argument("--case", default="/input/case.json")
    ap.add_argument("--task", default="/input/task.md")
    ap.add_argument("--work", default="/app/work")
    ap.add_argument("--out", default="/app/output")
    ap.add_argument("--dry-run", action="store_true")
    args = ap.parse_args(argv)
    case_path = Path(args.case)
    task_text = ""
    if Path(args.task).is_file():
        try:
            task_text = Path(args.task).read_text(encoding="utf-8-sig")
        except Exception:
            task_text = ""
    out_dir = Path(args.out).resolve()
    work_dir = Path(args.work).resolve() if args.work else case_path.parent
    try:
        case = load_case(case_path)
        result = run(case, task_text, out_dir, work_dir)
        if args.dry_run:
            print(json.dumps({"case_id": result["case_id"], "status": result["status"]["overall"]}, ensure_ascii=False))
            return 0
        print(json.dumps({"ok": True, "result": str(out_dir / "result.json"), "status": result["status"]["overall"]}, ensure_ascii=False))
        return 0
    except Exception as exc:
        try:
            case = load_case(case_path)
        except Exception:
            case = {}
        emit_failure(case, str(exc), out_dir)
        print(json.dumps({"ok": False, "error": str(exc), "result": str(out_dir / "result.json")}, ensure_ascii=False))
        return 0


if __name__ == "__main__":
    sys.exit(main())
```

### scripts/check_viz.py
```python
#!/usr/bin/env python3
"""check_viz.py —— result.json 契约与图件自检（纯标准库）。

用法：
    python3 check_viz.py --case /input/case.json --result /app/output/result.json
    python3 check_viz.py ... --json

检查项（任一 FAIL 退出码 1）：
  1. result.json 是对象，case_id 与输入 case 一致。
  2. output_contract 每个字段在 result.json 顶层存在且非空。
  3. status.overall ∈ {complete, partial, empty, input_error}；completed/unmet 为列表。
  4. evidence 非空对象。
  5. 无 NaN/Infinity，无 TODO/FIXME/待补充 等占位串。
  6. uncertainty 为列表。
  7. complete 不得含 unmet 或 not_produced。
  8. figures.figures 为列表且 n_delivered 一致；逐图 caption/qa/reproduce/三格式落盘。
  9. evidence_map.source.snapshot 落盘。
"""
from __future__ import annotations

import argparse
import json
import math
import sys
from pathlib import Path

STATUS_ENUM = ("complete", "partial", "empty", "input_error")
TODO_MARKERS = ("TODO", "FIXME", "待补充", "PLACEHOLDER", "TBD", "占位符")
FORMATS = ("pdf", "png", "svg")


def _load(path):
    return json.loads(Path(path).read_text(encoding="utf-8"))


def _walk_strings(node, path="$"):
    if isinstance(node, str):
        yield path, node
    elif isinstance(node, dict):
        for k, v in node.items():
            yield from _walk_strings(v, f"{path}.{k}")
    elif isinstance(node, list):
        for i, v in enumerate(node):
            yield from _walk_strings(v, f"{path}[{i}]")


def _bad_numbers(node, path="$"):
    if isinstance(node, float):
        if math.isnan(node) or math.isinf(node):
            yield path
    elif isinstance(node, dict):
        for k, v in node.items():
            yield from _bad_numbers(v, f"{path}.{k}")
    elif isinstance(node, list):
        for i, v in enumerate(node):
            yield from _bad_numbers(v, f"{path}[{i}]")


def _not_produced_paths(node, path="$"):
    if isinstance(node, dict):
        if node.get("status") == "not_produced":
            yield path
        for k, v in node.items():
            yield from _not_produced_paths(v, f"{path}.{k}")
    elif isinstance(node, list):
        for i, v in enumerate(node):
            yield from _not_produced_paths(v, f"{path}[{i}]")


def check(case_path, result_path):
    checks, fails, warns = [], [], []

    def ok(name, detail=""):
        checks.append({"check": name, "result": "PASS", "detail": detail})

    def fail(name, detail):
        checks.append({"check": name, "result": "FAIL", "detail": detail})
        fails.append(f"{name}: {detail}")

    def warn(name, detail):
        checks.append({"check": name, "result": "WARN", "detail": detail})
        warns.append(f"{name}: {detail}")

    try:
        case = _load(case_path)
    except Exception as exc:
        fail("load_case", str(exc))
        return {"checks": checks, "fails": fails, "warns": warns}
    if isinstance(case, dict) and isinstance(case.get("case"), dict):
        case = case["case"]
    if not isinstance(case, dict):
        fail("load_case", "case.json 顶层不是对象")
        return {"checks": checks, "fails": fails, "warns": warns}

    try:
        result = _load(result_path)
    except Exception as exc:
        fail("load_result", str(exc))
        return {"checks": checks, "fails": fails, "warns": warns}
    if not isinstance(result, dict):
        fail("result_type", "result.json 顶层不是对象")
        return {"checks": checks, "fails": fails, "warns": warns}
    ok("result_type")

    case_id = str(case.get("case_id") or case.get("caseId") or "")
    rid = str(result.get("case_id") or "")
    if not rid:
        fail("case_id", "result.json 缺 case_id")
    elif case_id and rid != case_id:
        fail("case_id", f"不一致：case={case_id!r} result={rid!r}")
    else:
        ok("case_id", rid)

    contract = case.get("output_contract") or case.get("outputContract") or {}
    if isinstance(contract, list):
        contract = {str(k): "" for k in contract}
    if not isinstance(contract, dict):
        contract = {}
    if not contract:
        warn("output_contract", "case.json 未声明 output_contract，跳过字段核对")
    missing = [k for k in contract if k not in result]
    empty = [k for k in contract if k in result and result[k] in (None, "", [], {})]
    overall_hint = (result.get("status") or {}).get("overall") if isinstance(result.get("status"), dict) else None
    if missing:
        fail("contract_fields", f"缺字段 {missing}")
    elif empty and overall_hint not in ("empty", "input_error"):
        fail("contract_fields", f"字段为空 {empty}")
    elif empty:
        ok("contract_fields", f"{len(contract)} 个字段存在；{overall_hint} 状态允许空主结果 {empty}")
    else:
        ok("contract_fields", f"{len(contract)} 个字段齐备")

    status = result.get("status")
    if not isinstance(status, dict):
        fail("status", "status 不是对象")
    else:
        overall = status.get("overall")
        if overall not in STATUS_ENUM:
            fail("status.overall", f"{overall!r} 不在 {STATUS_ENUM}")
        else:
            ok("status.overall", overall)
        for key in ("completed", "unmet"):
            if not isinstance(status.get(key), list):
                fail(f"status.{key}", "应为列表")
        if isinstance(status.get("completed"), list) and isinstance(status.get("unmet"), list):
            ok("status.lists", f"completed={len(status['completed'])} unmet={len(status['unmet'])}")
            if overall == "complete" and status["unmet"]:
                fail("status.consistency", "overall=complete 但 unmet 非空")
            if overall in ("empty", "input_error") and empty and not status["unmet"]:
                fail("status.consistency", f"空主结果 {empty} 未在 unmet 说明原因")
        not_produced = list(_not_produced_paths(result))
        if overall == "complete" and not_produced:
            fail("status.consistency", f"overall=complete 但存在 not_produced：{not_produced[:3]}")
        elif overall in ("partial", "empty") and not status.get("unmet") and not_produced:
            fail("status.consistency", f"存在 not_produced 但 unmet 未记录：{not_produced[:3]}")

    evidence = result.get("evidence")
    if not isinstance(evidence, dict) or not evidence:
        fail("evidence", "evidence 缺失或为空对象")
    else:
        ok("evidence", f"{len(evidence)} 个证据分区")

    if not isinstance(result.get("uncertainty"), list):
        fail("uncertainty", "uncertainty 缺失或不是列表")
    else:
        ok("uncertainty", f"{len(result['uncertainty'])} 条")

    bad = list(_bad_numbers(result))
    if bad:
        fail("numbers", f"NaN/Infinity 出现在 {bad[:3]}")
    else:
        ok("numbers")

    hits = [(p, s) for p, s in _walk_strings(result) if any(m in s for m in TODO_MARKERS) and len(s) <= 200]
    if hits:
        warn("placeholders", f"{len(hits)} 处疑似占位：{[h[0] for h in hits][:3]}")
    else:
        ok("placeholders")

    # figure-specific gate
    figures_obj = result.get("figures") or {}
    figures = figures_obj.get("figures")
    if not isinstance(figures, list):
        fail("figures", "figures.figures 缺失或不是列表")
    else:
        if figures_obj.get("n_delivered") != sum(item.get("status") == "delivered" for item in figures):
            fail("figures", "n_delivered 与逐图状态不一致")
        else:
            ok("figures", f"n_delivered={figures_obj.get('n_delivered')}")
        status_view = result.get("状态说明")
        if isinstance(status_view, dict) and status_view.get("overall") != (status or {}).get("overall"):
            fail("figures", "状态说明.overall 与 status.overall 不一致")
        base = Path(result_path).parent
        for index, figure in enumerate(figures):
            fid = str(figure.get("figure_id") or index + 1)
            if figure.get("status") != "delivered":
                continue
            if not (figure.get("caption") or {}).get("standalone_text"):
                fail(f"{fid}", "缺独立图注")
            if not (figure.get("qa") or {}).get("all_pass"):
                fail(f"{fid}", "QA 未全过")
            if not (figure.get("reproduce") or {}).get("end_to_end_sha_match"):
                fail(f"{fid}", "缺端到端重跑一致证据")
            for extension in FORMATS:
                entry = (figure.get("files") or {}).get(extension) or {}
                fname = entry.get("file")
                if not fname or not entry.get("exists") or not (base / fname).is_file():
                    fail(f"{fid}", f"{extension} 未实际落盘")
            for resource, filename in (figure.get("resources") or {}).items():
                if filename and not (base / filename).is_file():
                    fail(f"{fid}", f"资源 {resource}={filename} 未实际落盘")
        ev = result.get("evidence_map") or {}
        snapshot = (ev.get("source") or {}).get("snapshot")
        if snapshot and not (base / snapshot).is_file():
            fail("evidence_map", "原始数据快照缺失")

    valid = not fails
    return {"valid": valid, "checks": checks, "fails": fails, "warns": warns,
            "case_id": rid, "status": (status or {}).get("overall") if isinstance(status, dict) else None}


def main(argv=None):
    ap = argparse.ArgumentParser(description=__doc__)
    ap.add_argument("--case", default="/input/case.json")
    ap.add_argument("--result", default="/app/output/result.json")
    ap.add_argument("--json", action="store_true")
    args = ap.parse_args(argv)
    report = check(args.case, args.result)
    if args.json:
        print(json.dumps(report, ensure_ascii=False, indent=1))
    else:
        for c in report["checks"]:
            print(f"[{c['result']:4}] {c['check']}: {c['detail']}")
        print("-" * 60)
        print("PASS" if report["valid"] else f"FAIL ({len(report['fails'])})")
    return 0 if report["valid"] else 1


if __name__ == "__main__":
    sys.exit(main())
```
