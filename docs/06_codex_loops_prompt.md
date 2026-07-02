# 06｜Codex Loops 通用指令

下面的指令用于持续执行多页 PPT 重建。把方括号内容替换为实际项目路径和要求。

## 完整模板

```text
/goal

目标：把 [项目目录] 中的 [图片包或视觉稿目录] 重建为可编辑、排版精美、字体稳定、可以正式汇报的 PPTX。

请使用 $ppt-visual-rebuild-skill，并持续执行直到完成，不要只生成空壳 PPT。

输入：
- 项目 Brief：[路径]
- 整套页面说明：[路径]
- 逐页规格：[路径]
- 页面图片：[路径]
- 品牌资产：[路径或“无”]

要求：
1. 解压并按 P01-Pxx 排序，确认页数、尺寸和比例。
2. 逐页分析背景、图片资产、文本、卡片、流程、表格、图表和页脚。
3. 对复杂背景调用图像编辑后端，去除将被重建的文案和前景说明，严格保留原构图、位置、色彩、光照和视觉身份。
4. 用 PowerPoint 原生文本框、形状、线条、箭头、表格和简单图表重建关键信息。
5. 不允许只把整页图片贴进 PPT。
6. 中文使用 [Microsoft YaHei]，英文和数字使用 [Arial]；不要依赖外部字体。
7. 保持原稿的色彩、信息密度、网格、深浅页节奏和高端设计感。
8. 页面成本过高时可以保留复杂背景或复杂视觉区，但标题、核心文案、流程和关键说明必须可编辑。
9. 在检查报告中说明每页背景区域、可编辑区域、字体、修复问题和人工微调建议。
10. 完成五轮检查：结构、编辑性、版式、字体、最终渲染。

最终输出：
- [项目名]_可编辑版.pptx
- [项目名]_预览.pdf
- 检查报告.md

执行规则：
- 遇到图像后端限额、编码、渲染或页面验证问题时自行读取错误、修复根因并重试。
- 保留原始输入，不覆盖用户文件。
- 每批页面完成后记录状态；失败页必须重置并重新执行。
- 最终必须用 PowerPoint 或兼容引擎实际打开并导出全部页面预览。
- 只有所有显式要求都有验证证据时才标记完成。
```

## 精简模板

```text
Use $ppt-visual-rebuild-skill to rebuild [source path] as an editable,
font-safe, visually faithful PPTX. Read [brief path] and [page specs path].
Clean text from complex backgrounds, rebuild key content as native PowerPoint
objects, export PDF, run five validation rounds, and deliver a check report.
Continue until all pages pass.
```

## 循环状态建议

```text
pending → dispatched → validated → recorded → accepted
```

失败页：

```text
failed → inspect cause → fix environment or asset → reset → rebuild
```

不要通过修改状态文件绕过页面失败。

## 批次建议

- 1-6 页：第一批；
- 7-12 页：第二批；
- 13-18 页：第三批；
- 每页由独立 worker 负责；
- worker 只写自己的页面目录；
- 父流程负责记录、汇总和最终验证。

## 进度更新建议

只汇报有信息量的状态：

- 已完成页数；
- 正在处理的步骤；
- 已确认的根因；
- 已执行的修复；
- 剩余交付门槛。

不要把正常等待描述为错误，也不要把未验证的中间文件称为最终结果。
