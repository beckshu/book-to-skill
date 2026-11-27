# Book to Skill

把书籍和长文档（PDF、EPUB、DOCX、HTML、Markdown、TXT、RTF、MOBI/AZW）蒸馏成结构化、可按需加载的 Agent Skill：提取命名框架、思维模型、原则、方法和反模式，生成主索引、章节文件、术语表、模式库和决策速查表，并打包为 `.skill` 交付。移植自开源项目 [virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill)（MIT），适配 Kimi 沙盒环境与 `.skill` 交付格式。

技能位于 `skills/book-to-skill/`，内含提取脚本（`scripts/extract.py`）、解析引擎（`book_to_skill/`）和生成物安全扫描器（`tools/scan_generated_skill.py`）。
