# Word / DOCX Skill

一个用于 TRAE SOLO / Codex 的个人 Skill，专门处理 Microsoft Word `.docx` 文档。

它可以帮助 AI 在创建、读取、编辑、修复和验证 Word 文档时，更好地保护文档中的样式、编号、批注、修订记录、字段、页眉页脚、表格和页面布局。

## 为什么做这个 Skill？

`.docx` 并不是普通文本文件。

它本质上是一个 OOXML 压缩包，里面包含多个结构文件，例如：

- `word/document.xml`
- `word/styles.xml`
- `word/numbering.xml`
- 页眉和页脚
- 批注、脚注、尾注
- 图片和关系文件
- 修订记录和字段

如果 AI 只是把 Word 文档当作普通文本来处理，就很容易出现：

- 格式漂移
- 编号错乱
- 批注丢失
- 修订记录被破坏
- 页眉页脚异常
- 表格宽度变化
- 字段或目录刷新后出错

这个 Skill 的目标，就是让 AI 在处理 Word 文档时，先理解 DOCX 的结构，再进行更稳妥的操作。

## 主要功能

- 检查 `.docx` 文件的内部结构
- 安全读取和提取 Word 文档内容
- 创建结构稳定的 Word 文档
- 编辑已有文档并尽量保留原格式
- 保护批注、修订、书签、字段和引用
- 在修改前识别高风险结构
- 使用内置脚本审计 DOCX 文件
- 辅助判断 Word、Google Docs、LibreOffice 之间的兼容风险

## 文件结构

```text
word-docx/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── scripts/
    └── docx_audit.py
```

## 内置审计脚本

Skill 中包含一个轻量级 DOCX 审计脚本：

```bash
python scripts/docx_audit.py path/to/file.docx --pretty
```

它可以输出文档中的结构信息，例如：

- DOCX 包内文件数量
- 是否包含 `document.xml`
- 是否包含 `styles.xml`
- 是否包含 `numbering.xml`
- 页眉、页脚数量
- 图片和嵌入对象数量
- 段落、表格、章节数量
- 超链接、书签数量
- 批注、脚注、尾注数量
- 修订记录
- 字段信息
- 关系文件类型
- 风险标记

## 使用场景示例

你可以在这些场景中使用它：

- “帮我修改这份合同，但不要破坏修订记录。”
- “提取这个 DOCX 里的正文和批注。”
- “检查这个 Word 文件里有没有隐藏修订、批注或字段。”
- “帮我修复这份文档里的编号问题。”
- “生成一份带标题、表格和页眉页脚的 Word 报告。”
- “在发送给客户前，帮我检查这个 Word 文档是否有格式风险。”

## 安装方式

将整个文件夹复制到本地 Skills 目录：

```bash
~/.codex/skills/word-docx
```

如果你使用的是自定义 TRAE / Codex Skill 路径，请放到对应的 skills 目录中。

安装后的结构应为：

```text
~/.codex/skills/word-docx/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── scripts/
    └── docx_audit.py
```

## 校验 Skill

可以使用 Skill Creator 的校验脚本检查结构是否正确：

```bash
python ~/.codex/skills/.system/skill-creator/scripts/quick_validate.py ~/.codex/skills/word-docx
```

如果配置正确，会看到：

```text
Skill is valid!
```

## 设计原则

这个 Skill 遵循以下原则：

- 把 DOCX 当作 OOXML 结构化文档，而不是普通文本
- 优先使用命名样式，而不是堆叠行内格式
- 使用 Word 原生编号定义，而不是手打数字或符号
- 处理审阅文档时，优先进行局部修改
- 尽量保护批注、修订、书签、字段和关系文件
- 交付前同时检查可见内容和隐藏结构
- 对 Word、Google Docs、LibreOffice 的兼容性风险进行提示

## 局限性

这个 Skill 不能完全替代 Microsoft Word 的渲染结果。

对于非常复杂的版式、表格、页眉页脚或跨软件兼容问题，最终仍建议在 Word、Google Docs 或 LibreOffice 中打开文档进行人工确认。

对于 `.docm` 文件，应将其视为包含宏的高风险文档。除非用户明确要求，否则不应删除或重写宏相关部分。

## 许可证

这是一个用于学习、实验和工作流自动化的个人 Skill。

如果你计划公开发布，可以根据需要补充自己的开源许可证。
