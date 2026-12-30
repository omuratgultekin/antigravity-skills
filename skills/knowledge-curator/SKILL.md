---
name: knowledge-curator
author: Özgür Murat Gültekin
type: user-custom
category: academic
description: Capture videos, articles, NotebookLM research, and other learning sources; merge reusable knowledge into canonical topic notes; and track duplicates, conflicts, uncertainty, and outdated information.
---

# Knowledge Curator

Use this skill when the user wants to preserve something they learned, organize notes from multiple sources, consolidate overlapping information, or keep changing technical knowledge current.

## Two-layer knowledge system

Keep source records separate from reusable knowledge:

- Source notes preserve what a specific video, article, document, course, or conversation said.
- Topic notes are the canonical, current understanding assembled from multiple sources.

Do not repeatedly copy the same idea into multiple topic files. Select one canonical topic note and link related topics to it. Preserve source notes even when their claims become outdated so the history remains traceable.

Use `knowledge/` as the default root unless the user or project already has a knowledge structure. Read [references/note-structure.md](references/note-structure.md) before creating or substantially reorganizing notes.

## Cross-tool workflow

Treat the tools as complementary, not as competing stores of the same information.

- **Zotero** (when available): keep bibliographic identity, DOI, publication metadata, and citation records there. Link the Zotero item or DOI in a source note; do not create a second bibliography database.
- **NotebookLM / Gemini Notebook**: use bounded, source-grounded notebooks for exploring a topic, comparing documents, and generating learning aids. Retain the notebook link as a workspace reference, not as primary evidence. Trace each durable technical or academic claim to its original source and distinguish AI-generated synthesis from verified evidence.
- **Obsidian**: keep the source ledger, canonical topic notes, and cross-topic navigation. Check for an existing vault and topic map before creating anything. Use the configured Obsidian CLI if available; otherwise inspect and edit the Markdown files directly.
- **Codex / Antigravity**: keep implementation decisions, tests, and project-specific files in the relevant repository. A learning note may link to a project or verified result, but must not imply a build, test, deployment, or code change occurred. Prefer one implementation owner; use the other agent for review or a separate worktree.

Only transfer the specific material necessary for the user's requested workflow. Do not upload private vault contents, credentials, customer records, or unpublished research to a cloud service, add a new integration, or make a notebook public without explicit authorization. If tools or sources are inaccessible, state the limitation and record a useful local reference rather than inventing access.

For Obsidian organization and linking details, use [references/note-structure.md](references/note-structure.md).

## Capture a source

Record the title, source type, creator or publisher when known, URL or local reference, publication date, capture date, relevant topics, concise summary, reusable claims, suggested actions, and questions requiring verification.

Paraphrase copyrighted sources. Do not reproduce long transcripts, articles, or substantial verbatim passages. Do not include credentials, personal data, or confidential content unless the user explicitly wants it stored in an appropriate private location.

## Merge into topic knowledge

Search existing source and topic notes before writing. For each reusable claim:

1. Reuse the existing canonical topic when one matches.
2. Merge semantic duplicates instead of adding another copy.
3. Add the new source and date as evidence.
4. Update the explanation only when the new evidence improves or changes it.
5. Keep actionable guidance separate from background explanation.

Distinguish fact, opinion, personal experience, inference, and recommendation. Record confidence and applicability when these affect how the information should be used.

## Conflicting and outdated knowledge

Do not assume the newest source is automatically correct. Compare authority, publication date, product or library version, direct evidence, and current official documentation when verification is needed. Mark claims as `current`, `uncertain`, `superseded`, `deprecated`, or `historical`.

When knowledge changes, preserve a short decision history containing the previous claim, replacement claim, date, reason, and supporting sources. Move obsolete standalone notes to `knowledge/archive/` only when their useful content has been incorporated elsewhere and links will not be broken.

## Maintenance and completion

Update `knowledge/KNOWLEDGE_INDEX.md` with canonical topics, aliases, status, and last-reviewed dates. Avoid changing unrelated notes. If the collection is large, inventory it first and curate in batches while clearly marking incomplete coverage.

Report which source note was created, which topic notes changed, what was merged, which conflicts or stale claims were found, and what still needs verification. If the user asks only for advice or a summary, do not modify files.
