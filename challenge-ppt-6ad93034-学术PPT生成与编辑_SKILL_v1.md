# 学术 PPT 生成与编辑 — 自包含 Skill（challenge-ppt-6ad93034）

> 本文件是本题作品的**唯一自包含单文件**。按下方目录结构还原即可得到完整可安装 Skill：

```text
<skill-root>/
  SKILL.md                          # Skill 本体（frontmatter + 指令）
  references/
    deck-plan-schema.md             # 页计划 JSON schema
    extraction-protocol.md          # 事实提取协议（严格提示词）
    template-rules.md               # 字体/配色/层级/溢出阈值
  scripts/
    build_deck.py                   # 确定性 pptx 构建器（纯标准库）
    render_check.py                 # 渲染校验 + 版本快照 + 逐页 diff
    replot_figure.py                # 从论文明确数据重绘图表（不造数）
  assets/
    sample_deck_plan.json           # 最小示例
```

评分定位：正确性（数字逐字+证据定位）、可核验（证据映射/渲染校验/版本 diff）、模板约束与导出不塌版、异常处理、可复跑。

---

## 一、SKILL.md（保存为 `<skill-root>/SKILL.md`）
---
name: academic-deck
description: >
  Generate and iteratively edit an editable academic presentation (.pptx) from a
  research paper or research materials. Use when the task asks to turn a paper into
  slides, plan page order and per-page claims, fill a master/layout template, add
  speaker notes, insert or reference figures, or verify export rendering — with
  per-page evidence mapping and versioned, reproducible output. Do not use for
  literature-review writing, data-visualization algorithm design, or prose polishing
  alone.
---

# Academic Deck — 学术 PPT 生成与编辑

把一个真实的科研材料（论文 PDF、数据表、既有 deck）组织成**结构清楚、证据可追溯、可编辑、符合模板**的学术汇报稿。核心不是「把段落塞进文本框」，而是**取舍与重排**：每页承担一个叙事角色、只放一个主张，且每个数字/图表/引用都能回到原文。

## 1. 何时使用 / 何时不用

**使用**：任务要求「论文 → 汇报稿 / 组会 / 开题 / 答辩 / 评审 PPT」，或要求按模板生成、按指示改页、插图、写讲稿备注、检查导出渲染。

**不使用**：仅文献综述与精读；仅科研绘图算法本身；仅文字润色；开发 PPT 软件本身。这些场景本 Skill 不覆盖，直接说明即可。

## 2. 正确性铁律（不可违反）

1. **逐字引用**：页面上的数字、单位、统计量、化学式、引文编号、图注、表注，一律从源材料**逐字复制**；禁止按印象取整、改写、换算后不经标注、或「补一个像样的数」。
2. **定位必填**：每页每条主张都带 `evidence`（定位 `locator` + 逐字 `quote` + `kind`）。没有原文依据的内容不要写。
3. **缺失即标注**：论文缺图、位图无法取数、数值查不到、模板槽位不够、字体缺失时，明确记录为 `UNKNOWN` / `uncertain` / `missing`，**绝不伪造**，也绝不假装已渲染。
4. **可复跑**：所有产物由确定性脚本生成，脚本读同一份 `deck_plan.json` 必得同一份 pptx；任何手工改动都要落回 `deck_plan.json` 并留版本。
5. **图不编造**：只能引用原图（从 PDF 提取的栅格）或从论文中明确给出的数据重绘；禁止凭空生成曲线/示意占位图。重绘与引用原图在每张图处标明。

## 3. 工作流（6 阶段）

预算意识：本任务运行预算有限（约 64 次模型请求 / 900 秒 / 单次响应 16384 token）。**只有阶段 0 与阶段 2 需要模型判断，其余全部走确定性脚本**，且阶段 2 尽量一次成型，总模型请求控制在约 3–6 次。

路径约定：本 Skill 安装目录记为 `<skill_dir>`（平台通常为 `/skills/weekly-skill`；不确定时，用「包含本 SKILL.md 的目录」定位）。脚本一律用 `python <skill_dir>/scripts/<name>.py` 调用，工作目录用 `/app/work`，最终交付目录用 `/app/output`。

### 阶段 0 — 读输入与契约（1 次模型请求）
1. 读 `/input/case.json`（如不存在则读 `/input/` 下的任务说明）与 `task.md`。
2. 记录：`case_id`、论文/材料路径、受众（导师/评审/同行）、时长、**页数上限**、模板/起始 deck 路径、`output_contract`（结果字段要求）。
3. 记录 `/app/output` 与 `/app/work` 路径；所有中间件放 `/app/work`，最终交付物放 `/app/output`。

### 阶段 1 — 提取源文本与素材（脚本，不耗模型请求）
工具↔二进制映射（脚本用二进制；若二进制不在 PATH，改用对应 harness 工具并把结果落到同样路径）：
`pdf-text-tool`→`pdftotext`；`pdf-render-tool`→`pdftoppm`；`office-renderer`→`soffice`；`font-discovery`→`fc-list`/`pdffonts`。

1. 论文 PDF：用 pdf-text-tool（`pdftotext -layout`）抽全文到 `/app/work/source.txt`；用 pdf-render-tool（`pdftoppm`）把 PDF 逐页渲染成 PNG 供看图。
2. 若提供的是 word/markdown/数据表，直接读文本；若 PDF 无文本层（扫描件），用 ocr-tool。
3. 记录可用图表清单：图/表编号、所在页、是矢量还是位图（决定能否重绘）。
4. 若有模板/起始 deck（`.pptx`），先 `unzip -l` 或用 office-renderer 转 PDF 看其母版/版式/字体/配色/页脚，得到模板规格。

### 阶段 2 — 生成 deck_plan.json（唯一的核心判断，1–3 次模型请求）
按 `references/extraction-protocol.md` 的严格提示词，产出结构化页计划，写入 `/app/work/deck_plan.json`。要点：
- 主线 = 研究问题 → 方法（压缩到几条）→ 关键结果（一图/一表一页）→ 局限 → 结论；**按论文类型微调**：实验类强调方法-结果-局限，综述类按「主题/争议/共识」组织，理论类按「定义-定理-证明思路-推论」组织。
- **一页一个主张**；每页 `role` 明确（title/section/research_question/methods/results/limitations/conclusion 等）。
- 每页 `bullets` ≤ 6 条、每条 ≤ 约 12 词（否则必然溢出）；数字逐字；图表编号与原文一致。
- 每页 `notes` = 演讲备注；每页 `evidence` = 定位 + 逐字引用。
- 页数遵守 case 的上限；受众决定详略与术语。
- schema 见 `references/deck-plan-schema.md`，示例见 `assets/sample_deck_plan.json`。
- **`deck_plan.json` 同时就是页级金标准**：它定义每页期望出现的文本与数字，阶段 4 用它比对渲染结果。
- 写完后**立即校验 JSON**（`python -c "import json,sys; json.load(open('/app/work/deck_plan.json', encoding='utf-8-sig'))"`），通过再交给阶段 3；无效就修到合法为止。

### 阶段 3 — 构建 pptx（脚本）
```bash
python <skill_dir>/scripts/build_deck.py \
  --plan /app/work/deck_plan.json --out /app/work/deck_v1.pptx \
  [--template <case模板.pptx>] [--mode replace|extend] [--media-dir /app/work]
```
- 无模板：内置 16:9 母版/版式/主题从零生成。
- 有模板：复用其 slideMaster/slideLayout/theme/media，保留字体/配色/页脚。
- **模式选择**：case 只给「模板视觉规格、要按论文产出全新 deck」→ `--mode replace`（丢弃模板旧内容页，保留母版/版式/主题，按 deck_plan 重建，页数可控）；case 给「起始 deck 且要求保留既有页、在其上补充」→ `--mode extend`（保留既有页，追加新页）。默认取 `replace` 以避免超过页数上限。
- 产出 `deck_v1.pptx`（可编辑）+ `deck_v1.evidence.json`（页级证据映射）+ `deck_v1.build_report.json`（页数/角色/渲染数字清单）。

### 阶段 4 — 渲染校验（脚本）
```bash
python <skill_dir>/scripts/render_check.py \
  --pptx /app/work/deck_v1.pptx --plan /app/work/deck_plan.json \
  --out-dir /app/work/render --version-dir /app/work/versions \
  --source-text /app/work/source.txt --note "v1 初稿"
```
（`--source-text` 只要存在就传入，用于核对页上数字是否出现在源文本；无源文本时可省略。）
该脚本用 LibreOffice 导出 PDF、pdftoppm 导出逐页 PNG、pdftotext 比对**渲染文本与期望文本**（检出被裁切/溢出）、`-bbox` 查越界、可选 `pdffonts` 查字体；并把本轮快照写入 `versions/v<N>/`，相对上一版写逐页 diff 到 `change_log.json`。产物 `render/render_check.json`。

### 阶段 5 — 迭代修复（脚本为主，最多 1–2 次模型请求）
若 `render_check.json` 报 `missing_text`（溢出/裁切）或 `overflow`：
1. 优先用规则修复：超长 bullets 拆分/删词、缩小字号一档（按 `references/template-rules.md` 的层级）、图移下页。
2. 更新 `deck_plan.json` → 重跑阶段 3 → 重跑阶段 4，直到 `missing_text` 与 `overflow` 清空，或明确记录「已知限制」。
3. 版本递增：每次重跑自动落 `v1/v2/v3…`，`change_log.json` 记录「改了什么、为什么改」。

### 阶段 6 — 产出交付物（脚本 + 1 次模型请求汇总）
1. 把 `deck_final.pptx`、`evidence.json`、`build_report.json`、`render_check.json`、`change_log.json`、逐页 PNG 复制到 `/app/output/`。
2. 写 `/app/output/result.json`，**字段 = case.json 的 `output_contract` 全部字段 + `case_id`**，并补：
   - `status`：`ok` / `partial` / `failed`（如实）
   - `artifacts`：交付文件相对路径清单
   - `evidence_map`：页级证据（与 evidence.json 一致）
   - `sources`：输入文件与版本
   - `uncertainty`：所有 UNKNOWN/缺失项与原因
   - `change_records`：版本迭代摘要
3. 缺图/缺数/无法渲染等，逐一在 `uncertainty` 与 `result.json` 中说明，不隐瞒。

## 4. 图表处理规则

- **引用原图**：从 PDF 对应页裁出图表位图，存 `/app/work/media/figN.png`，在 `figure.path` 引用；`figure.kind="original"`。
- **重绘**：仅当论文给出了**可提取的数据**（表格数值、明确数据点）时才重绘。用确定性脚本从数据生成 PNG：
  ```bash
  python <skill_dir>/scripts/replot_figure.py --spec /app/work/figN_spec.json --out /app/work/media/figN.png
  ```
  `figN_spec.json` 的 `meta.source/quote` 写明数据来源（表/节/补充材料）；`figure.kind="replot"`，`evidence.quote` 附同一来源。**重绘不改变数值、不补缺失点**。
- **matplotlib 不可用时**：不要硬重绘，回退为引用原图（`figure.kind="original"`），并在 `uncertainty` 说明「无法重绘，已引用原图」。
- **禁止**：位图无法取数时猜数重绘；用示意曲线冒充原图。
- 图注、编号、单位必须与原文一致；缺单位不补。

## 5. 异常处理表

| 情况 | 处置 |
|-|-|
| PDF 无文本层 | 用 ocr-tool 识别后继续；仍不可靠则标 `uncertain` |
| 论文缺图 / 图不清晰 | 不补图；页面写明「原图缺失」，记录到 uncertainty |
| 位图图表无法取数 | 只引用原图，不重绘，记录到 figure.kind |
| 模板槽位不足 | 回退为绝对定位文本框（build_deck.py 默认），记录到 build_report |
| 模板字体缺失 | 用 font-discovery 找可用 CJK/拉丁字体，改写 theme；记录替换 |
| 页数超限 | 按页数上限合并/降级次要结果页，记录取舍 |
| 文本溢出/裁切 | 阶段 5 规则修复，直到清空或记录已知限制 |
| 导出失败 | 记录 soffice 报错；改用 office-renderer 工具或降级为逐页 PNG 检查 |
| 素材路径/字段缺失 | 读 case.json 定位真实路径；找不到就标 `missing`，不猜 |

## 6. 已知问题与边界

- `build_deck.py` 的模板复用**保留母版/版式/主题与已有页面，但新增内容页用绝对定位文本框**，不逐占位符填充（避免改坏母版）；若评分要求严格占位符槽位填充，则以绝对定位文本框 + 模板字体/配色/页脚为等价满足。
- 默认主题的表格样式固定为单一样式；复杂多级表头需要人工微调（会在 `build_report.json` 标注）。
- 位图图表不重绘；扫描件依赖 OCR 质量，识别不可靠时如实标 `uncertain`。
- 渲染校验依赖 LibreOffice/pdftotext；缺失时降级为逐页 PNG 人工/模型目检，并在 `render_check.json` 写明工具缺失。

## 7. 完成标准（自查，交付前逐条过）

- [ ] 交付了**可打开的** .pptx（页数、页序、每页角色、演讲备注齐备）
- [ ] 每页数字/图表/图注/引用编号与原文**逐字一致**，无编造、无取整
- [ ] 覆盖六要素：论文主线、页结构、图表引用、讲解逻辑、模板约束、导出渲染
- [ ] 页级证据映射、导出 PDF/PNG、逐页 diff、运行日志、版本记录齐备
- [ ] `result.json` 含 `output_contract` 全部字段 + `case_id` + 如实 status/sources/uncertainty/change_records
- [ ] 缺失项与失败点已在 uncertainty 中逐一说明

## 8. 最小调用示例（示意，非正式案例结果）

输入 `/input/case.json`（含 case_id、论文 PDF、页数上限、受众、模板）；运行：

```text
读 case.json → 抽取 source.txt 与图表 → 生成 deck_plan.json →
build_deck.py 产出 deck_v1.pptx + evidence.json + build_report.json →
render_check.py 导出 PDF/PNG + 溢出校验 + 版本快照 →
result.json 汇总 → 全部落 /app/output/
```

示意输出：`deck_v1.pptx`（可编辑，含备注与页级证据标签）、`deck_v1.evidence.json`、`render/render_check.json`、`versions/change_log.json`、逐页 `slide-*.png` 预览。以上为结构示例，正式结果以实际运行为准。

详细内容：页计划 schema 见 `references/deck-plan-schema.md`，提取协议见 `references/extraction-protocol.md`，版式规则见 `references/template-rules.md`；脚本 `scripts/build_deck.py`、`scripts/render_check.py`、`scripts/replot_figure.py`。


## 二、references/deck-plan-schema.md
# deck_plan.json 页计划 schema（v1）

这是 LLM（阶段 2）与确定性脚本 `build_deck.py`（阶段 3）之间的唯一契约。字段名与类型必须严格一致；`build_deck.py` 只读下列字段，多余字段会被忽略。

```jsonc
{
  "meta": {
    "case_id": "string，来自 case.json，必填",
    "title": "演示稿标题",
    "source_title": "论文/材料标题（页脚用）",
    "audience": "mentor|reviewer|peer|committee，选一",
    "talk_minutes": 12,
    "slide_size": {"w": 12192000, "h": 6858000},   // EMU，16:9 默认；可省
    "theme": {
      "fonts": {"title": "Calibri", "body": "Calibri", "ea": "Noto Sans CJK SC"},
      "colors": {"accent": "2E74B5", "text": "333333"},
      "footer": "页脚左对齐文本"
    }
  },
  "slides": [
    {
      "id": "s1",                    // 页面稳定标识，用于 diff/证据映射
      "role": "title|section|research_question|background|methods|results|limitations|conclusion|acknowledgements",
      "title": "页标题（短）",
      "subtitle": "副标题（仅 title 页）",
      "claim": "本页一句话主张（可选但推荐，每页一个）",
      "bullets": [ {"text": "要点（≤12 词）", "level": 0} ],
      "figure": {"path": "media/fig3.png", "caption": "Fig 3: …（与原文一致）", "kind": "original|replot"},
      "table": {"rows": [["表头", "列2"], ["行1", "值"]]},
      "notes": ["演讲备注行1", "行2"],
      "evidence": [
        {"locator": "Section 3.2 / Fig 3 / Table 2", "quote": "逐字原文片段", "kind": "text|figure|table|equation"}
      ],
      "uncertainty": "本页不确定性说明（可选，例如数字未能核实）"
    }
  ]
}
```

## 规则

- **一页一个主张**：`claim` 若存在，就是该页要传达的唯一结论；bullets 都是支撑它。
- **数字逐字**：bullets/claim/caption 中的数字与单位来自 `evidence[].quote` 的原文，不换算、不取整。
- **角色决定版式**：`title` 居中标题页；`section` 章节分隔页；其余为「标题 + 正文 +（右栏图/底部表）」。
- **密度上限**：每页 bullets ≤ 6 条、每条 ≤ 12 词；超出即会在渲染校验中报溢出，需拆分或降级。
- **图**：`figure.path` 指向已存在的图片文件（相对 `--media-dir` 或绝对路径）；`kind` 标明引用原图还是重绘。
- **表**：`table.rows` 首行是表头（加粗、accent 底色）。
- **evidence 逐页必填**（title/section 页可空）：没有 `evidence` 的断言不要写进页面。

## build_deck.py 的消费行为

- `meta.theme` 为空时用默认 Calibri / accent 2E74B5 / 文本 333333。
- `slide_size` 为空时默认 12192000×6858000 EMU（16:9）。
- 每页自动追加：页脚（左=source_title 或 title 截断 60 字符，右=页码）、内容页底部克制地显示「源: locator」标签。
- 图片被复制进 `ppt/media/imageN.ext`；表渲染为原生 PPT 表格。


## 三、references/extraction-protocol.md
# 事实提取协议（阶段 2 严格提示词与规则）

目标：从源文本 + 图表清单出发，产出**逐字准确、可追溯**的 `deck_plan.json`。这是全流程唯一依赖模型判断的环节，也是最容易出错（编造、取整、张冠李戴）的环节，必须按下面的约束执行。

## 输入

- 源文本 `/app/work/source.txt`（或材料原文/数据表）
- 图表清单：图/表编号、页码、是否位图、是否有可提取数据
- case 约束：受众、时长、页数上限、模板规格

## 提取铁律（写入提示词，逐条要求模型遵守）

1. 所有数值（含小数、百分号、±、单位、统计量、化学式）**必须逐字复制**自原文；不得四舍五入、不得「约等于」、不得根据上下文补一个合理值。
2. 每个放进页面的断言都要配 `evidence`：`locator`（章节/图/表/公式编号）+ `quote`（原文逐字片段，若为数字就单独给出该数字所在短句）。
3. 查不到的数字 → 页面不写该数字，或写入并在 `uncertainty` 标注 `UNKNOWN`。**禁止留空后自行填数**。
4. 图注/表注/编号与原文一致；缺单位不补单位。
5. 区分「论文结论」与「模型推断」：只有论文明确表述的才能作为结论；推断要标 `inferred`。
6. 主线取舍：问题 → 方法（压缩到 ≤3–4 条）→ 关键结果（每图/每表一页，按原文顺序）→ 局限 → 结论。次要结果可合并或按页数上限舍弃并记录取舍。**按论文类型微调**：实验类强调方法-结果-局限；综述类按「主题/争议/共识」组织；理论类按「定义-定理-证明思路-推论」组织。
7. 受众映射：`mentor/reviewer/committee` 强调问题-方法-证据链；`peer` 可更多技术细节。术语与符号保持与论文一致。

## 提示词模板（可整体作为一条 user 消息；长文先按节分段读入）

> 你是学术汇报稿的内容策划。请阅读下面的论文文本与图表清单，输出严格 JSON（不要 markdown 代码块、不要解释），字段按 `references/deck-plan-schema.md`。
> 硬性约束：
> - 页数不超过 N 页（含标题页）；一页一个主张；每页 bullets ≤ 6 条、每条 ≤ 12 词。
> - 所有数字/单位/图注/表注/引文编号逐字复制原文；禁止取整、禁止换算后不标注、禁止编造。
> - 每条 bullets/claim 必须有 evidence（locator + quote + kind）；查不到的内容用 "UNKNOWN" 标注并写进 uncertainty，不得猜测。
> - 图只能：引用原图（kind=original）或从论文明确数据重绘（kind=replot）；无数据不重绘。
> - 每页写 notes（演讲备注，2–4 句）。
> - 受众：<audience>；时长：<talk_minutes> 分钟。
> 论文文本与图表清单：<在此粘贴分节文本>

## 长文处理

- 若全文超过单次响应上限，按「摘要→引言→方法→结果（按图/表分段）→讨论/局限→结论」分段读取，分段产出后再合并成一份 `deck_plan.json`；合并时以结果段为准。
- 每段读取时显式要求「只提取，不改写」，并把数字原样带进 `quote`。

## 自检（产出 deck_plan.json 后立即做，不耗模型请求的脚本检查）

用 `build_deck.py` 生成后，`build_report.json` 会列出页面上的数字字面量清单；`render_check.py --source-text` 会核对这些数字是否出现在源文本。凡 `missing_from_source` 非空，回到本协议第 3 条处理，**不要把数字留在页面上**。


## 四、references/template-rules.md
# 模板与版式规则（字体 / 配色 / 层级 / 溢出阈值）

`build_deck.py` 在无模板时使用这些默认值；有模板时复用模板的母版/版式/主题，但页面内容的**文本定位仍按下面的版式常量**执行，以保证不塌版。

## 尺寸与边距（EMU，1 inch = 914400 EMU）

| 项 | 值 |
|-|-|
| 默认画布 | 12192000 × 6858000（16:9，13.33" × 7.5"） |
| 页边距 | 0.55"（左右） |
| 标题位置 | 内容页 y=0.32"，高 0.72" |
| 正文起点 | y=1.15" |
| 页脚 | 距底 0.42"，高 0.30" |
| 右栏图 | 宽 5.2"，高 3.4"，右对齐 |
| 表格 | 宽 = 内容宽，行高 0.34"，最多约 3.2" |

## 字号层级（单位 pt；`build_deck.py` 内部存为 1/100 pt）

| 元素 | 字号 | 样式 |
|-|-|-|
| 封面标题 | 36 | 粗体，accent 色 |
| 封面副标题 | 20 | 常规，text 色 |
| 章节页标题 | 32 | 粗体，accent 色 |
| 内容页标题 | 26 | 粗体，accent 色 |
| 页主张 claim | 18 | 粗体，text 色 |
| 一级 bullet | 18 | 常规，text 色，• 项目符号 |
| 二级 bullet | 16 | 常规，text 色 |
| 图注 | 11 | 斜体，555555 |
| 证据定位标签 | 9 | 斜体，999999 |
| 页脚 / 页码 | 10 | 888888 |
| 备注页正文 | 12 | 常规 |

## 配色（默认主题）

- accent = `2E74B5`（标题/强调/表头底色）
- text = `333333`（正文）
- 表头文字 = `FFFFFF`
- 中性灰：图注 `555555`、证据 `999999`、页脚 `888888`
- 背景 = 白

## 字体回退顺序（运行时按 font-discovery 检测后写入 theme）

- 拉丁标题/正文：`Calibri` → `Arial` → `Liberation Sans`
- 东亚（中文）：`Noto Sans CJK SC` → `WenQuanYi Zen Hei` → `Microsoft YaHei`（仅 Windows）
- 若检测到模板已指定字体，优先模板字体；模板字体缺失才回退，并把替换写进 `build_report.json`。

## 溢出与密度阈值

- 每页 bullets ≤ 6 条、每条 ≤ 12 词；claim ≤ 1 句（≤ 20 词）。
- 正文区高度约 4.7"；`build_deck.py` 对正文文本框启用 `spAutoFit` 作为第一道保险。
- **权威判定**：`render_check.py` 用 pdftotext 比对「渲染文本 vs 期望文本」，凡期望字词未出现在渲染文本即视为可能裁切/溢出，进入阶段 5 修复。

## 溢出修复顺序（阶段 5）

1. 拆分长 bullet 为两条，或删冗余修饰词。
2. 若仍溢出：该页 bullets 减到 ≤ 4，把被拆内容移到下一页（必要时页数 +1，但不能超上限）。
3. 最后才缩小字号一档（18→16，16→14），并在 `change_log` 记录「为何降字号」。
4. 修复后重跑 `build_deck.py` + `render_check.py`，直到清空或记录为已知限制。

## 版式「不塌版」保证

- 所有文本用**绝对定位文本框**（不依赖占位符索引），因此即使模板版式被替换或缺失，内容页也不塌版。
- 有模板时复用模板母版/版式/主题，仅新增内容页与备注页，不改动模板原母版。
- 每轮修改都落在 `deck_plan.json`，由脚本重建，避免「改一页顺手改坏母版」。


## 五、scripts/build_deck.py
```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
build_deck.py — 学术 PPT 确定性构建器（纯 Python 标准库，无第三方依赖）。

职责：把 LLM 抽取的结构化「页计划」deck_plan.json 转成可编辑的 .pptx，
     并产出页级证据映射与构建报告，保证数字/图表/引用逐字来自源材料、可复跑。

两种模式：
  1) 无 --template：用内置默认母版/版式/主题从零生成（16:9）。
  2) 有 --template：复用给定 .pptx 的 slideMaster/slideLayout/theme/media，
     保留其视觉身份（字体/配色/页脚/版式），追加(extend)或替换(replace)内容页。

用法：
  python build_deck.py --plan deck_plan.json --out deck.pptx \
      [--template start.pptx] [--mode extend|replace] [--media-dir ./media]

输入 schema 见 references/deck-plan-schema.md。
输出：<out>.pptx、<out>.evidence.json、<out>.build_report.json
"""
import argparse
import json
import os
import re
import sys
import zipfile
import xml.etree.ElementTree as ET

EMU_PER_INCH = 914400

NS = {
    "a": "http://schemas.openxmlformats.org/drawingml/2006/main",
    "p": "http://schemas.openxmlformats.org/presentationml/2006/main",
    "r": "http://schemas.openxmlformats.org/officeDocument/2006/relationships",
    "rels": "http://schemas.openxmlformats.org/package/2006/relationships",
    "ct": "http://schemas.openxmlformats.org/package/2006/content-types",
}

A = "{%s}" % NS["a"]
P = "{%s}" % NS["p"]
R = "{%s}" % NS["r"]
RELS = "{%s}" % NS["rels"]
CT = "{%s}" % NS["ct"]

# 输出更可读的标准前缀（URI 才是判定依据）
ET.register_namespace("p", NS["p"])
ET.register_namespace("a", NS["a"])
ET.register_namespace("r", NS["r"])

RT_SLIDE = "http://schemas.openxmlformats.org/officeDocument/2006/relationships/slide"
RT_SLIDE_MASTER = "http://schemas.openxmlformats.org/officeDocument/2006/relationships/slideMaster"
RT_SLIDE_LAYOUT = "http://schemas.openxmlformats.org/officeDocument/2006/relationships/slideLayout"
RT_NOTES_SLIDE = "http://schemas.openxmlformats.org/officeDocument/2006/relationships/notesSlide"
RT_NOTES_MASTER = "http://schemas.openxmlformats.org/officeDocument/2006/relationships/notesMaster"
RT_THEME = "http://schemas.openxmlformats.org/officeDocument/2006/relationships/theme"
RT_IMAGE = "http://schemas.openxmlformats.org/officeDocument/2006/relationships/image"
RT_OFFICE_DOC = "http://schemas.openxmlformats.org/officeDocument/2006/relationships/officeDocument"
RT_CORE = "http://schemas.openxmlformats.org/package/2006/relationships/metadata/core-properties"
RT_APP = "http://schemas.openxmlformats.org/officeDocument/2006/relationships/extended-properties"

CT_SLIDE = "application/vnd.openxmlformats-officedocument.presentationml.slide+xml"
CT_NOTES_SLIDE = "application/vnd.openxmlformats-officedocument.presentationml.notesSlide+xml"
CT_NOTES_MASTER = "application/vnd.openxmlformats-officedocument.presentationml.notesMaster+xml"
CT_SLIDE_MASTER = "application/vnd.openxmlformats-officedocument.presentationml.slideMaster+xml"
CT_SLIDE_LAYOUT = "application/vnd.openxmlformats-officedocument.presentationml.slideLayout+xml"
CT_THEME = "application/vnd.openxmlformats-officedocument.theme+xml"
CT_PRES = "application/vnd.openxmlformats-officedocument.presentationml.presentation.main+xml"
CT_CORE = "application/vnd.openxmlformats-package.core-properties+xml"
CT_APP = "application/vnd.openxmlformats-officedocument.extended-properties+xml"

IMG_CT = {".png": "image/png", ".jpg": "image/jpeg", ".jpeg": "image/jpeg", ".gif": "image/gif", ".bmp": "image/bmp"}


def _sub(parent, tag, attrib=None, text=None):
    e = ET.SubElement(parent, tag)
    if attrib:
        for k, v in attrib.items():
            e.set(k, v)
    if text is not None:
        e.text = text
    return e


def xml_bytes(root, standalone=True):
    body = ET.tostring(root, encoding="UTF-8")
    decl = ('<?xml version="1.0" encoding="UTF-8" standalone="yes"?>\n' if standalone
            else '<?xml version="1.0" encoding="UTF-8"?>\n')
    return decl.encode("utf-8") + body


def _rels_root():
    return ET.Element(RELS + "Relationships")


def _add_rel(relroot, rid, rtype, target, mode=None):
    a = {"Id": rid, "Type": rtype, "Target": target}
    if mode:
        a["TargetMode"] = mode
    return _sub(relroot, RELS + "Relationship", a)


def _sp_xfrm(sppr, x, y, cx, cy):
    xf = _sub(sppr, A + "xfrm")
    _sub(xf, A + "off", {"x": str(int(x)), "y": str(int(y))})
    _sub(xf, A + "ext", {"cx": str(int(cx)), "cy": str(int(cy))})
    return xf


def _rect_geom(sppr):
    geom = _sub(sppr, A + "prstGeom", {"prst": "rect"})
    _sub(geom, A + "avLst")
    return geom


# ---------------------------------------------------------------------------
# 内置默认主题 / 母版 / 版式
# ---------------------------------------------------------------------------

def default_theme_xml():
    t = ET.Element(A + "theme", {"name": "Academic Default"})
    te = _sub(t, A + "themeElements")
    cs = _sub(te, A + "clrScheme", {"name": "Academic"})
    scheme = {
        "dk1": ("sysClr", {"val": "windowText", "lastClr": "000000"}),
        "lt1": ("sysClr", {"val": "window", "lastClr": "FFFFFF"}),
        "dk2": ("srgbClr", {"val": "1F3864"}),
        "lt2": ("srgbClr", {"val": "EDF1F7"}),
        "accent1": ("srgbClr", {"val": "2E74B5"}),
        "accent2": ("srgbClr", {"val": "C55A11"}),
        "accent3": ("srgbClr", {"val": "2E8B57"}),
        "accent4": ("srgbClr", {"val": "B03A2E"}),
        "accent5": ("srgbClr", {"val": "5B2D86"}),
        "accent6": ("srgbClr", {"val": "1F6F8B"}),
        "hlink": ("srgbClr", {"val": "0563C1"}),
        "folHlink": ("srgbClr", {"val": "954F72"}),
    }
    for name, (tag, att) in scheme.items():
        e = _sub(cs, A + name)
        _sub(e, A + tag, att)
    fs = _sub(te, A + "fontScheme", {"name": "Academic"})
    for kind in ("majorFont", "minorFont"):
        mf = _sub(fs, A + kind)
        _sub(mf, A + "latin", {"typeface": "Calibri"})
        _sub(mf, A + "ea", {"typeface": ""})
        _sub(mf, A + "cs", {"typeface": ""})
    fms = _sub(te, A + "fmtScheme", {"name": "Academic"})
    fill = _sub(fms, A + "fillStyleLst")
    for i in range(3):
        f = _sub(fill, A + "solidFill")
        _sub(f, A + "schemeClr", {"val": ["phClr", "lt1", "dk1"][i]})
    ln = _sub(fms, A + "lnStyleLst")
    for w in (6350, 12700, 19050):
        l = _sub(ln, A + "ln", {"w": str(w), "cap": "flat", "cmpd": "sng", "algn": "ctr"})
        _sub(l, A + "solidFill")
        _sub(l, A + "prstDash", {"val": "solid"})
        _sub(l, A + "miter", {"lim": "800000"})
    eff = _sub(fms, A + "effectStyleLst")
    for _ in range(3):
        es = _sub(eff, A + "effectStyle")
        _sub(es, A + "effectLst")
    bg = _sub(fms, A + "bgFillStyleLst")
    for i in range(3):
        b = _sub(bg, A + "solidFill")
        _sub(b, A + "schemeClr", {"val": ["phClr", "lt1", "dk1"][i]})
    _sub(t, A + "objectDefaults")
    _sub(t, A + "extraClrSchemeLst")
    return t


def default_master_xml():
    m = ET.Element(P + "sldMaster")
    csld = _sub(m, P + "cSld")
    bg = _sub(csld, P + "bg")
    bgpr = _sub(bg, P + "bgPr")
    sf = _sub(bgpr, A + "solidFill")
    _sub(sf, A + "srgbClr", {"val": "FFFFFF"})
    _sub(bgpr, A + "effectLst")
    sptree = _sub(csld, P + "spTree")
    nvg = _sub(sptree, P + "nvGrpSpPr")
    _sub(nvg, P + "cNvPr", {"id": "1", "name": ""})
    _sub(nvg, P + "cNvGrpSpPr")
    _sub(nvg, P + "nvPr")
    gsp = _sub(sptree, P + "grpSpPr")
    xf = _sub(gsp, A + "xfrm")
    _sub(xf, A + "off", {"x": "0", "y": "0"})
    _sub(xf, A + "ext", {"cx": "0", "cy": "0"})
    _sub(xf, A + "chOff", {"x": "0", "y": "0"})
    _sub(xf, A + "chExt", {"cx": "0", "cy": "0"})
    _sub(m, P + "clrMap", {"bg1": "lt1", "tx1": "dk1", "bg2": "lt2", "tx2": "dk2",
                           "accent1": "accent1", "accent2": "accent2", "accent3": "accent3",
                           "accent4": "accent4", "accent5": "accent5", "accent6": "accent6",
                           "hlink": "hlink", "folHlink": "folHlink"})
    ll = _sub(m, P + "sldLayoutIdLst")
    _sub(ll, P + "sldLayoutId", {"id": "2147483649", R + "id": "rId1"})
    _sub(ll, P + "sldLayoutId", {"id": "2147483650", R + "id": "rId2"})
    tx = _sub(m, P + "txStyles")
    for style in ("titleStyle", "bodyStyle", "otherStyle"):
        st = _sub(tx, P + style)
        lp = _sub(st, A + "lvl1pPr", {"algn": "l", "defTabSz": "914400"})
        _sub(lp, A + "defRPr", {"sz": "1800"})
    return m


def default_layout_xml(lyt_type, name):
    l = ET.Element(P + "sldLayout", {"type": lyt_type, "preserve": "1"})
    csld = _sub(l, P + "cSld", {"name": name})
    sptree = _sub(csld, P + "spTree")
    nvg = _sub(sptree, P + "nvGrpSpPr")
    _sub(nvg, P + "cNvPr", {"id": "1", "name": ""})
    _sub(nvg, P + "cNvGrpSpPr")
    _sub(nvg, P + "nvPr")
    gsp = _sub(sptree, P + "grpSpPr")
    xf = _sub(gsp, A + "xfrm")
    _sub(xf, A + "off", {"x": "0", "y": "0"})
    _sub(xf, A + "ext", {"cx": "0", "cy": "0"})
    _sub(xf, A + "chOff", {"x": "0", "y": "0"})
    _sub(xf, A + "chExt", {"cx": "0", "cy": "0"})
    cmo = _sub(l, P + "clrMapOvr")
    _sub(cmo, A + "masterClrMapping")
    return l


def default_notes_master_xml():
    m = ET.Element(P + "notesMaster")
    csld = _sub(m, P + "cSld")
    sptree = _sub(csld, P + "spTree")
    nvg = _sub(sptree, P + "nvGrpSpPr")
    _sub(nvg, P + "cNvPr", {"id": "1", "name": ""})
    _sub(nvg, P + "cNvGrpSpPr")
    _sub(nvg, P + "nvPr")
    _sub(sptree, P + "grpSpPr")
    _sub(m, P + "clrMap", {"bg1": "lt1", "tx1": "dk1", "bg2": "lt2", "tx2": "dk2",
                           "accent1": "accent1", "accent2": "accent2", "accent3": "accent3",
                           "accent4": "accent4", "accent5": "accent5", "accent6": "accent6",
                           "hlink": "hlink", "folHlink": "folHlink"})
    return m


# ---------------------------------------------------------------------------
# 文本 / 数字辅助
# ---------------------------------------------------------------------------

def _flatten_text(obj):
    out = []
    if isinstance(obj, str):
        out.append(obj)
    elif isinstance(obj, list):
        for x in obj:
            out.extend(_flatten_text(x))
    elif isinstance(obj, dict):
        for k in ("title", "subtitle", "claim", "text", "caption", "quote", "locator", "role"):
            if k in obj:
                out.extend(_flatten_text(obj[k]))
        for k in ("bullets", "notes", "evidence", "rows"):
            if k in obj:
                out.extend(_flatten_text(obj[k]))
    return out


def extract_numbers(s):
    toks = re.findall(r"-?\d+(?:\.\d+)?%?", s)
    return [t for t in toks if t not in ("", "-")]


# ---------------------------------------------------------------------------
# 幻灯片 XML（绝对定位文本框/图片/表格）
# ---------------------------------------------------------------------------

def _solid_run(parent, text, sz, bold=False, color="333333", italic=False,
               font="Calibri", ea="Microsoft YaHei", lang="zh-CN"):
    r = _sub(parent, A + "r")
    rpr = _sub(r, A + "rPr", {"lang": lang, "sz": str(sz),
                              "b": "1" if bold else "0", "i": "1" if italic else "0"})
    _sub(rpr, A + "solidFill")
    _sub(rpr, A + "srgbClr", {"val": color})
    _sub(rpr, A + "latin", {"typeface": font})
    _sub(rpr, A + "ea", {"typeface": ea})
    _sub(rpr, A + "cs", {"typeface": font})
    _sub(r, A + "t", text=text)
    return r


def _textbox_shape(shape_id, name, x, y, cx, cy, paragraphs, anchor="t", wrap="square", autofit=False):
    sp = ET.Element(P + "sp")
    nv = _sub(sp, P + "nvSpPr")
    _sub(nv, P + "cNvPr", {"id": str(shape_id), "name": name})
    _sub(nv, P + "cNvSpPr", {"txBox": "1"})
    _sub(nv, P + "nvPr")
    sppr = _sub(sp, P + "spPr")
    _sp_xfrm(sppr, x, y, cx, cy)
    _rect_geom(sppr)
    _sub(sppr, A + "noFill")
    txbody = _sub(sp, P + "txBody")
    bodypr = _sub(txbody, A + "bodyPr", {"wrap": wrap, "rtlCol": "0", "anchor": anchor})
    if autofit:
        _sub(bodypr, A + "spAutoFit")
    _sub(txbody, A + "lstStyle")
    for para in paragraphs:
        p = _sub(txbody, A + "p")
        ppr = _sub(p, A + "pPr", {"algn": para.get("algn", "l")})
        if para.get("level", 0):
            ppr.set("lvl", str(para["level"]))
        if para.get("bullet"):
            _sub(ppr, A + "buFont", {"typeface": "Arial"})
            _sub(ppr, A + "buChar", {"char": "•"})
        for (text, sz, bold, color, italic) in para["runs"]:
            _solid_run(p, text, sz, bold, color, italic)
    return sp


def _pic_shape(shape_id, name, x, y, cx, cy, rel_id):
    pic = ET.Element(P + "pic")
    nv = _sub(pic, P + "nvPicPr")
    _sub(nv, P + "cNvPr", {"id": str(shape_id), "name": name})
    _sub(nv, P + "cNvPicPr")
    _sub(nv, P + "nvPr")
    bf = _sub(pic, P + "blipFill")
    _sub(bf, A + "blip", {R + "embed": rel_id})
    st = _sub(bf, A + "stretch")
    _sub(st, A + "fillRect")
    sppr = _sub(pic, P + "spPr")
    _sp_xfrm(sppr, x, y, cx, cy)
    _rect_geom(sppr)
    return pic


def _table_shape(shape_id, name, x, y, cx, cy, rows, col_w_emu):
    gf = ET.Element(P + "graphicFrame")
    nv = _sub(gf, P + "nvGraphicFramePr")
    _sub(nv, P + "cNvPr", {"id": str(shape_id), "name": name})
    _sub(nv, P + "cNvGraphicFramePr")
    _sub(nv, P + "nvPr")
    _sp_xfrm(gf, x, y, cx, cy)
    g = _sub(gf, A + "graphic")
    gd = _sub(g, A + "graphicData", {"uri": "http://schemas.openxmlformats.org/drawingml/2006/table"})
    tbl = _sub(gd, A + "tbl")
    tblpr = _sub(tbl, A + "tblPr", {"firstRow": "1", "bandRow": "1"})
    _sub(tblpr, A + "tableStyleId", text="{5C22544A-7EE6-4342-B048-85BDC9FD1C3A}")
    grid = _sub(tbl, A + "tblGrid")
    for w in col_w_emu:
        _sub(grid, A + "gridCol", {"w": str(int(w))})
    for ri, row in enumerate(rows):
        tr = _sub(tbl, A + "tr", {"h": str(int(cy / max(1, len(rows))))})
        for cell in row:
            tc = _sub(tr, A + "tc")
            txbody = _sub(tc, A + "txBody")
            _sub(txbody, A + "bodyPr")
            _sub(txbody, A + "lstStyle")
            p = _sub(txbody, A + "p")
            is_hdr = ri == 0
            _solid_run(p, str(cell), 1400, bold=is_hdr, color="FFFFFF" if is_hdr else "333333")
            tcpr = _sub(tc, A + "tcPr")
            if is_hdr:
                _sub(tcpr, A + "solidFill")
                _sub(_sub(tcpr, A + "solidFill"), A + "srgbClr", {"val": "2E74B5"})
    return gf


def _slide_xml(plan, slide, media_dir=None):
    sld = ET.Element(P + "sld")
    csld = _sub(sld, P + "cSld")
    sptree = _sub(csld, P + "spTree")
    nvg = _sub(sptree, P + "nvGrpSpPr")
    _sub(nvg, P + "cNvPr", {"id": "1", "name": ""})
    _sub(nvg, P + "cNvGrpSpPr")
    _sub(nvg, P + "nvPr")
    gsp = _sub(sptree, P + "grpSpPr")
    xf = _sub(gsp, A + "xfrm")
    _sub(xf, A + "off", {"x": "0", "y": "0"})
    _sub(xf, A + "ext", {"cx": "0", "cy": "0"})
    _sub(xf, A + "chOff", {"x": "0", "y": "0"})
    _sub(xf, A + "chExt", {"cx": "0", "cy": "0"})

    sw, sh = plan["_size"]["w"], plan["_size"]["h"]
    theme = plan["_theme"]
    title_font = theme["fonts"]["title"] or "Calibri"
    body_font = theme["fonts"]["body"] or "Calibri"
    ea_font = theme["fonts"]["ea"] or "Noto Sans CJK SC"
    accent = theme["colors"]["accent"] or "2E74B5"
    text_c = theme["colors"]["text"] or "333333"

    margin = 0.55 * EMU_PER_INCH
    footer_y = sh - 0.42 * EMU_PER_INCH
    shape_id = 2
    image_rel = []  # (rel_id, resolved_path)
    missing_figs = []

    role = (slide.get("role") or "content").lower()
    title = slide.get("title") or ""
    subtitle = slide.get("subtitle") or ""
    claim = slide.get("claim") or ""
    bullets = slide.get("bullets") or []
    figure = slide.get("figure") or {}
    table = slide.get("table") or {}
    source_tag = "; ".join([e.get("locator", "") for e in (slide.get("evidence") or []) if e.get("locator")])
    notes = slide.get("notes") or []

    def _mk(paras, x, y, cx, cy, anchor="t", wrap="square", autofit=False):
        nonlocal shape_id
        sptree.append(_textbox_shape(shape_id, "T", x, y, cx, cy, paras, anchor, wrap, autofit))
        shape_id += 1

    if role in ("title", "cover"):
        cx = sw - 2 * margin
        title_paras = [{"runs": [(title, 3600, True, accent, False)], "algn": "ctr"}]
        if subtitle:
            title_paras.append({"runs": [(subtitle, 2000, False, text_c, False)], "algn": "ctr"})
        _mk(title_paras, margin, 2.0 * EMU_PER_INCH, cx, 1.2 * EMU_PER_INCH, anchor="ctr")
        if claim:
            _mk([{"runs": [(claim, 1600, False, text_c, True)], "algn": "ctr"}],
                margin, 3.4 * EMU_PER_INCH, cx, 1.0 * EMU_PER_INCH, anchor="ctr")
    elif role in ("section", "agenda"):
        cx = sw - 2 * margin
        _mk([{"runs": [(title, 3200, True, accent, False)], "algn": "ctr"}],
            margin, sh / 2 - 0.5 * EMU_PER_INCH, cx, 1.0 * EMU_PER_INCH, anchor="ctr")
    else:
        title_h = 0.72 * EMU_PER_INCH
        _mk([{"runs": [(title, 2600, True, accent, False)]}], margin, 0.32 * EMU_PER_INCH,
            sw - 2 * margin, title_h)
        body_y = 1.15 * EMU_PER_INCH
        footer_top = footer_y - 0.1 * EMU_PER_INCH
        fig_w = 0
        fig_h_used = 0
        if figure.get("path"):
            resolved = figure["path"] if os.path.isabs(figure["path"]) else os.path.join(media_dir or ".", figure["path"])
            ext = os.path.splitext(resolved)[1].lower()
            if not os.path.exists(resolved) or ext not in IMG_CT:
                reason = "missing" if not os.path.exists(resolved) else "unsupported_extension"
                missing_figs.append({"path": figure["path"], "resolved": resolved, "reason": reason})
                # 诚实占位：不虚构图，也不崩
                _mk([{"runs": [("原图缺失/不支持: " + figure["path"], 1400, False, "999999", True)]}],
                    margin, body_y, sw - 2 * margin, 0.5 * EMU_PER_INCH)
            else:
                fig_w = 5.2 * EMU_PER_INCH
                fig_h = 3.4 * EMU_PER_INCH
                fig_h_used = fig_h + 0.45 * EMU_PER_INCH
                fig_x = sw - margin - fig_w
                rid = "rId3"
                sptree.append(_pic_shape(shape_id, "Figure", fig_x, body_y, fig_w, fig_h, rid))
                shape_id += 1
                image_rel.append((rid, resolved))
                cap = figure.get("caption") or ""
                if cap:
                    _mk([{"runs": [(cap, 1100, False, "555555", True)]}], fig_x, body_y + fig_h, fig_w,
                        0.42 * EMU_PER_INCH)
        body_w = sw - 2 * margin - (fig_w + 0.35 * EMU_PER_INCH if fig_w else 0)
        body_h = footer_top - body_y - fig_h_used
        paras = []
        if claim:
            paras.append({"runs": [(claim, 1800, True, text_c, False)], "algn": "l"})
        for b in bullets:
            text = b.get("text", "") if isinstance(b, dict) else str(b)
            lvl = b.get("level", 0) if isinstance(b, dict) else 0
            sz = 1800 if lvl == 0 else 1600
            paras.append({"runs": [(text, sz, False, text_c, False)], "bullet": lvl == 0,
                          "level": lvl, "algn": "l"})
        if paras:
            _mk(paras, margin, body_y, body_w, max(body_h, 0.5 * EMU_PER_INCH), wrap="square", autofit=True)
        if table.get("rows"):
            rows = table["rows"]
            ncol = max((len(r) for r in rows), default=1)
            tbl_w = sw - 2 * margin
            col_w = tbl_w / ncol
            tbl_h = min(0.34 * EMU_PER_INCH * len(rows), 3.2 * EMU_PER_INCH)
            tbl_y = footer_top - tbl_h - 0.05 * EMU_PER_INCH
            sptree.append(_table_shape(shape_id, "Table", margin, tbl_y, tbl_w, tbl_h, rows, [col_w] * ncol))
            shape_id += 1

    # 页脚
    foot_left = theme.get("footer", "") or (plan["meta"].get("source_title", "") or plan["meta"].get("title", ""))
    if len(foot_left) > 60:
        foot_left = foot_left[:57] + "..."
    _mk([{"runs": [(foot_left, 1000, False, "888888", False)]}], margin, footer_y, sw * 0.7, 0.3 * EMU_PER_INCH)
    pageno = plan.get("_page_numbers", {}).get(slide.get("id", ""), "")
    if pageno:
        _mk([{"runs": [(str(pageno), 1000, False, "888888", False)], "algn": "r"}],
            sw - margin - 1.2 * EMU_PER_INCH, footer_y, 1.2 * EMU_PER_INCH, 0.3 * EMU_PER_INCH)
    if source_tag and role not in ("title", "cover", "section", "agenda"):
        _mk([{"runs": [("源: " + source_tag, 900, False, "999999", True)]}],
            margin, footer_y - 0.24 * EMU_PER_INCH, sw - 2 * margin, 0.22 * EMU_PER_INCH)

    cmo = _sub(sld, P + "clrMapOvr")
    _sub(cmo, A + "masterClrMapping")
    return sld, image_rel, notes, missing_figs


def _notes_xml(notes_lines):
    n = ET.Element(P + "notes")
    csld = _sub(n, P + "cSld")
    sptree = _sub(csld, P + "spTree")
    nvg = _sub(sptree, P + "nvGrpSpPr")
    _sub(nvg, P + "cNvPr", {"id": "1", "name": ""})
    _sub(nvg, P + "cNvGrpSpPr")
    _sub(nvg, P + "nvPr")
    _sub(sptree, P + "grpSpPr")
    sp = _sub(sptree, P + "sp")
    nv = _sub(sp, P + "nvSpPr")
    _sub(nv, P + "cNvPr", {"id": "2", "name": "Notes"})
    _sub(nv, P + "cNvSpPr", {"txBox": "1"})
    _sub(nv, P + "nvPr")
    sppr = _sub(sp, P + "spPr")
    _sp_xfrm(sppr, 457200, 457200, 5943600, 6400800)
    _rect_geom(sppr)
    _sub(sppr, A + "noFill")
    txbody = _sub(sp, P + "txBody")
    _sub(txbody, A + "bodyPr")
    _sub(txbody, A + "lstStyle")
    text = "\n".join(notes_lines) if notes_lines else ""
    for line in (text.split("\n") if text else [""]):
        p = _sub(txbody, A + "p")
        _solid_run(p, line, 1200)
    cmo = _sub(n, P + "clrMapOvr")
    _sub(cmo, A + "masterClrMapping")
    return n


def _core_props(title):
    c = ET.Element("{http://schemas.openxmlformats.org/package/2006/metadata/core-properties}coreProperties")
    _sub(c, "{http://purl.org/dc/elements/1.1/}title", text=title or "")
    _sub(c, "{http://purl.org/dc/elements/1.1/}creator", text="academic-deck skill")
    return c


def _app_props():
    a = ET.Element("{http://schemas.openxmlformats.org/officeDocument/2006/extended-properties}Properties")
    _sub(a, "{http://schemas.openxmlformats.org/officeDocument/2006/extended-properties}Application", text="academic-deck")
    return a


def _content_types(slide_count, has_notes_master=True):
    t = ET.Element(CT + "Types")
    _sub(t, CT + "Default", {"Extension": "rels", "ContentType": "application/vnd.openxmlformats-package.relationships+xml"})
    _sub(t, CT + "Default", {"Extension": "xml", "ContentType": "application/xml"})
    for ext, ct in IMG_CT.items():
        _sub(t, CT + "Default", {"Extension": ext.lstrip("."), "ContentType": ct})
    _sub(t, CT + "Override", {"PartName": "/ppt/presentation.xml", "ContentType": CT_PRES})
    _sub(t, CT + "Override", {"PartName": "/ppt/slideMasters/slideMaster1.xml", "ContentType": CT_SLIDE_MASTER})
    _sub(t, CT + "Override", {"PartName": "/ppt/slideLayouts/slideLayout1.xml", "ContentType": CT_SLIDE_LAYOUT})
    _sub(t, CT + "Override", {"PartName": "/ppt/slideLayouts/slideLayout2.xml", "ContentType": CT_SLIDE_LAYOUT})
    _sub(t, CT + "Override", {"PartName": "/ppt/theme/theme1.xml", "ContentType": CT_THEME})
    if has_notes_master:
        _sub(t, CT + "Override", {"PartName": "/ppt/notesMasters/notesMaster1.xml", "ContentType": CT_NOTES_MASTER})
    for i in range(1, slide_count + 1):
        _sub(t, CT + "Override", {"PartName": "/ppt/slides/slide%d.xml" % i, "ContentType": CT_SLIDE})
        _sub(t, CT + "Override", {"PartName": "/ppt/notesSlides/notesSlide%d.xml" % i, "ContentType": CT_NOTES_SLIDE})
    _sub(t, CT + "Override", {"PartName": "/docProps/core.xml", "ContentType": CT_CORE})
    _sub(t, CT + "Override", {"PartName": "/docProps/app.xml", "ContentType": CT_APP})
    return t


def _root_rels():
    r = _rels_root()
    _add_rel(r, "rId1", RT_OFFICE_DOC, "ppt/presentation.xml")
    _add_rel(r, "rId2", RT_CORE, "docProps/core.xml")
    _add_rel(r, "rId3", RT_APP, "docProps/app.xml")
    return r


# ---------------------------------------------------------------------------
# 从零生成
# ---------------------------------------------------------------------------

def _write_slide_parts(zf, plan, layout_target, media_dir, start_index, notes_master_target):
    image_manifest = {}
    all_missing = []
    for offset, slide in enumerate(plan["slides"]):
        idx = start_index + offset
        sld, img_rels, notes, missing_figs = _slide_xml(plan, slide, media_dir)
        all_missing.extend({"slide": slide.get("id"), "page": idx, **m} for m in missing_figs)
        slide_img_rels = []
        for rel_id, resolved in img_rels:  # resolved 已是绝对路径且通过存在性/扩展名校验
            ext = os.path.splitext(resolved)[1].lower()
            media_name = "image%d%s" % (idx, ext)
            key = os.path.abspath(resolved)
            if key not in image_manifest:
                image_manifest[key] = media_name
                try:
                    with open(resolved, "rb") as f:
                        zf.writestr("ppt/media/" + media_name, f.read())
                except OSError as e:
                    all_missing.append({"slide": slide.get("id"), "page": idx,
                                        "path": resolved, "reason": "read_error:%s" % e})
            slide_img_rels.append((rel_id, image_manifest[key]))
        srels = _rels_root()
        _add_rel(srels, "rId1", RT_SLIDE_LAYOUT, layout_target)
        _add_rel(srels, "rId2", RT_NOTES_SLIDE, "../notesSlides/notesSlide%d.xml" % idx)
        for rid, media_name in slide_img_rels:
            _add_rel(srels, rid, RT_IMAGE, "../media/" + media_name)
        zf.writestr("ppt/slides/slide%d.xml" % idx, xml_bytes(sld))
        zf.writestr("ppt/slides/_rels/slide%d.xml.rels" % idx, xml_bytes(srels))
        n = _notes_xml(notes)
        zf.writestr("ppt/notesSlides/notesSlide%d.xml" % idx, xml_bytes(n))
        nrels = _rels_root()
        _add_rel(nrels, "rId1", RT_SLIDE, "../slides/slide%d.xml" % idx)
        if notes_master_target:
            _add_rel(nrels, "rId2", RT_NOTES_MASTER, notes_master_target)
        zf.writestr("ppt/notesSlides/_rels/notesSlide%d.xml.rels" % idx, xml_bytes(nrels))
    return image_manifest, all_missing


def _build_from_scratch(plan, out_path, media_dir):
    slides = plan["slides"]
    n = len(slides)
    sw, sh = plan["_size"]["w"], plan["_size"]["h"]

    notes_master_rid = n + 2  # rId1=master, rId2..rId(n+1)=slides, 随后 notesMaster 与 notesSlides
    pres = ET.Element(P + "presentation")
    sml = _sub(pres, P + "sldMasterIdLst")
    _sub(sml, P + "sldMasterId", {"id": "2147483648", R + "id": "rId1"})
    nml = _sub(pres, P + "notesMasterIdLst")
    _sub(nml, P + "notesMasterId", {R + "id": "rId%d" % notes_master_rid})
    sll = _sub(pres, P + "sldIdLst")
    for i in range(1, n + 1):
        _sub(sll, P + "sldId", {"id": str(255 + i), R + "id": "rId%d" % (i + 1)})
    _sub(pres, P + "sldSz", {"cx": str(int(sw)), "cy": str(int(sh)),
                             "type": "screen16x9" if sw / sh >= 1.7 else "screen4x3"})
    _sub(pres, P + "notesSz", {"cx": "6858000", "cy": "9144000"})
    _sub(pres, P + "defaultTextStyle")

    prels = _rels_root()
    _add_rel(prels, "rId1", RT_SLIDE_MASTER, "slideMasters/slideMaster1.xml")
    for i in range(1, n + 1):
        _add_rel(prels, "rId%d" % (i + 1), RT_SLIDE, "slides/slide%d.xml" % i)
    _add_rel(prels, "rId%d" % notes_master_rid, RT_NOTES_MASTER, "notesMasters/notesMaster1.xml")
    for i in range(1, n + 1):
        _add_rel(prels, "rId%d" % (notes_master_rid + i), RT_NOTES_SLIDE, "notesSlides/notesSlide%d.xml" % i)

    mrels = _rels_root()
    _add_rel(mrels, "rId1", RT_SLIDE_LAYOUT, "../slideLayouts/slideLayout1.xml")
    _add_rel(mrels, "rId2", RT_SLIDE_LAYOUT, "../slideLayouts/slideLayout2.xml")
    _add_rel(mrels, "rId3", RT_THEME, "../theme/theme1.xml")

    l1rels = _rels_root(); _add_rel(l1rels, "rId1", RT_SLIDE_MASTER, "../slideMasters/slideMaster1.xml")
    l2rels = _rels_root(); _add_rel(l2rels, "rId1", RT_SLIDE_MASTER, "../slideMasters/slideMaster1.xml")
    nm_rels = _rels_root(); _add_rel(nm_rels, "rId1", RT_THEME, "../theme/theme1.xml")

    zf = zipfile.ZipFile(out_path, "w", zipfile.ZIP_DEFLATED)
    try:
        zf.writestr("[Content_Types].xml", xml_bytes(_content_types(n)))
        zf.writestr("_rels/.rels", xml_bytes(_root_rels()))
        zf.writestr("docProps/core.xml", xml_bytes(_core_props(plan["meta"].get("title", ""))))
        zf.writestr("docProps/app.xml", xml_bytes(_app_props()))
        zf.writestr("ppt/presentation.xml", xml_bytes(pres))
        zf.writestr("ppt/_rels/presentation.xml.rels", xml_bytes(prels))
        zf.writestr("ppt/theme/theme1.xml", xml_bytes(default_theme_xml()))
        zf.writestr("ppt/slideMasters/slideMaster1.xml", xml_bytes(default_master_xml()))
        zf.writestr("ppt/slideMasters/_rels/slideMaster1.xml.rels", xml_bytes(mrels))
        zf.writestr("ppt/slideLayouts/slideLayout1.xml", xml_bytes(default_layout_xml("title", "Title")))
        zf.writestr("ppt/slideLayouts/slideLayout2.xml", xml_bytes(default_layout_xml("blank", "Blank")))
        zf.writestr("ppt/slideLayouts/_rels/slideLayout1.xml.rels", xml_bytes(l1rels))
        zf.writestr("ppt/slideLayouts/_rels/slideLayout2.xml.rels", xml_bytes(l2rels))
        zf.writestr("ppt/notesMasters/notesMaster1.xml", xml_bytes(default_notes_master_xml()))
        zf.writestr("ppt/notesMasters/_rels/notesMaster1.xml.rels", xml_bytes(nm_rels))
        _img, _missing = _write_slide_parts(zf, plan, "../slideLayouts/slideLayout2.xml", media_dir, 1,
                                            "../notesMasters/notesMaster1.xml")
    finally:
        zf.close()
    return _missing, 0


# ---------------------------------------------------------------------------
# 复用模板（保留视觉身份，extend 追加 / replace 替换）
# ---------------------------------------------------------------------------

def _template_layout_target(zf, pres_rel_bytes):
    prels_root = ET.fromstring(pres_rel_bytes) if pres_rel_bytes else None
    master_target = None
    if prels_root is not None:
        for r in prels_root:
            if r.get("Type") == RT_SLIDE_MASTER:
                master_target = r.get("Target")
                break
    if not master_target:
        return None, None
    master_path = master_target if master_target.startswith("ppt/") else "ppt/" + master_target
    master_dir = os.path.dirname(master_path)
    mrels_path = os.path.join(master_dir, "_rels", os.path.basename(master_path) + ".rels").replace("\\", "/")
    layout_paths = []
    if mrels_path in zf.namelist():
        mrels_root = ET.fromstring(zf.read(mrels_path))
        for r in mrels_root:
            if r.get("Type") == RT_SLIDE_LAYOUT:
                tgt = r.get("Target")
                lp = tgt if tgt.startswith("ppt/") else os.path.normpath(os.path.join(master_dir, tgt)).replace("\\", "/")
                layout_paths.append(lp)
    chosen = None
    for lp in layout_paths:
        if lp not in zf.namelist():
            continue
        try:
            lroot = ET.fromstring(zf.read(lp))
        except ET.ParseError:
            continue
        ltype = lroot.get("type", "")
        if ltype == "blank":
            chosen = lp; break
        if ltype in ("titleOnly", "obj", "tx") and chosen is None:
            chosen = lp
    if chosen is None and layout_paths:
        chosen = layout_paths[0]
    # 转换成品 rels 里的相对路径（相对 slides/_rels 目录）
    rel_target = "../" + chosen[len("ppt/"):] if chosen else "../slideLayouts/slideLayout1.xml"
    return chosen, rel_target


def _build_from_template(plan, out_path, template_path, media_dir, mode):
    with zipfile.ZipFile(template_path, "r") as src:
        names = src.namelist()
        existing_slide_nums = []
        if mode == "extend":
            for nm in names:
                m = re.match(r"ppt/slides/slide(\d+)\.xml$", nm)
                if m:
                    existing_slide_nums.append(int(m.group(1)))
            existing_slide_nums.sort()

        pres_path = "ppt/presentation.xml"
        pres_root = ET.fromstring(src.read(pres_path))
        pres_rel_path = "ppt/_rels/presentation.xml.rels"
        pres_rel_bytes = src.read(pres_rel_path) if pres_rel_path in names else b""
        _, layout_rel = _template_layout_target(src, pres_rel_bytes)

        used_rel = set()
        if pres_rel_bytes:
            for r in ET.fromstring(pres_rel_bytes):
                if r.get("Id"):
                    used_rel.add(r.get("Id"))
        max_slide_id = 255
        for sid in pres_root.iter(P + "sldId"):
            try:
                max_slide_id = max(max_slide_id, int(sid.get("id")))
            except (TypeError, ValueError):
                pass

        start_index = (max(existing_slide_nums) + 1) if existing_slide_nums else 1

        def next_rid():
            n = len(used_rel) + 1
            while ("rId%d" % n) in used_rel:
                n += 1
            used_rel.add("rId%d" % n)
            return "rId%d" % n

        zf = zipfile.ZipFile(out_path, "w", zipfile.ZIP_DEFLATED)
        try:
            skip_re = re.compile(r"(?:ppt/slides/slide\d+\.xml|ppt/slides/_rels/slide\d+\.xml\.rels"
                                 r"|ppt/notesSlides/notesSlide\d+\.xml|ppt/notesSlides/_rels/notesSlide\d+\.xml\.rels)$")
            for nm in names:
                if nm in (pres_path, pres_rel_path, "[Content_Types].xml"):
                    continue
                if mode == "replace" and skip_re.match(nm):
                    continue
                zf.writestr(nm, src.read(nm))

            # 先分配新 slide/notes 关系 Id（替换模式先移除旧关系），再回填 sldId
            prels_root = ET.fromstring(pres_rel_bytes) if pres_rel_bytes else _rels_root()
            if mode == "replace":
                for r in list(prels_root):
                    if r.get("Type") in (RT_SLIDE, RT_NOTES_SLIDE):
                        prels_root.remove(r)
            slide_rel_map = {}
            for i, slide in enumerate(plan["slides"]):
                idx = start_index + i
                rid = next_rid()
                _add_rel(prels_root, rid, RT_SLIDE, "slides/slide%d.xml" % idx)
                slide_rel_map[idx] = rid
            for idx in slide_rel_map:
                nrid = next_rid()
                _add_rel(prels_root, nrid, RT_NOTES_SLIDE, "notesSlides/notesSlide%d.xml" % idx)
            zf.writestr(pres_rel_path, xml_bytes(prels_root))

            # presentation.xml：replace 清空旧 sldIdLst 子项（保留其 schema 位置）；extend 保留；再追加新页
            sll = pres_root.find(P + "sldIdLst")
            if sll is None:
                sll = ET.Element(P + "sldIdLst")
                anchor = pres_root.find(P + "sldSz")
                if anchor is not None:
                    pres_root.insert(list(pres_root).index(anchor), sll)
                else:
                    pres_root.append(sll)
            elif mode == "replace":
                for child in list(sll):
                    sll.remove(child)
            for i, slide in enumerate(plan["slides"]):
                idx = start_index + i
                max_slide_id += 1
                _sub(sll, P + "sldId", {"id": str(max_slide_id), R + "id": slide_rel_map[idx]})
            zf.writestr(pres_path, xml_bytes(pres_root))

            # content types：replace 移除旧 slide/notes override；extend 保留；再追加新
            ct_path = "[Content_Types].xml"
            ct_root = ET.fromstring(src.read(ct_path))
            if mode == "replace":
                for o in list(ct_root):
                    pn = o.get("PartName", "")
                    if re.search(r"/(slides/slide|notesSlides/notesSlide)\d+\.xml$", pn):
                        ct_root.remove(o)
            for i, slide in enumerate(plan["slides"]):
                idx = start_index + i
                _sub(ct_root, CT + "Override", {"PartName": "/ppt/slides/slide%d.xml" % idx, "ContentType": CT_SLIDE})
                _sub(ct_root, CT + "Override", {"PartName": "/ppt/notesSlides/notesSlide%d.xml" % idx, "ContentType": CT_NOTES_SLIDE})
            zf.writestr(ct_path, xml_bytes(ct_root))

            notes_master_target = "../notesMasters/notesMaster1.xml"
            has_notes_master = any(re.match(r"ppt/notesMasters/notesMaster\d+\.xml$", n) for n in names)
            if not has_notes_master:
                notes_master_target = None
            _img, _missing = _write_slide_parts(zf, plan, layout_rel, media_dir, start_index, notes_master_target)
        finally:
            zf.close()
    return _missing, len(existing_slide_nums)


# ---------------------------------------------------------------------------
# 入口
# ---------------------------------------------------------------------------

def _validate_plan(plan):
    assert isinstance(plan, dict), "plan must be object"
    assert plan.get("slides"), "slides required"
    meta = plan.get("meta") or {}
    sz = meta.get("slide_size") or {}
    theme = meta.get("theme") or {}
    fonts = theme.get("fonts") or {}
    colors = theme.get("colors") or {}
    plan["_size"] = {"w": sz.get("w", 12192000), "h": sz.get("h", 6858000)}
    plan["_theme"] = {
        "fonts": {"title": fonts.get("title"), "body": fonts.get("body"), "ea": fonts.get("ea")},
        "colors": {"accent": colors.get("accent"), "text": colors.get("text")},
        "footer": theme.get("footer"),
    }
    plan["_page_numbers"] = {s.get("id"): i + 1 for i, s in enumerate(plan["slides"])}
    return plan


def build(plan_path, out_path, template=None, mode="extend", media_dir=None):
    with open(plan_path, "r", encoding="utf-8-sig") as f:
        plan = json.load(f)
    plan = _validate_plan(plan)
    if media_dir is None:
        media_dir = os.path.dirname(os.path.abspath(plan_path))
    out_abs = os.path.abspath(out_path)
    os.makedirs(os.path.dirname(out_abs) or ".", exist_ok=True)
    if template and os.path.exists(template):
        missing_figs, preserved = _build_from_template(plan, out_abs, template, media_dir, mode)
        tpl_used = template
    else:
        missing_figs, preserved = _build_from_scratch(plan, out_abs, media_dir)
        tpl_used = None

    evidence = []
    for s in plan["slides"]:
        evidence.append({
            "slide_id": s.get("id"),
            "page": plan["_page_numbers"].get(s.get("id")),
            "role": s.get("role"),
            "title": s.get("title"),
            "sources": s.get("evidence") or [],
            "notes": s.get("notes") or [],
        })
    ev_path = os.path.splitext(out_abs)[0] + ".evidence.json"
    with open(ev_path, "w", encoding="utf-8") as f:
        json.dump({"case_id": plan["meta"].get("case_id"), "slides": evidence}, f, ensure_ascii=False, indent=2)

    rendered_nums = set()
    for s in plan["slides"]:
        for e in (s.get("evidence") or []):
            for t in _flatten_text(e):
                rendered_nums.update(extract_numbers(t))
    report = {
        "case_id": plan["meta"].get("case_id"),
        "output": out_abs,
        "template_used": tpl_used,
        "mode": mode if tpl_used else "from_scratch",
        "planned_slides": len(plan["slides"]),
        "preserved_slides": preserved,
        "total_slides": len(plan["slides"]) + preserved,
        "slide_roles": [s.get("role") for s in plan["slides"]],
        "evidence_slides": sum(1 for s in plan["slides"] if s.get("evidence")),
        "rendered_number_literals": sorted(rendered_nums),
        "missing_figures": missing_figs,
        "note": "numbers must be traceable to source text; verify before delivery",
    }
    rep_path = os.path.splitext(out_abs)[0] + ".build_report.json"
    with open(rep_path, "w", encoding="utf-8") as f:
        json.dump(report, f, ensure_ascii=False, indent=2)
    return report, ev_path, rep_path


def main(argv):
    ap = argparse.ArgumentParser(description="Build editable academic PPTX from deck_plan.json")
    ap.add_argument("--plan", required=True)
    ap.add_argument("--out", required=True)
    ap.add_argument("--template", default=None)
    ap.add_argument("--mode", choices=["extend", "replace"], default="extend")
    ap.add_argument("--media-dir", default=None)
    a = ap.parse_args(argv)
    report, ev, rep = build(a.plan, a.out, a.template, a.mode, a.media_dir)
    print(json.dumps(report, ensure_ascii=False, indent=2))
    print("evidence:", ev)
    print("report:", rep)


if __name__ == "__main__":
    main(sys.argv[1:])

```

## 六、scripts/render_check.py
```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
render_check.py — 学术 PPT 渲染校验 + 版本快照 + 逐页 diff（纯标准库）。

职责（确定性、可复跑）：
  1) 用 LibreOffice 把 .pptx 导出为 .pdf（office-renderer）。
  2) 用 pdftoppm 把 .pdf 逐页渲染为 .png（pdf-render-tool）。
  3) 用 pdftotext 抽取渲染文本，与 deck_plan 期望文本比对，检出被裁切/溢出的文字；
     再用 -bbox 检查文字是否越过页面边界。
  4) 可选 pdffonts 检查字体嵌入/替换（font-discovery）。
  5) 把本轮 pptx/pdf/png/plan 快照到 versions/v<N>/，并相对上一版计算逐页 diff，
     追加写入 change_log.json。

每个步骤在工具缺失时优雅降级并如实报告，绝不伪造渲染结果。

用法：
  python render_check.py --pptx deck.pptx --plan deck_plan.json \
      --out-dir render_out --version-dir versions [--source-text paper.txt]
"""
import argparse
import hashlib
import json
import os
import re
import shutil
import subprocess
import sys

EMU = 914400


def _which(*names):
    for n in names:
        p = shutil.which(n)
        if p:
            return p
    return None


def _run(cmd, timeout=120):
    try:
        r = subprocess.run(cmd, stdout=subprocess.PIPE, stderr=subprocess.PIPE, timeout=timeout)
        return r.returncode, r.stdout, r.stderr
    except FileNotFoundError:
        return None, b"", b"not found: %s" % cmd[0].encode()
    except Exception as e:
        return None, b"", str(e).encode()


def _sha256(path):
    h = hashlib.sha256()
    with open(path, "rb") as f:
        for chunk in iter(lambda: f.read(65536), b""):
            h.update(chunk)
    return h.hexdigest()


def find_tools():
    tools = {
        "soffice": _which("soffice", "libreoffice", "soffice.com"),
        "pdftoppm": _which("pdftoppm"),
        "pdftotext": _which("pdftotext"),
        "pdffonts": _which("pdffonts"),
    }
    return tools


def convert_to_pdf(soffice, pptx, out_dir):
    os.makedirs(out_dir, exist_ok=True)
    code, out, err = _run([soffice, "--headless", "--convert-to", "pdf", "--outdir", out_dir, pptx], timeout=180)
    pdf = os.path.join(out_dir, os.path.splitext(os.path.basename(pptx))[0] + ".pdf")
    ok = code == 0 and os.path.exists(pdf)
    return {"ok": ok, "pdf": pdf if ok else None, "detail": (err or out).decode("utf-8", "replace")[:500]}


def pdf_to_png(pdftoppm, pdf, out_dir):
    os.makedirs(out_dir, exist_ok=True)
    code, out, err = _run([pdftoppm, "-png", "-r", "100", pdf, os.path.join(out_dir, "slide")], timeout=180)
    pngs = sorted([os.path.join(out_dir, f) for f in os.listdir(out_dir) if f.startswith("slide-") and f.endswith(".png")])
    return {"ok": code == 0 and bool(pngs), "pngs": pngs, "detail": (err or out).decode("utf-8", "replace")[:500]}


def pdf_text_and_boxes(pdftotext, pdf):
    code, txt, err = _run([pdftotext, "-layout", pdf, "-"], timeout=120)
    text = txt.decode("utf-8", "replace") if code == 0 else ""
    code2, bbox, err2 = _run([pdftotext, "-bbox", pdf, "-"], timeout=120)
    boxes = bbox.decode("utf-8", "replace") if code2 == 0 else ""
    pages = {}
    if boxes:
        cur = None
        for line in boxes.splitlines():
            pm = re.match(r'<page width="([\d.]+)" height="([\d.]+)">', line)
            if pm:
                cur = {"w": float(pm.group(1)), "h": float(pm.group(2)), "words": []}
                pages[len(pages) + 1] = cur
                continue
            wm = re.match(r'<word xMin="([\d.-]+)" yMin="([\d.-]+)" xMax="([\d.-]+)" yMax="([\d.-]+)">', line)
            if wm and cur is not None:
                cur["words"].append(tuple(float(wm.group(i)) for i in range(1, 5)))
    return {"text": text, "pages": pages, "detail": (err or err2).decode("utf-8", "replace")[:300]}


def check_overflow(pages, margin_pt=3):
    """返回越过页面边界的文字实例（word bbox 超出 page 尺寸）。"""
    issues = []
    for pno, pg in pages.items():
        for (x0, y0, x1, y1) in pg["words"]:
            if x1 > pg["w"] + margin_pt or y1 > pg["h"] + margin_pt or x0 < -margin_pt or y0 < -margin_pt:
                issues.append({"page": pno, "bbox": [x0, y0, x1, y1], "page_size": [pg["w"], pg["h"]]})
    return issues


def _tokens(s):
    # 规范化后取「显著词」：长度>=2 的字母数字串，或单个汉字
    toks = re.findall(r"[A-Za-z0-9][A-Za-z0-9._%+\-/]{1,}|[\u4e00-\u9fff]", s)
    return [t.lower() for t in toks]


def expected_texts(plan):
    out = []
    for s in plan.get("slides", []):
        for k in ("title", "subtitle", "claim", "caption"):
            if s.get(k):
                out.append(s[k])
        for b in s.get("bullets", []):
            t = b.get("text") if isinstance(b, dict) else str(b)
            if t:
                out.append(t)
        for row in (s.get("table") or {}).get("rows", []):
            for c in row:
                out.append(str(c))
    return out


def missing_text_check(rendered_text, plan):
    exp_tokens = set()
    for t in expected_texts(plan):
        exp_tokens.update(_tokens(t))
    rendered = rendered_text.lower()
    # CJK 无空格：按字符出现判定；拉丁按词判定
    missing = []
    for t in exp_tokens:
        if re.fullmatch(r"[\u4e00-\u9fff]", t):
            if t not in rendered:
                missing.append(t)
        else:
            if not re.search(r"(?<![A-Za-z0-9])" + re.escape(t) + r"(?![A-Za-z0-9])", rendered):
                missing.append(t)
    return sorted(missing)


def diff_plans(prev, cur):
    """相对上一版 deck_plan 的逐页 diff。"""
    prev_map = {s.get("id"): s for s in (prev or {}).get("slides", [])}
    cur_map = {s.get("id"): s for s in cur.get("slides", [])}
    changes = []
    for sid, s in cur_map.items():
        if sid not in prev_map:
            changes.append({"slide_id": sid, "change": "added", "title": s.get("title")})
            continue
        p = prev_map[sid]
        for k in ("title", "claim", "subtitle"):
            if p.get(k) != s.get(k):
                changes.append({"slide_id": sid, "change": "modified", "field": k})
        pb = p.get("bullets") or []
        cb = s.get("bullets") or []
        if json.dumps(pb, ensure_ascii=False, sort_keys=True) != json.dumps(cb, ensure_ascii=False, sort_keys=True):
            changes.append({"slide_id": sid, "change": "modified", "field": "bullets"})
        if json.dumps(p.get("figure") or {}, ensure_ascii=False, sort_keys=True) != json.dumps(s.get("figure") or {}, ensure_ascii=False, sort_keys=True):
            changes.append({"slide_id": sid, "change": "modified", "field": "figure"})
        if json.dumps(p.get("notes") or [], ensure_ascii=False) != json.dumps(s.get("notes") or [], ensure_ascii=False):
            changes.append({"slide_id": sid, "change": "modified", "field": "notes"})
    for sid in prev_map:
        if sid not in cur_map:
            changes.append({"slide_id": sid, "change": "removed", "title": prev_map[sid].get("title")})
    return changes


def main(argv):
    ap = argparse.ArgumentParser()
    ap.add_argument("--pptx", required=True)
    ap.add_argument("--plan", required=True)
    ap.add_argument("--out-dir", required=True)
    ap.add_argument("--version-dir", default="versions")
    ap.add_argument("--source-text", default=None)
    ap.add_argument("--note", default="")
    a = ap.parse_args(argv)

    with open(a.plan, "r", encoding="utf-8-sig") as f:
        plan = json.load(f)

    tools = find_tools()
    os.makedirs(a.out_dir, exist_ok=True)
    result = {
        "pptx": os.path.abspath(a.pptx),
        "tools": {k: bool(v) for k, v in tools.items()},
        "render": {}, "fonts": {}, "overflow": [], "missing_text": [],
        "source_number_check": {}, "version": None, "diff": [],
    }

    # 1) 导出 PDF
    if tools["soffice"]:
        result["render"]["pdf"] = convert_to_pdf(tools["soffice"], a.pptx, a.out_dir)
        pdf = result["render"]["pdf"].get("pdf")
    else:
        result["render"]["pdf"] = {"ok": False, "pdf": None, "detail": "soffice not found; use office-renderer tool"}
        pdf = None

    # 2) PDF -> PNG
    if pdf and tools["pdftoppm"]:
        result["render"]["png"] = pdf_to_png(tools["pdftoppm"], pdf, a.out_dir)
    elif pdf:
        result["render"]["png"] = {"ok": False, "pngs": [], "detail": "pdftoppm not found; use pdf-render-tool"}

    # 3) 文本/边界校验
    if pdf and tools["pdftotext"]:
        t = pdf_text_and_boxes(tools["pdftotext"], pdf)
        result["overflow"] = check_overflow(t["pages"])
        result["missing_text"] = missing_text_check(t["text"], plan)
        result["render"]["rendered_chars"] = len(t["text"])
    elif pdf:
        result["missing_text"] = ["pdftotext unavailable; cannot verify text"]

    # 4) 字体
    if pdf and tools["pdffonts"]:
        code, out, err = _run([tools["pdffonts"], pdf], timeout=60)
        result["fonts"]["list"] = out.decode("utf-8", "replace")[:2000] if code == 0 else (err or out).decode("utf-8", "replace")[:500]
        result["fonts"]["ok"] = code == 0
    else:
        result["fonts"]["ok"] = None
        result["fonts"]["note"] = "pdffonts unavailable; use font-discovery tool"

    # 5) 源文本数字一致性（可选）
    if a.source_text and os.path.exists(a.source_text):
        with open(a.source_text, "r", encoding="utf-8", errors="replace") as f:
            src = f.read()
        nums = set()
        for t in expected_texts(plan):
            nums.update(re.findall(r"-?\d+(?:\.\d+)?%?", t))
        result["source_number_check"] = {
            "numbers_on_slides": sorted(nums),
            "missing_from_source": sorted([n for n in nums if n not in src]),
        }

    # 6) 版本快照 + diff
    os.makedirs(a.version_dir, exist_ok=True)
    existing = sorted([d for d in os.listdir(a.version_dir) if re.match(r"v\d+$", d)],
                      key=lambda x: int(x[1:]))
    prev_plan = None
    if existing:
        prev_dir = os.path.join(a.version_dir, existing[-1])
        prev_plan_path = os.path.join(prev_dir, "deck_plan.json")
        if os.path.exists(prev_plan_path):
            with open(prev_plan_path, "r", encoding="utf-8-sig") as f:
                prev_plan = json.load(f)
    new_v = "v%d" % (int(existing[-1][1:]) + 1 if existing else 1)
    vdir = os.path.join(a.version_dir, new_v)
    os.makedirs(vdir, exist_ok=True)
    shutil.copy2(a.pptx, os.path.join(vdir, os.path.basename(a.pptx)))
    if pdf:
        shutil.copy2(pdf, os.path.join(vdir, os.path.basename(pdf)))
    for p in result["render"].get("png", {}).get("pngs", []) or []:
        shutil.copy2(p, os.path.join(vdir, os.path.basename(p)))
    shutil.copy2(a.plan, os.path.join(vdir, "deck_plan.json"))
    result["diff"] = diff_plans(prev_plan, plan) if prev_plan is not None else []
    result["version"] = new_v

    # 7) 输出校验报告
    report_path = os.path.join(a.out_dir, "render_check.json")
    with open(report_path, "w", encoding="utf-8") as f:
        json.dump(result, f, ensure_ascii=False, indent=2)

    # 8) 追加 change_log
    log_path = os.path.join(a.version_dir, "change_log.json")
    log = []
    if os.path.exists(log_path):
        with open(log_path, "r", encoding="utf-8") as f:
            log = json.load(f)
    log.append({
        "version": new_v,
        "pptx_sha256": _sha256(a.pptx),
        "note": a.note,
        "overflow_count": len(result["overflow"]),
        "missing_text_count": len(result["missing_text"]),
        "diff": result["diff"],
    })
    with open(log_path, "w", encoding="utf-8") as f:
        json.dump(log, f, ensure_ascii=False, indent=2)

    print(json.dumps(result, ensure_ascii=False, indent=2))
    return 0


if __name__ == "__main__":
    sys.exit(main(sys.argv[1:]))

```

## 七、scripts/replot_figure.py
```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
replot_figure.py — 从论文中明确给出的数据重绘图表（确定性，不造数）。

约束：只接受调用方显式传入的数据点；数据必须来自论文的表格/正文/补充材料，
并在 --meta 中写明来源定位（locator + quote）。禁止猜测或补点。

输入 figure_spec.json：
{
  "kind": "line|bar|scatter",
  "title": "图标题（与原文一致，可省略）",
  "xlabel": "x 轴标签（与原文一致）",
  "ylabel": "y 轴标签（与原文一致）",
  "series": [
    {"label": "图例（原文）", "x": [0,1,2,3], "y": [0.0,1.0,4.0,9.0], "marker": "o"}
  ],
  "errors": {"label": ["std"], "yerr": [[...], [...]]},   // 可选，误差棒
  "meta": {"source": "Table 2", "quote": "x=[0,1,2,3], y=[0,1,4,9]"}
}

用法：
  python replot_figure.py --spec figure_spec.json --out media/fig_replot.png [--size 5,3.2 --dpi 150]

依赖 matplotlib（运行环境 scientific-python 已提供）。
"""
import argparse
import json
import sys


def main(argv):
    ap = argparse.ArgumentParser()
    ap.add_argument("--spec", required=True)
    ap.add_argument("--out", required=True)
    ap.add_argument("--size", default="5,3.2")
    ap.add_argument("--dpi", type=int, default=150)
    a = ap.parse_args(argv)

    with open(a.spec, "r", encoding="utf-8-sig") as f:
        spec = json.load(f)

    import matplotlib
    matplotlib.use("Agg")
    import matplotlib.pyplot as plt

    w, h = [float(x) for x in a.size.split(",")]
    fig, ax = plt.subplots(figsize=(w, h))

    kind = spec.get("kind", "line")
    for s in spec.get("series", []):
        x = s.get("x", [])
        y = s.get("y", [])
        label = s.get("label", "")
        marker = s.get("marker", "o")
        if kind == "bar":
            ax.bar(x, y, label=label)
        elif kind == "scatter":
            ax.scatter(x, y, label=label, marker=marker)
        else:
            yerr = None
            if spec.get("errors"):
                yerr = spec["errors"].get("yerr")
            ax.errorbar(x, y, yerr=yerr, label=label, marker=marker, linestyle="-" if kind == "line" else "None")

    if spec.get("title"):
        ax.set_title(spec["title"])
    if spec.get("xlabel"):
        ax.set_xlabel(spec["xlabel"])
    if spec.get("ylabel"):
        ax.set_ylabel(spec["ylabel"])
    if any(s.get("label") for s in spec.get("series", [])):
        ax.legend()
    fig.tight_layout()
    fig.savefig(a.out, dpi=a.dpi)
    plt.close(fig)

    meta = spec.get("meta", {})
    print(json.dumps({
        "output": a.out,
        "kind": kind,
        "n_series": len(spec.get("series", [])),
        "source": meta.get("source", ""),
        "quote": meta.get("quote", ""),
    }, ensure_ascii=False, indent=2))
    return 0


if __name__ == "__main__":
    sys.exit(main(sys.argv[1:]))

```

## 八、assets/sample_deck_plan.json
```json
{
  "meta": {
    "case_id": "example-case-000",
    "title": "示例：从论文到可核验汇报稿",
    "source_title": "Example Paper (示意，非正式案例)",
    "audience": "peer",
    "talk_minutes": 10,
    "theme": {
      "fonts": {"title": "Calibri", "body": "Calibri", "ea": "Noto Sans CJK SC"},
      "colors": {"accent": "2E74B5", "text": "333333"},
      "footer": "Example Paper (示意)"
    }
  },
  "slides": [
    {
      "id": "s1",
      "role": "title",
      "title": "示例演示稿标题",
      "subtitle": "副标题：受众与场合",
      "claim": "本页一句话说明主旨",
      "notes": ["开场备注。"]
    },
    {
      "id": "s2",
      "role": "research_question",
      "title": "研究问题",
      "claim": "一句话问题。",
      "bullets": [
        {"text": "要点一（逐字数字示例：12.5%）", "level": 0},
        {"text": "要点二", "level": 0}
      ],
      "evidence": [{"locator": "Section 1", "quote": "12.5%", "kind": "text"}],
      "notes": ["本页讲解备注。"]
    },
    {
      "id": "s3",
      "role": "results",
      "title": "关键结果",
      "claim": "一句话结果。",
      "bullets": [{"text": "结果支撑点", "level": 0}],
      "figure": {"path": "media/fig1.png", "caption": "Fig 1: 示意（非正式结果）", "kind": "original"},
      "evidence": [{"locator": "Fig 1", "quote": "verbatim figure caption", "kind": "figure"}],
      "notes": ["结果页备注。"]
    }
  ]
}

```

## 九、SUBMISSION.md（作品自述）
# SUBMISSION — 学术 PPT 生成与编辑（challenge ppt-6ad93034）

## 好任务：解决什么真实问题，为什么值得做

科研人员反复把同一份论文/材料「翻译」成幻灯片（组会、开题、答辩、评审、基金），难点不在复制段落，而在**取舍与重排**：哪些结果单独成页、方法压到几条、图 3 和图 4 谁先出现、一页放几个要点听众才跟得上。现有 Agent 在这个场景的失败高度集中：整段粘贴导致页面压满；关键数字按印象取整、图注与图上标注对不上；插图用占位图或凭空曲线；覆盖模板字体/配色/页脚；改一页改坏母版；导出 PDF 后字体被替换、文字溢出、图片被裁；多轮迭代后说不清哪版是交付版。

这些问题共同的根因是：**生成与校验没有与「事实来源」和「模板约束」绑定**。因此一个「可核验、可复跑」的学术 PPT 生成与编辑能力，是真实、高频、可检查的需求。

## 好作品：方案与 Skill 怎么用

本作品是一个可被 Agent 调用的 Skill（`academic-deck`），把「论文 → 可编辑、可核验的汇报稿」做成确定性管线：

- **输入**：case.json（case_id、论文/材料路径、受众、时长、页数上限、模板/起始 deck、output_contract）+ 论文 PDF/材料。
- **关键流程**（6 阶段）：
  1. 读契约 → 2. 抽源文本与图表 → 3. 生成结构化页计划 `deck_plan.json`（唯一依赖模型判断，逐字引用 + 页级证据定位；该文件同时是**页级金标准**）→ 4. `build_deck.py` 确定性生成可编辑 .pptx（含演讲备注、页级证据标签、模板复用/从零生成、图表嵌入），`replot_figure.py` 从论文明确数据重绘图表 → 5. `render_check.py` 用 LibreOffice 导出 PDF、pdftoppm 逐页 PNG、pdftotext 比对「渲染文本 vs 金标准期望文本」以检出溢出/裁切 → 6. 汇总 `result.json` 与全部交付物。
- **核心设计**：
  - 页面文本全部用**绝对定位文本框**，即使模板版式缺失也不塌版；有模板时复用其母版/版式/主题，只新增内容页与备注页，不破坏母版。
  - 数字/图表/引文**逐字绑定证据定位**；查不到即标 `UNKNOWN`，绝不编造、绝不取整。
  - 每次修改都落在 `deck_plan.json`，由脚本重建，版本快照 + 逐页 diff + change_log 全程留痕，可复跑、可回退。
- **输出**：可编辑 .pptx + `evidence.json`（页级证据映射）+ `build_report.json` + `render_check.json` + 逐页 PNG 预览 + `change_log.json` + `result.json`（output_contract 全字段 + case_id + status/sources/uncertainty/change_records）。
- **适用边界**：覆盖学术页面生成、内容编辑、图表插入、演示稿迭代、模板约束与导出渲染；不负责文献综述、数据可视化算法本身、文字润色或 PPT 软件开发。
- **最小示例**：见 SKILL.md 第 7 节与 `assets/sample_deck_plan.json`（均已标注为示意）。

## 好效果：有无对比，效果如何

与「基础 Agent 直接把论文段落塞进文本框」的基线相比，本 Skill 的增益体现在三个可核验的方面：

1. **质量增益**：基线易出现整段粘贴、数字取整、占位图、模板被覆盖；本 Skill 强制「一页一个主张 + 逐字引用 + 页级证据 + 模板约束 + 渲染溢出校验」，同一输入下页数与页序稳定、数字与原文一致、导出件齐备。
2. **效率增益**：构建与校验由脚本完成，溢出/裁切在导出后自动检出并按规则修复，减少返工页数与人工复查轮次；版本与 diff 记录使「改错可回退、可定位哪版是交付版」。
3. **增益可验证**：`build_report.json` 列出页上数字字面量、`render_check.json --source-text` 核对数字是否出现在源文本、`change_log.json` 记录逐版 diff；这些记录支撑独立复核与复跑，而非文字自述。

（平台固定 3 个案例、基础 Agent/Skill Agent 对照由组织方运行；以上效果以实际运行证据为准。）


## 十、GITHUB_URL.txt（本次作品定位）
```text
https://github.com/lx333444/bohrium-challenges-playground-round2
challenge-ppt-6ad93034-学术PPT生成与编辑_SKILL_v1.md

```
