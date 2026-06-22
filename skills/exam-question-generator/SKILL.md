---
name: exam-question-generator
description: Generate final-exam mock papers and answer explanations from already organized, source-backed review materials without reprocessing PPT files.
---

# Purpose

Generate a structured final-exam mock paper and answer explanations from completed, source-backed review materials.

# When to use

Use only after extraction, OCR, calculation review notes, and diagram cloze materials already exist and the user asks for mock questions.

# Inputs

- Completed calculation review material.
- Completed diagram cloze material.
- OCR results or source-backed review notes.
- Required exam structure.

# Outputs

- `模拟试卷.md`
- `模拟试卷_答案解析.md`

# Workflow

1. Read the organized review materials and identify high-priority topics.
2. Generate 20 true/false questions, 1 point each.
3. Generate 15 multiple-choice questions, 2 points each, with A/B/C/D options.
4. Generate 3 calculation questions, 10 points each, with complete steps in the answer file.
5. Generate 20 fill-in-the-blank questions, 1 point each.
6. Write `模拟试卷.md` with questions only, except where answer blanks are needed.
7. Write `模拟试卷_答案解析.md` with answers and explanations.
8. Check coverage against the organized materials.

# Quality checks

- True/false questions must have answers.
- Multiple-choice questions must have A/B/C/D options.
- Multiple-choice explanations must explain why the selected option is correct.
- Calculation answers must include formula, substitution, calculation, and conclusion.
- Fill-in answers must be listed separately.
- Questions must cover key points from the organized materials.
- Avoid vague or template-like questions.

# Do not

- Do not process PPT files.
- Do not export screenshots.
- Do not OCR again.
- Do not invent unsupported topics outside the organized materials.
- Do not create Word or PDF files unless a later export stage explicitly asks.

# Example prompt

Use `exam-question-generator` to create one mock final exam and answer explanation from `计算题复习资料.md` and `图类填空背诵资料.md`.

