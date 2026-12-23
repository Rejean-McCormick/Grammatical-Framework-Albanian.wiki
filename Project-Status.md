# Project Status — R09 Stabilization Checkpoint

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** The 2 November 58/58 structural and 51/52 required behavioral results remain historical. Initial lexical golds are absent by design; successful GF output never promotes a gold. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


**Checkpoint date:** 2 November 2026 (UTC run finish).  
**Record:** GF Wordbench `run_20261102_014442`.  
**Compiler:** GF 3.12; Wordbench 1.4.0; Diagnostic + Strict.

## Measured results

| Result | Value |
| --- | ---: |
| Compiled GF targets | **58 / 58** |
| Compile failures | **0** |
| Compile timeouts | **0** |
| Required scenarios executed | **52 / 52** |
| Required scenarios passed | **51 / 52** |
| Required scenarios failed | **1** |
| Scenario execution errors | **0** |
| Structural `lock_*` warnings | **0** |
| Total compiler warnings | **2,786** |
| Namespace-conflict warnings | **2,711** |
| Other warnings | **75** |

**Overall Wordbench result: `FAIL`** because the required scenario `alb-clitic-vp` contains case **C0369**, which demands a non-empty future-progressive form. The current Albanian grammar deliberately returns `nonExist` for this unsupported combination. This is an explicit exception, not a hidden pass or a claim of 52/52.

## Exact evidence boundary

- **Run ID:** `20261102_014442`
- **Source-lock SHA-256:** `3da642c0f6198105a7564ce7b195d3e52e5d0ce1b9bc83d69761df50b5719ed8`
- **Target census:** 51 language modules + 5 API facades + 2 MorphoDict modules.
- **Profile:** [`project.toml`](https://github.com/Rejean-McCormick/Grammatical-Framework-Albanian/blob/main/project.toml) declares 52 required and 90 optional scenarios.
- **Scope:** results apply to the tested **local working tree**, not necessarily the currently pushed GitHub `main`. The public branch must be source-lock matched or rerun before claiming the same result for that commit.

The Compendium certification fields in the report record **structural compile census PASS**, **linguistic evidence ASSESSED**, **linguistic certification NOT ESTABLISHED**, and an **evidence-derived state floor of S02 BASELINE_ESTABLISHED**. Do not promote the project to S09/S10 or R4 merely because compilation succeeded.

## What is considered accomplished

The project has a reproducible full-compilation checkpoint after a multi-cycle R09 repair campaign; the common API facade and the required-scenario machinery can run when the correct module search path is used. Numerous syntax, clitic, and morphology regressions have been repaired and locally verified.

## What is not being claimed

- The full 52 required scenarios are **not** all green.
- Optional scenarios (90), G2/G3 stress campaigns, and the full 569-case review corpus are **not** certified by this one run.
- Linguistic gold review, dialect coverage, and reviewer-level R4 maturity are **not** established.
- Current GitHub `main` is **not** assumed byte-for-byte identical to the local source-locked run.

See [[Certification-and-Release]], [[Known-Limitations]], and [[Testing-and-CI]].
