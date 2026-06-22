---
name: calculation-exam-tutor
description: Turn source-backed calculation slide OCR and screenshots into exam review notes with formulas, worked steps, practice exercises, and common mistakes.
---

# Purpose

Create teacher-board-style review material for calculation exam topics using only specified PPT pages, screenshots, and OCR results.

# When to use

Use after extraction and OCR are complete, especially for AHP, EOQ, information quantity, ABC classification, and short-term forecasting and evaluation.

# Inputs

- `OCR提取结果.md`.
- `截图索引表.md`.
- Relevant screenshot paths.
- User-specified calculation topics or PPT page ranges.

# Outputs

- Source-backed calculation review material, commonly `计算题复习资料.md`.

# Workflow

1. Group source pages by topic: AHP, EOQ, 信息量, ABC分类, and 短期预测及评估.
2. For each topic, list source PPT number, page number, and screenshot path.
3. Extract the core concept from the source pages.
4. Write required formulas and variable meanings.
5. Build standard calculation steps.
6. Include PPT examples or key source information, clearly labeled as source content.
7. Create simulated practice exercises, clearly labeled as generated practice.
8. Provide detailed answers with formula, substitution, calculation, and conclusion.
9. Add common mistakes and an exam-cram summary.

# Quality checks

- Write like a teacher's board notes: concrete formulas, substitutions, calculations, and final conclusions.
- Do not write concept-only notes for calculation topics.
- Distinguish PPT original examples from simulated exercises.
- Do not present simulated exercises as PPT original questions.
- Do not invent content outside the specified PPT pages.

# Do not

- Do not process PPT files directly.
- Do not OCR screenshots again unless the user explicitly restarts the OCR stage.
- Do not create mock exams, Word files, or PDFs.
- Do not fill missing formulas from memory without marking the source gap.

# Example prompt

Use `calculation-exam-tutor` to build calculation review notes for AHP, EOQ, 信息量, ABC分类, and 短期预测及评估 from the stage 1 OCR and screenshots.

