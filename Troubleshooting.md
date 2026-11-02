# Troubleshooting

## `constant not found: youPol_Pron` or related Constructor failures

**Likely class:** conflicting RGL/API search-path artifacts. Check the ordered GF `-i` directories and any competing Albanian `.gfo` under `gf-rgl/src/albanian`. The verified local scenario campaign excluded the competing external Albanian path and recovered normal API resolution. Do not rename every directory or edit `ConstructorsSqi` until you have identified the actual loaded modules.

## `GeneratePMCFG` internal error involving VP or clitics

Inspect typed `VP`/`CliticCluster` fields and common realization functions in `ResSqi` and `ClauseSqiRes`. In earlier R09 cycles, `Predef.error` and string-dependent grammar decisions caused internal failures across otherwise unrelated modules. Do not scatter workaround strings through `SentenceSqi`, `QuestionSqi`, and `RelativeSqi`.

## Many compile failures end at nearly the same time

Check the configured **timeout**. Several heavy modules took many minutes to generate PMCFG; the successful full run used **3600 seconds** per compilation. A timeout is **not** proof that a GF module has a type error.

## Scenario says `empty grammar, no abstract`

Inspect the first earlier GF import/renaming error in its raw stdout/stderr. This message can be a downstream symptom of missing API constants rather than a separate bug in every scenario.

## Global status `ERROR` despite passing scenarios

Check whether a targeted run was configured with `no_compile=True`. Wordbench may report a non-OK overall status for that validation mode even when individual scenarios are OK. Read the scenario counts rather than inferring them from the headline alone.

## Default `l` output is empty for a lexical entry

Inspect the category's complete inflection table with `l -all` where supported and compare cells; do not infer that the lexeme is entirely absent from one empty default selection.

## Upload is too large

Preserve the original run in full, especially `raw/` and `details/source_lock.json`. For a transfer copy only, duplicated `.gfo` artifacts may be excluded. Preserve compiler and scenario logs so that error causality remains inspectable.

## R09 checkpoint still FAIL even though all 58 modules compile

That is correct: required scenario `alb-clitic-vp` / **C0369 future progressive** is outstanding. See [[Known-Limitations]].
