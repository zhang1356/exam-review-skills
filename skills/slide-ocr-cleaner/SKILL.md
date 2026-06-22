---
name: slide-ocr-cleaner
description: OCR slide PNGs, clean extracted text, preserve PPT and page traceability, and create manual review lists for low-confidence exam review pages.
---

# Purpose

Convert slide screenshots into cleaned, traceable OCR text and identify pages that require manual verification.

# When to use

Use after `ppt-page-extractor` has produced `slides_images/` and `截图索引表.md`, and the user wants OCR results for later review-material generation.

# Inputs

- `slides_images/` PNG files.
- `截图索引表.md`.
- Optional PPT numbering table.

# Outputs

- `OCR提取结果.md`
- `人工复核清单.md`

# Workflow

1. Read PNG files from `slides_images/`.
2. OCR every slide image.
3. Extract page title, body text, formulas, tables, and diagram nodes.
4. Clean broken lines, garbled characters, repeated characters, and obvious OCR spacing errors.
5. Estimate OCR completeness as `高`, `中`, or `低`.
6. Mark low-quality pages as `需人工复核`.
7. Generate `OCR提取结果.md` with PPT number, page number, screenshot path, cleaned text, extracted structures, and confidence.
8. Generate `人工复核清单.md` with specific reasons for review.

# Quality checks

- Bind every OCR result to PPT number, slide page, and screenshot path.
- For diagram pages, extract nodes, modules, arrows, hierarchy, and relationships when visible.
- Reconstruct tables as Markdown tables when structure is clear.
- Mark uncertain formulas as `需人工核对`.
- Do not turn failed OCR into complete-looking notes.

# Do not

- Do not fabricate unreadable content.
- Do not generate review notes, mock exams, Word files, or PDFs.
- Do not modify screenshots or original PPT files.
- Do not hide OCR uncertainty.

# Example prompt

Use `slide-ocr-cleaner` on `D:\course\复习资料_整理输出\slides_images` and create OCR outputs with manual review flags.

