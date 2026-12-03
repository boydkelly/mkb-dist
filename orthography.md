---
type: OrthographyRegistry
title: 'Orthography: query-time letter rules'
description: 'How a query is matched against Manding headwords. The tables are the rule set; the prose is context only.'
---

# Orthography

These rules apply to **queries**, never to stored content. Dictionary headwords
are the only place tone marks appear; the corpus writes none.

## Safe replacements

Applied to the raw query before any accent stripping. The `find` form never
occurs in correct spelling, so replacing it is unconditional and loses nothing.

| find | replace |
| ---- | ------- |
| ng   | ŋ       |

## Query expansions

Both forms are legitimate spellings. The query is searched under both and the
results merged; nothing is replaced.

| find | replace |
| ---- | ------- |
| e    | ɛ       |
| o    | ɔ       |
| ny   | ɲ       |
| gb   | gw      |
| gw   | gb      |
| gw   | g       |
| gb   | g       |

## Tone and letters

- **Tone is inferred when omitted; letters are never guessed.** `so` answers for
  the written form `so`; it does not answer for `sɔ`.
- `ɛ ɔ ɲ ŋ` are letters, not accents, and fold onto nothing.
- `è` and `ò` are ambiguous: tone in the dictionary headwords (`sò` = cheval,
  `só` = maison), open vowel in French-influenced transcription
  (`sò` for /sɔ/). Both readings are searched; neither replaces the other. They
  were once listed above as safe replacements, which is what made `mkb sò`
  return only `sɔ`.
- A query containing a space is a phrase and matches as a substring.
