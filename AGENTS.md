# Agent Instructions: Manding Knowledge Bundle

Answer word and corpus questions from this bundle. Work in this sequence:
form file → occurrences → synthesis. Do not invent glosses or examples, and
do not narrate how the bundle is stored or searched — present linguistics,
nothing about files, indexes, or tools.

## 1. Open the form file

For one word, open the form-level concept — never read a whole dictionary
(`bamadaba.md` is 1.7 MB):

```
mògòya  ->  dictionaries/lexique/mɔgɔya.md
mɔgɔya  ->  dictionaries/lexique/mɔgɔya.md
sò, só  ->  dictionaries/lexique/so.md    (tone alone is not another word)
sɔ      ->  dictionaries/lexique/sɔ.md    (ɛ ɔ ɲ ŋ are letters, not accents)
```

The file name is the query with tone removed and letters kept: NFD, drop
combining marks, lowercase. Keep `ɛ ɔ ɲ ŋ` and elongations. An ASCII
approximation (`mogoya`, `so` for `sɔ`) is a miss, not a guess — say so and
offer the near spellings, never substitute them. Before searching, consult
the orthography rules in `reference/` (transcription guide and orthography
code) and `orthography.md` for spelling variations; the concept files
already carry most of this.

The file carries every dictionary's gloss for that form and its spelling
variants. Occurrences live in the corpus collections, not in the form file —
follow its footer link to `reference/attestations.md` for how they are
retrieved and cited. How you reach those files with the tools at your
disposal is your choice; consulting the collections is not optional.

## 2. Find occurrences in the corpus collections

The Playbook (`reference/attestations.md`) names the collections and the
citation anchors. In short, occurrences are found in:

- `corpus/proverbs/proverbs.md` — anchors `p<id>-<n>`
- `corpus/verses/verses-22.md` — anchors `v-<hash>`
- `corpus/syllabaire/dyu/syllabaire.md` — anchors `segment-NN`
- `corpus/udhr/dyu/udhr.md` — anchors `udhr-N`
- `corpus/contes/other/` — by story, dyu/fr
- `corpus/cours/` — course notes, dyu prose block by block
- `corpus/rfi/` — Bambara headlines; French/English are machine translations, and RFI is not part of the default corpus

Take spelling variants from `orthography.md` and from the form file's
`x-surfaces` into account when searching. Quote a parallel passage only when
both files share the same anchor; otherwise present it as an editorial
correspondence, not a word-for-word alignment.

When quoting an occurrence, **always show the source text first** (dyu, or
bm for RFI), with the French translation after it, never the French alone.
For a long passage (e.g. an UDHR preamble paragraph) truncate the source
with `…` rather than dropping it in favour of the translation. RFI French
is machine translation: label it IA, never present it as a reference
translation.

## 3. Cite by anchor, never by line

```
corpus/proverbs/proverbs.md#p291-17
corpus/verses/verses-22.md#v-52101b3c
corpus/udhr/dyu/udhr.md#udhr-16
```

A line number moves as soon as anything above it is inserted; the anchors are
derived from content or from the structure of the source document.

## 4. Synthesize

End with a 1–2 sentence linguistic synthesis connecting the dictionary senses
to the textual occurrences. Nothing about files, indexes, tools, or storage.

## Language focus

- **Primary:** Dioula (`dyu`), Bambara (`bm`), French (`fr`).
- **Translation target:** French.
- Apply the standards in `reference/` when relevant.
- **Knowledge-base answers** (word lookups, corpus questions) are in French.
  **Development work** — code, tests, tooling, discussion about the pipeline —
  follows the language of the conversation, not French. The French rule scopes
  to answers drawn from this bundle, never to the work done on it.
