---
type: Reference
id: https://w3id.org/lmodel/attack/knowledge/references/attack-stix-data
genre: reference
title: MITRE's ATT&CK STIX data
description: mitre-attack/attack-stix-data, where MITRE publishes each ATT&CK release as one STIX 2.1 bundle per domain; the schema renders release v20.1 of 5 November 2026, whose data licence lets anyone copy ATT&CK with MITRE's copyright designation and licence.
resource: https://github.com/mitre-attack/attack-stix-data/releases/tag/v20.1
sources:
  - id: attack-stix-data-v20.1
    resource: https://github.com/mitre-attack/attack-stix-data/releases/tag/v20.1
    title: the release's tag; not refetched this run, since the page itself was unreachable
  - id: notice
    resource: NOTICE
    title: the release name and date
  - id: licence.txt
    resource: tests/data/attack-stix-data/LICENSE.txt
    title: MITRE's licence at the tag
  - id: attack-versions
    resource: https://attack.mitre.org/resources/versions/
    title: ATT&CK's page of versions
generated:
  by: process:ktl-librarian
  at: "2026-12-29T13:50:35Z"
status: draft
---

# MITRE's ATT&CK STIX data

MITRE publishes ATT&CK in STIX 2.1 in mitre-attack/attack-stix-data, one bundle per domain and release. The release the schema renders is tag `v20.1`,[^attack-stix-data-v20.1] named "MITRE ATT&CK, version 20.1 (5 November 2026)" by NOTICE and the schema header.[^notice] ATT&CK's own site lists its versions.[^attack-versions]

The data's licence grants a non-exclusive, royalty-free licence to use ATT&CK for research, development and commercial purposes, and authorises any copy that reproduces MITRE's copyright designation and the licence.[^licence.txt] NOTICE reproduces both for the copies under `tests/data/`.

[^attack-stix-data-v20.1]: <https://github.com/mitre-attack/attack-stix-data/releases/tag/v20.1>
[^notice]: NOTICE, the MITRE ATT&CK section
[^attack-versions]: <https://attack.mitre.org/resources/versions/>
[^licence.txt]: tests/data/attack-stix-data/LICENSE.txt
