# PPT 视觉稿生成 Prompt 框架

本框架用于先生成可供重建的页面视觉稿。它强调页面结构清晰、内容区域稳定和整套风格一致。

## 1. 全局风格总控

```text
为一套 {{DECK_TOPIC}} 演示文稿生成统一的 16:9 页面视觉稿。

受众：{{AUDIENCE}}
汇报场景：{{SCENARIO}}
风格关键词：{{STYLE_KEYWORDS}}
视觉系统：{{DESIGN_SYSTEM}}
主色：{{PRIMARY_COLORS}}
强调色：{{ACCENT_COLOR}}
中文字体气质：{{CJK_TYPOGRAPHY_MOOD}}
英文与数字字体气质：{{LATIN_TYPOGRAPHY_MOOD}}
网格：{{GRID_RULE}}
卡片与线条：{{CARD_AND_LINE_RULE}}
深浅页节奏：{{DARK_LIGHT_RHYTHM}}

整套页面保持相同页边距、标题层级、强调色逻辑、页脚位置和信息密度。
```

## 2. 单页目标

```text
页码：{{PAGE_NUMBER}}
页面类型：{{PAGE_TYPE}}
页面目标：{{PAGE_GOAL}}
听众看完后应理解：{{TAKEAWAY}}
```

## 3. 版式要求

```text
标题区域：{{TITLE_AREA}}
正文区域：{{BODY_AREA}}
卡片或流程区域：{{STRUCTURE_AREA}}
主视觉区域：{{HERO_VISUAL_AREA}}
页脚区域：{{FOOTER_AREA}}
留白策略：{{WHITESPACE}}
对齐方式：{{ALIGNMENT}}
```

不要让装饰穿过可读文字。关键文案区域需要稳定、清晰、便于后续覆盖为 PowerPoint 原生文本。

## 4. 内容要求

```text
主标题（准确）：{{TITLE}}
副标题（准确）：{{SUBTITLE}}
核心结论（准确）：{{KEY_MESSAGE}}
卡片或流程：
{{CARDS_OR_FLOW}}
关键数据：
{{DATA}}
```

图像模型可能无法准确生成文字。视觉稿中的文字主要用于位置和层级参考，准确文案另附在 page specs 中。

## 5. 文字区域要求

```text
标题不超过 {{TITLE_LINES}} 行。
正文每段不超过 {{BODY_LINES}} 行。
卡片标题保持短句。
文字与背景有明确对比。
文本区域不要被复杂图片、光斑或纹理覆盖。
为后续可编辑重建保留清晰边界。
```

## 6. 深色页 / 浅色页节奏

深色页适合：

- 封面；
- 章节页；
- 重点结论；
- 对比和收束；
- 科技或未来工作流。

浅色页适合：

- 解释背景；
- 复杂流程；
- 信息密集列表；
- Brand Kit；
- 方法沉淀。

单页指定：

```text
本页使用 {{DARK_OR_LIGHT}} 场。
与上一页形成 {{RHYTHM_RELATION}}。
```

## 7. 规避事项

- 不建议使用普通企业模板式标题加三卡片布局，除非内容确实适合。
- 不建议使用无意义渐变球、光斑和过度发光。
- 不建议让复杂纹理进入正文区域。
- 不建议使用过多颜色家族。
- 不建议使用不一致的圆角和线宽。
- 不建议把全部内容缩成难以阅读的小字。
- 不建议生成错误 Logo、伪品牌字或水印。
- 不建议让页面视觉依赖无法重建的密集装饰。
- 不建议用图片代替需要准确表达的图表数据。

## 8. 完整单页 Prompt

```text
生成 {{DECK_TOPIC}} 的第 {{PAGE_NUMBER}} 页 16:9 PPT 视觉稿。

页面目标：{{PAGE_GOAL}}
主标题：{{TITLE}}
副标题：{{SUBTITLE}}
核心内容：{{CONTENT}}

保持整套设计系统：{{DESIGN_SYSTEM}}。
本页为 {{DARK_OR_LIGHT}} 场，使用 {{PRIMARY_COLORS}}，仅以
{{ACCENT_COLOR}} 强调关键节点。页面采用 {{LAYOUT}}。

标题、正文、流程和卡片区域边界清晰，便于后续使用 PowerPoint 原生对象重建。
复杂背景集中在 {{BACKGROUND_AREA}}，不要遮挡文字。保持专业、克制、可用于正式汇报。

规避事项：{{AVOID_ITEMS}}
```
