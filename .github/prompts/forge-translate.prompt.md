---
name: forge-translate
description: Describe when to use this prompt
agent: agent
model: [GPT-4o (copilot)]
---
Translate the content of the specified file(s) into the user's preferred language defined by `preferred_language` in [copilot-instructions.md](../copilot-instructions.md).

**Preserve (do not modify):**
- All markdown syntax, HTML tags, and formatting elements
- Code blocks, inline code, and code comments
- Variables and placeholders (e.g., `{USERNAME}`)

**Translate:**
- All visible user-facing text, including alt text, badge labels, and image captions

**Quality requirements:**
- Match the tone and style of the original
- Ensure grammatical correctness in the target language
- Do not add commentary, explanations, or content not in the original

**Output:**
- Save as a new file with `_translated` appended before the file extension (e.g., `file_translated.md`)