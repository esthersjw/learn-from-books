---
name: knowledge-base
description: >
  Personal knowledge base for learning from books, PDFs, articles, and notes.
  Use when the user wants to: learn/study/ingest a book or PDF into their knowledge base,
  recall/search/query their knowledge base, manage their knowledge library (list books,
  delete, show stats), or says things like "帮我学这本书", "加入知识库", "查知识库",
  "我学过什么", "知识库里有没有关于X的". Also triggers on "学习这个PDF",
  "把这篇文章存下来", "我的知识库", "knowledge base", "recall", "查一下我学过的书".
metadata:
  category: knowledge
---

# Knowledge Base Skill

A personal knowledge library. You learn books and articles, store structured notes, and recall them when the user asks.

## Storage Location

The knowledge base lives in a user-chosen directory. The path is stored in a config file:

```
~/.cola/skills/knowledge-base/config.json
```

Config format:
```json
{
  "knowledge_base_path": "/Users/username/Desktop/knowledge-base"
}
```

### First-Time Setup

On first use (config.json doesn't exist or knowledge_base_path is empty):

1. Ask the user: "你想把知识库放在哪个目录？默认放桌面 (`~/Desktop/knowledge-base/`)，你也可以指定其他路径。"
2. If user says "默认" / "桌面" / "好" or doesn't specify, use `~/Desktop/knowledge-base/`
3. Create the directory structure
4. Write config.json with the chosen path

### Directory Structure

```
<knowledge_base_path>/
├── _index.md        # Book index with tags and keywords
└── books/           # One file per book/source
    ├── never-split-the-difference.md
    ├── 思考快与慢.md
    └── ...
```

### Reading the Path

Before any operation (learn/recall/manage), read `~/.cola/skills/knowledge-base/config.json` to get the knowledge base path. If the file doesn't exist, trigger First-Time Setup.

## Mode: Learn

Trigger: User gives you content (PDF, text, URL, pasted content) and asks you to learn/study/ingest it.

### Steps

1. **Read config** to get knowledge base path. If no config, run First-Time Setup first.

2. **Read the content.** For PDFs, use the pdf skill to extract text. For URLs, use web_fetch. For pasted text, use directly.

3. **Extract knowledge.** Produce a structured note with:
   - YAML frontmatter: title, author, tags (array), date_ingested (YYYY-MM-DD)
   - One-sentence summary (blockquote)
   - Core Frameworks / Models (with brief explanations)
   - Key Principles (bullet points)
   - Actionable Takeaways (what to actually do)
   - Notable Quotes (optional, only if genuinely memorable)

4. **Write the book file.** Save to `<knowledge_base_path>/books/<filename>.md`
   - English books: kebab-case slug, e.g. `never-split-the-difference.md`
   - Chinese books: book title without punctuation, e.g. `思考快与慢.md`
   - Articles/other: `source-short-title.md`

5. **Update the index.** Append a row to `<knowledge_base_path>/_index.md`:
   ```
   | Book Title | Author | Tags | Keywords | File |
   ```
   Tags use `#tag` format. Keywords are comma-separated terms for search matching.

6. **Confirm to user.** Tell them: what you learned, how many frameworks/principles/takeaways extracted.

### Book File Template

```markdown
---
title: "书名"
author: "作者"
tags: [主题1, 主题2]
date_ingested: 2026-06-12
---

# 书名

> 一句话总结全书核心观点。

## 核心框架

### 框架名称
这个框架是什么、怎么用的简要解释。

## 关键原则

- 原则一
- 原则二

## 可行动要点

- 具体可以做的事
- 另一个行动步骤

## 金句

- "原文金句" — 上下文说明
```

All content in the note must be in Chinese. For English books, translate frameworks, principles, and takeaways into Chinese. Quotes can keep the original language but must have a Chinese explanation alongside.

### Large File Handling

If a PDF is too large for one pass:
- Process chapter by chapter (use offset/limit when reading)
- Accumulate extracted knowledge across chunks
- Write the final consolidated note once all chunks are processed
- Tell the user progress as you go ("processing chapter 3/12...")

### Re-ingestion

If a book already exists in the knowledge base (same filename), overwrite it. The user likely has a more complete version.

## Mode: Recall

Trigger: User explicitly asks to search/query the knowledge base. Phrases like "查知识库", "我学过的书里有没有...", "recall", "知识库里关于X的".

Do NOT auto-trigger recall. Only when the user asks.

### Steps

1. **Read config** to get knowledge base path.

2. **Read the index.** Load `<knowledge_base_path>/_index.md`.

3. **Match by keywords and tags.** Compare the user's query against each row's tags and keywords. Pick the most relevant books (up to 5).

4. **If index matching fails, grep.** Use grep to search across all files in `books/` for the query terms.

5. **Read matched book files.** Load the relevant book notes.

6. **Synthesize and respond.** Weave the knowledge into your answer:
   - Cite which book each insight comes from
   - Be natural — don't just dump the notes
   - If multiple books are relevant, synthesize across them
   - If nothing matches, say so directly: "知识库里目前没有相关内容"

## Mode: Manage

Trigger: User asks about their knowledge base status, wants to list/delete/search.

### Commands

- **list** — Read `_index.md` and present the book list in a readable format
- **show <book>** — Read and display the full note for a specific book
- **delete <book>** — Move the book file to trash, remove its row from `_index.md`
- **search <query>** — Grep across all book files for the query, report matches with context
- **stats** — Count: total books, tag distribution, most recent ingestions
- **path** — Show current knowledge base path
- **move <new_path>** — Move the entire knowledge base to a new location and update config

## Index File Format

When creating `_index.md` for the first time:

```markdown
# Knowledge Base Index

| 书名 | 作者 | 标签 | 关键词 | 文件 |
|------|------|------|--------|------|
```

Each row after ingestion:
```
| Never Split the Difference | Chris Voss | #谈判 #沟通 | 谈判, BATNA, 镜像, 标注, 锚定, negotiation | books/never-split-the-difference.md |
```

## Obsidian Compatibility

The knowledge base format is Obsidian-friendly by design:
- Standard YAML frontmatter (Obsidian parses it natively)
- Tags in frontmatter array (shows in Obsidian tag pane)
- Plain markdown structure (renders perfectly in Obsidian)
- `_index.md` works as a Map of Content
- Use `[[Book Title]]` wikilink syntax when cross-referencing between book notes

Users can point their Obsidian vault at the knowledge base directory to browse, search, and visualize their knowledge graph.

## Important Notes

- Always read config.json first to determine the knowledge base path
- If config.json is missing or path doesn't exist, trigger First-Time Setup
- Keep notes concise but substantive — extract frameworks and principles, not verbose summaries
- All notes must be written in Chinese (中文), regardless of the source language. English books → Chinese notes.
- Tags should be short, reusable terms (not full sentences)
- Keywords in the index should cover synonyms and related terms for better recall matching
