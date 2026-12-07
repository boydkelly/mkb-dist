# MKB — Manding Knowledge Bundle (distributable)

An [Open Knowledge Format](https://github.com/open-knowledge-format) v0.3 bundle
of Dioula/Bambara linguistic data: five dictionaries (17,000 entries), a
form-level lexicon (11,233 concepts), proverbs, tales, the UDHR in four
languages, a reading primer, Bible verses, and RFI news headlines.

Everything is Markdown with YAML frontmatter. There is no database, no build
step, no runtime: the files *are* the data.

**Instructions for a reader or an agent are in [`AGENTS.md`](AGENTS.md)** — how to
look a word up, how to cite, what to cross-check. This file only says what the
repository is and what it is not.

## Layout

```
index.md  about.md  AGENTS.md  languages.md  orthography.md
dictionaries/   five lexicons + lexique/ (one file per written form)
corpus/         contes, cours, proverbs, rfi, syllabaire, udhr, verses
reference/      two normative specifications (Dyula transcription, 1974 ortho code)
```

Start with [`index.md`](index.md) for the map, [`about.md`](about.md) for what is
inside and where its limits are.

## Look up one word

`AGENTS.md` has the rule; the short version is that the query is the file name,
with tone removed and letters kept:

```
mɔgɔya  ->  dictionaries/lexique/mɔgɔya.md
```

Reading it costs a few kilobytes. Reading a dictionary costs 1.7 MB — that is the
whole point of `lexique/`.

## What is *not* here, on purpose

This is the redistributable subset. Two tale collections (Contes africains,
Youssouf), their illustrations, two stories that duplicate that text, and two
course files built on it may be used privately but **not redistributed**; they
exist only in the private source tree. `corpus/` therefore carries the `other`
collection only. The raw `ssot/` sources the bundle is rendered from are also
private.

## Reliability

- Dictionaries are digitised lexicography with uneven coverage. A missing word
  means the dictionaries miss it, not that the word is not Dioula.
- RFI headlines are Bambara source text, but their French/English translations
  are **machine-generated and unreliable**.
- French is display-only: queries match `dyu`/`bm` text.

Provenance per collection is in `about.md` and in each concept's frontmatter
(`x-source`, `x-lang`, `x-dicts`).

## Licence

No licence file yet: the dictionaries, the UDHR text and the tale collections
carry their own provenance and terms. Read `about.md` before reusing material
elsewhere.

## Mirrors

- GitLab: <https://gitlab.com/ci-dict/mkb-dist>
- GitHub: <https://github.com/boydkelly/mkb-dist>

Raw file URLs work on both, so a single concept can be fetched without cloning:

```
https://raw.githubusercontent.com/boydkelly/mkb-dist/main/dictionaries/lexique/mɔgɔya.md
```

## Versions

This repository carries the versions of the private `mkb` bundle: the tag here
is the `mkb` tag, so `v0.3.3` means "`mkb` v0.3.3 with the non-redistributable
material removed". Pin a tag when a cached copy would be a problem:

```
https://raw.githubusercontent.com/boydkelly/mkb-dist/v0.3.3/index.md
```

`main` is the newest publish; tags are added, never moved.
