<!-- okf-index: type=ContentIndex -->

# ⚙️ Référentiel Linguistique & Spécifications

_Index des documents normatifs : orthographe et grammaire du dioula (avec comparaisons bambara)._

Ce répertoire contient **trois spécifications** sur les règles d'écriture, la
transcription du dioula et la taxonomie grammaticale, **65 fiches de grammaire**
dans [`grammar/`](grammar/index.md), et le **playbook des attestations**. Ce ne
sont **ni des textes parallèles, ni des traductions** : ce sont des
spécifications normatives à appliquer à l'ensemble du corpus (dictionnaires,
contes, cours, proverbes, UDHR, etc.).

---

## 🗎 Documents de Référence Disponibles

> ⚠️ **Directive RAG / Agent IA :** Ces documents ont une importance critique
> pour le traitement automatique des langues (TAL). Les consulter en priorité
> pour résoudre une ambiguïté de graphie, de variante dialectale, de notation
> des tons ou de découpage des mots.

- [Guide des attestations](attestations.md) — Procédure (Playbook) : les concepts du lexique ne contiennent aucune occurrence ; retrouver les usages d’un mot dans les collections du corpus via `lexique`, et les citer par ancre.
- [Guide de Transcription Orthographique du Dioula](guide_ortho.md) — Normes universitaires et conventions de transcription du dioula : alphabet officiel, voyelles, tons, syllabes.
- [Le Noyau du Code Orthographique du Dioula au Burkina Faso](code_ortho.md) — Décrets historiques de codification (1974), matrice de l'alphabet standardisé et règles de compacité tonale.
- [Taxonomie grammaticale (x-term)](grammar-taxonomy.md) — Spécification : le vocabulaire contrôlé des faits grammaticaux (un id canonique par notion) et les noms que chaque source lui donne ; la surface de correction unique pour `x-term`. **Brouillon.**

### Contenu du Guide de Transcription (`guide_ortho.md`)

> - Conventions de notation et glossaire des abréviations.
> - Alphabet officiel du dioula (28 lettres) et règles d'usage des majuscules.
> - Système vocalique : longueur distinctive, nasalité, harmonisation.
> - Structure syllabique, groupes de consonnes et restitution de voyelle.
> - Système des tons : non-représentation courante et exceptions.
> - Comparaisons ponctuelles avec le bambara (consonnes prénasalisées).

### Contenu du Code Orthographique (`code_ortho.md`)

> - Genèse et analyse critique des principes orthographiques du dioula du
>   Burkina Faso (DBF).
> - Alphabet du DBF, écarts pratiques et règles de transcription.
> - Lexique de base et règles de compacité tonale issues du code de 1974.

---

## 🧭 Usage par les agents IA

> - **Résolution de graphie :** vérifier ici la forme officielle d'un mot avant de
>   conclure qu'une variante trouvée dans un texte est une faute.
> - **Variantes dialectales :** le guide signale les écarts dioula/bambara ; ne pas
>   les normaliser sans le mentionner.
> - **Recherche tolérante :** les correspondances clavier (`ɛ`, `ɔ`, `ɲ`, `ŋ`) sont
>   définies dans [`../orthography.md`](../orthography.md) ; ce répertoire décrit la
>   norme, pas les règles de requête.
> - **Citation :** ces documents ne contiennent pas d'exemples parallèles. Pour un
>   exemple dyu/fr, chercher dans `corpus/contes/`, `corpus/syllabaire/`,
>   `corpus/proverbs/`, `corpus/verses/` ou `corpus/udhr/`.

---

## 🔗 Relations Structurelles

> - **Retour à l'index racine :** [Index Principal du Dépôt](../index.md)
> - **Registre des langues :** [Codes ISO et noms des langues](../languages.md)
> - **Registre orthographique (requêtes) :** [Normalisation à la recherche](../orthography.md)
> - **Application pédagogique :** [Module de Cours Dioula (Youssouf)](../corpus/cours/youssouf/index.md)
