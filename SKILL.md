---
name: ppt-visual-rebuild-skill
description: Rebuild AI-generated PPT page visuals, slide screenshots, image decks, or scanned presentation pages into editable, visually faithful, font-safe PowerPoint files. Use when Codex needs to convert page images into delivery-ready PPTX with editable titles, body copy, cards, flows, charts, tables, arrows, and speaker notes, while retaining complex atmosphere imagery as cleaned backgrounds and producing PDF preview plus a quality report.
---

# PPT Visual Rebuild

## Goal

Convert AI-generated slide visuals into a PowerPoint deck that is editable, reusable, visually faithful, font-safe, and ready for formal presentation.

Do not treat a full-slide image as the final slide. Rebuild readable information as native PowerPoint objects. Keep only genuinely complex visual atmosphere as raster background or separated image assets.

## Required Inputs

Read these inputs before building:

1. Project brief: topic, audience, purpose, delivery deadline, output requirements.
2. Ordered slide images or an image ZIP.
3. Deck README or slide structure.
4. Per-page copy or page specifications.
5. Brand assets, colors, fonts, and reference images when supplied.
6. Editability requirement: full, key-content, or presentation-only.

If the user supplies only images, extract the structure from the visuals and record uncertain copy before reconstruction. Do not silently invent critical data.

## Required Outputs

Produce:

- `<project>_editable.pptx`
- `<project>_preview.pdf`
- `check_report.md`

Also keep page previews or contact sheets in the working directory for quality review. Do not package temporary credentials, private paths, or discarded generations.

## Read Supporting Files

Read only the files needed for the current stage:

- Workflow and handoffs: [docs/01_workflow_overview.md](docs/01_workflow_overview.md)
- Input validation: [docs/02_input_requirements.md](docs/02_input_requirements.md)
- Visual decomposition: [docs/03_visual_rebuild_rules.md](docs/03_visual_rebuild_rules.md)
- Editable object rules: [docs/04_editable_ppt_rules.md](docs/04_editable_ppt_rules.md)
- Final validation: [docs/05_quality_checklist.md](docs/05_quality_checklist.md)
- Reusable Codex loop: [docs/06_codex_loops_prompt.md](docs/06_codex_loops_prompt.md)
- Demo project pattern: [docs/07_demo_project.md](docs/07_demo_project.md)

Use templates from `templates/` when the user has not supplied equivalent project files.

## Execution Workflow

### Step 1: Read the project brief

Identify topic, audience, meeting context, narrative goal, required outputs, editability level, brand constraints, and delivery location.

### Step 2: Read the image package and page description

Extract the package without modifying the source archive. Sort pages by explicit page number, not filesystem order. Confirm count, dimensions, aspect ratio, missing pages, duplicates, and corrupted files.

### Step 3: Establish a 16:9 PPTX

Use a 13.333 x 7.5 inch canvas unless the source requires another ratio. Preserve page order and create one slide per source page.

### Step 4: Place each visual as a reference

Keep the source page available for comparison. Do not make the source image the final visible slide unless it is a user-approved non-editable appendix.

### Step 5: Analyze each page

Inventory:

- title and subtitle
- body copy and annotations
- cards, panels, tables, charts, and metrics
- flow nodes, connectors, arrows, and grouping
- logos, icons, screenshots, product images, and decorative assets
- background atmosphere, texture, photo, illustration, grid, and lighting
- footer, page number, and repeated deck chrome

Classify every visible object as native text, native structure, separated image asset, cleaned background, or intentionally non-editable complex visual.

### Step 6: Rebuild editable content

Recreate readable text as native text boxes. Recreate cards, dividers, tables, simple charts, ordinary icons, flow nodes, and arrows as native PowerPoint objects where practical.

Use an image-editing backend to remove readable foreground copy from complex backgrounds before embedding them. Preserve composition, perspective, object positions, colors, lighting, materials, and background identity. Do not accept pseudo-text, smears, or a merely similar replacement scene.

### Step 7: Retain complex atmosphere imagery

Keep mountains, moons, environments, product photography, complex canvas screenshots, and detailed illustrations as cleaned backgrounds or separately positioned image assets when rebuilding them natively would reduce fidelity.

Never keep duplicated text in both the background and editable foreground.

### Step 8: Normalize typography and design

Use installed, common fonts. Prefer:

- Chinese: `Microsoft YaHei` or `Source Han Sans`
- Latin and numerals: `Arial` or `Aptos`

Set East Asian and Latin font mappings explicitly. Preserve source hierarchy, weight, line spacing, and alignment. Use one dominant Chinese family and one Latin family for the final deck.

Maintain the source palette, grid, density, corner geometry, and dark/light page rhythm. Do not convert a designed deck into a generic business template.

### Step 9: Export a PDF preview

Open the final PPTX in PowerPoint or a compatible rendering engine. Export a PDF and page previews. Confirm that all pages render, fonts resolve, images load, and no slide is blank.

### Step 10: Run multi-round checks

Complete all rounds:

1. Structure: page count, order, canvas, required files.
2. Editability: text boxes, shapes, flows, cards, tables, charts.
3. Layout: alignment, spacing, hierarchy, overflow, occlusion.
4. Font safety: installed fonts, CJK mapping, no missing-font warning.
5. Delivery rendering: PPTX opens, PDF exports, previews match the intended style.

Write the result using `templates/check_report_template.md`.

## Page Analysis Method

Analyze background before foreground:

1. Decide whether the background is native, reusable, or requires AI cleanup.
2. Separate non-text visual assets from the source when they carry visual identity.
3. Rebuild text and structural primitives.
4. Compare the rebuilt preview with the source at page level.

For every page, record:

- source filename
- page purpose
- text inventory
- visual inventory
- background strategy
- editable object inventory
- retained raster regions
- font and color choices
- validation result and remaining warnings

## Editable Reconstruction Standard

A slide passes only when:

- the main title and subtitle are editable;
- key body copy and labels are editable;
- flow text, nodes, and ordinary connectors are editable;
- card headings and core content are editable;
- tables and simple charts are native where source data is recoverable;
- complex background imagery contains no duplicate readable foreground copy;
- editable objects remain within the slide and do not cover each other.

Use grouped objects when users are expected to move a component as one unit.

## Visual Fidelity Standard

Preserve:

- composition and focal balance
- dark/light page rhythm
- color palette and accent usage
- title scale and information density
- card dimensions and corner character
- line weight, spacing, and alignment
- recognizable atmosphere and image identity

Allow minor differences in antialiasing, shadows, and non-critical decoration. Do not accept changed scenes, generic substitutes, or missing hierarchy.

## Font Safety Rules

1. Inspect installed fonts before building.
2. Avoid private, downloaded, or machine-specific families unless the user approves embedding.
3. Map CJK text to a verified Chinese font and Latin text to a verified Latin font.
4. After saving, inspect slide XML or PowerPoint font usage.
5. Replace unresolved fonts globally while preserving size, bold, italic, and color.
6. Reopen and render the normalized deck.

## Self-Check Mechanism

Use deterministic checks where possible:

- PPTX package opens as a valid ZIP.
- Slide count equals source page count.
- Every slide contains editable text or native shapes unless explicitly documented.
- All referenced media exists.
- All page previews exist and are nonblank.
- Font list contains only approved installed families.
- PDF page count equals PPTX slide count.

Use visual review for hierarchy, fidelity, and presentation readiness. A passing structure check never waives a visible defect.

## Forbidden Practices

Do not:

- paste each source page as a full-slide image and call it editable;
- hide tiny, transparent, or off-canvas text to satisfy editability checks;
- leave source text visible behind editable text;
- approximate identity-carrying visual assets with unrelated icons;
- stretch or crop the page to change its aspect ratio;
- use unverified fonts;
- ignore overflow, clipping, blank pages, broken media, or failed exports;
- declare completion without opening and rendering the final PPTX.

## Scope Boundaries

This Skill is suitable for design reports, brand proposals, project reviews, AI workflow reports, strategy decks, image-based PPTX files, and scanned slide pages.

It does not guarantee:

- recovery of source data behind complex charts when only pixels exist;
- editability of photographs or detailed illustrations;
- exact restoration of proprietary fonts without licensed font files;
- automatic correction of inaccurate source copy or data.

Document these limits in the check report.

## Complete Execution Prompt

```text
Use $ppt-visual-rebuild-skill to convert the supplied ordered slide visuals into a delivery-ready editable PowerPoint.

Read the project brief, deck README, page specifications, and source images first. Confirm page count and 16:9 dimensions. For every page, decompose the visual into background, separated visual assets, native text, and native structural objects.

Use an image-editing backend to create a source-faithful background without readable foreground copy. Preserve composition, perspective, object positions, palette, lighting, materials, and visual identity. Rebuild titles, subtitles, body copy, cards, flow nodes, arrows, tables, simple charts, labels, and page furniture as editable PowerPoint objects. Do not deliver a deck made from full-slide screenshots.

Use common installed fonts, preferably Microsoft YaHei for Chinese and Arial for Latin text. Preserve visual hierarchy and the source deck's dark/light rhythm. Add notes or a check report that identifies retained raster regions and editable regions.

Run five validation rounds: structure, editability, layout, font safety, and final rendering. Open the final PPTX, export a PDF preview, and produce a check report. Fix blocking defects before delivery.
```
