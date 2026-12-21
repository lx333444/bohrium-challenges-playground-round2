# 论文转学术 PPT · Skill（自包含单文件）

> 题目：ppt-c7b80f0d（论文转学术 PPT）　版本：v1
> 仓库：https://github.com/lx333444/bohrium-challenges-playground-round2

本文件自包含一份完整可用的 Skill：SKILL.md 正文、全部脚本源码、参考资源与提交说明，单文件即可还原并运行。

**还原方法**：把下文各代码块按标注路径保存为文件，即得到如下 Skill 包：

```text
submission/
├── SKILL.md
├── SUBMISSION.md
├── GITHUB_URL.txt
├── scripts/
│   ├── build_pptx.py        # 核心：纯标准库 PPTX 构建
│   ├── qa_check.py          # 结构/内容/证据自检
│   ├── extract_figures.py   # 从渲染页裁剪图/表
│   ├── render_preview.py    # pptx → PDF/PNG 预览
│   └── make_result.py       # 组装 result.json + output_contract 兜底
└── references/
    ├── fallback_template.txt   # 兜底模板（真实 PowerPoint 16:9，base64 文本）
    ├── notesMaster1.xml        # 真实备注母版（模板缺备注母版时注入）
    ├── plan_template.json      # 页计划模板
    ├── evidence_map_template.json  # 页级证据映射模板
    └── change_record_template.json # 变更记录模板
```

---

## 1. SKILL.md

文件路径：`SKILL.md`

````markdown
---
name: paper-to-academic-ppt
description: 把一篇论文或研究材料转成主线成立、证据可回溯、符合给定模板且可编辑的学术演示文稿（.pptx 源文件 + PDF/PNG 渲染预览 + 页级证据映射 + 讲解备注），并交付可复核的 result.json。用于论文转学术 PPT、组会/会议汇报、开题/答辩演示等场景。纯标准库构建，不依赖 python-pptx、不联网、不需 pip 安装。
---

# 论文转学术 PPT（Paper → Academic Presentation）

## 1. 触发条件与适用范围

**何时使用本技能**：输入是一篇论文（PDF 或研究材料）+ 一个可编辑模板（.pptx）+ 汇报约束（听众、时长、页数上限），需要产出一份"能讲、能核、能改"的学术演示时。

**本技能负责**：论文内容 → 可讲主线 → 页级结构 → 证据映射 → 模板内排版 → 渲染复核。**不负责**：论文精读结论的正确性本身、科研绘图的美化、学术写作润色；这些可来自相邻课题，本技能只对"内容如何变成可讲、可核验、可编辑的 PPT"负责。

**三条判据（衡量是否做对的唯一标准）**：
1. 主线与论文自身贡献一致，不是把摘要/正文段落按顺序贴进页面；
2. 每一页的内容能回溯到论文的具体图、表、章节、数据或原句；
3. 成品能在给定模板与软件版本中正常打开、播放、编辑，他人按记录可复跑出同一版式。

**运行时路径与预算（务必先确认再动手）**：
- 本 Skill 安装于 `/skills/weekly-skill/`；脚本在 `/skills/weekly-skill/scripts/`，参考资源在 `/skills/weekly-skill/references/`。若 `ls` 发现路径不同，以实际为准，脚本内部已按 `../references/` 相对脚本定位兜底资源。
- 预算约 64 次模型请求 / 900 秒 / 单响应 16384 token：**把确定性工作全部交给脚本**（构建、QA、渲染、裁剪），LLM 只做必须的语义判断（主线、页级主张、备注、证据核对的最终确认）；**QA 循环最多 2 次**，优先一次通过；先产出可交付物，再有余量时增量优化。

## 2. 输入

运行时固定输入（Harbor 约定，务必先读真实文件，不凭标签臆造内容）：
- `/input/case.json`：案例定义。含论文/材料路径、模板路径、听众/时长/页数约束，以及 `output_contract`（本案例要求 result.json 必须包含的字段清单，逐项照填）。
- `/input/task.md`：题目任务书。
- 论文 PDF（原始文件，无预提取答案层）；模板 `.pptx`；可能的起始 deck。

## 3. 输出

全部产物写入 `/app/output/`：
- `result.json`：结构化结果（含 `case_id`、状态、主结果、证据、来源、不确定性、变更记录，并覆盖 `output_contract` 的全部字段）。
- 可编辑演示源文件 `.pptx`（每页可逐页编辑、改文字）。
- 渲染预览：`preview/out.pdf` 与 `preview/slide-01.png …`（真实渲染，供评审直接看）。
- `plan.json`（页计划）、`evidence_map.json`（页级证据映射）、`narrative.md`（主线骨架）、`qa_report.json`（自检报告）。
- 提取的图/表裁剪图 `figures/`（有则放）。

**诚实原则**：材料缺失、无法判断、运行失败要分别说明；不编造缺失的软件状态或科研数据；部分结果必须标注 limits。

## 4. 核心方法与工作流（十步）

按顺序执行，每步落盘中间产物，便于中断续跑与复核。全程记录 `change_record`（时间、动作、原因、影响页）。

### 步骤 0：读输入 + 环境探测

1. 读 `/input/case.json` 与 `/input/task.md`。从 case.json 提取：论文路径、模板路径、听众、时长、页数上限、`output_contract` 字段名列表。
2. 环境探测（一次性）。运行期可用工具（题面 resources 声明，名字固定）：
   - `scientific-python`：Python + numpy/matplotlib/Pillow（脚本依赖）；
   - `pdf-text-tool`：PDF 抽文本；`pdf-render-tool`：PDF 页渲染成图（poppler/pdftoppm）；`ocr-tool`：扫描件 OCR；
   - `latex-compiler`：公式重排；`office-renderer`：pptx→PDF/PNG（底层 LibreOffice 引擎，自带字体回退：Carlito→Calibri、Caladea→Cambria、含简体中文；返回 missingFonts）；`font-discovery`：列出可用字体；
   - 命令行兜底：`which pdftotext soffice libreoffice`；Windows 下探测 PowerPoint COM。
   - 记下 office-renderer 报告的 `missingFonts`，写进 `rendering.fonts`；模板里出现的字体若缺失，按 font-discovery 结果在页面/备注层做保守回退，但不改模板主题。
3. 把版本与环境写进 `change_record`：python 版本、有无 PIL、渲染引擎、模板文件名、missingFonts。

### 步骤 1：解析论文（文本 + 图 + 表 + 公式）

1. 文本：优先 `pdf-text-tool`；无则 `pdftotext -layout paper.pdf paper.txt`（保留页码与列顺序）。
2. 页面渲染：用 `pdf-render-tool` 把每页渲染成 `pages/pageN.png`（供读图、图注、表格、裁剪）。
3. 结构识别：章节标题、图表编号与图注（`Fig. 1` / `Table 2`）、公式、数值与单位、方法名、结论句。记录"示意图 vs 实验数据"、"本文结果 vs 他人结果"。
4. 异常降级：
   - 文本为空（扫描件/图片型 PDF）→ 用 `ocr-tool`；仍不行 → 标注"无法提取文本"，仅基于渲染页做图/表引用，status=partial。
   - 公式为图片 → 原样裁剪嵌入（或 `latex-compiler` 重排后转图），标注"公式图片，未改写"。
   - PDF 加密/损坏 → 报告，尝试只读渲染；不行则 partial，写明 limits。

### 步骤 2：解析模板（母版 / 版式 / 占位符 / 主题 / 字体）

用脚本直接列出可用版式与占位符：
```bash
python scripts/build_pptx.py --template <模板.pptx> --list-layouts
```
输出每个版式的 `index`（0 起）、`name`（可能是中文）、`placeholders`（`type[idx]`）。也可直接读模板 zip 的 `ppt/slideLayouts/*.xml`、`ppt/slideMasters/`、`ppt/theme/*.xml`（字体/配色）、`ppt/notesMasters/`（备注母版）、页面尺寸 `p:sldSz`。记录：哪些版式/占位符可用、正文字号与配色（只继承、不覆盖）。版式名是语言相关的，选版式时优先用 `kind`（按占位符结构匹配）而非名称。

**关键约束**：构建时**只写占位符 `type/idx`、不写 `xfrm`**，让几何与字号真正继承版式；绝不覆盖模板的标题/页脚/配色。这保证换机打开、套用单位/会议统一版式时不崩版。

### 步骤 3：主线提取（叙事骨架，不按段落搬运）

产出 `narrative.md`，四要素必须齐全并附证据定位：
1. **问题**：论文要解决什么（一句话，可回溯到 Introduction）。
2. **方法**：核心做法（关键步骤/条件/数据来源，可回溯到 Methods）。
3. **结果**：关键发现（每个发现挂图/表编号 + 数值 + 单位，可回溯到 Results）。
4. **限制与结论**：局限、适用范围、意义（可回溯到 Discussion/Conclusion）。

规则：
- 区分**主结论**（上页）与**支撑细节**（进要点或备注）；不按章节顺序平铺。
- 数值、单位、方法名、结论表述**与论文逐字一致，禁止改写**；`92.3%` 不能写成 `92.5%`，`Fig. 3` 不能写成 `Fig. 2`。
- 把"他人结果"与"本文结果"分开标注，避免张冠李戴。

### 步骤 4：页结构设计（一页一主张）

产出 `plan.json`（`scripts/build_pptx.py` 的输入）。规则：
- **一页一主张**：每页标题是一个可讲的论断，不是"结果"、"方法"这类空标签。
- **信息分层**：正文要点 ≤ 5 条、每条 ≤ 20 词（中文 ≤ 40 字）；长段落改写为可讲述短语；层级 ≤ 2。
- **页序可讲**：为什么做 → 怎么做 → 发现了什么 → 意味着什么 → 局限，页与页有过渡。
- **图表引用**：主张背后挂论文某图/表；写 `image.path`（指向 `figures/` 裁剪图）与 `image.caption`（保留论文图注编号）。
- 遵守 `case.json` 的页数上限、时长、听众；超限时把细节下沉到备注或合并页，并记录。
- 每条内容都带 `evidence`（来源定位），供证据映射复用。

`plan.json` 字段见 `scripts/build_pptx.py` 文件头 schema（`title`/`slides[]`，每页 `layout|kind`、`title`、`subtitle`、`bullets`、`left_bullets/right_bullets`、`image`、`table`、`notes`、`evidence`）。

### 步骤 5：生成页级证据映射

产出 `evidence_map.json`，每页一条：
```json
{"page_id":"s3","sources":[{"kind":"figure|table|section|data|quote","src":"Fig. 3","loc":"§4.1","page":5,"quote":"…"}]}
```
- `src` 必须能在论文文本/图注中找到；`quote` 抄原文（短句）。
- 校验：图/表编号在论文中存在；正文引用的编号与页面展示一致；`scripts/qa_check.py --evidence … --paper paper.txt` 自动核对。

### 步骤 6：生成讲解备注（不重复页面文字）

写进每页 `notes`：
- 过渡语（上一页→本页）、本页强调点（哪个数字/图最该讲）、被问时的补充证据（显著性、样本量、条件）、限制提醒。
- **禁止**把页面文字复述一遍；备注是"讲稿提示"，不是"字幕"。

### 步骤 7：构建可编辑 PPTX（纯标准库）

```bash
python scripts/build_pptx.py --template <模板.pptx> --plan plan.json --media-dir . --out /app/output/deck.pptx
# 起始 deck 需保留已有幻灯片（编辑/适配场景）时追加：
#   --keep-existing
```
- 脚本复制模板 zip（母版/版式/主题/notesMaster 逐字节保留），只追加 slide/notesSlide/media，手写 rels、Content_Types、sldIdLst。
- 默认**重建**：丢弃模板中已有幻灯片，按 plan 从版式生成全新页面；`--keep-existing` 则保留已有页并在其后追加（适配真实起始 deck）。
- **绝不 import pptx / python-pptx / 任何第三方库；不 pip install；不联网。** 目标环境只有标准库 + 科学绘图库（numpy/matplotlib/Pillow）。
- 模板缺失/损坏时，脚本自动用内置真实 16:9 空白模板兜底（`references/fallback_template.txt`，base64 文本）；模板缺 notesMaster 时自动补（含独立主题，避免 PowerPoint 判损坏）。

### 步骤 8：导出渲染预览

```bash
python scripts/render_preview.py --pptx /app/output/deck.pptx --outdir /app/output/preview
```
- **优先用平台 `office-renderer` 工具**：先 pptx→PDF（`office_convert`/`convert`），再用 `pdf-render-tool`（poppler `pdftoppm`）出逐页 PNG；脚本 `render_preview.py` 作为命令行兜底（soffice/libreoffice headless → PowerPoint COM）。渲染工具若限制单次页数/图像数（dsh-office-kit 有 maxImages 上限），**分批渲染**（每次 ≤8 页）再合并。
- 评审据此检查：文字溢出、字号过小、重叠、低对比、边距不足、字体替换是否崩版。
- 无任何渲染器时：诚实交付源文件 + 标注"无渲染预览"，不谎称已渲染。

### 步骤 9：自检 QA（交付前必做，循环到无新问题）

```bash
python scripts/qa_check.py --pptx /app/output/deck.pptx --evidence evidence_map.json --paper paper.txt --out qa_report.json
```
自动检查：rels 悬空、Content_Types 覆盖、sldIdLst 与 slide 数一致、残留占位符、证据编号存在性。**再人工（LLM）逐页对照渲染 PNG 检查**：
1. 每页数字/单位/方法名/图号与论文一致（重点核对小数点、量纲、图号）；
2. 每页内容能回溯到 evidence_map 的定位；
3. 无文字溢出/被自动缩到看不清；无示意图被当数据；
4. 模板标题/页脚/配色未被覆盖；
5. 备注存在且与页面文字不重复。
发现问题 → 改 plan.json 重跑，写入 change_record。

### 步骤 10：写 result.json 并交付

用脚本确定性组装（不手写），再核对 output_contract：
```bash
python scripts/make_result.py --case /input/case.json \
  --plan plan.json --evidence evidence_map.json --narrative narrative.md \
  --qa qa_report.json --change change_record.json \
  --deck deck.pptx --preview-dir /app/output/preview --figures-dir figures \
  --status success --uncertainty "…" --out /app/output/result.json
```
- 脚本自动填入 `case_id`、`status`、`input`、`presentation`（含逐页主张/要点/图注/备注）、`evidence_map`、`rendering`（引擎/模板/QA 结果）、`sources`、`uncertainty`、`change_record`。
- 脚本会保证 `case.json` 中 `output_contract` 声明的字段**全部出现**在 result.json 里；未填的以 `null` 占位并打印提醒，**Agent 必须逐个核对补值**（字段名原样保留）。
- `status` 与 `uncertainty` 如实；partial 必须写 limits。

## 5. 异常处理（失败模式 → 处置）

| 失败 | 处置 |
|-|-|
| 图表无法提取/裁剪 | 用 pdf-render 页图 + `extract_figures.py` 裁剪；仍不行 → 仅文字引用图号，标注 uncertainty |
| 公式为图片 | 原样裁剪嵌入，标注"公式图片，未改写"，不改写 |
| PDF 加密/损坏 | 报告；尝试只读渲染；不行 → partial + limits |
| 模板占位符不足 | 降级用显式文本框（脚本已支持 `textbox`），标注"版式继承不可用，改用显式排版" |
| 字体缺失 | font-discovery 找替代字体；记录替换（rendering.font） |
| 页数超限 | 合并/下沉细节到备注；报告裁剪了什么 |
| 无 python-pptx / pip | 用内置纯标准库脚本（已保证）；禁止 pip install |
| 无 soffice / PowerPoint | 诚实交付源文件 + 标注"无渲染预览"，不谎称已渲染 |
| 模板损坏/缺失 | 用 `references/fallback_template.txt` 兜底 |

## 6. 质量自检清单（对应评分维度，提交前逐项打勾）

**实际效果**：主线是否=论文贡献（非段落搬运）□；每页数字/单位/方法名/图号与论文一致 □；示意图/他人结果未被当成实验数据/本文结果 □；必需页齐全（问题/方法/结果/限制结论）□；每页可回溯到图/表/章节/页码 □；源文件+导出件+记录齐备 □。

**使用增益**：同论文同模板同页数下，页级正确性/主线清晰度/版面合规是否稳定优于基础 Agent □；端到端耗时与人工改页数是否下降（用 change_record 佐证）□；是否通过同输入对照证明改善 □。

**创新**：是否具备"论文图表定位 + 页级引用""按模板占位符约束排版（继承版式几何/字号）""讲解备注与页面文字分离生成"这些基础 Agent 难以稳定实现的能力 □；方法是否实质（不是包装）□；是否有边界与价值说明 □。

**可靠体验**：能否按说明被正确触发 □；不同论文/模板/重复运行是否稳定产出可打开可编辑成果 □；异常是否被识别与处置（第 5 节）□。

**生态贡献**：使用说明/依赖/模板要求/示例/适用范围/限制是否齐全（见 SUBMISSION.md 与本文档）□；Skill 本体、模板、页级大纲模板、证据映射表、脚本能否复用 □；是否沉淀可分享的案例/方法/经验 □。

## 7. 脚本与资源

| 文件 | 作用 | 依赖 |
|-|-|-|
| `scripts/build_pptx.py` | 核心：模板复制 + 占位符继承 + 手写 rels/Content_Types/sldIdLst/notesSlide；`--list-layouts` / `--keep-existing` | 纯标准库 |
| `scripts/qa_check.py` | 结构/内容/证据/溢出自检 | 纯标准库 |
| `scripts/extract_figures.py` | 从渲染页裁剪图/表 | Pillow（缺则降级） |
| `scripts/render_preview.py` | pptx → PDF/PNG 预览 | soffice 或 PowerPoint COM，缺则降级 |
| `scripts/make_result.py` | 组装 result.json + output_contract 字段兜底 | 纯标准库 |
| `references/fallback_template.txt` | 兜底模板（真实 PowerPoint 16:9 空白模板，base64 文本） | — |
| `references/notesMaster1.xml` | 真实备注母版（模板缺备注母版时注入） | — |

脚本均以 UTF-8 读写；用绝对路径或相对 skill 目录定位 `scripts/`；运行前先 `ls` 确认路径存在，不要臆测。

## 8. 边界与限制

- 不评估论文本身的科学正确性；只保证"转换过程不改写事实、可回溯"。
- 渲染预览依赖运行环境的 Office 渲染器；无渲染器时诚实标注，不冒充已渲染。
- 版式继承依赖模板占位符；占位符不足时降级为显式排版并记录。
- 公式为图片、扫描件等情形，交付"原样 + 标注"，不编造可编辑公式。
````

---

## 2. 脚本源码

### scripts/build_pptx.py

文件路径：`scripts/build_pptx.py` —— 纯标准库 PPTX 构建器（复制模板、占位符继承、手写 rels/Content_Types/sldIdLst/notesSlide）。

````python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
build_pptx.py — 纯标准库（仅 zipfile / xml / re / json / os / shutil）的学术 PPTX 构建器。

设计目标（对齐评测沙箱约束：无 python-pptx、无 pip、无 LibreOffice）：
  1. 复制给定模板 .pptx（母版 / 版式 / 主题 / notesMaster 逐字节保留）；
  2. 只写 <p:ph type/idx> 占位符、不写 xfrm，让几何与字号继承版式；
  3. 自建 slide / notesSlide / media part、rels、[Content_Types].xml、sldIdLst；
  4. 输出的 .pptx 可被 PowerPoint / WPS / LibreOffice 正常打开、编辑、放映。

输入：
  --template  模板 .pptx（可选；缺省使用内置最小模板）
  --plan      页计划 JSON（见下方 schema）
  --media-dir 图片目录（计划中 image.path 相对此目录解析）
  --out       输出 .pptx
  --size      缺省页面尺寸，如 "13.333x7.5" 英寸（宽x高）；模板存在时忽略

页计划 JSON schema（plan.json）:
{
  "title": "演示标题（可选，用于标题页回填）",
  "slides": [
    {
      "id": "s1",                       # 必填，唯一
      "layout": "Title Slide" | 3,      # 版式名（模糊匹配）或 0-based 版式下标；缺省按 kind 选
      "kind": "title|section|content|two_content|title_only|blank",
      "title": "...",
      "subtitle": "...",                # 标题页副标题
      "bullets": [{"text":"...","level":0}],
      "left_bullets": [...], "right_bullets": [...],
      "image": {"path":"figs/fig1.png","alt":"...","caption":"Fig. 1 ...",
                "x":1.0,"y":1.5,"w":5.0,"h":4.0},   # 英寸；缺省自动放正文区
      "table": {"headers":["A","B"],"rows":[["1","2"]],"x":1.0,"y":1.6,"w":8.0},
      "notes": ["讲解备注行1", "讲解备注行2"],
      "evidence": [{"src":"Fig. 3","loc":"§3.2","quote":"...","page":5}]
    }
  ]
}

说明：
  * 不写 xfrm 的占位符会继承版式的几何与字号；图片/表格/自定义文本框才写显式 xfrm。
  * 文本中的换行用 "<br/>" 表示（会转成 <a:br/>）。
  * 表格只支持简单文本；数字/单位原样保留，不做任何改写。
"""
import argparse
import json
import os
import re
import shutil
import sys
import zipfile
import xml.etree.ElementTree as ET
from xml.sax.saxutils import escape as _xml_escape

# --------------------------------------------------------------------------
# 命名空间与常量
# --------------------------------------------------------------------------
NS_A = "http://schemas.openxmlformats.org/drawingml/2006/main"
NS_P = "http://schemas.openxmlformats.org/presentationml/2006/main"
NS_R = "http://schemas.openxmlformats.org/officeDocument/2006/relationships"
NS_CT = "http://schemas.openxmlformats.org/package/2006/content-types"
NS_PR = "http://schemas.openxmlformats.org/package/2006/relationships"
NS_DC = "http://purl.org/dc/elements/1.1/"
NS_CP = "http://schemas.openxmlformats.org/package/2006/metadata/core-properties"

RT_LAYOUT = "http://schemas.openxmlformats.org/officeDocument/2006/relationships/slideLayout"
RT_SLIDE = "http://schemas.openxmlformats.org/officeDocument/2006/relationships/slide"
RT_NOTES_SLIDE = "http://schemas.openxmlformats.org/officeDocument/2006/relationships/notesSlide"
RT_NOTES_MASTER = "http://schemas.openxmlformats.org/officeDocument/2006/relationships/notesMaster"
RT_IMAGE = "http://schemas.openxmlformats.org/officeDocument/2006/relationships/image"
RT_MASTER = "http://schemas.openxmlformats.org/officeDocument/2006/relationships/slideMaster"
RT_THEME = "http://schemas.openxmlformats.org/officeDocument/2006/relationships/theme"

CT_SLIDE = "application/vnd.openxmlformats-officedocument.presentationml.slide+xml"
CT_NOTES_SLIDE = "application/vnd.openxmlformats-officedocument.presentationml.notesSlide+xml"
CT_PNG = "image/png"
CT_JPEG = "image/jpeg"

EMU_PER_INCH = 914400


def esc(t):
    return _xml_escape("" if t is None else str(t))


def qn(prefix, tag):
    return "{%s}%s" % ({"a": NS_A, "p": NS_P, "r": NS_R, "ct": NS_CT, "pr": NS_PR}[prefix], tag)


def emu(v_inch):
    return int(round(float(v_inch) * EMU_PER_INCH))


def pt2emu_centi(pt):
    # 字号 100ths of a point (a:rPr sz 单位)
    return int(round(float(pt) * 100))


# --------------------------------------------------------------------------
# 模板读取与版式发现
# --------------------------------------------------------------------------
def read_zip(path):
    with zipfile.ZipFile(path, "r") as zf:
        return {n: zf.read(n) for n in zf.namelist()}


def parse_xml(data):
    return ET.fromstring(data)


def rels_targets(rels_bytes):
    """返回 {rId: (Type, Target)}。"""
    root = parse_xml(rels_bytes)
    out = {}
    for rel in root:
        rid = rel.get("Id")
        if rid:
            out[rid] = (rel.get("Type"), rel.get("Target"))
    return out


def _ph_kind(ph):
    """占位符匹配用类型：未声明 type 的内容占位符按 body 处理（idx 是主键）。"""
    return ph.get("type") or "body"


# 内容型占位符类型（排除 dt/ftr/sldNum/hdr 等非内容占位符）
_CONTENT_PH_TYPES = ("title", "ctrTitle", "subTitle", "body", "obj", "pic", "tbl",
                     "chart", "clipArt", "dgm", "media", "sldImg")


def discover_layouts(files):
    """从模板解析版式：返回 [{name, path, placeholders:[{type,idx}]}]；type 保留原始值（可能为 None）。"""
    layout_paths = sorted(
        [p for p in files if re.match(r"ppt/slideLayouts/slideLayout\d+\.xml$", p)],
        key=lambda p: int(re.search(r"(\d+)\.xml$", p).group(1)),
    )
    layouts = []
    for p in layout_paths:
        root = parse_xml(files[p])
        name = ""
        cSld = root.find(qn("p", "cSld"))
        if cSld is not None:
            name = cSld.get("name") or ""
        phs = []
        for ph in root.iter(qn("p", "ph")):
            phs.append({"type": ph.get("type"), "idx": ph.get("idx")})
        layouts.append({"name": name, "path": p, "placeholders": phs})
    return layouts


def parse_rels_paths(files):
    """找出 presentation.xml.rels 中已有的最大 rId 数字。"""
    pres_rels = files.get("ppt/_rels/presentation.xml.rels")
    if not pres_rels:
        return 0
    root = parse_xml(pres_rels)
    maxn = 0
    for rel in root:
        m = re.match(r"rId(\d+)$", rel.get("Id") or "")
        if m:
            maxn = max(maxn, int(m.group(1)))
    return maxn


def slide_size(files):
    pres = parse_xml(files["ppt/presentation.xml"])
    sldSz = pres.find(qn("p", "sldSz"))
    cx = int(sldSz.get("cx")) if sldSz is not None else 12192000
    cy = int(sldSz.get("cy")) if sldSz is not None else 6858000
    return cx, cy


# --------------------------------------------------------------------------
# 版式选择
# --------------------------------------------------------------------------
def _has(phs, types):
    for t in types:
        if any(_ph_kind(p) == t for p in phs):
            return True
    return False


def _count(phs, types):
    return sum(1 for p in phs if _ph_kind(p) in types)


def choose_layout(layouts, spec):
    """根据 slide 计划的 layout/kind 选择版式下标。"""
    if isinstance(spec.get("layout"), int):
        i = spec["layout"]
        return layouts[i % len(layouts)] if layouts else None
    if isinstance(spec.get("layout"), str):
        nm = spec["layout"].lower()
        for l in layouts:
            if nm in (l["name"] or "").lower() or (l["name"] or "").lower() in nm:
                return l
    kind = spec.get("kind") or "content"
    if kind == "title":
        for l in layouts:
            if _has(l["placeholders"], ["ctrTitle"]):
                return l
        for l in layouts:
            if _has(l["placeholders"], ["title"]):
                return l
    if kind == "section":
        for l in layouts:
            nm = (l["name"] or "").lower()
            if any(k in nm for k in ("section", "节", "章节", "divider", "part")):
                return l
        for l in layouts:
            if _has(l["placeholders"], ["ctrTitle"]):
                return l
        for l in layouts:
            if _has(l["placeholders"], ["title"]) and _count(l["placeholders"], ["body", "obj"]) <= 1:
                return l
    if kind == "two_content":
        for l in layouts:
            if _count(l["placeholders"], ["body", "obj"]) >= 2:
                return l
    if kind == "title_only":
        for l in layouts:
            if _has(l["placeholders"], ["title"]) and _count(l["placeholders"], ["body", "obj"]) == 0:
                return l
    if kind == "blank":
        # 空白版式：不含内容占位符（忽略 dt/ftr/sldNum/hdr 等非内容占位符）
        for l in layouts:
            if not any(_ph_kind(p) in _CONTENT_PH_TYPES for p in l["placeholders"]):
                return l
    # 默认 content
    for l in layouts:
        if _has(l["placeholders"], ["title"]) and _count(l["placeholders"], ["body", "obj"]) >= 1:
            return l
    return layouts[0] if layouts else None


# --------------------------------------------------------------------------
# 文本与 run 生成
# --------------------------------------------------------------------------
def _has_cjk(text):
    return any("\u4e00" <= ch <= "\u9fff" or "\u3000" <= ch <= "\u303f" for ch in text)


def _runs(text, base_sz=None, bold=False, italic=False, color=None):
    """把一段文本转成多个 <a:r>；'<br/>' 转 <a:br/>；支持 **粗** 内联。"""
    parts = re.split(r"(\*\*.*?\*\*)", text or "")
    out = []
    for part in parts:
        if not part:
            continue
        b = bold
        t = part
        if part.startswith("**") and part.endswith("**") and len(part) >= 4:
            b = True
            t = part[2:-2]
        if t == "<br/>":
            out.append("<a:br/>")
            continue
        segs = t.split("<br/>")
        for i, seg in enumerate(segs):
            if i > 0:
                out.append("<a:br/>")
            if seg == "":
                continue
            lang = "zh-CN" if _has_cjk(seg) else "en-US"
            attrs = ['lang="%s"' % lang]
            if base_sz is not None:
                attrs.append('sz="%d"' % pt2emu_centi(base_sz))
            if b:
                attrs.append('b="1"')
            if italic:
                attrs.append('i="1"')
            fill = ""
            if color:
                fill = '<a:solidFill><a:srgbClr val="%s"/></a:solidFill>' % esc(color)
            rpr = "<a:rPr %s>%s</a:rPr>" % (" ".join(attrs), fill)
            out.append("<a:r>%s<a:t>%s</a:t></a:r>" % (rpr, esc(seg)))
    return "".join(out)


def _para(text, level=0, bullet=True, base_sz=None, bold=False, align=None, color=None):
    ppr = []
    if level > 0:
        ppr.append('lvl="%d"' % level)
    if bullet:
        marL = 342900 + level * 457200
        ppr.append('marL="%d" indent="-%d"' % (marL, 342900))
        bu = '<a:buFont typeface="Arial"/><a:buChar char="\u2022"/>'
    else:
        bu = "<a:buNone/>"
    if align:
        ppr.append('algn="%s"' % align)
    ppr_xml = ('<a:pPr %s>%s</a:pPr>' % (" ".join(ppr), bu)) if (ppr or bullet or align) else ""
    runs = _runs(text, base_sz=base_sz, bold=bold, color=color)
    if not runs:
        runs = "<a:r><a:rPr lang=\"en-US\"/><a:t/></a:r>"
    return "<a:p>%s%s</a:p>" % (ppr_xml, runs)


def _bullets_paras(bullets, base_sz=None):
    if not bullets:
        return ""
    parts = []
    for b in bullets:
        if isinstance(b, str):
            b = {"text": b, "level": 0}
        parts.append(_para(b.get("text", ""), level=b.get("level", 0), bullet=True,
                           base_sz=b.get("size") or base_sz, bold=b.get("bold", False)))
    return "".join(parts)


# --------------------------------------------------------------------------
# 形状构造
# --------------------------------------------------------------------------
def _placeholder_shape(ph, runs_xml, shape_id, name=None):
    typ = ph.get("type") or ""
    idx = ph.get("idx")
    ph_attrs = 'type="%s"' % esc(typ) if typ else ""
    if idx is not None:
        ph_attrs += (' idx="%s"' % esc(str(idx)))
    name = name or ("Placeholder %d" % shape_id)
    return (
        '<p:sp>'
        '<p:nvSpPr><p:cNvPr id="%d" name="%s"/><p:cNvSpPr><a:spLocks noGrp="1"/></p:cNvSpPr>'
        '<p:nvPr><p:ph %s/></p:nvPr></p:nvSpPr>'
        '<p:spPr/>'
        '<p:txBody><a:bodyPr/><a:lstStyle/>%s</p:txBody>'
        '</p:sp>'
    ) % (shape_id, esc(name), ph_attrs, runs_xml)


def _textbox_shape(shape_id, name, x, y, w, h, paras, anchor="t", wrap="square"):
    """显式文本框（非占位符），写 xfrm + 显式字号。"""
    return (
        '<p:sp>'
        '<p:nvSpPr><p:cNvPr id="%d" name="%s"/><p:cNvSpPr/><p:nvPr/></p:nvSpPr>'
        '<p:spPr><a:xfrm><a:off x="%d" y="%d"/><a:ext cx="%d" cy="%d"/></a:xfrm>'
        '<a:prstGeom prst="rect"><a:avLst/></a:prstGeom><a:noFill/></p:spPr>'
        '<p:txBody><a:bodyPr wrap="%s" anchor="%s"/><a:lstStyle/>%s</p:txBody>'
        '</p:sp>'
    ) % (shape_id, esc(name), emu(x), emu(y), emu(w), emu(h), wrap, anchor, paras)


def _picture_shape(shape_id, rid, name, x, y, w, h, alt):
    return (
        '<p:pic>'
        '<p:nvPicPr><p:cNvPr id="%d" name="%s" descr="%s"/><p:cNvPicPr><a:picLocks noChangeAspect="1"/></p:cNvPicPr><p:nvPr/></p:nvPicPr>'
        '<p:blipFill><a:blip r:embed="%s"/><a:stretch><a:fillRect/></a:stretch></p:blipFill>'
        '<p:spPr><a:xfrm><a:off x="%d" y="%d"/><a:ext cx="%d" cy="%d"/></a:xfrm>'
        '<a:prstGeom prst="rect"><a:avLst/></a:prstGeom></p:spPr>'
        '</p:pic>'
    ) % (shape_id, esc(name), esc(alt or ""), rid, emu(x), emu(y), emu(w), emu(h))


def _table_shape(shape_id, name, x, y, w, table):
    headers = table.get("headers") or []
    rows = table.get("rows") or []
    ncols = max(len(headers), *(len(r) for r in rows)) if rows or headers else 1
    colw = emu(w) // ncols
    grid = "".join('<a:gridCol w="%d"/>' % colw for _ in range(ncols))
    rowh = int(emu(0.4))
    def _cell(text, bold=False):
        return (
            '<a:tc><a:txBody><a:bodyPr/><a:lstStyle/>'
            '<a:p><a:r><a:rPr lang="en-US" sz="%d" b="%d"/><a:t>%s</a:t></a:r></a:p>'
            '</a:txBody><a:tcPr/></a:tc>'
        ) % (pt2emu_centi(14), 1 if bold else 0, esc(text))
    trs = ""
    if headers:
        trs += '<a:tr h="%d">%s</a:tr>' % (rowh, "".join(_cell(h, True) for h in headers))
    for r in rows:
        cells = [_cell(c) for c in r]
        while len(cells) < ncols:
            cells.append(_cell(""))
        trs += '<a:tr h="%d">%s</a:tr>' % (rowh, "".join(cells[:ncols]))
    total_rows = (1 if headers else 0) + len(rows)
    table_h = 0.4 * max(total_rows, 1)
    return (
        '<p:graphicFrame>'
        '<p:nvGraphicFramePr><p:cNvPr id="%d" name="%s"/><p:cNvGraphicFramePr><a:graphicFrameLocks noGrp="1"/></p:cNvGraphicFramePr><p:nvPr/></p:nvGraphicFramePr>'
        '<p:xfrm><a:off x="%d" y="%d"/><a:ext cx="%d" cy="%d"/></p:xfrm>'
        '<a:graphic><a:graphicData uri="http://schemas.openxmlformats.org/drawingml/2006/table">'
        '<a:tbl><a:tblPr firstRow="1" bandRow="1"><a:tableStyleId>{5C22544A-7EE6-4342-B048-85BDC9FD1C3A}</a:tableStyleId></a:tblPr>'
        '<a:tblGrid>%s</a:tblGrid>%s</a:tbl>'
        '</a:graphicData></a:graphic>'
        '</p:graphicFrame>'
    ) % (shape_id, esc(name), emu(x), emu(y), emu(w), emu(table_h), grid, trs)


# --------------------------------------------------------------------------
# slide 与 notesSlide 生成
# --------------------------------------------------------------------------
def build_slide_xml(layout, spec, media_rels, slide_w_in, slide_h_in):
    """返回 (slide_xml, notes_xml, used_media_refs)。media_rels: {文件名: rId}。"""
    phs = layout["placeholders"]
    shapes = []
    shape_id = 2
    def next_id():
        nonlocal shape_id
        shape_id += 1
        return shape_id

    def ph_of(types, nth=0):
        seen = 0
        for p in phs:
            if _ph_kind(p) in types:
                if seen == nth:
                    return p
                seen += 1
        return None

    # 标题
    title = spec.get("title")
    if title:
        p = ph_of(["title", "ctrTitle"]) or ph_of(["title", "ctrTitle", "body"], 0)
        if p is not None:
            runs = _para(title, bullet=False, bold=True)
            shapes.append(_placeholder_shape(p, runs, next_id(), "Title"))
        else:
            shapes.append(_textbox_shape(next_id(), "Title", 0.5, 0.3, slide_w_in - 1.0, 1.0,
                                         _para(title, bullet=False, bold=True, base_sz=28)))
    # 副标题
    subtitle = spec.get("subtitle")
    if subtitle:
        p = ph_of(["subTitle"])
        if p is not None:
            shapes.append(_placeholder_shape(p, _para(subtitle, bullet=False, base_sz=18), next_id(), "Subtitle"))

    # 正文（单栏）；版式无正文占位符时降级为显式文本框
    bullets = spec.get("bullets")
    if bullets:
        p = ph_of(["body", "obj"])
        if p is not None:
            shapes.append(_placeholder_shape(p, _bullets_paras(bullets, base_sz=18), next_id(), "Body"))
        else:
            shapes.append(_textbox_shape(next_id(), "Body", 0.5, 1.5, slide_w_in - 1.0, slide_h_in - 2.0,
                                         _bullets_paras(bullets, base_sz=18)))

    # 双栏；版式无两个正文占位符时降级为两个显式文本框
    lb = spec.get("left_bullets")
    rb = spec.get("right_bullets")
    half = (slide_w_in - 1.2) / 2.0
    if lb is not None:
        p = ph_of(["body", "obj"], 0)
        if p is not None:
            shapes.append(_placeholder_shape(p, _bullets_paras(lb, base_sz=16), next_id(), "Body Left"))
        else:
            shapes.append(_textbox_shape(next_id(), "Body Left", 0.5, 1.5, half, slide_h_in - 2.0,
                                         _bullets_paras(lb, base_sz=16)))
    if rb is not None:
        p = ph_of(["body", "obj"], 1)
        if p is not None:
            shapes.append(_placeholder_shape(p, _bullets_paras(rb, base_sz=16), next_id(), "Body Right"))
        else:
            shapes.append(_textbox_shape(next_id(), "Body Right", 0.5 + half + 0.2, 1.5, half, slide_h_in - 2.0,
                                         _bullets_paras(rb, base_sz=16)))

    # 图片
    image = spec.get("image")
    if image:
        fname = os.path.basename(image["path"])
        rid = media_rels.get(fname)
        if rid is not None:
            x = image.get("x", 1.0)
            y = image.get("y", 1.5)
            w = image.get("w", slide_w_in - 2.0)
            h = image.get("h", slide_h_in - 2.2)
            shapes.append(_picture_shape(next_id(), rid, "Picture", x, y, w, h, image.get("alt", "")))
            if image.get("caption"):
                shapes.append(_textbox_shape(next_id(), "Caption", x, y + h + 0.06, w, 0.4,
                                             _para(image["caption"], bullet=False, base_sz=11)))

    # 表格
    table = spec.get("table")
    if table:
        x = table.get("x", 0.5)
        y = table.get("y", 1.5)
        w = table.get("w", slide_w_in - 1.0)
        shapes.append(_table_shape(next_id(), "Table", x, y, w, table))

    # 页脚证据标记（可选，帮助回溯）
    evidence = spec.get("evidence")
    if evidence:
        srcs = "; ".join("%s" % e.get("src", "") for e in evidence if e.get("src"))
        if srcs:
            shapes.append(_textbox_shape(next_id(), "Evidence", 0.5, slide_h_in - 0.35, slide_w_in - 1.0, 0.3,
                                         _para("Evidence: " + srcs, bullet=False, base_sz=9)))

    tree_inner = (
        '<p:nvGrpSpPr><p:cNvPr id="1" name=""/><p:cNvGrpSpPr/><p:nvPr/></p:nvGrpSpPr>'
        '<p:grpSpPr><a:xfrm><a:off x="0" y="0"/><a:ext cx="0" cy="0"/><a:chOff x="0" y="0"/><a:chExt cx="0" cy="0"/></a:xfrm></p:grpSpPr>'
        + "".join(shapes)
    )
    slide_xml = (
        '<?xml version="1.0" encoding="UTF-8" standalone="yes"?>\n'
        '<p:sld xmlns:a="%s" xmlns:r="%s" xmlns:p="%s">'
        '<p:cSld name="%s"><p:spTree>%s</p:spTree></p:cSld>'
        '<p:clrMapOvr><a:masterClrMapping/></p:clrMapOvr>'
        '</p:sld>'
    ) % (NS_A, NS_R, NS_P, esc(spec.get("id", "slide")), tree_inner)

    notes = spec.get("notes") or []
    notes_paras = "".join(_para(n, bullet=True, base_sz=12) for n in notes)
    if not notes_paras:
        notes_paras = _para("", bullet=False)
    notes_xml = (
        '<?xml version="1.0" encoding="UTF-8" standalone="yes"?>\n'
        '<p:notes xmlns:a="%s" xmlns:r="%s" xmlns:p="%s">'
        '<p:cSld><p:spTree>'
        '<p:nvGrpSpPr><p:cNvPr id="1" name=""/><p:cNvGrpSpPr/><p:nvPr/></p:nvGrpSpPr>'
        '<p:grpSpPr><a:xfrm><a:off x="0" y="0"/><a:ext cx="0" cy="0"/><a:chOff x="0" y="0"/><a:chExt cx="0" cy="0"/></a:xfrm></p:grpSpPr>'
        '<p:sp><p:nvSpPr><p:cNvPr id="2" name="Slide Image"/><p:cNvSpPr><a:spLocks noGrp="1" noRot="1" noChangeAspect="1"/></p:cNvSpPr>'
        '<p:nvPr><p:ph type="sldImg"/></p:nvPr></p:nvSpPr><p:spPr/></p:sp>'
        '<p:sp><p:nvSpPr><p:cNvPr id="3" name="Notes Placeholder 2"/><p:cNvSpPr><a:spLocks noGrp="1"/></p:cNvSpPr>'
        '<p:nvPr><p:ph type="body" idx="1"/></p:nvPr></p:nvSpPr>'
        '<p:spPr/><p:txBody><a:bodyPr/><a:lstStyle/>%s</p:txBody></p:sp>'
        '</p:spTree></p:cSld><p:clrMapOvr><a:masterClrMapping/></p:clrMapOvr>'
        '</p:notes>'
    ) % (NS_A, NS_R, NS_P, notes_paras)

    return slide_xml, notes_xml


# --------------------------------------------------------------------------
# 主流程
# --------------------------------------------------------------------------
def add_content_type_overrides(ct_bytes, overrides):
    """overrides: [(part_name, content_type)]，向 [Content_Types].xml 追加 Override。"""
    root = parse_xml(ct_bytes)
    existing = {o.get("PartName") for o in root if o.tag.endswith("Override")}
    for pn, ct in overrides:
        if pn not in existing:
            el = ET.Element("{%s}Override" % NS_CT, {"PartName": pn, "ContentType": ct})
            root.append(el)
    return ET.tostring(root, encoding="utf-8", xml_declaration=True)


def add_pres_rels(rels_bytes, new_rels):
    root = parse_xml(rels_bytes)
    existing = {r.get("Id") for r in root}
    for rid, typ, target in new_rels:
        if rid not in existing:
            el = ET.Element("{%s}Relationship" % NS_PR, {"Id": rid, "Type": typ, "Target": target})
            root.append(el)
    return ET.tostring(root, encoding="utf-8", xml_declaration=True)


def add_sld_ids(pres_bytes, sld_ids):
    """在 schema 正确位置写入 <p:sldIdLst>（必须位于 sldSz/notesSz/defaultTextStyle 之前）。"""
    root = parse_xml(pres_bytes)
    old = root.find(qn("p", "sldIdLst"))
    if old is not None:
        lst = old
        for child in list(lst):
            lst.remove(child)
    else:
        lst = ET.Element(qn("p", "sldIdLst"))
        anchor = None
        for tag in ("sldSz", "notesSz", "defaultTextStyle", "extLst"):
            e = root.find(qn("p", tag))
            if e is not None:
                anchor = e
                break
        if anchor is not None:
            idx = list(root).index(anchor)
            root.insert(idx, lst)
        else:
            root.append(lst)
    for sid, rid in sld_ids:
        el = ET.SubElement(lst, qn("p", "sldId"))
        el.set("id", str(sid))
        el.set(qn("r", "id"), rid)
    return ET.tostring(root, encoding="utf-8", xml_declaration=True)


def _fallback_template():
    """无模板/模板损坏时，载入内置的真实 PowerPoint 16:9 空白模板（base64，存为 .txt 文本）。"""
    here = os.path.dirname(os.path.abspath(__file__))
    for cand in (
        os.path.join(here, "..", "references", "fallback_template.txt"),
        os.path.join(here, "fallback_template.txt"),
    ):
        if os.path.exists(cand):
            import base64
            with open(cand, "r", encoding="utf-8") as f:
                return read_zip_bytes(base64.b64decode(f.read().strip()))
    raise SystemExit("错误：未找到兜底模板 references/fallback_template.txt，且未提供 --template。")


def read_zip_bytes(data):
    import io
    with zipfile.ZipFile(io.BytesIO(data), "r") as zf:
        return {n: zf.read(n) for n in zf.namelist()}


def _notes_master_files(theme_file="theme2.xml"):
    """返回真实 PowerPoint 结构的 notesMaster；notesMaster 必须引用独立主题（不能与 slideMaster 共用）。"""
    here = os.path.dirname(os.path.abspath(__file__))
    nm_path = os.path.join(here, "..", "references", "notesMaster1.xml")
    if os.path.exists(nm_path):
        with open(nm_path, "rb") as f:
            nm_data = f.read()
    else:
        nm_data = _notes_master_fallback_xml()
    rels = (
        '<?xml version="1.0" encoding="UTF-8" standalone="yes"?>\n'
        '<Relationships xmlns="http://schemas.openxmlformats.org/package/2006/relationships">'
        '<Relationship Id="rId1" Type="http://schemas.openxmlformats.org/officeDocument/2006/relationships/theme" Target="../theme/%s"/>'
        '</Relationships>'
    ) % theme_file
    return {
        "ppt/notesMasters/notesMaster1.xml": nm_data,
        "ppt/notesMasters/_rels/notesMaster1.xml.rels": rels.encode("utf-8"),
    }


def _notes_master_fallback_xml():
    nm = (
        '<?xml version="1.0" encoding="UTF-8" standalone="yes"?>\n'
        '<p:notesMaster xmlns:a="http://schemas.openxmlformats.org/drawingml/2006/main" '
        'xmlns:r="http://schemas.openxmlformats.org/officeDocument/2006/relationships" '
        'xmlns:p="http://schemas.openxmlformats.org/presentationml/2006/main">'
        '<p:cSld><p:bg><p:bgRef idx="1001"><a:schemeClr val="bg1"/></p:bgRef></p:bg>'
        '<p:spTree><p:nvGrpSpPr><p:cNvPr id="1" name=""/><p:cNvGrpSpPr/><p:nvPr/></p:nvGrpSpPr>'
        '<p:grpSpPr><a:xfrm><a:off x="0" y="0"/><a:ext cx="0" cy="0"/><a:chOff x="0" y="0"/><a:chExt cx="0" cy="0"/></a:xfrm></p:grpSpPr>'
        '<p:sp><p:nvSpPr><p:cNvPr id="2" name="Slide Image"/><p:cNvSpPr><a:spLocks noGrp="1" noRot="1" noChangeAspect="1"/></p:cNvSpPr><p:nvPr><p:ph type="sldImg" idx="2"/></p:nvPr></p:nvSpPr>'
        '<p:spPr><a:xfrm><a:off x="685800" y="1143000"/><a:ext cx="5486400" cy="3086100"/></a:xfrm><a:prstGeom prst="rect"><a:avLst/></a:prstGeom><a:noFill/><a:ln w="12700"><a:solidFill><a:prstClr val="black"/></a:solidFill></a:ln></p:spPr>'
        '<p:txBody><a:bodyPr anchor="ctr"/><a:lstStyle/><a:p><a:endParaRPr lang="en-US"/></a:p></p:txBody></p:sp>'
        '<p:sp><p:nvSpPr><p:cNvPr id="3" name="Notes Body"/><p:cNvSpPr><a:spLocks noGrp="1"/></p:cNvSpPr><p:nvPr><p:ph type="body" sz="quarter" idx="3"/></p:nvPr></p:nvSpPr>'
        '<p:spPr><a:xfrm><a:off x="685800" y="4400550"/><a:ext cx="5486400" cy="3600450"/></a:xfrm><a:prstGeom prst="rect"><a:avLst/></a:prstGeom></p:spPr>'
        '<p:txBody><a:bodyPr/><a:lstStyle/><a:p><a:r><a:rPr lang="en-US"/><a:t/></a:r></a:p></p:txBody></p:sp>'
        '</p:spTree></p:cSld>'
        '<p:clrMap bg1="lt1" tx1="dk1" bg2="lt2" tx2="dk2" accent1="accent1" accent2="accent2" accent3="accent3" accent4="accent4" accent5="accent5" accent6="accent6" hlink="hlink" folHlink="folHlink"/>'
        '<p:notesStyle>'
        + "".join(
            '<a:lvl%dpPr marL="%d" algn="l" defTabSz="914400" rtl="0" eaLnBrk="1" latinLnBrk="0" hangingPunct="1">'
            '<a:defRPr sz="1200" kern="1200"><a:solidFill><a:schemeClr val="tx1"/></a:solidFill>'
            '<a:latin typeface="+mn-lt"/><a:ea typeface="+mn-ea"/><a:cs typeface="+mn-cs"/></a:defRPr></a:lvl%dpPr>'
            % (i, 0 if i == 1 else (i - 1) * 457200, i)
            for i in range(1, 10)
        )
        + '</p:notesStyle></p:notesMaster>'
    )
    return nm.encode("utf-8")


def _find_notes_master(files):
    """返回模板中 notesMaster 的路径；无则返回 None。"""
    rels = files.get("ppt/_rels/presentation.xml.rels")
    if not rels:
        return None
    root = parse_xml(rels)
    for rel in root:
        typ = rel.get("Type") or ""
        if "notesMaster" in typ:
            tgt = rel.get("Target") or ""
            if tgt.startswith("../"):
                tgt = tgt[3:]
            p = "ppt/" + tgt.lstrip("/")
            if p in files:
                return p
    for n in files:
        if re.match(r"ppt/notesMasters/notesMaster\d+\.xml$", n):
            return n
    return None


def ensure_notes_master(files):
    """模板缺 notesMaster 时注入真实结构的 notesMaster，并登记 rels/Content_Types/presentation。
    注意：notesMaster 必须引用独立主题（不能与 slideMaster 共用 theme1），否则 PowerPoint 判损坏。"""
    if _find_notes_master(files):
        return files
    # 1) 复制模板主题为新的 themeN.xml（notesMaster 独立主题）
    theme_nums = [int(re.search(r"theme(\d+)\.xml$", n).group(1)) for n in files
                  if re.match(r"ppt/theme/theme\d+\.xml$", n)]
    src_theme = None
    for n in files:
        if re.match(r"ppt/theme/theme\d+\.xml$", n):
            src_theme = n
            break
    if src_theme is None:
        raise SystemExit("错误：模板缺少主题（theme），无法生成 notesMaster。")
    n2 = (max(theme_nums) + 1) if theme_nums else 2
    new_theme = "ppt/theme/theme%d.xml" % n2
    files[new_theme] = files[src_theme]
    # 2) notesMaster XML + rels（rels 指向独立主题）
    for n, data in _notes_master_files(os.path.basename(new_theme)).items():
        files[n] = data
    # 3) presentation.xml.rels 增加 notesMaster 关系
    pres_rels = files.get("ppt/_rels/presentation.xml.rels", b"")
    root = parse_xml(pres_rels)
    maxn = 0
    existing = set()
    for rel in root:
        existing.add(rel.get("Id"))
        m = re.match(r"rId(\d+)$", rel.get("Id") or "")
        if m:
            maxn = max(maxn, int(m.group(1)))
    rid = "rId%d" % (maxn + 1)
    if rid not in existing:
        ET.SubElement(root, qn("pr", "Relationship"),
                      {"Id": rid, "Type": RT_NOTES_MASTER, "Target": "notesMasters/notesMaster1.xml"})
    files["ppt/_rels/presentation.xml.rels"] = ET.tostring(root, encoding="utf-8", xml_declaration=True)
    # 4) presentation.xml 增加 notesMasterIdLst（位于 sldIdLst 之前、sldMasterIdLst 之后）
    pres = parse_xml(files["ppt/presentation.xml"])
    if pres.find(qn("p", "notesMasterIdLst")) is None:
        lst = ET.Element(qn("p", "notesMasterIdLst"))
        el = ET.SubElement(lst, qn("p", "notesMasterId"))
        el.set(qn("r", "id"), rid)
        anchor = pres.find(qn("p", "sldIdLst"))
        if anchor is None:
            anchor = pres.find(qn("p", "sldSz"))
        if anchor is not None:
            pres.insert(list(pres).index(anchor), lst)
        else:
            pres.append(lst)
        files["ppt/presentation.xml"] = ET.tostring(pres, encoding="utf-8", xml_declaration=True)
    # 5) Content_Types 增加 notesMaster + 新主题 override
    files["[Content_Types].xml"] = add_content_type_overrides(
        files["[Content_Types].xml"],
        [
            ("/ppt/notesMasters/notesMaster1.xml",
             "application/vnd.openxmlformats-officedocument.presentationml.notesMaster+xml"),
            ("/" + new_theme, "application/vnd.openxmlformats-officedocument.theme+xml"),
        ],
    )
    return files


def _slide_num(name):
    m = re.search(r"slide(\d+)\.xml$", name)
    return int(m.group(1)) if m else 0


def build(template_path, plan, media_dir, out_path, size=None, keep_existing=False):
    if template_path and os.path.exists(template_path):
        files = read_zip(template_path)
    else:
        files = _fallback_template()
    files = ensure_notes_master(files)

    layouts = discover_layouts(files)
    if not layouts:
        raise SystemExit("错误：模板中没有可用的版式（slideLayouts）。")

    cx, cy = slide_size(files)
    sw = cx / EMU_PER_INCH
    sh = cy / EMU_PER_INCH

    # 起始 deck 处理：保留已有幻灯片（编辑/适配）或重建（默认）
    existing_slide_nums = sorted(_slide_num(n) for n in files
                                 if re.match(r"ppt/slides/slide\d+\.xml$", n))
    pres_root = parse_xml(files["ppt/presentation.xml"])
    old_lst = pres_root.find(qn("p", "sldIdLst"))
    existing_sld_ids = []
    if old_lst is not None:
        for el in list(old_lst):
            existing_sld_ids.append((el.get("id"), el.get(qn("r", "id"))))
    if not keep_existing:
        for n in list(files):
            if (re.match(r"ppt/slides/slide\d+\.xml$", n)
                    or re.match(r"ppt/slides/_rels/slide\d+\.xml\.rels$", n)
                    or re.match(r"ppt/notesSlides/notesSlide\d+\.xml$", n)
                    or re.match(r"ppt/notesSlides/_rels/notesSlide\d+\.xml\.rels$", n)):
                del files[n]
        rels_root = parse_xml(files.get("ppt/_rels/presentation.xml.rels", b""))
        for rel in list(rels_root):
            if (rel.get("Type") or "").endswith("/slide"):
                rels_root.remove(rel)
        files["ppt/_rels/presentation.xml.rels"] = ET.tostring(rels_root, encoding="utf-8", xml_declaration=True)
        existing_sld_ids = []
        start_num = 0
    else:
        start_num = max(existing_slide_nums) if existing_slide_nums else 0

    # 媒体：复制图片进 zip，并记录文件名 -> rId
    media_files = {}   # fname -> bytes
    image_ext = {}
    for slide in plan.get("slides", []):
        img = slide.get("image")
        if img:
            p = img["path"]
            full = os.path.join(media_dir or "", p) if not os.path.isabs(p) else p
            if os.path.exists(full):
                fname = os.path.basename(p)
                with open(full, "rb") as f:
                    media_files[fname] = f.read()
                ext = os.path.splitext(fname)[1].lower()
                image_ext[fname] = ext
    # 若计划里引用了 media 但文件缺失：不报错，跳过图片，写进 result 由上层说明

    max_rid = parse_rels_paths(files)
    n_slides = len(plan.get("slides", []))
    # 预留：每张 slide 的 rId、每个 media 的 rId
    pres_new_rels = []
    slide_rids = []
    media_rids = {}   # fname -> rId
    rid = max_rid
    for i in range(n_slides):
        rid += 1
        slide_rids.append("rId%d" % rid)
    for fname in media_files:
        rid += 1
        media_rids[fname] = "rId%d" % rid

    sld_ids = []
    overrides = []
    slide_idx = start_num
    new_slide_count = 0
    for spec in plan.get("slides", []):
        layout = choose_layout(layouts, spec)
        if layout is None:
            layout = layouts[0]
        slide_idx += 1
        new_slide_count += 1
        sname = "slide%d.xml" % slide_idx
        nname = "notesSlide%d.xml" % slide_idx
        sld_ids.append((256 + slide_idx, slide_rids[new_slide_count - 1]))
        overrides.append(("/ppt/slides/" + sname, CT_SLIDE))
        overrides.append(("/ppt/notesSlides/" + nname, CT_NOTES_SLIDE))

        slide_xml, notes_xml = build_slide_xml(layout, spec, media_rids, sw, sh)
        files["ppt/slides/" + sname] = slide_xml.encode("utf-8")
        files["ppt/notesSlides/" + nname] = notes_xml.encode("utf-8")

        # slide 的 rels：布局 + notesSlide + 用到的图片
        slide_rels = [("rId1", RT_LAYOUT, "../slideLayouts/" + os.path.basename(layout["path"]))]
        srid = 1
        img = spec.get("image")
        if img:
            fname = os.path.basename(img["path"])
            if fname in media_rids:
                srid += 1
                slide_rels.append(("rId%d" % srid, RT_IMAGE, "../media/" + fname))
        srid += 1
        notes_rid = "rId%d" % srid
        slide_rels.append((notes_rid, RT_NOTES_SLIDE, "../notesSlides/" + nname))
        files["ppt/slides/_rels/" + sname + ".rels"] = (
            '<?xml version="1.0" encoding="UTF-8" standalone="yes"?>\n'
            '<Relationships xmlns="http://schemas.openxmlformats.org/package/2006/relationships">'
            + "".join('<Relationship Id="%s" Type="%s" Target="%s"/>' % (a, b, esc(c)) for a, b, c in slide_rels)
            + '</Relationships>'
        ).encode("utf-8")

        # notesSlide 的 rels：notesMaster + slide
        notes_rels = (
            '<?xml version="1.0" encoding="UTF-8" standalone="yes"?>\n'
            '<Relationships xmlns="http://schemas.openxmlformats.org/package/2006/relationships">'
            '<Relationship Id="rId1" Type="%s" Target="../notesMasters/notesMaster1.xml"/>'
            '<Relationship Id="rId2" Type="%s" Target="../slides/%s"/>'
            '</Relationships>'
        ) % (RT_NOTES_MASTER, RT_SLIDE, sname)
        files["ppt/notesSlides/_rels/" + nname + ".rels"] = notes_rels.encode("utf-8")

        pres_new_rels.append((slide_rids[new_slide_count - 1], RT_SLIDE, "slides/" + sname))

    for fname, data in media_files.items():
        files["ppt/media/" + fname] = data
        ext = image_ext.get(fname, ".png")
        ct = CT_JPEG if ext in (".jpg", ".jpeg") else CT_PNG
        overrides.append(("/ppt/media/" + fname, ct))
        pres_new_rels.append((media_rids[fname], RT_IMAGE, "media/" + fname))

    # 更新 [Content_Types].xml / presentation.xml / presentation.xml.rels
    files["[Content_Types].xml"] = add_content_type_overrides(files["[Content_Types].xml"], overrides)
    files["ppt/_rels/presentation.xml.rels"] = add_pres_rels(
        files.get("ppt/_rels/presentation.xml.rels", b""), pres_new_rels)
    files["ppt/presentation.xml"] = add_sld_ids(files["ppt/presentation.xml"], existing_sld_ids + sld_ids)

    # 确保 notesSlides 目录存在（最小模板已有 notesMaster 但无 notesSlides 内容类型，已在 overrides 处理）
    if out_path == "-":
        return files
    tmp = out_path + ".tmp"
    with zipfile.ZipFile(tmp, "w", zipfile.ZIP_DEFLATED) as zf:
        for name in sorted(files):
            zf.writestr(name, files[name])
    shutil.move(tmp, out_path)
    return out_path


def list_layouts(template_path):
    """打印模板可用版式（名称 + 下标 + 占位符），供页计划选 layout/kind。"""
    files = read_zip(template_path) if template_path and os.path.exists(template_path) else _fallback_template()
    layouts = discover_layouts(files)
    out = []
    for i, l in enumerate(layouts):
        phs = [("%s" % (p["type"] or "obj")) + (("[%s]" % p["idx"]) if p["idx"] is not None else "")
               for p in l["placeholders"]]
        out.append({"index": i, "name": l["name"], "placeholders": phs})
    print(json.dumps(out, ensure_ascii=False, indent=2))
    return out


def main(argv):
    ap = argparse.ArgumentParser(description="纯标准库学术 PPTX 构建器")
    ap.add_argument("--template", help="模板 .pptx")
    ap.add_argument("--plan", help="页计划 JSON")
    ap.add_argument("--media-dir", default=".", help="图片目录")
    ap.add_argument("--out", help="输出 .pptx")
    ap.add_argument("--keep-existing", action="store_true",
                    help="保留模板中已有幻灯片（编辑/适配起始 deck）；默认重建")
    ap.add_argument("--list-layouts", action="store_true", help="只列出模板可用版式，不构建")
    args = ap.parse_args(argv)
    if args.list_layouts:
        list_layouts(args.template)
        return
    if not args.plan or not args.out:
        ap.error("构建需要 --plan 与 --out（或使用 --list-layouts 查看版式）")
    with open(args.plan, "r", encoding="utf-8") as f:
        plan = json.load(f)
    build(args.template, plan, args.media_dir, args.out, keep_existing=args.keep_existing)
    print("built: %s (%d slides)" % (args.out, len(plan.get("slides", []))))


if __name__ == "__main__":
    main(sys.argv[1:])
````

### scripts/qa_check.py

文件路径：`scripts/qa_check.py` —— 结构/内容/证据自检。

````python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
qa_check.py — 纯标准库的 PPTX 自检：在交付前逐项核对结构完整性与内容安全。

检查项（对应 rubric 的「结果可核验性」「运行稳定性」「异常处理」）：
  1. 结构：zip 内每个 rels 目标都存在；Content_Types 覆盖所有 part；
     sldIdLst 顺序合法；notesSlide 与 slide 双向关系完整。
  2. 内容：占位符文本非空；无残留占位符(lorem/xxxx/click to edit)；
     逐页估算文本是否可能溢出占位符（保守阈值）。
  3. 证据：核对 evidence_map 引用的图/表编号是否在论文文本中出现。
  4. 输出一份 qa_report.json，供 result.json 的 rendering/change_record 引用。

用法：
  python qa_check.py --pptx out.pptx [--evidence evidence_map.json] [--paper paper.txt] [--out qa_report.json]
"""
import argparse
import json
import os
import re
import sys
import zipfile
import xml.etree.ElementTree as ET

NS_A = "http://schemas.openxmlformats.org/drawingml/2006/main"
NS_P = "http://schemas.openxmlformats.org/presentationml/2006/main"
NS_R = "http://schemas.openxmlformats.org/officeDocument/2006/relationships"
NS_PR = "http://schemas.openxmlformats.org/package/2006/relationships"


def q(prefix, tag):
    return "{%s}%s" % ({"a": NS_A, "p": NS_P, "r": NS_R, "pr": NS_PR}[prefix], tag)


def read_zip(path):
    with zipfile.ZipFile(path) as zf:
        return {n: zf.read(n) for n in zf.namelist()}


def check_structure(files):
    issues = []
    # 1) 每个 .rels 的目标都必须存在
    for name in files:
        if not name.endswith(".rels"):
            continue
        # OOXML：X/_rels/Y.rels 的目标相对 X/ 解析；去掉 "_rels" 段得到真实基目录。
        base_dir = os.path.dirname(os.path.dirname(name))
        root = ET.fromstring(files[name])
        for rel in root:
            tgt = rel.get("Target") or ""
            if tgt.startswith(("http://", "https://", "#")):
                continue
            if tgt.startswith("/"):
                p = tgt.lstrip("/")
            else:
                p = os.path.normpath(os.path.join(base_dir, tgt)).replace("\\", "/")
            if p not in files:
                issues.append("dangling rel: %s -> %s" % (name, tgt))
    # 2) Content_Types 覆盖
    ct = files.get("[Content_Types].xml")
    if ct:
        root = ET.fromstring(ct)
        overrides = {o.get("PartName") for o in root if o.tag.endswith("Override")}
        defaults = {d.get("Extension") for d in root if d.tag.endswith("Default")}
        for name in files:
            if name in ("[Content_Types].xml",) or name.endswith(".rels"):
                continue
            pn = "/" + name
            ext = os.path.splitext(name)[1].lstrip(".").lower()
            if pn not in overrides and ext not in defaults:
                issues.append("no Content_Types override: %s" % name)
    # 3) sldIdLst 与 slides 数量一致
    pres = files.get("ppt/presentation.xml")
    if pres:
        root = ET.fromstring(pres)
        slds = root.find(q("p", "sldIdLst"))
        slide_parts = [n for n in files if re.match(r"ppt/slides/slide\d+\.xml$", n)]
        if slds is not None:
            n = len(list(slds))
            if n != len(slide_parts):
                issues.append("sldIdLst has %d ids but %d slide parts" % (n, len(slide_parts)))
        else:
            issues.append("missing sldIdLst")
    return issues


def check_content(files):
    issues = []
    warnings = []
    residual = re.compile(r"(?i)lorem|ipsum|click to edit|单击此处|placeholder|xxxx|\[(?:text|title|content)\]")
    for name in files:
        if not re.match(r"ppt/slides/slide\d+\.xml$", name):
            continue
        root = ET.fromstring(files[name])
        # 收集每个段落文本（按 <a:p>），估算是否可能溢出
        for p in root.iter(q("a", "p")):
            para_text = "".join((t.text or "") for t in p.iter(q("a", "t")))
            if residual.search(para_text):
                issues.append("residual placeholder in %s: %r" % (name, para_text[:40]))
            n = len(para_text)
            # 保守阈值：正文单段 > 200 字符、标题段 > 90 字符 → 提示人工核对渲染
            if n > 200:
                warnings.append("possible overflow (long paragraph %d chars) in %s: %s" % (n, name, para_text[:40]))
    return issues, warnings


def check_evidence(evidence_map, paper_text):
    """核对 evidence_map 引用的图/表编号是否在论文文本中出现（近似）。"""
    issues = []
    if not evidence_map:
        return issues
    if not os.path.exists(evidence_map):
        return ["evidence file missing: %s" % evidence_map]
    with open(evidence_map, "r", encoding="utf-8") as f:
        em = json.load(f)
    paper = ""
    if paper_text and os.path.exists(paper_text):
        with open(paper_text, "r", encoding="utf-8", errors="replace") as f:
            paper = f.read()
    rows = em if isinstance(em, list) else em.get("evidence_map", [])
    for row in rows:
        for src in (row.get("sources") or row.get("evidence") or []):
            ref = src.get("src") or src.get("ref") or ""
            if ref and paper and ref not in paper:
                issues.append("evidence ref not found in paper: %s (page %s)" % (ref, row.get("id", "?")))
    return issues


def main(argv):
    ap = argparse.ArgumentParser()
    ap.add_argument("--pptx", required=True)
    ap.add_argument("--evidence")
    ap.add_argument("--paper")
    ap.add_argument("--out", default="qa_report.json")
    args = ap.parse_args(argv)
    files = read_zip(args.pptx)
    struct = check_structure(files)
    content_issues, content_warns = check_content(files)
    evi = check_evidence(args.evidence, args.paper)
    report = {
        "pptx": args.pptx,
        "parts": len(files),
        "structural_issues": struct,
        "content_issues": content_issues,
        "content_warnings": content_warns,
        "evidence_issues": evi,
        "passed": not (struct or content_issues or evi),
    }
    with open(args.out, "w", encoding="utf-8") as f:
        json.dump(report, f, ensure_ascii=False, indent=2)
    print(json.dumps(report, ensure_ascii=False, indent=2))
    return 0 if report["passed"] else 1


if __name__ == "__main__":
    sys.exit(main(sys.argv[1:]))
````

### scripts/extract_figures.py

文件路径：`scripts/extract_figures.py` —— 从渲染页裁剪图/表。

````python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
extract_figures.py — 从论文 PDF 渲染页中裁剪图/表区域，供 PPT 按页引用。

用法（配合 pdf-render-tool 先渲染每页 PNG）：
  方式 A（按页全页裁剪：常用于表格或跨栏大图）：
    python extract_figures.py --page-png page5.png --crop "0.05,0.10,0.95,0.60" --out figures/fig3.png
  方式 B（按 JSON 清单批量裁剪）：
    python extract_figures.py --manifest figures_manifest.json --out figures/

manifest.json 例：
  [
    {"src":"page5.png", "crop":[0.05,0.10,0.95,0.60], "out":"fig3.png", "label":"Fig. 3"},
    {"src":"page7.png", "crop":[0.05,0.08,0.48,0.90], "out":"fig4.png", "label":"Fig. 4"}
  ]
crop 为 [left, top, right, bottom] 的页比例（0-1）。

依赖：Pillow（PIL）。若不可用则打印错误并返回非 0，由上层按「图表无法提取」降级处理。
"""
import argparse
import json
import os
import sys


def crop_one(src, crop, out, label):
    try:
        from PIL import Image
    except Exception as e:  # noqa: BLE001
        print("ERROR: PIL 不可用，无法裁剪图片：%s" % e)
        return 2
    if not os.path.exists(src):
        print("ERROR: 源图不存在 %s" % src)
        return 1
    im = Image.open(src).convert("RGB")
    w, h = im.size
    l, t, r, b = crop
    box = (int(l * w), int(t * h), int(r * w), int(b * h))
    if box[2] <= box[0] or box[3] <= box[1]:
        print("ERROR: crop 范围非法 %r" % (crop,))
        return 1
    os.makedirs(os.path.dirname(out) if os.path.dirname(out) else ".", exist_ok=True)
    im.crop(box).save(out)
    print("saved %s (%s) from %s %r" % (out, label, src, box))
    return 0


def main(argv):
    ap = argparse.ArgumentParser()
    ap.add_argument("--page-png")
    ap.add_argument("--crop")
    ap.add_argument("--manifest")
    ap.add_argument("--out", default="figures")
    args = ap.parse_args(argv)
    if args.manifest:
        with open(args.manifest, "r", encoding="utf-8") as f:
            items = json.load(f)
        rc = 0
        for it in items:
            out = os.path.join(args.out, it["out"])
            r = crop_one(it["src"], it["crop"], out, it.get("label", ""))
            rc = rc or r
        return rc
    if args.page_png and args.crop:
        crop = [float(x) for x in args.crop.split(",")]
        out = os.path.join(args.out, os.path.splitext(os.path.basename(args.page_png))[0] + ".png")
        return crop_one(args.page_png, crop, out, "")
    print("需要 --manifest 或 (--page-png + --crop)")
    return 1


if __name__ == "__main__":
    sys.exit(main(sys.argv[1:]))
````

### scripts/render_preview.py

文件路径：`scripts/render_preview.py` —— pptx → PDF/PNG 预览。

````python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
render_preview.py — 把 .pptx 渲染成 PDF 与逐页 PNG 预览，供评审与结果核验。

渲染链（按可用性降级）：
  1) LibreOffice headless（office-renderer 常提供）：soffice --headless --convert-to pdf
  2) Windows PowerPoint COM（本脚本可用时）
  3) 都不可用：打印错误，交付「源文件 + 无渲染预览」，并诚实标注 uncertainty。

用法：
  python render_preview.py --pptx out.pptx --outdir preview/ [--dpi 130]
输出：
  preview/out.pdf 与 preview/slide-01.png ... slide-NN.png（若 pdftoppm 可用）
"""
import argparse
import os
import shutil
import subprocess
import sys


def soffice_convert(pptx, outdir):
    for exe in ("soffice", "libreoffice"):
        p = shutil.which(exe)
        if p:
            r = subprocess.run([p, "--headless", "--convert-to", "pdf",
                                "--outdir", outdir, pptx],
                               capture_output=True, text=True, timeout=300)
            pdf = os.path.join(outdir, os.path.splitext(os.path.basename(pptx))[0] + ".pdf")
            if os.path.exists(pdf):
                return pdf
    return None


def powerpoint_convert(pptx, outdir):
    try:
        import win32com.client  # type: ignore
    except Exception:
        return None
    try:
        app = win32com.client.Dispatch("PowerPoint.Application")
        pres = app.Presentations.Open(pptx, True, False, False)
        pdf = os.path.join(outdir, os.path.splitext(os.path.basename(pptx))[0] + ".pdf")
        pres.SaveAs(pdf, 32)
        pres.Close()
        app.Quit()
        if os.path.exists(pdf):
            return pdf
    except Exception:
        return None
    return None


def pdftoppm_png(pdf, outdir, dpi):
    exe = shutil.which("pdftoppm")
    if not exe:
        return []
    prefix = os.path.join(outdir, "slide")
    r = subprocess.run([exe, "-png", "-r", str(dpi), pdf, prefix],
                       capture_output=True, text=True, timeout=300)
    if r.returncode != 0:
        return []
    return sorted(f for f in os.listdir(outdir) if f.startswith("slide-") and f.endswith(".png"))


def main(argv):
    ap = argparse.ArgumentParser()
    ap.add_argument("--pptx", required=True)
    ap.add_argument("--outdir", required=True)
    ap.add_argument("--dpi", default=130)
    args = ap.parse_args(argv)
    os.makedirs(args.outdir, exist_ok=True)
    pdf = soffice_convert(args.pptx, args.outdir)
    engine = "libreoffice"
    if not pdf:
        pdf = powerpoint_convert(args.pptx, args.outdir)
        engine = "powerpoint"
    if not pdf:
        print(json_out({"status": "no_render", "reason": "no soffice and no PowerPoint COM",
                        "pptx": args.pptx}))
        return 1
    pngs = pdftoppm_png(pdf, args.outdir, args.dpi)
    print(json_out({"status": "ok", "engine": engine, "pdf": pdf,
                    "previews": [os.path.join(args.outdir, p) for p in pngs]}))
    return 0


def json_out(obj):
    import json
    return json.dumps(obj, ensure_ascii=False)


if __name__ == "__main__":
    sys.exit(main(sys.argv[1:]))
````

### scripts/make_result.py

文件路径：`scripts/make_result.py` —— 组装 result.json + output_contract 字段兜底。

````python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""从中间产物 + case.json 组装 result.json。

目的：让 result.json 由脚本确定性生成，减少 Agent 手写导致的字段缺失/拼写错误；
并保证 case.json 中 output_contract 声明的字段全部出现在 result.json 里
（未填的以 null 占位，由 Agent 最后核对补值）。纯标准库。
"""
import argparse
import json
import os


def load_json(path, default):
    if path and os.path.exists(path):
        with open(path, "r", encoding="utf-8") as f:
            return json.load(f)
    return default


def contract_field_names(oc):
    """兼容多种 output_contract 写法，返回字段名列表（properties 与 required 取并集）。"""
    if isinstance(oc, dict):
        names = []
        props = oc.get("properties")
        if isinstance(props, dict):
            names.extend(props.keys())
        req = oc.get("required")
        if isinstance(req, list):
            names.extend(r for r in req if isinstance(r, str))
        if names:
            return list(dict.fromkeys(names))  # 去重保序
        return list(oc.keys())
    if isinstance(oc, list):
        out = []
        for it in oc:
            if isinstance(it, dict) and "name" in it:
                out.append(it["name"])
            elif isinstance(it, str):
                out.append(it)
        return out
    return []


def main(argv=None):
    ap = argparse.ArgumentParser(description="组装 result.json（含 output_contract 字段兜底）")
    ap.add_argument("--case", help="case.json 路径")
    ap.add_argument("--plan", help="plan.json 路径")
    ap.add_argument("--evidence", help="evidence_map.json 路径")
    ap.add_argument("--narrative", help="narrative.md 路径")
    ap.add_argument("--qa", help="qa_report.json 路径")
    ap.add_argument("--change", help="change_record.json 路径")
    ap.add_argument("--deck", default="deck.pptx", help="演示文件名")
    ap.add_argument("--preview-dir", default="preview", help="预览目录")
    ap.add_argument("--figures-dir", default="figures", help="图/表裁剪目录")
    ap.add_argument("--status", default="success", choices=["success", "partial", "failed"])
    ap.add_argument("--uncertainty", action="append", default=[], help="可多次：--uncertainty '说明'")
    ap.add_argument("--out", required=True, help="输出 result.json")
    args = ap.parse_args(argv)

    case = load_json(args.case, {})
    case_id = case.get("case_id") or case.get("id") or case.get("caseId") or "unknown"
    output_contract = case.get("output_contract", {}) or {}
    cons = case.get("constraints") or {}
    paper = case.get("paper") or case.get("paper_path") or case.get("material") or case.get("document") or ""
    template = case.get("template") or case.get("template_path") or case.get("deck") or ""

    plan = load_json(args.plan, {})
    evidence = load_json(args.evidence, [])
    qa = load_json(args.qa, {})
    change = load_json(args.change, [])

    def files_in(d):
        if os.path.isdir(d):
            return sorted(os.path.join(d, f) for f in os.listdir(d)
                          if os.path.isfile(os.path.join(d, f)))
        return []

    previews = [f for f in files_in(args.preview_dir) if f.lower().endswith(".png")]
    preview_pdf = next((f for f in files_in(args.preview_dir) if f.lower().endswith(".pdf")), "")
    figures = files_in(args.figures_dir)
    paper_txt = [f for f in files_in(".") if f.endswith(".txt")]

    pages = []
    for s in plan.get("slides", []):
        pages.append({
            "id": s.get("id"),
            "claim": s.get("title"),
            "kind": s.get("kind") or s.get("layout"),
            "bullets": [b.get("text") for b in s.get("bullets", []) if isinstance(b, dict)],
            "figures": [s.get("image", {}).get("caption")] if isinstance(s.get("image"), dict) and s["image"].get("caption") else [],
            "notes": s.get("notes", []),
        })

    result = {
        "case_id": case_id,
        "status": args.status,
        "input": {
            "paper": paper,
            "template": template,
            "audience": cons.get("audience", case.get("audience", "")),
            "time": cons.get("time", case.get("time", "")),
            "max_slides": cons.get("max_slides", case.get("max_slides", "")),
        },
        "presentation": {
            "file": args.deck,
            "preview_pdf": preview_pdf,
            "previews": previews,
            "pages": pages,
        },
        "evidence_map": evidence,
        "narrative": args.narrative or "narrative.md",
        "rendering": {
            "engine": qa.get("render_engine", ""),
            "template": template,
            "fonts": [],
            "qa_report": args.qa or "qa_report.json",
            "qa_passed": qa.get("passed"),
        },
        "sources": [x for x in paper_txt + figures if x],
        "uncertainty": args.uncertainty,
        "change_record": change,
    }

    # output_contract 兜底：保证每个声明字段都出现（未填以 null 占位，Agent 最后核对）
    missing_contract = []
    for name in contract_field_names(output_contract):
        if name not in result:
            result[name] = None
            missing_contract.append(name)
    if missing_contract:
        print("contract fields unfilled (agent must fill): %s" % ", ".join(missing_contract))

    with open(args.out, "w", encoding="utf-8") as f:
        json.dump(result, f, ensure_ascii=False, indent=2)
    print("written: %s (case_id=%s, slides=%d)" % (args.out, case_id, len(pages)))
    return 0


if __name__ == "__main__":
    import sys
    sys.exit(main())
````

---

## 3. 参考资源

### references/plan_template.json

文件路径：`references/plan_template.json`

````json
{
  "_comment": "页计划模板（示例，供复用）。kind 可选 title|section|content|two_content|title_only|blank；layout 可写版式名或下标；image.path 相对 --media-dir；evidence 用于证据映射。",
  "title": "演示标题",
  "slides": [
    {
      "id": "s1",
      "kind": "title",
      "title": "论文题目或汇报标题",
      "subtitle": "作者 · 会议/期刊 年份",
      "notes": ["开场：一句话点明论文解决什么问题。"]
    },
    {
      "id": "s2",
      "kind": "content",
      "title": "本页主张（一句话，可讲）",
      "bullets": [
        {"text": "要点 1：数值/单位/方法名与论文逐字一致", "level": 0},
        {"text": "支撑细节", "level": 1}
      ],
      "evidence": [{"src": "Fig. 3", "loc": "§4.1", "quote": "原文短句", "page": 5}],
      "notes": ["过渡语：上页→本页。", "强调点：哪个数字/图最该讲。", "被问时：补充显著性/样本量/条件。"]
    },
    {
      "id": "s3",
      "kind": "content",
      "title": "带图的结果页",
      "bullets": [{"text": "解释图的关键结论", "level": 0}],
      "image": {"path": "figures/fig3.png", "alt": "Fig. 3 结果", "caption": "Fig. 3: 论文原图注"},
      "evidence": [{"src": "Fig. 3", "loc": "§4.2", "page": 7}],
      "notes": ["指图讲解，说明横纵坐标与单位。"]
    }
  ]
}
````

### references/evidence_map_template.json

文件路径：`references/evidence_map_template.json`

````json
{
  "_comment": "页级证据映射模板（示例，供复用）。kind: figure|table|section|data|quote；src 必须是论文中存在的图/表/章节编号；quote 抄原文短句；loc 给章节与页码。",
  "case_id": "示例，运行时替换",
  "evidence_map": [
    {
      "page_id": "s2",
      "claim": "本页主张",
      "sources": [
        {"kind": "figure", "src": "Fig. 3", "loc": "§4.1", "page": 5, "quote": "原文关键句"}
      ]
    }
  ]
}
````

### references/change_record_template.json

文件路径：`references/change_record_template.json`

````json
[
  {"time": "2026-12-16T00:00:00Z", "action": "init", "reason": "开始处理", "affected_pages": []},
  {"time": "2026-12-16T00:00:00Z", "action": "build", "reason": "生成 deck.pptx", "affected_pages": "all"},
  {"time": "2026-12-16T00:00:00Z", "action": "qa", "reason": "qa_check 通过 / 修复问题", "affected_pages": []}
]
````

### references/notesMaster1.xml

文件路径：`references/notesMaster1.xml`（真实 PowerPoint 备注母版结构，模板缺备注母版时注入）。

````xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<p:notesMaster xmlns:a="http://schemas.openxmlformats.org/drawingml/2006/main" xmlns:r="http://schemas.openxmlformats.org/officeDocument/2006/relationships" xmlns:p="http://schemas.openxmlformats.org/presentationml/2006/main"><p:cSld><p:bg><p:bgRef idx="1001"><a:schemeClr val="bg1"/></p:bgRef></p:bg><p:spTree><p:nvGrpSpPr><p:cNvPr id="1" name=""/><p:cNvGrpSpPr/><p:nvPr/></p:nvGrpSpPr><p:grpSpPr><a:xfrm><a:off x="0" y="0"/><a:ext cx="0" cy="0"/><a:chOff x="0" y="0"/><a:chExt cx="0" cy="0"/></a:xfrm></p:grpSpPr><p:sp><p:nvSpPr><p:cNvPr id="2" name="页眉占位符 1"/><p:cNvSpPr><a:spLocks noGrp="1"/></p:cNvSpPr><p:nvPr><p:ph type="hdr" sz="quarter"/></p:nvPr></p:nvSpPr><p:spPr><a:xfrm><a:off x="0" y="0"/><a:ext cx="2971800" cy="458788"/></a:xfrm><a:prstGeom prst="rect"><a:avLst/></a:prstGeom></p:spPr><p:txBody><a:bodyPr vert="horz" lIns="91440" tIns="45720" rIns="91440" bIns="45720" rtlCol="0"/><a:lstStyle><a:lvl1pPr algn="l"><a:defRPr sz="1200"/></a:lvl1pPr></a:lstStyle><a:p><a:endParaRPr lang="zh-CN" altLang="en-US"/></a:p></p:txBody></p:sp><p:sp><p:nvSpPr><p:cNvPr id="3" name="日期占位符 2"/><p:cNvSpPr><a:spLocks noGrp="1"/></p:cNvSpPr><p:nvPr><p:ph type="dt" idx="1"/></p:nvPr></p:nvSpPr><p:spPr><a:xfrm><a:off x="3884613" y="0"/><a:ext cx="2971800" cy="458788"/></a:xfrm><a:prstGeom prst="rect"><a:avLst/></a:prstGeom></p:spPr><p:txBody><a:bodyPr vert="horz" lIns="91440" tIns="45720" rIns="91440" bIns="45720" rtlCol="0"/><a:lstStyle><a:lvl1pPr algn="r"><a:defRPr sz="1200"/></a:lvl1pPr></a:lstStyle><a:p><a:fld id="{996B5572-16A0-4DC8-BB0C-F8B368D17B0B}" type="datetimeFigureOut"><a:rPr lang="zh-CN" altLang="en-US" smtClean="0"/><a:t>2026/12/16</a:t></a:fld><a:endParaRPr lang="zh-CN" altLang="en-US"/></a:p></p:txBody></p:sp><p:sp><p:nvSpPr><p:cNvPr id="4" name="幻灯片图像占位符 3"/><p:cNvSpPr><a:spLocks noGrp="1" noRot="1" noChangeAspect="1"/></p:cNvSpPr><p:nvPr><p:ph type="sldImg" idx="2"/></p:nvPr></p:nvSpPr><p:spPr><a:xfrm><a:off x="685800" y="1143000"/><a:ext cx="5486400" cy="3086100"/></a:xfrm><a:prstGeom prst="rect"><a:avLst/></a:prstGeom><a:noFill/><a:ln w="12700"><a:solidFill><a:prstClr val="black"/></a:solidFill></a:ln></p:spPr><p:txBody><a:bodyPr vert="horz" lIns="91440" tIns="45720" rIns="91440" bIns="45720" rtlCol="0" anchor="ctr"/><a:lstStyle/><a:p><a:endParaRPr lang="zh-CN" altLang="en-US"/></a:p></p:txBody></p:sp><p:sp><p:nvSpPr><p:cNvPr id="5" name="备注占位符 4"/><p:cNvSpPr><a:spLocks noGrp="1"/></p:cNvSpPr><p:nvPr><p:ph type="body" sz="quarter" idx="3"/></p:nvPr></p:nvSpPr><p:spPr><a:xfrm><a:off x="685800" y="4400550"/><a:ext cx="5486400" cy="3600450"/></a:xfrm><a:prstGeom prst="rect"><a:avLst/></a:prstGeom></p:spPr><p:txBody><a:bodyPr vert="horz" lIns="91440" tIns="45720" rIns="91440" bIns="45720" rtlCol="0"/><a:lstStyle/><a:p><a:pPr lvl="0"/><a:r><a:rPr lang="zh-CN" altLang="en-US"/><a:t>单击此处编辑母版文本样式</a:t></a:r></a:p><a:p><a:pPr lvl="1"/><a:r><a:rPr lang="zh-CN" altLang="en-US"/><a:t>二级</a:t></a:r></a:p><a:p><a:pPr lvl="2"/><a:r><a:rPr lang="zh-CN" altLang="en-US"/><a:t>三级</a:t></a:r></a:p><a:p><a:pPr lvl="3"/><a:r><a:rPr lang="zh-CN" altLang="en-US"/><a:t>四级</a:t></a:r></a:p><a:p><a:pPr lvl="4"/><a:r><a:rPr lang="zh-CN" altLang="en-US"/><a:t>五级</a:t></a:r></a:p></p:txBody></p:sp><p:sp><p:nvSpPr><p:cNvPr id="6" name="页脚占位符 5"/><p:cNvSpPr><a:spLocks noGrp="1"/></p:cNvSpPr><p:nvPr><p:ph type="ftr" sz="quarter" idx="4"/></p:nvPr></p:nvSpPr><p:spPr><a:xfrm><a:off x="0" y="8685213"/><a:ext cx="2971800" cy="458787"/></a:xfrm><a:prstGeom prst="rect"><a:avLst/></a:prstGeom></p:spPr><p:txBody><a:bodyPr vert="horz" lIns="91440" tIns="45720" rIns="91440" bIns="45720" rtlCol="0" anchor="b"/><a:lstStyle><a:lvl1pPr algn="l"><a:defRPr sz="1200"/></a:lvl1pPr></a:lstStyle><a:p><a:endParaRPr lang="zh-CN" altLang="en-US"/></a:p></p:txBody></p:sp><p:sp><p:nvSpPr><p:cNvPr id="7" name="灯片编号占位符 6"/><p:cNvSpPr><a:spLocks noGrp="1"/></p:cNvSpPr><p:nvPr><p:ph type="sldNum" sz="quarter" idx="5"/></p:nvPr></p:nvSpPr><p:spPr><a:xfrm><a:off x="3884613" y="8685213"/><a:ext cx="2971800" cy="458787"/></a:xfrm><a:prstGeom prst="rect"><a:avLst/></a:prstGeom></p:spPr><p:txBody><a:bodyPr vert="horz" lIns="91440" tIns="45720" rIns="91440" bIns="45720" rtlCol="0" anchor="b"/><a:lstStyle><a:lvl1pPr algn="r"><a:defRPr sz="1200"/></a:lvl1pPr></a:lstStyle><a:p><a:fld id="{6F1230CA-6686-4876-9823-AFD19D4B1022}" type="slidenum"><a:rPr lang="zh-CN" altLang="en-US" smtClean="0"/><a:t>‹#›</a:t></a:fld><a:endParaRPr lang="zh-CN" altLang="en-US"/></a:p></p:txBody></p:sp></p:spTree><p:extLst><p:ext uri="{BB962C8B-B14F-4D97-AF65-F5344CB8AC3E}"><p14:creationId xmlns:p14="http://schemas.microsoft.com/office/powerpoint/2010/main" val="2668381711"/></p:ext></p:extLst></p:cSld><p:clrMap bg1="lt1" tx1="dk1" bg2="lt2" tx2="dk2" accent1="accent1" accent2="accent2" accent3="accent3" accent4="accent4" accent5="accent5" accent6="accent6" hlink="hlink" folHlink="folHlink"/><p:notesStyle><a:lvl1pPr marL="0" algn="l" defTabSz="914400" rtl="0" eaLnBrk="1" latinLnBrk="0" hangingPunct="1"><a:defRPr sz="1200" kern="1200"><a:solidFill><a:schemeClr val="tx1"/></a:solidFill><a:latin typeface="+mn-lt"/><a:ea typeface="+mn-ea"/><a:cs typeface="+mn-cs"/></a:defRPr></a:lvl1pPr><a:lvl2pPr marL="457200" algn="l" defTabSz="914400" rtl="0" eaLnBrk="1" latinLnBrk="0" hangingPunct="1"><a:defRPr sz="1200" kern="1200"><a:solidFill><a:schemeClr val="tx1"/></a:solidFill><a:latin typeface="+mn-lt"/><a:ea typeface="+mn-ea"/><a:cs typeface="+mn-cs"/></a:defRPr></a:lvl2pPr><a:lvl3pPr marL="914400" algn="l" defTabSz="914400" rtl="0" eaLnBrk="1" latinLnBrk="0" hangingPunct="1"><a:defRPr sz="1200" kern="1200"><a:solidFill><a:schemeClr val="tx1"/></a:solidFill><a:latin typeface="+mn-lt"/><a:ea typeface="+mn-ea"/><a:cs typeface="+mn-cs"/></a:defRPr></a:lvl3pPr><a:lvl4pPr marL="1371600" algn="l" defTabSz="914400" rtl="0" eaLnBrk="1" latinLnBrk="0" hangingPunct="1"><a:defRPr sz="1200" kern="1200"><a:solidFill><a:schemeClr val="tx1"/></a:solidFill><a:latin typeface="+mn-lt"/><a:ea typeface="+mn-ea"/><a:cs typeface="+mn-cs"/></a:defRPr></a:lvl4pPr><a:lvl5pPr marL="1828800" algn="l" defTabSz="914400" rtl="0" eaLnBrk="1" latinLnBrk="0" hangingPunct="1"><a:defRPr sz="1200" kern="1200"><a:solidFill><a:schemeClr val="tx1"/></a:solidFill><a:latin typeface="+mn-lt"/><a:ea typeface="+mn-ea"/><a:cs typeface="+mn-cs"/></a:defRPr></a:lvl5pPr><a:lvl6pPr marL="2286000" algn="l" defTabSz="914400" rtl="0" eaLnBrk="1" latinLnBrk="0" hangingPunct="1"><a:defRPr sz="1200" kern="1200"><a:solidFill><a:schemeClr val="tx1"/></a:solidFill><a:latin typeface="+mn-lt"/><a:ea typeface="+mn-ea"/><a:cs typeface="+mn-cs"/></a:defRPr></a:lvl6pPr><a:lvl7pPr marL="2743200" algn="l" defTabSz="914400" rtl="0" eaLnBrk="1" latinLnBrk="0" hangingPunct="1"><a:defRPr sz="1200" kern="1200"><a:solidFill><a:schemeClr val="tx1"/></a:solidFill><a:latin typeface="+mn-lt"/><a:ea typeface="+mn-ea"/><a:cs typeface="+mn-cs"/></a:defRPr></a:lvl7pPr><a:lvl8pPr marL="3200400" algn="l" defTabSz="914400" rtl="0" eaLnBrk="1" latinLnBrk="0" hangingPunct="1"><a:defRPr sz="1200" kern="1200"><a:solidFill><a:schemeClr val="tx1"/></a:solidFill><a:latin typeface="+mn-lt"/><a:ea typeface="+mn-ea"/><a:cs typeface="+mn-cs"/></a:defRPr></a:lvl8pPr><a:lvl9pPr marL="3657600" algn="l" defTabSz="914400" rtl="0" eaLnBrk="1" latinLnBrk="0" hangingPunct="1"><a:defRPr sz="1200" kern="1200"><a:solidFill><a:schemeClr val="tx1"/></a:solidFill><a:latin typeface="+mn-lt"/><a:ea typeface="+mn-ea"/><a:cs typeface="+mn-cs"/></a:defRPr></a:lvl9pPr></p:notesStyle></p:notesMaster>
````

### references/fallback_template.txt

文件路径：`references/fallback_template.txt`（真实 PowerPoint 16:9 空白模板的 base64 文本；`build_pptx.py` 在无模板/模板损坏时解码使用）。

````text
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ACiiigAooooAKKKKACiiigDl9b8FSax4cTSH1a5mHntLJc3arI7qzOdh2hRgbgoxyAo5yM1z2l/C6+0XxdZa4+vrNbWpd3gkhKLtKMm1cNhAA27jjgjHIK+k1Qi0Sytp9SuLeBLe51EhrmeNRukYIEVjkEEhVUDIxxQBA3izREgjmbWLAQykhJTdJtYjbkA5wfvL/wB9D1rWrzy7+COi3lnZ2z32oJHagpEIzCgClYwVIEe0jMSNjH3smvQ6ACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACis/UtFh1SSN5XkUoCBsx3x6g56VWj8LWsaKolnKqWI3OCeTnGcZGD6epoA2aKp6fpkenNMY3kfzWDHe2QMDHA7DirlABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFVbTT47OaaVZJnaVtzeZKzAduATx0oAtUUUUAf/9lQSwMEFAAGAAgAAAAhAKNkI2uNAQAAMgMAABEAAABwcHQvcHJlc1Byb3BzLnhtbKzSUW/bIBAA4PdJ+w8W7wQwNo6tOJUdHGnSHqaq/QHIxgmaMQhI26nqfx9z0irdNKma9nQgdMd3cJubJz0lD9J5ZeYakBUGiZx7M6j5UIP7uz1cg8QHMQ9iMrOswQ/pwc3286eNrayTXs5BhJj6zSWx0OwrUYNjCLZCyPdHqYVfGSvneDYap0WIW3dAgxOP8QI9oRRjhrRQM7jku4/km3FUveSmP+kIOBdxclok/qisf61mP1Ltuo93pG1sUj6Frz5cVsnJqRo8dwXbdWXWQIbpDmYkS2Fbdi1knNACY4KbtHj5lU2yalC+F274osVBdoMKXATxiiPZHzyteme8GcOqN/rSJ7LmUTpr1NIqwZf3ehBTDTBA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
````

---

## 4. SUBMISSION.md（提交说明）

文件路径：`SUBMISSION.md`

````markdown
# 论文转学术 PPT —— 提交说明

## 一、好任务：这道题解决什么真实问题

学术论文是连续的叙述（一个问题、一套方法、若干证据、一段讨论，读者可来回翻页），而学术 PPT 是页级离散表达（一页一主张，主张背后挂论文的图/表/结论，且要在给定模板里排得下、讲得通、打开就能放映）。这两者的转换不是"把段落切成行"，而是一次结构重写。

通用 Agent/工具最常见的失败不是"生成不出幻灯片"，而是生成"看起来像 PPT、却进不了真实科研流程"的产物：段落按顺序贴页、主线丢失；图号与正文引用错位；示意图被当实验数据、数值单位被搬运中改写；长句溢出或被自动缩到看不清；模板标题/页脚/配色被覆盖；讲解备注缺失或只是复述页面文字；换机打开字体被替换、版面崩坏。

本作品针对这条"论文 → 可讲、可核验、可编辑的学术 PPT"链路，交付一个可被 Agent 调用的 Skill：纯标准库构建、不依赖 python-pptx/pip、不联网，在组织方固定案例与给定模板上真实运行。

## 二、好作品：Skill 怎么用，关键流程、输入输出

**用法**：把 `SKILL.md` 及 `scripts/`、`references/` 作为 Skill 加载；运行时读取 `/input/case.json` + `/input/task.md` + 论文 PDF + 模板 .pptx，按十步流程产出 `/app/output/`。

**关键流程**（详见 SKILL.md）：
1. 读 case.json（论文/模板路径、听众/时长/页数、`output_contract` 字段）并探测环境；
2. 解析论文：pdftotext 提文本（保留页码）+ pdf-render 出页图 + OCR 兜底，识别章节/图/表/公式/数值单位，区分示意图 vs 实验数据、本文 vs 他人结果；
3. 解析模板：版式名 + 占位符 type/idx + 主题字体配色 + 备注母版；
4. 主线提取：问题/方法/结果/限制结论四要素，区分主结论与支撑细节，产出 `narrative.md`；
5. 页结构设计：一页一主张、要点 ≤5 条、信息分层、页序可讲，产出 `plan.json`；
6. 页级证据映射：每页 → 图/表/章节/页码 + 原文引用，产出 `evidence_map.json`；
7. 讲解备注：过渡/强调/补充证据/限制，与页面文字分离，不重复；
8. 纯标准库构建 .pptx：复制模板 zip（母版/版式/主题逐字节保留），只写占位符 `type/idx`、不写 `xfrm` 让几何字号继承版式，手写 slide/notesSlide/media 的 rels、Content_Types、sldIdLst；模板缺备注母版时自动补（含独立主题）；
9. 渲染预览：soffice/PowerPoint → PDF，pdftoppm → 逐页 PNG；
10. 自检 QA + 用 `make_result.py` 确定性组装 `result.json`（case_id + 状态 + 主结果 + 证据 + 来源 + 不确定性 + 变更记录），并保证 `output_contract` 字段全部出现、由 Agent 核对补值。

**输入**：论文 PDF、模板 .pptx、case.json（听众/时长/页数上限）。
**输出**：可编辑 .pptx + PDF/PNG 预览 + plan.json + evidence_map.json + narrative.md + qa_report.json + change_record.json + result.json。

**适用条件**：任何需要把论文/研究材料做成可讲学术演示的场景（组会、会议、开题、答辩、评审）。**边界**：不评估论文科学正确性，不美化科研绘图，不润色学术写作；只保证转换不改写事实、可回溯、可复跑。

## 三、好效果：对比与效果

**相对基础 Agent 的增益**（本 Skill 与"只给任务书的基础 Agent"在同一论文、同一模板、同一页数上限下对照）：
1. **能真正产出可打开可编辑的 .pptx**：目标评测沙箱无 python-pptx、无 pip。基础 Agent 常因 `import pptx` 失败而产不出交付物；本 Skill 用纯标准库（zipfile + xml）复制模板、只写占位符继承版式，本地经 PowerPoint 16.0 打开验证、可导出 PDF、逐页可编辑。
2. **主线而非段落搬运**：显式的问题/方法/结果/限制四要素骨架 + "一页一主张"，避免按章节平铺。
3. **证据可回溯**：每页带 `evidence`，`evidence_map.json` 逐页定位图/表/章节/页码/原文，`qa_check.py` 自动核对图号存在性，杜绝"讲第三页引用不存在的图"。
4. **备注与页面分离**：备注写过渡/强调/补充证据/限制，不复述页面文字。
5. **模板合规**：复制模板 zip 逐字节保留母版/版式/主题，只继承不覆盖；占位符不足时降级显式排版并记录。
6. **可复核**：源文件 + PDF/PNG 预览 + 字体/模板/软件版本记录 + 变更记录，他人可复跑出同一版式。

**效率**：端到端由脚本确定性地完成排版与结构登记，人工只需修正叙事与少量版面；QA 自动查悬空 rels、Content_Types、残留占位符、证据编号。

**方法创新（相对通用 PPT 生成工具/手工排版）**：①论文图表定位 + 页级引用；②按模板占位符约束排版（占位符继承版式几何与字号，而非显式写死文本框）；③讲解备注与页面内容分离生成。三者均由确定性脚本 + 结构化中间产物（plan.json / evidence_map.json）承载，可独立验证、持续改进。

## 四、复现步骤（他人/Agent 可独立使用）

```bash
# 1) 读 case.json，取论文/模板/约束/output_contract
# 2) 解析论文文本与页图
pdftotext -layout paper.pdf paper.txt
# 3) 主线提取 → narrative.md，页结构 → plan.json，证据 → evidence_map.json
# 4) 构建（纯标准库）
python scripts/build_pptx.py --template template.pptx --plan plan.json --media-dir . --out deck.pptx
# 5) 渲染预览
python scripts/render_preview.py --pptx deck.pptx --outdir preview
# 6) 自检
python scripts/qa_check.py --pptx deck.pptx --evidence evidence_map.json --paper paper.txt --out qa_report.json
# 7) 组装 result.json（含 case_id + output_contract 字段 + status/uncertainty/change_record）
python scripts/make_result.py --case case.json --plan plan.json --evidence evidence_map.json \
  --qa qa_report.json --change change_record.json --deck deck.pptx --preview-dir preview \
  --status success --out result.json
```

## 五、失败处理与自查

见 SKILL.md 第 5 节（失败模式表）与第 6 节（质量自检清单）。核心原则：材料缺失/无法判断/运行失败分别说明；不编造缺失软件状态或科研数据；partial 结果标注 limits；模板/字体/渲染的替换全部写入 change_record。
````

---

## 5. GITHUB_URL.txt

文件路径：`GITHUB_URL.txt`（两行：仓库链接 + 本作品文件名）

```text
https://github.com/lx333444/bohrium-challenges-playground-round2
challenge-ppt-c7b80f0d-论文转学术PPT_SKILL_v1.md
```
