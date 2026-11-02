# Lexicons and MorphoDict

The project separates the publicly convenient lexicon from larger dictionary and morphological-dictionary resources.

| Module | Function |
| --- | --- |
| `LexiconSqi` | Canonical core lexical entries |
| `DictSqi` | Larger lexicon/dictionary surface |
| `MorphoDictSqi` | Entries and inflection tables driven by morphological sources |
| `resources/` | Source materials, lemgram provenance, and relevant metadata |

## Data integrity principles

1. Preserve source-attested principal parts and document uncertainty; do not silently discard a plural or irregular form to satisfy a generic constructor.
2. Keep one coherent morphological analysis per published table where required by the canonical contract.
3. Distinguish **a generated but unreviewed form** from a reviewed, source-backed gold.
4. Test lexical categories with their appropriate table-selection method. For some categories, ordinary `l` may show an empty default slot while `l -all` reveals available inflected forms.
5. Record which release/snapshot supplied the data and what needs subsequent linguistic verification.

## Work accomplished

The R09 repair campaign restored `DictSqi` and `MorphoDictSqi` compilation, adjusted problematic paradigm constructors, and used dedicated dictionary smoke scenarios to inspect previously obscured forms. Both dictionary smoke scenarios passed in the C14 targeted run; that is **behavioral smoke evidence**, not a certification of the entire lexicon.

Reference: [Canonical Dict/Lexicon](https://github.com/Rejean-McCormick/Grammatical-Framework-Albanian/blob/main/docs/canonical/13_DICT_AND_LEXICON.md) and [Canonical MorphoDict](https://github.com/Rejean-McCormick/Grammatical-Framework-Albanian/blob/main/docs/canonical/14_MORPHODICT.md).
