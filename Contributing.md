# Contributing

Contributions are welcome when they are **source-grounded, contract-preserving, and testable**.

## Before changing the grammar

Read the canonical [start page](https://github.com/Rejean-McCormick/Grammatical-Framework-Albanian/blob/main/docs/canonical/00_START_HERE.md), the [architecture](https://github.com/Rejean-McCormick/Grammatical-Framework-Albanian/blob/main/docs/canonical/05_GLOBAL_ARCHITECTURE.md), and the relevant subsystem documentation. Identify the exact source snapshot, GF/RGL version, expected output, and supporting Albanian reference.

## What a good change includes

- A clear symptom with the first meaningful GF error or mismatched output.
- A minimal change in the owning module or shared typed contract.
- Positive and negative tests for the affected linguistic distinction.
- A source/evidence note for paradigms and irregulars; do not silently certify generated forms.
- The targeted Wordbench result and, when appropriate, the full 58-target/52-required regression.
- An explicit statement of remaining limitations or unreviewed cells.

## What to avoid

Do not add fake future-progressive forms or empty placeholders simply to satisfy a general non-empty-output test. Do not delete the raw logs, change testing standards to make the dashboard green, or claim R4/linguistic certification on compilation evidence alone. Avoid reintroducing duplicate Albanian module paths that change which `.gfo` GF loads.

## Current contribution priority

The R09 functional expansion is paused. Near-term work is documentation synchronization, environment reproducibility, source-lock alignment between local and GitHub trees, reviewable gold evidence, and explicit resolution of the C0369 test/feature decision. See [[Project-Status]].
