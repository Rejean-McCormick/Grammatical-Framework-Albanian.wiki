# Certification and Release

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** The source campaign consists of 50 core scenarios/500 cases plus two lexical smoke scenarios: 39 DictSqi and 33 MorphoDictSqi cases. Three additional probes M0031–M0033 are included regardless of review status. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


## A full compile is not a full linguistic certification

The repository's canonical release policy distinguishes:

- **Structural validation:** source/type compilation, contracts, API integrity, structural warnings.
- **Behavioral validation:** GF linearization, parsing, scenarios, output assertions, table checks.
- **Linguistic validation:** correct Albanian forms grounded in identifiable sources and independently reviewed gold data.

The **2 November 2026 source-locked checkpoint** passed structural compilation **58/58**, but passed only **51/52 required scenarios**, with **C0369** still intentionally unsupported. It is **not** a 52/52 release and **not** blanket linguistic certification.

## Maturity versus workflow states

The Albanian maturity levels **R0–R4** and the GF RGL AI Compendium states **S00–S11** are different axes. An R4/English-parity claim requires much more than an RGL facade compiling. The canonical source requires broader coverage, classified campaigns, protected golds, explicit debt disposition, and a reviewer-qualified release packet.

The last Wordbench report states:

| Certification field | Recorded value |
| --- | --- |
| Structural compile census | `PASS` |
| Reviewable scenarios | `51/52` |
| Linguistic scenario evidence | `ASSESSED` |
| Linguistic certification | `NOT ESTABLISHED` |
| Evidence-derived state floor | `S02 BASELINE_ESTABLISHED` |

Do not reinterpret an evidence floor as a final RGL release gate.

## Release checklist (future)

- Ensure source hashes correspond to the release commit.
- Close or explicitly disposition required behavioral failures, including C0369, without false green results.
- Establish appropriate verified golds and linguistic reviews.
- Review optional scenarios, G1/G2/G3 campaign scope, and common RGL parity obligations.
- Record environmental assumptions (GF/RGL version, search path, tools, runtime).
- Publish explicit limitations, reviewer level, and a reproducible evidence packet.

References: [Definition of Done](https://github.com/Rejean-McCormick/Grammatical-Framework-Albanian/blob/main/docs/canonical/03_FINAL_PRODUCT_AND_DEFINITION_OF_DONE.md), [Testing and Release Levels](https://github.com/Rejean-McCormick/Grammatical-Framework-Albanian/blob/main/docs/canonical/17_TESTING_CERTIFICATION_AND_RELEASE_LEVELS.md), and [Evidence Policy](https://github.com/Rejean-McCormick/Grammatical-Framework-Albanian/blob/main/docs/canonical/18_EVIDENCE_VARIETY_AND_GOLD_POLICY.md).
