# PPT Visual Rebuild Skill｜GitHub 发布说明

## 仓库名称

```text
ppt-visual-rebuild-skill
```

## GitHub About 简介

```text
将 AI 生成的 PPT 页面视觉稿重建为可编辑、视觉还原、字体稳定、可正式交付的 PowerPoint。
```

## English Description

```text
Rebuild AI-generated slide visuals into editable, visually faithful, font-safe, delivery-ready PowerPoint decks.
```

## 推荐 Topics

```text
powerpoint
pptx
presentation
codex-skill
ai-presentation
editable-ppt
slide-design
image-to-ppt
visual-rebuild
workflow
design-automation
gpt-image
```

## 项目定位

`ppt-visual-rebuild-skill` 是一套面向 Codex、LLM Agent 和设计团队的 PowerPoint 重建工作流。

它用于把 GPTimage2、即梦、Midjourney、DALL·E 或其他图像模型生成的逐页 PPT 视觉稿，转换为真正可编辑、可复用、字体稳定、可以正式交付的 PPTX。

这不是普通 PPT 模板，也不是把页面图片批量贴进 PowerPoint。Skill 要求对每一页进行结构拆解：

- 复杂氛围、照片、插画、产品图和界面视觉可以作为清理后的背景或独立图片资产；
- 主标题、副标题、正文、卡片、流程、箭头、表格和简单图表应使用 PowerPoint 原生对象重建；
- 最终文件必须经过结构、编辑性、版式、字体和实际渲染检查；
- 标准交付包括 PPTX、PDF 预览和检查报告。

## 解决的问题

AI 图像模型可以快速探索页面气质，但生成结果通常是锁死的位图：

- 文案无法修改；
- 流程和卡片无法复用；
- 数据无法更新；
- 字体不可控；
- 换机后容易出现字体丢失；
- 页面难以协作和长期维护；
- 整页截图无法满足正式交付要求。

本 Skill 在视觉探索和正式生产之间建立一条可执行链路，让 AI 视觉稿从“可看”变成“可改、可用、可交付”。

## 适用对象

### 设计团队

将 AI 视觉方向快速转为可维护的汇报文件，沉淀统一的页面拆解和验收标准。

### 策略与品牌团队

制作品牌方案、项目复盘、策略汇报、Brand Kit 说明和方法论演示。

### AI Workflow 团队

汇报 Agent、Skill、模型能力、工作流升级、自动化和组织提效。

### 个人创作者

把只有截图或视觉图片的演示稿恢复成可修改的 PowerPoint。

## 核心能力

### 1. 页面视觉拆解

识别并分类：

- 标题区；
- 副标题区；
- 正文区；
- 流程区；
- 图表区；
- 信息卡片；
- 图标和箭头；
- 页脚和页码；
- 背景氛围；
- 复杂图片资产。

### 2. 背景清理与资产保留

对将被原生重建的文字、数字、标签和前景说明进行清理，同时保留：

- 原始画布比例；
- 构图与视角；
- 主体位置；
- 色彩和光照；
- 材质与纹理；
- 背景视觉身份。

### 3. PowerPoint 原生重建

优先重建：

- 标题和正文文本框；
- 卡片和面板；
- 普通箭头和连接器；
- 流程节点；
- 表格；
- 简单柱状图、折线和进度图；
- 页脚、页码和章节标识。

### 4. 字体安全

先检查本机字体，再统一使用系统常见字体。默认建议：

- 中文：Microsoft YaHei / 微软雅黑；
- 英文和数字：Arial；
- 可选：Source Han Sans / Aptos。

保存后再次检查 PPTX 实际使用字体，并通过 PowerPoint 重新打开和渲染。

### 5. 多轮质量检查

完成五轮检查：

1. 页面结构和顺序；
2. 文字与结构可编辑性；
3. 对齐、留白、字号和视觉层级；
4. 字体兼容和中文显示；
5. PowerPoint 打开、PDF 和逐页预览。

## 标准工作流

```text
项目 Brief
   ↓
逐页文案与结构
   ↓
AI 生成页面视觉稿
   ↓
检查图片包、页序和尺寸
   ↓
逐页识别背景 / 资产 / 文本 / 结构
   ↓
清理背景文字与前景说明
   ↓
分离复杂视觉资产
   ↓
PowerPoint 原生重建
   ↓
统一字体、颜色、网格和深浅页节奏
   ↓
导出 PPTX、PDF 和检查报告
```

## 输入

推荐输入：

```text
project/
├─ project_brief.md
├─ slide_readme.md
├─ page_specs.md
├─ source_images/
│  ├─ P01_*.png
│  ├─ P02_*.png
│  └─ ...
└─ brand_assets/
```

至少需要：

- 主题与汇报目标；
- 有明确页码的视觉稿；
- 每页准确文案；
- 页面顺序；
- 字体和颜色偏好；
- 可编辑程度；
- 复杂背景是否保留。

## 输出

```text
项目名_可编辑版.pptx
项目名_预览.pdf
检查报告.md
```

检查报告应说明：

- 每页编辑性；
- 背景图片区域；
- 原生文本与形状；
- 字体使用情况；
- 已修复问题；
- 人工微调建议。

## 安装

### 方式一：克隆到 Codex Skills 目录

macOS / Linux：

```bash
git clone https://github.com/<your-org>/ppt-visual-rebuild-skill.git
mkdir -p ~/.codex/skills
cp -R ppt-visual-rebuild-skill ~/.codex/skills/
```

Windows PowerShell：

```powershell
git clone https://github.com/<your-org>/ppt-visual-rebuild-skill.git
New-Item -ItemType Directory -Path "$HOME\.codex\skills" -Force
Copy-Item -Recurse -Force ".\ppt-visual-rebuild-skill" "$HOME\.codex\skills\"
```

安装后重新启动 Codex，使 Skill 被重新发现。

### 方式二：作为项目级 Skill 使用

保留仓库目录，在请求中明确指定：

```text
Use $ppt-visual-rebuild-skill at /path/to/ppt-visual-rebuild-skill
to rebuild the supplied slide visuals as an editable PowerPoint.
```

## 快速调用

```text
使用 $ppt-visual-rebuild-skill，把指定目录中的 AI PPT 视觉稿重建为
可编辑、视觉还原、字体稳定的 PPTX。

读取项目 Brief、整套 README 和逐页规格。
清理复杂背景中的文案，重建标题、正文、流程、卡片、表格和普通箭头。
使用 Microsoft YaHei 与 Arial。
完成五轮检查，导出 PPTX、PDF 和检查报告。
不允许使用整页图片作为最终页面。
```

完整 Prompt 位于：

- `prompts/ppt_rebuild_codex_prompt.md`
- `prompts/ppt_quality_review_prompt.md`
- `templates/codex_loops_template.md`

## 质量门槛

以下情况不得交付：

- 主要页面仍是全屏截图；
- 标题或核心文案不可编辑；
- 背景中保留重复文字；
- 正文溢出或被图形遮挡；
- 深色页面对比不足；
- 使用未安装或无授权字体；
- PPTX 未在 PowerPoint 中实际打开；
- PDF 或逐页预览导出失败。

## 适用边界

本 Skill 不保证：

- 从像素中恢复复杂图表的原始数据；
- 把照片和复杂插画变成可编辑矢量；
- 在没有授权文件时精确恢复商业字体；
- 自动纠正源视觉稿中的错误数据；
- 在缺少准确文案时实现完全可靠的 OCR。

遇到这些情况，应保留必要图片区域，并在检查报告中说明。

## 仓库内容

```text
SKILL.md                      Codex / LLM 执行说明
docs/                         工作流和质量规则
templates/                    项目 Brief、逐页规格和检查模板
prompts/                      视觉生成、PPT 重建和复核 Prompt
examples/demo_project/        通用演示项目结构（虚构演示）
PROJECT_CHECK_REPORT.md       项目发布前检查报告
```

## 发布建议

### 仓库首页标题

```text
PPT Visual Rebuild Skill
```

### 一句话介绍

```text
把 AI PPT 视觉稿变成真正可编辑、可复用、字体稳定的 PowerPoint。
```

### Release 标题

```text
v1.0.2 - Remove real-case materials and refine public release copy
```

### Release 说明

```text
本版本移除了真实项目案例相关内容，改为提供非真实的通用演示项目结构。
仓库继续保留 AI 页面视觉稿转可编辑 PPTX 的完整工作流、Codex Skill、
输入模板、逐页规格、质量检查清单和生产 Prompt，适合开源发布和团队复用。
```

## 公开发布提醒

公开仓库中不应包含：

- 真实客户名称、项目名称或业务细节；
- 商业品牌资产、Logo、产品图或内部界面；
- 未授权字体文件；
- 最终客户交付文件；
- 带有敏感信息的截图、Prompt 或检查报告。

## License

MIT License。
