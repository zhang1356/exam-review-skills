---
name: ppt-page-extractor
description: Extract specified pages from naturally sorted PPT or PPTX files, export slide PNGs, and create PPT numbering and screenshot index tables for exam review workflows.
---

# Purpose

Extract exact slide pages from a group of numbered PowerPoint files according to user-provided page selectors, then create traceable mapping and image index files.

# When to use

Use when the user provides a folder of `.ppt` or `.pptx` files and selectors such as `12:24-29`, `8:25`, or `12-9`, and wants exact slide screenshots for later OCR or review work.

# Inputs

- Folder containing `.ppt` or `.pptx` files.
- Page selectors using PPT number and slide page.
- Output directory for mapping files and PNG images.

# Outputs

- `PPT编号映射表.md`
- `截图索引表.md`
- `slides_images/`

# Workflow

1. Scan all `.ppt` and `.pptx` files in the input folder.
2. Naturally sort filenames and build the PPT number mapping.
3. If sorting is ambiguous because of duplicate-looking names, encoding problems, mixed naming schemes, or missing sequence cues, stop and ask the user to confirm the order.
4. Check the total slide count for every mapped PPT.
5. Parse selectors:
   - `12:24-29` means PPT 12, slides 24 through 29.
   - `13:27-35` means PPT 13, slides 27 through 35.
   - `8:25` and `8-25` mean PPT 8, slide 25.
   - `12:9` and `12-9` mean PPT 12, slide 9.
6. Reject selectors that point to missing PPT numbers or nonexistent slide pages.
7. Export each requested slide as a high-resolution PNG.
8. Generate `PPT编号映射表.md` with PPT number, filename, full path, and slide count.
9. Generate `截图索引表.md` with PPT number, slide page, selector, image path, and extraction status.
10. Check every indexed PNG exists and can be opened.

# Quality checks

- Page numbers must not shift by one.
- Do not skip requested pages.
- Do not infer or guess missing pages.
- Report garbled filenames and ambiguous sort order.
- Report selectors that target nonexistent pages.
- Verify each screenshot exists and is readable.

# Do not

- Do not modify original PPT files.
- Do not rename source PPT files.
- Do not continue when PPT numbering is uncertain.
- Do not create review notes, OCR text, Word files, PDFs, or mock questions.

# Example prompt

Use `ppt-page-extractor` on `D:\course\PPT` and extract `12:24-29, 13:27-35, 8:25, 12-9` into `D:\course\复习资料_整理输出`.

