# Note Structure

Use the user's existing note system when it is clear and suitable. Otherwise use:

```text
knowledge/
├── KNOWLEDGE_INDEX.md
├── inbox/
├── sources/
│   ├── videos/
│   ├── articles/
│   ├── documents/
│   └── conversations/
├── topics/
└── archive/
```

## Source-note template

```markdown
# Source title

- Type:
- Creator or publisher:
- Source:
- Published:
- Captured:
- Topics:

## Summary

## Reusable claims

## Actions or experiments

## Questions and verification needs

## Linked topic notes
```

Name source files with a stable date and slug when dates are known, such as `2026-09-21-agent-workflows.md`.

## Topic-note template

```markdown
# Topic

## Current understanding

## When this applies

## Practical use

## Limitations and exceptions

## Claim status

- Status: current | uncertain | superseded | deprecated | historical
- Last reviewed:
- Relevant versions or dates:

## Sources

## Change history

## Related topics
```

Topic notes should remain understandable without reopening every source. Link evidence rather than copying long source material.

## Existing Obsidian vault and topic maps

When an existing vault already has a knowledge index, topic maps, and templates:

- Resolve and verify the requested vault first. Use its current folder conventions. Don't create a parallel vault, second topic index, or duplicate source because a title, language, or spelling differs.
- Search by aliases, URL/DOI and title before writing. Links to source notes or original URLs should be stable. Keep a NotebookLM notebook link separate from original evidence, and record if a cited claim was not checked.
- If a suitable topic map exists, add the canonical topic link there and register it in the main index. A checked "topic note created" item is not proof of mastery or completion of an experiment.
- Put learner-facing recall aids, diagrams, and short English practice answers in the topic note when useful. Prefer a concrete example with explicit assumptions and three short recall questions.
- Verify newly added internal links resolve, preserve existing notes, and report any claims or tests that remain unverified. For example, a GPU scheduling demo using simulated capacity is not evidence of actual CUDA performance.

## Knowledge index

Maintain a compact table with:

- canonical topic name;
- aliases and search terms;
- topic-note link;
- current status;
- last-reviewed date;
- unresolved conflict or verification flag.

## Merge rules

- Same meaning, same scope: merge and add the source.
- Same term, different scope: keep separate sections or separate topic notes with explicit qualifiers.
- Conflicting claims: preserve both temporarily, explain the conflict, and mark the canonical conclusion uncertain until verified.
- Version-specific change: keep the current rule prominent and record the old rule in change history.
- Pure repetition with no new evidence or explanation: add the source only if provenance is useful.
