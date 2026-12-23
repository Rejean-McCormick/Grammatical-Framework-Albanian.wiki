# Source review — 23 December 2026

**Grammatical-Framework-Albanian — Source-locked RGL candidate; not linguistically certified**

The C10 source inventory now accounts for 572 source cases across 52 required scripts; the historical 51/52 checkpoint has not been superseded by a verified pass.

## Scope

Documentary reconciliation of the 23 December 2026 SmartDump. Historical results retain their dates; source presence does not imply a test run, admission or activation.

## Source observations

- The source campaign consists of 50 core scenarios/500 cases plus two lexical smoke scenarios: 39 DictSqi and 33 MorphoDictSqi cases. Three additional probes M0031–M0033 are included regardless of review status.
- The new probes require external Wordbench/C10 review, and C0369 remains a separate open linguistic issue. A source census is not an executed scenario count or review decision.
- The 2 November 58/58 structural and 51/52 required behavioral results remain historical. Initial lexical golds are absent by design; successful GF output never promotes a gold.
- C10 lint and source-inventory tests are present; run only against the appropriate copies/ledgers in a separately authorized qualification campaign.

## Owner repository sources

| Repository-relative file | SHA-256 of captured source |
|---|---|
| `validation/README.md` | `5d18a2ce4e28c599b84c5c68bb6e5ac2a419cfdd68edd16dbc749070ddd2d3ff` |
| `tools/certification/c10_certification.py` | `e9ef56628d77adf3c63826b230ddb3774819c679eda5d7c865979fc01c235e45` |
| `tools/certification/c10lib.py` | `885c569890a95d98999f0d333edb1b6181dee61924c40071842f57797a9d61a7` |

## Wiki navigation

- [Home](Home)
- [Certification and Release](Certification-and-Release)
- [Testing and CI](Testing-and-CI)
- [Project Status](Project-Status)

## Limits of this update

This page reflects supplied snapshots, not live GitHub. The 32 wiki pages excluded from the SmartDump by its security policy are not reconstructed. No product test, build, database access, publication, contract change or index mutation was performed for this page.
