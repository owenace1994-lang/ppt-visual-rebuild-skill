# PPT Visual Rebuild Skill

> 把 AI 生成的 PPT 页面视觉稿，重建为真正可编辑、可复用、字体稳定、可正式交付的 PowerPoint 文件。

`ppt-visual-rebuild-skill` 是一套面向 Codex、LLM Agent 和设计团队的演示文稿重建工作流。它解决的不是“如何把图片放进 PPT”，而是如何从 GPTimage2、即梦、Midjourney、DALL·E 或其他图像模型生成的页面视觉稿中，恢复标题、正文、流程、图表、卡片、箭头和版式结构，并交付可维护的 PPTX、PDF 预览和检查报告。

准备发布仓库时，可直接参考 [GitHub Skill 发布说明](GITHUB_SKILL_DESCRIPTION.md) 中的 About 简介、Topics、安装说明和 Release 文案。

## 项目简介

AI 图像模型可以快速探索 PPT 的视觉气质，但生成结果通常是一张锁死的位图。它适合预览方向，却不适合会议修改、多人协作、内容复用和长期沉淀。

本项目提供一套可执行方法：

- 将复杂氛围图、摄影、插画、UI 截图拆分为背景或独立图片资产；
- 将关键信息重建为 PowerPoint 原生对象；
- 保持原视觉稿的构图、配色、信息密度和深浅页节奏；
- 统一安全字体，避免换机后字体丢失；
- 通过多轮结构、编辑性、视觉和字体检查完成正式交付。

## 适用场景

- 设计汇报与创意提案
- 品牌方案与 Brand Kit 说明
- 项目复盘、季度复盘和周会材料
- AI Workflow、Agent、Skill 或产品能力汇报
- 策略型 PPT、白皮书和作品集式演示
- 只有页面截图、扫描页或图片包的旧演示文稿重建

## 核心流程

```text
项目 Brief 与页面说明
        ↓
生成或收集逐页视觉稿
        ↓
检查页数、顺序、尺寸和字体要求
        ↓
逐页拆解：背景 / 图片资产 / 文本 / 结构
        ↓
清理背景：去除将被重建的文字和前景说明
        ↓
PowerPoint 原生重建：文本、卡片、流程、图表
        ↓
统一字体、颜色、对齐和深浅页节奏
        ↓
导出 PPTX、PDF 和检查报告
```

## 输入文件要求

推荐项目至少包含：

1. `project_brief.md`：主题、受众、目标和交付要求。
2. `slide_readme.md`：章节结构、页数、整体风格和叙事逻辑。
3. 按 `P01-P18` 等明确编号排序的页面视觉图。
4. `page_specs.md`：每页标题、文案、视觉说明和可编辑要求。
5. 品牌资产、Logo、色板、字体偏好和参考图（如有）。

图片应使用统一画布。推荐 16:9、1920×1080 或接近该比例的高分辨率 PNG。

详见 [输入要求](docs/02_input_requirements.md)。

## 输出文件要求

标准交付包括：

- `<项目名>_可编辑版.pptx`
- `<项目名>_预览.pdf`
- `检查报告.md`

检查报告应逐页说明：

- 是否可编辑；
- 哪些区域使用背景图；
- 哪些元素为原生文本和形状；
- 字体使用情况；
- 已修复问题；
- 仍需人工微调的内容。

## 快速开始

1. 使用 [项目 Brief 模板](templates/project_brief_template.md) 填写背景与交付要求。
2. 使用 [整套页面说明模板](templates/slide_readme_template.md) 定义章节与视觉节奏。
3. 使用 [逐页规格模板](templates/page_spec_template.md) 补充每页内容。
4. 按编号整理页面图片并放入项目目录。
5. 将 [PPT 重建 Prompt](prompts/ppt_rebuild_codex_prompt.md) 发送给 Codex。
6. 使用 [质量检查 Prompt](prompts/ppt_quality_review_prompt.md) 完成复核。

也可以直接使用：

```text
Use $ppt-visual-rebuild-skill to rebuild the supplied AI-generated slide visuals
into an editable, font-safe PPTX, then export a PDF preview and check report.
```

## 推荐工作流

### 1. 先写内容，再生成视觉稿

先确定叙事结构和每页信息层级，再使用 [视觉稿 Prompt 框架](prompts/image_generation_prompt_framework.md) 生成页面。不要让模型同时决定全部内容、结构和视觉。

### 2. 视觉稿必须带页面说明

图片只能说明“看起来是什么样”，不能可靠传递准确文案、表格数据和编辑边界。建议始终附带 README 与 page specs。

### 3. 背景和前景分开处理

复杂山峰、月球、空间、产品摄影、界面截图和画布截图可以作为背景或分离图片资产；标题、正文、流程、卡片和关键标注必须重建。

### 4. 把验证当成交付的一部分

最终文件必须在 PowerPoint 中实际打开并导出预览。仅验证 PPTX 是合法 ZIP 并不足以证明它可以用于正式汇报。

## 与传统 PPT 制作方式的区别

| 方式 | 输入 | 优点 | 主要问题 |
|---|---|---|---|
| 手工从空白页制作 | 文稿与设计规范 | 编辑性最高 | 周期长，视觉探索成本高 |
| 整页图片型 PPT | 页面截图 | 制作最快 | 无法修改、无法复用、搜索困难 |
| 普通模板套版 | 文稿与模板 | 稳定、批量化 | 容易失去原视觉风格 |
| 本 Skill | AI 视觉稿 + 页面说明 | 兼顾视觉探索、编辑性和交付质量 | 需要逐页拆解、图像清理和严格检查 |

## 常见问题

### 是否可以保留整页图片？

不能把整页图片作为常规最终页。复杂背景可以保留，但关键标题、正文、流程、图表和卡片必须重建。

### 每个图标都必须是 PowerPoint 形状吗？

不必。承载品牌或视觉身份的图标可以从原稿分离或使用品牌资产；普通结构图形和连接线应优先使用原生对象。

### 如何避免字体丢失？

先检查本机字体，再统一使用常见字体。推荐中文使用 Microsoft YaHei，英文和数字使用 Arial。保存后再次检查 PPTX 中实际记录的字体名称。

### 只有图片，没有原始文案怎么办？

可以通过 OCR 和人工识别恢复，但准确率低于“图片 + 页面说明”。数据、专有名词和结论必须人工确认。

### 是否能做到 100% 像素级一致？

结构和视觉层级可以高度还原，但 PowerPoint 排版引擎、字体度量和图片生成结果会带来细微差异。优先保证信息准确、可编辑和正式演示效果。

## 通用演示项目（虚构演示）

仓库提供一个虚构的通用演示项目，只用于说明文件组织、页结构和检查报告格式，不包含真实品牌、客户项目、商业数据或实际交付文件。

- [演示项目说明](docs/07_demo_project.md)
- [12 页结构示例](examples/demo_project/slide_structure.md)
- [逐页规格示例](examples/demo_project/page_specs.md)
- [检查报告示例](examples/demo_project/check_report_sample.md)

## 项目结构

```text
ppt-visual-rebuild-skill/
├─ README.md
├─ SKILL.md
├─ GITHUB_SKILL_DESCRIPTION.md
├─ docs/
├─ templates/
├─ prompts/
├─ examples/
├─ assets/
└─ PROJECT_CHECK_REPORT.md
```

## License

MIT License。请勿在公开仓库中提交真实客户文件、商业品牌资产、未授权字体或包含敏感信息的演示内容。
