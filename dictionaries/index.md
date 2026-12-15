<!-- okf-index: type=ContentIndex; source_languages=bamadaba:bm,sante:bm,julakan:dyu,youssouf:dyu,coulibaly:dyu -->

# Manding Dictionaries

_Master directory of Dioula and Bambara lexical resources, categorized by author and domain._

This directory contains the compiled dictionaries for Dioula (Julakan) and Bambara. Use the links below to navigate to specific lexical sources depending on the context of your query.

## Core Dictionaries

- [Bamadaba](bamadaba.md) — Comprehensive Bambara dictionary from Paris
- [Youssouf Dictionary](youssouf.md) — Comprehensive Dioula-French dictionary compiled from Youssouf Diarrassouba's course tracking.
- [Coulibaly Dictionary](coulibaly.md) — Standard Bambara/Dioula reference text focusing on regional variants.
- [Julakan Dictionary](julakan.md) — Vocabulaire Jula: Dioula vocabulary, idiomatic expressions, and usage notes.

## Specialized Dictionaries

- [Dictionnaire de la Santé](sante.md) — Specialized medical and healthcare terminology translated from French to Dioula, designed for health-context translations.

## Form-level lexicon (generated)

* [Lexique par forme écrite](lexique/index.md) - one concept (`Lexeme`) per
  written form, built from all five dictionaries: 11,226 files, one per folded
  spelling. There is no exhaustive list in `lexique/index.md` — 11k rows of
  navigation is a browsing page, not a concept — only the filename rule and the
  frontmatter fields.

  **Use this first for a single word.** The file name is the spelling with tone
  removed and the real letters kept — `sò` and `só` both live in `so.md`, while
  `sɔ` has its own file. Open `lexique/<form>.md` directly (e.g.
  `lexique/so.md`, ~1 KB) instead of reading a dictionary:

  | query | open |
  | ----- | ---- |
  | `sò`, `só`, `so` | `lexique/so.md` |
  | `sɔ` | `lexique/sɔ.md` |
  | `mɔgɔya` | `lexique/mɔgɔya.md` |

  Fold rule: NFD, drop combining marks, lowercase. `ɛ ɔ ɲ ŋ` are letters, not
  accents, and stay. Every file lists its own surfaces in `x-surfaces`, which is
  where the rule is recorded per concept, and keeps per-dictionary provenance.

---

## Usage Guide for AI Agents

When looking up a word, prioritize the **Julakan Dictionary** for modern idioms, the **Core Dictionaries** for everyday language, and the **Santé Dictionary** strictly for medical or biological terms. Do not read individual dictionary files entirely; use targeted lookup strategies.
