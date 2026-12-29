---
type: Policy
id: https://w3id.org/lmodel/attack/knowledge/policies/ai-covenant
genre: reference
title: AI covenant
description: "The rules for AI-assisted work here: the contributor owns what they submit, an element says what ATT&CK says, MITRE's data is never edited to pass a test, AI systems post no comments, and the scheduled librarian works only through pull requests a person reviews."
resource: AI_COVENANT.md
sources:
  - id: ai_covenant.md
    resource: AI_COVENANT.md
    title: the project note and the section on agent automation
generated:
  by: process:ktl-librarian
  at: "2026-12-29T13:50:35Z"
status: draft
---

# AI covenant

`AI_COVENANT.md` says that a contributor owns everything they submit, however a tool helped. Its note for this project adds three rules:[^ai_covenant.md]

- every class, slot and enum renders a part of the ATT&CK Data Model or a property of the pinned data, in the project's own words;
- the objects under `tests/data/attack-stix-data/` are upstream text, never edited to make a test pass;
- the namespace is this project's, with ATT&CK's identifiers only as values.

AI systems must not post comments in issues or discussions. A scheduled agent such as the librarian commits as either a clearly labelled bot identity or the maintainer who invoked it interactively, never both, and proposes every change as a pull request a human maintainer approves, running with no git credentials on disk. A `verified: human:<id>` event must record only what that person actually said about that item in that session, never inferred, batched or supplied by the agent itself.

[^ai_covenant.md]: AI_COVENANT.md, the project note and the section on agent automation
