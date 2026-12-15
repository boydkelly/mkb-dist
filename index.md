---
okf_version: "0.3"
title: Manding Language & Lexicographical Corpus (MKB)
description: "Bundle OKF des langues mandingues (dioula dyu, bambara bm, français fr) : lexiques, textes parallèles et références normatives."
x-maintained-by: bkelly
x-last-updated: "2026-12-15"
x-supported-languages: ['dyu', 'bm', 'fr']
---

# Manding Knowledge Bundle (MKB)

Bundle de connaissances au format **OKF v0.3** consacré aux langues
mandingues : dioula (`dyu`), bambara (`bm`), avec le français (`fr`) comme
langue de description et de traduction et l'anglais (`en`) dans l'UDHR.

## Trouver un mot

**Un mot isolé se cherche dans le lexique par forme écrite.** Chaque forme
écrite repliée est un concept `Lexeme` (11 226 formes, tous dictionnaires
confondus, ~1 Ko par fichier). Ouvrir directement
[`dictionaries/lexique/<forme>.md`](dictionaries/lexique/index.md) :

- Le nom du fichier est la requête en NFD, marques de ton supprimées,
  minuscules. `ɛ ɔ ɲ ŋ` sont des lettres et restent :
  `sò`, `só` → `so.md` ; `sɔ` → `sɔ.md` ; `mɔgɔya` → `mɔgɔya.md`.
- Une approximation ASCII (`mogoya`, `so` pour `sɔ`) est un échec, pas une
  supposition : signaler la forme proche, ne jamais substituer.
- Le fichier porte les gloses de chaque dictionnaire et ses variantes dans
  `x-surfaces` ; `aliases.tsv` et `related.tsv` vivent dans le même répertoire.
  Règle complète et champs : [`dictionaries/lexique/index.md`](dictionaries/lexique/index.md).

Ne pas lire un dictionnaire entier pour un seul mot (`bamadaba.md` = 1,7 Mo).
Le parcours de recherche (forme → occurrences → synthèse) et les règles de
citation sont dans [`AGENTS.md`](AGENTS.md) ; les occurrences du corpus se
retrouvent et se citent par ancre selon
[`reference/attestations.md`](reference/attestations.md).

## Concepts du bundle

| Répertoire | Type OKF | Contenu | Volume |
| :--- | :--- | :--- | :--- |
| [`dictionaries/`](dictionaries/index.md) | `Dictionary` | Cinq dictionnaires compilés depuis XDXF : `bamadaba` (bm, 11 488), `youssouf` (dyu, 1 251), `coulibaly` (dyu, 1 083), `sante` (bm, 1 817), `julakan` (dyu, 1 610). Entrées `### vedette` avec glose et exemples dyu/fr. | 5 concepts, 17 249 entrées |
| [`dictionaries/lexique/`](dictionaries/lexique/index.md) | `Lexeme` | Un concept par graphie repliée, tous dictionnaires confondus : gloses par dictionnaire, variantes `x-surfaces`, provenance. | 11 226 formes |
| [`corpus/contes/`](corpus/contes/other/index.md) | `Conte` | Contes traditionnels dyu/fr appariés par histoire sous `other/`. Les collections `ca` et `youssouf`, non redistribuables, sont absentes de ce bundle. | 5 histoires, 10 fichiers |
| [`corpus/cours/`](corpus/cours/index.md) | `Cours` | Fiches pédagogiques en cinq modules : `julakankaran`, `kodi`, `kodi_additif`, `soumahoro`, `youssouf`. | 80 fiches |
| [`corpus/syllabaire/`](corpus/syllabaire/dyu/syllabaire.md) | `ParallelText` | Syllabaire (`Karan N`) et traduction française (`Leçon N`), alignés par `{#segment-NN}`. | 41 leçons (1–20, 22–42) |
| [`corpus/proverbs/`](corpus/proverbs/proverbs.md) | `ProverbCollection` | Proverbes dioula avec traduction et explication françaises, fichier unique `proverbs.md`. | 692 proverbes |
| [`corpus/verses/`](corpus/verses/verses-22.md) | `ParallelData` | Versets bibliques dyu avec correspondance française, fichier unique `verses-22.md`. | 303 versets |
| [`corpus/udhr/`](corpus/udhr/index.md) | `LegalDocument` | Déclaration universelle des droits de l'homme en `fr`, `bm`, `dyu`, `en`, articles alignés 1:1. | 4 fichiers, 31 sections |
| [`corpus/rfi/`](corpus/rfi/) | `NewsDigest` | Titres RFI en bambara classés par date, avec traductions automatiques fr/en **générées par machine, non fiables**. | 28 jours |
| [`reference/`](reference/index.md) | `Specification`, `GrammarPoint`, `Playbook` | Trois spécifications (`guide_ortho`, `code_ortho`, `grammar-taxonomy`), 65 fiches de grammaire et le playbook `attestations`. | 69 concepts |

Registres transversaux, concepts isolés à la racine :

- [`languages.md`](languages.md) — `LanguageRegistry` : codes ISO (`dyu`, `bm`, `fr`) et noms français et locaux.
- [`orthography.md`](orthography.md) — `OrthographyRegistry` : correspondances clavier et expansions de requête (`ɛ`, `ɔ`, `ɲ`, `ŋ`, `gb`/`gw`), appliquées uniquement à la requête.
- [`AGENTS.md`](AGENTS.md) — instructions destinées aux agents ; fichier sans frontmatter, **pas un concept**.

## Structure OKF

Seul cet `index.md` racine porte un en-tête YAML. Les `index.md` de section
n'en portent pas et sont de la prose de navigation ; certains portent un
marqueur local `<!-- okf-index: type=... -->`. La découverte des concepts se
fait par répertoire et par le champ `type:` de leur frontmatter, jamais par
les index.
