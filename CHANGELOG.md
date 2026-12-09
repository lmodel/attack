# Changelog

All notable changes to this project are documented here. The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

The `v0.0.0` tag is a baseline, not a release: it marks where versioning starts so the first real release is `0.1.0` rather than `1.0.0`. The schema stays below 1.0.0 until its shape settles, so a breaking change bumps the minor version. See [CONTRIBUTING.md](CONTRIBUTING.md#releasing-maintainers).

## [Unreleased]

### Fixed

- **The shell lint runs the runner image's shellcheck instead of downloading one.**

### Changed

- **The sidecar copies and the skills pin are at Knowledge Trust Ladder [v0.75.0](https://github.com/noelmcloughlin/knowledge-trust-ladder/compare/v0.71.0...v0.75.0).** The release changed `.github/workflows/knowledge-registrar.yaml`, `.github/workflows/knowledge-librarian.yaml`, `.github/workflows/knowledge-release.yaml`, `.github/PULL_REQUEST_TEMPLATE/knowledge-sync.md`, `.lokf/scripts/knowledge-librarian.sh`, `.lokf/scripts/knowledge-conventions.sh`, `.lokf/scripts/knowledge-conventions.py`, `.lokf/scripts/knowledge-preflight.sh`, `.lokf/scripts/knowledge-apply.py`, `.lokf/scripts/knowledge-report.sh`, `.lokf/scripts/knowledge-sync.sh`, `.lokf/justfile`, `website/assets/css/site.css`, `website/assets/js/site.js`, `website/content/browse/_content.gotmpl`, `website/content/changelog/_content.gotmpl`, `website/content/docs/_content.gotmpl`, `website/content/knowledge/_content.gotmpl`, `website/hugo.toml`, `website/layouts/_markup/render-codeblock-mermaid.html`, `website/layouts/_markup/render-heading.html`, `website/layouts/_partials/icon.html`, `website/layouts/_partials/markdown-file.html`, `website/layouts/_partials/nav-key.html`, `website/layouts/_partials/pager.html`, `website/layouts/_partials/sidebar.html`, `website/layouts/_partials/tools.html`, `website/layouts/_partials/vendor.html`, `website/layouts/baseof.html`, `website/layouts/browse/section.html`, `website/layouts/home.html`, `website/layouts/home.llms.txt`, `website/layouts/home.llmsfull.txt`, `website/layouts/page.html`, `website/layouts/section.html`, `website/pyproject.toml`, `website/scripts/build.sh`, `website/scripts/prepare.sh`, `website/scripts/vendor.sh`, `website/uv.lock`, `.github/workflows/knowledge-website.yaml`, `.lokf/scripts/knowledge-runs.py`, `.lokf/schema/run-record.yaml`, `website/assets/js/browse-worker.js`, `website/assets/js/browse.js`, `website/layouts/_markup/render-table.html`, `website/layouts/_partials/browse-classes.html`, `website/layouts/_partials/browse-named.html`, `website/layouts/_partials/forge.html`, `website/layouts/_partials/quick-start.html`, `website/layouts/_partials/top-sections.html`, `website/layouts/browse/page.html` and `website/scripts/data-db.py` here. The sync also wrote the template over a local edit of `.github/workflows/knowledge-sync.yaml`.

## [0.2.5] - 2026-11-30

### Fixed

- **An upstream-watch report too long for an issue is cut below GitHub's limit, and the whole report goes on the run's summary page.**

### Changed

- **The sidecar copies and the skills pin are at Knowledge Trust Ladder [v0.71.0](https://github.com/noelmcloughlin/knowledge-trust-ladder/compare/v0.66.0...v0.71.0).** The release changed `.github/workflows/knowledge-registrar.yaml`, `.github/workflows/knowledge-librarian.yaml`, `.github/workflows/knowledge-release.yaml`, `.github/workflows/knowledge-sync.yaml`, `.github/PULL_REQUEST_TEMPLATE/knowledge-sync.md`, `.lokf/scripts/knowledge-conventions.sh`, `.lokf/scripts/knowledge-conventions.py`, `.lokf/scripts/knowledge-preflight.sh`, `.lokf/scripts/knowledge-provenance.sh`, `.lokf/scripts/knowledge-feedback.sh`, `.lokf/scripts/knowledge-apply.py`, `.lokf/scripts/knowledge-report.sh`, `.lokf/scripts/knowledge-sync.sh`, `.lokf/m365/ktl-docent-m365.md`, `.lokf/justfile`, `website/assets/css/site.css`, `website/assets/js/graph.js`, `website/assets/js/site.js`, `website/content/_content.gotmpl`, `website/content/knowledge/_content.gotmpl`, `website/.gitignore`, `website/hugo.toml`, `website/layouts/_markup/render-blockquote.html`, `website/layouts/_markup/render-codeblock-mermaid.html`, `website/layouts/_markup/render-heading.html`, `website/layouts/_markup/render-link.html`, `website/layouts/_partials/gendoc.html`, `website/layouts/_partials/heroes.html`, `website/layouts/_partials/icon.html`, `website/layouts/_partials/markdown-file.html`, `website/layouts/_partials/nav-key.html`, `website/layouts/_partials/route.html`, `website/layouts/_partials/schema-file.html`, `website/layouts/_partials/sidebar.html`, `website/layouts/_partials/tools.html`, `website/layouts/_partials/vendor.html`, `website/layouts/baseof.html`, `website/layouts/health.html`, `website/layouts/home.badge.json`, `website/layouts/home.llms.txt`, `website/layouts/page.atom.xml`, `website/layouts/page.html`, `website/layouts/schema/section.html`, `website/pyproject.toml`, `website/scripts/build.sh`, `website/scripts/clean-html.py`, `website/scripts/prepare.sh`, `website/uv.lock`, `.github/workflows/knowledge-website.yaml`, `website/layouts/_partials/own.html`, `website/layouts/_partials/spec.html`, `website/scripts/check-svg.py`, `website/scripts/lokf-export.py`, `website/scripts/site-values.py`, `website/scripts/uv-env.sh` and `website/scripts/vendor.sh` here.

## [0.2.4] - 2026-11-30

### Fixed

- **The pinned ATT&CK v20.0 bundles match MITRE's data again**: MITRE moved the `v20.0` tag to a commit that corrects each collection's `created` timestamp, so `tests/data/attack-stix-data/manifest.json` and the schema's `attack_stix_data_commit` now name that commit.

## [0.2.3] - 2026-11-16

### Fixed

- **Each GitHub release carries its changelog section as its body**: semantic-release asks for the notes again after the changelog commit, and `changelog-release.mjs notes` now answers with the promoted section instead of the empty Unreleased one.

## [0.2.2] - 2026-11-15

### Changed

- **The release tools are in `.release/`**, outside `.github/`, where Dependabot's pull requests for them were refused.

## [0.2.1] - 2026-11-15

### Added

- **`scorecard.yml` publishes this repository's OpenSSF Scorecard.**
- **The README shows the CI, licence, OpenSSF Scorecard and KTL scorecard badges.**
- **`codeql.yml` scans the Python, the JavaScript and the workflows with CodeQL.**

### Changed

- **The knowledge website is built with Hugo from the ktl-website templates**, set by `website/site.toml`, in place of the Astro site.
- **The project requires Python 3.11 or later**, since Python 3.10's support ended in October 2026.

### Security

- **The sidecar copies are at Knowledge Trust Ladder [v0.66.0](https://github.com/noelmcloughlin/knowledge-trust-ladder/blob/v0.66.0/CHANGELOG.md), and `.lokf/pyproject.toml` pins `ktl==0.66.0`**, which the librarian installs its skill from.

## [0.2.0] - 2026-11-07

### Added

- **The schema as RDF Turtle and the merged schema**, in `project/rdf/` and `project/linkml/`, from `just gen-rdf` and `just gen-merged-schema`.

### Changed

- **The bundle's schema files sit in `.lokf/schema/`**: `lokf.yaml` and the `lokf adapt` copy `attack.yaml`, as KTL v0.62.0 lays them out.

## [0.1.1] - 2026-11-02

### Fixed

- **The stix pin names lmodel/stix v0.1.0.** `tests/test_stix_import.py` and NOTICE named a branch commit that stix's squash merge left unreachable; the vendored modules equal the release's, so no file changed.

### Security

- **The sidecar copies and the skills pin are at Knowledge Trust Ladder [v0.60.0](https://github.com/noelmcloughlin/knowledge-trust-ladder/compare/v0.59.0...v0.60.0).** The release changed `.github/workflows/knowledge-registrar.yaml`, `.github/workflows/knowledge-librarian.yaml`, `.github/workflows/knowledge-release.yaml`, `.github/workflows/knowledge-sync.yaml`, `.lokf/scripts/knowledge-preflight.sh`, `.lokf/.gitignore`, `.lokf/justfile`, `website/package-lock.json`, `website/package.json`, `website/scripts/config.mjs`, `website/scripts/sync.mjs` and `.github/workflows/knowledge-website.yaml` here.

## [0.1.0] - 2026-10-31

### Added

- **A LinkML schema of MITRE ATT&CK v20.0, as MITRE publishes it in STIX 2.1.** It models the tactics, techniques, groups, campaigns, software, mitigations, assets, data sources, data components, detection strategies, analytics, matrices, collections, relationships, identity and marking of the Enterprise, Mobile and ICS domains, following the ATT&CK Data Model v4.11.7 at ATT&CK specification 3.3.0. Every object of the three v20.0 bundles validates against it.
- **lmodel/stix's schema modules, vendored under `src/attack/schema/stix/`** and held to their git object hashes. Each ATT&CK class extends the STIX class it builds on.
- **An example of each ATT&CK class and a counter-example for each constraint**, held to the validator by `just test`, and an extract of the v20.0 bundles that the default tests validate. The tests also hold the examples and the extract to the ATT&CK Data Model's rules that the validator cannot state, and list the six places where the v20.0 data departs from it.
- **`just test-attack-data` and the `attack-data` job of `main.yaml`**, which validate every object of the three v20.0 bundles, one at a time, and check that each departure from the ATT&CK Data Model covers as many objects as it says.
- **`.lokf/attack.yaml`, the schema's `lokf adapt` copy, rooted on `StixObject` and `StixBundle` as lmodel/stix's copy is.** It holds stix's modules with the same keys as stix's own copy, so a host imports it in place of both. The knowledge release attaches it as `schema-<tag>-attack.yaml`, and tests hold its names apart from those of the Linked Open Knowledge Format (LOKF) and of nine released lmodel copies.
- **The repository's Knowledge Trust Ladder (KTL) knowledge bundle and its sidecar automation**, from the KTL v0.59.0 templates with the lokf floor at 0.9.0, and a knowledge website that replaces the mkdocs site. The old site's addresses redirect to their successors' pages.
- **A weekly upstream watch** of MITRE's attack-stix-data and attack-data-model repositories. It reports a newer ATT&CK release, a newer ATT&CK Data Model release, a pinned bundle that a release changes or drops, a changed licence, a moved tag and a check that could not finish.
- **`tests/data/attack-stix-data/manifest.json`, which pins the ATT&CK v20.0 bundles** by address, size, SHA-256 and git object hash, and `just fetch-attack-data`, which downloads them into `tmp/` and checks them.
- **`.github/release/package-lock.json`, which pins semantic-release and every package it pulls in.** The release job installs from it with `npm ci`, and Dependabot keeps it current.

### Changed

- **Classes and enums carry the `Attack` prefix** (`AttackTechnique`, `AttackTactic`, `AttackGroup` and the rest), so none shares a name with LOKF or another lmodel schema. ATT&CK's own keys stay as MITRE's data writes them (`x_mitre_*`, `tactic_refs`), so a bundle validates unchanged.
- **Relationship types are a closed enum of the seven ATT&CK uses**, and rules say which types of object each may join.
- **The Python project's name is `attack-linkml`.** PyPI publishing stays off.

### Removed

- **The old copy of the STIX schema and the subsets that marked data rather than schema elements** (`enterprise_only`, `mobile_only`, `ics_only` and the like). Annotations now say which properties belong to which domain.
- **The `schema`, `PATO`, `spdx`, `oscal`, `capex` and `unified_cyber_ontology` prefixes**, which no sure mapping used.
- **The ATT&CK 18.1 bundles, 57 MB, and the test that rewrote their records to fit the schema.** The schema follows the data MITRE publishes.
- **The PyPI publishing workflow, the mkdocs site and its pull-request preview, and the mkdocs and Jupyter packages.** The knowledge website replaces the site.
