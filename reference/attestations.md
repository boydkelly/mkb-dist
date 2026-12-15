---
type: "Playbook"
title: "Attestations : retrouver les occurrences d’un mot dans le corpus"
description: "Procédure pour retrouver, depuis un concept du lexique par forme, les occurrences du mot dans les collections du corpus, et les citer par ancre."
generated:
  by: process:scripts/adoc-cli.mjs
  at: "2026-12-14T21:48:34Z"
tags: ["attestations", "occurrences", "corpus", "lexique", "citation"]
x-author: "MKB pipeline"
x-corpus: "proverbs, verses, syllabaire, udhr, contes, cours, rfi"
x-lang: "fr"
---

# Attestations : retrouver les occurrences d’un mot dans le corpus

<a id="_principe"></a>

## Principe

Les concepts du lexique par forme (`dictionaries/lexique/`) définissent les graphies et donnent les gloses des dictionnaires. Ils ne contiennent **aucune occurrence** : les attestations ne sont pas figées dans les fichiers, car elles dépendent de la requête (nombre, source, pagination) et peuvent compter des centaines d’occurrences pour un mot fréquent.

<a id="_retrouver_les_occurrences"></a>

## Retrouver les occurrences

Interroger l’index de recherche avec la forme comme paramètre, par exemple avec l’outil `lexique` :

    lexique mɔgɔya                    # les premières occurrences, toutes sources
    lexique -attestations 0 mɔgɔya    # les comptes par source, sans les lignes
    lexique -attestations 20 mɔgɔ     # davantage d’occurrences
    lexique -offset 20 mɔgɔ           # la page suivante (rotation)
    lexique -corpus proverbs mɔgɔya   # une seule collection

Le résumé donne le total et le détail par source avant les lignes ; l’échantillon par défaut répartit les lignes entre les sources (une par source à tour de rôle), jamais la première source seule.

<a id="_collections_du_corpus"></a>

## Collections du corpus

Les occurrences proviennent de concepts de collection, jamais de fichiers d’occurrences individuels :

- [Proverbes](../corpus/proverbs/proverbs.md) — 692 proverbes dyu/fr, ancre `p<id>-<n>` ;

- [Versets](../corpus/verses/verses-22.md) — versets dyu/fr, ancre `v-<hash>` ;

- [Syllabaire](../corpus/syllabaire/dyu/syllabaire.md) — leçons alignées, ancre `segment-NN` ;

- [UDHR](../corpus/udhr/dyu/udhr.md) — articles alignés, ancre `udhr-N` ;

- les contes de `corpus/contes/other/` (dyu/fr, par histoire) ;

- les notes de `corpus/cours/` (prose pédagogique, bloc par bloc) ;

- les titres RFI de `corpus/rfi/` (traductions automatiques, à manier avec prudence ; exclus du corpus par défaut, à demander avec `-corpus rfi`).

<a id="_citer_une_occurrence"></a>

## Citer une occurrence

Dans une réponse, présenter d’abord le texte source (dyu, ou bm pour RFI), puis la traduction française — jamais le français seul. Pour un long passage (préambule de l’UDHR), tronquer le dyu avec « … » plutôt que de le remplacer par la traduction. Ne pas commenter le stockage (« le concept ne contient aucune occurrence ») : c’est un fait de pipeline, pas une information linguistique.

Citer l’ancre, jamais le numéro de ligne, qui bouge à chaque édition : `corpus/proverbs/proverbs.md#p306-11`, `corpus/verses/verses-22.md#v-52101b3c`, `corpus/udhr/dyu/udhr.md#udhr-16`. Ne présenter un passage parallèle dyu/fr que si les deux fichiers partagent la même ancre ; sinon, le signaler comme une correspondance éditoriale.
