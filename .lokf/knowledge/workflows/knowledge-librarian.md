---
type: Service
id: https://w3id.org/lmodel/attack/knowledge/workflows/knowledge-librarian
genre: reference
title: Knowledge Librarian (knowledge-librarian.yaml)
description: "The Knowledge Librarian workflow, `.github/workflows/knowledge-librarian.yaml`: on one weekday, chosen by the `KNOWLEDGE_LIBRARIAN_DAY` repository variable or else a hash of the repository, its six jobs run the ktl-librarian skill (pinned in `.lokf/pyproject.toml`) with no write token and open a pull request with the patch; inert until `KNOWLEDGE_LIBRARIAN_ENABLED` is `true`."
resource: .github/workflows/knowledge-librarian.yaml
sources:
  - id: knowledge-librarian.yaml
    resource: .github/workflows/knowledge-librarian.yaml
    title: the header comment, the on key and the jobs
generated:
  by: process:ktl-librarian
  at: "2026-12-29T13:50:35Z"
status: draft
---

# Knowledge Librarian (knowledge-librarian.yaml)

`.github/workflows/knowledge-librarian.yaml` is the workflow named "Knowledge Librarian", a copy of the ktl-sidecar template. It carries seven cron lines, one for each weekday at 05:17 UTC, and runs by hand too; only the one weekday that the `KNOWLEDGE_LIBRARIAN_DAY` repository variable names, or else the weekday a hash of the repository's numeric ID picks, actually proceeds. Its six jobs, for least privilege, are `earlier` (reads what became of the previous run's pull requests, with no agent), `refresh`, `apply`, `publish`, `record` and `keep`. The `refresh` job, in the `knowledge-librarian` Environment, installs the ktl-librarian skill at the version `.lokf/pyproject.toml` pins and runs an agent with no write token; the agent reads its key from the `AGENT_API_KEY` secret. A later job opens a pull request with the patch. It does nothing until the repository variable `KNOWLEDGE_LIBRARIAN_ENABLED` is `true`.[^knowledge-librarian.yaml]

[^knowledge-librarian.yaml]: .github/workflows/knowledge-librarian.yaml, the header comment, the on key and the jobs
