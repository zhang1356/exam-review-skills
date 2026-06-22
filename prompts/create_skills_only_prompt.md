# Create Skills Only Prompt

你现在是我的 Codex skills 工程助手。

本次只做一件事：创建“期末 PPT 复习资料整理”专用 skills，并整理一份可上传 GitHub 的 skills 仓库。

严格禁止：

1. 不要处理 PPT。
2. 不要导出截图。
3. 不要 OCR。
4. 不要生成复习资料。
5. 不要生成 Word。
6. 不要生成 PDF。
7. 不要生成模拟题。
8. 不要修改原始 PPT。
9. 不要删除我已有的其他 skills。
10. 不要自动 git commit。
11. 不要自动 git push。

目标：创建 6 个 exam-review skills：

1. `ppt-page-extractor`
2. `slide-ocr-cleaner`
3. `calculation-exam-tutor`
4. `diagram-cloze-builder`
5. `exam-question-generator`
6. `review-material-auditor`

每个 skill 必须包含：

- `SKILL.md`
- `README.md`
- `examples.md`

安装到 Codex 实际 skills 目录，目标格式：

```text
<实际Codex skills目录>\学习类\exam-review\
```

如果同名 skill 已存在，先备份为：

```text
原目录名_backup_YYYYMMDD_HHMMSS
```

同时整理 GitHub 干净仓库：

```text
D:\exam-review-skills\
├─ README.md
├─ LICENSE
├─ .gitignore
├─ prompts\
├─ skills\
└─ docs\
```

`SKILL.md` 要求：

- YAML front matter 合法。
- `name` 使用英文短横线命名。
- `description` 不超过 1024 字符，建议 300 字以内。
- 正文包含 `Purpose`、`When to use`、`Inputs`、`Outputs`、`Workflow`、`Quality checks`、`Do not`、`Example prompt`。
- 不包含 API key、账号、私人路径、隐私信息。
- 不写无法执行的承诺。

各 skill 内容要求：

- `ppt-page-extractor`: 扫描 PPT/PPTX，自然排序建立 PPT 编号，支持 `12:24-29`、`13:27-35`、`8:25`、`8-25`、`12:9`、`12-9`，导出指定页面 PNG，生成 `PPT编号映射表.md`、`截图索引表.md` 和 `slides_images/`。
- `slide-ocr-cleaner`: 对 `slides_images` 中 PNG 做 OCR，清洗文本，提取标题、正文、公式、表格、图中节点，生成 `OCR提取结果.md` 和 `人工复核清单.md`。
- `calculation-exam-tutor`: 基于阶段 1 OCR 和截图整理 AHP、EOQ、信息量、ABC分类、短期预测及评估，包含公式、变量、步骤、PPT 例题、仿真题、答案、常见错误、速记版。
- `diagram-cloze-builder`: 基于图类页面整理流程图、架构图、ER 图、模型图和模块图，输出关键词、层级、关系、背诵顺序、挖空位置、5 道填空题、答案和速记方法。
- `exam-question-generator`: 根据已整理资料生成 `模拟试卷.md` 和 `模拟试卷_答案解析.md`，结构为判断题 20 道、选择题 15 道、计算题 3 道、填空题 20 道。
- `review-material-auditor`: 审查最终复习资料，输出 `质量审查报告.md`，检查映射、截图、OCR、公式、表格、图关系、计算步骤、题目质量和来源不明内容。

验证要求：

1. 6 个 skill 文件夹存在。
2. 每个 skill 包含 `SKILL.md`、`README.md`、`examples.md`。
3. 每个 `SKILL.md` YAML front matter 合法。
4. 每个 `description` 小于 1024 字符。
5. 没有冒号导致 YAML 解析失败。
6. 不存在空文件。
7. GitHub 目录中不存在不应上传的文件。
8. `.gitignore` 包含 PPT、截图、输出资料、`.env` 等排除规则。
9. GitHub 目录结构正确。

生成：

```text
D:\exam-review-skills\验证报告.md
```

最后在 `D:\exam-review-skills\` 执行：

```text
git init
git add .
git status
```

不要执行 `git commit`，不要执行 `git push`。

