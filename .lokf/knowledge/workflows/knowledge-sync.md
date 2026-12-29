---
type: Service
id: https://w3id.org/lmodel/attack/knowledge/workflows/knowledge-sync
genre: reference
title: Knowledge sync (knowledge-sync.yaml)
description: "The Knowledge sync workflow, `.github/workflows/knowledge-sync.yaml`: each day it compares the `ktl` pin in `.lokf/pyproject.toml` with the newest Knowledge Trust Ladder release and, when the pin is behind, opens one pull request that copies the release's templates and moves the pin."
resource: .github/workflows/knowledge-sync.yaml
sources:
  - id: knowledge-sync.yaml
    resource: .github/workflows/knowledge-sync.yaml
    title: the header comment, the on key and the jobs
generated:
  by: process:ktl-librarian
  at: "2026-12-29T13:50:35Z"
status: draft
---

# Knowledge sync (knowledge-sync.yaml)

`.github/workflows/knowledge-sync.yaml` is the workflow named "Knowledge sync", a copy of the ktl-sidecar template. It runs each day at 04:10 UTC and by hand. Its `earlier`, `sync` and `lock` jobs read the `ktl` pin in `.lokf/pyproject.toml` and ask this host's package index for the newest `ktl` release; when the pin is behind, the `sync` job copies that release's templates as its manifest lists them, and the `publish` job opens one pull request with the change. `publish` runs in the `knowledge-sync` Environment with the `KNOWLEDGE_SYNC_TOKEN` secret, and it never pushes to `main`.[^knowledge-sync.yaml]

[^knowledge-sync.yaml]: .github/workflows/knowledge-sync.yaml, the header comment, the on key and the jobs
