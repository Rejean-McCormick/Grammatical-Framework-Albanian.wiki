# Morphology and Paradigms

The implementation models productive inflectional families and irregular forms through `MorphoSqi`, `IrregSqi`, and `ParadigmsSqi`. Public paradigms should remain understandable to lexicon authors; internal class-specific constructors are implementation details.

## Nominals and adjectives

Albanian nominal forms require attention to grammatical case, number, gender, definiteness, agreement, and the *nyje* system. Not all English-like feature combinations have distinct Albanian surface forms. The implementation distinguishes typed grammatical case from purely morphological inflectional slots, and tracks agreement without losing number-dependent gender behavior.

A sourced principal part should not be ignored merely because a generic paradigm constructor rejects it. A documented example in the R09 repair campaign was the noun `luftë`, whose supplied plural `luftra` required an appropriate explicit paradigm rather than suppressing the constructor's validation.

## Verbs

The verbal machinery covers multiple TAM, polarity, voice, and non-active strategies. Correct handling of auxiliaries, participles, the preverb `u`, subjunctive morphology, and word boundaries matters across entire verb families.

The R09 targeted morphology campaign corrected observed forms such as:

| Entry | Previously observed | Corrected local smoke output |
| --- | --- | --- |
| `dergoj_V3` | `dërgo sh` | `dërgosh` |
| `flas_V3` | `kam flitur` | `kam folur` |
| `lutem_V2V` | `uluta` | `u luta` |
| `bazohem_V` | `ubazoha` | `u bazova` |

These are **locally tested output corrections**, not proof that all verb cells have passed independent linguistic review.

## Required test discipline

Every public `ParadigmsSqi` overload should eventually have canonical, boundary, orthographic, and invalid-input tests. Irregulars need full-table review. Prefer `l -all` or equivalent complete-table inspection when a default `l` selection is empty: a single displayed form is not the entire inflection table.

See [morphology core](https://github.com/Rejean-McCormick/Grammatical-Framework-Albanian/blob/main/docs/canonical/07_MORPHOLOGY_CORE.md), [nominal system](https://github.com/Rejean-McCormick/Grammatical-Framework-Albanian/blob/main/docs/canonical/08_NOMINAL_SYSTEM.md), and [verbal TAM/voice](https://github.com/Rejean-McCormick/Grammatical-Framework-Albanian/blob/main/docs/canonical/09_VERBAL_TAM_VOICE.md).
