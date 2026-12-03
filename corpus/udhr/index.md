<!-- okf-index: type=ParallelFileIndex -->

# Alignement Multilingue — UDHR

_Matrice d'alignement multilingue phrase par phrase de la UDHR._

Cette section contient la Déclaration Universelle des Droits de l'Homme traduite de manière strictement parallèle. Les fichiers partagent la même structure exacte de titres, de sous-titres et d'articles (`## Préambule`, `## Article premier / Baabu jɔnna`, `## Article 2 / Baabu 2 nan`). Chaque langue a son propre répertoire et son fichier `udhr.md`.

## Documents du Corpus

- [Version française (fr)](fr/udhr.md) — Texte intégral en français.
- [Version anglaise (en)](en/udhr.md) — Texte intégral en anglais.
- [Version bambara (bm)](bm/udhr.md) — Texte intégral en bambara.
- [Version dioula (dyu)](dyu/udhr.md) — Texte intégral en dioula.

## Lacunes de la source

La version bambara comporte un passage que le fichier des Nations Unies
lui-même laisse vide : **`Sariyasen 16n` (Article 16), point 3**, rendu comme
`3. [missing]`. Ce n'est pas une perte d'extraction : la liste garde ses trois
points et le troisième n'a pas de texte. Ne pas le compléter, ne pas le traduire
depuis le français — la lacune est dans la source, et `x-missing: [udhr-16]` dans
`bm/udhr.md` la rend adressable.

La même lacune existe dans `udhr_bam.xml` (bambara du Mali, `bam`) : le corpus ne
retient que `bm`/`dyu`/`fr`/`en`, donc elle n'apparaît qu'une fois ici.

## Instructions pour l'Agent (AI Prompt Injection)

> - Ces documents possèdent une correspondance stricte de structure **1:1**.
> - L'**Article premier** du fichier `fr/udhr.md` correspond exactement au **Baabu jɔnna** du fichier `dyu/udhr.md`.
> - Si l'utilisateur demande une analyse comparative ou une traduction d'un concept juridique (ex: "esprit de fraternité" vs "bádenya"), ouvrez simultanément les sections correspondantes des fichiers concernés pour cartographier le glissement sémantique entre le français, l'anglais, le dioula et le bambara.
