# challenge-ppt-710fbc72-学术PPT模板与格式适配_SKILL_v1
> 自包含作品文件：内联 SKILL.md 正文 + 4 个可执行脚本源码 + 作品说明，单文件即可复用与复核。
> 仓库：https://github.com/lx333444/bohrium-challenges-playground-round2

---

## 一、SKILL.md（Skill 本体）
```yaml
name: academic-ppt-template-adaptation
description: >
  把科研论文或研究材料组织成结构清楚、证据可追溯、可编辑且符合指定模板的学术演示文稿（pptx），并导出 PDF/PNG 校验渲染。
  当任务要求"论文/材料→学术 PPT"或"既有 PPT→新模板迁移"、输入含论文 PDF 与目标模板 .pptx、输出需可编辑 pptx 与渲染件时使用。
  覆盖模板套用、版式约束、字体颜色、图表适配、批量一致性、导出渲染六类要素；每页保留论文/材料定位（证据映射）。
---
```

# 学术 PPT 模板与格式适配

把固定论文或研究材料，做成**真实套用指定模板**、**证据可追溯**、**可继续编辑**的学术汇报，而不是"看起来像 PPT"的文本堆叠。

**触发条件**：任务目标是产出/改造学术演示文稿（pptx）；输入含论文或材料（PDF）与目标模板（.pptx），可能还有既有 deck；输出需可编辑 pptx 与渲染件。凡满足"论文→PPT"或"PPT→新模板迁移"即启用本 Skill。

## 0. 铁律（每一步都要遵守）

1. **先读契约再动手**：先读 `/input/case.json` 与 `task.md`，确认源材料、模板、约束和 output_contract 字段，绝不凭文件名臆测内容。
2. **只依据实际文件**：PDF 解析读真 PDF；图片读真图片；不依据领域标签或文件名补造数据。
3. **真实继承母版/版式/占位符**：每页先选对 layout 再 `add_slide(layout)`，标题/正文写进该版式占位符；**禁止**整段粘贴、禁止默认空白版式堆文本框。
4. **不改写事实**：文字、数字、图号必须与源一致；每条页级主张标注来源定位（章节/页码/图号/表号）。
5. **先落盘后完善**：每步产物立即写文件；预算紧张时先交 partial 结果并标注限制，再逐步改进。
6. **诚实记录**：status、sources、uncertainty、change_log 必须如实；运行失败与材料缺失分别说明，不伪造。

## 1. 运行环境与契约发现

运行时起点（Harbor 环境，若无则按 case.json/task.md 实际路径）：

- 输入：`/input/case.json`（含 case_id、材料路径、模板路径、约束、output_contract）、`/input/task.md`、材料与模板按 `environment/resources.yaml` 提供。
- 工作区：`/app/work`（中间产物）。
- 最终输出：`/app/output`（可编辑 pptx、PDF/PNG 预览、证据映射、渲染记录、`result.json`）。

**第一步必须做的事**：

1. `cat /input/case.json`（或等价读取）→ 找到 `case_id`、源论文/材料路径、目标模板 `.pptx` 路径、可选起始 deck、受众/时长/页数/语言约束。
2. 找到 **output_contract** 字段（常见键名：`output_contract`、`outputs`、`output_schema`、`expected_outputs`、`result_schema`、`answer_fields`、`result_fields`）。`result.json` 必须**原样回填这些字段**，缺失的如实标注 `null` 或 `"missing"`。回填规则：契约要求什么字段名就用什么字段名；要求给路径就给相对 `/app/output` 的路径；要求给 JSON 就给 JSON；字段名与默认结构冲突时以契约为准。**字段值必须来自真实产物**（真实路径、真实页数、真实 status），禁止写占位文件名冒充。
3. 读 `environment/resources.yaml` 确认可用工具（scientific-python、office-renderer、pdf-text-tool、pdf-render-tool、font-discovery 等）与资源路径。
4. 若找不到契约字段，按本文件第 7 节的默认结构输出，并在 `status` 中注明"按默认结构"。

**预算**：64 次模型请求、900 秒、单响应 16384 tokens（含推理）。因此：**能用脚本批量做的绝不用多轮对话**；一次脚本完成一步；失败看 stderr 定位后再改，不空转。

## 2. 八步工作流

> 每步结束都写文件到 `/app/work`。先执行 `mkdir -p /app/work /app/output`。
> **脚本定位**：本 Skill 的脚本在技能目录 `scripts/` 下，安装后通常为 `/skills/weekly-skill/scripts/`。依次尝试：`ls /skills/weekly-skill/scripts/` → `ls /skills/*/scripts/`（技能名可能不同）→ `find / -name pptx_build.py 2>/dev/null`。找到后设 `SKILL=<该目录的上一级>`，下面命令统一用 `$SKILL/scripts/...`。三个路径都找不到，才用 python-pptx 按本节逻辑手写等价脚本（此时务必先 `pip show python-pptx` 确认可用）。

### 步骤 0 环境自检（1 次脚本完成）
```bash
python $SKILL/scripts/bootstrap.py --out work/bootstrap_report.json
```
读 `bootstrap_report.json`：确认 `pptx_available`、`soffice`、pdf 工具。脚本会自动 `pip install python-pptx lxml pillow`（缺失时）。
- 若 `pptx_available=false` 且 pip 失败：本 Skill 的 pptx 脚本不可用，须手写最小 OOXML 并在 result.json 注明（质量会下降）。
- 若 soffice 缺失：看 `environment/resources.yaml` 的 office-renderer 实际命令，设 `export SOFFICE_BIN=<实际命令>` 再导出；仍无则记录"导出受限"。
- 若 `pdfimages` 缺失：取图用 `pdftoppm -r 300` 整页渲染 + `crop_image.py` 兜底。

### 步骤 1 解析源材料（读真文件）
- PDF 文本：`pdftotext -layout paper.pdf work/out.txt`；页面渲染：`pdftoppm -png -r 120 paper.pdf work/page` 供看图。
- **图提取**：若 case.json 提供了独立图文件，**优先直接用**（最稳）；若只有 PDF，则 `pdfimages -png paper.pdf work/assets/fig` 提取内嵌位图；矢量图用 `pdftoppm -r 300 paper.pdf work/page` 渲染所在页，再**看图定位像素框**后用 `python $SKILL/scripts/crop_image.py --in work/page-N.png --box "x1,y1,x2,y2" --out work/assets/figX.png --log work/crop_log.json` 确定性裁剪。每张图记下对应图号。
- **图核验（关键，防错图）**：取完图后**逐张对照**「渲染页 PNG 中该图号附近的画面」与「提取出的图」，确认图内容、坐标轴、图例与该图号/图注一致；不一致就重新裁或标注缺失。宁可保留图号+缺失标注，也不放错图。
- 抽取：标题、作者、摘要、**研究问题**、**方法**、**关键结果（含数字）**、**局限**、**结论**；图/表清单（图号、标题、所在页/节）；关键数字与单位。
- **若输入含既有 deck**（起始演示）：`python $SKILL/scripts/pptx_probe.py --mode content --in deck.pptx --out work/deck_content.json --assets work/assets`，抽取其每页内容作为页计划素材，再迁入目标模板。
- 不确定处标 `[不确定]`，宁可少写不臆造。

### 步骤 2 提炼主线（storyline）
一页一主张（claim），连成「问题 → 方法 → 结果 → 局限 → 结论」。每个 claim 只写一条，标注来源定位。这是页计划的骨架。

### 步骤 3 页级规划（写 page_plan.json）
按约束确定页数与时长（一般每页 1–2 分钟）。页类型覆盖**封面→目录→背景→问题→方法→结果(每图/表)→讨论/局限→结论→参考**。每页写：
`type`（title/section/content/two_content/title_only/picture/blank）、`title`、`bullets`（≤5 条、每条 ≤1 行约 20–30 字）、`images`（图号+源文件+area）、`notes`（讲稿要点）、来源定位。
**要点是提炼后的主张，不是整段粘贴。** 每页 `notes` 除本页讲稿外，写一句承上启下的转场句（上页结论→本页为何重要），保证讲解逻辑连贯。

**page_plan.json 必须严格用以下字段名**（build 脚本按这些键取数）：
```json
{"meta":{"audience":"同行","duration_min":15,"language":"zh"},
 "pages":[
   {"type":"title","title":"论文标题","subtitle":"作者/单位","notes":"开场：一句话说明研究意义"},
   {"type":"section","title":"研究背景","notes":"转场：从背景切入研究问题"},
   {"type":"content","title":"研究问题","bullets":["问题1…","问题2…"],"notes":"本页讲稿…"},
   {"type":"content","title":"结果：图2","bullets":["要点1…"],
    "images":[{"path":"fig2.png","caption":"图2 …","area":"right"}],"notes":"讲稿…"}
 ]}
```
（脚本也容忍 `body`/`points`/`figures`/`heading` 等别名，但请以规范键名为准。）

### 步骤 4 模板分析（读母版/版式/占位符）
```bash
python $SKILL/scripts/pptx_probe.py --mode template --in template.pptx --out work/template_report.json
```
读报告：母版、各版式**占位符签名**（如 `body+title`、`subtitle+title`、`title`）、主题字体（major/minor 的 latin/ea）、主题色、占位符位置尺寸。据此做"页类型→版式"映射，缺的版式要提前想好替代方案。

### 步骤 5 生成可编辑 pptx（真实继承）
```bash
python $SKILL/scripts/pptx_build.py --template template.pptx --plan work/page_plan.json \
    --assets work/assets --out /app/output/slides.pptx --log work/build_log.json
```
build 脚本自动：选 layout→`add_slide`→写占位符（缺占位符才 add_textbox 并记原因）→图片等比缩放→写备注。随后读 `build_log.json` 检查每页用了哪些占位符、哪些是 fallback。

### 步骤 6 导出与渲染校验
```bash
python $SKILL/scripts/pptx_export.py --in /app/output/slides.pptx --out_dir /app/output/render --log work/export_log.json
python $SKILL/scripts/pptx_verify.py --in /app/output/slides.pptx --template template.pptx --out work/verify_report.json
```
- 校验报告有 `verdict=pass/warn/fail`。**只要不是 pass，逐条修**：溢出→删字/降级字号(下限 16pt)/分页/换版式；变形→重放图；无版式→换 layout。
- **溢出是估算值**：verify 的 overflow 用字号/框宽估算，可能有 ±1 行误差；修之前先**看导出 PNG 该页**确认是否真溢出，避免对非溢出页反复返工。真溢出再按「删字→降级→分页」处置。
- 导出件字体被替换/图片丢失 → 记录到渲染记录，并尽量改用主题字体或嵌入字体。最终交付前，抽查 2–3 张导出 PNG 与 pptx 同页渲染是否一致。

### 步骤 7 证据映射 + 版本记录（Agent 汇总脚本产物）
由 Agent（非脚本）写两个 JSON 到 `/app/output`：
- `page_evidence.json`：每页 {页号、主张、来源定位(图号/表号/章节/页码)、引文原文(短)、改写说明}；来源以步骤 1 抽取结果为准。
- `render_report.json`：汇总 `build_log.json` + `verify_report.json` + `export_log.json`，并补：源文件、模板、导出件、字体、变更记录、逐页偏差。
> `build_log/verify_report/export_log` 是脚本直出；`page_evidence/render_report` 是 Agent 汇总，二者都要留档。

### 步骤 8 自检与收尾（对照六要素）
逐项打勾：论文主线 ✓、页结构 ✓、图表引用 ✓、讲解逻辑 ✓、模板约束 ✓、导出渲染 ✓。
**图号核对**：逐页核对「正文提到的图号/表号」与「实际放置/引用的图表」一一对应，且编号与原文一致；不一致即修。
**约束核对**：核对实际页数、时长是否符合 case.json 的 audience/duration/slide_count 约束；不满足则并页或拆页后回到步骤 5 重建。
确认 `/app/output` 文件存在、可打开；partial 结果必须写清限制。最后用脚本生成 result.json：
```bash
python $SKILL/scripts/result_json.py --case /input/case.json --outputs /app/output \
    --status success --out /app/output/result.json --map work/mapping_report.json
```
读 `mapping_report.json` 的 `unresolved` 列表：**逐个核对自动映射**，映射错/未匹配的契约字段手工改 `result.json`（字段名以契约为准、值来自真实产物）。`--status` 按实际情况取 `success|partial|failed`。

## 3. 核心规则库

### 3.1 字号阶梯（可解释，不靠压字号硬塞）
| 层级 | 建议 | 下限 |
|---|---|---|
| 页标题 | 28–36pt，≤2 行 | 24pt |
| 正文要点 | 18–22pt | 16pt |
| 副标题/图注 | 12–14pt | 10pt |
| 讲稿备注 | 不限 | — |
溢出处置顺序：**先删字 → 再降一级字号 → 再分页/换版式**。字号低于下限仍溢出 = 内容过多，必须拆页，不允许把字号压到不可读。

### 3.2 字体与颜色
- 继承主题字体；中英文分开设（latin 与 east-asian）。缺主题字体时用系统相近字体并记录回退。
- 颜色用主题色；强调色仅 1 个；正文对比度 ≥ 4.5:1；不用纯红/纯绿区分含义。

### 3.3 图表适配
- **等比缩放**：按容器等比缩放（letterbox 居中），**禁止拉伸**；裁切只裁空白边。
- 图号统一（与原文一致，如 `图 2` 或 `Fig.2`），正文引用与图号一一对应。
- 保留坐标轴/图例可读（最小 10pt）；矢量图优先；位图 ≥150dpi；源文件缺失时保留图号+占位框+缺失标注，不删引用。

### 3.4 批量一致性
- 页脚、页码、标题位置统一（优先用母版占位符）；留白边距统一；整册一次规则、一次校验（verify 脚本整册检查）。

### 3.5 页级合格标准（金标准，逐页对照）
每页必须同时满足，否则退回步骤 5 修：
1. 有且仅有一个明确主张（claim），标题 ≤2 行；
2. 要点 ≤5 条、每条 ≤1 行（约 20–30 字），是提炼后的主张而非整段粘贴；
3. 每条主张/要点可定位到源（图号/表号/章节/页码）；
4. 图号与正文引用一致，图片等比缩放、图注可读；
5. 版式来自模板（占位符真实继承），字号在阶梯内，无溢出；
6. 有讲稿/备注；
7. 导出件与 pptx 渲染一致。

### 3.6 模板准备规范与参数说明
**模板应具备**（缺失时按第 4 节异常表处置）：至少一个母版、含主题字体（major/minor 的 latin/ea）与主题色；版式覆盖 `title`、`section`、`content`、`two_content`、`blank` 至少各一（签名见 `pptx_probe.py`）。
**page_plan 字段**：`meta`（audience/duration_min/language/font_latin/font_ea/size_title_pt/size_body_pt/size_sub_pt/size_caption_pt）；每页 `type/title/subtitle/bullets/images[{path,caption,area}]/notes`。
**输出路径**：可编辑文件与渲染件一律放 `/app/output`，中间产物放 `/app/work`，二者不混。

## 4. 异常处理表

| 异常 | 识别 | 处置 |
|---|---|---|
| 模板缺某版式 | probe 报告无匹配签名 | 用最接近 layout + add_textbox，并在 log 记原因 |
| 占位符缺失 | build_log 记 fallback | 新建文本框（命名继承占位符名），记入 log |
| 文本框溢出 | verify 报 overflow | 删字→降级字号→分页/换版式 |
| 字体缺失/被替换 | export 报未内嵌字体 | 换主题字体或相近字体，记渲染记录 |
| 图片源失效 | 文件不存在 | 保留图号+占位框+缺失标注，不删除引用 |
| 图片被拉伸 | verify 报 distortion | 重放图（等比） |
| 导出失败 | soffice 非 0 | 重试一次；仍失败则交 pptx+PNG 兜底并记录 |
| 依赖缺失 | import 报错 | 记录缺什么；能 pip 就装，不能就手写最小实现 |

## 5. 脚本清单（接口）

| 脚本 | 作用 | 用法 |
|---|---|---|
| `scripts/bootstrap.py` | 环境自检 + 自动 pip 补依赖 | `--out bootstrap_report.json` |
| `scripts/pptx_probe.py` | 模板分析 / 既有 deck 内容抽取 | `--mode template\|content --in X --out Y [--assets D]` |
| `scripts/crop_image.py` | 按像素框确定性裁剪渲染页图表 | `--in page.png --box "x1,y1,x2,y2" --out fig.png --log L` |
| `scripts/pptx_build.py` | 按 page_plan 在模板上生成 pptx | `--template T --plan P --assets A --out O --log L` |
| `scripts/pptx_verify.py` | 逐页校验（溢出/变形/继承/字体/一致性） | `--in deck.pptx [--template T] [--out R]` |
| `scripts/pptx_export.py` | 导出 PDF/PNG + 字体检查 | `--in deck.pptx --out_dir D [--dpi N] [--log L]` |
| `scripts/result_json.py` | 从契约+产物确定性生成 result.json | `--case case.json --outputs /app/output --status S --out R --map M` |

## 6. result.json 结构（默认，契约字段优先回填）

```json
{
  "case_id": "<来自 case.json>",
  "status": "success | partial | failed",
  "presentation_pptx": "slides.pptx",
  "presentation_pdf": "render/slides.pdf",
  "preview_pngs": ["render/page-1.png"],
  "page_plan": "work/page_plan.json",
  "page_evidence": [
    {"page": 1, "claim": "研究问题…", "source": "第2节/图1/p.3", "quote": "…", "note": ""}
  ],
  "render_report": "work/render_report.json",
  "change_log": [{"time": "", "action": "", "reason": ""}],
  "sources": [{"path": "", "kind": "paper|template|asset"}],
  "uncertainty": [{"item": "", "status": "", "note": ""}],
  "limitations": ["…"]
}
```

`output_contract` 若有其它字段，以契约为准**原样补齐**；字段名冲突时以契约为准。

## 7. 最小调用示例（示意，非正式答案）

输入：`/input/case.json`（paper.pdf + template.pptx，受众=同行，时长=15min，页数≈12）。
调用：步骤 0–8 如上。示意输出（标注为示例）：
- `/app/output/slides.pptx`（封面+目录+背景+问题+方法+4 页结果+局限+结论+参考，12 页）
- `/app/output/render/slides.pdf` + 12 张 `page-*.png`
- `/app/output/page_evidence.json`（每页来源定位）
- `/app/output/result.json`（status=success）

## 8. 复跑与可核验

所有产物路径、命令、版本、字体、变更写入 `render_report.json` 与 `change_log`；他人拿到「源文件+模板+脚本+页计划」即可按记录复跑并逐页核对。**不自述效果**，以实际产物与逐页记录为证据。

## 9. 效率要点（贴合预算）

- 步骤 1–2（解析+主线）可合并成 1–2 次请求，一次读多页摘要，不要逐页来回。
- 步骤 4–6 完全脚本化，各 1 次执行；失败看 stderr，避免盲试。
- 先保存 partial 成果；剩余时间用于"校验→修"循环，而非重写。

## 10. 方法边界与维护

**方法本质**：把"内容理解"（模型）与"模板渲染+校验"（确定性脚本）解耦。模型只产出结构化页计划与证据定位，脚本保证继承、等比放图与整册一致性。相比基础 Agent 的整段粘贴/拉伸图片/不校验导出，本方法的关键差异是**每步可复核**（probe→build_log→verify_report→render_report 证据链）。

**适用边界**：适合"论文/材料→学术汇报"与"既有 PPT→新模板迁移"；不适合需要大量自由手绘或动画设计的场景。脚本覆盖常见版式与 16:9/4:3 版心；非常规版式可扩 `PAGE_RULES` 与 `_box_for_area`。

**维护**：改字号阶梯→`SKILL.md` 3.1；改版式映射→`pptx_build.py` 的 `PAGE_RULES`；改校验阈值（溢出 1.05、变形 3%）→`pptx_verify.py`；改导出 DPI→`pptx_export.py` 的 `--dpi`。版本以提交文件名为准（`_SKILL_v1`），改版递增 v2、v3……


---

## 二、脚本源码（运行必需资源）

### scripts/bootstrap.py

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
bootstrap.py —— 一次性环境自检 + 自动补依赖，输出 JSON 报告

用法:
  python bootstrap.py [--out work/bootstrap_report.json]

检查:
  - Python 包: pptx, PIL(Pillow), lxml（缺则 pip install python-pptx lxml pillow）
  - 可执行程序: soffice/libreoffice, pdftoppm, pdftotext, pdfimages
输出 JSON: 每项 ok/missing + 修复动作 + 建议（SOFFICE_BIN 等）。

纯标准库；pip 安装失败会如实记录，不抛异常终止。
"""
import argparse
import importlib.util
import json
import os
import shutil
import subprocess
import sys


def _check_module(name):
    return importlib.util.find_spec(name) is not None


def _which(names):
    for n in names:
        p = shutil.which(n)
        if p:
            return p
    return None


def _pip_install(pkgs):
    try:
        r = subprocess.run([sys.executable, "-m", "pip", "install", "--quiet"] + pkgs,
                           stdout=subprocess.PIPE, stderr=subprocess.PIPE,
                           timeout=300, text=True, errors="replace")
        return r.returncode == 0, (r.stderr or "")[-400:]
    except Exception as e:
        return False, str(e)


def main():
    ap = argparse.ArgumentParser(description="环境自检与补依赖")
    ap.add_argument("--out", default=None)
    args = ap.parse_args()

    report = {"packages": {}, "binaries": {}, "actions": []}
    missing_pkgs = []
    for name, pretty in (("pptx", "python-pptx"), ("PIL", "Pillow"), ("lxml", "lxml")):
        ok = _check_module(name)
        report["packages"][pretty] = "ok" if ok else "missing"
        if not ok and pretty != "Pillow":  # Pillow 通常自带，缺了也一起装
            missing_pkgs.append(pretty)

    if missing_pkgs:
        target = ["python-pptx", "lxml", "pillow"]
        ok, msg = _pip_install(target)
        report["actions"].append({"action": "pip install " + " ".join(target),
                                  "ok": ok, "detail_tail": msg})
        # 重查
        for name, pretty in (("pptx", "python-pptx"), ("PIL", "Pillow"), ("lxml", "lxml")):
            report["packages"][pretty] = "ok" if _check_module(name) else "missing"
    else:
        report["actions"].append({"action": "pip install", "ok": True, "note": "无需安装"})

    soffice = _which(["soffice", "libreoffice",
                      "/usr/bin/soffice", "/opt/libreoffice/program/soffice"])
    report["binaries"]["office_renderer(soffice)"] = soffice or "missing"
    for tool, names in (("pdftoppm", ["pdftoppm"]), ("pdftotext", ["pdftotext"]),
                        ("pdfimages", ["pdfimages"])):
        report["binaries"][tool] = _which(names) or "missing"

    report["hints"] = {
        "SOFFICE_BIN": soffice if soffice else "若 office-renderer 非 soffice，请按其实际命令设置",
        "pptx_available": _check_module("pptx"),
    }

    if args.out:
        with open(args.out, "w", encoding="utf-8") as f:
            json.dump(report, f, ensure_ascii=False, indent=2)
    print(json.dumps({"status": "ok",
                      "pptx_available": report["hints"]["pptx_available"],
                      "soffice": bool(soffice),
                      "missing_pkgs": missing_pkgs,
                      "out": os.path.abspath(args.out) if args.out else None},
                     ensure_ascii=False))
    return 0


if __name__ == "__main__":
    sys.exit(main())

```

### scripts/crop_image.py

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
crop_image.py —— 从渲染页 PNG 上按像素框确定性裁剪图表，并记录裁剪日志

用法:
  python crop_image.py --in work/page-3.png --box "x1,y1,x2,y2" \
      --out work/assets/fig2.png --log work/crop_log.json [--min_size 80]

用途: 论文里的矢量图 pdfimages 取不到时，用 pdftoppm 渲染所在页，再由模型看图定位
      图的像素框，本脚本负责确定性裁剪+留档。box 用像素坐标（左上原点）。

依赖: PIL。裁剪后记录 输入/框/输出尺寸/保存路径，供证据链复核。
"""
import argparse
import json
import os
import sys

try:
    from PIL import Image
except Exception as e:  # pragma: no cover
    sys.stderr.write("缺少 Pillow。请先执行: pip install pillow\n原因: %s\n" % e)
    sys.exit(2)


def main():
    ap = argparse.ArgumentParser(description="按像素框裁剪渲染页")
    ap.add_argument("--in", dest="in_path", required=True)
    ap.add_argument("--box", required=True, help="x1,y1,x2,y2 像素坐标（左上原点）")
    ap.add_argument("--out", required=True)
    ap.add_argument("--log", default=None)
    ap.add_argument("--min_size", type=int, default=80)
    args = ap.parse_args()

    if not os.path.exists(args.in_path):
        print(json.dumps({"status": "failed", "error": "input not found"}))
        return 1
    try:
        box = [int(v.strip()) for v in args.box.split(",")]
        assert len(box) == 4
        x1, y1, x2, y2 = box
    except Exception:
        print(json.dumps({"status": "failed", "error": "box 需为 x1,y1,x2,y2 四个整数"}))
        return 1

    with Image.open(args.in_path) as im:
        W, H = im.size
        x1, x2 = max(0, min(x1, x2)), min(W, max(x1, x2))
        y1, y2 = max(0, min(y1, y2)), min(H, max(y1, y2))
        cropped = im.crop((x1, y1, x2, y2))
        if cropped.width < args.min_size or cropped.height < args.min_size:
            print(json.dumps({"status": "failed", "error": "裁剪结果过小，可能定位错误",
                              "size": [cropped.width, cropped.height]}))
            return 1
        os.makedirs(os.path.dirname(os.path.abspath(args.out)), exist_ok=True)
        cropped.save(args.out)

    rec = {"input": os.path.abspath(args.in_path), "page_size_px": [W, H],
           "box": [x1, y1, x2, y2], "output": os.path.abspath(args.out),
           "output_size_px": [x2 - x1, y2 - y1]}
    if args.log:
        with open(args.log, "a", encoding="utf-8") as f:
            f.write(json.dumps(rec, ensure_ascii=False) + "\n")
    print(json.dumps({"status": "ok", **rec}, ensure_ascii=False))
    return 0


if __name__ == "__main__":
    sys.exit(main())

```

### scripts/pptx_build.py

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
pptx_build.py —— 按页计划在指定模板上真实继承版式/占位符，生成可编辑 pptx

用法:
  python pptx_build.py --template template.pptx --plan page_plan.json \
                       --assets assets_dir --out out.pptx --log build_log.json

page_plan.json 结构:
  {
    "meta": {"audience":"...","duration_min":20,"language":"zh",
             "font_latin":null,"font_ea":null,
             "size_title_pt":30,"size_body_pt":20,"size_sub_pt":16,"size_caption_pt":12},
    "pages": [
      {"type":"title",       "title":"...", "subtitle":"...", "notes":"..."},
      {"type":"section",     "title":"...", "notes":"..."},
      {"type":"content",     "title":"...", "bullets":["..."], "notes":"..."},
      {"type":"content",     "title":"...", "bullets":["..."],
       "images":[{"path":"figs/f2.png","caption":"图2 ...","area":"right"}], "notes":"..."},
      {"type":"two_content", "title":"...", "bullets":["..."], "images":[{"path":"a.png"}], "notes":"..."}
    ]
  }

关键行为（对应"真实继承母版/版式/占位符"）:
  1) 每页先按 page.type 选最匹配 layout，再 add_slide(layout)；
  2) 标题/正文优先写入该 layout 的占位符，不新建文本框；
  3) 仅当版式缺少所需占位符时 add_textbox，并在日志记录原因；
  4) 图片等比缩放（letterbox 居中），不拉伸；图注单独加文本框；
  5) 中英文字体分别设 latin / east-asian，缺省继承主题字体；
  6) 讲稿写入 notes_slide；每页动作写 build_log.json 供逐页复核。

依赖: python-pptx, Pillow（仅读图片尺寸）。只写 --out 与 --log 两个文件。
"""
import argparse
import json
import os
import sys

try:
    from pptx import Presentation
    from pptx.util import Inches
    from pptx.dml.color import RGBColor
    from pptx.oxml.ns import qn
except Exception as e:  # pragma: no cover
    sys.stderr.write("缺少 python-pptx。请先执行: pip install python-pptx\n原因: %s\n" % e)
    sys.exit(2)

try:
    from PIL import Image
except Exception:
    Image = None


# ---------- 占位符 / 版式辅助 ----------
def _ph_name(shape):
    try:
        t = shape.placeholder_format.type
    except Exception:
        return "UNKNOWN"
    for attr in ("name",):
        try:
            n = getattr(t, attr, None)
            if n:
                return str(n).split(".")[-1].upper()
        except Exception:
            pass
    return str(t).split(".")[-1].split(" ")[0].upper()


def _signature(layout):
    return sorted(_ph_name(ph).lower() for ph in layout.shapes if ph.is_placeholder)


# 页类型 -> (匹配谓词)，按顺序取第一个命中
PAGE_RULES = [
    ("title", lambda s: "title" in s and ("subtitle" in s or "center_title" in s)),
    ("title", lambda s: "title" in s),
    ("section", lambda s: "title" in s and "body" not in s and "subtitle" not in s
               and "center_title" not in s),
    ("section", lambda s: "title" in s),
    ("two_content", lambda s: "title" in s and s.count("body") >= 2),
    ("content", lambda s: "title" in s and s.count("body") == 1),
    ("content", lambda s: "title" in s and "body" in s),
    ("title_only", lambda s: "title" in s and "body" not in s and "subtitle" not in s),
    ("picture", lambda s: "title" in s and ("body" in s or "picture" in s)),
    ("content", lambda s: "body" in s),
    ("blank", lambda s: len(s) == 0),
    ("blank", lambda s: True),
]


def resolve_layout(prs, page_type):
    layouts = list(prs.slide_layouts)
    for ptype, pred in PAGE_RULES:
        if ptype != page_type:
            continue
        for layout in layouts:
            sig = _signature(layout)
            if pred(sig):
                return layout, sig
    return layouts[0], _signature(layouts[0])


def _find_ph(slide, types):
    wanted = {t.lower() for t in types}
    for shape in slide.shapes:
        if shape.is_placeholder and _ph_name(shape).lower() in wanted:
            return shape
    return None


# ---------- 文本/字体 ----------
def _apply_font(run, latin=None, ea=None, size_pt=None, bold=None, color_hex=None):
    f = run.font
    if size_pt is not None:
        from pptx.util import Pt
        f.size = Pt(size_pt)
    if bold is not None:
        f.bold = bold
    if latin:
        f.name = latin
    if color_hex:
        try:
            f.color.rgb = RGBColor.from_string(color_hex.lstrip("#"))
        except Exception:
            pass
    if ea:  # 东亚字体：python-pptx 未直接暴露 a:ea，走 XML
        try:
            rPr = run._r.get_or_add_rPr()
            ea_el = rPr.find(qn("a:ea"))
            if ea_el is None:
                ea_el = rPr.makeelement(qn("a:ea"), {})
                rPr.append(ea_el)
            ea_el.set("typeface", ea)
        except Exception:
            pass


def _set_title(ph, text, latin, ea, size_pt):
    ph.text = text
    p = ph.text_frame.paragraphs[0]
    run = p.runs[0] if p.runs else p.add_run()
    _apply_font(run, latin=latin, ea=ea, size_pt=size_pt, bold=True)


def _set_bullets(ph, bullets, latin, ea, size_pt, sub_size_pt):
    tf = ph.text_frame
    tf.clear()
    for i, b in enumerate(bullets):
        p = tf.paragraphs[0] if i == 0 else tf.add_paragraph()
        p.text = str(b)
        p.level = 0
        for run in p.runs:
            _apply_font(run, latin=latin, ea=ea, size_pt=size_pt if i == 0 else sub_size_pt)
    while len(tf.paragraphs) > len(bullets):
        extra = tf.paragraphs[-1]
        extra._p.getparent().remove(extra._p)


# ---------- 图片 ----------
def _img_size_px(path):
    if Image is not None and os.path.exists(path):
        try:
            with Image.open(path) as im:
                return im.size
        except Exception:
            pass
    return None


def _place_image(slide, path, box, caption=None, latin="", ea="", cap_size=12):
    """等比缩放放入 box（letterbox 居中），可选图注。box 单位为 EMU。"""
    rec = {"path": path, "box_emu": list(box), "distorted": False}
    if not os.path.exists(path):
        rec["missing"] = True
        return rec
    left, top, width, height = box
    try:
        pic = slide.shapes.add_picture(path, left, top, width, height)
    except Exception as e:
        rec["error"] = str(e)
        return rec
    size = _img_size_px(path)
    if size and size[0] > 0 and size[1] > 0:
        iw, ih = size
        scale = min(width / iw, height / ih)  # EMU/px
        w = int(iw * scale)
        h = int(ih * scale)
        pic.left = left + int((width - w) / 2)
        pic.top = top + int((height - h) / 2)
        pic.width = w
        pic.height = h
        rec["natural_px"] = [iw, ih]
        rec["placed_emu"] = [w, h]
        rec["aspect_ratio"] = round(iw / ih, 4)
    else:
        rec["note"] = "无法读原始尺寸，保持占位框尺寸"
    if caption:
        cap_h = Inches(0.4)
        tb = slide.shapes.add_textbox(left, top + height - cap_h, width, cap_h)
        tb.text_frame.text = caption
        for p in tb.text_frame.paragraphs:
            for run in p.runs:
                _apply_font(run, latin=latin, ea=ea, size_pt=cap_size, bold=False)
        rec["caption_added"] = True
    return rec


def _box_for_area(prs, area):
    W, H = prs.slide_width, prs.slide_height
    if area == "left":
        return (Inches(0.6), Inches(2.0), int(W * 0.45), int(H * 0.55))
    if area == "full":
        return (Inches(0.6), Inches(1.6), int(W * 0.88), int(H * 0.6))
    if area == "top":
        return (Inches(0.6), Inches(1.4), int(W * 0.88), int(H * 0.45))
    return (int(W * 0.55), Inches(2.0), int(W * 0.4), int(H * 0.55))


# ---------- 主流程 ----------
def build(template_path, plan, assets_dir, out_path, log_path):
    prs = Presentation(template_path)
    meta = plan.get("meta", {})
    latin = meta.get("font_latin") or None
    ea = meta.get("font_ea") or None
    size_title = meta.get("size_title_pt", 30)
    size_body = meta.get("size_body_pt", 20)
    size_sub = meta.get("size_sub_pt", 16)
    cap_size = meta.get("size_caption_pt", 12)

    log = {"template": os.path.abspath(template_path),
           "plan": plan.get("_source", ""), "slides": []}
    for page in plan.get("pages", []):
        # 字段别名容错：不同模型可能用不同键名，统一归一化，避免静默丢内容
        def _g(*keys):
            for k in keys:
                if k in page and page[k]:
                    return page[k]
            return None

        ptype = str(page.get("type") or page.get("layout_type") or "content").lower()
        title = _g("title", "heading", "headline")
        subtitle = _g("subtitle", "sub_title", "byline")
        bullets = _g("bullets", "body", "points", "key_points")
        if isinstance(bullets, str):
            bullets = [bullets]
        images = _g("images", "figures", "figure", "pictures", "pics")
        if isinstance(images, dict):
            images = [images]
        notes = _g("notes", "speaker_notes", "script", "narration")
        layout, sig = resolve_layout(prs, ptype)
        slide = prs.slides.add_slide(layout)
        rec = {"page": len(log["slides"]) + 1, "type": ptype,
               "layout": layout.name, "layout_signature": sig,
               "used_placeholders": [], "added_textboxes": [], "images": []}
        if title:
            ph = _find_ph(slide, ["title", "center_title"])
            if ph is not None:
                _set_title(ph, title, latin, ea, size_title)
                rec["used_placeholders"].append(_ph_name(ph))
            else:
                tb = slide.shapes.add_textbox(Inches(0.5), Inches(0.4), Inches(9), Inches(1.0))
                tb.text_frame.text = title
                rec["added_textboxes"].append({"name": "title_fallback",
                                               "reason": "版式缺少 title 占位符"})

        if subtitle:
            ph = _find_ph(slide, ["subtitle"])
            if ph is not None:
                ph.text = subtitle
                rec["used_placeholders"].append(_ph_name(ph))
            else:
                tb = slide.shapes.add_textbox(Inches(0.5), Inches(1.6), Inches(9), Inches(0.8))
                tb.text_frame.text = subtitle
                rec["added_textboxes"].append({"name": "subtitle_fallback",
                                               "reason": "版式缺少 subtitle 占位符"})

        if bullets:
            ph = _find_ph(slide, ["body"])
            if ph is not None:
                _set_bullets(ph, bullets, latin, ea, size_body, size_sub)
                rec["used_placeholders"].append(_ph_name(ph))
            else:
                tb = slide.shapes.add_textbox(Inches(0.6), Inches(1.8), Inches(8.5), Inches(5.0))
                tf = tb.text_frame
                tf.word_wrap = True
                for i, b in enumerate(bullets):
                    p = tf.paragraphs[0] if i == 0 else tf.add_paragraph()
                    p.text = str(b)
                rec["added_textboxes"].append({"name": "body_fallback",
                                               "reason": "版式缺少 body 占位符"})

        for im in images or []:
            if not isinstance(im, dict):
                continue
            path = im.get("path") or im.get("file") or im.get("src")
            if not path:
                rec["images"].append({"missing": True, "note": "图片条目缺少 path/file/src 字段"})
                continue
            if assets_dir and not os.path.isabs(path):
                path = os.path.join(assets_dir, path)
            box = _box_for_area(prs, im.get("area", "right"))
            r = _place_image(slide, path, box, im.get("caption"), latin, ea, cap_size)
            rec["images"].append(r)

        if notes:
            try:
                slide.notes_slide.notes_text_frame.text = notes
                rec["notes_written"] = True
            except Exception as e:
                rec["notes_error"] = str(e)
        log["slides"].append(rec)

    prs.save(out_path)
    with open(log_path, "w", encoding="utf-8") as f:
        json.dump(log, f, ensure_ascii=False, indent=2)
    print(json.dumps({"status": "ok", "out": os.path.abspath(out_path),
                      "log": os.path.abspath(log_path),
                      "slides": len(log["slides"])}, ensure_ascii=False))
    return 0


def main():
    ap = argparse.ArgumentParser(description="按页计划在模板上生成可编辑 pptx")
    ap.add_argument("--template", required=True)
    ap.add_argument("--plan", required=True)
    ap.add_argument("--assets", default=None)
    ap.add_argument("--out", required=True)
    ap.add_argument("--log", default=None)
    args = ap.parse_args()
    with open(args.plan, "r", encoding="utf-8") as f:
        plan = json.load(f)
    plan["_source"] = args.plan
    log_path = args.log or (os.path.splitext(args.out)[0] + "_build_log.json")
    return build(args.template, plan, args.assets, args.out, log_path)


if __name__ == "__main__":
    sys.exit(main())

```

### scripts/pptx_export.py

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
pptx_export.py —— pptx -> PDF(逐页 PNG 预览)，并记录渲染/字体信息

用法:
  python pptx_export.py --in deck.pptx --out_dir render/ [--dpi 130] [--log render_log.json]

流程:
  1) 用 LibreOffice headless 把 pptx 转 PDF；
  2) 用 pdftoppm 渲染每页 PNG（供逐页核对）；
  3) 用 pdffonts（若有）记录 PDF 内嵌/替换字体，辅助发现"字体被替换/缺失"；
  4) 写 export_log.json：源文件、导出件、工具版本、每页 PNG、字体表、告警。

依赖: LibreOffice(soffice)、poppler(pdftoppm/pdffonts)。三者缺失时如实记录，不伪造。
"""
import argparse
import json
import os
import shutil
import subprocess
import sys


def _which(names):
    for n in names:
        p = shutil.which(n)
        if p:
            return p
    return None


def _run(cmd, timeout=300):
    """执行命令并返回 (returncode, stdout, stderr)。"""
    try:
        r = subprocess.run(cmd, stdout=subprocess.PIPE, stderr=subprocess.PIPE,
                           timeout=timeout, text=True, errors="replace")
        return r.returncode, r.stdout, r.stderr
    except FileNotFoundError:
        return 127, "", "command not found: %s" % cmd[0]
    except Exception as e:
        return -1, "", str(e)


def export(in_path, out_dir, dpi, log_path):
    os.makedirs(out_dir, exist_ok=True)
    abs_in = os.path.abspath(in_path)
    abs_out = os.path.abspath(out_dir)
    log = {"source": abs_in, "out_dir": abs_out, "dpi": dpi,
           "steps": [], "pdf": None, "pngs": [], "fonts": [], "warnings": []}

    soffice = (os.environ.get("SOFFICE_BIN") or
               _which(["soffice", "libreoffice", "unoconv",
                       "/usr/bin/soffice", "/usr/bin/libreoffice",
                       "/opt/libreoffice/program/soffice", "/usr/local/bin/soffice"]))
    if not soffice:
        log["warnings"].append("soffice 未找到，无法导出 PDF")
    else:
        rc, so, se = _run([soffice, "--headless", "--convert-to", "pdf",
                           "--outdir", abs_out, abs_in])
        log["steps"].append({"tool": soffice, "rc": rc, "stderr_tail": se[-500:]})
        pdf = os.path.join(abs_out, os.path.splitext(os.path.basename(in_path))[0] + ".pdf")
        if rc == 0 and os.path.exists(pdf) and os.path.getsize(pdf) > 0:
            log["pdf"] = pdf
        else:
            log["warnings"].append("PDF 导出失败: rc=%s" % rc)

    if log["pdf"]:
        pdftoppm = os.environ.get("PDFTOPPM_BIN") or _which(["pdftoppm"])
        prefix = os.path.join(abs_out, "page")
        if pdftoppm:
            rc, so, se = _run([pdftoppm, "-png", "-r", str(dpi), log["pdf"], prefix])
            log["steps"].append({"tool": pdftoppm, "rc": rc, "stderr_tail": se[-300:]})
            pngs = sorted(f for f in os.listdir(abs_out) if f.startswith("page") and f.endswith(".png"))
            log["pngs"] = [os.path.join(abs_out, f) for f in pngs]
            if not pngs:
                log["warnings"].append("pdftoppm 未产出 PNG")
        else:
            log["warnings"].append("pdftoppm 未找到，无法生成逐页 PNG")

        pdffonts = os.environ.get("PDFFONTS_BIN") or _which(["pdffonts"])
        if pdffonts:
            rc, so, se = _run([pdffonts, log["pdf"]])
            if rc == 0 and so:
                lines = [l.split() for l in so.splitlines()[2:] if l.strip()]
                for parts in lines:
                    if len(parts) >= 2:
                        log["fonts"].append({"name": parts[0], "type": parts[1],
                                             "emb": "yes" if len(parts) > 2 and parts[2] == "yes" else "no"})
                if any(f.get("emb") == "no" for f in log["fonts"]):
                    log["warnings"].append("存在未内嵌字体，可能被替换")
        else:
            log["warnings"].append("pdffonts 未找到，跳过字体检查")

    if log_path:
        with open(log_path, "w", encoding="utf-8") as f:
            json.dump(log, f, ensure_ascii=False, indent=2)
    print(json.dumps({"status": "ok" if log["pdf"] else "partial",
                      "pdf": log["pdf"], "pngs": len(log["pngs"]),
                      "warnings": log["warnings"], "out": os.path.abspath(log_path) if log_path else None},
                     ensure_ascii=False))
    return 0 if log["pdf"] else 1


def main():
    ap = argparse.ArgumentParser(description="导出 PPT 为 PDF/PNG 并记录渲染信息")
    ap.add_argument("--in", dest="in_path", required=True)
    ap.add_argument("--out_dir", required=True)
    ap.add_argument("--dpi", type=int, default=130)
    ap.add_argument("--log", default=None)
    args = ap.parse_args()
    log_path = args.log or os.path.join(args.out_dir, "export_log.json")
    return export(args.in_path, args.out_dir, args.dpi, log_path)


if __name__ == "__main__":
    sys.exit(main())

```

### scripts/pptx_probe.py

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
pptx_probe.py —— 模板结构分析 / 既有演示内容抽取

用法:
  python pptx_probe.py --mode template --in template.pptx --out template_report.json
  python pptx_probe.py --mode content  --in deck.pptx     --out deck_content.json [--assets out_assets_dir]

template 模式: 枚举母版、版式、占位符(索引/类型/名称/位置/尺寸)、主题字体(major/minor 的
              latin/ea/cs)、主题色，供"内容→版式映射"与"真实继承占位符"使用。
content  模式: 按页抽取既有演示的标题/正文/图片/备注，作为"既有 PPT→新模板迁移"的内容清单。

依赖: python-pptx；仅导出图片时用 Pillow。只读，不修改输入文件。
"""
import argparse
import json
import os
import sys

try:
    from pptx import Presentation
    from pptx.enum.shapes import MSO_SHAPE_TYPE
except Exception as e:  # pragma: no cover
    sys.stderr.write("缺少 python-pptx。请先执行: pip install python-pptx\n原因: %s\n" % e)
    sys.exit(2)


def _tag(el):
    return el.tag.split('}')[-1]


def _find(el, tag):
    """按 local-name 在子树中查找第一个元素。"""
    for node in el.iter():
        if _tag(node) == tag:
            return node
    return None


def _ph_name(shape):
    """占位符类型名（TITLE/BODY/SUBTITLE/...），兼容不同 python-pptx 版本。"""
    try:
        t = shape.placeholder_format.type
    except Exception:
        return None
    for attr in ("name",):
        try:
            n = getattr(t, attr, None)
            if n:
                return str(n).split(".")[-1].upper()
        except Exception:
            pass
    s = str(t)
    return s.split(".")[-1].split(" ")[0].upper()


def _emu_to_in(v):
    if v is None:
        return None
    return round(v / 914400.0, 4)


def _typeface(el):
    out = {}
    for child in el:
        name = _tag(child)
        if name in ("latin", "ea", "cs"):
            out[name] = child.get("typeface") or child.get("script")
    return out


def _theme_root(master):
    """通过 master 的关系找到 theme part 的根元素 <a:theme>。"""
    try:
        for rel in master.part.rels.values():
            if "theme" in rel.reltype:
                return rel.target_part.element
    except Exception:
        pass
    # 兜底：有些实现把主题挂在与 master 相关的 part 上
    try:
        for p in master.part.related_parts:
            el = getattr(p, "element", None)
            if el is not None and _tag(el) == "theme":
                return el
    except Exception:
        pass
    return None


def _theme_fonts(master):
    fonts = {"major": {}, "minor": {}}
    try:
        root = _theme_root(master)
        if root is None:
            return fonts
        scheme = _find(root, "fontScheme")
        if scheme is None:
            return fonts
        for kind in ("majorFont", "minorFont"):
            node = _find(scheme, kind)
            if node is not None:
                key = "major" if kind == "majorFont" else "minor"
                fonts[key] = _typeface(node)
    except Exception as e:
        fonts["_error"] = str(e)
    return fonts


def _theme_colors(master):
    colors = {}
    try:
        root = _theme_root(master)
        if root is None:
            return colors
        scheme = _find(root, "clrScheme")
        if scheme is None:
            return colors
        for node in scheme:
            name = _tag(node)
            if name == "clrScheme":
                continue
            srgb = _find(node, "srgbClr")
            sysclr = _find(node, "sysClr")
            if srgb is not None and srgb.get("val"):
                colors[name] = "#" + srgb.get("val").upper()
            elif sysclr is not None:
                colors[name] = "sys:" + (sysclr.get("val") or sysclr.get("lastClr") or "?")
    except Exception as e:
        colors["_error"] = str(e)
    return colors


def _classify_layout(layout):
    names = sorted(_ph_name(ph).lower() for ph in layout.shapes if ph.is_placeholder)
    return "+".join(names) if names else "blank"


def template_mode(in_path, out_path):
    prs = Presentation(in_path)
    report = {
        "file": os.path.abspath(in_path),
        "slide_size": {
            "width_in": _emu_to_in(prs.slide_width),
            "height_in": _emu_to_in(prs.slide_height),
            "width_emu": prs.slide_width,
            "height_emu": prs.slide_height,
        },
        "masters": [],
        "layouts": [],
    }
    for mi, master in enumerate(prs.slide_masters):
        mrec = {
            "index": mi,
            "name": getattr(master, "name", None),
            "theme_fonts": _theme_fonts(master),
            "theme_colors": _theme_colors(master),
            "layouts": [],
        }
        for li, layout in enumerate(master.slide_layouts):
            lrec = {
                "master_index": mi,
                "layout_index": li,
                "name": layout.name,
                "signature": _classify_layout(layout),
                "placeholders": [],
            }
            for ph in layout.shapes:
                if not ph.is_placeholder:
                    continue
                pf = ph.placeholder_format
                lrec["placeholders"].append({
                    "idx": pf.idx,
                    "type": _ph_name(ph),
                    "name": ph.name,
                    "left_in": _emu_to_in(ph.left),
                    "top_in": _emu_to_in(ph.top),
                    "width_in": _emu_to_in(ph.width),
                    "height_in": _emu_to_in(ph.height),
                })
            mrec["layouts"].append(lrec)
            report["layouts"].append(lrec)
        report["masters"].append(mrec)

    with open(out_path, "w", encoding="utf-8") as f:
        json.dump(report, f, ensure_ascii=False, indent=2)
    print(json.dumps({"status": "ok", "out": os.path.abspath(out_path),
                      "masters": len(report["masters"]),
                      "layouts": len(report["layouts"])}, ensure_ascii=False))
    return 0


def content_mode(in_path, out_path, assets_dir):
    prs = Presentation(in_path)
    slides = []
    if assets_dir:
        os.makedirs(assets_dir, exist_ok=True)
    for si, slide in enumerate(prs.slides):
        rec = {"page": si + 1, "title": None, "texts": [], "images": [], "notes": ""}
        for shape in slide.shapes:
            ptype = _ph_name(shape)
            if ptype in ("TITLE", "CENTER_TITLE"):
                rec["title"] = shape.text.strip()
            elif shape.shape_type == MSO_SHAPE_TYPE.PICTURE:
                img = {"name": shape.name,
                       "left_in": _emu_to_in(shape.left), "top_in": _emu_to_in(shape.top),
                       "width_in": _emu_to_in(shape.width), "height_in": _emu_to_in(shape.height)}
                if assets_dir:
                    try:
                        ext = (shape.image.ext or "png").lower()
                        fname = "slide%02d_%s.%s" % (si + 1, _safe(shape.name), ext)
                        with open(os.path.join(assets_dir, fname), "wb") as fh:
                            fh.write(shape.image.blob)
                        img["file"] = fname
                    except Exception as e:
                        img["extract_error"] = str(e)
                rec["images"].append(img)
            elif shape.has_text_frame and shape.text.strip():
                rec["texts"].append({"name": shape.name,
                                     "is_placeholder": bool(shape.is_placeholder),
                                     "text": shape.text})
        try:
            rec["notes"] = (slide.notes_slide.notes_text_frame.text or "").strip()
        except Exception:
            rec["notes"] = ""
        slides.append(rec)
    with open(out_path, "w", encoding="utf-8") as f:
        json.dump({"file": os.path.abspath(in_path), "slide_count": len(slides), "slides": slides},
                  f, ensure_ascii=False, indent=2)
    print(json.dumps({"status": "ok", "out": os.path.abspath(out_path),
                      "slides": len(slides)}, ensure_ascii=False))
    return 0


def _safe(name):
    return "".join(c if c.isalnum() or c in "-_" else "_" for c in (name or "img"))


def main():
    ap = argparse.ArgumentParser(description="pptx 模板分析 / 内容抽取")
    ap.add_argument("--mode", required=True, choices=["template", "content"])
    ap.add_argument("--in", dest="in_path", required=True)
    ap.add_argument("--out", required=True)
    ap.add_argument("--assets", default=None)
    args = ap.parse_args()
    if args.mode == "template":
        return template_mode(args.in_path, args.out)
    return content_mode(args.in_path, args.out, args.assets)


if __name__ == "__main__":
    sys.exit(main())

```

### scripts/pptx_verify.py

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
pptx_verify.py —— 对生成的演示做逐页校验，输出可复核的 JSON 报告

用法:
  python pptx_verify.py --in deck.pptx [--template template.pptx] [--out verify_report.json]

检查项:
  1) 母版/版式继承：每页是否引用真实 layout、占位符是否被使用（is_placeholder 计数）；
  2) 文本溢出：按字号与框宽估算每段所需高度 vs 框高，标记 overflow；
  3) 图片变形：对比放置后的有效宽高比与自然宽高比，标记 distortion；
  4) 字体清单与字号范围（含中英文字体是否设置）；
  5) 页级完整性：标题、正文、图、备注是否存在；
  6) 整册一致性：页数、每页标题位置/字号分布。

依赖: python-pptx, Pillow（读图片自然尺寸，可选）。只读，不修改输入。
"""
import argparse
import json
import os
import sys
import math

try:
    from pptx import Presentation
    from pptx.enum.shapes import MSO_SHAPE_TYPE
except Exception as e:  # pragma: no cover
    sys.stderr.write("缺少 python-pptx。请先执行: pip install python-pptx\n原因: %s\n" % e)
    sys.exit(2)

try:
    from PIL import Image
except Exception:
    Image = None

EMU_PER_PT = 12700


def _emu_pt(v):
    return v / EMU_PER_PT if v is not None else None


def _ph_name(shape):
    try:
        t = shape.placeholder_format.type
    except Exception:
        return None
    for attr in ("name",):
        try:
            n = getattr(t, attr, None)
            if n:
                return str(n).split(".")[-1].upper()
        except Exception:
            pass
    return str(t).split(".")[-1].split(" ")[0].upper()


def _char_width_pt(size_pt, text):
    """估算单字符平均宽度(磅)：CJK 约 1.0*size，拉丁约 0.52*size，混合按比例。"""
    if not text:
        return size_pt * 0.8
    cjk = sum(1 for c in text
              if '\u4e00' <= c <= '\u9fff' or '\u3000' <= c <= '\u303f' or '\uff00' <= c <= '\uffef')
    ratio = cjk / len(text)
    return size_pt * (0.52 + 0.48 * ratio)


def _estimate_overflow(shape):
    """返回 (overflowed, ratio, detail)。ratio = 估算所需高度 / 框高。"""
    tf = shape.text_frame
    width_pt = _emu_pt(shape.width) or 500
    height_pt = _emu_pt(shape.height) or 100
    needed = 0.0
    details = []
    for para in tf.paragraphs:
        text = para.text
        if not text.strip():
            needed += 12
            continue
        size = None
        for r in para.runs:
            if r.font.size is not None:
                size = r.font.size.pt
                break
        size = size or 18.0
        cw = _char_width_pt(size, text)
        cpl = max(int((width_pt - 10) / cw), 4)
        segs = text.split("\n") or [text]
        lines = sum(max(1, math.ceil(len(s) / cpl)) for s in segs)
        line_h = size * 1.25
        needed += lines * line_h + 2
        details.append({"size_pt": round(size, 1), "chars": len(text),
                        "chars_per_line": cpl, "lines": lines})
    ratio = needed / height_pt if height_pt > 0 else 9.9
    return ratio > 1.05, round(ratio, 2), {"needed_pt": round(needed, 1),
                                           "box_pt": round(height_pt, 1),
                                           "paragraphs": details}


def _img_natural_aspect(shape):
    try:
        img = shape.image
        w, h = img.size
        if w and h:
            return w / h
    except Exception:
        pass
    if Image is not None:
        try:
            import io
            blob = shape.image.blob
            with Image.open(io.BytesIO(blob)) as im:
                w, h = im.size
                if w and h:
                    return w / h
        except Exception:
            pass
    return None


def verify(in_path, template_path, out_path):
    prs = Presentation(in_path)
    rep = {"file": os.path.abspath(in_path),
           "slide_count": len(prs.slides),
           "slide_size_in": [round(_emu_pt(prs.slide_width) / 72, 3),
                             round(_emu_pt(prs.slide_height) / 72, 3)],
           "slides": [], "summary": {}}

    title_positions = []
    title_sizes = []
    n_overflow = n_distort = n_no_layout = n_textboxes = n_ph_shapes = 0

    for si, slide in enumerate(prs.slides):
        srec = {"page": si + 1, "layout": None, "master": None, "placeholder_shapes": 0,
                "added_textboxes": 0, "pictures": [], "fonts": set(),
                "title": None, "has_notes": False, "issues": []}
        try:
            srec["layout"] = slide.slide_layout.name if slide.slide_layout is not None else None
        except Exception:
            srec["layout"] = None
        try:
            srec["master"] = slide.slide_layout.slide_master.name if slide.slide_layout is not None else None
        except Exception:
            srec["master"] = None
        if slide.slide_layout is None:
            n_no_layout += 1
            srec["issues"].append("no_layout")

        for shape in slide.shapes:
            ptype = _ph_name(shape)
            if shape.is_placeholder:
                n_ph_shapes += 1
                srec["placeholder_shapes"] += 1
            elif shape.has_text_frame and shape.text_frame.text.strip():
                n_textboxes += 1
                srec["added_textboxes"] += 1

            if shape.has_text_frame:
                for p in shape.text_frame.paragraphs:
                    for r in p.runs:
                        if r.font.name:
                            srec["fonts"].add(r.font.name)
                        if r.font.size is not None:
                            srec.setdefault("sizes", set()).add(round(r.font.size.pt, 1))
                if ptype in ("TITLE", "CENTER_TITLE"):
                    srec["title"] = shape.text.strip()
                    title_positions.append(round(_emu_pt(shape.left), 1))
                    p0 = shape.text_frame.paragraphs[0] if shape.text_frame.paragraphs else None
                    r0 = p0.runs[0] if p0 and p0.runs else None
                    if r0 is not None and r0.font.size is not None:
                        title_sizes.append(round(r0.font.size.pt, 1))
                elif ptype in ("BODY", "TEXT"):
                    overflow, ratio, detail = _estimate_overflow(shape)
                    if overflow:
                        n_overflow += 1
                        srec["issues"].append({"overflow": {"ratio": ratio, **detail}})
                    srec.setdefault("body_overflow_ratio", []).append(ratio)

            if shape.shape_type == MSO_SHAPE_TYPE.PICTURE:
                nat = _img_natural_aspect(shape)
                eff_w = shape.width * (1 - (shape.crop_left or 0) - (shape.crop_right or 0))
                eff_h = shape.height * (1 - (shape.crop_top or 0) - (shape.crop_bottom or 0))
                eff = eff_w / eff_h if eff_h else None
                pic = {"name": shape.name,
                       "effective_aspect": round(eff, 4) if eff else None,
                       "natural_aspect": round(nat, 4) if nat else None}
                if nat and eff:
                    diff = abs(eff - nat) / nat
                    pic["distorted"] = diff > 0.03
                    if pic["distorted"]:
                        n_distort += 1
                        srec["issues"].append({"distortion": {"name": shape.name,
                                                              "diff_pct": round(diff * 100, 1)}})
                srec["pictures"].append(pic)

        try:
            srec["has_notes"] = bool(slide.notes_slide.notes_text_frame.text.strip())
        except Exception:
            pass
        srec["fonts"] = sorted(srec["fonts"])
        if not srec["title"]:
            srec["issues"].append("no_title")
        rep["slides"].append(srec)

    rep["summary"] = {
        "slide_count": len(prs.slides),
        "overflow_pages": n_overflow,
        "distorted_images": n_distort,
        "no_layout_pages": n_no_layout,
        "placeholder_shapes": n_ph_shapes,
        "added_textboxes": n_textboxes,
        "title_position_unique_pt": sorted(set(round(x, 0) for x in title_positions)),
        "title_size_unique_pt": sorted(set(s for s in title_sizes if s is not None)),
    }
    if template_path and os.path.exists(template_path):
        try:
            tpl = Presentation(template_path)
            rep["template_comparison"] = {
                "template_masters": len(tpl.slide_masters),
                "deck_masters": len(prs.slide_masters),
                "template_layouts": len(tpl.slide_layouts),
                "deck_layouts": len(prs.slide_layouts),
                "template_master_names": sorted(getattr(m, "name", "") for m in tpl.slide_masters),
                "deck_master_names": sorted(getattr(m, "name", "") for m in prs.slide_masters),
                "template_layout_names": sorted(l.name for l in tpl.slide_layouts),
                "deck_layout_names": sorted(l.name for l in prs.slide_layouts),
            }
        except Exception as e:
            rep["template_comparison"] = {"error": str(e)}

    issues = n_overflow + n_distort + n_no_layout
    rep["verdict"] = "pass" if issues == 0 else ("warn" if issues <= 3 else "fail")
    if out_path:
        with open(out_path, "w", encoding="utf-8") as f:
            json.dump(rep, f, ensure_ascii=False, indent=2)
    print(json.dumps({"status": "ok", "verdict": rep["verdict"],
                      "overflow_pages": n_overflow, "distorted_images": n_distort,
                      "no_layout_pages": n_no_layout, "slides": len(prs.slides),
                      "out": os.path.abspath(out_path) if out_path else None},
                     ensure_ascii=False))
    return 0


def main():
    ap = argparse.ArgumentParser(description="校验生成的学术 PPT")
    ap.add_argument("--in", dest="in_path", required=True)
    ap.add_argument("--template", default=None)
    ap.add_argument("--out", default=None)
    args = ap.parse_args()
    return verify(args.in_path, args.template, args.out)


if __name__ == "__main__":
    sys.exit(main())

```

### scripts/result_json.py

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
result_json.py —— 从 case.json 的 output_contract + /app/output 真实产物，确定性生成 result.json

用法:
  python result_json.py --case /input/case.json --outputs /app/output \
      --status success|partial|failed --out /app/output/result.json --map work/mapping_report.json

做什么:
  1) 递归查找 case.json 里的 output_contract（多键名兜底），抽出所有字段名；
  2) 扫描 /app/output 的真实产物（pptx/pdf/png/evidence/report），统计页数；
  3) 按字段名启发式映射到真实产物路径/数值；
  4) 输出 result.json（契约字段 + case_id + status + sources + uncertainty + change_log），
     并另写 mapping_report.json 记录"每个契约字段 → 映射结果/未匹配"，供 Agent 逐条核对改错。

纯标准库实现，不依赖 python-pptx，缺失产物也能如实生成并标注。
"""
import argparse
import glob
import json
import os
import sys
import zipfile

CONTRACT_KEYS = ("output_contract", "outputs", "output_schema", "expected_outputs",
                 "result_schema", "answer_fields", "result_fields", "contract")


def _find_contract(obj):
    """递归找契约。返回 (字段名列表) 或 None。"""
    if isinstance(obj, dict):
        for k in CONTRACT_KEYS:
            if k in obj:
                return _extract_fields(obj[k])
        for v in obj.values():
            r = _find_contract(v)
            if r:
                return r
    elif isinstance(obj, list):
        for v in obj:
            r = _find_contract(v)
            if r:
                return r
    return None


def _extract_fields(contract):
    """契约可能是 dict {name: spec}、list[str]、list[dict{name:...}]。返回字段名列表。"""
    names = []
    if isinstance(contract, dict):
        names = list(contract.keys())
    elif isinstance(contract, list):
        for item in contract:
            if isinstance(item, str):
                names.append(item)
            elif isinstance(item, dict):
                for k in ("name", "field", "key"):
                    if k in item:
                        names.append(item[k])
                        break
    return [str(n) for n in names]


def _slide_count(pptx_path):
    """stdlib 统计 pptx 里的 slide XML 数，不依赖 python-pptx。"""
    if not pptx_path or not os.path.exists(pptx_path):
        return None
    try:
        with zipfile.ZipFile(pptx_path) as z:
            return sum(1 for n in z.namelist()
                       if n.startswith("ppt/slides/slide") and n.endswith(".xml"))
    except Exception:
        return None


def _scan_outputs(outputs_dir):
    """扫描产物，返回 ctx。"""
    def rel(p):
        return os.path.relpath(p, outputs_dir).replace(os.sep, "/")
    pptx = sorted(glob.glob(os.path.join(outputs_dir, "**", "*.pptx"), recursive=True))
    pdf = sorted(glob.glob(os.path.join(outputs_dir, "**", "*.pdf"), recursive=True))
    pngs = sorted(glob.glob(os.path.join(outputs_dir, "**", "*.png"), recursive=True))
    evidence = None
    report = None
    for p in glob.glob(os.path.join(outputs_dir, "**", "*.json"), recursive=True):
        base = os.path.basename(p).lower()
        if "evidence" in base or "mapping" in base:
            evidence = evidence or p
        if "render_report" in base or "report" in base:
            report = report or p
    main_pptx = pptx[0] if pptx else None
    main_pdf = pdf[0] if pdf else None
    return {
        "pptx": main_pptx, "pdf": main_pdf,
        "pptx_rel": rel(main_pptx) if main_pptx else None,
        "pdf_rel": rel(main_pdf) if main_pdf else None,
        "pngs_rel": [rel(p) for p in pngs] if pngs else [],
        "png_count": len(pngs),
        "evidence_rel": rel(evidence) if evidence else None,
        "report_rel": rel(report) if report else None,
        "slide_count": _slide_count(main_pptx),
    }


def _map_field(name, ctx, case_id, status):
    n = name.lower().strip()
    # case_id
    if ("case" in n and "id" in n) or n in ("case_id", "id"):
        return case_id
    # 状态
    if n in ("status", "state", "outcome", "result_status"):
        return status
    # 页数
    if any(k in n for k in ("slide", "page")) and any(k in n for k in ("count", "num", "total", "n_")):
        return ctx["slide_count"]
    # pptx
    if any(k in n for k in ("pptx", "ppt", "presentation", "deck", "slides", "slide")):
        return ctx["pptx_rel"] or ctx["slide_count"]
    # pdf
    if "pdf" in n:
        return ctx["pdf_rel"]
    # png / 预览
    if any(k in n for k in ("png", "preview", "render", "image", "screenshot")):
        if "report" in n or "log" in n:
            return ctx["report_rel"]
        return ctx["pngs_rel"] if ("list" in n or "s" in n or "preview" in n or "png" in n) else (ctx["pngs_rel"][0] if ctx["pngs_rel"] else None)
    # 证据
    if any(k in n for k in ("evidence", "mapping", "trace", "source", "citation", "proof")):
        return ctx["evidence_rel"]
    # 报告
    if "report" in n or "log" in n:
        return ctx["report_rel"]
    return None


def main():
    ap = argparse.ArgumentParser(description="从契约+产物生成 result.json")
    ap.add_argument("--case", required=True)
    ap.add_argument("--outputs", required=True)
    ap.add_argument("--status", default="success", choices=["success", "partial", "failed"])
    ap.add_argument("--out", default=None)
    ap.add_argument("--map", dest="map_path", default=None)
    args = ap.parse_args()

    with open(args.case, "r", encoding="utf-8") as f:
        case = json.load(f)
    case_id = case.get("case_id") or case.get("id") or case.get("caseId") or "unknown"
    fields = _find_contract(case) or []
    ctx = _scan_outputs(args.outputs)
    ctx["case_id"] = case_id
    ctx["status"] = args.status

    mapping = []
    result = {"case_id": case_id, "status": args.status}
    for fn in fields:
        val = _map_field(fn, ctx, case_id, args.status)
        result[fn] = val
        mapping.append({"contract_field": fn, "mapped_value": val,
                        "resolved": val is not None})

    # 契约外仍保留可核验性字段（不覆盖契约已有键）
    for extra_key, extra_val in (
        ("sources", [{"path": ctx["pptx_rel"] or "", "kind": "presentation"},
                     {"path": ctx["pdf_rel"] or "", "kind": "rendered_pdf"}]),
        ("uncertainty", [{"item": "契约字段自动映射", "status": "auto",
                          "note": "mapping_report 中 resolved=false 的字段需人工补"}]),
        ("change_log", [{"action": "result_json.py 自动生成", "note": "请核对 mapping_report"}]),
        ("_auto_generated", True),
    ):
        if extra_key not in result:
            result[extra_key] = extra_val

    out = args.out or os.path.join(args.outputs, "result.json")
    with open(out, "w", encoding="utf-8") as f:
        json.dump(result, f, ensure_ascii=False, indent=2)

    map_out = args.map_path or os.path.join(os.path.dirname(out), "mapping_report.json")
    with open(map_out, "w", encoding="utf-8") as f:
        json.dump({"case_id": case_id, "contract_fields": fields,
                   "mapping": mapping,
                   "unresolved": [m["contract_field"] for m in mapping if not m["resolved"]],
                   "outputs_scan": ctx}, f, ensure_ascii=False, indent=2)

    print(json.dumps({"status": "ok", "out": os.path.abspath(out),
                      "map": os.path.abspath(map_out),
                      "contract_fields": len(fields),
                      "unresolved": [m["contract_field"] for m in mapping if not m["resolved"]]},
                     ensure_ascii=False))
    return 0


if __name__ == "__main__":
    sys.exit(main())

```

---

## 三、SUBMISSION.md（作品说明：好任务 / 好作品 / 好效果）

# 学术 PPT 模板与格式适配 —— 作品说明

## 好任务

科研人员做学术汇报时，常把论文或研究材料"组织成 PPT"。真正的难点不是生成页数，而是三件事能否稳定做到：**指定模板是否被真实套用**（母版/版式/占位符继承可查）、**页内内容与源论文和图表是否对得上**、**整册版式与导出结果能否被他人复跑并逐页核对**。

现有 AI Agent 的常见失败与此高度吻合：论文整段粘进默认模板、母版与版式没有真正继承；文本框溢出后靠把字号压到不可读来硬塞；图表被拉伸变形、图号与正文错位；只修好封面和前三页、其余仍是旧模板；导出 PDF 后字体被替换、图片丢失。结果"看起来像 PPT"，却进不了真实科研流程。

本作品针对这一真实痛点，把"内容组织 + 模板套用 + 版式约束 + 图表适配 + 批量一致性 + 导出渲染"六类要素落成一个**可被 Agent 调用的确定性方法**：模型负责内容理解（提主线、写要点、定位证据），脚本负责渲染与校验（真实继承占位符、等比放图、逐页检查），从而把"不稳定的人工拼凑"变成"可复跑、可逐页核对的流水线"。

## 好作品

本作品是一个 Skill（`SKILL.md` + 7 个脚本：环境自检、模板分析、取图裁剪、构建、校验、导出、结果封装），装在 `/skills/weekly-skill` 后由 DeepSeek Harness 在每个案例上实际运行。

**关键流程（八步）**：

1. 读 `/input/case.json` 与 `task.md`，确认源材料、目标模板、受众/时长/页数约束与 `output_contract` 字段；
2. 解析真实 PDF（`pdftotext` 取文、`pdftoppm` 渲染看图），抽取研究问题/方法/结果/局限/结论与图号/表号/关键数字；
3. 提炼"一页一主张"主线；
4. 生成页计划 `page_plan.json`（页类型、标题、要点、图、讲稿、来源定位）；
5. 用 `pptx_probe.py` 读模板母版/版式/占位符/主题字体与主题色，得到占位符签名；
6. 用 `pptx_build.py` 按"页类型→版式"映射真实继承占位符生成可编辑 pptx（缺占位符才新建文本框并记原因），图片等比缩放不拉伸；
7. 用 `pptx_export.py` 导出 PDF/逐页 PNG 并检查字体内嵌；用 `pptx_verify.py` 逐页校验溢出/变形/继承/字体/一致性；
8. 生成逐页证据映射与渲染记录，回填 `result.json`。

**输入输出**：输入 = 论文/材料 PDF + 目标模板 `.pptx`（可选起始 deck）+ 约束；输出 = 可编辑 `.pptx` + 导出 `.pdf`/`.png` + 逐页证据映射 + 渲染/版本记录 + `result.json`。

**适用条件**：学术汇报/组会/答辩/项目汇报等"材料→演示"场景；支持从论文新建，也支持"既有 PPT→新模板迁移"（先 `pptx_probe.py --mode content` 抽内容，再按同一页计划重排进目标模板）。依赖 python-pptx、Pillow、LibreOffice、poppler，均写明了缺失时的处置。

**自查方法**：`pptx_verify.py` 输出 `verdict=pass/warn/fail` 与逐页问题清单，非 pass 逐条修复后再导出复核。

## 好效果

与"不加载 Skill 的基础 Agent"相比，本作品在相同输入、相同模板、相同导出环境下的预期增益：

- **质量增益**：基础 Agent 倾向把论文整段粘进默认版式、拉伸图片、不校验导出；本 Skill 强制"真实继承版式/占位符→等比放图→导出校验→逐页证据映射"闭环，使母版继承可查、图号与正文一致、导出件与 pptx 一致、每页可定位到源。
- **效率增益**：解析/规划之外，模板分析、构建、导出、校验四步全部脚本化，各一次执行完成，减少逐页人工排版与返工；失败时按 stderr 定位而非盲试，降低返工页数。
- **可验证性**：`build_log.json`（每页用了哪个版式/占位符/哪些 fallback）、`verify_report.json`（逐页溢出/变形/字体/一致性）、`render_report.json`（源文件/导出件/字体/变更）构成可复核证据链，支撑他人复跑与逐页核对，而非文字自述。

以上为按题面方法的预期效果；实际以平台固定案例与对照结果为准。

