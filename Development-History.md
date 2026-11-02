# What We Accomplished — Development History

This page summarizes the **R09 repair and stabilization campaign** through the local GF 3.12 / Wordbench 1.4.0 run of 2 November 2026. It is a technical development record, not an independent linguistic certification.

## From a broken integration to a full GF compile

The repair campaign followed a substantial cross-domain change that introduced type, syntax, PMCFG generation, and module-resolution regressions. The work included:

1. **Restoring grammatical type invariants:** repaired shared `ResSqi`/`ParadigmsSqi` records, including protected `lock_*` fields, gender/number agreement, and typed complement and clitic information.
2. **Removing compiler-hostile constructs:** corrected GF lambda syntax, invalid name resolution, dynamic-string tests in grammar-generation paths, and uses of `Predef.error` that caused PMCFG generation failures for illegal clitic combinations.
3. **Repairing shared clause and clitic realization:** centralized decisions about subjunctive prefixing, clitic clusters, reflexivity, and prepositional complement government rather than duplicating fixes across consumers.
4. **Restoring public RGL integration:** repaired construction, extension, symbolic, and facade-related incompatibilities so complex `ExtendSqi`, `ExtraSqi`, and `AllSqi` targets could compile.
5. **Preserving lexical evidence:** corrected a MorphoDict noun paradigm without silently discarding an explicitly supplied plural; retained provenance and distinguished sourced forms from unreviewed cells.
6. **Improving observed verb forms:** fixed suffix joining and targeted paradigms for forms seen in smoke diagnostics, including `dërgosh`, `kam folur`, `u luta`, and `u bazova`.
7. **Resolving the scenario-loading conflict:** diagnosed competing Albanian `.gfo` artifacts between the repository's source tree and an external `gf-rgl/src/albanian` directory; excluding the competing RGL Albanian path restored API resolution (including `youPol_Pron`).
8. **Preserving full diagnostics:** used source-lock SHA-256, targeted Wordbench runs, all-module checks, and full scenario output rather than hiding errors or rewriting diagnostics to appear successful.

## Verified milestones

| Milestone | Observed result |
| --- | --- |
| Initial late-October repairs | Low compile counts with shared dependency and PMCFG failures |
| R09 cycle 9 | 51/58 modules in a full run |
| R09 cycle 10 | 55/58 modules in a full run |
| R09 cycle 11 targeted validation | Previously failing `AllSqi` and `ExtendSqi` completed with sufficient timeouts |
| R09 cycle 12, corrected scenario search path | 51/52 required scenarios |
| R09 cycle 14 targeted validation | 6/6 focused compiles, 2/2 lexical smoke scenarios |
| **2 Nov 2026 full strict run** | **58/58 compiles; 51/52 scenarios** |

These numbers refer to **specific recorded runs**, not a monotonically updated score on GitHub. Source snapshots and search-path choices matter.

## Decision to stop feature expansion

The remaining required scenario C0369 concerns **future progressive**. Its broader linguistic treatment may involve `jam` + `duke` + participle, but the current common realizer deliberately disallows `do të po ...`. Rather than invent a form to satisfy a broad non-empty-output assertion, development is **paused at the R09 stabilization checkpoint**, with this limitation explicitly documented.

Future work should start from source-locked evidence, not from the assumption that passing GF compilation proves complete Albanian grammar.

Related pages: [[Project-Status]], [[Known-Limitations]], [[Certification-and-Release]].
