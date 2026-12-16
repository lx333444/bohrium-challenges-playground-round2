# challenge-c6011c12 · 科研绘图·系列图的素材与风格统一 — SKILL（自包含单文件）

> 玻尔二期挑战赛作品。本文件内联 SKILL.md 正文、SUBMISSION.md、参考文档、schema 与脚本源码，可据此直接重建提交包。

## 目录
- [SKILL.md](#SKILLmd)
- [SUBMISSION.md](#SUBMISSIONmd)
- [README.md](#READMEmd)
- [references/style_guide.md](#references-style_guidemd)
- [references/asset_reuse_rules.md](#references-asset_reuse_rulesmd)
- [schemas/normalized_case.schema.json](#schemas-normalized_caseschemajson)
- [schemas/style_config.schema.json](#schemas-style_configschemajson)
- [schemas/asset_mapping.schema.json](#schemas-asset_mappingschemajson)
- [examples/example_style_config.json](#examples-example_style_configjson)
- [examples/example_asset_mapping.json](#examples-example_asset_mappingjson)
- [examples/example_result.json](#examples-example_resultjson)
- [scripts/unify_figures.py](#scripts-unify_figurespy)
- [scripts/verify_outputs.py](#scripts-verify_outputspy)

## SKILL.md {#SKILLmd}

````markdown
---
name: figure-series-style-unify
description: 科研绘图系列图素材复用与风格统一。当需要把一组科研插图统一为同一套对象画法、图标、配色与字体，并在新增或替换图稿时沿用已确认的素材与样式规则时使用。读取 /input/case.json 与 task.md，逐图产出统一风格的可编辑 SVG 与 PNG，生成可复用配置与 result.json。不用于从零编造科学数据。
---

# 科研绘图·系列图的素材与风格统一

## 流程（按序执行，每步落盘后再进下一步）

> 开始前先读本目录 `references/` 与 `schemas/` 下的文件，它们是本 Skill 的细则。

1. **勘察**：读 `/input/case.json` 与 `/input/task.md`；列出 `/input` 下的素材/图稿/参考文件；确认图像生成、代码执行、文件读写工具；抄录 `output_contract`（可能在 case.json 或 task.md，两处都读）。
2. **归一化**：按语义（不写死字段名）识别 case_id、图稿清单、对象/节点、连线、素材、参考样式、交付契约，转录为 `/app/work/case_normalized.json`（结构见 `schemas/normalized_case.schema.json`）。只转录，不增删对象/素材/连线/文字。
3. **固化样式**：从参考样式/参考图抽取具体色板（写 hex）、字体栈、描边/形状规则，写 `/app/output/style_config.json`；抽取规则与默认样式见 `references/style_guide.md`。
4. **固化素材映射**：把"对象类型 → 素材 + 数量"写 `/app/output/asset_mapping.json`；同类对象全系列复用同一素材；核对细则见 `references/asset_reuse_rules.md`。
5. **逐图产出 SVG**：先锁定不变集（节点数、标签文字、连线、布局方向、图注），再套 `style_config` + `asset_mapping`。优先运行 `python3 scripts/unify_figures.py --case /app/work/case_normalized.json --out /app/output`；已有 SVG 源文件则在其上做样式替换，不改文字/结构/坐标；文字保持 `<text>`、对象为矢量、不嵌位图。
6. **按需产出 PNG**：仅当案例要求时生成。以 SVG 为准，用图像生成工具按统一模板渲染（模板见下）；输出 `figures/<figure_id>.png`。
7. **装配 result.json**：逐字段对齐 `output_contract`，必含 `case_id`，产物路径写真实落盘文件；再用 JSON 解析器确认合法。
8. **自检**：跑 `python3 scripts/verify_outputs.py --case /input/case.json --output /app/output`，并人工核对清单，发现问题回 Step 3/4/5 修正。

PNG 风格提示词模板（每张图只替换图内内容描述）：
> 扁平化科研矢量示意图，白底，无阴影/立体/渐变；描边宽度一致；配色严格使用 {style_config.palette}；字体无衬线 {font_family}；元素为简洁几何形状与线性图标；严格保持：{逐节点、逐连线、布局方向、全部文字}。只做风格渲染，不增删元素、不改写文字。

## 四条不可违反原则

1. **对象与素材用对**：案例指定的对象、素材、数量逐条逐数落实，不增删换。案例给了具体素材（图标/插画）时，图内必须实际复用该素材（矢量直接引用或按同一描述生成），不得用泛化形状代替。
2. **画法/配色/字体统一**：全系列只有一份 `style_config`，同类对象每张图画法/图标/颜色/字体一致，无临时配色。
3. **内容完整保真**：标签文字、数值、连线、节点数、布局方向、图注原样保留，只改视觉样式。
4. **交付合规**：图稿、配置、result.json 逐项满足 `output_contract`，命名与格式以案例为准。

## 降级与边界

- 缺参考样式 → 用 `references/style_guide.md` 默认样式，`style_config.json` 标注 `source: default`；缺素材清单 → 按"同类同素材"推断并记录 `inferred`；缺 `output_contract` → result.json 至少含 `case_id`、`figures`、`style_config`、`asset_mapping`、`status`。
- 图像工具/渲染库均不可用 → 仍保证 SVG 齐全，result.json 如实记 `png: "unavailable"`，不伪造。
- 脚本失败 → 回到第 5 步手工完成，并在 result.json 记运行状态。
- 不自行创造科学内容；位图型图稿（照片/显微图）走"既有 SVG 上样式替换"或手工路径。

## 附带的脚本与资源

| 文件 | 作用 |
|---|---|
| `scripts/unify_figures.py` | 确定性输出统一 SVG + 两份配置（仅标准库） |
| `scripts/verify_outputs.py` | 契约/一致性/保真/凭据自检 |
| `schemas/*.json` | 归一化案例、样式配置、素材映射结构 |
| `references/style_guide.md` | 样式抽取流程与默认样式 |
| `references/asset_reuse_rules.md` | 素材映射与数量核对细则 |
| `examples/*.json` | 样式配置、素材映射、result.json 的可用示例 |

新增/替换图稿：从既有 `style_config.json` + `asset_mapping.json` 取规则套用，不重画风格；全新对象类型才补一条映射并同时更新两份配置。
````

## SUBMISSION.md {#SUBMISSIONmd}

````markdown
# SUBMISSION — 科研绘图·系列图的素材与风格统一

## 好任务

本 Skill 面向科研绘图中的「系列图素材复用与风格统一」任务：一篇论文或一套研究汇报里存在多张插图，同类对象在不同图稿中画法不一、配色不统一、字体不一致，新增或替换其中一张时又需要重新对齐视觉细节。

- **适用对象与场景**：通路图、流程/装置图、多面板示意图等"节点 + 连线 + 标签"结构的系列图；输入为「已有/待增补图稿 + 对象说明 + 可用素材 + 参考样式或参考图」。
- **典型输入**：`/input/case.json`（案例结构：图稿清单、对象/节点、素材、样式要求、交付契约）与 `/input/task.md`。
- **期望产出**：每张图统一风格后的可编辑 SVG（+ 按需 PNG 预览）、一份可复用的样式配置 `style_config.json`、一份可复用的素材对应关系 `asset_mapping.json`、满足 `output_contract` 的 `result.json`。
- **明确不处理**：不自行创造科学内容（不编造对象、数值、关系）；不做数据统计/拟合等与图内科学信息无关的推理；不把"顶刊风格"当作唯一标准。
- **为什么值得做**：系列图一致性在真实科研交付中是高频、机械、易出错的工作；把"抽取样式 → 固化配置 → 逐图套用 → 保真校验"整理成可复用的步骤与规则，能显著降低新增/替换图稿时的返工，并保证科学内容不被篡改。

## 好作品

**入口与分工**：

- `SKILL.md`：技能入口（含 `name`/`description` frontmatter），定义七步工作流、四条不可违反原则、降级处理与自检清单。
- `scripts/unify_figures.py`：确定性渲染器（仅 Python 标准库）。读归一化案例，输出统一 SVG + `style_config.json` + `asset_mapping.json`；只做几何渲染与样式应用，标签文字原样转义，不增删节点/连线。
- `scripts/verify_outputs.py`：提交前静态自检（result.json 契约字段、SVG 可编辑性、图稿覆盖、凭据扫描）。
- `schemas/*.json`：归一化案例、样式配置、素材映射三份结构说明，供 Agent 归一化与落盘时对齐字段。
- `references/style_guide.md`：参考样式抽取流程与默认学术中性样式。
- `references/asset_reuse_rules.md`：素材映射建立与数量核对细则。
- `examples/*.json`：样式配置与素材映射的可用示例。

**主要步骤与判断规则**：勘察输入 → 归一化案例 → 固化样式配置（单一事实源）→ 固化素材映射（单一事实源）→ 逐图保真并统一渲染 → 按需生成 PNG 预览 → 装配 `result.json` → 提交前自检。四条原则贯穿始终：对象与素材用对、画法/配色/字体统一、内容完整保真、交付合规。

**如何复用**：新增或替换图稿时，直接从既有 `style_config.json` + `asset_mapping.json` 取规则，套用到新图；不另起炉灶重画一套，从而保证系列一致性。

## 好效果

本地用**自建合成案例**验证了 Skill 的主链路（不涉及任何隐藏测试案例，也未获取/使用他人提交），覆盖三种输入形态：

1. 显式坐标 + 显式配色案例：产出 2 张可编辑 SVG（文字为 `<text>` 节点、无位图嵌入）、`style_config.json`、`asset_mapping.json`；`verify_outputs.py` 契约字段、SVG 可编辑性、图稿覆盖、字体一致、凭据扫描全部通过。
2. 无坐标 + 无配色案例：自动布局（纵向/横向）正常，对象类型按语义色自动分配描边色以保证可区分，图注原样渲染。
3. 图稿以 `{id: figure}` 字典给出、对象形状为圆形/六边形案例：正常转换为列表并渲染。

确认脚本仅用标准库（`json/os/sys/argparse/html/re`），可在无第三方依赖的环境运行；标签文字经 HTML 转义，颜色/字体/描边统一取自 `style_config`。

**仍会失败或受限的情况**：本 Skill 未拿到真实隐藏案例，无法宣称对真实案例的通过率；PNG 预览依赖测试环境的图像生成工具或渲染库，若两者都不可用，Skill 会如实记录 `png: unavailable` 而不伪造；`unify_figures.py` 面向"节点+连线"型图，若案例为照片/显微图等位图型图稿，需由 Agent 走"在既有 SVG 上做样式替换"或手工路径。以上均已在 SKILL.md 的降级处理中说明。
````

## README.md {#READMEmd}

````markdown
# figure-series-style-unify

科研绘图·系列图的素材复用与风格统一 —— 可复用 Skill。

## 这是什么

本 Skill 指导 AI Agent（DeepSeek Harness）在测试环境里完成系列科研插图的素材复用与风格统一：读取 `/input/case.json` 与 `task.md`，抽取并固化一套样式配置与素材对应关系，逐图产出统一风格的可编辑 SVG（按需 PNG 预览），并生成符合案例 `output_contract` 的 `result.json`。

## 入口与调用

- 入口：`SKILL.md`（含 `name`、`description` YAML frontmatter）。
- 测试环境挂载位置：`/skills/weekly-skill`；运行时输入 `/input/case.json` 与 `task.md`；工作目录 `/app/work`；结果目录 `/app/output`。
- Agent 读取 SKILL.md 后按七步工作流执行；脚本为可选加速手段：

```bash
python3 scripts/unify_figures.py --case /app/work/case_normalized.json --out /app/output
python3 scripts/verify_outputs.py --case /input/case.json --output /app/output
```

## 输入 / 输出

- **输入**：一组已有/待增补图稿、对象说明、可用素材、参考样式或参考图（由 `/input/case.json` 与 `task.md` 组织）。
- **输出**（写入 `/app/output`）：
  - `figures/<figure_id>.svg`：每张图的可编辑矢量图；
  - `figures/<figure_id>.png`：案例要求时的 PNG 预览；
  - `style_config.json`：统一样式配置；
  - `asset_mapping.json`：素材对应关系（asset-to-stage mapping）；
  - `result.json`：含 `case_id` 且满足案例 `output_contract` 全部字段。

## 适用限制

- 面向"节点 + 连线 + 标签"结构的系列图（通路图、流程/装置图、多面板示意图）。
- 不自行创造科学内容；只改视觉样式，不改科学信息。
- 位图型图稿（照片/显微图）需走"在既有 SVG 上做样式替换"或手工路径，脚本不直接处理。
````

## references/style_guide.md {#references-style_guidemd}

````markdown
# 样式抽取与默认样式指南

本文件给 Step 2 提供"如何从参考样式/参考图抽取一套具体规则"的可执行方法，并在无参考时给出默认学术中性样式。目标是让整个系列只用一套规则。

## 一、抽取流程（有参考样式/参考图时）

1. **色板**：从参考图中取出现频率最高的主色作为 `emphasis`；边框/文字色取最深的非背景色；若有多个对象类别，按"类别→语义色"固定映射，每类一个 `accentN`。所有颜色落到具体 hex。
2. **字体**：识别参考图的字体类别（无衬线/衬线），落到一个具体字体栈；标题/标签/注释三级字号按参考图比例定。
3. **描边与形状**：量取参考图线宽（统一为一个值）；对象形状（圆角矩形/椭圆/菱形等）按"同类同形"固定。
4. **图标语言**：参考图图标是"线性/面性/描边+浅填充"哪一种，固定为一种；同类对象用同一图标。
5. **把抽取结果写入 `/app/output/style_config.json`，并标注 `"source": "reference"`**。抽取时只做"读值"，不改动任何科学内容。

## 二、默认学术中性样式（无参考时）

```json
{
  "source": "default",
  "palette": {
    "background": "#FFFFFF",
    "border": "#1F2937",
    "text": "#111827",
    "title": "#111827",
    "emphasis": "#2563EB",
    "accent1": "#2563EB",
    "accent2": "#16A34A",
    "accent3": "#DC2626",
    "accent4": "#D97706",
    "accent5": "#7C3AED",
    "muted": "#6B7280"
  },
  "typography": {
    "family": "Arial, Helvetica, 'Noto Sans SC', 'Microsoft YaHei', sans-serif",
    "title_size": 18,
    "label_size": 13,
    "note_size": 11,
    "weight": "normal"
  },
  "shape": {
    "stroke_width": 1.6,
    "corner_radius": 8,
    "arrow": "filled"
  },
  "layout": { "padding": 40, "gap": 60 }
}
```

## 三、一致性硬规则

- 整个系列只允许一份 `style_config.json`；任何一张图不得就地改色/改字体。
- 同类对象在每张图中形状、填充、描边、图标完全一致；不同类对象用不同语义色区分，但色板本身不变。
- 颜色只写 hex，不写"蓝色/浅蓝"等模糊词，避免不同图渲染出不同色。
- 字体栈统一，避免同一系列出现两套字体。
````

## references/asset_reuse_rules.md {#references-asset_reuse_rulesmd}

````markdown
# 素材复用与数量核对细则

本文件给 Step 3/Step 7 提供素材对应关系的建立与核对规则，确保"指定对象、可用素材及数量"准确落实。

## 一、建立素材映射（asset_mapping）

1. **逐条转录**：案例里写了"哪个对象用哪个素材、用几个"，就原样转录成 `object_type → asset`，不增不减、不擅自合并或拆分。
2. **同类复用**：同一 `object_type` 在整个系列中共享同一素材。若某对象在 3 张图里各出现一次，用的是**同一个**素材实例/画法，而不是 3 个不同版本。
3. **数量核对**：把案例对每个素材/对象的数量要求写入 `count`。核对口径：
   - 素材数量 = 系列图中实际使用的该素材的**种类数**（复用不算重复）；
   - 对象数量 = 系列图中该对象的**节点数**。
   二者必须与案例一致。
4. **素材来源**：素材是 `/input` 下已有文件的，记 `file`；素材是待生成的图标的，记 `style_hint`（一条统一风格描述），保证以后每次生成都一致。
5. **推断兜底**：案例没写映射时，按"同类对象同素材"推断，并在 `asset_mapping.source` 写 `inferred`，记录推断依据，不假装是案例指定。

## 二、核对清单（Step 7 逐条过）

- [ ] 每个案例指定对象在图稿中出现，且只用了映射指定的素材；
- [ ] 案例指定的每个素材都被用到，没有多画、没有漏画；
- [ ] 每个素材/对象的数量与案例一致（种类数、节点数分别核对）；
- [ ] 同一对象类型在系列所有图中画法/图标一致（复用同一素材）；
- [ ] 新增/替换的图稿从既有 `asset_mapping` + `style_config` 取规则，未另起炉灶。

## 三、常见错误（要避免）

- 把"同一素材"在两张图里画成两个风格 → 破坏复用；
- 擅自增加案例没有的对象/素材，或漏掉案例要求的对象 → 数量不符；
- 只给文字说明"应使用素材 X"而图里没实际画上 → 交付不符。
````

## schemas/normalized_case.schema.json {#schemas-normalized_caseschemajson}

````json
{
  "$comment": "归一化案例结构。这是 Agent 在 Step 1 把 /input/case.json 转录成的内部结构，字段名随原始案例语义映射，不是对原始案例的硬性格式要求。",
  "case_id": "string，案例唯一标识",
  "figures": [
    {
      "id": "string，图稿唯一标识（用于文件名 figures/<id>.svg）",
      "title": "string，图题，可空",
      "type": "string，可选：flowchart / pathway / apparatus / panel 等",
      "layout": "string，可选：horizontal / vertical / grid / free",
      "width": "number，可选，画布宽",
      "height": "number，可选，画布高",
      "nodes": [
        {
          "id": "string，节点唯一标识",
          "label": "string，节点显示文字（原样保留）",
          "object_type": "string，对象类型（对应 objects[].type 与 asset_mapping）",
          "shape": "string，可选：rect/rounded/ellipse/circle/diamond/hexagon",
          "x": "number，可选，左上角 x",
          "y": "number，可选，左上角 y",
          "w": "number，可选，宽（默认 140）",
          "h": "number，可选，高（默认 56）",
          "fill": "string，可选，覆盖填充色",
          "stroke": "string，可选，覆盖描边色"
        }
      ],
      "edges": [
        {
          "from": "string，起点节点 id",
          "to": "string，终点节点 id",
          "label": "string，可选，连线标签（原样保留）",
          "directed": "boolean，可选，默认 true"
        }
      ]
    }
  ],
  "objects": [
    {
      "type": "string，对象类型（与 nodes[].object_type 对应）",
      "label": "string，可选，对象类型的人类可读名",
      "shape": "string，可选，该类型的统一形状",
      "color": "string，可选，该类型的统一主色（hex）",
      "asset": "string，可选，该类型使用的素材 id",
      "count": "number，可选，该对象/素材的指定数量"
    }
  ],
  "assets": [
    {
      "id": "string，素材唯一标识",
      "name": "string，素材名",
      "kind": "string，可选：icon/illustration/image 等",
      "count": "number，可选，数量约束",
      "file": "string，可选，/input 下的素材文件路径"
    }
  ],
  "style": {
    "palette": {"background": "#FFFFFF", "border": "#1F2937", "text": "#111827", "title": "#111827", "emphasis": "#2563EB", "accent1": "#2563EB"},
    "typography": {"family": "Arial, 'Noto Sans SC', sans-serif", "title_size": 18, "label_size": 13, "note_size": 11},
    "shape": {"stroke_width": 1.6, "corner_radius": 8},
    "layout": {"padding": 40, "gap": 60}
  },
  "asset_mapping": {
    "entries": [
      {
        "object_type": "string，对象类型",
        "object_label": "string，对象名",
        "asset": "string，素材 id",
        "asset_name": "string，素材名",
        "count": "number，指定数量"
      }
    ],
    "assets": "array，素材清单原样转录"
  },
  "output_contract": {
    "required": "array of string，result.json 必填字段名（原样转录）"
  },
  "_notes": "string，可选，Agent 对语义映射不确定处的判断依据"
}
````

## schemas/style_config.schema.json {#schemas-style_configschemajson}

````json
{
  "$comment": "统一样式配置。整个系列只有这一份，所有图引用它。颜色一律写具体 hex，禁止模糊颜色词。",
  "source": "string，取值 reference（从参考图/样式要求抽取）/ default（默认学术中性样式）",
  "palette": {
    "background": "string，画布背景 hex",
    "border": "string，边框/连线 hex",
    "text": "string，正文文字 hex",
    "title": "string，图题 hex",
    "emphasis": "string，强调色 hex",
    "accent1": "string，语义色 1 hex",
    "accent2": "string，语义色 2 hex",
    "accent3": "string，语义色 3 hex",
    "accent4": "string，语义色 4 hex",
    "accent5": "string，语义色 5 hex",
    "muted": "string，次要文字/注释 hex"
  },
  "typography": {
    "family": "string，字体栈（如 Arial, 'Noto Sans SC', sans-serif）",
    "title_size": "number，图题字号",
    "label_size": "number，节点标签字号",
    "note_size": "number，注释/连线标签字号",
    "weight": "string，字重"
  },
  "shape": {
    "stroke_width": "number，统一描边宽度",
    "corner_radius": "number，圆角半径",
    "arrow": "string，箭头样式（filled/open）"
  },
  "layout": {
    "padding": "number，画布内边距",
    "gap": "number，元素间距"
  },
  "export": {
    "svg_naming": "string，如 figures/<figure_id>.svg",
    "png_required": "boolean，案例是否要求 PNG 预览",
    "png_dpi": "number，可选，PNG 分辨率要求",
    "png_background": "string，可选，PNG 背景"
  }
}
````

## schemas/asset_mapping.schema.json {#schemas-asset_mappingschemajson}

````json
{
  "$comment": "素材对应关系（asset-to-stage mapping）。整个系列只有这一份，新增/替换图稿时沿用。",
  "source": "string，取值 case（案例指定）/ inferred（按对象类型推断）",
  "entries": [
    {
      "object_type": "string，对象类型（与 nodes[].object_type 对应）",
      "object_label": "string，对象的人类可读名",
      "asset": "string，素材 id",
      "asset_name": "string，素材名",
      "count": "number，指定数量（不增不减）",
      "reuse": "boolean，该素材是否在系列中复用（同类对象共享同一素材）",
      "style_hint": "string，可选，素材的生成风格描述（供生图模型复用）"
    }
  ],
  "assets": [
    {
      "id": "string，素材唯一标识",
      "name": "string，素材名",
      "kind": "string，icon/illustration/image",
      "count": "number，数量约束",
      "file": "string，可选，/input 下的素材文件路径"
    }
  ]
}
````

## examples/example_style_config.json {#examples-example_style_configjson}

````json
{
  "source": "default",
  "palette": {
    "background": "#FFFFFF",
    "border": "#1F2937",
    "text": "#111827",
    "title": "#111827",
    "emphasis": "#2563EB",
    "accent1": "#2563EB",
    "accent2": "#16A34A",
    "accent3": "#DC2626",
    "accent4": "#D97706",
    "accent5": "#7C3AED",
    "muted": "#6B7280"
  },
  "typography": {
    "family": "Arial, Helvetica, 'Noto Sans SC', 'Microsoft YaHei', sans-serif",
    "title_size": 18,
    "label_size": 13,
    "note_size": 11,
    "weight": "normal"
  },
  "shape": {
    "stroke_width": 1.6,
    "corner_radius": 8,
    "arrow": "filled"
  },
  "layout": {
    "padding": 40,
    "gap": 60
  },
  "export": {
    "svg_naming": "figures/<figure_id>.svg",
    "png_required": true,
    "png_background": "#FFFFFF"
  }
}
````

## examples/example_asset_mapping.json {#examples-example_asset_mappingjson}

````json
{
  "source": "case",
  "entries": [
    {
      "object_type": "receptor",
      "object_label": "受体",
      "asset": "icon-receptor",
      "asset_name": "受体线性图标",
      "count": 1,
      "reuse": true,
      "style_hint": "线性图标，描边宽度 1.6，圆角，无填充，与系列其余图标一致"
    },
    {
      "object_type": "ligand",
      "object_label": "配体",
      "asset": "icon-ligand",
      "asset_name": "配体线性图标",
      "count": 2,
      "reuse": true,
      "style_hint": "线性图标，描边宽度 1.6，圆角，无填充，与系列其余图标一致"
    },
    {
      "object_type": "enzyme",
      "object_label": "酶",
      "asset": "icon-enzyme",
      "asset_name": "酶线性图标",
      "count": 1,
      "reuse": true,
      "style_hint": "线性图标，描边宽度 1.6，圆角，无填充，与系列其余图标一致"
    }
  ],
  "assets": [
    {"id": "icon-receptor", "name": "受体线性图标", "kind": "icon", "count": 1},
    {"id": "icon-ligand", "name": "配体线性图标", "kind": "icon", "count": 2},
    {"id": "icon-enzyme", "name": "酶线性图标", "kind": "icon", "count": 1}
  ]
}
````

## examples/example_result.json {#examples-example_resultjson}

````json
{
  "$comment": "result.json 示例：字段以案例 output_contract 为准，本示例仅展示常见形状。",
  "case_id": "case-0101",
  "figures": [
    {"id": "fig-1", "svg": "figures/fig-1.svg", "png": "figures/fig-1.png"},
    {"id": "fig-2", "svg": "figures/fig-2.svg", "png": "figures/fig-2.png"}
  ],
  "style_config": "style_config.json",
  "asset_mapping": "asset_mapping.json",
  "status": "complete",
  "notes": ""
}
````

## scripts/unify_figures.py {#scripts-unify_figurespy}

````python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""科研绘图·系列图统一渲染器（仅 Python 标准库）。

读取归一化案例 JSON（/app/work/case_normalized.json），确定性输出：
  - /app/output/figures/<figure_id>.svg   每张图的可编辑矢量 SVG
  - /app/output/style_config.json         统一样式配置
  - /app/output/asset_mapping.json        素材对应关系

用法：
  python3 unify_figures.py --case case_normalized.json --out /app/output

设计约束：
  - 内容保真：本脚本只做几何渲染与样式应用，绝不增删节点/连线/文字；
    标签文字一律原样转义输出。
  - 单一事实源：所有颜色/字体/描边来自 style_config。
"""
import argparse
import html
import json
import os
import sys

DEFAULT_STYLE = {
    "source": "default",
    "palette": {
        "background": "#FFFFFF",
        "border": "#1F2937",
        "text": "#111827",
        "title": "#111827",
        "emphasis": "#2563EB",
        "accent1": "#2563EB",
        "accent2": "#16A34A",
        "accent3": "#DC2626",
        "accent4": "#D97706",
        "accent5": "#7C3AED",
        "muted": "#6B7280",
    },
    "typography": {
        "family": "Arial, Helvetica, 'Noto Sans SC', sans-serif",
        "title_size": 18,
        "label_size": 13,
        "note_size": 11,
        "weight": "normal",
    },
    "shape": {
        "stroke_width": 1.6,
        "corner_radius": 8,
        "arrow": "filled",
    },
    "layout": {"padding": 40, "gap": 60},
}

# 对象类型 → 默认语义色 key（案例未指定时使用，保证系列一致）
SHAPE_ORDER = ["rect", "rounded", "ellipse", "circle", "diamond", "hexagon"]


def esc(s):
    return html.escape(str(s), quote=True)


def color(style, key, fallback="#333333"):
    return style.get("palette", {}).get(key) or fallback


def shape_points(shape, x, y, w, h, style=None):
    """返回 (path_d, cx, cy)。x/y 为左上角坐标。"""
    style = style or {}
    cx, cy = x + w / 2.0, y + h / 2.0
    if shape == "ellipse":
        return (f'<ellipse cx="{cx}" cy="{cy}" rx="{w/2}" ry="{h/2}"/>', cx, cy)
    if shape == "circle":
        r = min(w, h) / 2.0
        return (f'<circle cx="{cx}" cy="{cy}" r="{r}"/>', cx, cy)
    if shape == "diamond":
        pts = [(cx, y), (x + w, cy), (cx, y + h), (x, cy)]
        d = " ".join(f"{px},{py}" for px, py in pts)
        return (f'<polygon points="{d}"/>', cx, cy)
    if shape == "hexagon":
        dx, dy = w * 0.25, h * 0.5
        pts = [(x + dx, y), (x + w - dx, y), (x + w, cy), (x + w - dx, y + h), (x + dx, y + h), (x, cy)]
        d = " ".join(f"{px},{py}" for px, py in pts)
        return (f'<polygon points="{d}"/>', cx, cy)
    if shape == "rect":
        return (f'<rect x="{x}" y="{y}" width="{w}" height="{h}"/>', cx, cy)
    # 默认圆角矩形
    r = style.get("shape", {}).get("corner_radius", 8)
    return (f'<rect x="{x}" y="{y}" width="{w}" height="{h}" rx="{r}" ry="{r}"/>', cx, cy)


def render_node(node, style, type_style):
    x = float(node.get("x", 0))
    y = float(node.get("y", 0))
    w = float(node.get("w", 140))
    h = float(node.get("h", 56))
    shape = type_style.get("shape") or node.get("shape") or "rounded"
    fill = type_style.get("fill") or node.get("fill") or color(style, "background", "#FFFFFF")
    stroke = type_style.get("stroke") or node.get("stroke") or color(style, "border", "#333333")
    sw = type_style.get("stroke_width") or style.get("shape", {}).get("stroke_width", 1.6)
    text_color = type_style.get("text_color") or color(style, "text", "#111111")
    fs = type_style.get("font_size") or style.get("typography", {}).get("label_size", 13)
    label = node.get("label", node.get("id", ""))
    d, cx, cy = shape_points(shape, x, y, w, h, style)
    lines = str(label).split("\n")
    line_h = fs * 1.35
    text_y_start = cy - (len(lines) - 1) * line_h / 2.0 + fs * 0.35
    tspans = "".join(
        f'<tspan x="{cx}" y="{text_y_start + i * line_h:.1f}">{esc(ln)}</tspan>'
        for i, ln in enumerate(lines)
    )
    fill_val = "none" if fill in ("none", "transparent", "") else fill
    return (
        f'<g class="node" data-id="{esc(node.get("id", ""))}">{d.replace("/>", "")} '
        f'fill="{fill_val}" stroke="{stroke}" stroke-width="{sw}"/>'
        f'<text text-anchor="middle" font-family="{esc(style.get("typography", {}).get("family", "sans-serif"))}" '
        f'font-size="{fs}" fill="{text_color}">{tspans}</text></g>'
    )


def render_edge(edge, nodes_by_id, style):
    a = nodes_by_id.get(edge.get("from"))
    b = nodes_by_id.get(edge.get("to"))
    if not a or not b:
        return ""
    x1 = float(a.get("x", 0)) + float(a.get("w", 140)) / 2
    y1 = float(a.get("y", 0)) + float(a.get("h", 56)) / 2
    x2 = float(b.get("x", 0)) + float(b.get("w", 140)) / 2
    y2 = float(b.get("y", 0)) + float(b.get("h", 56)) / 2
    stroke = edge.get("stroke") or color(style, "border", "#333333")
    sw = edge.get("stroke_width") or style.get("shape", {}).get("stroke_width", 1.6)
    directed = bool(edge.get("directed", edge.get("arrow", True)))
    line = f'<line x1="{x1}" y1="{y1}" x2="{x2}" y2="{y2}" stroke="{stroke}" stroke-width="{sw}"'
    if directed:
        line += ' marker-end="url(#arrow)"'
    line += "/>"
    label = edge.get("label")
    lbl = ""
    if label:
        lx, ly = (x1 + x2) / 2.0, (y1 + y2) / 2.0
        fs = style.get("typography", {}).get("note_size", 11)
        lbl = (
            f'<text x="{lx}" y="{ly}" text-anchor="middle" '
            f'font-family="{esc(style.get("typography", {}).get("family", "sans-serif"))}" '
            f'font-size="{fs}" fill="{color(style, "muted", "#555")}">{esc(label)}</text>'
        )
    return f'<g class="edge" data-from="{esc(edge.get("from",""))}" data-to="{esc(edge.get("to",""))}">{line}{lbl}</g>'


def auto_layout(fig):
    """无坐标时的简单自动布局，保持布局方向。"""
    nodes = fig.get("nodes", [])
    if not nodes or all("x" in n and "y" in n for n in nodes):
        return
    orientation = fig.get("layout", "horizontal")
    n = len(nodes)
    pad = 60
    step = 160
    if orientation in ("vertical", "column", "top-down", "bottom-up"):
        for i, nd in enumerate(nodes):
            nd.setdefault("x", 120)
            nd.setdefault("y", 60 + i * step)
    else:  # horizontal / row / left-right 默认
        for i, nd in enumerate(nodes):
            nd.setdefault("x", 60 + i * step)
            nd.setdefault("y", 120)


def render_figure(fig, style, type_styles, index):
    fig_id = fig.get("id", f"fig-{index + 1}")
    title = fig.get("title", fig_id)
    nodes = fig.get("nodes", [])
    edges = fig.get("edges", [])
    auto_layout(fig)
    nodes_by_id = {n.get("id"): n for n in nodes}
    # 画布尺寸
    max_x = max([float(n.get("x", 0)) + float(n.get("w", 140)) for n in nodes], default=400)
    max_y = max([float(n.get("y", 0)) + float(n.get("h", 56)) for n in nodes], default=300)
    pad = style.get("layout", {}).get("padding", 40)
    W = max(float(fig.get("width", max_x + 2 * pad)), 200)
    H = max(float(fig.get("height", max_y + 2 * pad)), 120)
    family = style.get("typography", {}).get("family", "sans-serif")
    parts = [
        '<?xml version="1.0" encoding="UTF-8"?>',
        f'<svg xmlns="http://www.w3.org/2000/svg" width="{W}" height="{H}" viewBox="0 0 {W} {H}">',
        "<defs>",
        f'<style>text{{font-family:{esc(family)}}}</style>',
        '<marker id="arrow" markerWidth="10" markerHeight="10" refX="8" refY="3" orient="auto" markerUnits="strokeWidth">'
        f'<path d="M0,0 L8,3 L0,6 z" fill="{color(style, "border", "#333")}"/></marker>',
        "</defs>",
        f'<rect x="0" y="0" width="{W}" height="{H}" fill="{color(style, "background", "#fff")}"/>',
    ]
    if title:
        ts = style.get("typography", {}).get("title_size", 18)
        parts.append(
            f'<text x="{W/2}" y="{ts}" text-anchor="middle" font-size="{ts}" '
            f'font-weight="bold" fill="{color(style, "title", "#111")}">{esc(title)}</text>'
        )
    for e in edges:
        parts.append(render_edge(e, nodes_by_id, style))
    for nd in nodes:
        otype = nd.get("object_type") or nd.get("type") or "node"
        ts = type_styles.get(otype, {})
        parts.append(render_node(nd, style, ts))
    for ann in fig.get("annotations", []) or []:
        parts.append(render_annotation(ann, style))
    parts.append("</svg>")
    return fig_id, "\n".join(parts)


def render_annotation(ann, style):
    """图注/注释：原样保留文字，只套统一字体与次要色。"""
    x = float(ann.get("x", 0))
    y = float(ann.get("y", 0))
    fs = ann.get("font_size") or style.get("typography", {}).get("note_size", 11)
    anchor = ann.get("anchor", "start")
    fill = ann.get("color") or color(style, "muted", "#555")
    family = style.get("typography", {}).get("family", "sans-serif")
    lines = str(ann.get("text", "")).split("\n")
    line_h = fs * 1.35
    tspans = "".join(
        f'<tspan x="{x}" y="{y + i * line_h:.1f}">{esc(ln)}</tspan>' for i, ln in enumerate(lines)
    )
    return (
        f'<text x="{x}" y="{y}" text-anchor="{anchor}" '
        f'font-family="{esc(family)}" font-size="{fs}" fill="{fill}">{tspans}</text>'
    )


def normalize_type_styles(case, style):
    """把归一化案例里的对象类型样式整理成 dict；未指定颜色时按语义色稳定配色。"""
    out = {}
    objs = case.get("objects") or []
    accents = ["accent1", "accent2", "accent3", "accent4", "accent5"]
    for i, obj in enumerate(objs):
        otype = obj.get("type") or obj.get("id")
        accent_key = accents[i % len(accents)]
        has_color = bool(obj.get("color") or obj.get("fill"))
        out[otype] = {
            "shape": obj.get("shape") or SHAPE_ORDER[i % len(SHAPE_ORDER)],
            "fill": obj.get("fill") or obj.get("color") or "#FFFFFF",
            # 未显式指定颜色：白底 + 语义色描边，保证不同类型可区分且全系列一致
            "stroke": obj.get("stroke") or (None if has_color else color(style, accent_key)),
            "text_color": obj.get("text_color"),
            "font_size": obj.get("font_size"),
            "stroke_width": obj.get("stroke_width"),
        }
    return out


def main(argv=None):
    ap = argparse.ArgumentParser(description="系列图统一渲染器")
    ap.add_argument("--case", required=True, help="归一化案例 JSON 路径")
    ap.add_argument("--out", required=True, help="输出目录（如 /app/output）")
    args = ap.parse_args(argv)

    with open(args.case, "r", encoding="utf-8") as f:
        case = json.load(f)

    style = case.get("style") or DEFAULT_STYLE
    # 合并缺省值，保证字段齐全
    merged = json.loads(json.dumps(DEFAULT_STYLE))
    if isinstance(style, dict):
        for k, v in style.items():
            if isinstance(v, dict) and isinstance(merged.get(k), dict):
                merged[k].update(v)
            else:
                merged[k] = v
    style = merged

    type_styles = normalize_type_styles(case, style)
    os.makedirs(os.path.join(args.out, "figures"), exist_ok=True)

    figures = case.get("figures") or []
    if isinstance(figures, dict):
        # 允许 figures 以 {figure_id: figure} 形式给出
        figures = [dict(f, id=(f.get("id") or k)) for k, f in figures.items()]
    produced = []
    for i, fig in enumerate(figures):
        fig_id, svg = render_figure(fig, style, type_styles, i)
        path = os.path.join(args.out, "figures", f"{fig_id}.svg")
        with open(path, "w", encoding="utf-8") as f:
            f.write(svg)
        produced.append({"id": fig_id, "path": f"figures/{fig_id}.svg"})

    # 输出 style_config（以实际采用的完整样式为准）
    with open(os.path.join(args.out, "style_config.json"), "w", encoding="utf-8") as f:
        json.dump(style, f, ensure_ascii=False, indent=2)

    # 输出 asset_mapping
    mapping = case.get("asset_mapping") or build_asset_mapping(case)
    with open(os.path.join(args.out, "asset_mapping.json"), "w", encoding="utf-8") as f:
        json.dump(mapping, f, ensure_ascii=False, indent=2)

    summary = {
        "case_id": case.get("case_id", ""),
        "figures": produced,
        "style_config": "style_config.json",
        "asset_mapping": "asset_mapping.json",
    }
    print(json.dumps(summary, ensure_ascii=False, indent=2))
    return 0


def build_asset_mapping(case):
    """从案例的对象/素材清单推断素材映射（保真转录，不新增素材）。"""
    objs = case.get("objects") or []
    assets = case.get("assets") or []
    mapping = {"source": "case", "entries": []}
    asset_by_id = {a.get("id"): a for a in assets}
    for obj in objs:
        otype = obj.get("type") or obj.get("id")
        aid = obj.get("asset") or obj.get("asset_id")
        asset_count = None
        if aid and aid in asset_by_id:
            asset_count = asset_by_id[aid].get("count")
        entry = {
            "object_type": otype,
            "object_label": obj.get("label") or obj.get("name") or otype,
            "asset": aid,
            "count": obj.get("count") or obj.get("asset_count") or asset_count or 1,
        }
        if aid and aid in asset_by_id:
            entry["asset_name"] = asset_by_id[aid].get("name")
        mapping["entries"].append(entry)
    mapping["assets"] = assets
    return mapping


if __name__ == "__main__":
    sys.exit(main())
````

## scripts/verify_outputs.py {#scripts-verify_outputspy}

````python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""提交前自检：一致性 / 内容保真 / 交付契约。

用法：
  python3 verify_outputs.py --case /input/case.json --output /app/output

退出码 0 = 通过；非 0 = 有未通过项（打印到 stderr）。
只做静态、确定性的文件与字段检查，不编造任何"已通过但没查"的结论。
"""
import argparse
import json
import os
import re
import sys

FAIL = []


def check(cond, msg):
    if not cond:
        FAIL.append(msg)
    return cond


def read_json(path):
    try:
        with open(path, "r", encoding="utf-8") as f:
            return json.load(f)
    except Exception as e:  # noqa: BLE001
        return {"__error__": str(e)}


def main(argv=None):
    ap = argparse.ArgumentParser()
    ap.add_argument("--case", required=True)
    ap.add_argument("--output", required=True)
    args = ap.parse_args(argv)

    case = read_json(args.case)
    if case.get("__error__"):
        print(f"[FAIL] 无法解析案例 JSON: {case['__error__']}", file=sys.stderr)
        return 2

    result_path = os.path.join(args.output, "result.json")
    check(os.path.isfile(result_path), "缺少 /app/output/result.json")
    result = read_json(result_path) if os.path.isfile(result_path) else {}

    # 1) result.json 基本契约
    check("case_id" in result, "result.json 缺少 case_id")
    case_id_expected = case.get("case_id") or case.get("id") or case.get("case")
    if case_id_expected and result.get("case_id") != case_id_expected:
        check(False, f"result.json case_id 与案例不符：期望 {case_id_expected}，得到 {result.get('case_id')}")

    # 2) output_contract 字段齐全
    contract = case.get("output_contract") or case.get("outputs") or {}
    if isinstance(contract, dict):
        required = contract.get("required") or contract.get("required_fields") or []
        if isinstance(required, list):
            for field in required:
                check(field in result, f"result.json 缺少 output_contract 要求字段: {field}")

    # 3) 样式配置与素材映射存在
    sc = os.path.join(args.output, "style_config.json")
    am = os.path.join(args.output, "asset_mapping.json")
    check(os.path.isfile(sc), "缺少 style_config.json")
    check(os.path.isfile(am), "缺少 asset_mapping.json")

    style = read_json(sc) if os.path.isfile(sc) else {}
    mapping = read_json(am) if os.path.isfile(am) else {}
    check(style.get("palette"), "style_config.json 缺少 palette")
    check(style.get("typography"), "style_config.json 缺少 typography")

    # 4) 图稿存在且为可编辑 SVG（文字未转路径/位图）
    figs_dir = os.path.join(args.output, "figures")
    svg_files = []
    if os.path.isdir(figs_dir):
        svg_files = sorted(f for f in os.listdir(figs_dir) if f.endswith(".svg"))
    check(len(svg_files) > 0, "figures/ 目录下没有任何 SVG 图稿")
    for f in svg_files:
        p = os.path.join(figs_dir, f)
        with open(p, "r", encoding="utf-8") as fh:
            svg = fh.read()
        check("<svg" in svg, f"{f} 不是有效 SVG（缺 <svg 根元素）")
        check("<text" in svg, f"{f} 缺少可编辑文字（<text>），可能已转路径/位图")
        check("base64" not in svg, f"{f} 疑似用 base64 位图替代整图，应保持可编辑矢量")
        if "<image" in svg:
            print(f"[WARN] {f} 含 <image>，确认是案例指定的位图素材引用而非整图位图化", file=sys.stderr)

    # 5) 案例要求的图稿数量是否覆盖（尽力而为的静态检查）
    case_figs = case.get("figures") or case.get("figs") or case.get("panels")
    if isinstance(case_figs, list) and len(case_figs) > 0:
        ids = {f.get("id") for f in case_figs if isinstance(f, dict)}
        produced_ids = {os.path.splitext(f)[0] for f in svg_files}
        missing = ids - produced_ids
        if ids:
            check(not missing, f"缺图稿: {sorted(missing)}")

    # 5b) 风格一致性：全系列 SVG 共享同一字体栈；颜色尽量来自 style_config 色板
    fonts = set()
    colors = set()
    for f in svg_files:
        p = os.path.join(figs_dir, f)
        with open(p, "r", encoding="utf-8") as fh:
            svg = fh.read()
        fonts.update(re.findall(r'font-family="([^"]+)"', svg))
        colors.update(re.findall(r'#[0-9A-Fa-f]{6}', svg))
    check(len(fonts) <= 1, f"全系列 SVG 字体栈不一致: {sorted(fonts)}")
    palette = style.get("palette", {})
    palette_vals = {v for v in palette.values() if isinstance(v, str)}
    if palette_vals:
        off_palette = sorted(c for c in colors if c.upper() not in {p.upper() for p in palette_vals})
        if off_palette:
            print(f"[WARN] 存在色板外的颜色（请确认是有意为之）: {off_palette}", file=sys.stderr)

    # 6) 凭据扫描（不写具体值）
    secret_re = re.compile(
        r"(api[_-]?key|token|secret|password|passwd|bearer\s+[A-Za-z0-9._-]{16,})",
        re.IGNORECASE,
    )
    for root, _dirs, files in os.walk(args.output):
        for fn in files:
            p = os.path.join(root, fn)
            try:
                with open(p, "r", encoding="utf-8") as fh:
                    txt = fh.read()
            except Exception:  # noqa: BLE001
                continue
            if secret_re.search(txt):
                check(False, f"{p} 疑似包含凭据")

    if FAIL:
        for m in FAIL:
            print(f"[FAIL] {m}", file=sys.stderr)
        print(f"共 {len(FAIL)} 项未通过", file=sys.stderr)
        return 1
    print(f"[OK] 全部检查通过（{len(svg_files)} 张 SVG，case_id={result.get('case_id')!r}）")
    return 0


if __name__ == "__main__":
    sys.exit(main())
````

