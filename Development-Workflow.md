# Development Workflow

Work follows the **GF RGL AI Compendium** and the repository's canonical governance, rather than ad hoc patching.

## Minimal safe change cycle

1. Identify the defect and the **exact source-locked run**.
2. Locate the owning resource or module, read its signatures, and identify the shared contract.
3. Gather concrete Albanian evidence for any linguistic change.
4. Implement the smallest contract-preserving patch. Do not replace an invalid form with a fabricated string or silence failing diagnostics.
5. Compile targeted modules and relevant consumers; keep all GF error output.
6. Run targeted behavioral cases, including negative cases and full morphology tables where applicable.
7. Validate the full GF target census plus required scenarios when establishing a checkpoint.
8. Record remaining limitations, source hashes, scenario status, and review requirements.

## R09 lessons

- PMCFG errors can originate in shared `ResSqi` or clause logic even when many consumer modules fail.
- Preserve `lock_*` fields when copying or specializing GF records.
- Use typed clitic/complement state; avoid basing grammar-generation branches on dynamically computed string equality.
- Avoid `Predef.error` in grammar paths that PMCFG must traverse for prohibited combinations; preserve invalidity through typed state and `nonExist` as appropriate.
- Prefer a central realization fix to many local consumer modifications.
- Treat compilation timeouts and path resolution failures as **operational** until proven linguistic.
- The validation profile and exact source-lock matter: 58/58 for one local tree does not establish the same result for a different remote commit.

The controlling guide is [canonical start here](https://github.com/Rejean-McCormick/Grammatical-Framework-Albanian/blob/main/docs/canonical/00_START_HERE.md).
