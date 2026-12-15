---
type: "Specification"
title: "Taxonomie grammaticale (x-term)"
description: "Le vocabulaire contrôlé des faits grammaticaux : un id canonique par notion, avec les noms que chaque source lui donne."
generated:
  by: process:scripts/adoc-cli.mjs
  at: "2026-12-14T21:48:34Z"
status: "draft"
sources:
  - id: youssouf
    resource: /corpus/cours/youssouf/
    title: "Cours de Dioula (Youssouf DIARRASSOUBA)"
  - id: julakankaran
    resource: /corpus/cours/julakankaran/julakankaran.md
    title: "Julakan Karan"
  - id: kodi
    resource: /corpus/cours/kodi/kodi.md
    title: "Kódì 2022 (notes)"
  - id: bambara_manual
    resource: /corpus/cours/bambara_manual/bambara-manual.md
    title: "Introductory Bambara Course (Peace Corps)"
tags: ["grammaire", "dioula", "bambara", "taxonomie", "x-term"]
x-category: ["Language"]
x-lang: "fr"
---

# Taxonomie grammaticale (x-term)

> Version 0.1.0 — **draft**.

Document vivant. Les ids et les alias sont un BROUILLON : corrigez-les ici, jamais dans les sources de cours. Le générateur (scripts/gen-grammar-taxonomy.mjs) en produit mkb/reference/grammar-taxonomy.md, et cours_convert.mjs lira ce fichier pour poser x-term sur une section. Un id nomme une NOTION PÉDAGOGIQUE, pas forcément un mot : le mandingue n'a pas de verbe « être » ni « avoir », donc verb-be / verb-have nomment les deux leçons que les sources construisent avec des copules et des postpositions.

**65 notions**, chacune un concept : [reference/grammar/](grammar/index.md).

| id | parent | libellé | alias |
| --- | --- | --- | --- |
| [`phonology-vowels`](grammar/phonology-vowels.md) | — | Voyelles | Voyelles du dioula · LES VOYELLES ORALES ET LEURS CORRESPONDANTES NASALES · voyelles orales · voyelles nasales |
| [`phonology-consonants`](grammar/phonology-consonants.md) | — | Consonnes | Consonnes du Jula · Certaines consonnes présentent des difficultés |
| [`tone`](grammar/tone.md) | — | Tons | Tons du Jula · Ton ponctuel · Ton modulé · langue à tons |
| [`elision`](grammar/elision.md) | — | Élision | élision · Deux règles régissent l’élision |
| [`verb-be`](grammar/verb-be.md) | — | Le verbe « être » (concept) | verbe être · verbe « être » · les emplois contextuels du verbe « être » · L’énoncé nominal · Système de conjugaison |
| [`verb-be-locative`](grammar/verb-be-locative.md) | `verb-be` | être — localisation | LOCALISATION · bɛ/tɛ (copules) · copules reliant deux noms · mùso bé yàn |
| [`verb-be-identity`](grammar/verb-be-identity.md) | `verb-be` | être — identité / présentation | LA PRESENTATION · yé…yé · ye… ye · mùso ló · mùso tɛ́ · identité |
| [`verb-be-qualitative`](grammar/verb-be-qualitative.md) | `verb-be` | être — qualificatif | QUALIFICATIF · ka/man + adjectif · énoncé adjectival |
| [`verb-have`](grammar/verb-have.md) | — | Le verbe « avoir » (concept) | verbe avoir · verbe AVOIR · Possessive Fɛ |
| [`verb-have-possession`](grammar/verb-have-possession.md) | `verb-have` | avoir — possession | Posséder des biens matériels · Bɛ…..bolo · bɛ…bolo |
| [`verb-have-state`](grammar/verb-have-state.md) | `verb-have` | avoir — état / sensation | sentiments, des envies ou des sensations · bɛ…la · tɛ́… la |
| [`noun-plural`](grammar/noun-plural.md) | — | Pluriel | la marque –w · marque du pluriel |
| [`noun-composition`](grammar/noun-composition.md) | — | Composition nominale | La composition · noms composés · kò (affaire) · Mots composés · procédés de désignation |
| [`noun-demonstrative`](grammar/noun-demonstrative.md) | — | Démonstratifs | Les démonstratifs · nin (démonstratif) · The demonstrative adjective nin |
| [`noun-articles`](grammar/noun-articles.md) | — | Articles | Les articles |
| [`noun-determiners`](grammar/noun-determiners.md) | — | Déterminants du nom | Les déterminants du nom |
| [`noun-adjectives`](grammar/noun-adjectives.md) | — | Adjectifs | Les adjectifs · syntagme adjectival |
| [`noun-qualifiers`](grammar/noun-qualifiers.md) | — | Qualifiants | éléments qualifiants · dɔ́ɔnin · fítini · bèlebele |
| [`noun-participials`](grammar/noun-participials.md) | — | Participes | les participes · -len · -tɔ · -ta · syntagme participial |
| [`noun-nominalization`](grammar/noun-nominalization.md) | — | Nominalisation | Le processus de nominalisation · The action noun · -li/-ni |
| [`noun-agent-suffixes`](grammar/noun-agent-suffixes.md) | — | Suffixes d'agent | suffixes « baga » et « la » · -baga · -la (suffixe d’agent) |
| [`noun-diminutive-augmentative`](grammar/noun-diminutive-augmentative.md) | — | Augmentatif / diminutif | -ba · -nin · augmentatif · diminutif |
| [`noun-abstract`](grammar/noun-abstract.md) | — | Suffixe d'abstrait | -ya · le suffixe de l’abstrait · suffixe d’abstrait |
| [`noun-ordinals`](grammar/noun-ordinals.md) | — | Ordinaux | Les ordinaux · -nan · suffixe des ordinaux |
| [`noun-numbers`](grammar/noun-numbers.md) | — | Nombres | Les nombres · Le système de calcul · LES CHIFFRES ET LES NOMBRES · Jatebɔ |
| [`noun-sexed-compounds`](grammar/noun-sexed-compounds.md) | — | Composés sexués | composés sexués · cɛ et mùso |
| [`possession-alienable`](grammar/possession-alienable.md) | — | Possession aliénable | La possession aliénable · syntagme complétif aliénable · THE POSSESSIVE CASE · Possessive Fɛ |
| [`possession-inalienable`](grammar/possession-inalienable.md) | — | Possession inaliénable | La possession inaliénable · compléments du nom |
| [`complement-nominal`](grammar/complement-nominal.md) | — | Compléments du nom | Les compléments du nom · tá (connectif) · syntagme complétif |
| [`pronouns`](grammar/pronouns.md) | — | Pronoms | Les pronoms · Le système pronominal |
| [`pronouns-reflexive`](grammar/pronouns-reflexive.md) | — | Pronom réfléchi | Le pronom réfléchi · pronom réfléchi |
| [`pronouns-relative`](grammar/pronouns-relative.md) | — | Pronom relatif | pronom relatif · min (pronom relatif) · Les pronoms relatifs |
| [`verb-transitive`](grammar/verb-transitive.md) | — | Verbes transitifs | les verbes transitifs |
| [`verb-intransitive`](grammar/verb-intransitive.md) | — | Verbes intransitifs | les verbes intransitifs |
| [`verb-mixed`](grammar/verb-mixed.md) | — | Verbes mixtes | les verbes mixtes |
| [`verb-reflexive`](grammar/verb-reflexive.md) | — | Verbes réfléchis | Reflexive verbs |
| [`copula`](grammar/copula.md) | — | Copules | les quatre copules · copules · marques de conjugaison |
| [`tense-present`](grammar/tense-present.md) | — | Présent | THE PRESENT TENSE · présent |
| [`tense-progressive`](grammar/tense-progressive.md) | — | Progressif | Le progressif · présent progressif |
| [`tense-past`](grammar/tense-past.md) | — | Accompli (passé) | L’ACCOMPLI · LE PASSE · THE PAST DEFINITE · l’accompli |
| [`tense-imperfect`](grammar/tense-imperfect.md) | — | Imparfait | L’imparfait · THE IMPERFECT TENSE · Tun bε · tun |
| [`tense-future`](grammar/tense-future.md) | — | Futur | THE FUTURE TENSE · bɛna · bé nà · tɛ́ nà |
| [`tense-habitual`](grammar/tense-habitual.md) | — | Habituel | L’habituel · THE HABIT OF DOING SOMETHING · ka deli ka |
| [`tense-conditional`](grammar/tense-conditional.md) | — | Conditionnel | THE CONDITIONAL TENSE · with ni |
| [`tense-hypothetical`](grammar/tense-hypothetical.md) | — | Futur hypothétique | THE HYPOTHETICAL FUTURE · mana |
| [`aspect-eventual`](grammar/aspect-eventual.md) | — | Éventuel | L’éventuel · éventuel |
| [`aspect-inactual`](grammar/aspect-inactual.md) | — | Inactualité | inactualité · marque d’inactualité |
| [`imperative`](grammar/imperative.md) | — | Impératif | L’Impératif · The Imperative · impératif |
| [`prohibitive`](grammar/prohibitive.md) | — | Prohibitif | kàna · prohibitif · impératif négatif |
| [`passive`](grammar/passive.md) | — | Voix passive | THE PASSIVE VOICE · la voix passive · voix passive |
| [`verb-derivation`](grammar/verb-derivation.md) | — | Dérivation verbale | dérivations verbales · préfixation de lá- · redoublement |
| [`verb-serial`](grammar/verb-serial.md) | — | Connectif verbal (kà) | kà (connectif) · ka auxiliary · connectif verbal |
| [`interrogative`](grammar/interrogative.md) | — | Interrogation | Les interrogatifs · marquer l’interrogation · mots interrogatifs |
| [`negation`](grammar/negation.md) | — | Négation | négation · tɛ |
| [`relative-clause`](grammar/relative-clause.md) | — | Relative | Les pronoms relatifs · proposition relative |
| [`subordination`](grammar/subordination.md) | — | Subordination | Phrases complexes · ní · fó · construction des phrases complexes |
| [`reported-speech`](grammar/reported-speech.md) | — | Discours rapporté | LE DISCOURS REPORTE · discours reporté |
| [`coordination`](grammar/coordination.md) | — | Coordination | ní (et) · nkà (mais) · coordination |
| [`comparative-superiority`](grammar/comparative-superiority.md) | — | Comparatif de supériorité | LES COMPARATIFS DE SUPERIORITE · Comparative construction |
| [`comparative-equality`](grammar/comparative-equality.md) | — | Comparatif d'égalité | LES COMPARATIFS D’EGALITE |
| [`circumstantials-location`](grammar/circumstantials-location.md) | — | Circonstants de lieu | Les circonstants de lieu |
| [`circumstantials-time`](grammar/circumstantials-time.md) | — | Circonstants de temps | Les circonstants de temps |
| [`postpositions`](grammar/postpositions.md) | — | Postpositions | les postpositions · postpositions formelles · postpositions lexicales |
| [`phrasal-particles`](grammar/phrasal-particles.md) | — | Particules phrastiques | particules phrastiques · dɛ́ · kɛ́ · wà |
| [`emphasis`](grammar/emphasis.md) | — | Emphase | THE EMPHATIC SA · éléments emphatiques · drɔ́n · fána · yɛ̀rɛ · kɔ̀ni |

## Définitions

### `phonology-vowels`

Les voyelles orales et nasales du dioula.

Alias : « Voyelles du dioula », « LES VOYELLES ORALES ET LEURS CORRESPONDANTES NASALES », « voyelles orales », « voyelles nasales ».

### `phonology-consonants`

Les consonnes et leurs difficultés pour un francophone.

Alias : « Consonnes du Jula », « Certaines consonnes présentent des difficultés ».

### `tone`

Le dioula est une langue à tons (haut, bas, modulé).

Alias : « Tons du Jula », « Ton ponctuel », « Ton modulé », « langue à tons ».

### `elision`

La rencontre de deux voyelles produit une élision.

Alias : « élision », « Deux règles régissent l’élision ».

### `verb-be`

Le « verbe être » n'existe pas en dioula ; le concept est rendu par des copules et des constructions selon le contexte. Nomme la leçon, pas un mot.

Alias : « verbe être », « verbe « être » », « les emplois contextuels du verbe « être » », « L’énoncé nominal », « Système de conjugaison ».

### `verb-be-locative`

bɛ / tɛ situent dans un lieu ou un état.

Alias : « LOCALISATION », « bɛ/tɛ (copules) », « copules reliant deux noms », « mùso bé yàn ».

### `verb-be-identity`

lò / tɛ́ et la forme discontinue yé…yé / tɛ…yé identifient.

Alias : « LA PRESENTATION », « yé…yé », « ye… ye », « mùso ló », « mùso tɛ́ », « identité ».

### `verb-be-qualitative`

ka / man relient un sujet à un adjectif (état, qualité).

Alias : « QUALIFICATIF », « ka/man + adjectif », « énoncé adjectival ».

### `verb-have`

Le « verbe avoir » n'existe pas en dioula ; possession et états sont rendus par bɛ…bolo et bɛ…la.

Alias : « verbe avoir », « verbe AVOIR », « Possessive Fɛ ».

### `verb-have-possession`

bɛ … bolo : posséder un bien, un objet.

Alias : « Posséder des biens matériels », « Bɛ…..bolo », « bɛ…bolo ».

### `verb-have-state`

bɛ … la : avoir faim, froid, sommeil, etc.

Alias : « sentiments, des envies ou des sensations », « bɛ…la », « tɛ́… la ».

### `noun-plural`

La marque –w, suffixée au nom ou au syntagme.

Alias : « la marque –w », « marque du pluriel ».

### `noun-composition`

Formation des noms composés et leur schéma tonal.

Alias : « La composition », « noms composés », « kò (affaire) », « Mots composés », « procédés de désignation ».

### `noun-demonstrative`

nìn (ce, cette) et ses formes.

Alias : « Les démonstratifs », « nin (démonstratif) », « The demonstrative adjective nin ».

### `noun-articles`

Les articles du nom.

Alias : « Les articles ».

### `noun-determiners`

Les déterminants du nom en dioula.

Alias : « Les déterminants du nom ».

### `noun-adjectives`

Le syntagme adjectival et la suffixation -man.

Alias : « Les adjectifs », « syntagme adjectival ».

### `noun-qualifiers`

Éléments qualifiants postposés au nom.

Alias : « éléments qualifiants », « dɔ́ɔnin », « fítini », « bèlebele ».

### `noun-participials`

Les participes -len, -tɔ, -ta et le syntagme participial.

Alias : « les participes », « -len », « -tɔ », « -ta », « syntagme participial ».

### `noun-nominalization`

Un verbe se nominalise par -li / -ni.

Alias : « Le processus de nominalisation », « The action noun », « -li/-ni ».

### `noun-agent-suffixes`

-baga (agent de circonstance) et -la (agent par métier).

Alias : « suffixes « baga » et « la » », « -baga », « -la (suffixe d’agent) ».

### `noun-diminutive-augmentative`

-ba (grand) et -nin (petit).

Alias : « -ba », « -nin », « augmentatif », « diminutif ».

### `noun-abstract`

-ya forme le concept abstrait.

Alias : « -ya », « le suffixe de l’abstrait », « suffixe d’abstrait ».

### `noun-ordinals`

Les ordinaux par le suffixe -nan.

Alias : « Les ordinaux », « -nan », « suffixe des ordinaux ».

### `noun-numbers`

Le système de calcul, grands chiffres et sommes d'argent.

Alias : « Les nombres », « Le système de calcul », « LES CHIFFRES ET LES NOMBRES », « Jatebɔ ».

### `noun-sexed-compounds`

cɛ / mùso forment des composés de sexe.

Alias : « composés sexués », « cɛ et mùso ».

### `possession-alienable`

Possession de biens : marquée par ya (dioula de Côte d'Ivoire) ou tá.

Alias : « La possession aliénable », « syntagme complétif aliénable », « THE POSSESSIVE CASE », « Possessive Fɛ ».

### `possession-inalienable`

Liens, parties du corps, appartenance : sans marque.

Alias : « La possession inaliénable », « compléments du nom ».

### `complement-nominal`

Le connectif tá relie deux termes (relation aliénable).

Alias : « Les compléments du nom », « tá (connectif) », « syntagme complétif ».

### `pronouns`

Le système pronominal.

Alias : « Les pronoms », « Le système pronominal ».

### `pronouns-reflexive`

Le pronom réfléchi.

Alias : « Le pronom réfléchi », « pronom réfléchi ».

### `pronouns-relative`

mín, pronom relatif (à ne pas confondre avec l'interrogatif).

Alias : « pronom relatif », « min (pronom relatif) », « Les pronoms relatifs ».

### `verb-transitive`

Verbes acceptant un objet.

Alias : « les verbes transitifs ».

### `verb-intransitive`

Verbes sans objet.

Alias : « les verbes intransitifs ».

### `verb-mixed`

Verbes transitifs et intransitifs selon l'emploi.

Alias : « les verbes mixtes ».

### `verb-reflexive`

Reflexive verbs.

Alias : « Reflexive verbs ».

### `copula`

Les quatre marques/copules de conjugaison (bɛ, tɛ, yé…yé, ka) ; -la est un suffixe.

Alias : « les quatre copules », « copules », « marques de conjugaison ».

### `tense-present`

Le présent.

Alias : « THE PRESENT TENSE », « présent ».

### `tense-progressive`

Le présent progressif (action en cours).

Alias : « Le progressif », « présent progressif ».

### `tense-past`

L'accompli / le passé défini.

Alias : « L’ACCOMPLI », « LE PASSE », « THE PAST DEFINITE », « l’accompli ».

### `tense-imperfect`

L'imparfait et ses dérivés, marqués par tun.

Alias : « L’imparfait », « THE IMPERFECT TENSE », « Tun bε », « tun ».

### `tense-future`

Le futur, affirmatif (bé nà / bɛna) et négatif (tɛ́ nà).

Alias : « THE FUTURE TENSE », « bɛna », « bé nà », « tɛ́ nà ».

### `tense-habitual`

L'habituel (action répétée).

Alias : « L’habituel », « THE HABIT OF DOING SOMETHING », « ka deli ka ».

### `tense-conditional`

Le conditionnel, avec ni.

Alias : « THE CONDITIONAL TENSE », « with ni ».

### `tense-hypothetical`

Le futur hypothétique, avec mana.

Alias : « THE HYPOTHETICAL FUTURE », « mana ».

### `aspect-eventual`

L'éventuel.

Alias : « L’éventuel », « éventuel ».

### `aspect-inactual`

tun marque l'inactualité (passé ou futur, mode inactuel).

Alias : « inactualité », « marque d’inactualité ».

### `imperative`

L'impératif.

Alias : « L’Impératif », « The Imperative », « impératif ».

### `prohibitive`

L'impératif négatif (kàna).

Alias : « kàna », « prohibitif », « impératif négatif ».

### `passive`

Un verbe transitif sans objet est à la voix passive.

Alias : « THE PASSIVE VOICE », « la voix passive », « voix passive ».

### `verb-derivation`

Préfixation de lá- (factive) et redoublement (répétition, intensité).

Alias : « dérivations verbales », « préfixation de lá- », « redoublement ».

### `verb-serial`

kà coordonne deux énoncés de même sujet.

Alias : « kà (connectif) », « ka auxiliary », « connectif verbal ».

### `interrogative`

Les trois façons de marquer l'interrogation (wà, mot interrogatif, intonation).

Alias : « Les interrogatifs », « marquer l’interrogation », « mots interrogatifs ».

### `negation`

La négation.

Alias : « négation », « tɛ ».

### `relative-clause`

La proposition relative (mín).

Alias : « Les pronoms relatifs », « proposition relative ».

### `subordination`

Phrases complexes : ní, fó, mín, yɔ́rɔ mín, lón mín.

Alias : « Phrases complexes », « ní », « fó », « construction des phrases complexes ».

### `reported-speech`

Le discours reporté.

Alias : « LE DISCOURS REPORTE », « discours reporté ».

### `coordination`

ní (et) pour les nominaux ; nkà / mὲ (mais) pour les propositions.

Alias : « ní (et) », « nkà (mais) », « coordination ».

### `comparative-superiority`

Comparatif de supériorité (katimi… kan ; ni… ye).

Alias : « LES COMPARATIFS DE SUPERIORITE », « Comparative construction ».

### `comparative-equality`

Comparatif d'égalité (fila bɛɛ ; ye kelen ye).

Alias : « LES COMPARATIFS D’EGALITE ».

### `circumstantials-location`

Les circonstants de lieu.

Alias : « Les circonstants de lieu ».

### `circumstantials-time`

Les circonstants de temps.

Alias : « Les circonstants de temps ».

### `postpositions`

Postpositions formelles (lá/ná, yé, mà, fɛ̀, kàn) et lexicales.

Alias : « les postpositions », « postpositions formelles », « postpositions lexicales ».

### `phrasal-particles`

Particules qui s'appliquent à l'énoncé entier : dɛ́, kɛ́, wà.

Alias : « particules phrastiques », « dɛ́ », « kɛ́ », « wà ».

### `emphasis`

Éléments emphatiques : drɔ́n, fána, yɛ̀rɛ, kɔ̀ni ; emphatic sa.

Alias : « THE EMPHATIC SA », « éléments emphatiques », « drɔ́n », « fána », « yɛ̀rɛ », « kɔ̀ni ».
