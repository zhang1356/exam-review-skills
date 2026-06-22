---
name: review-material-auditor
description: Audit final exam review materials for missing slides, OCR risk, absent screenshots, unsupported content, weak questions, and readiness for memorization.
---

# Purpose

Review final exam materials for completeness, traceability, OCR reliability, source support, and practical exam-readiness.

# When to use

Use after extraction, OCR, review material generation, and mock question generation are complete, or whenever the user asks whether the final material is reliable.

# Inputs

- `PPT编号映射表.md`
- `截图索引表.md`
- `OCR提取结果.md`
- `人工复核清单.md`
- Review materials.
- Mock paper and answer explanations.
- Screenshot folder if available.

# Outputs

- `质量审查报告.md`

# Workflow

1. Check whether the PPT numbering map is clear.
2. Check whether all specified pages were extracted.
3. Check whether screenshots exist and are readable.
4. Check OCR completeness and manual review flags.
5. Check whether formulas and tables are missing.
6. Check whether diagram nodes and arrow relations were extracted.
7. Check whether calculation topics include formulas and substitution steps.
8. Check whether cloze questions focus on diagram keywords and structure.
9. Check whether mock questions cover key review topics.
10. Identify suspicious invented or source-unclear content.
11. Write concrete modification suggestions.
12. Write a final usability conclusion.

# Quality checks

- Do not write only `全部通过`.
- Check every listed category.
- If the manual review list is empty, explain why each page does not need review.
- Give specific fixes for every issue.
- Separate missing pages, OCR risks, unsupported content, and weak questions.

# Do not

- Do not regenerate OCR.
- Do not recreate review materials.
- Do not modify original PPT files.
- Do not export Word or PDF files.
- Do not hide uncertainty to make the report look complete.

# Example prompt

Use `review-material-auditor` to audit the final review folder and write `质量审查报告.md` with passed items, problems, missing pages, OCR risks, suspected unsupported content, and fixes.

