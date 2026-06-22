---
name: diagram-cloze-builder
description: Convert source-backed diagram slides into cloze memorization materials with keywords, hierarchy, relationships, questions, answers, and mnemonics.
---

# Purpose

Turn diagrams, architecture charts, ER diagrams, model charts, and module diagrams into fill-in-the-blank memorization material for exam review.

# When to use

Use after OCR and screenshots exist for diagram-heavy pages such as business process charts, cost structure diagrams, accounting process diagrams, sales ER diagrams, enterprise information architecture, HYPE CYCLE, supply chain models, or financial system modules.

# Inputs

- Diagram screenshots.
- `OCR提取结果.md`.
- `截图索引表.md`.
- User-specified diagram names or page ranges.

# Outputs

- Source-backed diagram cloze material, commonly `图类填空背诵资料.md`.

# Workflow

1. Identify each target diagram and bind it to source PPT number, page number, and screenshot path.
2. Extract all visible keywords.
3. Describe structural hierarchy.
4. Describe arrows, module relations, entity relations, or flow order.
5. Recommend a memorization order.
6. Select meaningful cloze positions based on keywords and relationships.
7. Write 5 fill-in-the-blank questions per diagram.
8. Put answers in a separate answer section.
9. Add a mnemonic or structured memory method only when it matches the source structure.

# Quality checks

- Cloze questions must test diagram keywords and structure relations.
- Avoid empty template questions such as `某图中的关键词是____`.
- Keep questions and answers separate.
- Do not invent nodes, arrows, or modules outside the original diagram.
- Flag unclear nodes or arrows for manual review.

# Do not

- Do not OCR again unless the user asks to rerun OCR.
- Do not create calculation notes, mock exams, Word files, or PDFs.
- Do not replace missing diagram evidence with generic textbook knowledge.

# Example prompt

Use `diagram-cloze-builder` to create cloze review material for the enterprise process chart, sales ER diagram, HYPE CYCLE model, supply chain model, and financial system 7 modules.

