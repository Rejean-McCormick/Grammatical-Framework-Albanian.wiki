# Known Limitations and Deferred Work

The November 2026 R09 checkpoint deliberately stops short of claiming complete Albanian RGL linguistic coverage. Its limits are explicit.

## 1. Future progressive — required scenario C0369

**Status: deferred, not implemented.** The current grammar rejects the progressive + future form `do të po ...` with `nonExist`, as required by [`NEGATIVE_CONSTRAINTS.md`](https://github.com/Rejean-McCormick/Grammatical-Framework-Albanian/blob/main/validation/verbal_advanced/NEGATIVE_CONSTRAINTS.md). Required scenario `alb-clitic-vp` / **C0369** expects a non-empty generation and therefore fails.

A periphrastic construction of the type **future `jam` + `duke` + participle** is linguistically plausible and supported in descriptive sources, but is **not a tested, approved branch of this codebase**. It should not be implemented mechanically merely to turn the scenario green. Future work needs dedicated evidence, clitic/negation/voice restrictions, golds, and a consistent test contract.

## 2. Other unsupported combinations

The canonical negative constraints list progressive combinations with conditional, anterior/perfect, certain subjunctive and imperative realizations, and analytic passive/weak reflexive uses that remain `nonExist` pending Albanian evidence. These do **not** automatically represent bugs.

## 3. Linguistic review is incomplete

A passing morphology smoke test or a complete table is not equivalent to independent validation of every generated form. Some irregular, rare, dialectal, and non-active forms remain review candidates. The 569-case baseline and large G2/G3 campaigns have their own certification requirements.

## 4. Non-blocking compiler warnings

The last global report recorded **2,786 warnings**, including **2,711 namespace-conflict warnings**, but **zero structural `lock_*` warnings**. Warning count is retained as maintenance evidence; the project does not claim zero compiler warnings.

## 5. Environment/search-path duplication

A competing `gf-rgl/src/albanian` path with incompatible `.gfo` files previously produced API resolution errors (`youPol_Pron` and others). The successful scenario runs excluded that competing path. This is an important **reproducibility condition**, not a reason to edit grammar sources at random.

## 6. Public repository versus local checkpoint

The full 58/58 + 51/52 result belongs to the source-locked **local run**. There is no assertion that the current remote `main` contains the identical patched sources or that GitHub CI has run the same GF 3.12 suite. See [[Project-Status]].
