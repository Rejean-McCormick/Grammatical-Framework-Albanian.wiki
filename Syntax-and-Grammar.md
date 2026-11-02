# Syntax and Grammar

The Albanian concrete syntax provides compositional noun phrases, verb phrases, and clauses through GF RGL categories and constructors. It also works to expose the common API without losing genuinely Albanian distinctions.

## Areas represented

- **Noun phrases:** definiteness, case government, agreement, pronouns, determiners, and coordination.
- **Verb phrases:** finite and non-finite realization, complements, polarity, voice, clitics, and selected aspectual strategies.
- **Sentences:** declarative clauses, questions, relative clauses, subordination, and relevant order variation.
- **Larger RGL surface:** Construction, Idiom, Structural, Extend, Extra, symbolic markup, and public API facades.

## Central realization

`ClauseSqiRes` and `VerbSqi` carry the responsibility for assembling typed verbal material. Grammatical choices that affect output order—such as prepositions versus object clitics—must be settled in a shared contract, not by local string checks scattered through syntax consumers.

The R09 campaign fixed several errors whose surface manifestation was a failure in unrelated grammar consumers. This illustrates why regressions must be traced to the shared realizer or typed record rather than patched individually in `QuestionSqi`, `SentenceSqi`, and `RelativeSqi`.

## API compatibility

The `Sqi` interfaces are specialized against the GF RGL common layer. To test them reliably, load the matching `Constructors`, `Grammar`, and `Structural` modules. Mixing compiled modules from a second Albanian source path can produce `constant not found` even when every `.gf` file compiles in isolation.

See [clause syntax](https://github.com/Rejean-McCormick/Grammatical-Framework-Albanian/blob/main/docs/canonical/11_CLAUSE_SYNTAX.md) and [public API policy](https://github.com/Rejean-McCormick/Grammatical-Framework-Albanian/blob/main/docs/canonical/15_PUBLIC_API_AND_ENGLISH_PARITY.md).
