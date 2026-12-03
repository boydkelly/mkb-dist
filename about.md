---
type: BundleOverview
title: 'À propos du Manding Knowledge Bundle (MKB)'
description: "Vue d'ensemble du bundle OKF : contenu, structure, langues, pipeline de génération, conventions d'index et surfaces de requête."
tags: [overview, okf, manding]
---

# À propos du Manding Knowledge Bundle

Le MKB est un bundle de connaissances au format **OKF v0.3** consacré aux
langues mandingues, principalement le dioula (`dyu`) et le bambara (`bm`), avec
le français (`fr`) comme langue de description et de traduction et l'anglais
(`en`) présent dans la UDHR. Il rassemble des dictionnaires, des textes
parallèles, des proverbes, des versets, des cours, un syllabaire et des
références normatives, dans un ensemble navigable par des humains et des
agents.

## Contenu du bundle

| Section                                            | Contenu                                                                                                                                                                                           | Volume                                     |
| :------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | :----------------------------------------- |
| [`dictionaries/`](dictionaries/index.md)           | Cinq dictionnaires compilés depuis des sources XDXF : `bamadaba`, `youssouf`, `coulibaly`, `sante`, `personal`. Les entrées sont des titres `### vedette` suivis de la glose et d'exemples dyu/fr. | 5 lexiques, environ 17 000 entrées         |
| [`dictionaries/lexique/`](dictionaries/lexique/) | Un concept par forme écrite repliée, tous dictionnaires confondus.                                                                                                                         | ~11 200 formes                             |
| [`sources/contes/`](sources/contes/other/)       | Collections de contes traditionnels en dioula et en français, appariés fichier par fichier.                                                                                                        | 24 histoires, 48 fichiers dyu/fr           |
| [`sources/cours/`](sources/cours/index.md)         | Fiches pédagogiques en cinq modules (`julakankaran`, `kodi`, `kodi_additif`, `soumahoro`, `youssouf`) : leçons, séances, études de texte, lexiques.                                                | plus de 80 fiches                          |
| [`sources/syllabaire/`](sources/syllabaire/dyu/syllabaire.md) | Syllabaire de lecture en dioula (`Karan N`) avec traduction française (`Leçon N`), aligné par ancres `segment-NN`.                                                                               | 41 leçons (1–20 puis 22–42, sans leçon 21) |
| [`sources/proverbs/`](sources/proverbs/proverbs.md)   | Proverbes dioula avec traduction et explication en français, dans un fichier unique.                                                                                                               | 692 proverbes                              |
| [`sources/verses/`](sources/verses/verses-22.md)       | Versets bibliques en dioula avec correspondance française, dans un fichier unique.                                                                                                                 | 303 versets                                |
| [`sources/udhr/`](sources/udhr/index.md)           | Déclaration universelle des droits de l'homme en trois langues (`fr`, `bm`, `dyu`), alignée article par article.                                                                                   | 31 sections alignées 1:1                   |
| [`sources/rfi/`](sources/rfi/)             | Titres RFI en bambara classés par date, avec traductions automatiques en français et en anglais. Les traductions sont générées par machine et non fiables.                                         | un fichier par jour                        |
| [`reference/`](reference/index.md)                 | Deux spécifications normatives : le guide de transcription orthographique du dioula et le noyau du Code orthographique du Burkina Faso (1974).                                                     | 2 documents                                |

Les sources vivent sous [`sources/`](sources), les dictionnaires sous
[`dictionaries/`](dictionaries), et `reference/` reste à la racine parce qu'il
est normatif plutôt que linguistique.

Les registres transversaux sont des concepts isolés à la racine du bundle :

- [`languages.md`](languages.md) — codes ISO (`dyu`, `bm`, `fr`, `en`) et noms
  français et locaux.
- [`orthography.md`](orthography.md) — correspondances clavier et expansions de
  requête (`ɛ`, `ɔ`, `ɲ`, `ŋ`, `gb`/`gw`).
- [`AGENTS.md`](AGENTS.md) — pipeline de recherche destiné aux agents
  (`text-mcp` / `location-mcp`, recherche transversale, règles de citation).

## Langues et orthographe

La **langue de requête** est toujours le dioula (`dyu`) ou le bambara (`bm`) ;
le français sert de langue d'affichage, de description et de traduction. Avant
toute recherche, appliquer les règles de [`orthography.md`](orthography.md) :
certaines variantes clavier (`e` pour `ɛ`, `o` pour `ɔ`, `ny` pour `ɲ`) sont des
expansions à rechercher en parallèle, d'autres (`è` pour `ɛ`, `ò` pour `ɔ`,
`ng` pour `ŋ`) sont des remplacements sûrs. Les codes et les noms de langues
sont définis dans [`languages.md`](languages.md).

## Alignement des textes parallèles

Les corpus parallèles (`sources/contes/`, `sources/syllabaire/`, `sources/udhr/`) utilisent des ancres
de segment : `{#segment-NN}` dans les titres, `[segment-NN]` dans le corps, ou
des identifiants de conte pour les récits non encore segmentés. Un passage n'est
cité comme parallèle que lorsque les deux fichiers portent la même ancre ; sinon
il s'agit d'une correspondance éditoriale, pas d'un alignement mot à mot.
L'alignement des contes est encore en cours de consolidation.

## Pipeline de génération et provenance

Le bundle est un **produit généré**. Les sources canoniques se trouvent dans le
répertoire `ssot/` du dépôt d'orchestration : AsciiDoc, XHTML, XML, Markdown,
JSON, PDF et TSV. Les scripts de `scripts/` et les recettes du `Justfile`
convertissent ces sources vers `mkb/` (ce bundle OKF), ainsi que vers les vaults
Logseq et Obsidian et les index JSON consommés par les CLI et serveurs MCP.

Conséquences pour les contributeurs :

- Ne pas corriger le contenu d'une section directement dans `mkb/` : modifier la
  source correspondante dans `ssot/`, puis relancer la recette de la section.
- `index.md` est **optionnel** en OKF et ce bundle n'en génère plus : la
  découverte se fait par les répertoires et le `type:` de chaque concept. Les
  huit `index.md` restants sont rédigés à la main (racine, dictionnaires,
  référence, cours, UDHR).
- Le rendu est déterministe : à contenu inchangé, une régénération produit un
  fichier identique.

Chaque section conserve sa provenance : les dictionnaires viennent de sources
XDXF, la UDHR de traductions alignées, les cours de transcriptions de séances,
les contes de sources `.adoc`. Les traductions RFI sont produites par des
modèles automatiques et doivent être traitées comme indicatives.

## Conventions d'index OKF

Le bundle suit OKF v0.3 pour les fichiers d'index :

- L'`index.md` racine est le seul à porter un en-tête YAML : `okf_version`,
  `title`, `description` et des clés d'extension `x-`.
- Un `index.md` de sous-répertoire n'a **pas** d'en-tête YAML. Il commence par
  un commentaire de corps
  `<!-- okf-index: type=...; generator=... -->` qui donne son type et, le cas
  échéant, le script qui le produit. Ce marqueur est une convention locale lue
  par les outils Go et Python du dépôt ; OKF ne le définit pas.
- Chaque entrée d'index est un élément de liste commençant par un lien :
  `- [Titre](chemin) — description`. Un même fichier n'est listé qu'une fois
  par liste.
- Les notes, instructions et relations qui ne sont pas des entrées d'index sont
  placées dans des citations en bloc (`>`), pas dans des listes de premier
  niveau.

## Surfaces de requête

Deux philosophies de recherche coexistent volontairement, sans être fusionnées :

| Philosophie  | Serveur MCP / outil            | CLI              | Retour                                                       |
| :----------- | :----------------------------- | :--------------- | :----------------------------------------------------------- |
| **text**     | `text-mcp` → `lookup_word`     | `text-query`     | définitions et exemples extraits, texte complet              |
| **location** | `location-mcp` → `locate_word` | `location-query` | pointeurs seulement : fichier source et ligne, sans le texte |

Les deux acceptent `--sources a,b,c` ; `dicts` est toujours inclus et recherché
en premier. Par défaut, seule la section `dicts` est interrogée. Utiliser
`text` pour une réponse autonome et `location` lorsque le contexte doit rester
petit et que l'appelant ouvrira lui-même le fichier référencé.

Les résultats bruts sont affichés avant toute synthèse. Une synthèse ne doit
jamais inventer de définition ni d'exemple absent du corpus ; elle cite le
fichier et la ligne quand c'est possible.

## Limites et fiabilité

- Les traductions RFI en français et en anglais sont générées par machine et
  peuvent être erronées ; les titres bambara font foi.
- L'alignement par segment des contes n'est pas garanti partout.
- Le syllabaire saute la leçon 21, absente des deux sources ; la numérotation
  n'a pas été modifiée.
- Les dictionnaires sont des conversions de sources XDXF : la mise en forme peut
  différer de l'original, mais les gloses proviennent du corpus.
- `reference/` est normatif pour l'orthographe et la transcription ; le reste du
  bundle est descriptif.

## Par où commencer

- Chercher un mot : [`dictionaries/index.md`](dictionaries/index.md), puis les exemples dans
  les sections parallèles.
- Comprendre les règles de recherche et de citation : [`AGENTS.md`](AGENTS.md).
- Vérifier une graphie : [`orthography.md`](orthography.md) et
  [`reference/`](reference/index.md).
- Parcourir les textes : [`sources/contes/`](sources/contes/other/),
  [`sources/syllabaire/`](sources/syllabaire/dyu/syllabaire.md), [`sources/udhr/`](sources/udhr/index.md),
  [`sources/proverbs/`](sources/proverbs/proverbs.md), [`sources/verses/`](sources/verses/verses-22.md).
- Suivre l'actualité en bambara : [`sources/rfi/`](sources/rfi/).
