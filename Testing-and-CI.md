# Testing and CI

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** The new probes require external Wordbench/C10 review, and C0369 remains a separate open linguistic issue. A source census is not an executed scenario count or review decision. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


## Validation layers

The project separates **A. structural**, **B. behavioral**, and **C. linguistic** evidence. These layers are not interchangeable.

| Layer | Tests | Status in last source-locked local run |
| --- | --- | --- |
| Structural | GF compilation, contracts, API, `lock_*`, target census | **58/58 passed** |
| Behavioral | Wordbench scenario execution and output assertions | **51/52 required passed** |
| Linguistic | Expert-reviewed golds, full tables, source attestations, broader campaign coverage | **Not established as complete** |

The last global report is **Wordbench `run_20261102_014442`**, GF 3.12, Wordbench 1.4.0, Strict Diagnostic. **Overall status is `FAIL`**, with only required case `C0369` outstanding. The report's source-lock SHA-256 is `3da642c0f6198105a7564ce7b195d3e52e5d0ce1b9bc83d69761df50b5719ed8`.

## Required and optional scenarios

[`project.toml`](https://github.com/Rejean-McCormick/Grammatical-Framework-Albanian/blob/main/project.toml) defines **52 required** and **90 optional** scenario IDs. The 51/52 result refers only to the required set. Optional and higher-scale G2/G3 suites must not be implied to have passed.

## Reproducing a reliable run

1. Freeze or record the exact `.gf` source set and its hashes.
2. Verify `gf --version` (3.12) and the active RGL version/path.
3. Avoid concurrent Albanian `.gfo` artifacts from `gf-rgl/src/albanian`; an incompatible second path previously broke scenario loading with `youPol_Pron` and related missing constants.
4. Compile targeted modules first; use full **Diagnostic + Strict** for a checkpoint.
5. Set a realistic timeout for large modules. A 300- or 600-second timeout is insufficient for several expensive PMCFG generations observed in this project; a **3600-second ceiling** was used in the successful global campaign.
6. Execute the required scenarios with their intended profile and retain **all raw logs and run metadata**.
7. Compare results with prior source-locked runs; separately investigate compiler failures, scenario assertions, and intentional `nonExist` outputs.

## Evidence files

Wordbench run directories include `summary.md`, `raw/compile/`, `raw/scenarios/`, `details/source_lock.json`, and other metadata. Keep the complete original archive locally. For sharing a smaller diagnostic archive, one may exclude duplicated compiled `.gfo` **copies from the transfer copy only**; do not delete the source run or its `raw/` logs.

## CI versus local evidence

Repository CI/static checks, if configured, do not replace the external Windows GF 3.12/Wordbench run. The GitHub `main` branch must be checked against the source-lock before public claims about a specific commit.

See [[Certification-and-Release]] and [canonical testing levels](https://github.com/Rejean-McCormick/Grammatical-Framework-Albanian/blob/main/docs/canonical/17_TESTING_CERTIFICATION_AND_RELEASE_LEVELS.md).
