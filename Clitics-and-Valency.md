# Clitics, Pronouns, and Valency

Albanian clitic behavior is handled using structured roles and a shared realization strategy, rather than independent free-text substitutions.

## Important distinctions

- Accusative, dative, and reflexive clitics occupy **typed slots**.
- Illicit duplicate occupancy must not be accepted silently.
- A pronoun governed by an overt preposition such as `me` or `për` is not automatically an accusative verbal clitic.
- Bare and overtly prepositional complements have different behavior in extraction and relative constructions.
- Clitic ordering interacts with polarity, TAM, voice, and clause type.

## Why this was central to R09

Compiler failures in shared VP and clause code once manifested as errors throughout dozens of dependent modules. Replacing dynamically inspected string content with typed decisions, and rejecting illegal clitic clusters through defined grammar output rather than `Predef.error`, made PMCFG generation more robust.

Corrections to prepositional pronoun handling also repaired a required syntax scenario without changing unrelated lexical paradigms.

## Testing

Cross-product tests should include clitic role × case × valency × polarity × tense/aspect × clause construction, especially where syntactic and morphological responsibilities meet. A passing compile alone does not settle the linguistic legality of each cluster.

Canonical detail: [Clitics, pronouns, case, and prepositions](https://github.com/Rejean-McCormick/Grammatical-Framework-Albanian/blob/main/docs/canonical/10_CLITICS_PRONOUNS_CASE_PREPOSITIONS.md) and [Valency and complements](https://github.com/Rejean-McCormick/Grammatical-Framework-Albanian/blob/main/docs/canonical/12_VALENCY_COMPLEMENTS_COORDINATION_CONSTRUCTIONS.md).
