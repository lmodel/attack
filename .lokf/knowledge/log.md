# Change Log

## 2026-12-29

* **Changed**: the attack LinkML schema now names ATT&CK v20.1; `src/attack/schema/attack.yaml`'s header moved with the data.
* **Changed**: the pinned bundles moved to ATT&CK v20.1 (tag `v20.1`, commit `f59b03ec`), with new sizes and hashes from `tests/data/attack-stix-data/manifest.json`.
* **Changed**: the extract now holds 99 objects of the v20.1 bundles (31 from ICS, not 29), and the departures it tests for are seven in one object and 31 across a bundle.
* **Changed**: the v20.1 data adds a seventh departure, two deprecated ICS detection strategies without an analytic, and the bundle-wide breaches drop from 44 to 31 now that no ICS log source reference names an Enterprise data component.
* **Changed**: the schema now models ATT&CK v20.1, not v20.0.
* **Changed**: the schema renders ATT&CK v20.1 (5 November 2026, tag `v20.1`), not v20.0; NOTICE and the schema header now record this, so it is cited from them rather than from an unrefetched external page.
* **Changed**: the ADM fixes the pin follows are now said to match the v20.1 data, not v20.0.
* **Changed**: notes that a pre-release on the pinned ADM line may be read and not followed, via `ADM_PRERELEASES_READ`, instead of forcing a pin move.
* **Changed**: the automation summary now says a scheduled agent commits as a bot identity or the invoking maintainer, never both, and adds the covenant's fourth automation rule on real verdicts, both of which the body previously left out.
* **Changed**: Dependabot now watches three uv locks (root, `.lokf`, `website`) and one npm lock (`.release`); the website's package manager moved from npm to uv.
* **Changed**: dropped the unsupported claim that the `v0.0.0` baseline tag push must be signed; `CONTRIBUTING.md` asks for no such thing, and a rule requiring signed commits is deliberately left off main.
* **Changed**: the link check now runs lychee twice and tolerates a raw.githubusercontent.com 503 as a warning instead of a failure.
* **Changed**: the job also reads `actions: read` so it can tolerate one unanswered week before opening an issue, and now closes that issue once the check passes again.
* **Changed**: the workflow runs one weekday of seven, not just Monday, through six jobs instead of two, and the skill's version pin lives in `.lokf/pyproject.toml` (now 0.80.0), not a hard-coded v0.59.0 in this file.
* **Changed**: the schedule is 06:17 UTC, not 06:00, and a third job, `attestation`, now runs behind the `KNOWLEDGE_CURATION_ENVIRONMENT` gate when a confirmation's verdict is unbacked.
* **Changed**: the release also attaches an evidence table, `evidence-<tag>-attack.tsv`, alongside the bundle, the Copilot skill and the domain schema.
* **Changed**: the workflow runs every day, not just Mondays, and tracks the `ktl` pin in `.lokf/pyproject.toml`, not a pin in `knowledge-librarian.yaml`.

## 2026-11-15

* **Changed**: sources and text follow the move of `.github/release` to `.release`.
* **Changed**: The concepts that state the project's Python floor or its test matrix say 3.11, since the project no longer supports Python 3.10.
* **Changed**: The concepts that cite the knowledge website describe the Hugo site that replaced the Astro one, set by `website/site.toml`.

## 2026-11-06

* **Changed**: `lokf.yaml` and `attack.yaml` moved into `.lokf/schema/`, where KTL v0.62.0 keeps a sidecar's schema files, and the concepts that name them follow.

## 2026-10-31

* **Changed**: lmodel/stix modules names stix v0.1.0, the release the six files equal, which `tests/test_stix_import.py` and NOTICE now pin.
* **Prose**: reworded 2 concept bodies in plain English. No fact, link, number or frontmatter changed.
* **Changed**: Test data and tests says `tests/test_upstream.py` also lists the 44 breaches across a bundle, in KNOWN_BUNDLE_DEPARTURES.
* **Changed**: Where the data departs from the ATT&CK Data Model adds the four groups of breaches across a bundle that KNOWN_BUNDLE_DEPARTURES lists.
* **Changed**: lmodel/stix modules names stix commit 267064d, which `tests/test_stix_import.py` and NOTICE now pin.
* **Changed**: Test data and tests counts 72 counter-examples, since `tests/data/invalid/` gained one for a citation name with a colon.
* **Prose**: reworded 13 concept bodies in plain English. No fact, link, number or frontmatter changed.
* **Changed**: the documentation site's description names its address as code, so the index bullets carry no bare address.
* **Changed**: the map leaves out `docs/elements/.gitkeep`, the marker of the folder gen-doc fills.
* **Added**: Build and test (main.yaml), from `.github/workflows/main.yaml`.
* **Added**: Lint and docs (lint-and-docs.yaml), from `.github/workflows/lint-and-docs.yaml`.
* **Added**: Upstream watch (upstream-watch.yaml), from `.github/workflows/upstream-watch.yaml`.
* **Added**: Semantic release (semantic-release.yml), from `.github/workflows/semantic-release.yml`.
* **Added**: Knowledge Librarian (knowledge-librarian.yaml), from `.github/workflows/knowledge-librarian.yaml`.
* **Added**: Knowledge Registrar (knowledge-registrar.yaml), from `.github/workflows/knowledge-registrar.yaml`.
* **Added**: Knowledge Release (knowledge-release.yaml), from `.github/workflows/knowledge-release.yaml`.
* **Added**: Knowledge sync (knowledge-sync.yaml), from `.github/workflows/knowledge-sync.yaml`.
* **Added**: Knowledge website (knowledge-website.yaml), from `.github/workflows/knowledge-website.yaml`.
* **Added**: Knowledge sources map, the bundle's map of where its concepts come from.
* **Added**: Regenerate and test the schema, from `CONTRIBUTING.md` and the `justfile`.
* **Added**: Release the schema, from `CONTRIBUTING.md` and `.releaserc.json`.
* **Added**: Update the upstream pins, from `scripts/check_upstream_release.py`.
* **Added**: Validate ATT&CK data, from `docs/index.md`.
* **Added**: AI covenant, from `AI_COVENANT.md`.
* **Added**: Licence and attribution, from `NOTICE`.
* **Added**: Security policy, from `SECURITY.md`.
* **Added**: Documentation site, from `website/site.config.mjs`.
* **Removal**: Example Service A, the sidecar's placeholder, now that real concepts stand in its place.
* **Removal**: Example Service B, the sidecar's placeholder, now that real concepts stand in its place.
* **Added**: Technique, from the class `AttackTechnique`.
* **Added**: Tactic, from the class `AttackTactic`.
* **Added**: Group, from the class `AttackGroup`.
* **Added**: Campaign, from the class `AttackCampaign`.
* **Added**: Software, from the class `AttackMalware`.
* **Added**: Mitigation, from the class `AttackMitigation`.
* **Added**: Detection strategy, from the class `AttackDetectionStrategy`.
* **Added**: Analytic, from the class `AttackAnalytic`.
* **Added**: Data component, from the class `AttackDataComponent`.
* **Added**: Asset, from the class `AttackAsset`.
* **Added**: ATT&CK domain, from the class `AttackMatrix`.
* **Added**: ATT&CK ID, from the class `AttackTechnique`.
* **Added**: attack LinkML schema, from `src/attack/schema/attack.yaml`.
* **Added**: lmodel/stix modules, from `src/attack/schema/stix/`.
* **Added**: Pinned ATT&CK v20.0 bundles, from `tests/data/attack-stix-data/manifest.json`.
* **Added**: Test data and tests, from `tests/`.
* **Added**: Generated artefacts, from `project/` and `src/attack/datamodel/`.
* **Added**: MITRE's ATT&CK STIX data, the v20.0 release.
* **Added**: ATT&CK Data Model, the v4.11.7 release.
* **Added**: lmodel/stix, the STIX schema the ATT&CK schema imports.
* **Added**: Element names and the shared namespace, from `docs/about.md` and `tests/test_schema_rules.py`.
* **Added**: Scope, influences and mappings, from `README.md`.
* **Added**: Where the data departs from the ATT&CK Data Model, from `tests/test_upstream.py`.
* **Initialization**: Scaffolded the LOKF bundle for attack with placeholder
  services. Real concepts to follow.
