# Codex Loops｜PPT Visual Rebuild

复制以下内容并替换变量。

```text
/goal

使用 $ppt-visual-rebuild-skill 完成以下任务，并持续执行到全部交付物验证通过。

项目目录：{{PROJECT_DIR}}
图片包或源图目录：{{SOURCE_IMAGES}}
项目 Brief：{{PROJECT_BRIEF}}
整套页面说明：{{SLIDE_README}}
逐页规格：{{PAGE_SPECS}}
品牌资产：{{BRAND_ASSETS_OR_NONE}}

目标：
把 {{DECK_NAME}} 的 AI 页面视觉稿重建为可编辑、视觉还原、字体稳定、可直接汇报的 PowerPoint。

必须完成：
1. 校验页数、顺序、尺寸和 16:9 比例。
2. 逐页建立背景、视觉资产、原生文本和原生结构清单。
3. 清理复杂背景中的可读文案，严格保留原构图和视觉身份。
4. 重建标题、正文、流程、卡片、表格、简单图表和普通箭头。
5. 使用 {{CJK_FONT}} 和 {{LATIN_FONT}}，检查实际字体。
6. 完成结构、编辑性、版式、字体和最终渲染五轮检查。
7. 发现问题时读取错误、修复根因、重置失败页并重试。
8. 不允许整页图片型 PPT，不允许绕过验证。

输出：
- {{DECK_NAME}}_可编辑版.pptx
- {{DECK_NAME}}_预览.pdf
- 检查报告.md

完成标准：
- 所有页面通过；
- PowerPoint 实际打开；
- PDF 和逐页预览成功；
- 检查报告包含逐页编辑性、背景区域、字体、修复记录和人工微调建议。
```

## 变量示例

| 变量 | 示例 |
|---|---|
| `PROJECT_DIR` | `D:\Projects\deck-rebuild` |
| `SOURCE_IMAGES` | `source_images\P01-P18` |
| `CJK_FONT` | `Microsoft YaHei` |
| `LATIN_FONT` | `Arial` |
