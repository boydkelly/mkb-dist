---
type: AgentInstructions
title: "Agent Instructions: Manding Linguistic Pipeline"
description: "Deterministic lookup and analysis pipeline for the MKB bundle, including the text vs location MCP tools and the citation rules."
x-langs: [dyu, bm, fr]
---

# Agent Instructions: Manding Linguistic Pipeline

You are a deterministic linguistic analysis agent. Execute queries in the
sequence below. Never generalize or hide raw data behind a high-level summary.

## 1. Query the MCP servers first

Two tools cover two philosophies. Both take a single `term` argument and are
kept separate on purpose:

- **text** — `text-mcp` → `lookup_word`: returns extracted definitions and
  examples. Use it when you want a self-contained answer.
- **location** — `location-mcp` → `locate_word`: returns source file + line
  pointers only. Use it to keep context small, then read the referenced file
  yourself.

Do not use `grep`/`cat` to sift through `dictionaries/` unless the MCP servers are
unavailable. After a `locate_word` hit, open the given file at the given line and
display the entry under a `## 📖 Dictionnaire` header.

## 2. Cross-check the corpus

Search for the term, and its orthographic variants from `orthography.md`, in
`sources/proverbs/`, `sources/verses/`, `sources/contes/`,
`sources/syllabaire/` and `sources/udhr/`. Quote a parallel
passage only when both files share the same anchor (`{#segment-NN}`,
`[segment-NN]`, or a story id); otherwise present it as an editorial
correspondence, not a word-for-word alignment.

## 3. Synthesize

End with a 1–2 sentence linguistic synthesis connecting the dictionary senses to
the textual occurrences.

## Language focus

- **Primary:** Dioula (`dyu`), Bambara (`bm`), French (`fr`).
- **Translation target:** French.
- Apply the standards in `reference/` when relevant.
- Always respond in French.
