# Lexique par forme écrite

Un concept `Lexeme` par graphie repliée, construit à partir des cinq
dictionnaires (11 226 formes). Chaque fiche rassemble les gloses de tous les
dictionnaires qui connaissent la forme, dans un fichier d'environ 1 Ko.

Ce répertoire n'a **pas** de liste exhaustive : parcourir 11 226 fichiers n'est
pas une navigation. La fiche se trouve par son nom de fichier.

## Nom du fichier

Le nom est la requête en NFD, marques de combinaison (tons) supprimées,
minuscules. `ɛ`, `ɔ`, `ɲ`, `ŋ` sont des lettres, pas des accents, et restent ;
les allongements aussi.

| requête | ouvrir |
| :--- | :--- |
| `sò`, `só`, `so` | [`so.md`](so.md) |
| `sɔ` | [`sɔ.md`](sɔ.md) |
| `mɔgɔya` | [`mɔgɔya.md`](mɔgɔya.md) |

Une approximation ASCII (`mogoya`, `so` pour `sɔ`) est un échec, pas une
supposition : proposer les graphies proches sans substituer. Les règles de
correspondance clavier sont dans [`../../orthography.md`](../../orthography.md).

## Frontmatter d'un concept

- `type: Lexeme`
- `x-form` — la forme identitaire (nom du fichier)
- `x-form-loose` — repli secondaire (`ɛ>e, ɔ>o, ɲ>ny, ŋ>ng`), utilisé seulement pour noter une requête, jamais pour identifier
- `x-surfaces` — toutes les graphies et prononciations attestées de la même forme
- `x-dicts`, `x-langs`, `x-lang` — dictionnaires sources et langues
- `generated` — script producteur et date

## Variantes et homographes

- [`aliases.tsv`](aliases.tsv) — variante repliée → fiche du concept, quand la
  variante ne porte pas le nom de la fiche (lu seulement en cas d'échec).
- [`related.tsv`](related.tsv) — formes reliées par une revendication `spv`
  (même mot écrit ou entendu différemment), pas par un synonyme.

Un homographe peut rester dans une fiche distincte quand les sens diffèrent :
`màa` (personne) est sous [`mɔgɔ.md`](mɔgɔ.md), `màa` (auxiliaire de
bénédiction) sous [`maa.md`](maa.md). Vérifier les gloses avant de conclure.

## Occurrences

La fiche ne contient **aucune occurrence** : les attestations sont projetées
depuis le corpus au moment de la requête. Collections, ancres et règles de
citation : [`../../reference/attestations.md`](../../reference/attestations.md).

## Génération

Ce répertoire est régénéré par `just mkb::lexique` (`cmd/lexique-build`) depuis
`ssot/dicts/*.xml`. Cet `index.md` est rédigé à la main et préservé par le
générateur ; les autres `*.md`, `aliases.tsv` et `related.tsv` sont générés.
