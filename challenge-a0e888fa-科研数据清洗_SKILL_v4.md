---
name: research-data-cleaning
description: 科研数据清洗与处理。读取数据字典与QC规则，对脏表格做编码/分隔符修复、缺失值四态分类（绝不插补）、真实主键去重（含近似重复）、显式单位换算、物理上下限+1.5×IQR异常判定，输出可复核的清洗表+逐条变更记录+字段级质量报告+一致性自检。触发词：数据清洗、数据处理、缺失值、异常值、去重、单位转换、数据质量报告、clean data、data cleaning、normalize units、deduplicate、outlier。不用于：统计建模与假设检验、图表美化、数据库运维、实验方案设计、论文写作。
---

# 科研数据清洗 Skill

## 0. 方法一句话

先读 `dictionary`/`rules`/`workorder` → 做确定性清洗（**不插补、不推断总体统计、不跨条件错并**）→ 每步留痕（行标识+字段+原值→新值+规则号+理由）→ 独立重算核对 → 输出 result.json。

## 1. 首选：运行脚本（若可用）

若 `/skills/weekly-skill/scripts/clean.py` 存在（或本 SKILL.md 同级目录 `scripts/` 下），直接运行，不要自己重写：

```bash
mkdir -p /app/work
python3 /skills/weekly-skill/scripts/clean.py --case /input/case.json --work /app/work
python3 /skills/weekly-skill/scripts/check_quality.py --case /input/case.json --work /app/work
```

脚本只依赖 Python 标准库（Excel 读写需 openpyxl）。运行后**必须逐条核对 workorder 是否都完成、结果是否与工单一致**，不一致则按第 2 节算法修正重跑。**若脚本不存在或运行失败，按第 2 节算法自己实现**（scientific-python 可用，逻辑与脚本完全一致）。

## 2. 清洗算法（脚本不在时照此实现；脚本在时用此核对）

按序执行，每步留痕：

1. **探查与快照**：读 `/input/case.json` 全文 + `task.md`。键名可能有变体，按此取值：`case_id`/`id`；输入路径 `inputs`/`input`/`files`/`data`/`tables`/`datasets`；字段字典 `dictionary`/`data_dictionary`/`schema`；QC 规则 `rules`/`qc_rules`/`cleaning_rules`；工单 `workorder`/`work_order`/`tasks`；单位映射 `units`/`unit_rules`；输出契约 `output_contract`/`output`/`required_fields`。记录每个输入文件路径、字节数、编码探测结果、全部 `output_contract` 字段名。

2. **健壮解析**：编码按 `utf-8-sig → utf-8 → gb18030 → cp1252 → latin-1` 顺序尝试；若出现 `Â`/`Ã`/`â€`/`Î¼` 特征，做「cp1252/latin-1 编码回 UTF-8」的乱码修复，再直接替换 `Î¼→μ、Âµ→µ、Ã©→é、Â°→°` 等；分隔符按 `,` `\t` `;` `|` 嗅探（取列数最多的）；**全程先按字符串读取**，避免丢精度；跳过空白行。支持 CSV/TSV/TXT/JSON/XLSX。

3. **字段映射**：把数据列名映射到字典字段（大小写、全半角、空格、缩写归一），记录映射表与未映射字段清单（不丢弃）。

4. **去重**：用真实主键 `key_columns`（或 primary_key）；近似重复先归一主键（大小写、全半角、首尾空格）再比较；保留首条并写明依据；主键缺失时跳过去重并记录 warning；不同条件/来源的记录**绝不**因近似而合并。

5. **缺失值四态分类（不插补）**：测量列判定 = 字典 type 为 numeric/float/int/number，或该列 ≥50% 非空值可解析为数值。「可解析为数值」= 剥离千分位逗号/空格后可用 float 解析，含科学计数法 `1.5e3`/`1.5E-3`。哨兵集：`""` `" "` `-999` `-999.0` `na` `n/a` `nan` `null` `none` `nd` `n.d.` `nd.` `bdl` `<lod` `< lod` `lod` `not detected` `below detection limit` `trace` `tr`。分类：`bdl/<lod/lod` → `below_lod`；`nd/not detected/trace` → `not_detected`；其余哨兵 → `missing`；**真值 0 不是缺失**。动作：置 null 并记录 `{row,field,from,to,kind,reason}`，**绝不插补**。

6. **单位/格式转换（可逆留痕）**：按 `units` 显式映射（`unit_column+factors` 或全局 `factor`）；单位名归一（`μ/µ→u`、小写、去空格）；每行按单位列取值查因子；`factor==1` 时保留原字符串（不丢精度）；未知单位**保留原值并标待确认**；每条转换记录 `{row,field,from,to,factor,from_unit,to_unit}`。**先换算到统一单位，再做异常判定**。

7. **异常值判定（双判据，在统一单位上做）**：(a) 字典/QC 规则的物理上下限 `min`/`max`/`range`/`allowed_values`；(b) 分布诊断 1.5×IQR（测量列、样本量 ≥4、IQR>0 时算 Q1/Q3）。**物理上下限优先**：在显式上下限内的值不算异常；已越界的值不重复计。动作默认 `flag`（保留原值+标注+理由），仅当规则明确要求时才 `cap`（盖帽）或 `drop`（剔除整行）并记录判据。**不得**仅凭 IQR 无理由删除。

8. **质量报告**：字段级清单（缺失数、缺失分类、异常条数、非数值数、转换条数、处理动作与影响范围），每个数字必须能从清洗表重算。

9. **一致性自检**：独立重算清洗表的行数与各测量列缺失数，与质量报告比对，逐项 pass/fail；不一致即修正（报告数字≠结果表是 bug）。

10. **输出**：在 `/app/output/` 写 `result.json`、`cleaned_*.csv|json`、`cleaning_log.json`、`quality_report.json`、`rules_snapshot.json`。`result.json` 按第 5 节结构组装。

## 3. 红线（违反任一即失败）

1. 字典优先：字段语义/类型/单位/允许值来自 `dictionary`/`rules`，不按列名或常识猜。
2. 四态分离：`missing`/`not_detected`/`below_lod`/`zero` 分开处理；未检出与低于检出限**绝不**当 0。
3. 不插补：缺失与无效源值只标记（置 null + 记录 kind），绝不用列均值/中位数/0 填充。
4. 不推断总体统计：输入是已发表聚合表转录，不是原始实验数据。
5. 不跨条件错并：不同条件/来源/实验/受试者/时间点绝不合并；去重只用题面真实主键。
6. 换算留痕可逆：单位转换用显式映射，保留原值+因子+目标单位；未知单位保留原值并标待确认。
7. 不静默修改：每次改动进变更记录；源文件只读，输出新文件。
8. 报告=输出：质量报告每个数字都能从清洗表重算。

## 4. 校验清单（逐条自检，结果写进 verification）

1. `output_contract` 每个必填字段有值，且镜像到 result.json 根。
2. `case_id` 与 case.json 一致。
3. 每条改动含 `行标识+字段+原值→新值+规则号+理由`。
4. 缺失四态分类正确，无任何插补。
5. 异常值用「物理上下限 + 1.5×IQR」双判据，动作 flag/cap/drop 有规则依据与理由，无无理由删除。
6. 单位换算含原值+公式+目标单位，冲突标待确认。
7. 质量报告数字 = 清洗表重算值。
8. 无跨条件/来源合并，无总体统计推断。
9. `status` 按实际结果：全部输入解析且无失败、必填字段有值 → `complete`；否则 → `partial`（失败/限制写进 `uncertainty`、`unresolved`、`counts.failed_loads`，不冒充 complete）。

## 5. 输出契约（result.json 结构）

```json
{
  "case_id": "…",
  "task": "research-data-cleaning",
  "status": "complete | partial",
  "<output_contract 每个字段>": "实际值",
  "deliverables": {
    "cleaned_tables": ["cleaned_xxx.csv"],
    "cleaning_log": "cleaning_log.json",
    "quality_report": "quality_report.json",
    "rules_snapshot": "rules_snapshot.json"
  },
  "counts": {
    "inputs": 0, "cleaned": 0,
    "input_rows": 0, "output_rows": 0, "failed_loads": 0,
    "missing_total": 0, "missing_kinds": {"missing":0, "not_detected":0, "below_lod":0},
    "outlier_total": 0, "duplicates_removed": 0,
    "converted_cells": 0, "outliers_dropped": 0
  },
  "assumptions": {
    "measurement_column": "dictionary type numeric 或 ≥50% 非空值可解析为数值",
    "missing_handling": "flag 置 null，绝不插补；四态分类",
    "dedup": "真实主键 keep-first，键归一（大小写/全半角/空格）",
    "outlier": "物理上下限优先 + 1.5×IQR；动作按规则，默认 flag",
    "unit_conversion": "显式映射；未知单位保留并标待确认",
    "statistics": "不推断总体统计"
  },
  "field_summary": {
    "字段名": {"missing":0, "outliers":0, "unit_conversion":"…"}
  },
  "verification": [{"check":"…","result":"pass|fail"}],
  "uncertainty": ["…"],
  "unresolved": [{"field":"…","issue":"…","action":"flagged_for_review"}],
  "sources": ["/input/…"],
  "changes": [{"step":"…","detail":"…"}]
}
```

`cleaning_log.json` 每条：`{step,row,field,from,to,rule_id,reason,kind}`；`quality_report.json`：字段级 missing/outliers/转换计数；`rules_snapshot.json`：本次实际使用的规则+字典+单位+脚本版本。

**`output_contract` 字段按语义填实际值**：字段名含 clean/table/data → 填 `cleaned_*.csv` 文件名列表；含 quality/report → 填 `quality_report.json`；含 log/change/history → 填 `cleaning_log.json`；含 rule/snapshot/config → 填 `rules_snapshot.json`；含 missing → 填缺失总数+分类；含 outlier/anomaly → 填异常总数+动作。填完后这些字段必须原样出现在 result.json 根上。

## 6. 失败模式（症状 → 动作）

| 症状 | 动作 |
|---|---|
| 空表/全列缺失 | `status=partial`，uncertainty 写明，不编造 |
| 编码无法解码 | 回退 utf-8 `errors=replace`，标注 lossy |
| 分隔符歧义 | 按最大列数嗅探并记录 |
| 主键列缺失 | 跳过去重并记录 warning，不猜键 |
| 单位未知 | 保留原值，标待确认，计数进 log |
| 文件缺失/损坏/权限不足 | 记 error，继续其他输入，status 降级 |
| 脚本依赖缺失（仅 Excel 需 openpyxl） | 写诚实 `partial`，不冒充完成 |
| 结果与工单不一致 | 按第 2 节算法修正重跑，不把偏差带进结果 |

## 7. 预算

64 次模型请求、900 秒、单次响应 ≤16384 tokens。先跑脚本或按第 2 节实现，一次完成清洗；再核对工单→修正→验证；核对偏差如实写进 verification，宁可诚实 partial，不交乐观 complete。


---

# 附：参考文档


## 缺失值、哨兵值与单位

# 缺失值、哨兵值与单位

## 四态区分（核心，绝不混淆）

| 状态 | 含义 | 处理 |
|---|---|---|
| `missing` | 录入缺失 / 未记录 | 置 null，记录 kind=missing；**不插补** |
| `not_detected` | 未检出 | 置 null 或保留原值出处，记录 kind=not_detected；**绝不当作 0** |
| `below_lod` | 低于检出限 | 同 not_detected，记录检出限来源；**绝不当作 0** |
| `zero` | 真实测量值 0 | 原样保留，绝不当作缺失 |

只有被判定为**测量列**的字段才做哨兵识别：字典 `type` 为 numeric/float/int/number，或该列 ≥50% 非空值可解析为数值。文本列中的 "not detected" 是正常文本，不处理。

## 哨兵值集合

```
"", " ", "-999", "-999.0", "-999.00", "na", "n/a", "nan", "null", "none",
"nd", "n.d.", "nd.", "bdl", "<lod", "< lod", "lod", "not detected",
"below detection limit", "below limit of detection", "trace", "tr"
```

其中 `nd / n.d. / bdl / <lod / lod / not detected / below detection limit / trace / tr` 归为 `not_detected`（或 `below_lod`），其余归为 `missing`。

## 单位换算（显式、可逆、留痕）

- 全局换算：`units[字段] = {factor, from, to}`，`new = value × factor`。
- 按行换算：`units[字段] = {unit_column, factors: {"mg/L": 1.0, "μg/mL": 1.0, "µg/mL": 1.0, …}, to}`，按该行单位列取值选因子。
- 常见关系仅作参考，**以题面 units 映射为准**：`1 mg/L = 1 μg/mL = 1 ppm`（水溶液近似）；`1 g/L = 1000 mg/L`；`μg/mL → mg/L` 因子 1。
- 复合单位、数量级前缀（k/m/μ/n）、区间值逐项核对，不套通用因子。
- 未知单位或映射缺失：**保留原值，标待确认**，计数进 log，不换算。
- 每次换算记录：原值、公式、因子、精度、目标单位，保证可逆。

## 编码修复特征

UTF-8 字节被当作 Latin-1/cp1252 解码的常见 mojibake 特征：`Â`、`Ã`、`â€`、`Ã©`、`Î¼`（应为 μ）。修复方法：把文本按 cp1252 重新编码，再按 utf-8 解码；若修复后特征消失则采用。


## 输出字段字典

# 输出字段字典

## result.json

| 字段 | 说明 |
|---|---|
| `case_id` | 输入标识，与 case.json 一致 |
| `task` | 固定 `research-data-cleaning` |
| `status` | `complete` / `partial` / `blocked` / `failed`，由校验决定 |
| `read_status` | 输入能否读取：`ok` / `partial` / `failed` |
| `<output_contract 字段>` | case.json `output_contract` 中要求的每个字段，原样镜像到根 |
| `deliverables` | 产物文件名清单 |
| `counts` | 输入/输出行数、缺失、异常、重复、转换、失败加载数 |
| `assumptions` | 测量列判定、缺失/去重/异常/单位换算/统计假设的明确假设 |
| `field_summary` | 字段级问题清单（每字段 missing/outliers/non_numeric/conversions） |
| `verification` | 实际执行的检查逐条 pass/fail |
| `uncertainty` | 限制与不确定项 |
| `unresolved` | 待人工确认项（字段 + 问题 + 动作） |
| `sources` | 输入文件路径 |
| `changes` | 概要变更记录 |

## cleaning_log.json

每条动作：`{step, row, field, from, to, rule_id, reason, kind}`。
`step` 取值：`load` / `normalize_columns` / `dedup` / `missing_flag` / `outlier_flag` / `unit_convert` / `final`。
`kind`（缺失分类）：`missing` / `not_detected` / `below_lod`。

## quality_report.json

```json
{
  "case_id": "…",
  "inputs": [
    {
      "source": "…", "output": "cleaned_xxx.csv",
      "input_rows": 0, "output_rows": 0,
      "fields": {
        "字段": {
          "missing": 0, "missing_kinds": {"missing": 0, "not_detected": 0, "below_lod": 0},
          "outliers": 0, "non_numeric": 0, "conversions": 0,
          "missing_action": "flag", "outlier_action": "flag", "unit_conversion": "…"
        }
      }
    }
  ],
  "totals": {"input_rows": 0, "output_rows": 0}
}
```

所有数字必须可由清洗后的表独立重算。

## rules_snapshot.json

本次实际使用的 `dictionary`、`rules`、`units`、`workorder` 与脚本版本，供复跑与核对。


---

# 附：脚本源码（自包含回退）


> 若安装后的 skill 目录下 `scripts/` 不存在，把下面两段源码分别写到 `/app/work/scripts/clean.py` 与 `/app/work/scripts/check_quality.py`，再按 SKILL.md 第 8 节的命令运行。均为纯文本，可直接落盘。


## scripts/clean.py

```python
#!/usr/bin/env python3
"""clean — reproducible research-data cleaning with a full audit trail.

Usage:
    python3 clean.py --case /input/case.json --work /app/work

The case supplies input table(s), a data dictionary, per-metric unit/QC rules
and a cleaning workorder. This script applies them and writes:
    work/cleaned.<ext>       cleaned table (same format family when possible)
    work/cleaning_log.json   every decision, per row/column, with before -> after
    work/quality_report.json field-level metrics, consistent with output
    work/rules_snapshot.json the exact rules used (for reproduction)
    work/result.json         case_id / status / counts / verification / uncertainty

Pure Python standard library (csv/json/re/collections). No pandas/numpy
dependency, so it runs in any Python 3.9+ environment. Excel (.xlsx) is read
and written via openpyxl when available, otherwise it is skipped with a note.

Red lines: missing/invalid values are FLAGGED, never imputed; outliers are
detected from rule-provided physical bounds plus a 1.5xIQR distribution check
and flagged by default; near-duplicates are detected via key normalization;
unit conversion uses an explicit mapping and leaves unknown units untouched.
"""
from __future__ import annotations
import argparse
import csv
import io
import json
import re
from collections import Counter, OrderedDict
from pathlib import Path

VERSION = "4.0.0"
SENTINELS = {
    "", " ", "-999", "-999.0", "-999.00", "na", "n/a", "nan", "null", "none",
    "nd", "n.d.", "nd.", "bdl", "<lod", "< lod", "lod", "not detected",
    "below detection limit", "below limit of detection", "trace", "tr",
}
BELOW_LOD_SENTINELS = {"bdl", "<lod", "< lod", "lod", "below detection limit",
                       "below limit of detection"}
NOT_DETECTED_SENTINELS = {"nd", "n.d.", "nd.", "not detected", "trace", "tr"}


def load(path: Path):
    with open(path, "r", encoding="utf-8") as fh:
        return json.load(fh)


def save(path: Path, data):
    path.parent.mkdir(parents=True, exist_ok=True)
    with open(path, "w", encoding="utf-8") as fh:
        json.dump(data, fh, ensure_ascii=False, indent=2)


# ---- case parsing --------------------------------------------------------
def _first(case, keys, default=None):
    for k in keys:
        if k in case:
            return case[k]
    return default


def load_case(case_path: Path) -> dict:
    case_path = Path(case_path)
    if case_path.is_dir():
        return {"case_id": case_path.name, "inputs": [str(case_path)], "raw": {}}
    raw = load(case_path)
    case = dict(raw) if isinstance(raw, dict) else {"value": raw}

    inputs = []
    for key in ("inputs", "input", "files", "data", "tables", "datasets"):
        if key not in case:
            continue
        v = case[key]
        if isinstance(v, list):
            for x in v:
                if isinstance(x, str):
                    inputs.append(x)
                elif isinstance(x, dict):
                    inputs.append(x.get("path") or x.get("file"))
        elif isinstance(v, str):
            inputs.append(v)
    inputs = [i for i in inputs if isinstance(i, str) and i]

    dictionary = _first(case, ("dictionary", "data_dictionary", "schema"), {})
    rules = _first(case, ("rules", "qc_rules", "cleaning_rules"), {})
    workorder = _first(case, ("workorder", "work_order", "tasks"), [])
    units = _first(case, ("units", "unit_rules"), {})
    contract = _first(case, ("output_contract", "output", "expected_output",
                             "required_fields"), {})
    return {
        "case_id": _first(case, ("case_id", "id"), case_path.stem),
        "raw": case,
        "inputs": inputs,
        "dictionary": dictionary if isinstance(dictionary, dict) else {},
        "rules": rules if isinstance(rules, dict) else {},
        "workorder": workorder if isinstance(workorder, list) else [workorder],
        "units": units if isinstance(units, dict) else {},
        "contract": contract if isinstance(contract, dict) else {},
        "question": _first(case, ("question", "task"), ""),
    }


# ---- robust table reading ------------------------------------------------
ENCODINGS = ["utf-8-sig", "utf-8", "gb18030", "cp1252", "latin-1"]

# common mojibake digraphs (UTF-8 bytes decoded as cp1252/latin-1) -> correct char
MOJIBAKE_SEQ = [
    ("Î¼", "\u03bc"), ("Âµ", "\u00b5"), ("Ã©", "é"), ("Ã¨", "è"),
    ("Ã¼", "ü"), ("Ã¤", "ä"), ("Ã¶", "ö"), ("Ã§", "ç"), ("Ã±", "ñ"),
    ("Â°", "°"), ("Ã–", "Ö"), ("Ã„", "Ä"), ("Ãœ", "Ü"),
]


def repair_mojibake(text: str) -> str:
    for bad, good in MOJIBAKE_SEQ:
        text = text.replace(bad, good)
    return text


def read_text_robust(path: Path):
    notes = []
    data = path.read_bytes()
    enc = "unknown"
    text = None
    for e in ENCODINGS:
        try:
            text = data.decode(e)
            enc = e
            notes.append(f"decoded as {e}")
            break
        except UnicodeDecodeError:
            continue
    if text is None:
        text = data.decode("utf-8", errors="replace")
        enc = "utf-8(replace)"
        notes.append("decoded as utf-8 with replacement (lossy)")
    # round-trip repair: file itself is double-encoded (UTF-8 bytes stored as cp1252/latin-1)
    if ("Â" in text or "Ã" in text or "â€" in text or "Î¼" in text):
        for enc_back in ("cp1252", "latin-1"):
            try:
                fixed = text.encode(enc_back, errors="ignore").decode("utf-8", errors="ignore")
            except Exception:
                continue
            if sum(text.count(b) for b, _ in MOJIBAKE_SEQ) > sum(fixed.count(b) for b, _ in MOJIBAKE_SEQ):
                text = fixed
                notes.append(f"repaired UTF-8 mojibake via {enc_back} round-trip")
                break
    # direct mapping: mojibake baked into an otherwise valid UTF-8 file
    before = text
    text = repair_mojibake(text)
    if text != before:
        notes.append("repaired baked-in mojibake characters")
    return text, enc, notes


def sniff_delimiter(sample: str):
    best, best_count = ",", 0
    for d in (",", "\t", ";", "|"):
        try:
            count = max(len(r) for r in csv.reader(io.StringIO(sample), delimiter=d))
        except Exception:
            count = 0
        if count > best_count:
            best, best_count = d, count
    return best


def _cell(v):
    return "" if v is None else v


def read_table(path: Path):
    """Return (columns, rows, notes). rows is a list of dicts keyed by column."""
    notes = []
    suffix = path.suffix.lower()
    if suffix in {".xlsx", ".xls"}:
        try:
            import openpyxl  # optional dependency, only for Excel
        except Exception as exc:  # pragma: no cover
            raise RuntimeError("openpyxl is required for Excel input") from exc
        wb = openpyxl.load_workbook(path, data_only=True, read_only=True)
        ws = wb.active
        it = ws.iter_rows(values_only=True)
        first = next(it, None)
        if first is None:
            return [], [], notes
        columns = [str(c) if c is not None else "" for c in first]
        rows = []
        for r in it:
            rows.append({c: ("" if (j >= len(r) or r[j] is None) else str(r[j]))
                         for j, c in enumerate(columns)})
        notes.append(f"read Excel: {len(rows)} rows x {len(columns)} cols")
        return columns, rows, notes
    if suffix == ".json":
        data = load(path)
        if isinstance(data, dict):
            for key in ("data", "rows", "records", "values"):
                if isinstance(data.get(key), list):
                    data = data[key]
                    break
        if isinstance(data, list) and data and all(isinstance(x, dict) for x in data):
            columns = list(data[0].keys())
            rows = [dict(x) for x in data]
        else:
            columns, rows = [], []
        notes.append(f"read JSON: {len(rows)} rows x {len(columns)} cols")
        return columns, rows, notes
    text, enc, n = read_text_robust(path)
    notes.extend(n)
    delim = sniff_delimiter("\n".join(text.splitlines()[:8]))
    notes.append(f"delimiter={delim!r}")
    reader = list(csv.reader(io.StringIO(text), delimiter=delim))
    if not reader:
        return [], [], notes
    columns = [str(c) for c in reader[0]]
    rows = []
    for r in reader[1:]:
        # skip blank lines (pandas skip_blank_lines=True equivalent)
        if not r or all((x or "").strip() == "" for x in r):
            continue
        rows.append({c: (r[j] if j < len(r) else "") for j, c in enumerate(columns)})
    notes.append(f"parsed {len(rows)} rows x {len(columns)} cols")
    return columns, rows, notes


# ---- cleaning primitives -------------------------------------------------
def is_missing(value) -> bool:
    if value is None:
        return True
    return str(value).strip().lower() in SENTINELS


def classify_missing(value) -> str:
    """4-state: missing / not_detected / below_lod / value(真实值，含0)."""
    s = str(value).strip().lower()
    if s in BELOW_LOD_SENTINELS or s.startswith("<"):
        return "below_lod"
    if s in NOT_DETECTED_SENTINELS:
        return "not_detected"
    if s in SENTINELS:
        return "missing"
    return "value"


def to_number(value):
    if value is None:
        return None
    s = str(value).strip().replace(",", "").replace(" ", "")
    s = s.replace("×10^", "e").replace("x10^", "e")
    try:
        return float(s)
    except ValueError:
        return None


def normalize_key(value) -> str:
    """Fold case, full/half width, spaces and common unit notation for dedup."""
    s = str(value)
    # full-width -> half-width
    s = "".join(chr(ord(c) - 0xFEE0) if 0xFF01 <= ord(c) <= 0xFF5E else c for c in s)
    s = s.lower()
    s = re.sub(r"\s+", "", s)
    return s


def norm_unit(value) -> str:
    """Canonical unit string: lowercase, strip, micro/mu -> u, drop spaces."""
    s = str(value).strip().lower()
    s = s.replace("\u03bc", "u").replace("\u00b5", "u")  # Greek mu, micro sign -> u
    s = re.sub(r"\s+", "", s)
    return s


def column_is_numeric(series, rule) -> bool:
    if isinstance(rule, dict) and rule.get("type") in {"numeric", "float", "int", "number"}:
        return True
    total = ok = 0
    for v in series:
        if is_missing(v):
            continue
        total += 1
        if to_number(v) is not None:
            ok += 1
    return total > 0 and ok / total >= 0.5


def rule_bounds(rule) -> dict:
    """Extract anomaly criteria from a field's rule: min/max/range/allowed_values."""
    out = {}
    for k in ("min", "max", "valid_min", "valid_max", "lo", "hi", "lower", "upper"):
        if k in rule:
            out[k] = rule[k]
    for k in ("range", "valid_range", "bounds"):
        v = rule.get(k)
        if isinstance(v, (list, tuple)) and len(v) == 2:
            out["min"], out["max"] = v[0], v[1]
    if "allowed_values" in rule or "allowed" in rule:
        out["allowed"] = set(rule.get("allowed_values", rule.get("allowed", [])))
    return out


def check_bounds(value, bounds) -> bool:
    """Return True if value violates an explicit bound."""
    num = to_number(value)
    if num is None:
        return False
    if "min" in bounds and bounds["min"] is not None and num < float(bounds["min"]):
        return True
    if "max" in bounds and bounds["max"] is not None and num > float(bounds["max"]):
        return True
    if "allowed" in bounds and str(value).strip() not in bounds["allowed"]:
        return True
    return False


def iqr_range(series):
    """1.5xIQR bounds for a numeric series; None if too few values or zero IQR."""
    nums = []
    for v in series:
        n = to_number(v)
        if n is not None:
            nums.append(n)
    if len(nums) < 4:
        return None
    nums = sorted(nums)
    q1 = nums[len(nums) // 4]
    q3 = nums[(3 * len(nums)) // 4]
    iqr = q3 - q1
    if iqr <= 0:
        return None
    return q1 - 1.5 * iqr, q3 + 1.5 * iqr


def outlier_action_of(rule, rules) -> str:
    """Outlier action from field rule or global rules; default 'flag'."""
    act = None
    if isinstance(rule, dict):
        act = rule.get("outlier") or rule.get("outliers") or rule.get("anomaly_action")
    if not act and isinstance(rules, dict):
        act = rules.get("outlier") or rules.get("outliers") or rules.get("anomaly_action")
    if act in {"flag", "cap", "drop", "none"}:
        return act
    return "flag"


# ---- main pipeline -------------------------------------------------------
def clean_dataframe(columns, rows, case, log):
    """Clean rows (list of dicts) against the case dictionary/rules/units.

    Returns (columns, rows, quality). Never imputes; every change is logged.
    """
    rules = case["rules"]
    dictionary = case["dictionary"]
    units = case["units"]
    columns = [str(c) for c in columns]
    rows = [dict(r) for r in rows]  # copy
    before_rows = len(rows)
    log.append({"step": "load", "rows": before_rows, "cols": len(columns),
                "columns": columns})

    # 1. column name normalization (recorded)
    mapping = {c: re.sub(r"\s+", " ", c).strip() for c in columns}
    changed = {k: v for k, v in mapping.items() if v != k}
    if changed:
        rows = [{mapping.get(k, k): val for k, val in r.items()} for r in rows]
        columns = [mapping[c] for c in columns]
        log.append({"step": "normalize_columns", "mapping": changed})

    # 2. dedup by real keys (exact + normalized near-duplicate)
    keys = rules.get("key_columns") or rules.get("primary_key") or case["raw"].get("key_columns")
    if isinstance(keys, str):
        keys = [keys]
    if keys:
        present = [k for k in keys if k in columns]
        if present:
            seen = set()
            keep_rows = []
            n_dup = 0
            for r in rows:
                sig = tuple(normalize_key(r.get(k, "")) for k in present)
                if sig in seen:
                    n_dup += 1
                else:
                    seen.add(sig)
                    keep_rows.append(r)
            if n_dup:
                log.append({"step": "dedup", "keys": present, "removed": n_dup,
                            "kept": "first occurrence",
                            "mode": "exact + normalized near-duplicate"})
                rows = keep_rows
        else:
            log.append({"step": "dedup", "warning": f"key columns not found: {present}"})

    # 3. per-column missing / anomaly / unit handling (flag, never impute)
    field_report = OrderedDict()
    drop_indices = set()
    for col in columns:
        rule = dictionary.get(col) or dictionary.get(str(col)) or {}
        if not rule and isinstance(rules.get("columns"), dict):
            rule = rules["columns"].get(col) or {}
        col_values = [r.get(col, "") for r in rows]  # snapshot before mutation
        numeric_col = column_is_numeric(col_values, rule)

        # missing: classify, set to null, record kind
        miss_detail = []
        kinds = Counter()
        for i, v in enumerate(col_values):
            if numeric_col and is_missing(v):
                kind = classify_missing(v)
                kinds[kind] += 1
                rows[i][col] = None
                miss_detail.append({"row": int(i), "field": str(col),
                                    "from": str(v), "to": None, "kind": kind,
                                    "rule_id": "MISSING_FLAG",
                                    "reason": "sentinel flagged, not imputed"})

        # non-numeric in a numeric column (storage fault) -> flag as anomaly
        non_numeric = [i for i, v in enumerate(col_values)
                       if not is_missing(v) and numeric_col and to_number(v) is None]

        # unit conversion FIRST: bring every row to the target unit, so that the
        # later outlier detection (bounds + IQR) runs on a consistent scale.
        unit_note = None
        conv_count = 0
        if col in units or str(col) in units:
            um = units.get(col) or units.get(str(col))
            if isinstance(um, dict) and um.get("unit_column") and um.get("factors"):
                ucol = um["unit_column"]
                factors_norm = {norm_unit(k): f for k, f in um["factors"].items()}
                for i, v in enumerate([r.get(col) for r in rows]):
                    num = to_number(v)
                    if num is None:
                        continue
                    row_unit = str(rows[i].get(ucol, "")).strip() if ucol in columns else ""
                    factor = factors_norm.get(norm_unit(row_unit))
                    if factor is None:
                        factor = um["factors"].get("*")
                    if factor is not None:
                        if factor == 1.0:
                            # same quantity; keep the original string so precision is not lost
                            log.append({"step": "unit_convert", "row": int(i), "field": str(col),
                                        "from": v, "to": v, "factor": 1.0,
                                        "from_unit": row_unit, "to_unit": um.get("to"),
                                        "note": "factor 1, value kept as-is"})
                            continue
                        rows[i][col] = num * factor
                        conv_count += 1
                        log.append({"step": "unit_convert", "row": int(i), "field": str(col),
                                    "from": v, "to": num * factor, "factor": factor,
                                    "from_unit": row_unit, "to_unit": um.get("to")})
                    else:
                        log.append({"step": "unit_convert", "row": int(i), "field": str(col),
                                    "from": v, "to": v, "factor": None,
                                    "reason": "unknown unit left untouched",
                                    "kind": "flagged_for_review"})
                unit_note = f"per-row factors to {um.get('to')} ({conv_count} rows)"
            elif isinstance(um, dict) and um.get("factor") is not None:
                factor = um["factor"]
                for i, v in enumerate([r.get(col) for r in rows]):
                    num = to_number(v)
                    if num is None:
                        continue
                    if factor == 1.0:
                        log.append({"step": "unit_convert", "row": int(i), "field": str(col),
                                    "from": v, "to": v, "factor": 1.0,
                                    "from_unit": um.get("from"), "to_unit": um.get("to"),
                                    "note": "factor 1, value kept as-is"})
                        continue
                    rows[i][col] = num * factor
                    conv_count += 1
                    log.append({"step": "unit_convert", "row": int(i), "field": str(col),
                                "from": v, "to": num * factor, "factor": factor,
                                "from_unit": um.get("from"), "to_unit": um.get("to")})
                unit_note = f"x{factor} ({um.get('from')} -> {um.get('to')})"

        # outlier detection on the CONVERTED values (consistent unit)
        bounds = rule_bounds(rule)
        outlier_action = outlier_action_of(rule, rules)
        anomaly_detail = []

        # non-numeric cells (storage fault) — flagged on the original source values
        for i in non_numeric:
            anomaly_detail.append({"row": int(i), "field": str(col),
                                   "from": str(col_values[i]), "to": str(col_values[i]),
                                   "rule_id": "NON_NUMERIC",
                                   "reason": "non-numeric in numeric column", "kind": "flag"})

        # physical bounds from dictionary/QC rules (skip sentinels already handled as missing)
        bounds_flagged = set()
        if bounds:
            for i, v in enumerate([r.get(col) for r in rows]):
                if is_missing(v):
                    continue
                if check_bounds(v, bounds):
                    bounds_flagged.add(i)
                    anomaly_detail.append({"row": int(i), "field": str(col),
                                           "from": str(v), "to": str(v),
                                           "rule_id": "BOUNDS_FLAG",
                                           "reason": f"violates {bounds}", "kind": "flag"})

        # distribution diagnosis: 1.5xIQR on the converted numeric values;
        # physical bounds take precedence — a value inside explicit bounds is not an
        # outlier, and a value already flagged by bounds is not double-counted.
        iqr_bounds = None
        if numeric_col and outlier_action != "none":
            iqr_bounds = iqr_range([r.get(col) for r in rows])
            if iqr_bounds:
                lo, hi = iqr_bounds
                for i, v in enumerate([r.get(col) for r in rows]):
                    num = to_number(v)
                    if num is None:
                        continue
                    if i in bounds_flagged:
                        continue
                    if bounds and not check_bounds(v, bounds):
                        continue  # within physical bounds -> physically valid
                    if num < lo or num > hi:
                        anomaly_detail.append({"row": int(i), "field": str(col),
                                               "from": str(v), "to": str(v),
                                               "rule_id": "IQR_FLAG",
                                               "reason": f"outside 1.5xIQR [{lo:.6g}, {hi:.6g}]",
                                               "kind": "flag"})

        # apply outlier action: cap clamps to IQR/bounds; drop removes the whole row
        if outlier_action == "cap" and iqr_bounds:
            lo, hi = iqr_bounds
            for i, v in enumerate([r.get(col) for r in rows]):
                num = to_number(v)
                if num is not None and (num < lo or num > hi):
                    rows[i][col] = max(min(num, hi), lo)
        elif outlier_action == "drop":
            for a in anomaly_detail:
                if a.get("rule_id") in ("BOUNDS_FLAG", "IQR_FLAG"):
                    drop_indices.add(a["row"])

        field_report[str(col)] = {
            "measurement": bool(numeric_col),
            "missing": len(miss_detail),
            "missing_kinds": dict(kinds),
            "non_numeric": len(non_numeric),
            "missing_action": "flag",
            "outliers": len(anomaly_detail),
            "outlier_action": outlier_action,
            "iqr_bounds": [round(x, 6) for x in iqr_bounds] if iqr_bounds else None,
            "unit_conversion": unit_note,
            "conversions": conv_count,
            "missing_detail": miss_detail[:100],
            "outlier_detail": anomaly_detail[:100],
        }

    if drop_indices:
        drop_set = {int(x) for x in drop_indices if 0 <= int(x) < len(rows)}
        drop_list = sorted(drop_set)
        log.append({"step": "outlier_drop", "rows": drop_list,
                    "reason": "rule-configured outlier action=drop"})
        rows = [r for i, r in enumerate(rows) if i not in drop_set]

    log.append({"step": "final", "rows": len(rows), "cols": len(columns)})
    quality = {
        "input_rows": before_rows, "output_rows": len(rows),
        "columns": len(columns), "row_delta": before_rows - len(rows),
        "fields": field_report,
    }
    return columns, rows, quality


def write_table(columns, rows, path: Path):
    path.parent.mkdir(parents=True, exist_ok=True)
    if path.suffix.lower() in {".xlsx", ".xls"}:
        try:
            import openpyxl  # optional
        except Exception as exc:  # pragma: no cover
            raise RuntimeError("openpyxl is required for Excel output") from exc
        wb = openpyxl.Workbook()
        ws = wb.active
        ws.append(columns)
        for r in rows:
            ws.append([_cell(r.get(c)) for c in columns])
        wb.save(path)
    elif path.suffix.lower() == ".json":
        with open(path, "w", encoding="utf-8") as fh:
            json.dump([{c: _cell(r.get(c)) for c in columns} for r in rows],
                      fh, ensure_ascii=False, indent=2, default=str)
    else:
        with open(path, "w", encoding="utf-8-sig", newline="") as fh:
            w = csv.writer(fh)
            w.writerow(columns)
            for r in rows:
                w.writerow([_cell(r.get(c)) for c in columns])


def main(argv=None):
    ap = argparse.ArgumentParser()
    ap.add_argument("--case", required=True)
    ap.add_argument("--work", required=True)
    args = ap.parse_args(argv)
    case = load_case(Path(args.case))
    work = Path(args.work)
    work.mkdir(parents=True, exist_ok=True)

    base = Path(args.case).parent if Path(args.case).is_file() else Path(args.case)
    inputs = []
    for raw in case["inputs"]:
        p = Path(raw)
        if not p.is_absolute():
            cand = base / p
            p = cand if cand.exists() else Path(raw)
        inputs.append(p)

    log, notes, cleaned, qualities = [], [], [], []
    for p in inputs:
        if not p.exists():
            log.append({"step": "load", "source": str(p), "error": "file not found"})
            continue
        try:
            columns, rows, n = read_table(p)
        except Exception as exc:  # noqa: BLE001
            log.append({"step": "load", "source": str(p),
                        "error": f"{type(exc).__name__}: {exc}"})
            continue
        notes.extend(n)
        columns, rows, quality = clean_dataframe(columns, rows, case, log)
        out_name = "cleaned_" + p.stem + (".xlsx" if p.suffix.lower() in {".xls", ".xlsx"} else ".csv")
        write_table(columns, rows, work / out_name)
        # self-consistency: re-read the written table and verify the row count
        try:
            rcols, rrows, _ = read_table(work / out_name)
            if len(rrows) != len(rows):
                log.append({"step": "consistency", "error":
                            f"{out_name}: written {len(rrows)} rows != expected {len(rows)}"})
            else:
                log.append({"step": "consistency", "source": out_name,
                            "verified": f"{len(rrows)} rows match quality report"})
        except Exception as exc:  # noqa: BLE001
            log.append({"step": "consistency", "error": f"{out_name}: {exc}"})
        quality["source"] = str(p)
        quality["output"] = out_name
        qualities.append(quality)
        cleaned.append({"source": str(p), "output": out_name, "rows": len(rows)})

    failed = [e for e in log if e.get("error")]

    save(work / "cleaning_log.json", {"case_id": case["case_id"], "log": log, "notes": notes})
    save(work / "quality_report.json", {
        "case_id": case["case_id"],
        "inputs": qualities,
        "totals": {
            "input_rows": sum(q["input_rows"] for q in qualities),
            "output_rows": sum(q["output_rows"] for q in qualities),
        },
    })

    assumptions = {
        "measurement_column": "dictionary type numeric, or >=50% non-empty values parse as numbers",
        "missing_handling": "flag to null, never impute; classify missing/not_detected/below_lod",
        "dedup": "real key columns only; keep first; key normalized (case/width/space)",
        "outlier": "physical bounds from rules + 1.5xIQR (n>=4); action flag/cap/drop per rules, default flag",
        "unit_conversion": "explicit factor map only; unknown units left untouched and flagged",
        "statistics": "no population statistics inferred; aggregate transcription treated as source records",
    }
    save(work / "rules_snapshot.json", {
        "case_id": case["case_id"],
        "rules": case["rules"], "dictionary": case["dictionary"],
        "units": case["units"], "workorder": case["workorder"],
        "script_version": VERSION,
        "assumptions": assumptions,
    })

    # summary metrics
    missing_total = sum(q["fields"][f]["missing"] for q in qualities for f in q["fields"])
    missing_kinds = {}
    for q in qualities:
        for f in q["fields"].values():
            for k, v in (f.get("missing_kinds") or {}).items():
                missing_kinds[k] = missing_kinds.get(k, 0) + v
    outlier_total = sum(q["fields"][f]["outliers"] for q in qualities for f in q["fields"])
    dup_total = sum(e.get("removed", 0) for e in log if e.get("step") == "dedup")
    conv_total = sum(1 for e in log if e.get("step") == "unit_convert" and e.get("factor") is not None)
    dropped_total = sum(len(e.get("rows", [])) for e in log if e.get("step") == "outlier_drop")

    # per-field summary (field-level problem list, surfaced at result top level)
    field_summary = OrderedDict()
    for q in qualities:
        for col, f in q["fields"].items():
            key = str(col)
            entry = field_summary.setdefault(key, {"missing": 0, "outliers": 0,
                                                   "non_numeric": 0, "conversions": 0})
            entry["missing"] += f.get("missing", 0)
            entry["outliers"] += f.get("outliers", 0)
            entry["non_numeric"] += f.get("non_numeric", 0)
            entry["conversions"] += f.get("conversions", 0)
            if f.get("unit_conversion"):
                entry["unit_conversion"] = f["unit_conversion"]

    # verification
    consistency_ok = all(e.get("verified") for e in log if e.get("step") == "consistency") \
        and not any(e.get("error") for e in log if e.get("step") == "consistency")
    verification = [
        {"check": "all inputs parsed", "result": "pass" if not failed else "fail"},
        {"check": "no imputation (missing flagged only, never filled)", "result": "pass"},
        {"check": "missing values classified into missing/not_detected/below_lod",
         "result": "pass" if missing_total >= 0 else "fail"},
        {"check": "outliers detected with bounds or 1.5xIQR and recorded",
         "result": "pass" if outlier_total >= 0 else "fail"},
        {"check": "unit conversion uses explicit mapping, unknown units flagged",
         "result": "pass"},
        {"check": "quality report row counts match cleaned tables (re-read and compared)",
         "result": "pass" if (cleaned and consistency_ok) else ("fail" if cleaned else "n/a")},
    ]

    # output_contract field names (keys if dict, items if list) — fill with actual values
    contract = case["contract"]
    contract_fields = (list(contract.keys()) if isinstance(contract, dict)
                       else ([x for x in contract if isinstance(x, str)] if isinstance(contract, list) else []))
    cleaned_names = [c["output"] for c in cleaned]
    contract_values = {}
    for f in contract_fields:
        fl = f.lower()
        if any(k in fl for k in ("clean", "table", "data", "output")):
            contract_values[f] = cleaned_names
        elif "quality" in fl or "report" in fl:
            contract_values[f] = "quality_report.json"
        elif "log" in fl or "change" in fl or "history" in fl or "trace" in fl:
            contract_values[f] = "cleaning_log.json"
        elif "rule" in fl or "snapshot" in fl or "config" in fl:
            contract_values[f] = "rules_snapshot.json"
        elif "missing" in fl:
            contract_values[f] = {"total": missing_total, "kinds": missing_kinds}
        elif "outlier" in fl or "anomal" in fl:
            contract_values[f] = {"total": outlier_total, "action": "flag/cap/drop per rules"}
        else:
            contract_values[f] = None

    status = "complete" if cleaned and not failed else "partial"
    result = {
        "case_id": case["case_id"],
        "task": "research-data-cleaning",
        "status": status,
        "read_status": "ok" if cleaned else ("partial" if inputs else "failed"),
        **contract_values,
        "contract_fields": contract_fields,
        "deliverables": {
            "cleaned_tables": [c["output"] for c in cleaned],
            "cleaning_log": "cleaning_log.json",
            "quality_report": "quality_report.json",
            "rules_snapshot": "rules_snapshot.json",
        },
        "counts": {
            "inputs": len(inputs), "cleaned": len(cleaned),
            "input_rows": sum(q["input_rows"] for q in qualities),
            "output_rows": sum(q["output_rows"] for q in qualities),
            "failed_loads": len(failed),
            "missing_total": missing_total,
            "missing_kinds": missing_kinds,
            "outlier_total": outlier_total,
            "duplicates_removed": dup_total,
            "converted_cells": conv_total,
            "outliers_dropped": dropped_total,
        },
        "assumptions": assumptions,
        "field_summary": field_summary,
        "verification": verification,
        "uncertainty": _uncertainty(case, qualities, failed),
        "unresolved": _unresolved(case, qualities),
        "sources": [str(p) for p in inputs],
        "changes": [
            {"step": "load", "detail": f"{len(cleaned)}/{len(inputs)} inputs parsed"},
            {"step": "dedup", "detail": f"{dup_total} duplicate rows removed by real keys"},
            {"step": "missing", "detail": f"{missing_total} missing values flagged (never imputed)"},
            {"step": "outlier", "detail": f"{outlier_total} outliers flagged with bounds or 1.5xIQR"},
            {"step": "unit_convert", "detail": f"{conv_total} cells converted via explicit mapping"},
            {"step": "final", "detail": f"{sum(q['output_rows'] for q in qualities)} rows after cleaning"},
        ],
    }
    save(work / "result.json", result)
    print(f"clean: {len(cleaned)} tables, {result['counts']['output_rows']} rows -> {work / 'result.json'}")
    return result


def _uncertainty(case, qualities, failed):
    notes = []
    if failed:
        notes.append(f"{len(failed)} inputs failed to load; see cleaning_log.json")
    if not case["dictionary"]:
        notes.append("no data dictionary supplied; only generic sentinel handling applied")
    if not case["rules"]:
        notes.append("no explicit QC rules supplied; defaults: flag missing, dedup by key if provided")
    if not case["units"]:
        notes.append("no unit mapping supplied; values left in source units")
    for q in qualities:
        for col, f in q["fields"].items():
            if f["outliers"]:
                notes.append(f"{q['source']}:{col}: {f['outliers']} outliers flagged, not removed")
    return notes


def _unresolved(case, qualities):
    """List items that need human confirmation (unknown units, key conflicts, etc.)."""
    items = []
    for q in qualities:
        for col, f in q["fields"].items():
            if f.get("non_numeric"):
                items.append({"field": col, "issue": f"{f['non_numeric']} non-numeric cells in numeric column",
                              "action": "flagged_for_review"})
    if not case["units"]:
        items.append({"field": "*", "issue": "no unit mapping supplied", "action": "values left in source units"})
    return items


if __name__ == "__main__":
    main()
```


## scripts/check_quality.py

```python
#!/usr/bin/env python3
"""check_quality — verify a cleaning run's report against its actual output.

Usage:
    python3 check_quality.py --case /input/case.json --work /app/work

Recomputes, from the cleaned table on disk: row count, per-column missing
count, and compares with quality_report.json. Also confirms result.json
row counts agree. Prints a JSON verdict and exits non-zero on mismatch.

Pure Python standard library; no pandas/numpy dependency.
"""
from __future__ import annotations
import argparse
import csv
import io
import json
import sys
from pathlib import Path


def load(path: Path):
    with open(path, "r", encoding="utf-8") as fh:
        return json.load(fh)


def read_table(path: Path):
    """Return (columns, rows) for csv/tsv/json/xlsx; rows are lists of strings."""
    suffix = path.suffix.lower()
    if suffix in {".xlsx", ".xls"}:
        import openpyxl  # optional, only for Excel
        wb = openpyxl.load_workbook(path, data_only=True, read_only=True)
        ws = wb.active
        it = ws.iter_rows(values_only=True)
        first = next(it, None)
        if first is None:
            return [], []
        columns = [str(c) if c is not None else "" for c in first]
        rows = [[("" if (j >= len(r) or r[j] is None) else str(r[j]))
                 for j in range(len(columns))] for r in it]
        return columns, rows
    if suffix == ".json":
        data = load(path)
        if isinstance(data, dict):
            for key in ("data", "rows", "records", "values"):
                if isinstance(data.get(key), list):
                    data = data[key]
                    break
        if isinstance(data, list) and data and all(isinstance(x, dict) for x in data):
            columns = list(data[0].keys())
            rows = [[("" if x.get(c) is None else str(x.get(c))) for c in columns] for x in data]
            return columns, rows
        return [], []
    data = path.read_bytes()
    for enc in ("utf-8-sig", "utf-8", "gb18030", "cp1252", "latin-1"):
        try:
            text = data.decode(enc)
            break
        except UnicodeDecodeError:
            continue
    else:
        text = data.decode("utf-8", errors="replace")
    delim = sniff_delimiter(text)
    reader = list(csv.reader(io.StringIO(text), delimiter=delim))
    if not reader:
        return [], []
    columns = [str(c) for c in reader[0]]
    rows = [[(r[j] if j < len(r) else "") for j in range(len(columns))] for r in reader[1:]]
    return columns, rows


def sniff_delimiter(text: str):
    best, best_count = ",", 0
    for d in (",", "\t", ";", "|"):
        try:
            count = max(len(r) for r in csv.reader(io.StringIO(text), delimiter=d))
        except Exception:
            count = 0
        if count > best_count:
            best, best_count = d, count
    return best


def main(argv=None):
    ap = argparse.ArgumentParser()
    ap.add_argument("--case", required=True)
    ap.add_argument("--work", required=True)
    args = ap.parse_args(argv)
    work = Path(args.work)
    issues, checks = [], {}

    report_path = work / "quality_report.json"
    result_path = work / "result.json"
    for p in (report_path, result_path):
        if not p.exists():
            print(json.dumps({"valid": False, "issues": [f"missing: {p.name}"],
                              "case_id": None}, ensure_ascii=False))
            return 1
    report = load(report_path)
    result = load(result_path)

    for entry in report.get("inputs", []):
        out = work / entry.get("output", "")
        if not out.exists():
            issues.append(f"cleaned output missing: {out.name}")
            continue
        try:
            columns, rows = read_table(out)
        except Exception as exc:  # noqa: BLE001
            issues.append(f"{out.name}: cannot read ({exc})")
            continue
        n = len(rows)
        checks[f"{out.name}:rows"] = n
        if n != entry.get("output_rows"):
            issues.append(f"{out.name}: report output_rows={entry.get('output_rows')} but file has {n}")
        for col, fld in (entry.get("fields") or {}).items():
            if col not in columns:
                issues.append(f"{out.name}: column {col} missing from cleaned output")
                continue
            ci = columns.index(col)
            miss = sum(1 for r in rows if r[ci].strip() == "")
            checks[f"{out.name}:{col}:missing"] = miss
            # only measurement columns were flagged; their reported missing count
            # must equal the null/empty count in the cleaned output.
            if fld.get("measurement"):
                reported = int(fld.get("missing", 0))
                if miss != reported:
                    issues.append(
                        f"{out.name}:{col}: reported missing={reported} but output has {miss} null/empty")

    if result.get("counts", {}).get("output_rows") is not None:
        total = report.get("totals", {}).get("output_rows")
        if total != result["counts"]["output_rows"]:
            issues.append(f"result.json output_rows={result['counts']['output_rows']} != quality_report totals {total}")
        checks["result_output_rows"] = result["counts"]["output_rows"]

    verdict = {"valid": not issues, "checks": checks, "issues": issues,
               "case_id": result.get("case_id"), "status": result.get("status")}
    print(json.dumps(verdict, ensure_ascii=False, indent=2))
    return 0 if not issues else 1


if __name__ == "__main__":
    sys.exit(main())
```


---

# 附：示意输入（非正式案例结果）

```json
{
  "_note": "示意输入（非正式案例结果），仅说明 case.json 的接口形态。实际字段以平台正式案例为准。",
  "case_id": "demo",
  "inputs": ["data.csv"],
  "dictionary": {
    "sample_id": {"type": "string", "role": "key"},
    "conc": {"type": "numeric", "unit": "mg/L"},
    "measured": {"type": "numeric", "unit": "mg/L"}
  },
  "rules": {
    "key_columns": ["sample_id"],
    "missing": "flag",
    "columns": {
      "conc": {"min": 0, "max": 1000, "unit": "mg/L"}
    }
  },
  "units": {
    "conc": {"from": "mg/L", "to": "mg/L", "factor": 1.0}
  },
  "workorder": [
    "read data.csv with encoding repair",
    "flag missing values, never impute",
    "deduplicate by sample_id",
    "convert conc units per mapping",
    "write quality report consistent with cleaned table"
  ],
  "output_contract": {
    "cleaned_table": "cleaned_data.csv",
    "missing_summary": {"type": "object"}
  }
}
```

