# exam-review-skills

`exam-review-skills` is a Codex skills collection for staged final-exam review workflows built around numbered PowerPoint files, extracted slide images, OCR text, calculation review notes, diagram cloze drills, mock exams, and final quality auditing.

This repository contains only skills, prompts, and documentation. Do not upload original PPT/PPTX files, screenshots, OCR outputs, review materials, Word/PDF exports, API keys, or personal files.

## Skills

- `ppt-page-extractor`: map naturally sorted PPT files to numeric IDs and extract requested slide pages.
- `slide-ocr-cleaner`: OCR slide PNGs, clean text, and flag pages that need manual review.
- `calculation-exam-tutor`: organize calculation-heavy topics such as AHP, EOQ, information quantity, ABC classification, and short-term forecasting.
- `diagram-cloze-builder`: convert diagrams and model slides into structured cloze memorization materials.
- `exam-question-generator`: generate a structured mock exam and answer explanations from already organized review materials.
- `review-material-auditor`: audit final materials for missing sources, OCR errors, weak questions, and unsupported content.

## Suitable Scenarios

Use this repository when a course review workflow needs strict traceability from PPT number and page number to screenshots, OCR text, review notes, exercises, mock questions, and audit findings.

## Installation

Copy the skill folders under `skills/` into your Codex skills directory, preferably under a grouped folder such as:

```text
<Codex skills directory>/学习类/exam-review/
```

Restart Codex after installation so the new skills are discovered.

## Usage

Run the workflow in stages:

1. Use `ppt-page-extractor` to build PPT numbering and screenshot indexes.
2. Use `slide-ocr-cleaner` to OCR screenshots and create a manual review list.
3. Use `calculation-exam-tutor` for calculation-topic notes and exercises.
4. Use `diagram-cloze-builder` for diagram memorization and cloze drills.
5. Use `exam-question-generator` only after source-backed review materials exist.
6. Use `review-material-auditor` before final export or sharing.

## Page Syntax

- `12:24-29` means PPT 12, slides 24 through 29.
- `13:27-35` means PPT 13, slides 27 through 35.
- `8:25` or `8-25` means PPT 8, slide 25.
- `12:9` or `12-9` means PPT 12, slide 9.

If file ordering is ambiguous, stop and ask the user to confirm the PPT numbering map before extracting anything.

## Output Files

Expected staged outputs include:

- `PPT编号映射表.md`
- `截图索引表.md`
- `slides_images/`
- `OCR提取结果.md`
- `人工复核清单.md`
- `模拟试卷.md`
- `模拟试卷_答案解析.md`
- `质量审查报告.md`

## Quality Rules

- Never guess missing pages, page numbers, formulas, table cells, diagram nodes, or source locations.
- Keep every generated review item tied to PPT number, slide page, and screenshot path when applicable.
- Separate original PPT examples from simulated exercises.
- Mark uncertain OCR, formulas, tables, and diagram relations for manual review.
- Do not upload raw PPTs, screenshots, output review folders, personal files, or secrets to GitHub.

