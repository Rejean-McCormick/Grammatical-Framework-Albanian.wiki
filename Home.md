# Albanian (Sqi) Resource Grammar Library

<!-- koa-wiki-source-review-20261223:begin -->
> **Source review — 23 December 2026.** The C10 source inventory now accounts for 572 source cases across 52 required scripts; the historical 51/52 checkpoint has not been superseded by a verified pass.
>
> **Version/scope: ** Source-locked RGL candidate; not linguistically certified. See [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23) for sources, limitations and dated evidence.
<!-- koa-wiki-source-review-20261223:end -->

Welcome to the **Albanian RGL** project wiki. This repository develops Albanian-language morphology, syntax, lexical resources, and public interfaces for [Grammatical Framework](https://www.grammaticalframework.org/) (GF).

The project aims for broad Resource Grammar Library compatibility while maintaining analyses and forms grounded in **Albanian** evidence. It is not simply an English grammar with Albanian strings.

## Current checkpoint

| Measure | Verified local run (2 Nov 2026) |
| --- | --- |
| GF | 3.12 |
| Wordbench | 1.4.0; Diagnostic + Strict |
| Structural compilation | **58 / 58 targets passed** |
| Required scenarios | **51 / 52 passed** |
| Structural lock warnings | **0** |
| Outstanding required scenario | `alb-clitic-vp`, case `C0369` (future progressive) |
| Overall Wordbench status | **FAIL** (one required scenario remains unsatisfied) |
| Linguistic certification | **Not established** |

**Evidence scope:** These are results of local, source-locked run `20261102_014442`, **not an independently established result for the present GitHub `main` branch**. The R09 stabilization effort is paused at this well-defined boundary. The future progressive remains intentionally unsupported rather than filled with an unverified form.

## Start here

- [[Getting-Started]] — required tools and safe first steps.
- [[Project-Status]] — exactly what was validated and what was not.
- [[Development-History]] — what the R09 repair campaign accomplished.
- [[Architecture]] — modules, typed representation, and realization boundaries.
- [[Morphology-and-Paradigms]] and [[Syntax-and-Grammar]] — grammatical implementation.
- [[Lexicons-and-MorphoDict]] — lexical resources and evidence.
- [[Testing-and-CI]] — reproducible Wordbench campaigns.
- [[Known-Limitations]] — future progressive, review gaps, and operational issues.
- [[Contributing]] — evidence and regression requirements.

## Canonical source of truth

The public wiki is an accessible guide; **the repository's `docs/canonical/` governs technical and linguistic decisions**. Start with [00_START_HERE.md](https://github.com/Rejean-McCormick/Grammatical-Framework-Albanian/blob/main/docs/canonical/00_START_HERE.md). If the wiki and canonical documentation disagree, follow the canonical source and the verified source-lock/run evidence.
