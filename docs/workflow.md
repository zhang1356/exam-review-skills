# Workflow

## Stage 1: extraction and OCR

Use `ppt-page-extractor` first to establish stable PPT numbering and slide image indexes. Then use `slide-ocr-cleaner` to extract text and mark low-confidence pages.

## Stage 2: calculation review

Use `calculation-exam-tutor` on the OCR and screenshots from stage 1. Focus on AHP, EOQ, information quantity, ABC classification, and short-term forecasting and evaluation.

## Stage 3: diagram cloze review

Use `diagram-cloze-builder` on diagram screenshots and OCR results. Preserve node names, arrows, hierarchy, module relations, and source references.

## Stage 4: final questions and audit

Use `exam-question-generator` only after source-backed materials exist. Use `review-material-auditor` to check completeness, traceability, OCR risk, and unsupported content.

