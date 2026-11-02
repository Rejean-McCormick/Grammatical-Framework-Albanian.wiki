# Architecture

Albanian RGL follows the GF RGL's compositional approach while giving Albanian morphology and syntax their own feature structure and realization logic.

## Layered model

```text
Albanian linguistic evidence
         |
       ResSqi               typed grammatical state
         |
MorphoSqi / IrregSqi       morphology and irregular patterns
         |
     ParadigmsSqi          public paradigm constructors
         |
Lexicon / Dict / MorphoDict
         |
        CatSqi             category carriers
         |
Noun / Verb / Adjective / ClauseSqiRes / other grammar modules
         |
Sentence / Question / Relative / Construction / Extend / Extra
         |
GrammarSqi / LangSqi / AllSqi / API facades
         |
       Wordbench           compile, scenarios, source locks, evidence
```

## Architectural invariants

**Typed until consumed.** Do not collapse case, person/number agreement, complement type, clitic role, voice, or tense/aspect choices into arbitrary strings too early.

**One realization boundary for an ordering problem.** Verbal prefix and clitic ordering is decided centrally; subordinate clauses, questions, and relatives should reuse those contracts rather than duplicate incompatible string concatenations.

**Morphology versus syntax.** A valency wrapper (`V2`, `V3`, `VV`, etc.) cannot fix an incorrect inflection of the head `V`. Morphological forms belong in morphological constructors; phrase arrangement belongs in syntactic composition.

**Public API stability.** Albanian-specific features may be represented internally, but `SyntaxSqi`, `ConstructorsSqi`, and the common API surface must respect their GF contracts. Common-RGL compatibility is an explicit objective, not a reason to manufacture Albanian forms.

**Invalid combinations remain invalid.** A known illegal clitic cluster should produce `nonExist` in the appropriate realization context, rather than crashing the PMCFG generator or silently discarding a second clitic.

Read [canonical architecture](https://github.com/Rejean-McCormick/Grammatical-Framework-Albanian/blob/main/docs/canonical/05_GLOBAL_ARCHITECTURE.md) and [grammatical feature model](https://github.com/Rejean-McCormick/Grammatical-Framework-Albanian/blob/main/docs/canonical/06_ALBANIAN_GRAMMATICAL_FEATURE_MODEL.md).
