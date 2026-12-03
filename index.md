---
okf_version: "0.3"
title: Manding Language & Lexicographical Corpus (MKB)
description: Index central du projet de recherche mandingue (dioula / bambara / français).
x-maintained-by: bkelly
x-last-updated: "2026-11-30"
x-supported-languages: ['dyu', 'bm', 'fr']
---

# Manding Knowledge Bundle (MKB)

Bienvenue dans le dépôt central de recherche, d'analyse et d'alignement
linguistique des langues mandingues. Le bundle est structuré au format OKF
(Open Knowledge Format) v0.3 : l'`index.md` racine porte les métadonnées du
bundle, tandis que les index de section n'ont pas d'en-tête YAML et commencent
par un marqueur de type. La navigation est ainsi déterministe pour les agents IA
locaux (MCP, plugins d'éditeur) et la recherche lexicographique.

## Commencer ici

- [À propos du bundle (`about.md`)](about.md) — Contenu, structure, langues,
  pipeline de génération, conventions d'index, surfaces de requête et limites de
  fiabilité.

## Cartographie du bundle

Le bundle a trois rôles, trois répertoires : `dictionaries/` (les lexiques),
`sources/` (les textes), `reference/` (les spécifications). Chaque section
possède son propre `index.md`.

- [📚 Dictionnaires & lexiques (`dictionaries/`)](dictionaries/index.md) — Cinq dictionnaires
  compilés depuis les sources XDXF : `bamadaba` (11 488 entrées, bm/fr),
  `youssouf` (1 251, dyu/fr), `coulibaly` (1 083, dyu/fr), `sante` (1 817, bm/fr)
  et `personal` (1 557, dyu/fr). Les entrées sont des titres `### vedette`,
  suivis de la glose et d'exemples dyu/fr. Pour un mot isolé, préférer le
  [lexique par forme écrite](dictionaries/lexique/) : un fichier par graphie
  repliée (`sò`/`só` → `so.md`, `sɔ` → `sɔ.md`), ~1 Ko au lieu de 2,6 Mo.
- [📖 Contes & récits traditionnels (`sources/contes/`)](sources/contes/other/) — Trois
  collections (`other`) en dioula et en français. Les collections `ca` et
  `youssouf` ne sont pas distribuées (voir `lib/restricted.txt`) et n'apparaissent
  donc pas ici.
  ⚠️ **Alignement en cours de consolidation** : toutes les paires ne partagent
  pas encore des ancres `segment` identiques. Vérifier le fichier avant de citer
  un passage parallèle.
- [🎓 Cours de langues (`sources/cours/`)](sources/cours/index.md) — 85 fiches pédagogiques
  (leçons, séances, études de texte, lexiques) réparties en cinq modules :
  `julakankaran`, `kodi`, `kodi_additif`, `soumahoro` et `youssouf`. Les
  explications grammaticales sont en français, les exemples en dioula/bambara.
- [📖 Syllabaire de lecture (`sources/syllabaire/`)](sources/syllabaire/dyu/syllabaire.md) — 41 leçons de
  lecture en dioula (`Karan N`, numérotation 1–20 puis 22–42, sans leçon 21)
  avec leur traduction française (`Leçon N`), alignées par les ancres
  `{#segment-NN}`.
- [💡 Proverbes & sagesse orale (`sources/proverbs/`)](sources/proverbs/proverbs.md) — 692
  proverbes dioula avec traduction et explication françaises, dans le fichier
  unique [`proverbs.md`](sources/proverbs/proverbs.md).
- [✝️ Versets bibliques (`sources/verses/`)](sources/verses/verses-22.md) — 303 versets en dioula
  avec leur correspondance française, dans le fichier unique
  [`verses-22.md`](sources/verses/verses-22.md).
- [⚖️ Déclaration universelle des droits de l'homme (`sources/udhr/`)](sources/udhr/index.md) —
  Corpus juridique de référence en trois langues (`fr`, `bm`, `dyu`) : préambule
  et articles alignés 1:1 sur 31 sections, servant d'étalon morphosyntaxique.
- [📰 Actualités RFI (`sources/rfi/`)](sources/rfi/) — Titres RFI en bambara (`bm`)
  classés par date, accompagnés de traductions automatiques en français et en
  anglais produites par plusieurs modèles. **Les traductions sont générées par
  machine** et peuvent être erronées ; chaque ligne indique le modèle source.
- [⚙️ Références normatives (`reference/`)](reference/index.md) — Deux documents
  décrivant la **grammaire et l'orthographe du dioula**. Ce ne sont ni des
  paires ni des traductions, mais des spécifications à appliquer à tout le
  corpus :
  - [Guide de transcription orthographique du dioula](reference/guide_ortho.md)
  - [Noyau du Code orthographique du dioula au Burkina Faso](reference/code_ortho.md)

## Registres transversaux

Ces fichiers ne sont **pas des sections de contenu** : ce sont des
informations de référence qui s'appliquent à l'ensemble du dépôt.

- [Registre des langues (`languages.md`)](languages.md) — table de résolution des
  codes ISO (`dyu`, `bm`, `fr`) vers les noms français et locaux.
- [Registre orthographique (`orthography.md`)](orthography.md) — correspondances
  clavier et expansions de requête (`ɛ`, `ɔ`, `ɲ`, `ŋ`, `gb`/`gw`) à utiliser
  uniquement côté requête.
- [Instructions pour agents (`AGENTS.md`)](AGENTS.md) — pipeline d'outils MCP
  (`text-mcp`/`location-mcp`), recherche transversale et règles de citation.

## Agent directives

The section map above is French because the content is French. These directives
are English because they are instructions.

### 1. Resolving a term

> - End users rarely have the National Alphabet characters (`ɛ`, `ɔ`, `ɲ`, `ŋ`)
>   and type approximations (`e/è/é` for `ɛ`, `o/ò` for `ɔ`, `ny/gn` for `ɲ`).
> - **Golden rule:** take the raw query and compare it with the official
>   headwords in `dictionaries/`, applying the rules in `orthography.md`. Tone is
>   inferred when omitted; letters are never guessed.
> - When the spelling differs, open the report with an **Orthographic mediation**
>   section naming the form that follows the transcription guide
>   (`reference/guide_ortho.md`) and the code (`reference/code_ortho.md`).
> - For one word, prefer the form-level lexicon (`dictionaries/lexique/`): open
>   `dictionaries/lexique/<form>.md` directly instead of reading a 1.7 MB dictionary.

### 2. Using the corpus, not just the gloss

> - Do not stop at dictionary definitions.
> - For every term, look for its occurrences (and those of its spelling
>   variants) in `sources/proverbs/`, `sources/verses/`, `sources/contes/`,
>   `sources/syllabaire/` and `sources/udhr/`.
>   The lexicon files already list the strongest ones under `## Attestations`.
> - When a proverb or verse uses the word, use that occurrence: it carries the
>   cultural range that a gloss cannot.

### 3. Citing parallel passages

> - Cite a parallel passage only when both files carry the same anchor
>   (`{#segment-NN}`, `[segment-NN]`, `p<id>`, `v-<hash>`, or a story id).
>   Otherwise present the texts as editorial correspondences, never as a
>   word-for-word alignment.
> - Cite anchors, not line numbers: a line number moves as soon as anything is
>   inserted above it.
> - Do not read the big dictionaries end to end; use the indexes and the `###`
>   headwords.

## Maintenance

> - Section indexes (`index.md`) are optional in OKF and this bundle generates
>   none: discovery reads directories and `type:` frontmatter. The generator is
>   kept (`./scripts/genindex.sh -r`) but disabled in every recipe.
> - The remaining `index.md` files are hand-written prose. After any content
>   regeneration, check that the links in this one still resolve
>   (`just check-okf`).
