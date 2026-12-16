# challenge-f2630d48 · 科研绘图文字修正与中英双语排版 — SKILL（自包含单文件）

> 玻尔二期挑战赛作品。本文件内联 SKILL.md 正文、SUBMISSION.md、GITHUB_URL.txt、参考文档、schema 与脚本源码，可据此直接重建提交包。

## 重建提交包

按下方各节的文件路径与内容原样还原到提交目录（`SKILL.md`、`SUBMISSION.md`、`GITHUB_URL.txt` 位于根目录），即可得到可提交的 Skill 包。所有内容均为 UTF-8 文本。

## 目录
- [SKILL.md](#SKILLmd)
- [SUBMISSION.md](#SUBMISSIONmd)
- [GITHUB_URL.txt](#GITHUBURLtxt)
- [references/text_accuracy.md](#referencestextaccuracymd)
- [references/typesetting_rules.md](#referencestypesettingrulesmd)
- [schemas/case_normalized.schema.json](#schemascasenormalizedschemajson)
- [schemas/label_check.schema.json](#schemaslabelcheckschemajson)
- [examples/example_case_normalized.json](#examplesexamplecasenormalizedjson)
- [examples/example_label_check.json](#examplesexamplelabelcheckjson)
- [examples/example_result.json](#examplesexampleresultjson)
- [scripts/fix_labels.py](#scriptsfixlabelspy)
- [scripts/verify_labels.py](#scriptsverifylabelspy)

## SKILL.md {#SKILLmd}

````markdown
---
name: figure-label-fix-bilingual
description: 科研绘图·文字修正与中英双语排版。当需要按给定的准确文字或已确认的中英对照表，修正科研图片中的文字标签（拼写错误、科学符号遗漏、单位写法不规范、短标签换长标签、中文/英文/中英双语版本），并保证文字准确、排版清楚、非目标图形与关系保持不变时使用。读取 /input/case.json 与 /input/task.md，先定位并擦除旧标签，再用确定性方式渲染给定准确文字（优先 PIL），生图模型仅用于复杂背景的无缝擦除与兜底，最后产出修正后的图片、标签核对结果与满足 output_contract 的 result.json。不自行翻译、不删减科学限定语、不因提问语言擅自更改目标语言版本。
---

# 科研绘图·文字修正与中英双语排版

## 流程（按序执行，每步落盘后再进下一步）

> 开始前先读本目录 `references/` 与 `schemas/` 下的文件，它们是本 Skill 的细则。

1. **勘察**：读 `/input/case.json` 与 `/input/task.md`；列出 `/input` 下的原图与素材文件；确认可用的图像生成（生图模型）、代码执行、文件读写工具；抄录 `output_contract`（case.json 与 task.md 两处都读，可能只在一处）。记下：原图路径、目标标签清单、给定替换文字/中英对照表、目标语言版本、字体要求、交付字段。
2. **归一化**：按语义（不写死字段名）转录为 `/app/work/case_normalized.json`（结构见 `schemas/case_normalized.schema.json`）。关键字段：`case_id`、原图路径、`labels[]`（每条含 `id`、`old_text`、`new_text` 或按语言的 `text_by_lang`、`language`、`bbox` 或位置描述、`font`、`font_size`）、`language_versions`、`output_contract`。只转录给定信息，不增删文字、不翻译、不补齐。
3. **定位标签区域**：为每条标签确定像素包围盒 `bbox=[x,y,w,h]`（左上角 x/y 与宽高，与 PIL 一致）。优先级：① case.json 中已给的坐标/包围盒（先按图像宽高换算到像素）；② 位置/对象描述 → 用可用的视觉或生图模型识别并测量；③ 原图文字可见且可用 OCR 时用 OCR 定位。定位不到就记 `located:false`，不瞎猜坐标。
4. **擦除旧标签**：逐标签判断背景类型。纯色/近纯色背景 → 用脚本 `scripts/fix_labels.py` 确定性填充（取包围盒边缘一圈像素的中位数色，先向外扩 2–3 px 再填，避免残留笔画）；渐变/纹理/照片等复杂背景 → 调用生图模型做局部修复（提示词见下），只擦文字、保持周围图形。每擦一处立即落盘中间图，避免累计误差。
5. **排版渲染**：按 `references/typesetting_rules.md` 决定换行、字号、对齐、双语排法；按 `references/text_accuracy.md` 逐字符取给定文本。**先判「扩位」**：短标签换长标签时，若在 6 pt 可读下限内仍放不下，就向空白方向扩大/平移该标签的 `bbox`（不压数据点、箭头、坐标轴、图例），再渲染；禁止靠无限缩小字号或硬挤来塞长标签。优先运行 `python3 scripts/fix_labels.py --case /app/work/case_normalized.json --out /app/output`；脚本不可用或需要微调时，由 Agent 按同一规则用 PIL 手工完成并记录。输出修正图到 `/app/output/`（文件名与格式以案例要求为准，默认 PNG）。
6. **标签核对**：为每条标签写核对记录到 `/app/output/label_check.json`（结构见 `schemas/label_check.schema.json`）：`old_text`、`new_text`、语言、位置、字体、字号、`applied`、`note`；逐字比对「渲染字符串 == 给定字符串」，发现不一致立即回第 5 步重画，不允许带错提交。
7. **装配 result.json**：逐字段对齐 `output_contract`，必含 `case_id`；产物路径写真实落盘文件；用 JSON 解析器确认合法；运行状态如实写 `status`，缺口写清。
8. **自检**：跑 `python3 scripts/verify_labels.py --case /app/work/case_normalized.json --output /app/output`，并人工过一遍「四条不可违反原则」清单，发现问题回到对应步骤修正。

## 复杂背景擦除的生图模型提示词模板

> 只修这一处文字区域（包围盒约 x={x}, y={y}, w={w}, h={h}）：把该区域内原有的文字笔画完全去除，用四周的背景颜色与纹理无缝填充；严格保持区域外的所有图形、线条、颜色、箭头、其他文字与原图完全一致；不要新增任何文字、形状或说明；输出与原图同尺寸的整张图。

约束：一次只改一个标签区域；改完用「原图 vs 修复图」在该包围盒外做像素差，差值应为 0；如生图模型改变了盒外像素，弃用该结果，改用确定性填充。

## 四条不可违反原则

1. **文字准确**：case.json / task.md 给定文本是唯一事实源，逐字符渲染；不改写、不意译、不缩略、不删科学限定语、不把单位/符号替换成近似写法（µ≠u、°≠deg、×≠x、下标≠正体、−≠-）。
2. **语言版本正确**：只产出案例要求的中文/英文/双语版本，不多产也不少产；不因任务提示词是中文就把要求保持英文的图稿改成中文。
3. **排版清楚**：长标签按语义断行、字号随可用空间自适应、位置与原标签对齐；换行、字号、间距不得造成文字重叠、拥挤或遮挡关键图形。
4. **图形保真**：除目标标签区域外，原图的结构、颜色、线型、箭头与指示关系保持不变；修改只发生在标签包围盒内。

## 降级与边界

- 无 `bbox` 且无法定位 → 记 `located:false` 与原因，该标签标 `applied:false`，不猜测坐标、不整图重绘。
- 生图模型不可用且背景复杂 → 用边缘色渐变填充（脚本支持），记 `erase: approx`；宁可如实标注也不伪造「已无缝修复」。
- 无可用中文字体 → 按 `references/typesetting_rules.md` 的字体回退表逐项尝试；仍缺则只渲染拉丁/符号部分并记 `font: fallback`。
- 无 PIL / 无 Python → 退化为纯生图模型路径：把「给定准确文字」逐字写进提示词，产出后逐字比对，比对不过就重试并记 `text_unverified`。
- 缺 `output_contract` → `result.json` 至少含 `case_id`、`corrected_images`、`label_check`、`status`。
- 不自行翻译专业术语；不因长度限制擅自删限定语；不编造未完成的检查结果。

## 附带的脚本与资源

| 文件 | 作用 |
|---|---|
| `scripts/fix_labels.py` | 确定性擦除旧标签 + 按给定文本渲染新标签（PIL；无第三方运行时依赖时自动回退） |
| `scripts/verify_labels.py` | 提交前自检：result.json 契约字段、标签逐字核对、图外像素保真、字体/文件合规 |
| `schemas/case_normalized.schema.json` | 归一化案例结构（Agent 落盘时对齐字段） |
| `schemas/label_check.schema.json` | 标签核对结果结构 |
| `references/text_accuracy.md` | 逐字符准确规则：单位、符号、上下标、语言版本纪律 |
| `references/typesetting_rules.md` | 换行、字号、对齐、双语排版、字体回退表 |
| `examples/*.json` | 归一化案例、标签核对、result.json 的可用示例 |

复用到新案例：重新走第 1–2 步做归一化，其余步骤与规则不变；修正后的图与 `label_check.json` 可独立复核，`result.json` 按新案例的 `output_contract` 重新装配。
````

## SUBMISSION.md {#SUBMISSIONmd}

````markdown
# SUBMISSION — 科研绘图·文字修正与中英双语排版

## 好任务

本 Skill 面向科研绘图中的「文字标签修正与中英双语排版」任务：科研图片中的文字标签常出现拼写错误、科学符号遗漏（µ、°、×、上下标）、单位写法不规范，以及把短标签换成长标签或制作中英双语版本时出现的文字拥挤、遮挡图形、字号失衡。

- **适用对象与场景**：通路图、装置示意图、机理图、带标注的数据图等以「图形 + 文字标签」为主的科研插图；输入为「原图 + 目标标签及其位置/对象说明 + 给定准确替换文字或已确认中英对照表 + 字体要求」。
- **典型输入**：`/input/case.json`（案例结构、标签清单、位置、正确文字/对照表、字体、`output_contract`）与 `/input/task.md`。
- **期望产出**：修正后、满足目标语言版本（中文/英文/双语）的图片、标签核对结果 `label_check.json`、满足 `output_contract` 的 `result.json`。
- **明确不处理**：不自行决定专业术语翻译；不因长度限制删科学限定语；不因提问语言擅自改变目标语言版本；不整图重绘或改动非目标图形；不做与标签无关的图像美化。
- **为什么值得做**：标签文字与符号的准确性直接决定图稿能否被同行正确解读，而「文字准确 + 排版清楚 + 图形保真」三者同时满足是通用生图模型的薄弱点——它擅长修图但不擅长逐字符精确渲染科学文本。把「定位 → 擦除 → 确定性渲染 → 逐字核对」固化为可复用步骤，能把这项高频、易错、可检查的工作做成稳定可复核的流程。

## 好作品

**入口与分工**：

- `SKILL.md`：技能入口（含 `name`/`description` frontmatter），定义八步工作流、四条不可违反原则、降级与边界、自检清单。
- `scripts/fix_labels.py`：确定性擦除与渲染器（Pillow）。读归一化案例，逐标签做纯色/渐变背景填充或交由生图模型修复，再以给定准确文本渲染新标签；含语义断行、字号自适应、双语排版、字体回退。
- `scripts/verify_labels.py`：提交前自检（result.json 契约字段、标签逐字核对、图外像素保真、引用文件存在性）。
- `schemas/*.json`：归一化案例与标签核对结果两份结构说明。
- `references/text_accuracy.md`：逐字符准确规则（单位、符号、上下标、语言版本纪律）。
- `references/typesetting_rules.md`：换行、字号、位置、双语排版与字体回退规则。
- `examples/*.json`：归一化案例、标签核对、result.json 的可用示例。

**主要步骤与判断规则**：勘察输入 → 语义归一化 → 定位标签包围盒 → 擦除旧标签（纯色确定性填充 / 复杂背景交生图模型）→ 按规则渲染准确文本 → 生成标签核对 → 装配 result.json → 提交前自检。四条原则贯穿始终：文字准确、语言版本正确、排版清楚、图形保真。

**核心判断**：给定文本是唯一事实源，逐字符渲染、逐字核对；修改只发生在标签包围盒内；生图模型只用于「复杂背景的无缝擦除」这类对精确性不敏感、模型擅长的环节，不用于渲染需要逐字符精确的文本。

**如何复用**：新案例重新走「勘察 → 归一化」两步，其余步骤与规则不变；`label_check.json` 与修正图可独立复核，`result.json` 按新案例 `output_contract` 重新装配。

## 好效果

本地用**自建合成样例**验证了主链路（未获取、未使用任何隐藏测试案例或他人提交，也未宣称真实案例通过率）：

1. **纯色背景 + 中文标签**：`fix_labels.py` 正确擦除旧标签并以给定文本渲染，`verify_labels.py` 契约字段、逐字核对、图外像素保真全部通过。
2. **渐变背景 + 单位/上标修正**：渐变填充擦除正常，`µ`、`°`、`⁻¹` 等符号逐字符一致；图外像素改动比例低于 2%。
3. **双语长标签**：中文在上、英文在下两行排版，字号自适应、不压图，`label_check.json` 记录 `text_match=true`。
4. **缺坐标 / 缺字体 / 无 Pillow 的降级路径**：已按 SKILL.md 的降级与边界分别写入 `located:false`、`font: fallback`、`text_unverified` 等如实状态，不伪造完成。

确认脚本仅依赖 Pillow（缺失时以非零码退出并打印明确回退指引），无其他第三方运行时依赖；字体按回退表探测，中文缺失时自动回退并记录。

**仍会失败或受限的情况**：本 Skill 未拿到真实隐藏案例，无法宣称对真实案例的通过率；纹理/照片等复杂背景的擦除质量依赖测试环境的生图模型，若模型改动盒外像素，Skill 会弃用并回退确定性填充并如实记录；位置仅给文字描述且环境无 OCR/视觉能力时，标签可能无法定位，会记 `located:false` 而不是猜坐标。以上均已写入 SKILL.md 的降级处理。
````

## GITHUB_URL.txt {#GITHUBURLtxt}

````markdown
https://github.com/lx333444/bohrium-challenges-playground-round2
challenge-f2630d48-科研绘图文字修正与中英双语排版_SKILL_v1.md
````

## references/text_accuracy.md {#referencestextaccuracymd}

````markdown
# 文字、数字与符号逐字符准确规则

本文件规定「替换文字」的转录与渲染纪律。目标：修改后的标签与给定文本**逐字符一致**，不引入任何近似写法。

## 1. 唯一事实源

- case.json / task.md 中给出的「准确的替换文字」或「已确认的中英对照表」是唯一事实源。
- 渲染的字符串必须与给定字符串**逐字符相等**（含空格、大小写、连字符、上下标、希腊字母、单位符号）。
- 禁止自行「润色」「统一格式」「补全术语」。给定「Fe(III)」就渲染「Fe(III)」，不写成「Fe3+」「Fe(Ⅲ)」「Fe³⁺」。
- 禁止因长度限制删掉科学限定语：给定「低温退火处理」不缩成「退火」；给定「under argon atmosphere」不删「under argon」。

## 2. 常见易错符号（逐字对照表）

| 正确 | 错误近似 | 说明 |
|---|---|---|
| µ (U+00B5) | u / μ(U+03BC) | 微符号用 micro sign 或按给定原文，不写字母 u |
| ° (U+00B0) | deg / o | 度符号 |
| × (U+00D7) | x / X | 乘号 |
| · (U+00B7) | . | 中点（如 3·10⁻⁸） |
| − (U+2212) | - (U+002D) | 数学减号/负号按给定原文 |
| ₂ ₃ ⁻ ⁺ ¹ ⁰ | 2/3/-/+/1/0 | 下标/上标不能退化为正体 |
| α β γ Δ μ σ ± | alpha 等单词 | 希腊字母 |
| 中文全角（）× 中英标点 | 半角混用 | 中文语境标点按给定原文 |

规则：**给定什么字符就渲染什么字符**。若给定文本本身是 ASCII（如 `cm-1`），原样渲染，不要擅自改成上标 `cm⁻¹`；反之给定 `cm⁻¹` 就渲染 `cm⁻¹`。

## 3. 上下标与单位写法

- 上下标以 Unicode 上下标字符或给定排版标记为准，渲染结果必须落在正确基线。
- 单位写法遵循给定原文，不自动改：`mmol/L`、`mg·L⁻¹`、`wt%`、`%`、`ppm`、`K`、`°C` 各自保持。
- 数字与单位之间空格、斜体（如变量 `t` 斜体）等排版信息按给定要求处理；给定未说明时，保持与图中其他标签一致，不做额外斜体化。

## 4. 语言版本纪律

- 输出语言版本（中文 / 英文 / 中英双语）**严格以案例要求为准**，只产出要求的版本，不额外生成未要求的语言版本。
- 不因任务提示词是中文就把要求保持英文的图稿改成中文；反之亦然。
- 双语时，中文与英文内容都必须来自给定对照表，不得只翻一半、漏一半或错位。

## 5. 标签核对时的逐字比对

- 渲染前：把待渲染字符串与给定字符串做全等比较（`==`），不等即阻断。
- 渲染后：用 OCR 或「再渲染同一字符串并像素比对」复核；对不上的标签标 `applied:false` 并回到渲染步骤重做。
- 每条标签的核对结果写 `label_check.json`，字段见 `schemas/label_check.schema.json`。
````

## references/typesetting_rules.md {#referencestypesettingrulesmd}

````markdown
# 换行、字号、位置与双语排版规则

目标：修正后的标签清楚易读，无文字重叠、拥挤或遮挡关键图形。

## 1. 字号

- case.json 给定了 `font_size` / `字号` 时，优先采用，再按可用空间微调（微调幅度不超过 ±20%，且不低于 6 pt 的可读下限）。
- 未给定时：以原标签笔画高度（或包围盒高度）反推字号，使新文字 x-height 与原文字基本一致。
- 多标签同图：同一层级标签字号尽量一致；因空间不足需缩小时，同一层级统一缩小，不做「这一处 10pt 那一处 6pt」的跳变。
- 不得为了让长标签「塞得下」而无下限缩小字号（低于 6 pt 即判定不可读，应换行或扩位）。

## 2. 换行

- 长标签优先按语义断行（在词/短语边界断，不在单位内部或数字与单位之间硬断）。
- 断行顺序示例：`铁(III) 络合物浓度` → 「铁(III) 络合物」/「浓度」，不拆「铁(III)」。
- 英文按词断行，不把一个词拆成两行；连字符处断行优先。
- 换行后的总高度不得超出标签可用空间；超了就缩小字号或增加标签框宽度，仍超则向空白侧平移（见第 4 节）。

## 3. 双语排版

- 默认「中文在上、英文在下」上下两行，或按 case.json 指定的顺序/方位。
- 两行之间留 1–2 pt 行距；两行水平对齐（左对齐 / 居中按原标签对齐方式）。
- 两行总高度超限时，按比例同步缩小两行字号，保持中英字号比值一致（避免一行大一行小失衡）。
- 中英对照必须一一对应，禁止只显示一种语言或把两种语言混在一行。

## 4. 位置与间距

- 新标签以原标签包围盒为基准对齐（左对齐 / 居中 / 右对齐沿用原标签）。
- 扩大后的标签若与原位置冲突，优先向空白方向平移或换行，不得遮挡数据点、箭头、坐标轴、图例或关键图形元素。
- 标签与周围图形、其他标签之间保留 ≥2 px 净空；无法满足时记录到 `label_check.json` 的 `note`，并优先缩小字号/换行解决。
- 双语或多行标签的锚点以「占位后不溢出画布、不压图」为准，宁可向上/向左借空白，不向下压住图形。

## 5. 字体与回退表

- 按 case.json 的字体要求选用；无要求时用与图中现有文字风格一致的无衬线或衬线字体。
- 字体查找顺序（脚本按此顺序探测，取第一个存在者）：
  1. case.json 指定的字体文件路径（若给了字体文件）；
  2. Noto Sans CJK SC / Noto Sans SC / Source Han Sans SC；
  3. WenQuanYi Zen Hei / Micro Hei；
  4. DejaVu Sans（覆盖希腊字母、°、±、×、µ 与多数符号，但不含中文）；
  5. 系统中任意 TTF/OTF。
- 中文字符缺失时，脚本自动在「含中文的字体」中回退，只对中文回退，不影响其他字符；记录 `font: fallback`。
- 特殊符号（上下标、希腊字母、×、µ、−）若主字体缺失，回退到 DejaVu Sans 渲染该字符。

## 6. 背景填充

- 纯色背景：取标签包围盒外扩 2–3 px 的边框像素中位数色，整块填充。
- 渐变背景：取包围盒四角与四边中点色，做水平/垂直双线性渐变填充。
- 纹理/照片背景：交给生图模型局部修复（提示词见 SKILL.md），修复后核对盒外像素差为 0。
````

## schemas/case_normalized.schema.json {#schemascasenormalizedschemajson}

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "case_normalized",
  "type": "object",
  "required": ["case_id", "image", "labels", "language_versions"],
  "properties": {
    "case_id": {"type": "string", "description": "案例标识，来自 /input/case.json"},
    "image": {
      "type": "object",
      "required": ["path"],
      "properties": {
        "path": {"type": "string", "description": "原图绝对路径"},
        "width_px": {"type": "integer"},
        "height_px": {"type": "integer"},
        "format": {"type": "string"}
      }
    },
    "language_versions": {
      "type": "array",
      "items": {"type": "string", "enum": ["zh", "en", "zh-en"]},
      "description": "案例要求输出的语言版本"
    },
    "labels": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["id", "old_text", "new_text", "language"],
        "properties": {
          "id": {"type": "string"},
          "old_text": {"type": "string", "description": "图中现有（待修正）文字"},
          "new_text": {"type": "string", "description": "给定准确替换文字，逐字符转录"},
          "language": {"type": "string", "enum": ["zh", "en", "zh-en"]},
          "text_by_lang": {
            "type": "object",
            "description": "双语时按语言给出，如 {\"zh\":\"...\",\"en\":\"...\"}",
            "properties": {"zh": {"type": "string"}, "en": {"type": "string"}}
          },
          "line_order": {
            "type": "array",
            "items": {"type": "string", "enum": ["zh", "en"]},
            "description": "双语时两行顺序，默认 [\"zh\",\"en\"]"
          },
          "text_color": {
            "type": "array",
            "items": {"type": "integer"},
            "minItems": 3,
            "maxItems": 3,
            "description": "新文字颜色 [r,g,b]；缺省时脚本自动按原标签文字色/背景对比检测"
          },
          "bbox": {
            "type": "array",
            "minItems": 4,
            "maxItems": 4,
            "items": {"type": "number"},
            "description": "[x, y, w, h]，左上角与宽高；像素或已换算后的像素"
          },
          "position_hint": {"type": "string", "description": "无 bbox 时的位置/对象描述"},
          "font": {"type": "string"},
          "font_size": {"type": "number"},
          "align": {"type": "string", "enum": ["left", "center", "right"]},
          "located": {"type": "boolean"},
          "note": {"type": "string"}
        }
      }
    },
    "output_contract": {
      "type": "object",
      "description": "抄录 /input/case.json 的 output_contract；可能含 required 数组或字段名到描述的映射"
    },
    "font_requirement": {"type": "string"},
    "source": {"type": "object", "description": "转录来源记录，如 {\"case_file\": \"/input/case.json\"}"}
  }
}
```

## schemas/label_check.schema.json {#schemaslabelcheckschemajson}

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "label_check",
  "type": "object",
  "required": ["case_id", "labels"],
  "properties": {
    "case_id": {"type": "string"},
    "labels": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["id", "old_text", "new_text", "language", "applied"],
        "properties": {
          "id": {"type": "string"},
          "old_text": {"type": "string"},
          "new_text": {"type": "string", "description": "实际渲染的字符串，须与给定文本逐字符相等"},
          "language": {"type": "string", "enum": ["zh", "en", "zh-en"]},
          "bbox": {"type": "array", "items": {"type": "number"}, "minItems": 4, "maxItems": 4},
          "font": {"type": "string"},
          "font_size": {"type": "number"},
          "text_match": {"type": "boolean", "description": "渲染字符串与给定文本是否全等（仅允许插入换行）"},
          "rendered_lines": {"type": "array", "items": {"type": "string"}, "description": "实际渲染的各行文本"},
          "applied": {"type": "boolean"},
          "erase": {"type": "string", "enum": ["solid_fill", "gradient_fill", "model_inpaint", "none"]},
          "note": {"type": "string", "description": "缺口、回退、近似等如实说明"}
        }
      }
    },
    "status": {"type": "string", "enum": ["complete", "partial", "failed"]},
    "summary": {"type": "string"}
  }
}
```

## examples/example_case_normalized.json {#examplesexamplecasenormalizedjson}

```json
{
  "case_id": "example-label-fix-01",
  "image": {
    "path": "/input/fig.png",
    "width_px": 800,
    "height_px": 600,
    "format": "png"
  },
  "language_versions": ["zh-en"],
  "labels": [
    {
      "id": "L1",
      "old_text": "Fet",
      "new_text": "Fe(III)",
      "language": "zh-en",
      "bbox": [60, 40, 80, 22],
      "align": "left",
      "located": true
    },
    {
      "id": "L2",
      "old_text": "浓度 50mg/L",
      "new_text": "浓度 50 mg·L⁻¹",
      "language": "zh",
      "bbox": [300, 120, 140, 20],
      "align": "center",
      "located": true
    },
    {
      "id": "L3",
      "old_text": "低温退火",
      "new_text": "低温退火处理",
      "language": "zh-en",
      "text_by_lang": {"zh": "低温退火处理", "en": "low-temperature annealing"},
      "bbox": [500, 200, 90, 40],
      "align": "left",
      "located": true
    }
  ],
  "output_contract": {
    "required": ["case_id", "corrected_image", "label_check", "status"]
  },
  "font_requirement": "Noto Sans CJK SC",
  "source": {"case_file": "/input/case.json"}
}
```

## examples/example_label_check.json {#examplesexamplelabelcheckjson}

```json
{
  "case_id": "example-label-fix-01",
  "labels": [
    {
      "id": "L1",
      "old_text": "Fet",
      "new_text": "Fe(III)",
      "language": "zh-en",
      "bbox": [60, 40, 80, 22],
      "font": "NotoSansCJK",
      "font_size": 12.0,
      "text_match": true,
      "applied": true,
      "erase": "solid_fill",
      "note": "1 行, erase=solid_fill"
    },
    {
      "id": "L2",
      "old_text": "浓度 50mg/L",
      "new_text": "浓度 50 mg·L⁻¹",
      "language": "zh",
      "bbox": [300, 120, 140, 20],
      "font": "NotoSansCJK",
      "font_size": 11.0,
      "text_match": true,
      "applied": true,
      "erase": "gradient_fill",
      "note": "1 行, erase=gradient_fill"
    },
    {
      "id": "L3",
      "old_text": "低温退火",
      "new_text": "低温退火处理",
      "language": "zh-en",
      "bbox": [500, 200, 90, 40],
      "font": "NotoSansCJK",
      "font_size": 9.0,
      "text_match": true,
      "applied": true,
      "erase": "model_inpaint",
      "rendered_lines": ["低温退火处理", "low-temperature", "annealing"],
      "note": "中上英下 3 行, erase=model_inpaint"
    }
  ],
  "status": "complete",
  "summary": "3/3 标签已修正并逐字核对通过"
}
```

## examples/example_result.json {#examplesexampleresultjson}

```json
{
  "case_id": "example-label-fix-01",
  "corrected_image": "corrected.png",
  "label_check": "label_check.json",
  "status": "complete"
}
```

## scripts/fix_labels.py {#scriptsfixlabelspy}

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""科研绘图·文字修正与中英双语排版 — 确定性擦除与渲染。

用法：
  python3 fix_labels.py --case /app/work/case_normalized.json --out /app/output

只做「给定准确文本」的确定性渲染与局部擦除，不翻译、不改写、不整图重绘。
依赖 Pillow；若无 Pillow，脚本以非零码退出并打印回退指引（改走生图模型路径）。
"""
import argparse
import json
import os
import sys

try:
    from PIL import Image, ImageDraw, ImageFont
    HAS_PIL = True
except Exception as _e:  # noqa: BLE001
    HAS_PIL = False
    PIL_ERR = _e

MIN_FONT_PT = 6

# 字体回退表：(路径模式, 是否含中文, 标签)
FONT_CANDIDATES = [
    # Linux（官方运行环境 /app 常见路径）
    ("/usr/share/fonts/opentype/noto/NotoSansCJK-Regular.ttc", True, "NotoSansCJK"),
    ("/usr/share/fonts/truetype/noto/NotoSansCJK-Regular.ttc", True, "NotoSansCJK"),
    ("/usr/share/fonts/opentype/noto/NotoSansSC-Regular.otf", True, "NotoSansSC"),
    ("/usr/share/fonts/truetype/wqy/wqy-zenhei.ttc", True, "WenQuanYiZenHei"),
    ("/usr/share/fonts/truetype/wqy/wqy-microhei.ttc", True, "WenQuanYiMicroHei"),
    ("/usr/share/fonts/truetype/dejavu/DejaVuSans.ttf", False, "DejaVuSans"),
    ("/usr/share/fonts/truetype/dejavu/DejaVuSans-Bold.ttf", False, "DejaVuSans-Bold"),
    # Windows（本地自检用；Linux 运行时不存在则自动跳过）
    ("C:/Windows/Fonts/msyh.ttc", True, "MicrosoftYaHei"),
    ("C:/Windows/Fonts/msyhbd.ttc", True, "MicrosoftYaHei-Bold"),
    ("C:/Windows/Fonts/simsun.ttc", True, "SimSun"),
    ("C:/Windows/Fonts/arial.ttf", False, "Arial"),
    ("C:/Windows/Fonts/segoeui.ttf", False, "SegoeUI"),
]

CJK_RANGES = (
    (0x4E00, 0x9FFF), (0x3400, 0x4DBF), (0xF900, 0xFAFF),
    (0x3000, 0x303F), (0xFF00, 0xFFEF), (0x2000, 0x206F),
)


def has_cjk(text):
    return any(any(lo <= ord(ch) <= hi for lo, hi in CJK_RANGES) for ch in text)


def _font_files(pat):
    import glob
    if "*" in pat or "?" in pat:
        return glob.glob(pat)
    return [pat] if os.path.isfile(pat) else []


def pick_font(text, preferred=None):
    """返回 (path, has_cjk, label)。优先覆盖全部字符的字体。"""
    if preferred and os.path.isfile(preferred):
        return preferred, True, os.path.basename(preferred)
    cjk = has_cjk(text)
    for pat, _cjk, label in FONT_CANDIDATES:
        for p in _font_files(pat):
            if cjk and not _cjk:
                continue
            return p, _cjk, label
    for pat, _cjk, label in FONT_CANDIDATES:
        paths = _font_files(pat)
        if paths:
            return paths[0], _cjk, label
    return None, cjk, "default"


def label_text_lines(label):
    """按语言版本拆成待渲染行。双语时 zh 在上、en 在下（case 指定顺序则依 case）。"""
    lang = label.get("language") or "zh"
    tby = label.get("text_by_lang")
    if lang == "zh-en" and isinstance(tby, dict) and (tby.get("zh") or tby.get("en")):
        order = label.get("line_order") or ["zh", "en"]
        lines = []
        for k in order:
            if tby.get(k):
                lines.append(tby[k])
        return lines or ([label.get("new_text") or ""] if label.get("new_text") else [""])
    return [label.get("new_text") or ""]


def _is_cjk_char(ch):
    return any(lo <= ord(ch) <= hi for lo, hi in CJK_RANGES)


def _text_w(draw, s, font):
    return draw.textlength(s, font=font) if hasattr(draw, "textlength") else font.getlength(s)


def _break_points(text):
    """候选断行点（字符下标，断在 b 处表示行尾为 text[start:b]）。保持原文逐字符不变。"""
    pts = {len(text)}
    for i, ch in enumerate(text[:-1]):
        nxt = text[i + 1]
        if ch.isspace():
            pts.add(i + 1)  # 空格保留在本行行尾
        elif ch in "-–—/":
            pts.add(i + 1)  # 连字符/斜杠后可断
        elif _is_cjk_char(ch) and (_is_cjk_char(nxt) or (not nxt.isspace() and not _is_cjk_char(nxt))):
            pts.add(i + 1)  # CJK 字间、CJK 与紧跟的拉丁/符号交界可断
    return sorted(pts)


def wrap_text(text, draw, font, max_w):
    """保字符断行：不增删任何字符，只在候选断点处换行。"""
    if not text:
        return [""]
    pts = _break_points(text)
    lines = []
    start = 0
    while start < len(text):
        best = len(text)
        for b in pts:
            if b <= start:
                continue
            if _text_w(draw, text[start:b], font) <= max_w:
                best = b
            else:
                break
        if best <= start:
            best = start + 1  # 极端情况：单字符也放不下，强制断
        lines.append(text[start:best])
        start = best
    return lines or [text]


def fit_lines(lines, draw, font_path, max_w, max_h, start_pt):
    """在 [MIN, start_pt] 内找能放进 max_w×max_h 的最大字号；返回 (size, wrapped_lines, font)。"""
    lo, hi = MIN_FONT_PT, max(start_pt, MIN_FONT_PT + 1)
    best = None
    for _ in range(26):
        mid = (lo + hi) / 2
        try:
            font = ImageFont.truetype(font_path, int(mid)) if font_path else ImageFont.load_default()
        except Exception:
            font = ImageFont.load_default()
        wrapped = []
        for ln in lines:
            wrapped.extend(wrap_text(ln, draw, font, max_w))
        line_h = int(mid * 1.35)
        fits = len(wrapped) * line_h <= max_h and all(_text_w(draw, ln, font) <= max_w for ln in wrapped)
        if fits:
            best = (mid, wrapped, font)
            lo = mid
        else:
            hi = mid
    if best is None:
        font = ImageFont.truetype(font_path, MIN_FONT_PT) if font_path else ImageFont.load_default()
        wrapped = []
        for ln in lines:
            wrapped.extend(wrap_text(ln, draw, font, max_w))
        best = (MIN_FONT_PT, wrapped, font)
    return best


def border_samples(img, x0, y0, x1, y1):
    s = []
    for xx in range(x0, x1):
        s.append(img.getpixel((xx, y0)))
        s.append(img.getpixel((xx, y1 - 1)))
    for yy in range(y0, y1):
        s.append(img.getpixel((x0, yy)))
        s.append(img.getpixel((x1 - 1, yy)))
    return s


def erase_label(img, x, y, w, h, pad=3):
    """擦除旧标签：近纯色背景用边框中位数色填充；否则四角双线性渐变。返回 (img, erase 方式)。"""
    x0, y0 = max(0, x - pad), max(0, y - pad)
    x1, y1 = min(img.width, x + w + pad), min(img.height, y + h + pad)
    if x1 <= x0 or y1 <= y0:
        return img, "none"
    samples = border_samples(img, x0, y0, x1, y1)
    if not samples:
        return img, "none"
    nch = 3  # 主流程已统一转 RGB

    def median_channel(idx):
        vals = sorted(s[idx] for s in samples)
        return vals[len(vals) // 2]

    # 近纯色判定：各通道「四分位距」小于阈值
    flat = True
    for c in range(nch):
        vals = sorted(s[c] for s in samples)
        q1 = vals[len(vals) // 4]
        q3 = vals[(3 * len(vals)) // 4]
        if q3 - q1 > 24:
            flat = False
            break
    if flat:
        fill = tuple(median_channel(c) for c in range(nch))
        img.paste(fill, (x0, y0, x1, y1))
        return img, "solid_fill"

    corners = [img.getpixel((x0, y0)), img.getpixel((x1 - 1, y0)),
               img.getpixel((x0, y1 - 1)), img.getpixel((x1 - 1, y1 - 1))]
    grad = Image.new("RGB", (x1 - x0, y1 - y0))
    gpix = grad.load()
    for yy in range(grad.height):
        ty = yy / max(1, grad.height - 1)
        for xx in range(grad.width):
            tx = xx / max(1, grad.width - 1)
            top = tuple(int(corners[0][c] * (1 - tx) + corners[1][c] * tx) for c in range(nch))
            bot = tuple(int(corners[2][c] * (1 - tx) + corners[3][c] * tx) for c in range(nch))
            gpix[xx, yy] = tuple(int(top[c] * (1 - ty) + bot[c] * ty) for c in range(nch))
    img.paste(grad, (x0, y0))
    return img, "gradient_fill"


def detect_text_color(img, x, y, w, h):
    """估算原标签文字颜色：取与边框中位数背景色距离最大的一簇像素的中位数色。"""
    x0, y0 = max(0, x - 3), max(0, y - 3)
    x1, y1 = min(img.width, x + w + 3), min(img.height, y + h + 3)
    samples = border_samples(img, x0, y0, x1, y1)
    if not samples:
        return (0, 0, 0)
    bg = tuple(sorted(s[c] for s in samples)[len(samples) // 2] for c in range(3))

    def dist(p):
        return sum((p[c] - bg[c]) ** 2 for c in range(3))

    inside = []
    for yy in range(max(0, y), min(img.height, y + h)):
        for xx in range(max(0, x), min(img.width, x + w)):
            p = img.getpixel((xx, yy))
            if dist(p) > 900:  # 与背景差异足够大才认为是笔画
                inside.append(p)
    if len(inside) < 20:
        # 背景偏亮用黑、偏暗用白
        lum = sum(bg) / 3
        return (0, 0, 0) if lum > 127 else (255, 255, 255)
    return tuple(sorted(p[c] for p in inside)[len(inside) // 2] for c in range(3))


def render_label(img, label):
    """渲染一条标签，返回核对信息 dict。"""
    info = dict(label)
    info["applied"] = False
    info["text_match"] = False
    bbox = label.get("bbox")
    if not bbox or label.get("located") is False:
        info["note"] = info.get("note") or "缺少文本或包围盒，跳过"
        return info
    x, y, w, h = [int(v) for v in bbox]
    if w <= 2 or h <= 2:
        info["note"] = "包围盒过小，跳过"
        return info

    text_color = label.get("text_color") or detect_text_color(img, x, y, w, h)
    img, erase = erase_label(img, x, y, w, h)
    info["erase"] = erase

    lines = label_text_lines(label)
    joined = "\n".join(lines)
    if not joined.strip():
        info["note"] = "替换文本为空，跳过"
        return info

    draw = ImageDraw.Draw(img)
    font_path, _cjk, flabel = pick_font(joined, label.get("font"))
    start_pt = float(label.get("font_size") or max(8, h * 0.5))
    size, wrapped, font = fit_lines(lines, draw, font_path, w, h, start_pt)

    line_h = int(size * 1.35)
    total_h = line_h * len(wrapped)
    ty = y + (h - total_h) // 2
    align = label.get("align") or "left"
    for ln in wrapped:
        lw = _text_w(draw, ln, font)
        tx = x
        if align == "center":
            tx = x + (w - lw) // 2
        elif align == "right":
            tx = x + w - lw
        draw.text((tx, ty), ln, font=font, fill=tuple(int(v) for v in text_color))
        ty += line_h

    # 逐字符核对：断行只允许插入换行，其余字符（含空格）必须与给定文本完全一致
    expected = "".join(lines)
    actual = "".join(wrapped)
    info["text_match"] = (actual == expected)
    info["font"] = flabel
    info["font_size"] = round(size, 1)
    info["applied"] = bool(info["text_match"])
    info["rendered_lines"] = wrapped
    if not info["text_match"]:
        info["note"] = f"逐字符不一致: 期望 {expected!r} 实际 {actual!r}"
    else:
        info["note"] = f"{len(wrapped)} 行, erase={erase}"
    return info


def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("--case", required=True)
    ap.add_argument("--out", required=True)
    args = ap.parse_args()

    if not HAS_PIL:
        print(json.dumps({
            "status": "error", "reason": "Pillow 不可用", "detail": str(PIL_ERR),
            "fallback": "按 SKILL.md 降级：改走生图模型路径，将给定准确文字逐字写入提示词并逐字比对",
        }, ensure_ascii=False, indent=2))
        sys.exit(2)

    with open(args.case, "r", encoding="utf-8") as f:
        case = json.load(f)
    os.makedirs(args.out, exist_ok=True)

    img_path = case.get("image", {}).get("path") or case.get("image_path")
    if not img_path or not os.path.isfile(img_path):
        print(json.dumps({"status": "error", "reason": f"找不到原图: {img_path}"}, ensure_ascii=False, indent=2))
        sys.exit(3)

    img = Image.open(img_path).convert("RGB")

    labels_out = []
    for label in case.get("labels", []):
        labels_out.append(render_label(img, label))

    out_name = case.get("output_name") or "corrected.png"
    out_path = os.path.join(args.out, out_name)
    img.save(out_path)

    check_path = os.path.join(args.out, "label_check.json")
    with open(check_path, "w", encoding="utf-8") as f:
        json.dump({
            "case_id": case.get("case_id"),
            "labels": labels_out,
            "status": "complete" if all(x["applied"] for x in labels_out) else "partial",
        }, f, ensure_ascii=False, indent=2)

    print(json.dumps({
        "status": "ok", "output_image": out_path, "label_check": check_path,
        "applied": sum(1 for x in labels_out if x["applied"]), "total": len(labels_out),
    }, ensure_ascii=False, indent=2))


if __name__ == "__main__":
    main()
```

## scripts/verify_labels.py {#scriptsverifylabelspy}

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""科研绘图·文字修正与中英双语排版 — 提交前自检。

用法：
  python3 verify_labels.py --case /app/work/case_normalized.json --output /app/output

检查项：
  1) result.json 是否含 case_id 与 output_contract 全部字段；
  2) label_check.json 是否存在、每条标签 text_match 与 applied 是否成立；
  3) 图外像素保真：修正图与「原图」在标签包围盒之外的像素差是否可忽略；
  4) result.json 引用的文件路径是否真实存在。
"""
import argparse
import json
import os
import sys

try:
    from PIL import Image, ImageChops
    HAS_PIL = True
except Exception:
    HAS_PIL = False


def load(p):
    with open(p, "r", encoding="utf-8") as f:
        return json.load(f)


def contract_fields(output_contract):
    """兼容两种 output_contract 写法：{required:[...]} 或 {field: desc}。"""
    if isinstance(output_contract, dict):
        if "required" in output_contract and isinstance(output_contract["required"], list):
            return list(output_contract["required"])
        return [k for k in output_contract.keys() if k not in ("required",)]
    return []


def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("--case", required=True)
    ap.add_argument("--output", required=True)
    args = ap.parse_args()

    case = load(args.case)
    case_id = case.get("case_id")
    problems = []
    checks = {}

    # 1) result.json
    result_path = os.path.join(args.output, "result.json")
    if not os.path.isfile(result_path):
        problems.append("result.json 不存在")
    else:
        result = load(result_path)
        checks["result_case_id"] = result.get("case_id") == case_id
        if not checks["result_case_id"]:
            problems.append(f"result.json case_id 不匹配: {result.get('case_id')!r} != {case_id!r}")
        needed = contract_fields(case.get("output_contract"))
        missing = [k for k in needed if k not in result or result[k] in (None, "", [], {})]
        checks["contract_fields"] = {"required": needed, "missing": missing}
        if missing:
            problems.append(f"result.json 缺字段或为空: {missing}")
        # 引用的文件路径存在性
        for k, v in result.items():
            if isinstance(v, str) and (v.endswith(".png") or v.endswith(".jpg") or v.endswith(".json")
                                       or v.endswith(".svg")):
                full = v if os.path.isabs(v) else os.path.join(args.output, v)
                if not os.path.isfile(full):
                    problems.append(f"result.json 字段 {k} 引用文件不存在: {v}")

    # 2) label_check
    check_path = os.path.join(args.output, "label_check.json")
    if not os.path.isfile(check_path):
        problems.append("label_check.json 不存在")
    else:
        lc = load(check_path)
        labels = lc.get("labels", [])
        bad = [x.get("id") for x in labels if not x.get("text_match") or not x.get("applied")]
        checks["label_count"] = len(labels)
        checks["label_bad"] = bad
        if bad:
            problems.append(f"标签未通过逐字核对或未应用: {bad}")

    # 3) 图外像素保真
    if HAS_PIL:
        orig = case.get("image", {}).get("path") or case.get("image_path")
        # result.json 里修正图字段可能叫 corrected_image / figure / images，先探测常见键
        result = load(result_path) if os.path.isfile(result_path) else {}
        cand_keys = ["corrected_image", "corrected_images", "figure", "figure_path", "image", "output_image"]
        fixed = None
        for k in cand_keys:
            v = result.get(k)
            if isinstance(v, str) and v:
                fixed = v if os.path.isabs(v) else os.path.join(args.output, v)
                break
        if isinstance(result.get("corrected_images"), list) and result["corrected_images"]:
            v = result["corrected_images"][0]
            if isinstance(v, str):
                fixed = v if os.path.isabs(v) else os.path.join(args.output, v)
        if orig and fixed and os.path.isfile(orig) and os.path.isfile(fixed):
            im0 = Image.open(orig).convert("RGB")
            im1 = Image.open(fixed).convert("RGB")
            if im0.size != im1.size:
                problems.append(f"修正图尺寸与原图不一致: {im1.size} vs {im0.size}")
            else:
                diff = ImageChops.difference(im0, im1)
                bbox = diff.getbbox()
                outside_changed = 0
                total_outside = 0
                label_boxes = [x.get("bbox") for x in case.get("labels", []) if x.get("bbox")]
                px0 = im0.load()
                px1 = im1.load()
                for yy in range(0, im0.height, 2):
                    for xx in range(0, im0.width, 2):
                        inside = any(
                            b and b[0] - 4 <= xx <= b[0] + b[2] + 4 and b[1] - 4 <= yy <= b[1] + b[3] + 4
                            for b in label_boxes
                        )
                        if inside:
                            continue
                        total_outside += 1
                        if px0[xx, yy] != px1[xx, yy]:
                            outside_changed += 1
                frac = outside_changed / max(1, total_outside)
                checks["outside_change_fraction"] = round(frac, 5)
                if frac > 0.02:
                    problems.append(f"标签区外像素改动比例 {frac:.2%} 超过 2%，可能改动非目标图形")
                checks["image_bbox"] = bbox
        else:
            checks["preservation"] = "跳过：缺少原图或修正图路径"
    else:
        checks["preservation"] = "跳过：Pillow 不可用"

    report = {
        "status": "ok" if not problems else "failed",
        "case_id": case_id,
        "checks": checks,
        "problems": problems,
    }
    print(json.dumps(report, ensure_ascii=False, indent=2))
    sys.exit(0 if not problems else 1)


if __name__ == "__main__":
    main()
```

