# Repository Layout

The exact tree may evolve; use the checkout's current source files as the final reference.

| Location | Responsibility |
| --- | --- |
| `AlbanianSQI/GF/lib/src/albanian/` | Albanian GF RGL implementation and API facades |
| `AlbanianSQI/GF/lib/src/morphodict/` | MorphoDict GF modules |
| `resources/` | Lexical inputs, linguistic evidence, and provenance |
| `validation/inputs/` | GF scenario input modules / campaigns |
| `validation/scenarios/` | Executable Wordbench/GF scenario scripts |
| `validation/verbal_advanced/` | Verbal constraints and advanced coverage evidence |
| `validation/gold/` | Golden output and review material where present |
| `docs/canonical/` | Authoritative specifications and release policy |
| `development/` | Development and consolidation context |
| `project.toml` | Wordbench project and scenario selection |
| `README.md` | Public project overview |

## Important GF modules

- `ResSqi`: central typed representations (case, agreement, clitics, complement types, VP state).
- `MorphoSqi`, `IrregSqi`: morphology and irregular paradigms.
- `ParadigmsSqi`: constructors exposed to lexical and grammar authors.
- `LexiconSqi`, `DictSqi`, `MorphoDictSqi`: lexical entries and inflection tables.
- `CatSqi`, `NounSqi`, `VerbSqi`, `ClauseSqiRes`: category carriers and core realization.
- `SentenceSqi`, `QuestionSqi`, `RelativeSqi`, `ConstructionSqi`: phrase and clause composition.
- `ExtendSqi`, `ExtraSqi`, `AllSqi`, `LangSqi`: broader RGL interfaces and language aggregation.
- `SyntaxSqi`, `ConstructorsSqi`, `CombinatorsSqi`, `TrySqi`, `SymbolicSqi`: public API facade surfaces.

The [canonical architecture description](https://github.com/Rejean-McCormick/Grammatical-Framework-Albanian/blob/main/docs/canonical/05_GLOBAL_ARCHITECTURE.md) governs the intended separation of responsibilities.
