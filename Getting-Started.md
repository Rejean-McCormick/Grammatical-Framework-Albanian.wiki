# Getting Started

## Requirements

- **Grammatical Framework 3.12** (`gf` / `gf.exe`).
- A compatible [GF Resource Grammar Library](https://github.com/GrammaticalFramework/gf-rgl) checkout.
- **GF Wordbench 1.4.0** to reproduce the documented Diagnostic + Strict campaign.
- The Albanian RGL checkout and its [`project.toml`](https://github.com/Rejean-McCormick/Grammatical-Framework-Albanian/blob/main/project.toml).

The recorded checkpoint used Windows. Paths are **environment-dependent** and should not be copied verbatim to other machines.

## Find the grammar

The main modules are in [`AlbanianSQI/GF/lib/src/albanian/`](https://github.com/Rejean-McCormick/Grammatical-Framework-Albanian/tree/main/AlbanianSQI/GF/lib/src/albanian). The morphological dictionary modules are in the sibling [`morphodict/`](https://github.com/Rejean-McCormick/Grammatical-Framework-Albanian/tree/main/AlbanianSQI/GF/lib/src/morphodict) directory. Common entrypoints include `GrammarSqi.gf`, `LangSqi.gf`, `AllSqi.gf`, and `DictSqi.gf`.

## Before compiling

1. Verify GF 3.12 and the active RGL checkout.
2. Ensure the grammar search path resolves to **one coherent set of Albanian modules**. Do not mix the repository's `*Sqi.gfo` files with competing artifacts in an external RGL `src/albanian` directory.
3. Make sure the local source tree matches the intended snapshot. The numbers in [[Project-Status]] refer to **one particular source-locked run**.
4. Read [`docs/canonical/00_START_HERE.md`](https://github.com/Rejean-McCormick/Grammatical-Framework-Albanian/blob/main/docs/canonical/00_START_HERE.md) before changing grammar architecture or test contracts.

## Validating with Wordbench

For development, use **targeted module compile and smoke scenarios** with full diagnostics. For a checkpoint, run **Diagnostic + Strict** over all GF targets and the 52 required scenarios. Retain `raw/` logs, `summary.md`, and `details/source_lock.json` for reproducibility.

The full 58-target run can be expensive because GF recompiles complex dependencies. The recorded November run took around **2 hours 23 minutes**. Avoid treating a short timeout as a grammatical error; heavy `ExtendSqi`/`AllSqi` compilations need a generous limit.

Do not turn off Strict, discard raw errors, or count 51/52 as 52/52. See [[Testing-and-CI]].
