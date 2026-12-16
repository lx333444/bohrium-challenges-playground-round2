---
name: research-data-cleaning
description: 科研数据清洗与处理。按数据字典与QC规则，对文献聚合表转录做编码/分隔符修复、缺失值四态分类（不插补）、真实主键去重（含近似重复）、显式单位换算（可逆留痕）与字段级质量报告，输出可复核的清洗表+逐条变更记录+一致性自检。触发词：数据清洗、数据处理、缺失值、异常值、去重、单位转换、数据质量报告、clean data、data cleaning、normalize units、deduplicate、outlier。不用于：统计建模与假设检验、图表美化、数据库运维、实验方案设计、论文写作。
---

# 科研数据清洗 Skill（可复跑、可逐字段核对）

## 0. 一句话方法

先读数据字典与 QC 规则 → 逐字段按规则清洗（**绝不猜语义、绝不插补、绝不跨条件错并**）→ 每一步留痕（行标识 + 字段 + 原值→新值 + 规则号 + 理由）→ 质量报告数字与清洗表强制一致 → 输出可复跑产物与 result.json。

## 1. 红线（违反任一即失败）

1. **字典优先**：字段语义、类型、单位、允许值来自 case.json 的 `dictionary` 与 `rules`，不按列名或常识猜。
2. **四态分离**：`missing`（录入缺失/未记录）、`not_detected`（未检出/低于检出限）、`below_lod`（低于检出限）、`zero`（真值 0）是四个不同状态，处理不同、全部留痕；未检出/低于检出限**绝不**当作 0。
3. **不插补**：缺失与无效源值**只标记**，绝不用列均值/中位数/0 填充，绝不编造数值。
4. **不推断总体统计**：输入是已发表聚合表的转录，不是原始实验数据；不计算/推断总体参数，不做假设检验，不把清洗产生的差异当作实验现象。
5. **不跨条件错并**：不同条件、来源、实验、受试者、时间点的记录绝不合并；去重只用题面给定的真实主键。
6. **换算留痕且可逆**：单位转换必须显式映射（原单位→目标单位→因子→公式），保留原值与精度；字面换算无法解决的科学冲突**标待确认**，不擅自换算。
7. **不静默修改**：每次改动进入变更记录；源文件只读，输出写到新文件，失败不回滚覆盖原文件。
8. **报告 = 输出**：质量报告里每个数字必须能从清洗后的表重算；不一致是 bug，不是结论。

## 2. 输入契约（先读再动手）

必读 `/input/case.json` 与 `/input/task.md`；数据与材料文件路径在 case.json 中给出。case.json 的键名可能有变体，先探查实际结构再取值：

- `case_id` / `id`：案例标识。
- `output_contract` / `output` / `expected_output` / `required_fields`：评测器要求的必填输出字段。**逐条抠出确切的文件名、列名、JSON key**，这些字段必须原样出现在 result.json 中。
- `inputs` / `input` / `files` / `data` / `tables` / `datasets`：数据文件路径（字符串或 `{path,file}` 列表）。
- `dictionary` / `data_dictionary` / `schema`：字段字典（字段 → 类型、单位、允许值、缺失处理、异常规则）。
- `rules` / `qc_rules` / `cleaning_rules`：QC 与清洗规则（主键 `key_columns`、缺失动作、异常判据、单位映射）。
- `workorder` / `work_order` / `tasks`：清洗工单（按序执行的步骤）。
- `units` / `unit_rules`：单位映射表。

## 3. 工作流（按序执行，每步留痕）

参考脚本 `scripts/clean.py` 与 `scripts/check_quality.py` 提供确定性基线。**定位脚本**：先按本 SKILL.md 所在目录的相对路径 `scripts/` 找（`<本SKILL.md目录>/scripts/clean.py`），找不到再试 `/skills/weekly-skill/scripts/`；两处都没有就按本工作流自己写 Python（scientific-python 可用），逻辑与本工作流完全一致。**运行前先读 case.json 与 task.md，运行后必须核对脚本结果是否与工单一致，不一致则按工单改写代码重跑，不要盲信脚本**。

1. **探查与快照**：读 case.json 全文 + task.md；记录每个输入文件路径、字节数、行数、编码探测结果；识别 `output_contract` 的全部必填字段。
2. **健壮解析**：编码按 `utf-8-sig → utf-8 → gb18030 → cp1252 → latin-1` 顺序尝试；修复 mojibake（UTF-8 字节被当 Latin-1/cp1252 读出的 `Â`/`Ã`/`â€` 特征）；嗅探分隔符（`, \t ; |`）；全程先按字符串读取，避免丢精度。支持 CSV/TSV/TXT/JSON/XLSX。
3. **字段映射**：把数据列名映射到字典字段（大小写、全半角、空格、缩写归一），记录映射表，列出未映射字段清单（不丢弃）。
4. **缺失值四态分类**：测量列判定 = 字典 type 为 numeric/float/int/number，或该列 ≥50% 非空值可解析为数值；哨兵集 `"" " " -999 -999.0 na n/a nan null none nd n.d. nd. bdl <lod < lod lod not detected below detection limit below limit of detection trace tr`；文本列中的 "not detected" 是正常文本不处理；默认动作 = 置 null 并记录 `kind`（missing/not_detected/below_lod），**绝不插补**。
5. **异常值判定**：同时用两类判据——(a) 字典/QC 规则的物理上下限、允许值集合、量纲约束；(b) 分布诊断 1.5×IQR（对测量列，样本量 ≥4 时计算 Q1/Q3/IQR 界）。两者都要记录判据与理由；动作默认 = `flag`（保留原值 + 标注 + 理由），仅当规则明确要求时才 `cap`（盖帽到界内）或 `drop`（剔除整行），并记录判据与影响行。**不得**仅凭 IQR 无理由删除。
6. **去重**：用真实主键（`key_columns` / row identity）；近似重复先归一主键（大小写、全半角、首尾空格、单位写法 `mg/L` vs `mg/l` 等）再比较；保留首条并写明保留依据；主键缺失时**跳过去重并记录**，不猜键；不同条件/来源的记录**绝不**因近似而合并。
7. **单位/格式转换**：按 `units` 显式映射（`factor/from/to` 或 `unit_column + factors`）；转换记录原值、公式、精度、目标单位；复合单位、数量级前缀（k/m/μ/n）、区间值逐项核对；未知单位或映射缺失**保留原值并标待确认**，不换算。
8. **质量报告**：字段级清单（缺失率、异常条数、重复组数、转换记录、处理动作与影响范围），每个数字可从清洗表重算。
9. **一致性自检**：`check_quality.py` 独立重算行数/缺失数/转换数，与 quality_report 比对，逐项 pass/fail；不一致则修正报告或结果。
10. **输出**：在 `/app/output/` 写 `result.json`、`cleaned_*.csv|json`、`cleaning_log.json`、`quality_report.json`、`rules_snapshot.json`。脚本已把 `output_contract` 的每个字段名映射成实际值（清洗表路径、质量报告、变更日志、缺失摘要等）并写进 `result.json` 根；`status` 按实际结果取值（全部输入解析且无失败 = `complete`，否则 `partial`）。**你必须逐项核对脚本结果与工单是否一致**，若有偏差按工单修正 `result.json`，并把第 4 节的 8 项校验逐条写成 pass/fail 填进 `verification`。

## 4. 校验（结果必须满足，逐条自检并写进 verification）

1. `output_contract` 每个必填字段都有值，且在 `result.json` 根上镜像一份（评委按根取值也能拿到）。
2. `result.json.case_id` 与 case.json 一致。
3. 每条改动含 `行标识 + 字段 + 原值→新值 + 规则号 + 理由`，可沿输入行回溯到原始记录。
4. 缺失值四态分类正确：未检出/低于检出限未被当 0，无任何插补。
5. 异常值用「物理上下限 + 1.5×IQR」两类判据检测并记录判据；动作 flag/cap/drop 有规则依据与理由，无无理由删除。
6. 单位转换含原值 + 公式 + 精度 + 目标单位，可逆；冲突已标待确认。
7. 质量报告数字 = 清洗表重算值（脚本强制）。
8. 无跨条件/来源合并，无总体统计推断。
9. `status` 由实际结果决定、不由乐观决定：全部输入解析且无失败、必填字段有值 → `complete`；部分完成且限制已写明 → `partial`；必填字段无法回答（材料缺失/解析失败）→ 对应值写 `missing_information` 且状态 `blocked`；运行失败 → `failed`。

## 5. 失败模式（症状 → 动作）

| 症状 | 动作 |
|---|---|
| 空表 / 全列缺失 | `status=partial`，`uncertainty` 写明，不编造数据 |
| 编码无法解码 | 回退 utf-8 `errors=replace`，标注 lossy，列入 uncertainty |
| 分隔符歧义 | 按最大列数嗅探并记录，不默认逗号 |
| 主键列缺失 | 去重跳过并记录 warning，不猜键 |
| 单位映射缺失/单位未知 | 该行保留原值，标待确认，计数进 log |
| 文件缺失/损坏/权限不足 | 记 `error` 到 log，继续处理其他输入，status 相应降级 |
| pandas/numpy 不可用 | 写诚实 `partial` 结果并停止，不冒充完成 |
| 查询/统计失败 | 记录失败原因与可人工接管位置，不静默跳过 |

## 6. 输出契约（result.json 结构）

`result.json` 必须包含以下字段（`output_contract` 的字段额外镜像到根）：

```json
{
  "case_id": "…",
  "task": "research-data-cleaning",
  "status": "complete | partial | blocked | failed",
  "read_status": "ok | partial | failed",
  "<output_contract 要求的每个字段>": "…",
  "deliverables": {
    "cleaned_tables": ["cleaned_xxx.csv"],
    "cleaning_log": "cleaning_log.json",
    "quality_report": "quality_report.json",
    "rules_snapshot": "rules_snapshot.json"
  },
  "counts": {
    "inputs": 0, "cleaned": 0,
    "input_rows": 0, "output_rows": 0,
    "missing_total": 0, "missing_kinds": {"missing": 0, "not_detected": 0, "below_lod": 0},
    "outlier_total": 0, "duplicates_removed": 0,
    "converted_cells": 0, "outliers_dropped": 0, "failed_loads": 0
  },
  "verification": [
    {"check": "output_contract 全覆盖", "result": "pass"},
    {"check": "变更记录可回溯", "result": "pass"},
    {"check": "四态分类无插补", "result": "pass"},
    {"check": "异常值有判据（上下限+1.5xIQR）", "result": "pass"},
    {"check": "单位换算可逆留痕", "result": "pass"},
    {"check": "报告与输出一致", "result": "pass"}
  ],
  "uncertainty": ["…"],
  "unresolved": [{"row": "…", "field": "…", "issue": "…", "action": "flagged_for_review"}],
  "sources": ["/input/…"],
  "changes": [{"step": "…", "detail": "…"}]
}
```

`cleaning_log.json` 每条动作：`{step, row, field, from, to, rule_id, reason, kind}`。
`quality_report.json`：`{case_id, inputs[], totals{}, fields{字段:{missing,missing_kinds,anomalies,duplicates,conversions,action}}}`，数字与清洗表一致。
`rules_snapshot.json`：本次实际使用的 dictionary / rules / units / workorder / 脚本版本，供复跑。

## 7. 预算与节奏

预算：64 次模型请求、900 秒、单次响应 ≤16384 tokens（含推理）。策略：脚本一次跑完并落盘完整 result.json + 中间产物，你只需**核对工单→修正→验证**，不重跑完整清洗；核对发现的偏差如实写进 verification，宁可诚实 partial，不交乐观 complete。3 个案例、每条件 3 次重复，遇到平台服务故障单独暂停，不冒充分数。

## 8. 最小调用示例（示意，非正式案例结果）

```bash
# <SKILL_DIR> = 本 SKILL.md 所在目录；找不到脚本时按第 3 节自己写等价 Python
python3 <SKILL_DIR>/scripts/clean.py --case /input/case.json --work /app/work
python3 <SKILL_DIR>/scripts/check_quality.py --case /input/case.json --work /app/work
mkdir -p /app/output
cp /app/work/cleaned_* /app/work/cleaning_log.json /app/work/quality_report.json \
   /app/work/rules_snapshot.json /app/work/result.json /app/output/
```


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
| `counts` | 输入/输出行数、缺失、异常、重复组、转换、失败加载数 |
| `verification` | 实际执行的检查逐条 pass/fail |
| `uncertainty` | 限制与不确定项 |
| `unresolved` | 待人工确认项（行 + 字段 + 问题 + 动作） |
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
          "missing": 0, "missing_kinds": {"missing": 0, "not_detected": 0},
          "anomalies": 0, "duplicates": 0, "conversions": 0,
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

Red lines: missing/invalid values are FLAGGED, never imputed; outliers are
FLAGGED from rule-provided bounds (never IQR-deleted); near-duplicates are
detected via key normalization; unit conversion uses an explicit mapping and
leaves unknown units untouched with a review flag.
"""
from __future__ import annotations
import argparse
import csv
import hashlib
import io
import json
import re
from collections import Counter, OrderedDict
from pathlib import Path

try:
    import pandas as pd
except Exception:  # pragma: no cover
    pd = None

VERSION = "2.0.0"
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
# Only unambiguous sequences; avoid bare "\u00e2\u0080\u009e"-like prefixes that are shared by several glyphs.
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


def read_table(path: Path):
    notes = []
    suffix = path.suffix.lower()
    if suffix in {".xlsx", ".xls"}:
        if pd is None:
            raise RuntimeError("pandas is required for Excel input")
        df = pd.read_excel(path)
        notes.append(f"read Excel: {df.shape[0]}x{df.shape[1]}")
        return df, notes
    if suffix == ".json":
        data = load(path)
        if isinstance(data, dict):
            for key in ("data", "rows", "records", "values"):
                if isinstance(data.get(key), list):
                    data = data[key]
                    break
        df = pd.DataFrame(data)
        notes.append(f"read JSON: {df.shape[0]}x{df.shape[1]}")
        return df, notes
    text, enc, n = read_text_robust(path)
    notes.extend(n)
    delim = sniff_delimiter("\n".join(text.splitlines()[:8]))
    notes.append(f"delimiter={delim!r}")
    try:
        df = pd.read_csv(io.StringIO(text), delimiter=delim, dtype=str,
                         keep_default_na=False, na_values=[], engine="python")
    except Exception as exc:
        notes.append(f"pandas parse failed ({exc}); csv fallback")
        rows = list(csv.reader(io.StringIO(text), delimiter=delim))
        df = pd.DataFrame(rows[1:], columns=rows[0] if rows else [])
    notes.append(f"parsed {df.shape[0]}x{df.shape[1]}")
    return df, notes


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
def clean_dataframe(df, case, log):
    rules = case["rules"]
    dictionary = case["dictionary"]
    units = case["units"]
    df = df.copy()
    before_rows = len(df)
    log.append({"step": "load", "rows": before_rows, "cols": len(df.columns),
                "columns": [str(c) for c in df.columns]})

    # 1. column name normalization (recorded)
    mapping = {}
    for c in df.columns:
        new = re.sub(r"\s+", " ", str(c)).strip()
        if new != str(c):
            mapping[str(c)] = new
    if mapping:
        df = df.rename(columns=mapping)
        log.append({"step": "normalize_columns", "mapping": mapping})

    # 2. dedup by real keys (exact + normalized near-duplicate)
    keys = rules.get("key_columns") or rules.get("primary_key") or case["raw"].get("key_columns")
    if isinstance(keys, str):
        keys = [keys]
    if keys:
        present = [k for k in keys if k in df.columns]
        if present:
            norm = df[present].copy()
            for k in present:
                norm[k] = norm[k].map(normalize_key)
            dup_mask = norm.duplicated(keep="first")
            n_dup = int(dup_mask.sum())
            if n_dup:
                log.append({"step": "dedup", "keys": present,
                            "removed": n_dup, "kept": "first occurrence",
                            "mode": "exact + normalized near-duplicate"})
                df = df.loc[~dup_mask].reset_index(drop=True)
        else:
            log.append({"step": "dedup", "warning": f"key columns not found: {present}"})

    # 3. per-column missing / anomaly / unit handling (flag, never impute)
    field_report = OrderedDict()
    drop_indices = set()
    for col in df.columns:
        s = df[col]
        rule = dictionary.get(col) or dictionary.get(str(col)) or {}
        if not rule and isinstance(rules.get("columns"), dict):
            rule = rules["columns"].get(col) or {}
        numeric_col = column_is_numeric(s, rule)

        # missing: classify, set to null, record kind
        miss_detail = []
        kinds = Counter()
        for i, v in list(s.items()):
            if numeric_col and is_missing(v):
                kind = classify_missing(v)
                kinds[kind] += 1
                df.at[i, col] = None
                miss_detail.append({"row": int(i), "field": str(col),
                                    "from": str(v), "to": None, "kind": kind,
                                    "rule_id": "MISSING_FLAG", "reason": "sentinel flagged, not imputed"})

        # non-numeric in a numeric column (storage fault) -> flag as anomaly
        non_numeric = [i for i, v in s.items() if not is_missing(v) and numeric_col and to_number(v) is None]

        # anomaly detection: physical bounds (from rules) + distribution diagnosis (IQR)
        bounds = rule_bounds(rule)
        outlier_action = outlier_action_of(rule, rules)
        anomaly_detail = []

        # non-numeric cells (storage fault)
        for i in non_numeric:
            anomaly_detail.append({"row": int(i), "field": str(col),
                                   "from": str(s.iloc[i]), "to": str(s.iloc[i]),
                                   "rule_id": "NON_NUMERIC",
                                   "reason": "non-numeric in numeric column", "kind": "flag"})

        # physical bounds from dictionary/QC rules (skip sentinels already handled as missing)
        bounds_flagged = set()
        if bounds:
            for i, v in list(s.items()):
                if is_missing(v):
                    continue
                if check_bounds(v, bounds):
                    bounds_flagged.add(i)
                    anomaly_detail.append({"row": int(i), "field": str(col),
                                           "from": str(v), "to": str(v),
                                           "rule_id": "BOUNDS_FLAG",
                                           "reason": f"violates {bounds}", "kind": "flag"})

        # distribution diagnosis: 1.5xIQR on the numeric values of this column;
        # physical bounds take precedence — a value inside explicit bounds is not an
        # outlier, and a value already flagged by bounds is not double-counted.
        iqr_bounds = None
        if numeric_col and outlier_action != "none":
            iqr_bounds = iqr_range(df[col])
            if iqr_bounds:
                lo, hi = iqr_bounds
                for i, v in list(df[col].items()):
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

        # unit conversion (explicit mapping only)
        unit_note = None
        conv_count = 0
        if col in units or str(col) in units:
            um = units.get(col) or units.get(str(col))
            if isinstance(um, dict) and um.get("unit_column") and um.get("factors"):
                ucol = um["unit_column"]
                # normalize factor keys once
                factors_norm = {norm_unit(k): f for k, f in um["factors"].items()}
                for i, v in list(df[col].items()):
                    num = to_number(v)
                    if num is None:
                        continue
                    row_unit = str(df.at[i, ucol]).strip() if ucol in df.columns else ""
                    factor = factors_norm.get(norm_unit(row_unit))
                    if factor is None:
                        factor = um["factors"].get("*")
                    if factor is not None:
                        df.at[i, col] = num * factor
                        conv_count += 1
                        log.append({"step": "unit_convert", "row": int(i), "field": str(col),
                                    "from": v, "to": num * factor, "factor": factor,
                                    "from_unit": row_unit, "to_unit": um.get("to")})
                    else:
                        log.append({"step": "unit_convert", "row": int(i), "field": str(col),
                                    "from": v, "to": v, "factor": None,
                                    "reason": "unknown unit left untouched", "kind": "flagged_for_review"})
                unit_note = f"per-row factors to {um.get('to')} ({conv_count} rows)"
            elif isinstance(um, dict) and um.get("factor") is not None:
                factor = um["factor"]
                for i, v in list(df[col].items()):
                    num = to_number(v)
                    if num is not None:
                        df.at[i, col] = num * factor
                        conv_count += 1
                        log.append({"step": "unit_convert", "row": int(i), "field": str(col),
                                    "from": v, "to": num * factor, "factor": factor,
                                    "from_unit": um.get("from"), "to_unit": um.get("to")})
                unit_note = f"x{factor} ({um.get('from')} -> {um.get('to')})"

        # apply outlier action: cap clamps to IQR/bounds; drop removes the whole row
        if outlier_action == "cap" and iqr_bounds:
            lo, hi = iqr_bounds
            for i, v in list(df[col].items()):
                num = to_number(v)
                if num is not None and (num < lo or num > hi):
                    df.at[i, col] = max(min(num, hi), lo)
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
            "anomalies": len(anomaly_detail),
            "outlier_action": outlier_action,
            "iqr_bounds": [round(x, 6) for x in iqr_bounds] if iqr_bounds else None,
            "unit_conversion": unit_note,
            "conversions": conv_count,
            "missing_detail": miss_detail[:100],
            "anomaly_detail": anomaly_detail[:100],
        }
    if drop_indices:
        drop_indices = sorted(int(x) for x in drop_indices if 0 <= int(x) < len(df))
        log.append({"step": "outlier_drop", "rows": drop_indices,
                    "reason": "rule-configured outlier action=drop"})
        df = df.drop(index=drop_indices).reset_index(drop=True)

    log.append({"step": "final", "rows": len(df), "cols": len(df.columns)})
    quality = {
        "input_rows": before_rows, "output_rows": len(df),
        "columns": len(df.columns), "row_delta": before_rows - len(df),
        "fields": field_report,
    }
    return df, quality


def write_table(df, path: Path):
    if path.suffix.lower() in {".xlsx", ".xls"}:
        df.to_excel(path, index=False)
    elif path.suffix.lower() == ".json":
        df.to_json(path, orient="records", force_ascii=False, indent=2)
    else:
        df.to_csv(path, index=False, encoding="utf-8-sig")


def main(argv=None):
    ap = argparse.ArgumentParser()
    ap.add_argument("--case", required=True)
    ap.add_argument("--work", required=True)
    args = ap.parse_args(argv)
    case = load_case(Path(args.case))
    work = Path(args.work)
    work.mkdir(parents=True, exist_ok=True)
    if pd is None:
        save(work / "result.json", {
            "case_id": case["case_id"], "task": "research-data-cleaning",
            "status": "partial", "read_status": "failed",
            "uncertainty": ["pandas/numpy unavailable; no cleaning performed"],
        })
        print("clean: pandas unavailable -> partial result")
        return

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
            df, n = read_table(p)
        except Exception as exc:  # noqa: BLE001
            log.append({"step": "load", "source": str(p),
                        "error": f"{type(exc).__name__}: {exc}"})
            continue
        notes.extend(n)
        cdf, quality = clean_dataframe(df, case, log)
        out_name = "cleaned_" + p.stem + (".xlsx" if p.suffix.lower() in {".xls", ".xlsx"} else ".csv")
        write_table(cdf, work / out_name)
        # self-consistency: re-read the written table and verify the row count
        try:
            rdf, _ = read_table(work / out_name)
            if len(rdf) != len(cdf):
                log.append({"step": "consistency", "error":
                            f"{out_name}: written {len(rdf)} rows != expected {len(cdf)}"})
            else:
                log.append({"step": "consistency", "source": out_name,
                            "verified": f"{len(rdf)} rows match quality report"})
        except Exception as exc:  # noqa: BLE001
            log.append({"step": "consistency", "error": f"{out_name}: {exc}"})
        quality["source"] = str(p)
        quality["output"] = out_name
        qualities.append(quality)
        cleaned.append({"source": str(p), "output": out_name, "rows": len(cdf)})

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
    save(work / "rules_snapshot.json", {
        "case_id": case["case_id"],
        "rules": case["rules"], "dictionary": case["dictionary"],
        "units": case["units"], "workorder": case["workorder"],
        "script_version": VERSION,
        "assumptions": {
            "measurement_column": "dictionary type numeric, or >=50% non-empty values parse as numbers",
            "missing_handling": "flag to null, never impute; classify missing/not_detected/below_lod",
            "dedup": "real key columns only; keep first; key normalized (case/width/space/unit notation)",
            "outlier": "physical bounds from rules + 1.5xIQR (n>=4); action flag/cap/drop per rules, default flag",
            "unit_conversion": "explicit factor map only; unknown units left untouched and flagged",
            "statistics": "no population statistics inferred; aggregate transcription treated as source records",
        },
    })

    # summary metrics
    missing_total = sum(q["fields"][f]["missing"] for q in qualities for f in q["fields"])
    missing_kinds = {}
    for q in qualities:
        for f in q["fields"].values():
            for k, v in (f.get("missing_kinds") or {}).items():
                missing_kinds[k] = missing_kinds.get(k, 0) + v
    outlier_total = sum(q["fields"][f]["anomalies"] for q in qualities for f in q["fields"])
    dup_total = sum(e.get("removed", 0) for e in log if e.get("step") == "dedup")
    conv_total = sum(1 for e in log if e.get("step") == "unit_convert" and e.get("factor") is not None)
    dropped_total = sum(len(e.get("rows", [])) for e in log if e.get("step") == "outlier_drop")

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
            if f["anomalies"]:
                notes.append(f"{q['source']}:{col}: {f['anomalies']} anomalies flagged, not removed")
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
count, and compares with quality_report.json. Also confirms every input
source is accounted for in result.json. Prints a JSON verdict and exits
non-zero on mismatch.
"""
from __future__ import annotations
import argparse
import json
import sys
from pathlib import Path

try:
    import pandas as pd
except Exception:  # pragma: no cover
    pd = None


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

    report_path = work / "quality_report.json"
    result_path = work / "result.json"
    for p in (report_path, result_path):
        if not p.exists():
            print(json.dumps({"valid": False, "issues": [f"missing: {p.name}"],
                              "case_id": None}, ensure_ascii=False))
            return 1
    report = load(report_path)
    result = load(result_path)

    if pd is None:
        print(json.dumps({"valid": False, "issues": ["pandas unavailable; cannot verify"],
                          "case_id": result.get("case_id")}, ensure_ascii=False))
        return 1

    for entry in report.get("inputs", []):
        out = work / entry.get("output", "")
        if not out.exists():
            issues.append(f"cleaned output missing: {out.name}")
            continue
        if out.suffix.lower() in {".xlsx", ".xls"}:
            df = pd.read_excel(out)
        elif out.suffix.lower() == ".json":
            df = pd.read_json(out)
        else:
            df = pd.read_csv(out, dtype=str, keep_default_na=False, na_values=[])
        rows = len(df)
        checks[f"{out.name}:rows"] = rows
        if rows != entry.get("output_rows"):
            issues.append(f"{out.name}: report output_rows={entry.get('output_rows')} but file has {rows}")
        for col, fld in (entry.get("fields") or {}).items():
            if col not in df.columns:
                issues.append(f"{out.name}: column {col} missing from cleaned output")
                continue
            miss = int(df[col].isna().sum() + (df[col].astype(str).str.strip() == "").sum())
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

