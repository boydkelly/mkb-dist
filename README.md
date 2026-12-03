# MKB — Manding Knowledge Bundle (distributable)

A public, redistributable copy of the Manding Knowledge Bundle: an
[Open Knowledge Format](https://github.com/open-knowledge-format) v0.3 bundle of
Dioula/Bambara linguistic data — dictionaries, proverbs, tales, the UDHR in four
languages, a reading primer, Bible verses, and RFI news headlines.

Everything here is Markdown with YAML frontmatter. There is no database, no
build step, and no runtime: the files *are* the data.

## Start here

| you want | open |
| --- | --- |
| the map of the bundle | [`index.md`](index.md) |
| what is inside, and its limits | [`about.md`](about.md) |
| how to look a word up, and how to cite it | [`AGENTS.md`](AGENTS.md) |
| the language codes (`dyu`, `bm`, `fr`, `en`) | [`languages.md`](languages.md) |
| how queries are normalised | [`orthography.md`](orthography.md) |

Three directories carry three kinds of thing:

```
dictionaries/   five lexicons (17,000 entries) + lexique/ (one file per written form)
sources/        contes, cours, proverbs, rfi, syllabaire, udhr, verses — the texts
reference/      two normative specifications (Dyula transcription, 1974 ortho code)
```

## Look up one word

Open `dictionaries/lexique/<form>.md`. The file name is the spelling with **tone
removed and letters kept**:

```
mɔgɔya  →  dictionaries/lexique/mɔgɔya.md
sò, só  →  dictionaries/lexique/so.md      (tone alone is not a different word)
sɔ      →  dictionaries/lexique/sɔ.md      (ɛ ɔ ɲ ŋ are letters, not accents)
```

Each concept file carries the definitions of every dictionary that has the word,
the spelling variants that resolve to it, and up to six real occurrences from the
corpus. A toneless spelling is the ordinary way to write; an ASCII one (`mogoya`,
`so`) is a miss, not a guess — letters are never inferred.

For the whole lexicon of context, the five dictionaries are in
`dictionaries/{bamadaba,coulibaly,personal,sante,youssouf}.md`.

## Cite by anchor, never by line

```
sources/proverbs/proverbs.md#p291-17
sources/verses/verses-22.md#v-52101b3c
sources/udhr/dyu/udhr.md#udhr-16
```

A line number moves as soon as anything above it is inserted; the anchors are
derived from content or from the structure of the source document.

## What is *not* here, on purpose

This repository is the distributable subset. Two tale collections (the Contes
africains and the Youssouf collection), their illustrations, two stories that
duplicate that text, and two course files built on it may be used privately but
**not redistributed**; they live only in the private source tree. `sources/`
therefore carries the `other` collection only.

The `ssot/` directory — the raw AsciiDoc/XML/PDF sources these files are rendered
from — is also private. This bundle is the artefact.

## Reliability

- The dictionaries are digitised lexicography with uneven coverage; a missing
  word means the dictionaries miss it, not that the word is not Dioula.
- The RFI headlines are Bambara source text, but their French and English
  translations are **machine-generated and unreliable**. The same applies to any
  definition a model derives from them.
- French is display-only everywhere: queries are matched against `dyu`/`bm` text.

Provenance for each collection is in `about.md` and in the frontmatter of the
concept files themselves (`x-source`, `x-lang`, `x-dicts`).

## Licence

No licence file yet: the underlying dictionaries, the UDHR text and the tale
collections carry their own provenance and terms. Read `about.md` before reusing
material elsewhere.
