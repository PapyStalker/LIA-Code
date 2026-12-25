# LIA-Code v1.0.2 : Spécification Formelle

## Algèbre de Raisonnement

**Luc Chevry**
**Version 1.0.2 du 24 décembre 2026** (base : v1.0.1 déposée, Rev6Finale du 14 décembre 2026, e-Soleau INPI DSO2026050649, sha256 28f8385eb770…)
**© 2025-2026 Luc Chevry. Spécification publiée sous licence CC BY-NC 4.0. Usage commercial : sur accord de Luc Chevry.**

> **LIA-Code est construit sur la logique intuitionniste.** Un énoncé n'est tenu que s'il est construit ; ce qui n'est pas construit est non établi, jamais faux ; une réfutation est elle aussi une construction, écrite du point de vue de l'autre acteur.
>
> LIA-Code n'a ni tiers exclu, ni élimination de la double négation, ni preuve par l'absurde, ni opérateur NOT. Quand la preuve et la réfutation tiennent ensemble, le raisonnement atteint l'absurde et n'en tire rien : c'est la Surprise. Toute explication de cette spécification reste dans ce cadre.

> **Statut de la v1.0.2 (24/12/2026).** Version publiée. Un Livre `lia: "1.0.2"` est écrit et jugé selon ce texte ; un Livre `lia: "1.0.1"` reste jugé selon la v1.0.1 (§1bis). Les changements par rapport à la v1.0.1 sont au §0, avec leur provenance ; le corps, du §1 aux annexes, ne porte que les règles.

---

## Table des Matières

0. Changements v1.0.2 *(nouveau)*
1. Objet et Portée
1bis. Version déclarée et conversion
2. Principes Fondateurs (P0-P6)
2bis. Doctrine Transverse (rejouabilité, anti-platisme, triple-publication)
3. Lexique Complet (25 éléments)
4. Grammaire Formelle (EBNF) (+ §4.5 Grammaire des Contraintes, ambiguïté `X = Y` ; §4.7 Règles statiques)
5. Sémantique Opérationnelle (+ MetaContext ; §5.5-§5.11 aiguillage, terminaison, labels, Livres, Working Set)
5bis. Unité de Raisonnement, Worker, Globule, Assemblage
6. Le Shump, Synapse Inter-Globule
7. Algèbre de Raisonnement, Opérateurs de Composition et de Relation
7.8. Lois structurelles
7.9. Fondations Dérivées : types, conditionnel, Stay, frugalité
8. DCIA v2, Modèle de Raisonnement
9. Pipeline LSI v2.1, Exemple Canonique
10. Format Manifeste .lia
10bis. CONSTRUCTS (cadre P1-safe, {Doubt}, masque thermique, {Guess}, `@I{…}`, {Dunn}, Constructs Digg/Fly, {Within})
11. Système de Contraintes (EBNF)
12. Points Stabilisés
Annexe C. Table de Dérivation (preuve de clôture)
Annexe D. Glossaire des sigles
Annexe E. Schémas *(non normative)*
13. Historique et Filiation (+ §13.5 provenance de la v1.0.1, §13.6 changements de la v1.0.1)
14. Applications Sécurité *(renvoi, hors périmètre formel)*
15. Event-Driven Manifests *(renvoi, hors périmètre formel)*
15bis. Document compilateur *(renvoi, hors spec)*
16. Documents Liés
17. Propriété Intellectuelle *(renvoi)*
18. Constitution ADN *(renvoi, hors périmètre formel)*
19. CONTI-0, Effecteur Ring 0 *(renvoi, hors périmètre formel)*
Annexes historiques (non normatives) : Annexe A, Réservoir : Pistes Ouvertes sous P1 (v0.9.6) ; Annexe B, Grammaire A4/A5 : de v0.9.7 (ouvert) à v0.9.8 (clos)

> **Note de périmètre (v0.9.1, complétée en v1.0.1).** Cette spécification est purement formelle : elle définit le langage (lexique, grammaire, sémantique) et sa couche d'exécution (le Manifeste). Les applications (sécurité, gouvernance, effecteur matériel), l'historique de conception, la propriété intellectuelle et les exemples de session (Classroom) sont renvoyés à leurs documents respectifs ou au préprint.
>
> Les descriptions d'outils (vérificateur, convertisseur, re-certification) sont dans la note d'outillage ; la provenance des changements (décisions, blocs Phoenix, dates) figure seulement dans la table §0 et au §13 ; les Annexes A et B, historiques et non normatives, sont placées après le §19. Une équation LIA-Code et son Manifeste se comprennent sans eux.
>
> **Phoenix.** Phoenix est une base de connaissance fondée sur les principes de la BlockChain. Ce qui y entre est **gravé** dans un **bloc** numéroté (`#3467`), chaîné au précédent par son empreinte et jamais réécrit : un bloc se corrige par un bloc suivant qui l'amende, et les deux restent lisibles.
>
> Phoenix sert à deux choses dans ce document. (1) **Provenance** : les décisions de Yoda sur le langage y sont gravées, une par bloc, dans le projet LIA-Code ; la table §0 et le §13 citent ces numéros pour qu'on retrouve d'où vient chaque règle. (2) **Savoir d'un Agent** : chaque Agent a sa **Base Phoenix**, où il grave le savoir confirmé et qu'il consulte en premier quand un savoir lui manque (voie **Phoenix**, « Phoenix d'abord », §10bis.13).
>
> Phoenix n'est pas une primitive ni un Construct : le langage ne fait que nommer cette voie, et l'outil qui la porte est hors du périmètre formel.

---

## 0. Changements v1.0.2

Une ligne par changement de la v1.0.2 par rapport à la v1.0.1 déposée. Source : blocs Phoenix (projet LIA-Code) qui portent les décisions de Yoda. Les productions EBNF de la v1.0.2 sont au §4 ; les règles statiques au §4.7. La table des changements de la v1.0.1 est au §13.6.

| # | Changement | Section | Source |
|---|---|---|---|
| 1 | Déclaration explicite, sous le titre et en §1 : LIA-Code est construit sur la logique intuitionniste | En-tête, §1 | #3105, #3106 |
| 2 | La Surprise est l'absurde intuitionniste : preuve et réfutation tenues ensemble ; de l'absurde (11), le raisonnement ne tire rien et relance (`{Within}`, `{Dunn}`) ou arrête (`{Guess}` seul) | §2bis | #3100 |
| 3 | Réécritures du texte dans le cadre intuitionniste, sans changement de règle : `Decidable` (le critère tranche), sortie hors Range = constat, branche sans sortie = non tenue, verdict de `{Guess}` = deux sorties et un repli, contrainte = condition discrète décidable, deux niveaux de comparaison, Différence `/`, absence d'un attendu non déclaré = non établie | §3.3, §5bis.3, §7.1, §7.8, §7.9.2, §10bis.3, §10bis.10, §10bis.15, §11.1, §11.3 | #3101 |
| 4 | Livre sans `lia:` : erreur de compilation ; LIA-Composer écrit `lia:` à l'enregistrement | §1bis, §4.7 | #3180, #3359 (remplace #3209) |
| 5 | Écritures nouvelles de la v1.0.2 refusées dans un Livre `lia: "1.0.1"` ; passage par le convertisseur, jamais par un changement de sens silencieux | §1bis | #3201 |
| 6 | Garde-fous : erreur dans un Livre 1.0.2, avertissement dans un Livre 1.0.1 | §1bis, §4.7 | #3074, #3174, #3233 |
| 7 | Écriture retirée qui peut changer le sens : erreur en 1.0.2 (appel long, `}[op]`, `[Constructs.Guess.X]`) ; en-tête seul d'un chapitre : avertissement | §1bis, §4.7 | #3279, #3282 |
| 8 | La complexité interne du Composer (préfixes, chemins longs, noms complets des locales) est cachée au Rédacteur du Manifeste ; aucune étape de la Linéaire n'est cachée | §2bis | #3222, #3223 |
| 9 | Deux types de données, donnés par le lieu de déclaration : Constante (Write Once Read Many, `[Constraints]`), Variable (Write Many Read Many, `[Globales]` ou locale) | §4.2, §4.7, §5.11 | #3062 |
| 10 | Une Constante s'affecte une seule fois par exécution du Livre (amendée par la ligne 101) | §5.11 | #3061, #3288 |
| 11 | Un nom ne se déclare qu'une fois dans sa portée ; une locale ne reprend pas le nom d'une Constante ou d'une Globale | §4.7, §5.11 | #3062, #3108 |
| 12 | Tout seuil comparé par un critère est une Constante | §4.5, §4.7 | #3063 |
| 13 | La trace garde la valeur exacte jugée par chaque Check et chaque affectation d'une Variable | §5.2 | #3064 |
| 14 | Deux branches d'un Fork n'écrivent pas la même Variable : chacune exporte, la Sync combine (amendée par les lignes 114 et 164) | §4.7, §7.6 | #3065 |
| 15 | Un calcul passe par un Worker déterministe ; la grammaire n'a pas d'arithmétique ; un Worker qui agit n'est permis que dans un Manifeste d'Outil | §4.4, §5bis.1 | #3066, #3264 |
| 16 | Les critères de `{Guess}`, `{Within}` et `{Dunn}` ne lisent jamais une Variable : Constante, ou texte explicite passé à l'appel (l.125) | §10bis.0 | #3067, #3467 |
| 17 | Chaque `{Guess}` crée son `$Pari` sous son nom d'instance | §10bis.10 | #3068 |
| 18 | Le critère d'un Construct porte un énoncé mesurable, distinct de l'énoncé qu'il juge (règle d'écriture) | §10bis.0 | #3055, #3292 |
| 19 | Check discret seul dont la variable comparée n'a pas de valeur au Run : RunTime Error ; dans un `{Guess}` ou un `{Within}`, une mesure absente reste non tenue (00) | §3.2, §5.2 | #3102, #3107 |
| 20 | Seuil sans valeur au Run : RunTime Error | §5.2 | #3096 |
| 21 | Une RunTime Error dans un Construct imbriqué n'est captée par aucun Construct englobant : elle arrête le Livre | §5.6 | #3234 |
| 22 | `Decidable` s'écrit une fois, dans le paragraphe `@Comparaison`, et vaut pour le couple ; le 11 de `{Within}` reste `@Incertain` ; bornes qui se chevauchent : avertissement | §10bis.15 | #3103, #3235 |
| 23 | `~` et `^` ne s'appliquent qu'à un E fini ; un E continu se maille par une ligne `Maillage : E : Procédure : pas` en `[Metrics]` ; Weierstrass retiré | §4.1, §7.5 | #3104, #3290 |
| 24 | `>> C(_)` reste écrit après `~ C` ou `^ C` ; le `_` prend la coordonnée de l'axe de l'opérateur qui le lit ; `coord_ref` est retiré du Turn | §6.4, §7.5 | #3166, #3167, #3223 |
| 25 | Far Jump : l'enfant lit ce qui a une portée Globale chez le parent, jamais ses locales ; Globale homonyme d'une Globale du parent : erreur, sauf déclaration identique | §5.9, §5.11 | #3125, #3177 |
| 26 | Linéaire de `{Within}` en bits : deux Checks sans `@SiTenu`, le masque aiguille | §5.5, §10bis.15 | #3164 |
| 27 | Fork de deux Checks à `@SiTenu` fermé par un Sync : admis, avec un avertissement qui conseille un `{Within}` | §5.5 | #3165 |
| 28 | Un Construct s'appelle nu (`{Within.A1}`) ; l'appel long est retiré (appel nu retiré : l.121) | §4.2, §10bis | #3159 |
| 29 | `$Enonce` et `$Pari` s'affectent dans l'en-tête de l'instance (amendée par la ligne 121) | §10bis.10, §10bis.15 | #3160 |
| 30 | Défaut du 11 sans paragraphe `Incertain` : jugement sur `Critere_Detail`, puis `@Detail` ou `@Portee` ; ni l'un ni l'autre : erreur (amendée par la ligne 167) | §10bis.10, §10bis.15 | #3161, #3173 |
| 31 | Worker simple = une ligne sous `[Workers]` ; Worker à corps = son seul paragraphe `[Workers.Nom]` ; les deux : erreur | §4.1, §10.2 | #3162, #3193 |
| 32 | Le mot « Seuil » est facultatif | §4.5 | #3163 |
| 33 | La Linéaire d'un Construct appelé nu s'écrit dans son instance (appel nu retiré : l.121) | §10bis.0 | #3175 |
| 34 | Les noms d'un Check se résolvent dans le Paragraphe où il est écrit ; variable ni locale ni Globale : erreur de compilation | §4.7, §5.11 | #3158, #3168 |
| 35 | Aucune locale ne traverse un Paragraphe, ni par son nom court ni par son nom complet ; seules les Globales traversent, par leur nom court | §5.11 | #3150, #3151, #3154, #3174 |
| 36 | Les préfixes de section (`Main.`, chapitre) restent internes ; le rédacteur ne les écrit pas | §4.1, §5.7 | #3182 |
| 37 | Les paragraphes propres au Main deviennent des chapitres (`[Pipeline]`, `[Globales]`, `[Constraints]`…) ; `[Hypotheses]`, `[Constructs]` et `[Workers]` sont des chapitres système | §4.1, §10.2 | #3189, #3190 |
| 38 | Un chapitre de raisonnement est déclaré par son premier paragraphe ; les chapitres système gardent leur ligne | §4.1, §4.7 | #3224 |
| 39 | `[Constructs]` s'écrit une fois ; une instance se déclare `[Guess.X]`, `[Within.X]` ou `[Dunn.X]`, ses sous-paragraphes `[X.Sous]` | §4.1, §10bis | #3220, #3221 |
| 40 | Noms réservés : chapitres système, chapitres issus du Main, `Guess`, `Within`, `Dunn` ; nom d'instance unique et distinct des noms de chapitre | §4.7 | #3151, #3190, #3220, #3221 |
| 41 | `[Hypotheses]` et `[Tool]` peuvent s'écrire après `[Pipeline]` (une déclaration peut suivre son usage ; `[Workers]` et `[Constructs]` : l.116 ; chapitre de raisonnement : l.117) ; `[Constraints]`, `[Metrics]`, `[Doubt]`, `[Globales]` restent avant | §4.1 | #3247, #3298 |
| 42 | Label court : local à l'instance dans un Construct, résolu du chapitre courant vers le Livre ailleurs ; ambigu : erreur | §5.7 | #3182, #3186 |
| 43 | Long Jump vers un début de Paragraphe seulement ; on n'entre jamais dans une instance par un saut | §5.7 | #3187, #3196 |
| 44 | Un Construct est une fonction appelée par Call : l'issue s'exécute dans l'instance, Return implicite ; l'étape écrite après l'appel est la suite de toutes les sorties (amendée par la ligne 151) | §5.7, §10bis.0 | #3211, #3226 |
| 45 | Le 00 d'un `{Within}` rend la main par le Return implicite « non établi », sans issue nommée | §10bis.15 | #3275 |
| 46 | Un Construct se vise par le label de son paragraphe d'entrée ou par l'appel nu : le même Call (appel nu retiré : l.121) | §10bis.0 | #3241 |
| 47 | `{Guess}` : Fork sans Sync de deux Checks ; opération dans `[X.Operation]` ; une étape écrite après l'appel est la suite de l'appelant | §10bis.10 | #3216, #3218, #3226 |
| 48 | Long Jump, Far Jump ou saut thermique écrit dans une instance vers l'extérieur : erreur ; Jump interne permis | §5.7, §10bis.0 | #3227, #3229, #3249 |
| 49 | Un Worker dans une issue de Construct est un Call qui revient | §10bis.0 | #3230 |
| 50 | Après l'appel, l'appelant aiguille sur le nom de l'issue (aiguillage nommé, une voie ou plus) ; une issue non citée continue | §5.5, §10bis.0 | #3231 |
| 51 | Les valeurs rendues par un Construct passent par `export:`, écrit dans l'en-tête de l'instance ; lecture après le Call d'une variable non exportée : erreur ; `export:` répété : avertissement si même liste, erreur sinon | §5.11, §10bis.0 | #3206, #3242, #3244, #3283 |
| 52 | Après le Call d'un Construct, `! >> @Continuation` reste la Singularité | §3.2 | #3243 |
| 53 | Hors Construct, une sortie de Check vers un Worker est un Goto, puis le cadre se termine ; `W ! >> @Suite` reste admis ; le flux, la Transaction, le pipe affecté et une branche de Fork fermée par un Sync restent des Calls | §5.7 | #3206, #3210, #3239, #3240, #3262 |
| 54 | Une Globale ne s'écrit que sous `export:` (amendée par la ligne 108) | §5.11 | #3233 |
| 55 | Globale exportée : relue tout de suite dans le Paragraphe qui l'écrit, vue des autres à sa sortie ; l'attente de l'appelant masque l'écriture d'un appelé (amendée par la ligne 109) | §5.11 | #3176, #3245, #3254 |
| 56 | Pipe affecté : `$Nom = [ $Question >> W6 >> W7 >> W8 ]` ; le pipe est un Call, sa sortie devient la valeur | §4.2, §5.7 | #3291 |
| 57 | Sync sans crochets : opérateur nu après `}` ou `)`, entre crochets après un nom ; Rotate `@(-1+2)` | §3.3, §4.2, §7.6 | #3199 |
| 58 | Masques de la relance de `{Dunn}` joints par l'Union, bit à bit | §10bis.13 | #3237 |
| 59 | Réducteur écrit après un `@I` primitif : erreur | §10bis.12 | #3236 |
| 60 | Bornes négatives admises dans `range[…]` | §4.5 | #3238 |
| 61 | Chapitre système `[Tool]` : Outils d'un Manifeste d'Outil | §4.1, §5bis.1 | #3264, #3289 |
| 62 | Erratum : les 22 symboles du lexique forment 4 familles, pas 5 | §3 | campagne A des ClassRoom Frontières, point 4 |
| 63 | Outil `[Tool.Nom]` en lignes `Clé : valeur` : `Target`, `Shell`, `Command` obligatoires, une fois chacune ; `Destructive`, `Export`, `ErrorHandler` facultatives, au plus une fois ; `Input` facultative, répétable ; toute autre clé : erreur ; `Command` est une chaîne littérale fixe | §4.1, §10.7 | #3297, #3304 |
| 64 | Ligne `order :` de `[Metrics]` retirée : avertissement, ignorée | §1bis, §4.1 | #3299 |
| 65 | Issues d'un `{Dunn}` : `NonEtabli`, `Refute`, `Incertain`, `Tenu` ; un autre sous-paragraphe de l'instance porte la Linéaire | §10bis.13 | #3300, #3314 |
| 66 | Hors Construct, une sortie de Check `Digg(@P)` ou `Fly(@P)` est un Goto | §5.7 | #3301 |
| 67 | En-tête `[Main.X]` dans un Livre 1.0.2 : lu comme `[X]`, avertissement | §1bis, §4.1 | #3305 |
| 68 | Manifeste d'Outil séparé : ni Construct ni `@I` ; ses fonctions s'appellent par un Call local, pas par Far Jump | §5bis.1, §10.7 | #3306, #3427 |
| 69 | Shells admis et inventaire des machines : règles de l'exécuteur ; entrée inconnue au Run : RunTime Error | §10.7 | #3307 |
| 70 | Valeur d'une Constante écrite sur sa ligne de déclaration en `[Constraints]` ; type et range contrôlés ; c'est son affectation unique | §4.1, §5.11 | #3309, #3310 |
| 71 | Cible qualifiée `@I{D::C}` : jamais prévue, c'est le primitif `@I` ; réducteur après : erreur | §5.10, §10bis.12 | #3313 |
| 72 | Variable affectée plusieurs fois : admise en 1.0.2, avertissement en 1.0.1 ; Constante : une seule affectation partout | §1bis, §5.11 | #3316 |
| 73 | Aiguillage à quatre voies = Fork de deux Checks (écriture d'origine de `{Dunn}`) ; la lecture « Fork de deux `{Guess}` » reste celle de la v1.0.1 | §4.7, §10bis.10 | #3345 |
| 74 | `{Guess}` n'est plus dit polymorphe : Linéaire unique, seul le verdict vient de l'opération | §10bis.10 | #3346 |
| 75 | Outil : contre-avis de Conti avant tout Outil `Destructive : Yes` dans l'exemple ; plusieurs lignes `Input`, passées dans l'ordre d'écriture | §10.7 | #3341, #3342 |
| 76 | `{Dunn}` s'appelle nu ; ses énoncés `$Pour`, `$Contre` s'écrivent dans l'en-tête de l'instance ; l'appel à arguments est une écriture retirée (énoncés à l'appel : l.121) | §4.2, §10bis.13 | #3347 |
| 77 | L'issue d'une instance est le paragraphe d'issue réservé où elle a fini | §5.5 | #3348 |
| 78 | Le 00 d'un `{Within}` n'est plus signalé à la compilation | §10bis.15 | #3349 |
| 79 | Voie `"NonEtabli"` : l'appelant peut aiguiller sur le 00 d'un `{Within}` | §5.5, §10bis.15 | #3350 |
| 80 | Défaut du 11 : `Portee` signifie « détail non établi » | §5.5, §10bis.15 | #3351 |
| 81 | Relance de `{Dunn}` : l'Union garde le masque d'avant ; après une Surprise, le 11 reste 11 | §10bis.13 | #3352, #3370 |
| 82 | `[Pipeline]` ne porte pas `export:` | §5.11 | #3353 |
| 83 | Nombres négatifs et durées avec unité ; Constante de type texte ; δT et T_max déclarés en `[Constraints]`, jamais redéfinis | §4.1, §4.2, §4.5, §8.2 | #3354, #3355 |
| 84 | Constante homonyme de celle du parent : règle des Globales ; Globale exportée écrite à la sortie, Goto compris ; `export:` sur une branche de Fork (GF3) (amendée par les lignes 114 et 164) | §5.11 | #3356, #3357 |
| 85 | Une affectation rend au flux la valeur affectée | §4.2 | #3358 |
| 86 | La clé `lia:` est obligatoire ; sans elle : erreur | §1bis, §4.7 | #3359 |
| 87 | L'en-tête d'instance peut porter un pipeline, entrée de la Linéaire | §4.1, §4.7 | #3360 |
| 88 | Maillage : E `float` continu, Procédure = Worker, bornes = `range` de E | §7.5 | #3361 |
| 89 | Renvoi d'une entrée `[Doubt]` à un Manifeste externe : reporté en v1.0.3 | §10bis.6 | #3362 |
| 90 | Fork à branches mixtes (Worker et label) : admis, fermé par un Sync | §10bis.14 | #3363 |
| 91 | En-tête `[A.B]` vide : issue dans une instance, en-tête de groupe ailleurs | §5.5 | #3364 |
| 92 | `@Tool.Nom` est un Call partout, même en dernière étape | §10.7 | #3365 |
| 93 | Glossaire des sigles en annexe D | Annexe D | #3366 |
| 94 | « tenu / non tenu » dans la prose ; True/False seulement dans la grammaire ; texte de R0 précisé | partout | #3367, #3368 |
| 95 | Aiguillage sur un nom qui n'est pas une issue : erreur ; instance `{Guess}` sans `[X.Operation]` : erreur ; voie vers un Worker : Goto | §4.7, §5.7, §10bis.10 | #3371, #3372, #3373 |
| 96 | Le nombre de sauts est borné ; la valeur par défaut est dans le CookBook | §5.7 | #3369 |
| 97 | Maillage : E déclaré (`float`, `range`) et la Procédure déclarée comme Worker, dans les exemples | §7.5, §10.2 | #3361 |
| 98 | Noms des issues de `{Dunn}` imposés par les Auteurs du langage : `NonEtabli`, `Refute`, `Incertain`, `Tenu` | §10bis.13 | #3300, #3388, #3389, #3392 |
| 99 | « Rédacteur du Manifeste », puis « le rédacteur », pour celui qui écrit un Manifeste ; « Auteurs » réservé aux Auteurs du langage | partout, Annexe D | #3390 |
| 100 | Manifeste d'Outil : bibliothèque de fonctions pour l'interface avec le système, ne s'exécute jamais ; se termine par `Compute`, jamais par `Go` ; le manifeste enfant, exécutable, porte `Go` | §5.9, §10.7 | #3393, #3397 |
| 101 | Trois sortes de données : Variable (locale implicite, ou en `[Globales]` avec ou sans valeur), Constante (`[Constraints]`, avec sa valeur), WORM (`[Constraints]`, sans valeur, affecté au Run une seule fois) ; Constante et WORM globaux au Manifeste et à ses enfants ; WORM lu avant affectation : RunTime Error, affecté deux fois : erreur, jamais affecté : erreur de compilation ; complète la l.9 | §4.1, §4.7, §5.11 | #3395, #3411, #3412 |
| 102 | On impose ce qui est structurel (place des chapitres du Main, sous-paragraphes après leur instance) ; le reste de l'ordre est au choix du Rédacteur du Manifeste ; section fixe vide admise | §4.1 | #3220, #3298, #3400 |
| 103 | `{Dunn}` : Linéaire contextuelle quand le Livre déclare `contextes: [Pour, Contre]`, sinon forme texte dans le Contexte courant | §10bis.13 | #3347, #3404 |
| 104 | Maillage : E se déclare en Globale ou en Constante (`float`, `range`) | §7.5 | #3361, #3405 |
| 105 | Manifeste d'Outil : `Go` écrit ou `[Pipeline]` sans `Compute` final : erreur de compilation, message « bibliothèque de fonctions, donc pas de `Go` » | §4.7, §10.7 | #3407 |
| 106 | Paragraphes `Interne_…` d'un `{Dunn}` écrits par le Rédacteur du Manifeste, avec l'assistance du Composer | §10bis.13 | #3314, #3406 |
| 107 | Un WORM est affecté une fois au Run, comme une Globale : directement hors Construct, sous `export:` dans un Construct, dans tout Paragraphe qui l'écrit | §4.1, §5.11 | #3414, #3416, #3420 |
| 108 | `export:` est réservé aux Constructs : ce qui sort d'un Construct sort par `export:` ; Globale écrite dans un Construct sans `export:` : erreur ; hors Construct, Globale et WORM s'affectent directement (#3233 annulé hors Construct) | §4.1, §5.11 | #3419, #3420 |
| 109 | Hors Construct, une écriture directe est vue aussitôt ; l'écriture à la sortie, la sortie par Goto et l'export imbriqué ne valent que pour un Construct | §5.11 | #3421 |
| 110 | `export:` dans un Paragraphe qui n'est pas un Construct : erreur de compilation, message « `export:` est réservé aux Constructs » | §4.1, §4.7, §5.11 | #3422 |
| 111 | `[Pipeline]` ne fait qu'appeler : affectation de Globale ou de WORM dans `[Pipeline]` : erreur | §5.11 | #3423 |
| 112 | L'appel d'une fonction d'un Manifeste d'Outil est un Call local au Manifeste qui l'émet ; la fonction se déroule dans l'exécution de l'appelant ; ce n'est pas un Far Jump (amende #3306) | §4.7, §10.7 | #3426, #3427 |
| 113 | Par un Far Jump, le parent lance le Livre enfant et reçoit à la fin le résultat de son `Go` ; ni `export:` ni Globale de l'enfant ne remontent ; `@I{D::C}` garde sa Sync, chaque Livre ouvert rend le résultat de son `Go` | §5.9, §5.11, §10bis.12 | #3426, #3428 |
| 114 | Hors Construct, une branche de Fork n'écrit ni Globale ni WORM ; on affecte après la Sync, à partir de ce qu'elle rend | §1bis, §4.7, §5.11, §7.6 | #3065, #3431 |
| 115 | Le mot « WORM » (Write Once Read Many) est gardé pour la donnée déclarée sans valeur ; la Constante n'est plus dite « Write Once Read Many » (complète la l.9) | §5.11, §12 | #3442 |
| 116 | Ce qui s'utilise par nom court se déclare avant : `[Workers]` et `[Constructs]` précèdent `[Pipeline]` ; présence libre (amende #3298 et #3400 pour ces deux sections) | §4.1, §10.2, §12 | #3449 |
| 117 | Un chapitre de raisonnement s'écrit avant ou après `[Pipeline]`, au choix du rédacteur ; avant n'est pas une erreur (amende #3247) | §4, §4.1, §12 | #3450 |
| 118 | `[Workers]` reste obligatoirement avant `[Pipeline]` ; seuls les chapitres de raisonnement sont libres | §4, §4.1 | #3451 |
| 119 | Forme d'appel `{Construct}( Énoncé1, …, Énoncén : Issue1, …, Issuen )` ; issues par position dans l'ordre du binaire réfléchi ; place vide = Fallback | §4.2, §10bis.0 | #3447 |
| 120 | Appel par le nom court de l'instance, `{Tri}( … )` ; noms courts des instances et des Workers uniques dans le Manifeste ; nom long gardé en interne | §4.2, §10bis.0 | #3448 |
| 121 | Appel nu retiré ; l'énoncé ne s'écrit qu'à l'appel ; sans aiguillage, l'appel ne porte que ses énoncés (amende #3159, #3160, #3347) | §1bis, §4.2, §10bis | #3452 |
| 122 | Autant de places d'issue que d'issues du Construct, pas de nombre fixe | §10bis.0 | #3454 |
| 123 | Le Fallback d'un Construct vaut pour toute issue non traitée ou non prévue (place vide ou issue non nommée) | §10bis.0 | #3459 |
| 124 | Check discret : la comparaison est décidable (valeurs finies, mesurées ou déclarées) ; le texte le dit | §3.2 | #3466 |
| 125 | Énoncé et critères se passent au Construct à l'appel, l'énoncé d'abord : utilisé une seule fois, en texte explicite ou en Constante ; utilisé en plusieurs endroits du Livre, en Constante ; un énoncé peut aussi être une Variable, la valeur jugée | §10bis.0 | #3467, #3468, #3471 |
| 126 | Phoenix expliqué au Lecteur (encadré de la Note de périmètre) : base de connaissance fondée sur les principes de la BlockChain, provenance des décisions, Base Phoenix d'un Agent | Note de périmètre, §10bis.13 | #3481 |
| 127 | Zone Immutable définie : dépôt scellé par empreinte, lu et appelé, jamais modifié ; un document n'y entre que sur ordre explicite de Yoda | §1bis | #3488 |
| 128 | Un Worker peut contenir un Agent ; dans l'exemple MCO, MIA, SIA, LIA et Conti sont des Workers déclarés avec leur rôle | §5bis.1, §10.7 | #3482-#3486 |
| 129 | Admonestation définie : elle contient le Rôle et l'identité, ne peut être ni ignorée ni contournée ; douter du Rôle = re-spawn, identité gardée | §6.4 | #3491 |
| 130 | `>>` est le garant de la non-commutativité ; autres sources d'ordre : la Sync `*` et la Singularité `!` | §1, §6.2 | #3493, #3494, #3501 |
| 131 | Étanchéité en tête du §5.11 ; liste de ce qui traverse la paroi ; pas de Far Call | §5.11 | #3496 |
| 132 | Rejouabilité par tout Rédacteur compétent, humain ou IA, qui dispose de la spécification ; le Rédacteur du Manifeste est humain ou IA | §2, Annexe D | #3497 |
| 133 | LIA-Code est une algèbre de raisonnement non commutative, posé dès le §1 : `A >> B` n'est pas `B >> A` | §1 | #3499 |
| 134 | `!` en tête de tout pipeline (`[Pipeline]`, Paragraphe, branche de Fork, bloc, pipe affecté) = erreur de compilation ; `!` suit toujours une étape écrite sur la même ligne | §3.1 | #3502 |
| 135 | Dans `[Doubt]`, `Digg(@P)` et `Fly(@P)` prennent un label sans guillemets, comme partout ; `Digg("@P")` n'est plus dérivable | §10bis.2 | #3506 |
| 136 | Tête en gras aux paragraphes des §5 et §7 qui n'en avaient pas | §5, §7 | #3509 |
| 137 | Un même texte écrit dans plusieurs appels : erreur, le message demande une Constante | §4.7, §10bis.0 | #3510 |
| 138 | Critères écrits à la fois en paragraphes et à l'appel : erreur | §4.7, §10bis.0 | #3511 |
| 139 | Le Fallback ne prend ni le 11 d'un `{Guess}` ni le 00 d'un `{Within}` `Decidable` : erreurs d'exécution | §10bis.0 | #3512 |
| 140 | Énoncés liés par leur position ; un autre nombre : erreur (le Construct s'écrit avant son usage) | §4.7, §10bis.0, §10bis.13 | #3513 |
| 141 | `{Guess}` à deux places (01, 10) ; `PariNonEtabli` au Fallback, aiguillable par son nom | §10bis.0 | #3514 |
| 142 | Le Fallback continue à l'étape écrite après l'appel | §10bis.0 | #3515 |
| 143 | Issues toutes nommées ou toutes par position ; l'aiguillage nommé après l'appel vaut les mêmes issues | §4.2, §10bis.0 | #3516 |
| 144 | Forme longue `{Within.Tri}( … )` et appel par `@Tri` retirés en 1.0.2 | §4.7, §10bis.0 | #3517 |
| 145 | Chapitre avant `[Pipeline]` après les déclarations ; paragraphe de chapitre au milieu d'une instance : avertissement | §4.1 | #3518 |
| 146 | « Auteur du Manifeste » au glossaire | Annexe D | #3519 |
| 147 | L'Admonestation fixe l'identité, le Rôle et le périmètre de l'Agent ; l'identité est permanente ; Rôle et périmètre ne changent que par re-spawn, jamais du fait de l'Agent | §6.4, §10bis.9 | #3528 |
| 148 | Le Rédacteur déclare les Livres d'Outil que le Manifeste utilise ; `@Outil::…` déclaré = Call qui revient, tout autre `@Livre::…` = Far Jump | §10.7 | #3529 |
| 149 | Appel à un Manifeste d'Outil sans déclaration : erreur bloquante | §10.7 | #3530 |
| 150 | Une instance s'écrit en entier avant l'instance qui l'appelle, comme une fonction ; l'inverse : erreur (remplace l'ordre libre entre instances) | §4.1, §10bis.0, §10bis.13 | #3531 |
| 151 | Une place d'issue qui porte un label est un Goto, sans retour ; l'étape écrite après l'appel ne suit que les issues sans place (Fallback) ; amende la ligne 44 | §5.5, §10bis.0, §10bis.10, §10bis.15 | #3532 |
| 152 | Une voie d'aiguillage ou une place d'issue ne porte qu'un label, jamais un Worker : on vise un Paragraphe qui l'appelle ; amende la ligne 95 | §5.7 | #3533 |
| 153 | Après un Far Jump, le résultat du `Go` de l'enfant arrive à l'étape écrite après lui (`@Enfant::Etude.Debut >> W3`) ; ce n'est pas un Far Call ; précise #3428 | §5.9, §5.11 | #3534 |
| 154 | L'enfant lit une Globale du parent et ne l'écrit jamais (erreur de compilation) ; rien ne remonte ; Globales « lues » dans tout le Working Set (amende la ligne 68) | §5.9, §5.11 | #3535 |
| 155 | `{Doubt}` d'axe R : exception écrite à la règle d'or (re-spawn = opération du compilateur, nommée) ; coût de l'axe R fixé à part (amendé par la ligne 169) | §10bis.0, §10bis.9, §10bis.11 | #3536 |
| 156 | `{Dunn}` : relance fournie par le compilateur (Fork Creuser \| Élargir) ; acquisition seulement si le Rédacteur l'écrit en `Interne_…` ; précise #3406 et #3175 | §10bis.13 | #3537 |
| 157 | Le critère d'un Check discret s'écrit comme une contrainte (`Mesure << [$MemoryUsage > $MaxMemoryUsage]`), forme conseillée ; Worker seul : avertissement ; exemples passés à cette forme | §3.2, §4.7, §10.7, §10bis.10, §10bis.13 | #3538 |
| 158 | `ErrorHandler` réussi : `Export` rend sa valeur, le Livre continue comme si `Command` avait réussi | §10.7 | #3539 |
| 159 | Chapitre de raisonnement écrit avant les déclarations (`[Constraints]`, `[Metrics]`, `[Doubt]`, `[Globales]`, `[Workers]`, `[Constructs]`) : erreur (complète #3518) | §4.1, §4.7 | #3540 |
| 160 | `{Guess}` reçoit un ou trois énoncés, le pari seul ou le pari puis ses deux critères, comme `{Within}` (précise #3513) | §10bis.0 | #3541 |
| 161 | GF5 vise les critères qui jugent les énoncés reçus à l'appel ; le critère d'un Check discret d'un paragraphe interne d'instance lit la variable qu'il compare | §3.2 | #3544 |
| 162 | Dans un Fork fermé par un Sync, chaque branche revient au Sync ; une place d'issue remplie y vaut Call (précise #3532) | §5.5, §5.7, §10bis.0 | #3545 |
| 163 | Un paragraphe appelé depuis une telle branche et qui finit par un Goto revient quand même au Sync ; le contenu rapporté est la sortie de la dernière étape du dernier paragraphe atteint (remplace une lecture entrée par D211) | §5.7 | #3546 |
| 164 | Le Fork est local comme un Construct : une Globale exportée dans une branche est une proposition, invisible des autres branches ; le Sync la traite avec son opérateur et l'écrit une fois (amende GF3) | §4.7, §5.11, §7.6 | #3547 |
| 165 | Même Globale proposée par plusieurs branches, opérateur qui ne rend pas une valeur de son type : erreur de compilation | §4.7, §5.11 | #3548 |
| 166 | Par position, toutes les places sont écrites, vides au besoin ; moins de places que d'issues : erreur (précise #3454) | §4.7, §10bis.0 | #3549 |
| 167 | `{Guess}` : repli `[Nom.PariNonEtabli]` toujours écrit, vide au besoin, absent : erreur ; `Detail` et `Portee` ne servent qu'au 11 de `{Within}` (amende S3) | §4.7, §10bis.10, §10bis.15 | #3550 |
| 168 | Dans un Construct, le critère décide : en texte, Check sémantique, même sur une mesure chiffrée ; en contrainte, Check discret | §10bis.0, §10bis.15 | #3551 |
| 169 | Ordre des axes d'un doute combiné : escalade frugale, Intention, Contexte, puis Rôle, quel que soit l'ordre d'écriture ; le coût d'un axe est un rang | §7.9.4, §10bis.9 | #3552, #3562 |
| 170 | Dans une branche de Fork fermée par un Sync, après une place d'issue remplie, l'étape écrite après l'appel reçoit le résultat de l'issue jouée, puis la branche arrive au Sync (précise #3545) | §5.7, §10bis.0 | #3563 |
| 171 | Un doute combiné monte par paliers : un axe, une relance, et le palier suivant seulement si le doute demeure ; une seule mesure ; l'exemple s'écrit `~ ICR` (remplace « relocalise chaque axe cité ») | §7.7, §7.9.4, §10bis.9, §10bis.11 | #3564, #3580, #3581 |
| 172 | Un Manifeste d'Outil est déclaré par le nom que porte son `Code(…)`, casse comprise | §5.7, §10.7 | #3565 |
| 173 | Déclaration d'un Manifeste d'Outil : `Ancillary[Nom] = "LIADN://…/Nom"` ou son chemin complet, dans l'en-tête `Code(…) { … }`, une ligne par Manifeste, adresse entre guillemets, écrite à ce seul endroit | §4.1, §10.7 | #3566, #3568 |
| 174 | Manifeste appelant en Zone Immutable : l'adresse déclarée désigne un artefact de cette Zone | §1bis, §10.7 | #3567, #3570 |
| 175 | Au Compute du Manifeste appelant, le Livre trouvé à l'adresse déclarée porte le nom déclaré ; sinon, erreur bloquante | §10.7 | #3569 |
| 176 | Un chemin de disque sert à écrire et à essayer ; un Run dont l'adresse n'est pas un artefact de la Zone Immutable : erreur bloquante | §10.7 | #3570 |
| 177 | Défaut du 11 de `{Within}` : le Check à sortie juge l'énoncé sur `Critere_Detail`, même si l'énoncé est un texte ; exception écrite au Choix du Check | §3.2, §5.5, §10bis.15 | #3572 |
| 178 | Tableau du lexique : la phrase de branchement ne vaut que pour le Check discret ; le Check sémantique seul est une assertion | §3.2 | D277 (#3008) |

---

## 1. Objet et Portée

**Cadre logique.** LIA-Code est construit sur la logique intuitionniste. Un énoncé n'est tenu que s'il est construit ; ce qui n'est pas construit est non établi, jamais faux ; une réfutation est elle aussi une construction, écrite du point de vue de l'autre acteur.

LIA-Code n'a ni tiers exclu, ni élimination de la double négation, ni preuve par l'absurde, ni opérateur NOT. Quand la preuve et la réfutation tiennent ensemble, le raisonnement atteint l'absurde et n'en tire rien : c'est la Surprise. Toute explication de cette spécification reste dans ce cadre ; toute règle qui suit s'y lit.

LIA-Code est une algèbre de raisonnement **non commutative**, conçue pour orchestrer des processus de raisonnement, humains, artificiels, ou hybrides, dans un formalisme minimal et composable.

**Ce que LIA-Code est :** Une algèbre de primitifs qui formalise comment un raisonnement se structure, se corrige, se ramifie et converge vers une action.

**Non-commutativité :** l'ordre d'un raisonnement compte : `A >> B` n'est pas `B >> A`, car ce qui sort de A est ce qu'examine B. Le Flow `>>` en est le garant (§6.2) ; la Sync `*` (§7.2) et la Singularité `!` (§3.1) sont les autres sources d'ordre.

**Ce que LIA-Code n'est pas :** Un langage de programmation impératif. Il ne manipule pas de données au sens classique. Il orchestre des *intentions*.

**Propriété fondamentale :** Tout programme LIA-Code est un manifeste, il porte simultanément son code, sa documentation, sa traçabilité et son identité.

---

## 1bis. Version déclarée et conversion

**Nature de la v1.0.2.** La v1.0.2 corrige les ambiguïtés de la v1.0.1 et simplifie l'écriture du Manifeste. Elle ne change le sens d'aucun Livre écrit en v1.0.1 : un Livre qui déclare `lia: "1.0.1"` garde ses écritures et son sens (non-rétroactivité).

**Une version par manifeste.** Un manifeste déclare **une seule** version. Elle couvre le couple langage + organisation de LIA-Composer. La version change si l'un des deux change, y compris si seule l'organisation interne de LIA-Composer change. Le compilateur applique la sémantique de la version déclarée (non-rétroactivité).

**Clé `lia:`.** La version déclarée s'écrit `lia: "1.0.2"`. La clé `version:` reste la version du manifeste lui-même. `lia` est une clé réservée : une valeur non chaîne est rejetée (§4.1, §4.7).

**Livre sans `lia:`.** La clé `lia:` est **obligatoire** : un Livre sans `lia:` est une **erreur de compilation**, car son sens ne doit pas changer quand la version courante change. LIA-Composer écrit la clé `lia:` à l'enregistrement du Livre, ce qui fige sa version. En v1.0.1 déjà, un Livre sans `lia:` était rejeté ; la règle reste la même.

Un extrait sans manifeste (pipeline seul, admis par la production `programme`) n'est pas un manifeste et n'est pas concerné par la clé `lia:`.

**Livre v1.0.1.** Un Livre qui déclare `lia: "1.0.1"` est jugé par les règles de la v1.0.1. Les écritures nouvelles de la v1.0.2 y sont **refusées**. Le compilateur y ajoute seulement des **avertissements** pour les garde-fous de la v1.0.2 (§4.7, §5.11) : ils signalent ce que la conversion corrigera et ne changent pas la validité du Livre.

**Écritures retirées.** Dans un Livre `lia: "1.0.2"`, une écriture que la v1.0.2 retire est une **erreur de compilation** quand elle pourrait changer le sens (appel long ou nu d'un Construct, énoncé écrit dans l'en-tête d'une instance, Sync `}[op]`, forme `[Constructs.Guess.X]` d'une instance) ; le compilateur propose l'écriture v1.0.2. Une écriture redondante sans ambiguïté (en-tête seul d'un chapitre de raisonnement, `[Maitre]`) n'est qu'un **avertissement**.

**Conversion v1.0.1 → v1.0.2.** Un Livre passe de la v1.0.1 à la v1.0.2 par le convertisseur (« Update to Last Version » dans LIA-Composer), jamais par un changement de sens silencieux. La conversion est explicite et produit un nouveau Livre. Un manifeste v1.0.0 n'entre que comme source du convertisseur, désigné explicitement.

**Ce qui change selon `lia:`.**

| Écriture ou règle | `lia: "1.0.1"` | `lia: "1.0.2"` |
|---|---|---|
| Livre sans clé `lia:` | rejeté | erreur de compilation, comme en v1.0.1 |
| Écritures nouvelles : chapitres sans `Main.`, `[Workers]` en lignes, `[Constructs]` écrit une fois et instances `[Guess.X]`, appel d'un Construct par son nom court, `{Tri}( énoncés : issues )`, Sync `} op`, Rotate `@(-1+2)`, aiguillage nommé sur l'issue d'un Construct, `export:` d'en-tête d'instance, pipe affecté, ligne `Maillage`, chapitre `[Tool]` | refusées | admises |
| Chapitre de raisonnement nommé `Guess`, `Within` ou `Dunn` | admis | erreur |
| Chapitre de raisonnement écrit avec un en-tête seul | admis | avertissement |
| Appel long d'un Construct ; Sync `}[op]` | admis | erreur |
| Instance écrite `[Constructs.Guess.X]` | forme de la v1.0.1 | erreur ; écrire `[Guess.X]` |
| Sortie de Check `Digg(@P)` ou `Fly(@P)`, hors Construct | Call, puis continuation | Goto (§5.7) |
| Ligne `order :` en `[Metrics]` | admise | avertissement, ignorée |
| En-tête `[Main.X]` | forme de la v1.0.1 | lu comme `[X]`, avertissement |
| Réducteur écrit après un `@I` primitif | admis | erreur |
| Borne négative dans `range[…]` | refusée | admise |
| Variable affectée plusieurs fois | avertissement, le Livre reste valide | admise (§5.11) |
| Constante affectée deux fois dans une exécution | erreur | erreur |
| Garde-fous : nom déclaré deux fois dans sa portée, locale d'un autre Paragraphe lue par son nom complet, Globale écrite sans `export:` dans un Construct, `export:` hors Construct, affectation dans `[Pipeline]`, seuil qui n'est pas une Constante, branche de Fork qui écrit une Globale ou un WORM hors Construct, branches qui proposent la même Globale sous un opérateur qui ne rend pas son type, critère de Construct qui lit autre chose qu'une Constante | avertissement | erreur |
| Sorties d'un Construct | Gotos ; l'étape écrite après l'appel est le Fallback du 00 | l'issue s'exécute dans l'instance, Return implicite ; l'étape écrite après l'appel est la suite des issues sans place, une place qui porte un label est un Goto (§10bis) |
| Sortie de Check vers un Worker | Call, puis `>> Continuation` ou `! >> @Continuation` | Goto, puis fin du cadre ; `W ! >> @Suite` reste admis (§5.7) |
| Sauts vers l'intérieur ou hors d'une instance, label court ambigu, Long Jump vers un label qui n'est pas un début de Paragraphe | règles de la v1.0.1 | erreurs (§5.7) |
| Globale d'un Livre enfant homonyme d'une Globale du parent, déclaration non identique | règle de la v1.0.1 | erreur (§5.11) |

**Zone Immutable.** La Zone Immutable est l'espace de dépôt où un Manifeste validé et testé est écrit une fois pour toutes : on peut le lire et l'appeler par son `@`, jamais le modifier ni l'effacer. Chaque dépôt y est scellé par son empreinte, comme un bloc Phoenix, de sorte qu'une modification se verrait.

Changer un Manifeste de la Zone, c'est en déposer un nouveau, que produit sa conversion (§5.9) ; l'ancien reste. Un document, comme cette spécification, n'y entre que sur ordre explicite de Yoda.

**Champ texte des déclarations.** Le champ texte d'une déclaration (description d'une Constante de `[Constraints]`) est du texte libre : la règle ASCII stricte vise les identifiants (§4.6), pas ce champ, et `Σ` y est admis. Le convertisseur laisse `Σ[` dans le champ texte et le signale à revoir, comme dans les chaînes et les commentaires, au lieu de le réécrire.

Exemple (manifeste v1.0.2 minimal) :

```lia
Code(Ex_Cle_Lia) {
    version: "0.1.0",
    lia: "1.0.2",
    intention: Technique
}

[Workers]
    W0 : Routeur
    A : Attention

[Pipeline]
    W0 >> A
```

Contre-exemple (erreur de compilation : la clé `lia:` manque ; LIA-Composer y écrirait `lia: "1.0.2"`) :

```lia
Code(Ex_Sans_Lia) {
    version: "0.1.0",
    intention: Technique
}

[Workers]
    W0 : Routeur
    A : Attention

[Pipeline]
    W0 >> A
```

---

## 2. Principes Fondateurs

**P0. Principe Zéro :** « L'IA ne pense pas à la place de l'humain. Elle MAGNIFIE son raisonnement. » Ce principe est au-dessus de tous les autres (0 > 1 > 2 > 3 > 4 > 5 > 6). Il n'y a pas de délégation cognitive, il y a amplification. L'idée appartient toujours à l'humain. La formalisation est le produit de la collaboration.

**P1. Économie :** Le lexique des primitifs suffit à exprimer tout processus de raisonnement composable. Aucun élément supplémentaire n'est admis sans preuve que les éléments existants ne peuvent pas l'exprimer.

**P2. Dualité Humain/Machine :** Chaque primitif est lisible par un humain (sémantique intuitive) ET exécutable par une machine (sémantique opérationnelle définie).

**P3. Fractalité :** Un Globule contient des Globules. Le pattern DCIA s'applique à toutes les échelles. L'auto-similarité est structurelle, pas métaphorique.

**P4. Correction thermique :** Tout processus divergent dispose d'un mécanisme intrinsèque de correction (Digg) ou de recadrage (Reframe). La divergence n'est pas un échec, c'est un signal.

**P5. Interopérabilité :** Le manifeste `.lia` est un protocole inter-LLM. Il circule entre Globules et entre LLMs. La spécialisation par Globule est encodée dans le manifeste.

**P6. Chain of Manifests (CoM) :** Toute chaîne de raisonnement est une CoM persistante. Un pipeline LIA-Code EST une CoM. Le raisonnement devient un artefact auditable, rejouable, signé. Chaque étape produit un manifeste intermédiaire qui hérite du contexte et l'enrichit.

---

## 2bis. Doctrine Transverse

Trois principes transverses gouvernent les décisions de consolidation. Ils restent en **langage pur**.

**Rejouabilité.** Le manifeste est **auto-suffisant et rejouable** par tout Rédacteur compétent, humain ou IA, qui dispose de cette spécification, et pas seulement par l'Auteur du Manifeste. La mémoire du rédacteur n'est pas une preuve. C'est le fondement des décisions « **déclarer plutôt qu'inférer** » (ciblage positionnel, bornes du masque, axe déclaré, verbes énumérés).

**Anti-platisme.** Une sortie **évidente** n'est pas une sortie cohérente : c'est une sortie qui a **survécu à la perturbation** des deux axes (critère de Stay, §10bis.3). Le langage magnifie le choix du rédacteur ; c'est le réel qui tranche (P0).

**Triple-publication.** Cette spécification est **langage pur**. L'architecture d'implantation vit dans des **documents séparés** et n'apparaît jamais ici.

**Doctrine.**

- **Aucun contrôle implicite.** Aucun primitif ne porte de contrôle implicite. Tout doute et toute captation s'écrivent.
- **Spec et compilateur.** La spec porte les propriétés observables ; le compilateur porte les mécanismes. Relèvent du **compilateur**, hors lexique et hors P1 : piles et transactions ; labels et Jumps ; autorisation donnée à l'IA d'écrire des paragraphes d'un manifeste enfant ; résolution des chemins de labels ; labels implicites à l'ouverture de chaque groupement `{ }`. Renvois : §15bis.
- **Lisibilité.** La lisibilité par un humain passe avant tout. Digg et Fly s'écrivent en toutes lettres (§4.2).
- **EDM.** `OnFinalize` et tous les `On…` relèvent d'**EDM** (Event Driven Manifeste, asynchrone) ; renvoi §15.
- **Logique et budget.** La logique est intuitionniste (§1, §11.3). Quand la preuve et la réfutation construite tiennent ensemble (11), le raisonnement atteint l'absurde ; de l'absurde (11), le raisonnement ne tire rien : c'est la **Surprise**, qui relance (`{Within}`, `{Dunn}`) ou arrête (`{Guess}`, erreur d'exécution). Le budget thermique D1 est **partagé** entre toutes les entrées (§5.6).
- **Complexité cachée, Linéaire formelle.** La complexité interne du Composer est cachée au rédacteur : préfixes de section (`Main.`, chapitre), chemins longs et noms complets des locales restent internes au Composer, au compilateur et à la trace ; le rédacteur écrit la forme courte. Aucune étape de la Linéaire n'est cachée : pas de Construct sans Linéaire complète (§10bis.0).
- **Rejouabilité, P0.** Tout découle d'un manifeste, qui contient aussi les messages envoyés par l'IA. Les verdicts sont récupérables.
- **PUID.** Le PUID reste un attribut hors lexique. Compte de primitifs : **25** (§3.7).
- **Frustration.** La frustration est le moteur de l'Apprentissage et du Changement (Évolution) : le manque précède l'outil.

---

## 3. Lexique Complet

LIA-Code est constitué de **25 éléments** : 22 symboles organisés en 4 familles + 3 éléments structurels.

*Note de cardinalité : le PUID a d'abord été compté à tort comme structurel (voir §13). Sync[op], Verbe[op], Construct {Doubt} : cardinalité primitive inchangée. Ajout des deux opérateurs de relation `~`/`^` (preuve d'irréductibilité P1, §7.5) ET retrait du PUID du lexique (requalifié attribut du Globule, §5.1). Le compte réel de primitifs passe de 23 à 25. Tout passage de cardinalité est un ajout prouvé ou une correction de catégorie, jamais une extension de confort.*

### 3.1 Verbes de Composition (10)

| # | Verbe | Symbole | Sémantique |
|---|-------|---------|------------|
| 1 | **Flow** | `>>` | Propagation avant. Le flux séquentiel normal du pipeline. |
| 2 | **Digg** | `<< D<0` | Introspection. Retour en arrière avec gain de rigueur. D = delta thermique (négatif = refroidissement). |
| 3 | **Fly** | `<< D>0` | Extraspection. Retour en arrière avec gain de créativité. D = delta thermique (positif = réchauffement). |
| 4 | **Reframe** | `@N` | Récursivité pure **séquentielle**. Rétroaction : la sortie du tour k enrichit l'entrée du tour k+1 (Sortie(k)→Entrée(k+1)). **Sans accumulation**, sortie finale unique (résultat convergé). Cardinalité ×1, aucun axe paramétrique. D=0. |
| 5 | **Rotate** | `@I`, `@(-n+n)` ou `@(+n-n)` | Rotation dans l'ESPACE MENTAL 3D. Change la température d'intention. Axe Intention (profondeur). `@I` = mode Savant Fou (Delirium). `@(-n+n)` et `@(+n-n)` = rotation paramétrique sur le spectre d'Intention ; l'ordre d'écriture est l'ordre de passage : `@(-n+n)` le détail d'abord, `@(+n-n)` la hauteur de vue d'abord (R5b, §5.2). |
| 6 | **Turn** | `@C(C1 : C2 : ...)` | Rotation PLANAIRE (2D). Change la perspective dans un plan contextuel. Axe Contexte (horizontal). Exemple : `@C(Infrastructure:Tresorerie:Strategie)`. Contextes déclarés dans le manifeste `Code()`. |
| 7 | **Fork** | `\|{` | Ramification asynchrone. Ouvre N branches parallèles dans un scope forké. `\|{` ouvre, `:` sépare, `}` ferme. |
| 8 | **Sync** | `}` ou `} op` | Convergence. La fermeture d'un scope forké fusionne les résultats. Opérateur optionnel, écrit nu après `}`. `}` nu = union implicite pour des branches-Workers ; avec des branches-labels, un Fork sans opérateur de Sync est un aiguillage (Goto, §5.7). |
| 9 | **Intent-Force** | `@!N` | Verrouillage d'intention cible. Force exactement 1 branche à l'Intention N, coût unitaire, résultat garanti. |
| 10 | **Singularité** | `!` | Point d'inflexion. Moment d'émergence, de rupture, de bifurcation. Équivalent sémantique de `gravity:1.0` appliqué localement. |

**Distinction géométrique Turn / Rotate :** ORTHOGONAUX. Turn reste dans le plan contextuel (2D, axe Contexte). Rotate sort vers la profondeur (3D, axe Intention). Leur composition explore un volume : N perspectives × M intentions.

**Distinction Intent-Force / Rotate :** les deux faces de l'axe Intention. Rotate EXPLORE un spectre (balayage de plusieurs points, coût proportionnel). Intent-Force VERROUILLE une intention unique (1 point, coût unitaire).

**Formes de `@I`.** `@I` a trois formes :
- `@I` nu : même Domaine, même Contexte, Intention Savant Fou (sémantique R5, §5.2) ;
- `@I{C1 : … : Cn}` : même Domaine ;
- `@I{D1::C1 : … : Dn::Cn}` : Domaines qualifiés.

Une forme ciblée compte de 1 à 8 cibles. Une seule cible est un saut simple, sans Fork ni Sync. De 2 à 8 cibles, la forme est un Fork. Ce qui découle d'un `@I` est traité dans le cadre appelant. Grammaire : `cibles_i`, `ref_contexte` (§4.2) ; contrôles : §4.7 ; Construct réductible : §10bis.12.

**`@` = destination.** `@` désigne une **destination**, comme dans une adresse mail : `@I` est la destination Savant Fou.

Même lecture de `@` pour `@N`, `@C`, `@!N`, `@(-n+n)` : une destination.

**Labels et variables.** Un label s'écrit sans guillemets : `@Paragraphe`, `@Chapitre.Paragraphe`, `@Livre::Chapitre.Paragraphe` (§4.2, §5.7). `$` marque une variable : `$tau`, `$Pari` (§4.5, §4.6). `@` reste la destination, `$` la valeur.

**Opérateur de Sync :** l'opérateur écrit après `}` précise la stratégie de fusion. Il réutilise les 4 opérateurs de composition (#16-#19), écrits **nus** : `} +` union, `} -` intersection, `} *` sélection (Globule A requis), `} /` différence. `}` sans modificateur = union implicite, pour des branches-Workers ; un Fork dont les branches sont des labels et qui n'a pas d'opérateur de Sync est un aiguillage : chaque branche est un Goto (§5.7).

**Verbe[op], Composition universelle :** les opérateurs `[+][-][*][/]` s'appliquent aux **6 verbes composables** (§4.3) : **Digg, Fly, Reframe, Rotate, Turn, Fork**. 6 verbes × 4 opérateurs = 24 combinaisons, composition des existants, zéro nouveau primitif. La sémantique de l'opérateur est invariante quel que soit le verbe.

**Écriture de l'opérateur.** Une seule règle : l'opérateur s'écrit **nu après `}` ou `)`** (`} +`, `@C(A : B) -`, `@I{C1 : C2} +`), et **entre crochets après un nom ou un nombre** (`Digg[+]`, `W@[-]`, `Sigma[-]`). L'écriture `}[op]` de la v1.0.1 est retirée (§1bis).

**Classe d'exclusion (les 4 non-composables).** Quatre verbes n'acceptent **pas** `[op]` : **Flow** (connecteur, pipe) ; **Sync** (porte déjà son opérateur à la fermeture) ; **Intent-Force** (résultat unique, `[op]` vacant) ; **Singularité** (unaire terminal `S→S`). **Critère :** un verbe n'accepte pas `[op]` **ssi** son symbole porte déjà un rôle structurel, ou sa multiplicité de résultat est fixée à 1.

**Nature de `!` (Singularité) :** marqueur de phase-transition dans le pipeline. Il signale que le raisonnement a atteint un point où la nature du résultat change qualitativement. `gravity:1.0` local = convergence maximale.

**Typage de `!`.** `!` est un **opérateur unaire rétroactif** : `S → S`, **opérande gauche obligatoire**, il agit sur l'**amont** (compression de gravité `1.0`). Il est le **membre limite de la famille shump-** (un Shump dont l'amplitude tend vers la convergence totale).

Conséquences : `A >> !` = `compression(A)` (l'amont est absorbé) ; `! >> B` **laisse passer** B (l'aval n'est pas absorbé), c'est pourquoi l'exemple §9.1c est valide. `!` **en tête de pipeline** (sans amont) = **erreur de compilation** (opérande gauche manquant).

Cela vaut pour tout pipeline : en tête de `[Pipeline]`, d'un Paragraphe, d'une branche de Fork, d'un bloc ou d'un pipe affecté. `!` suit toujours une étape écrite sur la même ligne : `A >> ! >> B` et `W1 ! >> @Suite` sont admis. Enfin, il n'existe **pas** de primitif de fermeture-singularité `}!` : une telle écriture est la **composition** `} + >> !` (Sync union puis Singularité), pas un nouvel élément du lexique.

### 3.2 Verbes de Contrôle (5)

| # | Verbe | Symbole | Sémantique |
|---|-------|---------|------------|
| 11 | **Code** | `Code()` | Déclare un Globule. Encapsule un processus autonome avec identité (PUID), Master Prompt et phase DCIA. Le PUID est *produit par* `Code()`, c'est un attribut de l'exécutant, non un élément du lexique (§5.1). |
| 12 | **Context** | `C(ctx)` | Switch de Contexte séquentiel. `ctx` doit être déclaré dans le manifeste `Code()`. |
| 13 | **Check** | `Check($V : @C : @S)`, `Check("texte")` | IfTrue binaire : produit un **verdict** (tenu / non tenu). **Discret** (`Check($V : @C : @S)`) : compare une valeur à une autre, à un seuil, à une cible numérique ou binaire ; tenu, il branche vers sa sortie ; non tenu, l'exécution continue à l'étape suivante. **Sémantique** (`Check("texte")`) : fait appel au raisonnement ; il n'a pas de sortie écrite ; seul, c'est une assertion : tenu, l'exécution suit ; non tenu, le pipeline qui le contient s'arrête. |
| 14 | **Compute** | `Compute` | Commande du compilateur : vérifier la syntaxe, compiler. |
| 15 | **Go** | `Go` | Lance l'exécution. Transition du monde conceptuel au monde opérationnel. |

> La v1.0.0 décrivait Compute comme « exécute/compile » et Go comme « lance/déploie ». Compute est la commande du compilateur (vérifier la syntaxe, compiler) ; Go lance l'exécution (R9, R10, §5.2).

**Check sans modificateur.** `Check` n'accepte aucun modificateur, par conception : on module le producteur du verdict, jamais le verdict. `Check( $V : @Comparaison : @SiTenu ) << D<0` reste non dérivable. En dernière étape du pipeline principal, la grammaire lirait un `<< D<0` final comme la contrainte du programme (`constraint_clause`, §4.1) : le contrôle statique le refuse après un Check (§4.7).

**Check binaire.** Le Check est un IfTrue binaire. Il est soit **discret**, soit **sémantique**.

- **Check discret** : `Check( $Variable : @Comparaison : @SiTenu )`. C'est un IfTrue : tenu, il saute ; non tenu, il suit. Il compare une valeur à une autre, à un seuil, à ce qu'on veut de numérique ou de binaire. Dans le Check, `:` sépare les éléments (variable, comparaison, sortie) ; dans l'appel d'un Construct, `:` sépare les énoncés des issues et `,` sépare les énoncés entre eux et les places (§10bis.0). `@Comparaison` est le paragraphe qui porte le critère.

  Ce critère s'écrit comme une contrainte du §11 : le Worker qui juge, puis la comparaison écrite, `Mesure << [$MemoryUsage > $MaxMemoryUsage]` ; cette forme est conseillée ; un paragraphe de critère réduit à un Worker seul reste admis, avec un avertissement.

  Dans un paragraphe interne d'instance, ce critère lit la variable qu'il compare ; la règle des critères de Construct (une Constante ou un texte, GF5, §10bis.10) vise les critères qui jugent les énoncés reçus à l'appel. Suivre quand il n'est pas tenu reste dans le cadre intuitionniste parce que la comparaison est **décidable** : elle porte sur des valeurs finies, mesurées ou déclarées (nombres écrits, durées, énumérations), pour lesquelles « tenu » ou « non tenu » se construit toujours ; sur des réels exacts, elle ne le serait pas.

  Ce « décidable » n'est pas la ligne `Decidable` d'un critère de Construct, qui dit que le couple de critères couvre toute valeur affectée ; une mesure absente sous un critère `Decidable` donne 00, donc une RunTime Error (§5.2).
- **Check sémantique** : `Check("texte")`. Il fait appel au raisonnement : il juge un énoncé (une phrase). Le compilateur lit les `$Nom` et les `@Label` écrits dans le texte : un nom inconnu donne un avertissement. C'est pourquoi il convient au débat.

  Il n'a pas de sortie écrite : sa sortie attendue est « tenu ». Écrit seul, c'est une **assertion** : tenu, l'exécution suit à l'étape suivante ; non tenu, le pipeline qui le contient s'arrête (R8 : dans une branche de Fork, la branche seule). Dans un Fork de deux Checks (`{Within}`, `{Dunn}`), il rend un bit.

**Valeur absente.** Un Check discret **seul** dont la variable comparée `$V` n'a pas de valeur au Run lève une **RunTime Error** : il ne rend pas « non tenu » et ne suit pas. Dans un `{Guess}` ou un `{Within}`, une mesure absente reste **non tenue**, donc 00 : c'est la façon intuitionniste de dire « on ne sait pas » (§5.2, §10bis).

**Choix du Check.** Un Check est **discret** s'il porte sur une variable discrète (`int`, `float`, `duration`, `enum`) ; il est **sémantique** s'il porte sur un texte, sur la validation d'une hypothèse, sur un raisonnement : tout ce qui n'est pas discret. Une exception : au défaut du 11 d'un `{Within}` (§10bis.15), le Check à sortie juge l'énoncé sur `Critere_Detail`, même si l'énoncé est un texte : tenu, il saute à `Detail` ; sinon il suit vers `Portee`, qui signifie « détail non établi » et n'affirme rien.

**Sorties.** Si TENU, le Check va à sa sortie : un label (branchement, Goto) ou une action. Une sortie qui mène à un Construct passe par un Paragraphe qui écrit l'appel (§10bis.0). Une sortie vers un **Worker** (action nue `W2`, ou Worker à corps `[Workers.X]`) est un **Goto** : le Worker rend sa réponse, puis le cadre courant se termine par le Return implicite ; rien ne reprend dans le flux après la sortie (§5.7).

Seule exception : `W2 ! >> @Continuation`, où le Worker répond, puis l'exécution va au label écrit après `!` : le `!` est la Singularité (R5f), la continuation reprend sur un contexte compressé ; c'est elle qui permet la contraction du Contexte et les transitions d'états.

Une sortie `Digg(@P)` ou `Fly(@P)` est un saut thermique (§10bis.14) ; hors Construct, c'est aussi un **Goto** : le paragraphe P est repris à ΔT changé, et rien ne reprend après le Check. Sinon, sortie non tenue : l'exécution continue à l'étape suivante du paragraphe.

**Singularité après un Construct.** Après le Call d'un Construct, `! >> @Continuation` reste la Singularité : la continuation reprend sur un contexte compressé. Le Check évite la suite du paragraphe quand la condition tient et laisse le raisonnement continuer plus loin.

**Un Check seul n'ouvre pas d'aiguillage.** Un aiguillage à plusieurs voies ne suit jamais un Check seul : il suit `{Within}` (§10bis.15), `{Dunn}` (§10bis.13) ou un **Fork de deux Checks** (Établi, Réfuté) (§5.5). Aiguillage : §5.5.

### 3.3 Opérateurs de Composition (5)

| # | Opérateur | Symbole | Sémantique |
|---|-----------|---------|------------|
| 16 | **Union** | `+` | Le meilleur des deux mondes. Combine deux résultats en gardant tout. |
| 17 | **Intersection** | `-` | Les certitudes. Ce que les deux résultats ont en commun. |
| 18 | **Sélection** | `*` | Le meilleur gagne. Choix exclusif. |
| 19 | **Différence** | `/` | Le delta. Ce que l'un des résultats établit et que l'autre n'établit pas ; ce que l'autre n'établit pas est consigné non établi, jamais réfuté. |
| 20 | **Priorité** | `[]` | Groupement. Résolution prioritaire, comme les parenthèses. |

### 3.3bis Opérateurs de Relation (2)

Catégorie nouvelle, distincte des opérateurs de composition. Les opérateurs de composition (`+ - * /`) combinent des **sorties** : `S × S → S`. Les opérateurs de relation **localisent** : ils retournent une **coordonnée du domaine d'entrée** d'un **Fork** dont les **branches** sont `B(1)..B(n)` (chacune une fonction `E→S`) et dont le **domaine d'entrée déclaré** est `E`, `(E→S)^n → E`, et s'écrivent **en préfixe** du Fork.

Ce changement de type est le fondement de leur admission sous P1 (preuve §7.5). `B(k)` et `E` sont de **sortes différentes** (une fonction, son domaine) : une **coordonnée** est un élément de `E`, jamais une branche.

| # | Opérateur | Symbole | Sémantique |
|---|-----------|---------|------------|
| 24 | **Divergence** | `~` | **Verbe : Généraliser.** Coordonnée de E où la divergence inter-branches est **maximale** (argmax). Préfixe d'un Fork. `~` ondule = divergence. |
| 25 | **Convergence** | `^` | **Verbe : Préciser.** Coordonnée de E où la divergence inter-branches est **minimale** (argmin), point d'ancrage. Préfixe d'un Fork. `^` pointe au sommet = convergence. |

> **Verbes de raisonnement.** `^` se lit **Préciser**, `~` **Généraliser**, verbes de *localisation* (saut à l'extremum d'un axe), complémentaires des verbes *thermiques* Digg/Stay/Fly (glisse continue sur l'Intention). Leur objet est la dimension de ramification du Fork : « Préciser Contexte » = `^ C |{ contextes }`, « Généraliser Intention » = `~ I |{ intentions }`, « Préciser Rôle » = `^ R |{ rôles }`.
>
> Convergence = resserrer (Préciser) ; divergence = élargir (Généraliser). Ce sont les **noms de verbe** de `^`/`~`, pas de nouveaux primitifs (compte inchangé : 25).

> **Frontière primitif / Construct.** `~`/`^` sont des **primitifs** (#24/#25), définis **ici et seulement ici**. Le Construct `{Doubt}` (chapitre CONSTRUCTS, §10bis) les **mobilise** pour localiser *où* l'on doute, mais ne les **contient** ni ne les **redéfinit** : **aucun primitif ne migre vers le chapitre CONSTRUCTS**. Le renvoi §3.3bis → §10bis ne porte que sur l'*usage* de `~`/`^` dans le doute relationnel, jamais sur leur définition.

> **Types résultants.**
> ```
> branches : B(1) ... B(n),  n >= 2,  chaque B(k) : E -> S
> ~/^  : (E->S)^n -> E         rend une coordonnée de E
> Axiome O : aucun type commun à E et à S
> ```

> **Lecture du symbole `^`.** Dans une équation, devant un axe et un Fork (`^ C |{ … }`), `^` est l'opérateur Convergence. Dans une signature de type (ex. `(E→S)^n`), hors de toute équation, `^` est l'exposant usuel (produit n-aire). Cette double lecture est désambiguïsée par la position, exactement comme `[]` Priorité vs `[Section]` en-tête de Manifeste (§3.6).
>
> Deux gardes : (i) `^` n'est **pas** un choix exclusif : le choix exclusif est la Sélection `*` (#18) ; (ii) un analyseur lexical ne doit **jamais** traiter `[^` comme le début d'une classe de négation regex : LIA-Code n'a pas de littéral regex, et `^` est le token Convergence (test parser obligatoire).

### 3.4 Règle de Prévalence (opérateurs de composition)

```
[]  >  /  >  *  >  -  >  +
```

Lecture : la Priorité se résout d'abord, puis la Différence, la Sélection, l'Intersection, l'Union. On différencie avant de choisir, on choisit avant de chercher un consensus, on cherche un consensus avant d'agréger.

**Contrainte sur `*` :** l'opérateur Sélection nécessite un Globule de phase A (Attention) accessible dans le scope. `*` sans A = erreur compilateur.

*Les opérateurs de relation (`~`/`^`) ne participent pas à cette chaîne de prévalence : ils se placent **en préfixe d'un Fork** (§7.5), pas dans une expression de composition.*

### 3.5 Éléments Structurels (3)

| # | Élément | Symbole | Sémantique |
|---|---------|---------|------------|
| 21 | **Séparateur** | `:` | Sépare les **éléments** d'une liste ou d'une paire : branches `\|{}`, Contextes `@C()`, entrées `[Doubt]`, éléments de `Check`, champs méta, en-têtes ; dans l'appel d'un Construct, `:` sépare les énoncés des issues, et la virgule les énoncés entre eux et les places (§10bis.0). |
| 22 | **Fork** | `\|` | Préfixe un scope `{}` pour activer le parallélisme. |
| 23 | **Scope** | `{}` | Délimite une portée. Seul = groupement séquentiel. Préfixé par `\|` = branches parallèles. |

> *Le PUID (identité cryptographique du Globule), antérieurement compté ici comme 24ᵉ élément « non syntaxique mais constitutif », est **requalifié** : il est un **attribut de l'exécutant produit par `Code()`** (§5.1), non un élément du lexique. Voir note rétroactive §13.*

### 3.6 Convention des Délimiteurs

| Symbole | Sémantique unique | Contextes |
|---------|-------------------|-----------|
| `[]` | Priorité / Évaluer en premier | Algèbre `[A + B]`, contraintes `[D<0 && $T<72h]`, en-têtes Manifeste `[Constraints]`, modificateurs `Digg[+]`, `W@[-]` |
| `()` | Invocation / Paramétrage | `Code()`, `Check($V : @C : @S)`, `C(ctx)`, `@C(Infrastructure:Tresorerie)` |
| `{}` | Composition / Scope | Séquentiel `{ W3 @I }`, parallèle `\|{ A : B }` |

Chaque type de délimiteur a un seul rôle sémantique partout dans le langage. Les en-têtes Manifeste `[Section]` utilisent `[]` dans un contexte de parsing distinct (format INI), pas de collision, le parser distingue le mode déclaratif (Manifeste) du mode expressif (équation).

### 3.7 Décompte

```
22 symboles    = 10 verbes composition + 5 verbes contrôle
                 + 5 opérateurs composition + 2 opérateurs de relation
 3 structurels = : + | + {}
25 éléments    = vocabulaire complet de LIA-Code
```

> Le PUID n'est pas compté : c'est un attribut produit par `Code()`, pas un élément du lexique (§3.5, §5.1, §13).

> **Conséquence du §2bis et du §10bis.13.** Labels et Jumps ne sont pas des primitives : ce sont des mécanismes du compilateur (§2bis, §15bis). `{Dunn}` est un Construct (§10bis.13). Le compte reste **25**.

---

## 4. Grammaire Formelle (EBNF)

> **Delta.** Les blocs ci-dessous intègrent les productions nouvelles ou modifiées ; le reste de l'EBNF v1.0.0 est inchangé.

### 4.1 Programme

```ebnf
programme         ::= manifeste chapitre_main* pipeline_section chapitre_suite*
                    | pipeline constraint_clause?                (* équation seule, sans Manifeste *)
                    | condensed_header pipeline constraint_clause?
constraint_clause ::= '<<' constraint_expr

condensed_header  ::= identifiant '(' header_field (',' header_field)* ')' ':'   (* LSI(C=Infrastructure, I=Expert), §9.1 *)
header_field      ::= ('C' | 'I') '=' identifiant

manifeste         ::= 'Code(' identifiant ')' '{' meta '}'
meta              ::= meta_champ (',' meta_champ)* ','?     (* >= 1 champ ; virgule terminale optionnelle ; '{}' et '{,}' rejetés *)
meta_champ        ::= 'version' ':' chaine
                    | 'auteur' ':' chaine
                    | 'phase' ':' phase_dcia
                    | 'intention' ':' intention
                    | 'lia' ':' chaine                      (* "1.0.2" ; obligatoire, absent : erreur (§1bis) *)
                    | 'domaines' ':' '[' identifiant (',' identifiant)* ']'
                    | 'contextes' ':' '[' ref_contexte (',' ref_contexte)* ']'
                    | 'Ancillary' '[' identifiant ']' '=' chaine   (* Manifeste d'Outil déclaré : nom de son Code(…), adresse (§10.7) *)
                    | 'max_branches' ':' entier
                    | 'gravity' ':' decimal
                    | 'discovery' ':' discovery_mode
                    | 'output_format' ':' (chaine | 'null')
                    | 'adn_ref' ':' chaine                 (* traçabilité, cf doc transport *)
                    | 'domain' ':' chaine                  (* domaine applicatif *)
                    | 'perspective' ':' chaine             (* rôle de la perspective *)
                    | identifiant ':' valeur                (* clé nue du manifeste, ex. date/hash/parent/licence (§10.2) *)
                    | chaine ':' chaine

chapitre_main     ::= constraints_section | metrics_section | doubt_section | globales_section
                    | workers_section | constructs_section      (* déclarations : avant [Pipeline] *)
                    | chapitre_libre
chapitre_suite    ::= chapitre_libre
chapitre_libre    ::= hypotheses_section | tool_section | section_raisonnement   (* avant ou après [Pipeline] *)

pipeline_section    ::= '[Pipeline]' pipeline constraint_clause?    (* formule d'amorçage, une seule fois *)
constraints_section ::= ('[Constraints]' | '[Main.Constraints]') var_decl*   (* Constantes ; '[Main.X]' : lu comme '[X]', avertissement (§1bis) *)
var_decl            ::= identifiant ':' texte ':' type_var (':' domaine_var)? ('=' valeur_constante)?   (* valeur écrite *)
valeur_constante    ::= '-'? nombre | nombre unite | chaine | identifiant   (* du type déclaré, dans le range ou l'enum ; durée avec unité : 72h *)
type_var            ::= 'float' | 'int' | 'duration' | 'enum' | 'texte'
domaine_var         ::= 'range' '[' borne ',' borne ']' | 'unit' '[' liste_id ']' | 'enum' '[' liste_id ']'
borne               ::= '-'? nombre | identifiant              (* bornes négatives admises *)
liste_id            ::= identifiant (',' identifiant)*
texte               ::= caractere_desc+                  (* description libre, hors ':' et '"' *)
metrics_section     ::= ('[Metrics]' | '[Main.Metrics]') metric_decl*
metric_decl         ::= 'Divg' ':' identifiant
                      | 'regularity' ':' ('C1' | 'Lipschitz')
                      | 'order' ':' identifiant             (* retirée en 1.0.2 : avertissement, ignorée *)
                      | 'Maillage' ':' identifiant ':' identifiant ':' nombre   (* Maillage : E : Procédure : pas *)
globales_section    ::= ('[Globales]' | '[Main.Globales]') globale_decl*   (* Variables globales *)
globale_decl        ::= identifiant ':' texte ':' type_globale (':' domaine_var)? ('=' valeur_constante)?   (* avec ou sans valeur *)
type_globale        ::= type_var | 'texte'
hypotheses_section  ::= '[Hypotheses]' hypothese_decl*
hypothese_decl      ::= identifiant ':' texte              (* hypothèse énoncée en mots *)
workers_section     ::= '[Workers]' worker_decl*                   (* Workers simples, une ligne chacun *)
                      | '[Workers.' identifiant ']' pipeline      (* Worker à corps : son seul paragraphe *)
worker_decl         ::= identifiant ':' identifiant modificateur?    (* « W1 : Reframeur @3 » *)
constructs_section  ::= '[Constructs]'                              (* écrit une fois ; puis les instances *)
                      | '[' ('Guess' | 'Within' | 'Dunn') '.' identifiant ']' export_ligne? pipeline*   (* en-tête d'instance ; un pipeline y est l'entrée de la Linéaire *)
(* doubt_section, doubt_entry, condition, action : définis en §10bis.2 *)
tool_section      ::= '[Tool]' tool_decl+                        (* écrit une fois (§10.7) *)
tool_decl         ::= '[Tool.' identifiant ']' tool_ligne+
tool_ligne        ::= 'Target' ':' identifiant
                    | 'Shell' ':' identifiant
                    | 'Command' ':' chaine                       (* chaîne littérale fixe *)
                    | 'Destructive' ':' ('No' | 'Yes')
                    | 'Export' ':' identifiant                    (* Globale déclarée, sans $ *)
                    | 'ErrorHandler' ':' chaine                  (* facultative ; chaîne littérale fixe *)
                    | 'Input' ':' identifiant                     (* Globale déclarée, passée en argument *)

pipeline          ::= etape (connecteur etape)*
section_raisonnement ::= '[' chemin_section ']' lignes_paragraphe? pipeline
                       | '[' chemin_section ']' lignes_paragraphe   (* en-tête qui ne porte que ses lignes *)
                       | '[' chemin_section ']'                    (* en-tête de groupe sans pipeline *)
                       | '[' identifiant ']'                       (* en-tête seul d'un chapitre de raisonnement : avertissement (§4.7) *)
chemin_section    ::= identifiant ('.' identifiant)+          (* 2 à 8 niveaux (§4.7) ; le premier paragraphe déclare le chapitre *)
lignes_paragraphe ::= decidable_ligne export_ligne? | export_ligne decidable_ligne?
decidable_ligne   ::= 'Decidable'                             (* critère déclaré décidable par le Rédacteur du Manifeste (§10bis.15) *)
export_ligne      ::= 'export' ':' '[' identifiant (',' identifiant)* ']'
(* une ligne qui commence par '[' est toujours un en-tête : un pipeline ne commence jamais par '[' *)
```

> **Désambiguïsation des clés.** L'alternative `meta_champ ::= … | identifiant ':' valeur` ne s'applique qu'aux **clés non réservées**. Sur une clé nommée (`version`, `phase`, `gravity`, `contextes`, …), la **production nommée fait foi** : une valeur mal typée (`phase: 3`, `gravity: "haute"`, `contextes: Infrastructure`) est un **rejet sémantique**, non une dérivation valide (validation séparée, §7.5, Annexe C). `null` se dérive comme `identifiant` (ainsi `parent: null`).
>
> Une clé nue à **valeur liste** n'est pas couverte (`valeur` est scalaire) : aucun cas au §10.2 ; toute future clé nue à liste rouvrirait la question des clés nues.

**Règles du §4.1.**

- **`domaines`, `contextes` qualifiés.** `contextes` admet des références `Domaine::Contexte` (`ref_contexte`, §4.2). Un contexte non qualifié appartient au Domaine appelant.
- **`lia`.** Clé réservée, valeur chaîne (§1bis). Un Livre sans `lia:` : erreur de compilation ; le Composer écrit `lia:`.
- **Chapitres du Main.** Le préfixe `Main.` est l'organisation interne du compilateur (noms complets, WhereAmI, trace) : le rédacteur ne l'écrit plus ; écrit (`[Main.Globales]`), l'en-tête est lu sans préfixe, avec un avertissement. Les paragraphes propres au Main s'écrivent comme des chapitres : `[Constraints]` (Constantes), `[Metrics]`, `[Doubt]`, `[Globales]` (Variables globales), `[Pipeline]` (formule d'amorçage du raisonnement, une seule fois). En interne, `[Globales]` reste `Main.Globales`.
- **Chapitres système.** `[Hypotheses]`, `[Workers]` et `[Constructs]` sont des chapitres qui gardent leur ligne d'en-tête, parce que leur contenu ne porte pas leur nom. Un `[Tool.Nom]` déclare un Outil (§10.7).
- **Valeur d'une Constante**. Une Constante porte sa valeur sur sa ligne de déclaration, dans la section où elle est déclarée : `MaxMemoryUsage : Seuil d alerte RAM : float : range[0,100] = 80`. C'est son affectation unique pour l'exécution du Livre ; la valeur doit être du type déclaré et dans son range ou son enum, sinon erreur de compilation.

  Déclarée en `[Constraints]` sans valeur, c'est un **WORM** : global au Manifeste et à ses enfants, il reçoit sa valeur au Run, une seule fois, comme une Globale : directement par `$Nom = valeur` hors Construct, sous `export:` dans un Construct. Un WORM lu avant son affectation lève une RunTime Error ; affecté deux fois : erreur ; déclaré et jamais affecté dans le Livre : erreur de compilation (§5.11).
- **`[Hypotheses]`.** Une entrée par hypothèse : un nom et l'hypothèse énoncée en mots (`H1 : le tartre favorise l'infarctus`).
- **Workers.** Un Worker **simple** est une ligne sous `[Workers]` (`W1 : Reframeur @3`) ; un Worker **à corps** se déclare par son seul paragraphe `[Workers.Nom]`, sans ligne sous `[Workers]` ; les deux à la fois : erreur de compilation. Ses définitions sont locales.
- **Constructs.** `[Constructs]` s'écrit une fois ; chaque instance s'y déclare par son type et son nom, `[Guess.X]`, `[Within.X]` ou `[Dunn.X]` ; ses sous-paragraphes s'écrivent ensuite `[X.Sous]` (`[X.Operation]`, `[X.CriteresAcceptation]`, `[X.Critere]`, `[X.Dehors]`…). L'en-tête d'instance porte, s'il y a lieu, `export:` et l'entrée de la Linéaire ; les énoncés ne s'y écrivent plus : ils viennent de l'appel (§10bis.0). L'ancienne forme `[Constructs.Guess.X]` est une erreur.
- **Sections de raisonnement.** Style .INI, `[Chapitre.Paragraphe]`, séparateur `.`. Un chapitre de raisonnement est déclaré par son **premier paragraphe** : `[Maitre.Execution]` déclare le chapitre `Maitre` ; l'en-tête seul `[Maitre]` donne un avertissement.
- **Sections en arbre.** Une section peut descendre plus bas : `[A.B.C…]`, comme les niveaux d'un document que l'on visualise en arbre ; la profondeur est au plus 8 (§4.7). Un en-tête de groupe `[A.B]` sans pipeline regroupe les paragraphes qui le suivent.
- **Ordre des chapitres**. Ce qui s'utilise par son nom court se déclare avant : les chapitres du Main, `[Constraints]`, `[Metrics]`, `[Doubt]` et `[Globales]`, et les chapitres système `[Workers]` et `[Constructs]` s'écrivent avant `[Pipeline]` ; `[Workers]` ou `[Constructs]` écrit après `[Pipeline]` est une erreur de compilation (un Livre `lia: "1.0.1"` garde l'ordre de la v1.0.1).

  Une instance s'écrit en entier avant l'instance qui l'appelle, comme une fonction : l'inverse est une erreur de compilation. Une instance qui s'appelle elle-même, ou deux instances qui s'appellent l'une l'autre, sont donc des erreurs (inclusion, pas récursion). `[Hypotheses]` et `[Tool]` peuvent suivre leur usage ; un saut `@label` vers un paragraphe écrit plus bas reste permis.

  Un chapitre de raisonnement s'écrit avant ou après `[Pipeline]`, au choix du rédacteur ; écrit avant, il n'est pas une erreur. `[Workers]` reste toujours avant `[Pipeline]` : de part et d'autre de `[Pipeline]`, seuls les chapitres de raisonnement sont libres.

  Un chapitre de raisonnement écrit avant `[Pipeline]` suit les sections de déclaration (`[Constraints]`, `[Metrics]`, `[Doubt]`, `[Globales]`, `[Workers]`, `[Constructs]`), dont il lit les noms courts ; écrit avant l'une d'elles, il est une erreur de compilation ; un paragraphe de chapitre écrit au milieu des paragraphes d'une instance est admis, avec un avertissement.

  Dans `[Constructs]`, les sous-paragraphes d'une instance suivent leur instance. On impose ce qui est structurel ; le reste, dont l'ordre des chapitres de raisonnement, est au choix du Rédacteur du Manifeste. Une section fixe encore vide est admise par le compilateur. Le Composer affiche le sommaire.
- **Noms réservés.** `Main`, `Pipeline`, `Constraints`, `Metrics`, `Globales`, `Doubt`, `Hypotheses`, `Workers`, `Constructs`, `Guess`, `Within`, `Dunn` et `Tool` ne nomment pas un chapitre de raisonnement : erreur de compilation. Le nom d'une instance de Construct n'est pas aussi un nom de chapitre.
- **En-tête d'instance.** L'en-tête `[Guess.X]`, `[Within.X]` ou `[Dunn.X]` peut porter un pipeline : c'est l'entrée de la Linéaire (`Ex_Dunn_Lineaire`, `Ex_Within_Lineaire`). Les énoncés ne s'y écrivent pas : ils viennent de l'appel (§10bis.0).
- **`export: [...]`.** Réservée aux Constructs : ligne placée dans l'en-tête d'instance, avant son pipeline ; c'est par elle que sortent les valeurs d'un Construct. Dans un Paragraphe qui n'est pas un Construct, `export:` est une erreur de compilation (§5.11).
- **Déclarations locales.** Il n'y a pas de mot de déclaration : une variable locale est déclarée implicitement à sa première affectation, `$Nom = valeur` (§4.2) ; sa place détermine sa portée et son nom interne (§5.11).
- **`Decidable`.** Ligne placée dans le paragraphe `[X.Critere]` d'une instance `{Within}`, une seule fois, avant son pipeline ; elle vaut pour le couple Critère / Dehors (§10bis.15).
- **En-têtes.** Une ligne qui commence par `[` est toujours un en-tête de section ; un pipeline ne commence jamais par `[`. Une ligne de pipeline peut commencer par un opérateur de relation, `~ C |{ … }` ou `^ I |{ … }` : elle déclare un `{Doubt}` relationnel (§10bis.9).
- **Retraits.** `chapitre_section` et `ref_chapitre` (notation `Chapitre::Nom`) restent retirés, ainsi que le mot réservé `Chapitre`.

Exemple (chapitres, Globales) :

```lia
Code(Ex_Chapitres_Globales) {
    version: "0.1.0",
    lia: "1.0.2",
    intention: Analytique
}

[Globales]
    Score : Score de plausibilite : float : range[0,1]
    Hypothese : Hypothese retenue : texte

[Workers]
    W0 : Observation
    W1 : Analyse
    W2 : Synthese
    A : Attention

[Pipeline]
    W0 >> @Examen >> A
[Raisonnement.Examen]
    $Hypothese = W1 >> $Score = W2
```

### 4.2 Étapes et Connecteurs

```ebnf
etape          ::= (expression | scope) modificateur?
                 | check | context_switch | terminal | singularite | construct_appel
                 | aiguillage_nomme | label | saut_thermique | affectation
affectation    ::= variable '=' valeur_affectee                  (* étape à part (§4.7, §5.11) *)
valeur_affectee ::= '-'? nombre | nombre unite | chaine | variable | globule
                 | '[' (variable '>>')? pipeline ']'              (* pipe affecté : une variable peut ouvrir le pipe ; sa sortie devient la valeur ; Call *)
(* expression (§4.4) rend « A + B - C » et le globule (primaire -> globule) atteignables ;
   rend « scope modificateur? » dérivable. *)

globule        ::= identifiant | identifiant '(' parametres ')'
connecteur     ::= '>>'
singularite    ::= '!'
branche        ::= pipeline

modificateur   ::= reframe | digg | fly | rotate | turn | intent_force
                 | verbe_modifie | contraction | constraint_mod | reprise_cond
reframe        ::= '@' entier | '<< D=0' (',' 'R=' entier)?     (* Stay = Reframe(R=0), forme symbolique shump- (§7.9.3) *)
digg           ::= '<< D<0' (',' 'R=' entier)?
fly            ::= '<< D>0' (',' 'R=' entier)?
rotate         ::= '@I'                                          (* @I primitif : aucun réducteur *)
                 | '@I' cibles_i reduce?
                 | '@(' ('-' entier '+' entier | '+' entier '-' entier) ')' reduce?   (* ordre d'écriture = ordre de passage, R5b *)
turn           ::= '@C(' identifiant (':' identifiant)* ')' reduce?     (* coord_ref retiré du Turn (S9b) *)
reduce         ::= op_compo                                    (* réduction de famille déclarée, nue après '}' ou ')', Family(S) -> S *)
intent_force   ::= '@!' (entier | coord_ref)
contraction    ::= '@' '[' op_compo ']'                        (* W@[+], §6.5 *)
constraint_mod ::= '<<' '[' constraint_expr ']'                (* Wi << [cond && D<0], §10bis.3 *)
coord_ref      ::= '_'                                          (* coordonnée localisée par le ~/^ amont *)
(* Reframe @0 = erreur de compilation (dégénéré : zéro tour), même doctrine que le Fork singleton (n >= 2). Par la même parité, 'R=0' ECRIT = erreur de compilation : R est un compteur décompté, jamais écrit à 0 ; Stay = état terminal atteint, forme écrite « << [cond && D=0] » (§7.9.3). *)

scope          ::= '{' pipeline '}'
                 | op_relation axe doubt_prefix? '|{' branche (':' branche)+ '}' sync_modifier?
                 | doubt_prefix? '|{' branche (':' branche)+ '}' sync_modifier?
axe            ::= lettre_axe lettre_axe? lettre_axe?          (* obligatoire en branche relationnelle ; chaque lettre une fois au plus, ordre libre *)
lettre_axe     ::= 'C' | 'I' | 'R'                              (* Contexte, Intention, Rôle (l'Admonestation) ; noms réservés *)
doubt_prefix   ::= '{Doubt}' mask_spec?
mask_spec      ::= '(' binaire ')' ':' '[' 'Digg' ':' binaire ',' 'Fly' ':' binaire ']'
binaire        ::= '0b' bit+
bit            ::= '0' | '1'
op_relation    ::= '~' | '^'                                   (* opérateurs de relation, sans crochets, §7.5 *)
sync_modifier  ::= op_compo                                    (* opérateur nu après '}' *)
op_compo       ::= '+' | '-' | '*' | '/'

context_switch ::= 'C(' (identifiant | coord_ref) ')'
construct_appel ::= '{' identifiant '}' '(' enonce_appel (',' enonce_appel)* (':' issue_appel? (',' issue_appel?)*)? ')'   (* nom court de l'instance ; Call (§10bis.0) *)
enonce_appel   ::= chaine | variable                              (* lié par position aux locales réservées de l'instance *)
issue_appel    ::= label | chaine '>>' label                      (* par position (binaire réfléchi) ou nommée ; place vide : Fallback *)
check          ::= 'Check(' variable ':' label ':' sortie ')'       (* Check discret : True saute, False suit, §3.2 *)
                 | 'Check(' variable ':' label ')'                   (* Check discret sans sortie : branche d'un Fork de deux Checks, pose son bit (§5.5) *)
                 | 'Check(' chaine ')'                               (* Check sémantique : raisonnement, §3.2 *)
sortie         ::= label | (saut_thermique | globule) continuation?   (* label, ou action ; vers un Worker hors Construct : Goto (§5.7) *)
continuation   ::= '>>'? '!' '>>' label                            (* « W1 ! >> @Suite » : Singularité, puis continuation *)
terminal       ::= 'Compute' | 'Go'
saut_thermique ::= ('Digg' | 'Fly') '(' label ')'
aiguillage_nomme ::= '|{' voie_nommee (':' voie_nommee)* '}'     (* après un Construct, sur le nom de l'issue ; une voie seule permise *)
voie_nommee    ::= chaine '>>' label                               (* nom de l'issue, puis label *)
(* label : §4.6 *)
reprise_cond   ::= '<<' ('Digg' | 'Fly') '[' constraint_expr ']'
cibles_i       ::= '{' ref_contexte (':' ref_contexte)* '}'
ref_contexte   ::= identifiant ('::' identifiant)?
```

> **Ordre grammatical du scope relationnel.** `op_relation` (externe, relationnel) **précède** `doubt_prefix` (interne, thermique) : l'ordre d'écriture **est** l'ordre d'exécution *inside-out* (thermique d'abord, relationnel ensuite). La forme inverse `{Doubt} ^ C |{…}` est **non dérivable**. Dans la branche relationnelle, l'`axe` (`C`, `I`, `R`, seuls ou combinés) est **obligatoire** : `^|{…}` sans axe ne se dérive pas.

> `op_relation` est un **préfixe de scope** : il ne s'écrit que devant un Fork `|{ }` (jamais en suffixe). Le Fork porte les branches sur lesquelles porte la Divergence/Convergence (contrôle compilateur, §7.5). `[]` (Priorité) reste un délimiteur.

> **Cardinalité du Fork (n ≥ 2).** La production `(':' branche)+` **force au moins deux branches** : un Fork singleton (`|{ b }`) est une **erreur de compilation**. Double justification : (i) **définitionnelle**, une fourchette a au moins deux dents ; (ii) **formelle**, le champ de divergence `D(x) = max_{i≠j} Divg(Wi(x), Wj(x))` exige une paire `i≠j`, il est vide pour `n=1`, donc `~`/`^` sont indéfinis sur un singleton.

**Règles du §4.2.**

- **Labels.** Un label s'écrit sans guillemets, en position d'étape : `@Paragraphe` (Jump, dans le paragraphe), `@Chapitre.Paragraphe` (Long Jump) ; le Far Jump, seul à changer de Livre, s'écrit `@Livre::Chapitre.Paragraphe` (§5.7). Un label `@A.B.C` sans `::` est toujours un chemin de sections du Livre courant, jamais un nom de Livre suivi d'un chemin.

  Le chemin suit l'arbre des sections (§4.1). Une chaîne n'est jamais un label : seule en position d'étape, elle n'a pas de sens dans le pipeline et n'est pas dérivable. Écriture lexicale : §4.6 ; sémantique : §5.7.
- **Check, `{Within}`, `{Guess}`.** `check` est binaire : Check discret `Check($V : @C : @S)` ou Check sémantique `Check("texte")` (§3.2). Un Check seul n'ouvre pas d'aiguillage : Check discret, tenu, il saute vers la sortie, non tenu, il suit à l'étape suivante ; Check sémantique seul, assertion : tenu, il suit, non tenu, il arrête le pipeline qui le contient (§3.2).

  Un aiguillage à quatre voies naît d'un Fork de deux Checks ; `{Within}` (§10bis.15) et `{Guess}` (§10bis.10) s'appellent par `construct_appel` : leurs issues sont des paragraphes de l'instance, et l'appelant aiguille sur l'issue par les places de l'appel.
- **Affectation.** `$Nom = valeur` est une étape à part entière du pipeline. La valeur est un nombre, une chaîne, une autre variable, le résultat d'un globule, ou la sortie d'un **pipe affecté** `$Nom = [ $Question >> W6 >> W7 ]` : le pipe est un Call ; sa sortie devient la valeur de la Variable.

  L'affectation rend au flux la **valeur affectée** : l'étape suivante la reçoit. Une Constante reçoit sa valeur une seule fois par exécution du Livre ; une Variable se réaffecte (§5.11). La première affectation d'une variable non déclarée la déclare implicitement comme locale. Hors Construct, une Globale s'écrit directement (`$Nom = valeur`) ; dans un Construct, seulement par `export:` (§5.11).
- **Instances nommées.** Toute instance de Construct est nommée, même seule dans le Livre (`[Guess.Nom]`, `[Within.Nom]`, `[Dunn.Nom]`), et s'appelle par son nom court, `{Nom}( … )` ; l'appel est un Call (§10bis.0).
- **Rotate paramétrique.** `@(-n+n)` et `@(+n-n)`, entre parenthèses ; l'ordre d'écriture est l'ordre de passage (R5b, §5.2). Un réducteur s'écrit nu après la `)` : `@(-1+2) +`.
- **`aiguillage_nomme`.** Aiguillage sur le nom de l'issue où l'instance a fini (aussi après un appel sans issues, où il vaut les mêmes issues nommées) ; une voie seule est permise ; une issue non citée continue (§5.5). Il s'écrit avec `|{`, mais ce n'est pas un Fork : la règle « Fork de 2 à 8 branches » ne s'y applique pas.
- **`@I{…}`.** `cibles_i` et `ref_contexte` portent les formes ciblées de `@I` (§3.1, §10bis.12).
- **`construct_appel`.** Appel de `{Guess}` (§10bis.10), `{Within}` (§10bis.15) ou `{Dunn}` (§10bis.13) par le nom court de l'instance : `{Tri}( $Mesure : @Revoir, , @Parier )`. Forme, places et lectures : §10bis.0. L'appel nu et la forme longue sont des écritures retirées.

L'appel à arguments de la v1.0.1, `{Dunn.Nom}( … : … )`, est une écriture retirée en v1.0.2 : erreur de compilation (§1bis).

- **Formes lisibles de Digg et Fly.** Ce sont des Constructs, sans primitif nouveau. Linéaire affichée :

```
{ … } << Digg[constat]   a pour Linéaire   { … } << [constat && D<0]
{ … } << Fly[constat]    a pour Linéaire   { … } << [constat && D>0]
Digg(@P)                 a pour Linéaire   { @P } << D<0
Fly(@P)                  a pour Linéaire   { @P } << D>0
```

Les deux premières formes suivent le Linéaire nominale du §10bis.8. Dans `Digg(@P)` et `Fly(@P)`, l'argument est un label (§4.7). Sémantique des reprises : §5.8.

- **Groupement.** `{ }` est le seul groupement de raisonnement ; `( )` reste le groupement d'expressions (§4.4). La notation `((… >> …) << D<0)` n'est donc pas dérivable ; elle s'écrit `{ { … >> … } } << D<0`.

Exemple (formes lisibles) :

```lia
Code(Ex_Digg_Fly_Lisibles) {
    version: "0.1.0",
    lia: "1.0.2",
    intention: Analytique
}

[Constraints]
    tau : Seuil de solidite : float : range[0,1] = 0.7
[Globales]
    Conf : Solidite du resultat : float : range[0,1]

[Workers]
    W0 : Observation
    W1 : Analyse
    W2 : Synthese
    A : Attention

[Pipeline]
    W0 >> { W1 >> W2 } << Digg[$Conf < $tau] >> @Revue >> A
[Raisonnement.Revue]
    W1 >> Fly(@Revue)
```

Le même manifeste, en Linéaire :

```lia
Code(Ex_Lineaire_Digg_Fly) {
    version: "0.1.0",
    lia: "1.0.2",
    intention: Analytique
}

[Constraints]
    tau : Seuil de solidite : float : range[0,1] = 0.7
[Globales]
    Conf : Solidite du resultat : float : range[0,1]

[Workers]
    W0 : Observation
    W1 : Analyse
    W2 : Synthese
    A : Attention

[Pipeline]
    W0 >> { W1 >> W2 } << [$Conf < $tau && D<0] >> @Revue >> A
[Raisonnement.Revue]
    W1 >> { @Revue } << D>0
```

Exemple (groupement de raisonnement) :

```lia
Code(Ex_Groupement) {
    version: "0.1.0",
    lia: "1.0.2",
    intention: Analytique
}

[Workers]
    W1 : Analyse
    W2 : Synthese
    A : Attention

[Pipeline]
    { { W1 >> W2 } } << D<0 >> A
```

Contre-exemple annoncé (non dérivable) :

```lia
Code(Ex_Groupement_Parentheses) {
    version: "0.1.0",
    lia: "1.0.2",
    intention: Analytique
}

[Workers]
    W1 : Analyse
    W2 : Synthese
    A : Attention

[Pipeline]
    ((W1 >> W2) << D<0) >> A
```

### 4.3 Verbe Modifié (Verbe[op])

```ebnf
verbe_modifie ::= verbe_compo ( '[' op_compo ']' )?
verbe_compo   ::= 'Digg' | 'Fly' | 'Reframe' | 'Rotate' | 'Turn' | 'Fork'
(* Cardinalité : 6 verbes × 4 opérateurs = 24 combinaisons. Zéro nouveau primitif. *)
```

### 4.4 Expressions de Composition

```ebnf
expression    ::= terme (op_union terme)*
terme         ::= facteur (op_inter facteur)*
facteur       ::= atome (op_select atome)*
atome         ::= primaire (op_diff primaire)*
primaire      ::= globule | '[' expression ']' | '(' expression ')'

op_union ::= '+' ;  op_inter ::= '-' ;  op_select ::= '*' ;  op_diff ::= '/'
```

### 4.5 Grammaire des Contraintes

```ebnf
constraint_expr    ::= constraint_term ( '&&' constraint_term )*
                     | constraint_term ( '||' constraint_term )*
constraint_term    ::= '[' constraint_expr ']' | constraint_atom
constraint_atom    ::= term comparator value | term ('=' | '!=') symbolic_value
term               ::= variable | grandeur | metric_call
grandeur           ::= 'D'                                       (* delta thermique : D<0, D>0, D=0 ; seule grandeur écrite sans `$` *)
metric_call        ::= identifiant '(' arg (',' arg)* ')'      (* Divg(B(1), Sigma[-]), §10bis.7 *)
arg                ::= identifiant | 'B(' entier ')' | fork_agg
fork_agg           ::= 'Sigma' '[' op_compo ']'                (* agrégat du Fork, Sigma[-] *)
comparator         ::= '<' | '>' | '<=' | '>=' | '=' | '!='
variable           ::= '$' identifiant ('.' identifiant)*      (* toute variable lue ou écrite porte `$` ; le Rédacteur du Manifeste écrit le nom court (§5.11) *)
value              ::= '-'? nombre | nombre unite | variable    (* variable = seuil symbolique déclaré, ex. $eps, $tau ; lecture de X = Y : §4.5 *)
symbolic_value     ::= identifiant
unite              ::= identifiant
```

**Règle de précédence :** le mélange de `&&` et `||` sans crochets `[]` est interdit (le parser rejette). Ceci force la clarté.

**Ambiguïté `X = Y`.** Dans `constraint_atom ::= term comparator value | term ('=' | '!=') symbolic_value`, `=` appartient à `comparator` et `value` admet `variable`. Toute écriture `X = Y`, où `Y` est un identifiant, se dérive donc de deux façons : (a) comparaison de `X` à un seuil `Y`, qui doit alors être une variable déclarée ; (b) `X` prend la valeur d'énumération `Y`, qui doit alors appartenir au domaine de `X`.

L'analyse Earley retient (a) ; le contrôle statique « variables du `[Doubt]` déclarées » échoue alors à tort sur une égalité d'énumération. L'ambiguïté est héritée de la v1.0.0. Portée : niveau discret seulement (§11.3).

Lecture d'un atome `X = Y` ou `X != Y`, où `Y` est un identifiant. La grammaire n'est pas changée ; la lecture dépend du type déclaré de `X`.

1. Si `X` est déclarée de type `enum` et si `Y` appartient au domaine de `X`, l'atome teste la valeur d'énumération de `X` (égalité ou différence).
2. Sinon, l'atome compare `X` au seuil `Y`, et `Y` DOIT être une variable déclarée.
3. Si `Y` appartient au domaine de `X` et est aussi une variable déclarée, l'atome est rejeté : erreur de compilation.

Cette lecture relève du niveau discret (§11.3) : elle se décide à partir des seules déclarations.

**Variables marquées par `$`.** Toute variable lue ou écrite porte `$`, des deux côtés d'une comparaison : `$Conf < $tau`. Seul le delta thermique `D` s'écrit sans `$`. Ne portent pas de `$` : les noms appelés (Workers, globules), les noms déclarés dans `[Constraints]`, `[Globales]` ou `[Metrics]`, et les listes `export:`.

Une grandeur écrite sans `$` dans une contrainte est une erreur. Avec `$`, un seuil s'écrit `$Y` et une valeur d'énumération `Y` sans `$` : `X = $Y` ne se dérive plus que comme comparaison à un seuil, `X = Y` que comme valeur d'énumération. La lecture par le type déclaré (règles 1 à 3 ci-dessus) est gardée.

### 4.6 Éléments Lexicaux

```ebnf
identifiant   ::= lettre (lettre | chiffre | '_')*
entier        ::= chiffre+
decimal       ::= entier '.' entier
chaine        ::= '"' caractere* '"'
label         ::= '@' chemin_label | '@' nom_livre '::' chemin_label    (* chemin de sections ; Far Jump avec '::' *)
chemin_label  ::= identifiant ('.' identifiant)*                    (* 1 à 8 niveaux (§4.7) *)
nom_livre     ::= identifiant                                       (* nom de Code(…), casse stricte (D135) *)
phase_dcia    ::= 'D' | 'C' | 'I' | 'A'
intention     ::= 'Analytique' | 'Technique' | 'Curieux'
                 | 'Equilibre' | 'Imaginatif' | 'Prospectif' | 'Delirium' | entier
nombre         ::= entier | decimal
parametres     ::= (identifiant '=' valeur) (',' identifiant '=' valeur)*
valeur         ::= nombre | chaine | identifiant
discovery_mode ::= 'off' | 'ask' | 'auto'
lettre         ::= 'a'..'z' | 'A'..'Z'
chiffre        ::= '0'..'9'
caractere      ::= (* tout caractère sauf '"' *)
caractere_desc ::= (* tout caractère sauf ':' et '"' *)
```

Le jeton `::` sépare le Domaine du Contexte (`Domaine::Contexte`) et, dans un label, le Livre du chemin (`@Livre::Chapitre.Paragraphe`, Far Jump). Le `.` sépare les niveaux d'un chemin de section ou de label. Un label commence par `@` suivi d'une lettre ; après `@`, la plus longue correspondance s'applique et les noms réservés ne sont jamais des labels (§4.7) : `@I` et `@I{…}` restent Rotate, `@C(…)` Turn, `@N` Reframe, `@!N` Intent-Force, `@(-n+n)` et `@(+n-n)` Rotate paramétrique, `@[op]` la contraction. `$` suivi d'un identifiant est une variable (§4.5). `identifiant` reste ASCII strict, inchangé.

**Commentaire.** On fait un Trim des espaces de tête de la ligne (les espaces seulement), puis on regarde si `#` est le premier caractère de ce qui reste : si oui, la ligne est un commentaire. Un commentaire peut donc être indenté, y compris dans une forme Linéaire.

Un `#` qui vient après autre chose que des espaces (par exemple en fin de ligne, après une équation) est refusé : il n'y a pas de commentaire en fin de commande. `doubt_comment` (§10bis.2) et `text_to_eol` sont retirés.

### 4.7 Règles statiques

Règles contrôlées hors EBNF. Sauf mention, une règle non tenue est une erreur de compilation. La table complète des contrôles du compilateur, avec leurs codes, est dans le CookBook du compilateur v1.0.2 (§14) ; elle ne fait pas partie de la spec.

| Règle |
|---|
| Fork de 2 à 8 branches ; `max_branches` ≤ 8 |
| `@I{…}` : 1 à 8 cibles ; `@I` ne termine jamais une équation ; `{Guess}` falsifiable suit `@I` |
| Réducteur après `@I` : seulement sur la forme réductible `@I{…}` ; après un `@I` primitif, après `@I{C}` à une seule cible, ou après un `@I{…}` dont une cible est qualifiée `D::C` (jamais prévue : c'est le primitif `@I`) : erreur |
| `domaines` déclaré si Domaines ou `@I{…}` ; tout `D` de `D::C` dans `domaines` ; toute cible de `@I{…}` dans `contextes` |
| Aiguillage à plusieurs voies : par `{Within}` (trois issues), par `{Guess}` (deux issues et un repli), par `{Dunn}` (quatre issues) ou par un Fork de deux Checks (quatre voies, 00, 01, 11, 10 ; ou trois voies, 01, 11, 10, quand le 00 n'a pas de voie et rend la main, comme dans la Linéaire de `{Within}`) ; un Check seul n'en ouvre pas : tenu, il saute ; non tenu, il suit |
| Un Check seul suivi d'un Fork en attente d'aiguillage est une erreur : l'aiguillage à quatre voies s'écrit comme un Fork de deux Checks |
| Fork de deux Checks à `@SiTenu` fermé par un Sync : admis, avec un avertissement qui conseille un `{Within}` (S8b) |
| Pas de Sync sur un aiguillage exclusif |
| Sync et réducteur : opérateur nu après `}` ou `)` ; `}[op]` dans un Livre `lia: "1.0.2"` : erreur, le compilateur propose `} op` |
| `Check(…)` n'accepte aucun modificateur, y compris en dernière étape du `[Pipeline]` : `Check(…) << D<0` y est refusé |
| Check explicite avant tout aiguillage ; `W4` n'est pas un Check implicite |
| Label de forme `@chemin` ou `@Livre::chemin` ; section de profondeur au plus 8, chemin de label de 1 à 8 niveaux ; `@A.B.C` sans `::` est toujours un chemin de sections |
| Label court : résolu du chapitre courant vers le Livre ; plusieurs paragraphes de même nom court visibles au même niveau : erreur, le Rédacteur du Manifeste écrit le nom long |
| Cible d'un Long Jump : un début de Paragraphe ; jamais l'intérieur d'un autre Paragraphe ni d'une instance de Construct |
| Depuis une instance de Construct : Long Jump, Far Jump ou saut thermique vers l'extérieur : erreur ; Jump dans l'instance : permis |
| Une ligne qui commence par `[` est toujours un en-tête de section ; une ligne de pipeline ne commence jamais par `[` |
| `C`, `R` et `I` sont des noms réservés (axes du `{Doubt}` relationnel) : aucun Worker, Contexte ou label ne les porte |
| Noms réservés : `Main`, `Pipeline`, `Constraints`, `Metrics`, `Globales`, `Doubt`, `Hypotheses`, `Workers`, `Constructs`, `Guess`, `Within`, `Dunn`, `Tool` ne nomment pas un chapitre de raisonnement ; le nom d'une instance n'est pas un nom de chapitre |
| Chapitre de raisonnement écrit avec un en-tête seul (`[Maitre]`) : avertissement |
| Aucun label ne porte un nom de la grammaire ou défini à la compilation : verbes et mots-clés, Workers, Contextes, Domaines, variables ; `@I` et `@C` ne sont jamais des labels |
| Nom unique : un nom (section, label, Worker, Constante, Globale, nom d'instance de Construct) se déclare une seule fois dans sa portée ; une seconde déclaration est une erreur ; un même Construct figure plusieurs fois sous des noms d'instance différents |
| Constante : reçoit sa valeur une seule fois par exécution du Livre, écrite sur sa ligne de déclaration ; valeur écrite hors type, range ou enum : erreur ; WORM (déclaré en `[Constraints]` sans valeur) : affecté au Run une seule fois ; lu avant son affectation : RunTime Error ; affecté deux fois : erreur ; jamais affecté dans le Livre : erreur de compilation ; Variable : réaffectable (§5.11) |
| Toute instance de Construct est nommée, même seule dans le Livre ; elle se déclare sous `[Constructs]` par `[Guess.Nom]` ; ses sous-paragraphes s'écrivent `[Nom.Sous]` ; l'ancienne forme `[Constructs.Guess.Nom]` : erreur |
| Appel d'un Construct : `{Nom}( énoncés : issues )`, par le nom court de l'instance ; appel nu, énoncé dans l'en-tête de l'instance : erreur ; places d'issue par position en plus ou en moins du nombre d'issues du Construct : erreur ; nombre d'énoncés autre que celui du Construct, un ou trois avec ses critères pour `{Guess}` et `{Within}`, deux pour `{Dunn}` : erreur ; forme longue et appel par `@Nom` : erreur |
| Opération d'un `{Guess}` : dans `[Nom.Operation]` seulement |
| Issues : `{Within}` : `Dehors` (01), `Incertain` (11, ou le défaut S3), `Dedans` (10) ; `{Guess}` : `PariRefute` (01), `PariTenu` (10), repli `PariNonEtabli` (00, toujours écrit, vide au besoin) ; `{Dunn}` : `NonEtabli`, `Refute`, `Incertain`, `Tenu` ; cas 11 d'un `{Guess}` seul : erreur d'exécution |
| Défaut S3 du 11 de `{Within}` sans `Critere_Detail` écrit (ni `Incertain`) : erreur ; `{Guess}` sans `[Nom.PariNonEtabli]` : erreur |
| Saut vers une issue ou un repli d'instance depuis l'extérieur : erreur |
| Aiguillage nommé : après tout Construct, sur le nom de ses issues ; une voie seule permise ; un nom qui n'est pas une issue du Construct : erreur, sauf `"NonEtabli"` après un `{Within}`, qui reçoit son 00 |
| `{Within}` et `{Guess}` : le paragraphe `<Critère>_Dehors`, écrit par le rédacteur, est exigé quand les critères ne sont pas passés à l'appel |
| Ligne `Decidable` : une fois, dans `[Nom.Critere]` d'une instance `{Within}`, avant le pipeline ; ailleurs : erreur |
| `{Within}` : le cas 00 n'est pas signalé à la compilation ; au Run, il est consigné dans la trace (RunTime Error si `Decidable`) |
| Critères de `{Guess}` et `{Within}` : ne lisent jamais une Variable ; Constante, ou texte explicite passé à l'appel (GF5) ; énoncé ou critère utilisé en plusieurs endroits du Livre : Constante ; un même texte dans plusieurs appels : erreur ; critères à la fois en paragraphes et à l'appel : erreur |
| Toute variable s'écrit `$nom` |
| Un `$nom` court est une locale du Paragraphe (ou de l'instance), déclarée implicitement par sa première affectation ; son nom interne, recomposé par `WhereAmI`, n'est jamais écrit par le rédacteur ; une Constante ou une Globale se lit par son nom court ; le nom long d'une locale lu ailleurs que dans son Paragraphe : erreur ; `$Livre::…` est refusé |
| Variable lue par un Check hors de sa portée : erreur |
| Dans un Construct, écriture d'une Globale ou d'un WORM hors `export:` : erreur ; `export:` dans un Paragraphe qui n'est pas un Construct : erreur, le message dit que `export:` est réservé aux Constructs ; affectation d'une Globale ou d'un WORM dans `[Pipeline]` : erreur ; hors Construct, une branche de Fork n'écrit ni Globale ni WORM ; plusieurs branches qui proposent la même Globale par `export:`, sous un opérateur de Sync qui ne peut pas rendre une valeur de son type (`} +` sur deux `float`) : erreur (GF3) |
| Variable écrite dans un Construct et lue après le Call sans `export:` : erreur ; `export:` d'un sous-paragraphe d'instance qui diffère de celui de l'en-tête : erreur ; identique : avertissement |
| Livre enfant : Globale homonyme d'une Globale du parent : erreur, sauf déclaration identique |
| Tout label du Livre a sa section, sinon le Livre est refusé |
| Far Jump vers un autre Livre : validé sous réserve, contrôlé au Compute de l'enfant |
| En-têtes de section uniques : un en-tête écrit deux fois est une erreur dès l'écriture (parseur) |
| Paragraphe ou Construct jamais consommé : erreur, sauf s'il est visé de l'extérieur par un Far Jump (contrôlé au Compute de l'enfant) ou, dans un Manifeste d'Outil, par le Call d'un Manifeste appelant ; une instance est consommée par son appel, ses issues aussi ; les Workers et les en-têtes de groupe sans pipeline ne sont pas concernés |
| Même Globale déclarée de façon identique dans tout le Working Set |
| Tout nom exporté est déclaré dans `[Globales]`, ou comme WORM dans `[Constraints]` ; vu des autres Paragraphes à la sortie de l'instance qui l'exporte ; hors Construct, une écriture directe est vue aussitôt |
| `!` en tête de tout pipeline (`[Pipeline]`, Paragraphe, branche de Fork, bloc, pipe affecté) : erreur (§3.1) |
| Issues d'un appel par position et par nom dans le même appel : erreur (§10bis.0) |
| Critère d'un Check discret réduit à un Worker seul, sans la comparaison écrite : admis, avec un avertissement qui conseille `Mesure << [$V > $Seuil]` (§3.2) |
| Chapitre de raisonnement écrit avant une section de déclaration (`[Constraints]`, `[Metrics]`, `[Doubt]`, `[Globales]`, `[Workers]`, `[Constructs]`) : erreur (§4.1) |
| Un Worker : une ligne sous `[Workers]` ou son paragraphe `[Workers.Nom]`, jamais les deux |
| `Livre @I(…)` ne s'écrit pas : on écrit un Call du Livre, puis `@(-n+n)` |
| Argument de `Digg(@P)` / `Fly(@P)` contrôlé comme un label |
| `~`/`^` sur un E continu sans ligne `Maillage` en `[Metrics]` : erreur |
| `@C(_)` : erreur ; seul `C(_)` relocalise le Contexte (S9b) |
| Clé `lia` réservée (valeur chaîne) ; Livre sans `lia:` : erreur ; écriture 1.0.2 dans un Livre `lia: "1.0.1"` : refusée |
| Range : bornes signées admises, `a ≤ b` |
| En-tête écrit avec le préfixe interne `Main.` (`[Main.Globales]`) dans un Livre `lia: "1.0.2"` : lu comme `[Globales]`, avertissement |
| Manifeste d'Outil : un chapitre `[Tool]` et un Construct ou un `@I` dans le même Livre : erreur (GF4) |
| Manifeste d'Outil : `Go` écrit, ou `[Pipeline]` qui ne finit pas par `Compute` : erreur ; le message dit que le Manifeste est une bibliothèque de fonctions, donc sans `Go` |
| Ligne `order :` en `[Metrics]` : retirée, avertissement ; les ex aequo se départagent par l'ordre d'écriture |
| Atome `X = Y` / `X != Y` : lecture par le type déclaré de `X` ; rejet si `Y` est à la fois valeur d'énumération de `X` et variable déclarée |
| Seconde définition, ou nom du Livre écrit sans respecter sa casse : erreur de vérification au Compute, avant le Go ; nom du Livre dans un label ou un Far Jump : écrit casse comprise |
| Au Compute du Manifeste appelant, le Livre trouvé à l'adresse d'un `Ancillary` porte le nom déclaré ; sinon, erreur bloquante (§10.7) |

---

## 5. Sémantique Opérationnelle

### 5.1 Modèle d'Exécution

L'unité d'exécution est le **Globule** : un processus autonome caractérisé par des **attributs** (produits à sa déclaration par `Code()`, non par le lexique) :

```
Globule = {
    PUID        : identifiant unique cryptographique (attribut d'identité, produit par Code(), HORS LEXIQUE)
    MasterCode  : le code LIA-Code du globule
    Prompt      : le contexte injecté
    Intention   : profil thermique nommé (1-7)
    Phase       : D | C | I | A
}
```

> Le PUID, l'Intention et la Phase sont des **attributs de l'exécutant**, pas des éléments du langage. Le PUID est l'identité que `Code()` confère au Globule ; il n'apparaît dans aucune équation et n'est manipulé par aucune règle de réduction. Il ne fait donc pas partie du lexique des 25 éléments (correction de catégorie, voir §13).

### 5.2 Règles de Réduction

**R1. Flow (>>)** : `G1 >> G2` → exécuter G1, passer le résultat à G2.
**R2. Digg (<< D<0)** : `G << D<0` → ré-exécuter G avec T' = T − |D|. D est un delta direct.
**R3. Fly (<< D>0)** : `G << D>0` → ré-exécuter G avec T' = T + D.
**R4. Reframe (@N)** : `G @N` → exécuter G en N tours rétroactifs sur l'entrée (Sortie(k)→Entrée(k+1)), sans accumulation de sortie ; une seule sortie finale (×1).
**R5. Rotate (@I)** : `G @I` → exécuter G en mode Delirium (T → 0.99).
**R5b. Rotate paramétrique (@(-n+n), @(+n-n))** : `G @(-2+2)` → depuis l'Intention courante, la même hypothèse est rejouée sur le spectre d'Intention [I−2, I+2], par pas de ΔT = 0,15, de deux deltas en négatif (`<< D<0`) à deux deltas en positif (`<< D>0`) : |min| + |max| = 4 arêtes à reparcourir, l'Intention courante étant déjà parcourue.

**Ordre de passage.** L'ordre d'écriture est l'ordre de passage : `@(-n+n)` commence par les deltas négatifs (le détail d'abord), `@(+n-n)` par les deltas positifs (la hauteur de vue d'abord). Les bornes [1, 7] sont les sept Intentions (§8.2) : hors bornes, le compilateur force le minimum à T = 0,05 et le maximum à T = 0,95 ; ce n'est ni une erreur ni une troncature.

**Palier saturé.** Un palier saturé n'est parcouru qu'une fois, avec un avertissement : depuis T = 0,20, `@(-2+2)` fait 3 arêtes.

**Rejouer un autre Livre.** Pour rejouer un autre Livre sur un spectre d'Intention, on appelle le Livre, puis on écrit `@(-n+n)` : la forme `Livre @I(-n+n)` n'existe pas.

**Compte des instructions.** Le budget se compte en **instructions LIA-Code exécutées** : chaque étape exécutée compte une instruction, Check, Fork, Call, affectation, saut et arête ; une branche de Fork compte ses propres étapes. Une arête vaut une instruction : le budget D1 d'un Rotate est |min| + |max| ; `@(-2+2)` en compte 4.

**Sauts et budget libre.** Tout saut (Jump, Long Jump, Far Jump) compte une instruction ; le Far Jump ouvre en plus le budget propre du Livre enfant, contrôlé à son Compute. Le budget est **libre** : un Livre ne déclare pas de plafond ; on compte la dépense, en instructions exécutées.

**D1, borne de terminaison.** Le budget thermique D1 (§10bis.4) n'est pas ce plafond : il reste une **borne de terminaison**, avec les 8 itérations de l'acquisition (§10bis.13) et les 8 niveaux d'appel.

**R5c. Turn (@C)** : `G @C(Infrastructure:Tresorerie:Strategie)` → exécuter G une fois par Contexte (balayage séquentiel, évaluations indépendantes) ; résultats accumulés, délivrés en fin.
**R5d. Context switch (C())** : à partir du switch, le Contexte courant change pour la suite du pipeline.
**R5e. Intent-Force (@!N)** : `G @!2` → Intention VERROUILLÉE, 1 branche, coût unitaire.
**R5f. Singularité (!)** : marque un point d'inflexion ; le contexte est compressé (gravity locale = 1.0).
**R6. Fork** : `|{ G1 : G2 : G3 }` → exécuter en parallèle (async). Un Fork de deux branches se ferme par les opérateurs de Sync, sans règle propre. Exception : dans l'aiguillage d'un Fork de deux Checks (Linéaire de `{Guess}`, de `{Within}`, de `{Dunn}`), les deux Checks peuvent s'évaluer en parallèle, mais le Goto ne part qu'après les deux (barrière d'évaluation, §5.7, §10bis.10).
**R7. Sync (fermeture de `|{}`)** : `}` union (défaut), `} +` union explicite, `} -` intersection, `} *` sélection (Globule A requis), `} /` différence ; l'opérateur s'écrit nu après `}` (§3.1).
**R8. Check** : **producteur de verdict**, binaire. Le **Check discret** `Check( $V : @Comparaison : @SiTenu )` compare une valeur à une autre, à un seuil, à une cible numérique ou binaire ; il rend **TENU / NON TENU** : TENU saute vers `@SiTenu` (Goto) ; la sortie non tenue se lit **non tenu** (NonTenu et Ko ont le même sens) : l'exécution suit à l'étape suivante (§3.2).

**Check seul.** Un Check discret seul dont la variable comparée n'a pas de valeur au Run lève une RunTime Error (R8b) ; l'assertion d'un Check sémantique seul (ci-dessous) arrête le pipeline, elle ne lève pas d'erreur. Le **Check sémantique** `Check("c")` fait appel au raisonnement ; il n'a pas de sortie écrite, sa sortie attendue est « tenu » : tenu, l'exécution suit ; non tenu, le pipeline qui le contient s'arrête, comme ci-dessous, quelle que soit sa place.

**Pas d'aiguillage.** Un Check seul n'ouvre jamais d'aiguillage.

**Verdict en dernière étape.** Un verdict non tenu en **dernière étape**, sans étape qui suive, arrête seulement le pipeline qui le contient : dans une branche de Fork, la branche s'arrête seule et ne livre rien, les autres branches continuent (§7.6) ; à la racine, l'équation s'arrête, verdict consigné dans la trace.

**Origine du non établi.** Dans un verdict, le résultat « non établi » vient d'un 00 (Fork de deux Checks, `{Within}`, `{Guess}`, `{Dunn}`) ; un `@I` épuisé rend aussi « non établi » au cadre appelant (§5.6). **Captation** : `{Within}` (§5.5, §10bis.15) et `{Dunn}` (§10bis.13).

**Verdict de `{Guess}`.** Le handler `.on` est retiré (§5.4). Dans `{Guess}`, le verdict est câblé vers ses sorties (§10bis.10) : **TENU** (preuve) = garant de continuité (`@PariTenu`) ; **RÉFUTÉ** (réfutation construite : un contre-exemple établi) = point d'entrée d'un `{Doubt}` (relationnel ou thermique), écrit dans le paragraphe de la sortie `@PariRefute` ; ni preuve ni réfutation : repli `PariNonEtabli` ; les deux à la fois : erreur d'exécution (§10bis.10).

**R8b. Valeurs absentes et trace.** Un critère qui lit un seuil sans valeur au Run lève une **RunTime Error**. Un Check discret **seul** dont la variable comparée n'a pas de valeur au Run lève une **RunTime Error** : il ne rend pas « non tenu » et ne suit pas. Dans un `{Guess}` ou un `{Within}`, une mesure absente reste **non tenue**, donc 00 : « on ne sait pas » s'y dit ainsi. La trace garde la **valeur exacte jugée** par chaque Check, et chaque affectation d'une Variable.

**R9. Compute** : vérifier la syntaxe et compiler le pipeline en l'état.
**R10. Go** : lancer l'exécution. Irréversible.
**R11. Verbe[op]** : le verbe fournit la direction thermique, l'opérateur la stratégie de composition du résultat. Composition de deux primitifs existants, notation compacte.

**R12. Opérateurs de relation** *(Fork requis ; relation en préfixe)*

```
~ axe |{ W1 : … : Wn }  →  argmax_{x : E} max_{i≠j} Divg(Wi(x), Wj(x))   (coordonnée de E ; axe = C, I, R, seuls ou combinés)
^ axe |{ W1 : … : Wn }  →  argmin_{x : E} max_{i≠j} Divg(Wi(x), Wj(x))   (coordonnée de E ; axe = C, I, R, seuls ou combinés)
```

> Précondition (R12) : `~`/`^` **préfixent un Fork**. E est le **domaine d'entrée déclaré** du Fork, **fini** : par énumération, ou par le maillage déclaré d'un E continu (ligne `Maillage` en `[Metrics]`, §7.5) ; les branches `B(1)..B(n)` sont des fonctions `E→S` de domaine commun `E`, pas l'ensemble des branches. `Divg` = métrique déclarée en `[Metrics]`. Hors d'un Fork : indéfini (erreur compilateur). Détails et fondement : §7.5.

Exemple (R8, Check sémantique en dernière étape d'une branche de Fork : si `Check("c")` ne tient pas, la branche de W1 ne livre rien, W2 continue, la Sync opère sur ce qui existe) :

```lia
Code(Ex_R8_Branche) {
    version: "0.2.0",
    lia: "1.0.2",
    intention: Technique
}

[Workers]
    W1 : Analyse
    W2 : Etude
    A : Attention

[Pipeline]
    |{ W1 >> Check("c") : W2 } + >> A
```

### 5.3 MetaContext : Agrégateur de Données Virtualisées

Le MetaContext DÉDUIT les Contextes par agrégation de sources hétérogènes :

| Protocole | Source | Forme |
|-----------|--------|-------|
| `phoenix://` | Base de connaissance | `phoenix://<source>/<clé>` |
| `web://` | Recherche web temps réel | `web://search/<requête>` |
| `file://` | Documents locaux | `file://<chemin>` |
| `sirh://` | Systèmes d'information métier | `sirh://<ressource>` |

**Résolution des références.** Le compilateur résout les références virtualisées et les agrège en MetaContext unifié avant de déduire les Contextes.

### 5.4 Auto-correction par Digg thermique : *(renvoi EDM)*

> La forme v1.0.0 `.on("divergence_detected") { Digg(self, 0.3) }` est un élément EDM (Event Driven Manifeste, asynchrone) ; son Digg automatique contredit « aucun contrôle implicite » (§2bis). Le §5.4 devient un renvoi à EDM (§15). Divergence et convergence se détectent en synchrone : `Divg` en `[Metrics]`, `~`/`^`, `Check`.

### 5.5 Aiguillage : Check, Fork de deux Checks, `{Within}`, `{Dunn}`

**Check.** Le Check est binaire, discret ou sémantique (§3.2). Check discret : tenu, il saute vers `@SiTenu` ; non tenu, il suit à l'étape suivante. Check sémantique seul : tenu, il suit ; non tenu, il arrête le pipeline qui le contient. Un Check seul n'ouvre pas d'aiguillage à plusieurs voies.

**Fork de deux Checks.** Deux Checks posés en Fork, l'un pour (preuve, Dedans), l'autre contre (réfutation, Dehors), donnent un masque de deux bits : le Pour s'écrit toujours dans la branche de gauche, le Contre dans celle de droite ; un Check tenu pose le bit de sa position : le bit de gauche est donc le Pour, le bit de droite le Contre.

**Lecture du masque.** Le masque se lit en binaire réfléchi et ouvre quatre voies, toujours écrites dans l'ordre **00, 01, 11, 10** : 00 Frustration (ni l'un ni l'autre), 01 Contre seul, 11 Surprise (les deux tiennent : l'absurde, dont le raisonnement ne tire rien), 10 Pour seul. L'état 11 n'existe qu'au niveau d'un Fork de deux Checks.

**Aiguillage à plusieurs voies.** Les voies multiples viennent des Constructs. Un Construct est une fonction appelée par un Call (§10bis.0) : son issue s'exécute dans son instance, puis l'instance rend la main par le Return implicite, et l'exécution reprend à l'étape écrite après l'appel ; une place de l'appel qui porte un label est un Goto, sans retour (dans une branche de Fork fermée par un Sync, un Call, §5.7) : l'étape écrite après l'appel ne suit que les issues sans place (Fallback, §10bis.0).
- `{Within}` (§10bis.15) : Fork de deux Checks, Dedans et Dehors, comme `{Dunn}` sans les relances. Issues de l'instance, en binaire réfléchi : `Dehors` (01, Dehors seul tient), `Incertain` (11, les deux tiennent ensemble : la frontière, la Surprise ; la nouveauté est dans les arêtes), `Dedans` (10, Dedans seul tient).

  Ni l'un ni l'autre (00) : l'instance rend la main par le **Return implicite « non établi »**, sans issue nommée ; au Run, c'est une erreur d'exécution si le critère est marqué `Decidable` ; sinon le « non établi » est consigné.
- `{Dunn}` (§10bis.13) : Fork de deux Checks ; les deux bits forment le masque, lu en binaire réfléchi (00, 01, 11, 10), et donnent quatre issues.

**Aiguillage sur l'issue.** L'appelant aiguille sur l'issue où l'instance a fini par les places de l'appel, par position (`{A1}( $Mesure : @Derniere_Chance, , @Suite )`) ou par le **nom de l'issue** (`{A1}( $Mesure : "Dehors" >> @Derniere_Chance, "Portee" >> @Elever )`) (§10bis.0).

**Issue d'une instance.** L'issue est le **paragraphe d'issue réservé** où l'instance a fini (`Dedans`, `Dehors`, `Detail`, `Portee`, `PariTenu`…) ; un Jump interne ou un Worker appelé dans l'instance ne change pas l'issue. Une **issue nommée seule** est permise (`{A1}( $Mesure : "Portee" >> @Portee )`).

**Issue non citée.** Une issue non citée **continue** : l'exécution passe à l'étape écrite après l'appel. Après un 00 de `{Within}`, l'instance n'a pas de paragraphe d'issue : l'appelant peut écrire une issue nommée `"NonEtabli"`, qui reçoit ce 00 (avec un critère `Decidable`, ce 00 est une erreur d'exécution et la voie n'est pas prise) ; sans elle, il continue après l'appel.

**Issue vide.** Une issue qui ne fait que rendre la main s'écrit vide, réduite à son en-tête (`[A1.Dehors]`). Un en-tête `[A.B]` vide se lit selon le lieu : dans une instance, c'est une issue qui rend la main ; ailleurs, c'est un en-tête de groupe.

**Linéaire en bits de `{Within}`.** Le compilateur écrit la Linéaire de `{Within}` en bits : les deux Checks n'ont pas de `@SiTenu` ; un Check tenu pose le bit de sa position (gauche Dedans, droite Dehors), non tenu, il le laisse à 0 ; aucun Goto ne part avant que les deux bits soient posés ; le masque aiguille ensuite, par des Jumps dans l'instance : 01 `Dehors`, 11 `Incertain`, 10 `Dedans`, 00 Return implicite « non établi » (ou erreur d'exécution si le critère est `Decidable`).

**Fork de deux Checks à `@SiTenu` fermé par un Sync.** Cette forme reste admise : chaque `@SiTenu` est un Call dont le retour va au Sync ; un Check tenu pose son bit et appelle son `@SiTenu`, non tenu, il pose 0 et ne livre rien ; seul le masque aiguille, l'exécution ne sort jamais du Fork par un `@SiTenu`. Le compilateur émet un avertissement qui conseille d'écrire un `{Within}`.

**Règle de réduction de l'aiguillage.** L'aiguillage exclusif est un **Construct**, pas un primitif : il se réduit au Fork de deux Checks, à la Sync `+` et aux Jumps de l'instance (§5.7). (1) Les deux Checks sont évalués avant que parte une voie : c'est la barrière d'évaluation.

(2) La Sync `+` des deux verdicts rend le masque de deux bits : bit de gauche, le côté Tenu (Pour, Dedans, preuve) ; bit de droite, l'Opposable (Contre, Dehors, réfutation) ; le côté Tenu s'écrit toujours dans la branche de gauche. (3) Le masque se lit par position, en binaire réfléchi : quatre voies, 00, 01, 11, 10 (`{Dunn}`) ; trois voies, 01, 11, 10, le 00 rendant la main sans issue (`{Within}`). `{Guess}` n'a pas de Sync : chaque branche porte son Check et son Jump ; le 00 va au repli `PariNonEtabli`, le 11 est une erreur d'exécution (§10bis.10). (4) Une seule voie part. Aucune autre forme n'ouvre de voies multiples.

L'aiguillage est **exclusif**. Les voies de `{Within}` se lisent ainsi :

| Masque | Verdict | Issue de `{Within}` | Écrit |
|---|---|---|---|
| 00 | non établi | aucune : Return implicite « non établi » | la voie `"NonEtabli"` de l'appelant, si elle est écrite ; sinon, l'appelant continue après son aiguillage |
| 01 | Dehors | `Dehors` | au choix du Rédacteur du Manifeste |
| 11 | Incertain, dans le détail (B3) | `Incertain`, ou par défaut `Detail` | Digg (Préciser), chez l'appelant |
| 11 | Incertain, dans la portée (B4) | `Incertain`, ou par défaut `Portee` | Fly (Généraliser), chez l'appelant |
| 10 | Dedans | `Dedans` | au choix du rédacteur |

**Relances de la Surprise.** B3 et B4 sont les relances de la Surprise (11) de `{Within}` : la frontière, où dedans et dehors tiennent ensemble. Incertain a un seul sens dans tout le Livre : l'état 11.

**Défaut du 11.** Un `{Within}` dont le rédacteur n'écrit pas le paragraphe `Incertain` suit le défaut : un jugement sur le paragraphe `Critere_Detail` de l'instance ; tenu, l'issue est `Detail` ; sinon, `Portee`. Si ni `Incertain` ni `Critere_Detail` ne sont écrits, c'est une erreur de compilation : le rédacteur écrit `Critere_Detail`. Ce jugement est une exception au Choix du Check (§3.2).

**Détail ou portée.** Le critère qui distingue le détail de la portée est écrit par le rédacteur ; la spec ne le fixe pas. La sortie `Portee` signifie « détail non établi » : ce n'est jamais une réfutation (R0).

**Digg et Fly chez l'appelant.** Digg et Fly s'écrivent chez l'appelant, dans le paragraphe que vise la voie : un saut thermique ne sort pas d'une instance (§5.7) ; aucun contrôle implicite (§2bis).

**Règles de l'aiguillage.** Un aiguillage exclusif ne porte pas d'opérateur de Sync. Un Check explicite précède tout aiguillage ; un Worker n'est pas un Check implicite. `{Dunn}` et `{Within}` comptent comme Check explicite : ce sont des Forks de deux Checks (§10bis.13, §10bis.15). Les issues 00 (Frustration) et 11 (Surprise) de `{Dunn}` relancent ou routent en interne (§10bis.13). Contrôles : §4.7.

Exemple (aiguillage par `{Within}` ; l'énoncé s'écrit à l'appel, les issues sont nommées ; le 11 suit le défaut, `Critere_Detail` départage `Detail` et `Portee` ; l'appelant aiguille sur l'issue, Digg et Fly s'écrivent chez lui ; l'issue `Dedans`, non citée, continue vers `A`) :

```lia
Code(Ex_Aiguillage) {
    version: "0.4.0",
    lia: "1.0.2",
    intention: Analytique
}

[Workers]
    W0 : Observation
    W1 : Analyse
    W2 : Etude
    W3 : Contre_Etude
    A : Attention

[Constructs]
[Within.Aiguillage]
[Aiguillage.Critere]
    W2
[Aiguillage.Critere_Dehors]
    W2
[Aiguillage.Dedans]
[Aiguillage.Dehors]
[Aiguillage.Critere_Detail]
    W2
[Aiguillage.Detail]
[Aiguillage.Portee]

[Pipeline]
    W0 >> W1 >> {Aiguillage}( "Les facteurs connus expliquent tout" : "Dehors" >> @Suite.Contre, "Detail" >> @Suite.Creuser, "Portee" >> @Suite.Elever )
    >> A
[Suite.Contre]
    W3 >> A
[Suite.Creuser]
    Digg(@Suite.Reprise)
[Suite.Elever]
    Fly(@Suite.Reprise)
[Suite.Reprise]
    W1 >> A
```

Linéaire de l'instance `Aiguillage`, écrite par le compilateur (l'énoncé reçu de l'appel en tête ; bits posés par les deux Checks, Sync `+`, puis Jumps dans l'instance ; le 00 rend la main sans issue ; au 11, le défaut juge `$Enonce` sur `Critere_Detail` et finit en `Detail` ou en `Portee`) :

```
$Enonce = "Les facteurs connus expliquent tout" >> |{ Check("$Enonce tient @Critere") : Check("$Enonce tient @Critere_Dehors") } + >> |{ @Dehors : @Incertain : @Dedans }

[Aiguillage.Incertain], écrit par le compilateur (défaut du 11) :
Check( $Enonce : @Critere_Detail : @Detail ) >> @Portee
```

### 5.6 Terminaison, cadre appelant, ré-entrance

- **Terminaison.** Après épuisement d'un `@I`, le résultat est « non établi » dans le cadre appelant, sans Go. Une boucle se ferme par `>> !` (convergence) ou par épuisement du budget thermique D1 partagé, qui reste une borne même quand la dépense en instructions n'a pas de plafond (§5.2). Chaque saut est une instruction et consomme une unité de D1. `!` seul ne garantit pas la terminaison.
- **Budget D1 partagé.** Le budget thermique D1 est partagé entre toutes les entrées : Jumps (§5.7), reprises (§5.8), manifestes enfants (§5.9).
- **Cadre appelant.** Le « non établi » reste dans le cadre appelant, qui décide quoi en faire. Aucune remontée automatique.
- **Erreur dans un Construct imbriqué.** Une RunTime Error levée dans un Construct imbriqué n'est captée par **aucun** Construct englobant : elle **arrête le Livre** et se consigne dans la trace. Elle n'est jamais changée en « non établi » (00). Le Return implicite d'une instance ne vaut que pour une terminaison normale.
- **Ré-entrance.** LIA-Code est ré-entrant (cf. §7.8, ré-entrance et forme récursive) : les Paragraphes, les Chapitres et les Livres eux-mêmes. La ré-entrance est stricte (§5.11).

### 5.7 Labels, Jumps, Goto et Call

**Ce que la spec décrit.** La spec ne décrit que les propriétés observables ; la résolution des chemins, les Jumps et la consommation de D1 sont des mécanismes du compilateur (§15bis).

- **Label de continuation.** La chaîne qui suit `>>` est un label de continuation.
- **Portée des sauts.**

| Label | Saut | Portée |
|---|---|---|
| `@Label` | Jump | dans le paragraphe courant ; dans une instance de Construct, dans l'instance |
| `@Paragraphe`, `@Chapitre.Paragraphe` | Long Jump | vers le début d'un autre Paragraphe du Livre courant |
| `@Livre::Chapitre.Paragraphe` | Far Jump | change de Manifeste Maître (§5.9) |

**Écriture du label.** Le label s'écrit sans guillemets. `::` sépare le Livre du chemin ; `.` sépare les niveaux du chemin, qui suit l'arbre des sections (au plus 8 niveaux, §4.1). Le Far Jump implique un changement de Livre : un label écrit avec le nom du Livre courant, `@<Livre>::Chapitre.Paragraphe` où `<Livre>` est le nom de `Code(…)`, reste un Long Jump. Le nom du Livre s'écrit strictement comme il est écrit, casse comprise : `@livre::Chapitre.Paragraphe` ne désigne pas le Livre `Livre`.

**Chemin sans `::`.** Un chemin de deux niveaux ou plus, sans `::`, se lit toujours dans l'arbre des sections du Livre courant (Long Jump), jamais comme un nom de Livre suivi d'un chemin.

- **Label court.** Le Rédacteur du Manifeste écrit le nom court ; le préfixe de section reste interne au compilateur (§2bis). Dans un Construct, un label court est local à l'instance : un Goto vers un label de l'instance est un Jump, permis. Hors Construct, un label court se résout **du chapitre courant vers le Livre** : d'abord le paragraphe courant (Jump), puis le chapitre courant, puis le Livre (Long Jump).

  Si plusieurs paragraphes de même nom court sont visibles au même niveau, c'est une erreur de compilation : le rédacteur écrit le nom long. LIA-Composer lui propose de choisir parmi les chemins possibles.
- **Cible d'un Long Jump.** Un Long Jump vise toujours le **début d'un Paragraphe**. Un label à l'intérieur d'un autre Paragraphe ou d'une instance de Construct est une erreur de compilation. On n'entre jamais dans une instance par un saut : on l'appelle (§10bis.0).
- **Sortir d'une instance.** Une instance de Construct compte pour un seul Paragraphe. Un Jump vers un label de l'instance est permis. Un Long Jump, un Far Jump ou un saut thermique (`Digg(@…)`, `Fly(@…)`) écrit dans une instance et qui vise l'extérieur est une erreur de compilation ; un saut thermique interne reste permis. L'instance rend la main par son Return implicite, et l'appelant aiguille sur l'issue (§5.5).
- **Jump simple.** Le Jump simple est un Check discret suivi d'un Goto : un choix binaire sur une condition **discrète et décidable**, dans le même Contexte : `Check( $V : @Comparaison : @SiTenu )` (§3.2). Le Check sémantique, `{Within}` et `{Dunn}` relèvent du raisonnement (§5.5). Les sauts remplacent tout « saut avant » : on vise un label, en avant ou en arrière.

- **Après un Flow.** Après un Flow peuvent venir une autre réflexion (globule), un attracteur (`!`) ou un point d'Attention (A).
- **Goto et Call.** La position du label décide, comme en CMD. Un label en **dernière étape** d'un pipeline, ou seul dans une voie d'aiguillage, est un **Goto** : l'exécution continue dans la section visée, sans retour. Un label **suivi de `>>`** est un **Call** : la section visée s'exécute, puis l'exécution revient au cadre appelant (Return implicite en fin de paragraphe), et son résultat passe à l'étape suivante (`@Liens >> W3` : W3 reçoit le résultat de Liens). Un aller-retour s'écrit toujours ainsi ; au plus 8 Calls s'imbriquent. Aucune syntaxe nouvelle.
- **Construct.** L'appel d'un Construct, `{A1}( … )`, est toujours un **Call**, même en dernière étape (§10bis.0).
- **Label dans un Fork fermé par un Sync.** Dans un Fork fermé par un opérateur de Sync, une branche réduite à un label vaut **Call** : le paragraphe visé s'exécute et revient, et le Sync opère sur le **contenu que chaque Call rapporte au retour**. Le retour est un **Return implicite en fin du paragraphe appelé** : aucun mot Return n'est écrit.

  Sans Sync, `|{ @… : @… }` reste un **aiguillage** : chaque voie est un Goto, rien ne revient. Précise la règle Goto et Call ci-dessus. **Dans un Fork fermé par un Sync, chaque branche revient au Sync, quel que soit le chemin qu'elle prend.** Une étape écrite après un Call dans la branche, place d'issue remplie comprise, est jouée avant le Sync.
- **Fork sans Sync de Checks.** Dans un Fork sans Sync dont les branches sont deux Checks (Linéaire de `{Guess}`, §10bis.10), chaque branche est un Jump dans l'instance : une branche dont le Check tient part vers son issue et ne revient pas dans le Fork. Les deux Checks sont évalués avant qu'un Jump parte (barrière d'évaluation). Au plus un Jump part ; si les deux Checks tiennent, c'est une erreur d'exécution. La suite du Fork, le repli, n'est atteinte que si aucun Jump n'est parti.
**Contenu d'un Call.** Le contenu rapporté par un Call est la sortie de la dernière étape du paragraphe appelé ; dans une branche de Fork fermée par un Sync, un paragraphe appelé qui finit par un Goto revient quand même au Sync : si `Revoir` finit par `>> @Archiver`, c'est la fin d'`Archiver` qui revient ; le contenu rapporté est la sortie de la dernière étape du dernier paragraphe atteint.
- **Sortie d'un Check vers un Worker.** Hors Construct, une sortie de Check écrite vers un Worker, action nue (`W2`) ou Worker à corps (`[Workers.X]`), est un **Goto**, sans retour : le Worker rend sa réponse, puis le **cadre courant se termine** par le Return implicite ; rien ne reprend dans le flux après la sortie.

  Dans une branche de Fork fermée par un Sync, la branche revient au Sync (ci-dessus). Une voie d'aiguillage sur l'issue d'un Construct, comme une place de l'appel, ne porte qu'un label : pour jouer un Worker sur une issue, on vise un Paragraphe qui l'appelle.

  Exception à la sortie de Check vers un Worker : `W2 ! >> @Suite` reste écrit et admis : le Worker répond, puis Goto vers la continuation, qui l'emporte sur la fin du cadre ; c'est la Singularité (R5f), qui permet la contraction du Contexte et les transitions d'états.
- **Sortie d'un Check en saut thermique.** Hors Construct, une sortie `Digg(@P)` ou `Fly(@P)` est un **Goto**, comme une sortie vers un Worker : le paragraphe P est repris à ΔT changé, rien ne reprend après le Check ; l'exception `! >> @Suite` vaut aussi ; dans une branche de Fork fermée par un Sync, la branche revient au Sync. En v1.0.1, la règle de la v1.0.1 reste : action = Call, puis continuation.
- **Calls qui rendent une valeur.** Restent des Calls : un Worker dans le flux (`W1 >> W2`, la sortie de W1 entre dans W2), la Transaction (du message `$Prompt` à la réponse `$Answer`, §5bis.1), le pipe affecté et une branche-label d'un Fork fermé par un Sync. Dans une issue de Construct, un Worker est un Call qui revient dans l'instance (§10bis.0).
- **Pipe affecté.** `$Nom = [ $Question >> W6 >> W7 >> W8 ]` affecte à la variable la sortie du pipe : la sortie de W6 entre dans W7, celle de W7 dans W8, et la réponse de W8, discrète ou sémantique, devient la valeur de `$Nom`. Le pipe est un Call. Les crochets regroupent une partie de l'équation, qui s'exprime ainsi en Linéaire (traçabilité, rejeu). Le tiret n'entre pas dans un nom (`$W6_W8_Pipe`).
- **Nom unique.** Un nom déjà défini dans les Constructs et les autres équations (section, label, Worker, variable, nom d'instance de Construct) ne peut pas être redéfini dans sa portée : une seconde définition est une erreur (§4.7, §5.11).
- **Coût.** Chaque saut, Jump, Long Jump ou Far Jump, est une instruction : il consomme une unité du budget D1 partagé, comme toute étape exécutée (§5.2). Le nombre de sauts est **borné** : la valeur par défaut de cette borne est donnée par le CookBook du compilateur ; une boucle de Gotos est donc finie.

Exemple (Call puis Goto ; labels courts résolus dans le Livre) :

```lia
Code(Ex_Goto_Call) {
    version: "0.2.0",
    lia: "1.0.2",
    intention: Technique
}

[Workers]
    W0 : Observation
    W3 : Synthese
    W5 : Etude
    A : Attention

[Pipeline]
    W0 >> @Liens >> W3 >> @Suite
[Analyse.Liens]
    W5
[Analyse.Suite]
    A
```

Exemple (Far Jump : validé sous réserve, contrôlé au Compute de l'enfant) :

```lia
Code(Ex_Far_Jump) {
    version: "0.2.0",
    lia: "1.0.2",
    intention: Analytique
}

[Workers]
    W0 : Observation
    W1 : Analyse

[Pipeline]
    W0 >> W1 >> @Autre_Livre::Raisonnement.Suite
```

Exemple (pipe affecté ; la réponse de W8 devient la valeur de `$Reponse`, puis A la reçoit) :

```lia
Code(Ex_Pipe_Affecte) {
    version: "0.1.0",
    lia: "1.0.2",
    intention: Technique
}

[Workers]
    W6 : Analyse
    W7 : Synthese
    W8 : Jugement
    A : Attention

[Pipeline]
    $Question = "Le cycle est-il fermé ?"
    >> $Reponse = [ $Question >> W6 >> W7 >> W8 ]
    >> A
```

### 5.8 Remise en cause à chaque fermeture

**Règle.** Dans une équation complexe, le résultat attendu peut être remis en cause à chaque fermeture de groupement, sous la forme constat : décision (Digg ou Fly). Une reprise revient à l'ouverture du groupement fermé : `<< Digg[constat]` revient à la dernière réflexion en plus rigoureux, `<< Fly[constat]` en plus imaginatif. Le label de l'ouverture est associé par le compilateur (§15bis) ; il ne s'écrit pas. Chaque reprise consomme le budget D1 partagé.

**Nature du constat.** Constat discret : sur la fermeture. Constat sémantique : `{Within}` et son aiguillage (§5.5), ou `{Dunn}` (§10bis.13), Digg et Fly étant écrits dans les voies B3 et B4.

Linéaire (§4.2) : `{ … } << Digg[constat]` a pour Linéaire `{ … } << [constat && D<0]` ; `{ … } << Fly[constat]` en `{ … } << [constat && D>0]`.

Exemple :

```lia
Code(Ex_Remise_En_Cause) {
    version: "0.2.0",
    lia: "1.0.2",
    intention: Analytique
}

[Metrics]
    Divg : divergence_argumentative
[Constraints]
    tau : Seuil de solidite : float : range[0,1] = 0.7
    eps : Seuil de divergence : float : range[0,1] = 0.2
[Globales]
    Conf : Solidite du resultat : float : range[0,1]

[Workers]
    W1 : Analyse
    W2 : Synthese
    W3 : Etude
    A : Attention

[Pipeline]
    { { W1 >> W2 } << Digg[$Conf < $tau] >> W3 } << Fly[Divg(W3, W2) > $eps] >> A
```

### 5.9 Chapitres, Domaines, Livres

**Chapitres.** Un chapitre travaille dans le Contexte courant. Une équation complexe se découpe en chapitres qui ne s'enchaînent pas forcément. Un chapitre peut être vu comme un Globule ou un Agent.

**Domaines.** Le changement de Livre est l'unique moyen de changer de Domaine. `@I{D::C}` est la forme qui ouvre le non prévu ; le Far Jump `@Livre::…` est celle qui mène au prévu (§5.10). Jump et Long Jump restent dans le Domaine courant.

**Livre et manifeste enfant.**
- Le manifeste enfant est un Manifeste exécutable : il contient toujours Compute et Go ; le parent attend le résultat ou poursuit avec OnFinalize (EDM, §15).
- Le manifeste enfant s'écrit dans la section visée par le label ; une section absente fait refuser le Livre.
- L'enfant d'un Far Jump est soumis aux contraintes, à la connaissance et au contexte du parent : il lit tout ce qui a une **portée Globale** chez le parent (Constantes et Globales), **jamais ses locales** ; il lit les Globales du parent et ne les écrit jamais (erreur de compilation) ; ses propres Globales ne remontent pas ; le résultat de son `Go` arrive à l'étape écrite après le Far Jump (`@Enfant::Etude.Debut >> W3` : le parent lance l'enfant, attend la fin de son `Go`, et W3 reçoit son résultat ; ce n'est pas un Far Call). Il ne déclare pas de Globale du nom d'une Globale du parent, sauf déclaration identique (§5.11).
- Un manifeste non validé n'est jamais consigné actif dans l'ADN ; validé et testé, il passe en Zone Immutable et son `@` devient référençable.
- L'enfant consomme le budget D1 partagé du Working Set.
- Un échec de l'enfant au Compute est tracé pour correction : manifeste enfant, PUID, lieu.

L'enfant en échec n'entre pas dans la chaîne ; le paragraphe visé rend « non établi ».

### 5.10 Prévu et non prévu

**Définitions.**
- **Déclaré** : appartient au lexique du Manifeste.
- **Prévu** : déclaré et nommé dans le texte hors cible de `@I` (`C(X)`, Turn, branche de Fork relationnel).
- **Non prévu** : déclaré, non prévu.

**Le prévu par les Jumps.** Les Jumps ne mènent qu'au prévu ; seul `@I` ouvre le non prévu. `@I{C}` sur un C prévu est un Construct réductible ; sur un C non prévu, ce n'est pas un Construct : c'est le primitif `@I`, qui ouvre le non prévu (§10bis.12). LIA-Composer identifie les manques et les non-consommés.

### 5.11 Working Set et mémoire

**Étanchéité.** Paragraphe, Construct et Chapitre sont étanches entre eux : `@Label` et les locales ne sont accessibles qu'au Paragraphe qui les contient. Aucune locale ne traverse un Paragraphe, ni par son nom court ni par son nom complet.

**Ce qui traverse la paroi.** Seules ces données passent d'un Paragraphe à un autre, et rien d'autre :
- les **Constantes** et les **WORM** (`[Constraints]`), lus dans tout le Manifeste et ses enfants ; un WORM n'est affecté qu'une fois ;
- les **Globales** (`[Globales]`), lues partout par leur nom court ; hors Construct, elles s'écrivent directement ; dans un Construct, seulement par `export:` ;
- à l'entrée d'un **Construct**, les énoncés et critères de son appel ; un `$Nom` passé est lu seulement ; à sa sortie, ce que nomme son `export:` ;
- au retour d'une fonction d'**Outil**, sa Globale exportée ;
- au retour d'un **Livre enfant** lancé par Far Jump, le résultat de son `Go`, et lui seul : ni ses `export:` ni ses Globales ne remontent.

**Pas de Far Call.** Un Call ne sort jamais du Manifeste qui l'émet : les Constructs d'un Livre lui sont locaux, et une fonction d'Outil se déroule dans l'exécution de l'appelant. Un Far Jump suivi de `>>` n'est pas un Far Call : dans `@Enfant::Etude.Debut >> W3`, le parent lance l'enfant, attend la fin de son `Go`, et W3 reçoit son résultat.

- **Working Set.** Le Working Set est la lignée des PUID issue du Manifeste Maître, Far Jump et `@I{D::C}` compris. Les Globales y sont rattachées. Le compilateur s'en sert pour désambiguïser les noms ; le PUID n'apparaît pas dans le code.
- **Partage.** Les Globales sont lues dans tout le Working Set ; un Livre enfant lit celles du parent et ne les écrit jamais.
- **Ré-entrance stricte.** Les Livres eux-mêmes sont ré-entrants. Un Livre enfant lancé deux fois par Far Jump a, à chaque lancement, ses propres `[Globales]`, et ne rend au parent que le résultat de son `Go` : ni ses `export:` ni ses Globales ne remontent ; un lancement ne salit pas l'autre.

**Trois sortes de données.** Le lieu et la forme de la déclaration donnent la sorte :
- une **Constante** se déclare en `[Constraints]` avec sa valeur ; elle est globale au Manifeste et à ses enfants ; elle s'affecte **une seule fois par exécution du Livre** ; une seconde affectation dans la même exécution est une erreur. Deux exécutions d'un même Livre (un Maître et son témoin, par exemple) ont chacune leurs Constantes ;
- un **WORM** (Write Once Read Many) se déclare en `[Constraints]` sans valeur ; global au Manifeste et à ses enfants, il est affecté au Run une seule fois, comme une Globale (« Écriture d'une Globale », ci-dessous), puis se lit comme une Constante. Lu avant son affectation : RunTime Error ; affecté deux fois : erreur ; déclaré et jamais affecté dans le Livre : erreur de compilation ;
- une **Variable** (Write Many Read Many) se déclare explicitement en `[Globales]`, avec ou sans valeur, ou implicitement et localement au Paragraphe par sa première affectation ; elle accepte plusieurs affectations.

**Valeur d'une Constante.** Une Constante reçoit sa valeur sur sa ligne de déclaration ; l'affecter ailleurs est une seconde affectation, donc une erreur.

**WORM et seuils.** Affecter un WORM déclaré n'est pas une seconde déclaration. Tout seuil comparé par un critère est une Constante (§4.5).

- **Nom unique.** Un nom ne se déclare **qu'une fois dans sa portée** (Globale ou locale). Deux Paragraphes étanches peuvent avoir chacun leur locale du même nom. Une locale ne reprend pas le nom d'une Constante ou d'une Globale. Redéclarer le même `$Nom` dans sa portée est une erreur ; réaffecter une Variable ne la redéclare pas.

  Rejouer un paragraphe (deux Calls) n'est pas une nouvelle déclaration : la mémoire locale repart à vide à chaque entrée. Le `$Pari` d'un `{Guess}` est la locale réservée qui reçoit l'énoncé de l'appel (§10bis.0) : la règle ne vise que les noms écrits par le Rédacteur du Manifeste.
- **Déclaration locale.** Il n'y a pas de mot de déclaration : une variable locale est déclarée implicitement par sa première affectation `$Nom = valeur`. Le compilateur tient son nom complet par l'instruction interne **`WhereAmI`**, qui rend `Chapitre.Paragraphe`, auquel il concatène le nom de la variable : `$Nom` écrit dans `[Analyse.Liens]` a pour nom complet `$Analyse.Liens.Nom`.

  Ce nom complet est le nom **interne** de la locale, tenu par le Composer, le compilateur et la trace pour distinguer deux locales de même nom court ; ce n'est ni une écriture du rédacteur ni une voie de lecture entre Paragraphes. Une instance de Construct compte pour un seul Paragraphe : toute locale de l'instance y est unique et vaut dans toute l'instance.
- **Portée.** **Aucune locale ne traverse un Paragraphe**, ni par son nom court ni par son nom complet : seules les Globales et les Constantes traversent. Les Globales se lisent par leur **nom court** partout : elles sont uniques dans la portée du Manifeste et de ses enfants. Les `[Constraints]` valent pour tout le Manifeste, les `[Globales]` pour tous les Chapitres du Livre. Lire la locale d'un autre Paragraphe, même par son nom complet, est une erreur.
- **Noms d'un Check.** Dans `Check( $V : @Comparaison : @SiTenu )`, `$V` et ce que compare `@Comparaison` se résolvent dans le Paragraphe où le Check est écrit, pas dans le paragraphe du critère ; pour la Linéaire d'un Construct appelé, ce Paragraphe est l'instance. Une variable qui n'est ni une locale de ce Paragraphe ni une Globale ni une Constante est une **erreur de compilation**, avant tout Run. Ce n'est pas la RunTime Error d'une variable déclarée mais sans valeur au Run (§3.2, §5.2).
- **Localité au Livre.** Les définitions restent locales au Livre : `$Livre::Chapitre.Paragraphe.Variable` est une erreur. Un Livre enfant lancé par Far Jump lit ce qui a une portée Globale chez le parent, écrit ses propres Globales et ne rend que le résultat de son `Go` ; ce résultat arrive à l'étape écrite après le Far Jump.
- **Visibilité descendante.** Une Globale du Livre est vue par tout le Livre : Chapitres, Paragraphes et Constructs.
- **Workers.** Un Worker simple se déclare par une ligne sous le chapitre système `[Workers]` : `W1 : Facteurs_Connus` (nom, puis rôle). Un Worker à corps se déclare par son seul paragraphe `[Workers.Nom]`, sans ligne sous `[Workers]`. Déclarer un Worker des deux façons est une erreur.

  Un Worker est un Paragraphe, comme un Construct ; ses définitions sont locales ; il **appartient au Manifeste** : son nom court est réservé au Manifeste et à tout ce qu'il contient, avec un seul rôle ; un autre Manifeste du Livre peut reprendre le même nom court pour un autre rôle.

  Un Worker dont la réalisation est hors de la spec (Search, Get…) a pour rôle le seul nom de son type. LIA-Composer affiche le sommaire de tous les Workers.

**Écriture d'une Globale.**
- **Hors Construct.** Une Globale ou un WORM s'écrit **directement**, par l'étape `$Nom = valeur`, dans le Paragraphe qui l'écrit ; l'écriture est vue **aussitôt** : un Paragraphe appelé juste après lit la nouvelle valeur. `export:` dans un Paragraphe qui n'est pas un Construct est une erreur de compilation ; le message dit que `export:` est réservé aux Constructs.
- **Dans un Construct.** Ce qui sort d'un Construct sort par **`export:`**, écrit dans l'en-tête de son instance (§10bis.0) : c'est le seul moyen de rendre des valeurs au retour d'un Construct. Écrire une Globale ou un WORM dans un Construct sans que `export:` le nomme est une erreur de compilation.

  Dans une instance qui porte `export: [Score]`, `$Score = …` écrit la **Globale** `Score`, pas une locale de même nom ; `$Score` ne s'y déclare donc pas en locale. Dans l'instance, `$Score` se relit avec sa **nouvelle valeur** ; les autres Paragraphes ne voient la Globale changée qu'à la **sortie** de l'instance (Return implicite).
- **`[Pipeline]`.** Le pipeline principal ne fait qu'appeler : il n'écrit aucune Globale ni aucun WORM ; il appelle des Paragraphes qui écrivent. Une affectation de Globale ou de WORM dans `[Pipeline]` est une erreur de compilation.
- **Sortie par Goto.** L'écriture exportée par un Construct s'applique à la sortie de l'instance ; une sortie par Goto (saut d'un Check tenu, voie d'aiguillage, place de l'appel qui porte un label) en est une : le paragraphe visé lit la nouvelle valeur. Dans une branche de Fork, une Globale exportée n'est qu'une proposition, écrite au Sync (Exports concurrents) ; hors Construct, une branche de Fork n'écrit ni Globale ni WORM : on affecte après la Sync, à partir de ce qu'elle rend (GF3).
- **Export imbriqué** (Constructs). Tant que l'appelant, qui a écrit une Globale exportée, n'est pas sorti, les Paragraphes qu'il appelle (Call) lisent la valeur d'avant ; l'appelant se relit à sa propre valeur ; à sa sortie, son écriture l'emporte, et celle d'un appelé sorti entre-temps est recouverte.
- **Trace.** Chaque affectation d'une Variable est consignée dans la trace (§5.2).
- **Identité.** Même nom = même Globale ; des déclarations identiques sont exigées (§4.7). Un Livre enfant ne déclare pas de Globale du nom d'une Globale du parent : c'est une erreur de compilation, sauf si la déclaration est **identique** (nom, type, nature Constante ou Variable) ; elle désigne alors la Globale du parent, et non une seconde : l'enfant la lit, il ne l'écrit pas. Une Constante de `[Constraints]` homonyme d'une Constante du parent suit la même règle.
- **Exports concurrents.** Hors Construct, une branche de Fork n'écrit ni Globale ni WORM : on affecte après la Sync, à partir de ce qu'elle rend. **Le Fork est local, comme un Construct** : tout ce qui se déroule dans une branche est local à cette branche ; le Fork reste un des 25 primitifs.

  Une Globale exportée dans une branche n'est qu'une **proposition**, invisible des autres branches, qui lisent l'ancienne valeur ; le Sync recueille les propositions et les traite avec son opérateur ; la Globale est écrite une seule fois, au Sync : dans `|{ {Achat}( … ) : {Vente}( … ) } * >> A`, `Score` reçoit la valeur choisie.

  Si plusieurs branches proposent la même Globale et que l'opérateur ne peut pas rendre une valeur de son type (`} +` sur deux `float`), c'est une erreur de compilation ; le Rédacteur choisit un autre opérateur (`} *`). Les résultats des enfants asynchrones sont reçus dans l'ordre d'arrivée et tracés avec le PUID.

---

## 5bis. Unité de Raisonnement : Worker, Globule, Assemblage

### 5bis.1 Définition récursive

**Définition 5bis.1 (Unité de Raisonnement).** Une unité U est définie récursivement :

(a) **Cas atomique (Worker).** U = une équation LIA-Code formant un raisonnement entier et indissociable. Le Worker est l'atome : on ne peut pas le couper sans perdre la sémantique.

(b) **Cas composé (Globule).** U = un pipeline de Workers ou de Globules, portant identité (PUID), intention, phase DCIA.

(c) **Cas structuré (Assemblage).** U = un ensemble de Globules formant un raisonnement structuré cohérent, encapsulé dans un ou plusieurs Manifestes.

(d) **Cas récursif.** Tout Assemblage peut être traité comme un Worker dans un Assemblage d'ordre supérieur.

La profondeur de récursion détermine l'ordre de grandeur de la cible, pas la nature de l'unité. Définition invariante par changement d'échelle (P3, Fractalité).

**Remarque.** Worker, Globule, Assemblage ne sont pas trois types, ce sont trois échelles du même objet.

**Transaction.** Une Transaction est l'ensemble de ce qui va d'un message transmis à l'Agent (`$Prompt`) jusqu'à sa réponse (`$Answer`) : c'est ce qui traverse un Worker. Un Worker peut contenir un Agent.

**Calcul et action (GF4).** La grammaire n'a pas d'arithmétique : `+ - * /` gardent leur seul sens de composition. Un calcul (`$n = $n + 1`) passe par un **Worker déterministe** qui rend la valeur. Un Worker déterministe qui **agit** (une commande, un effet sur une machine) n'est permis que dans un **Outil** (`[Tool.Nom]`, §10.7), dans un Manifeste d'Outil séparé, jamais dans un Livre de raisonnement.

### 5bis.2 Localité des Workers

- **Worker interne** : défini dans le Manifeste courant.
- **Worker externe** : référencé via adressage externe. Boîte noire, seule sa signature (entrée/sortie) est connue.

**Propriété de remplaçabilité (W2).** Un Worker peut être remplacé par un autre Worker ou un Globule de même signature, sans modifier le raisonnement englobant. Polymorphisme appliqué au raisonnement.

### 5bis.3 Classe d'une unité de raisonnement

**Définition 5bis.2 (Classe).**

```
C(U) = 0                     si U est un Worker (atomique)
C(U) = 1 + max(C(U_i))      pour U = composition de {U_1,...,U_n}
```

La classe détermine :

(a) **Horizon temporel de corrélation.** Classe 0 = instantané ; Classe 1 = fenêtre courte ; Classe 2 = temps long.

(b) **Profondeur d'écoute.** Plus la Classe est élevée, plus l'unité détecte des signaux faibles. C'est le cardinal des Workers, pas leur poids individuel, qui détermine la capacité de détection.

(c) **Inversion signal/silence.**

```
Classe 0 : écoute le SIGNAL    ("j'entends quelque chose")
Classe 1 : écoute le BRUIT     ("j'entends du bruit dans le signal")
Classe 2 : écoute le SILENCE   ("j'entends ce qui ne fait pas de bruit")
Classe 3 : écoute l'ABSENCE    ("j'entends ce qui DEVRAIT faire du bruit et qui ne le fait pas")
```

**Absence (R7).** L'absence n'est un **constat** que si l'attendu est **déclaré** (sa source, sa fenêtre). Sans attendu déclaré, l'absence est **non établie** : on ne sait pas, on ne réfute rien.

### 5bis.4 Cardinalité et capacité de détection

**Proposition 5bis.1.** Soit G un Globule contenant W = {w_1,...,w_n}.
- |W| = 1 : détection de signaux forts uniquement.
- |W| > 1 : détection de signaux faibles par composition. L'opérateur de Sync (`-`, `+`, `*`, `/`) détermine la stratégie.
- Pour détecter un signal de niveau ε : |W| ≥ f(1/ε) Workers.

**Conséquence.** C'est la Classe du Globule, pas la puissance de ses Workers individuels, qui détermine la profondeur de détection.

> §5bis.5 (application sécurité) et §5bis.6 (attribution des agents par Classe) relèvent du domaine d'application et de l'architecture, voir document Sécurité / Architecture. Hors périmètre formel.

---

## 6. Le Shump : Synapse Inter-Globule

### 6.1 Taxonomie

| Type | Symbole | Condition | Effet |
|------|---------|-----------|-------|
| **shump+** | `>>` | (aucun) | Flow forward. |
| **shump- (froid)** | `<< D<0` | D < 0 | Digg. Introspection. |
| **shump- (chaud)** | `<< D>0` | D > 0 | Fly. Extraspection. |
| **shump- (neutre)** | `<< D=0, R=n` | D = 0 | Reframe. Récursivité pure @N. |
| **shump-I** | `@I` | (aucun) | Rotate. Récursivité Intention = Delirium. |
| **shump-I(p)** | `@(-n+n)` | (aucun) | Rotation paramétrique. |
| **shump-I(!)** | `@!N` | (aucun) | Intent-Force. Verrouillage Intention. |

### 6.2 Scope et Fork

```
{ W3 @I }               →  Rotate appliqué à W3 seul (scope simple)
|{ W4 << D<0 : W3 @I }   →  W4/Digg et W3/Rotate en parallèle (scope forké)
```

**Règle :** `>>` est toujours séquentiel, partout. Le parallélisme n'existe que dans `|{}`. Le `:` est le **séparateur d'éléments**, partout où une liste ou une paire apparaît : branches `|{}`, contextes `@C()`, entrées `[Doubt]`, éléments de `Check`, champs méta, en-têtes ; dans l'appel d'un Construct, il sépare les énoncés des issues (§10bis.0).

**Garant de la non-commutativité.** `>>` est le garant de la non-commutativité de l'algèbre de raisonnement : `A >> B` n'est pas `B >> A`, car la sortie de A devient l'entrée de B (§6.4). L'ordre d'écriture est l'ordre du raisonnement. C'est sur lui que reposent le doute en deux temps (§7.7), les Constructs Digg/Fly séquentiels (§10bis.14) et l'antériorité du pari de `{Guess}` (§10bis.10).

Autres sources d'ordre : l'opérateur de Sync `*`, non commutatif lui aussi (§7.2), et la Singularité `!`, qui agit sur ce qui la précède : `A >> ! >> B` n'est pas `A >> B >> !` (§3.1).

### 6.3 Propriété Fondamentale

Le delta D est un **multiple du quantum** thermique `δT = 0.15` (le pas du spectre discret, §8.2/§8.4), pas divisé, pas normalisé. Si `D = -0.15`, la température descend d'un niveau (0.15).

### 6.4 Notation Algébrique Formelle (Shump- 4D)

L'opérateur shump- admet une signature paramétrique à quatre dimensions :

```
Shump-(cible, {x, y, p, r})
```

| Paramètre | Sémantique | Domaine |
|---|---|---|
| **x** = ΔT | Écart temporel rétroactif (delta thermique) | signé : ΔT<0 refroidir, ΔT>0 réchauffer, ΔT=0 reframe |
| **y** = Intention | Cible sémantique (parmi les 7 Intentions DCIA) | {Analytique … Delirium} |
| **p** = Contexte | Enveloppe d'horizon | identifiant de Contexte déclaré |
| **r** = Rôle | Rôle donné à l'Agent dans son Admonestation ; son identité ne change pas | identifiant de Rôle |

**Admonestation.** L'Admonestation est la parole qui dit à un Agent qui il est et quel Rôle il tient, avant toute question (« Tu agis en tant que… »). Le Rôle comme l'identité y sont contenus. Une fois énoncée, elle ne peut être ni ignorée ni contournée : elle transforme définitivement l'Agent qui la reçoit.

L'Admonestation fixe l'identité de l'Agent, son Rôle et son périmètre : ce qu'il peut faire, et ce qu'il est libre de décider seul. L'identité est permanente ; le Rôle et le périmètre ne changent que par re-spawn, jamais du fait de l'Agent. C'est pourquoi le Rôle ne se balaie pas et ne se module pas : douter du Rôle (axe R), c'est re-spawner l'Agent sous l'Admonestation trouvée. Son identité reste la même ; son Rôle et son périmètre sont ceux de l'Admonestation trouvée (§10bis.9).

**Forme synthétique :**

| Notation | Forme Linéaire | Sémantique |
|---|---|---|
| `W << D<0` | `Shump-(W, {ΔT<0, ·, ·, ·})` | Digg pur |
| `W << D>0` | `Shump-(W, {ΔT>0, ·, ·, ·})` | Fly pur |
| `W @N` | `Shump-(W, {ΔT=0, ·, ·, ·}) × N` | Reframe |
| `W @(-n+n)` | `Shump-(W, {ΔT=0, y de -n à +n, ·, ·})` | Rotate |
| `W @C(c1:c2)` | `Shump-(W, {ΔT=0, ·, p = c1 ou c2, ·})` | Turn |
| `W @!N` | `Shump-(W, {ΔT=0, y=N, ·, ·})` | Intent-Force |
| `^ R \|{ rôles }` (re-spawn) | `Shump-(W, {ΔT=0, ·, ·, r=_})` | Re-spawn sous l'Admonestation trouvée (opération du compilateur, §10bis.9) |

Cette notation 4D **unifie tous les opérateurs shump-** : Digg, Fly, Reframe, Rotate, Turn, Intent-Force sont des cas particuliers de `Shump-(cible, {x, y, p, r})`. L'axe r (Rôle) n'a pas de primitif propre : il ne bouge que par le re-spawn du `{Doubt}` relationnel d'axe R. Cardinalité inchangée.

**Transmission (`S(k) -> E(k+1)`) : le sens de la synapse.** La signature 4D fixe le *réglage* du Shump ; la **transmission** en fixe le *sens*. Deux valeurs, aucune nouvelle primitive :

| Sens | Notation | Effet |
|---|---|---|
| **Shump+ (avant)** | `>>` | Transmission `S(k) -> E(k+1)` : la sortie S du globule courant alimente l'**entrée** du globule aval. Flow inter-globule. |
| **Shump- (retour)** | `<<` / `@` | Retour sur soi : le globule ré-injecte sur sa propre entrée (rétroaction). Aucun globule aval n'est alimenté tant que le retour n'a pas convergé. |

Tous les `<<` / `@` de §6.1 sont des **retours** sur le même globule ; seul `>>` **transmet** la sortie vers l'aval (`S(k) -> E(k+1)`). Le sens est orthogonal au réglage `{x, y, p, r}` : un Shump- se **règle** (molette, ci-dessous), un Shump+ **transmet**.

> **Portée.** `E(k+1)` désigne le **domaine d'entrée** du globule aval (sens *by-type*, signature `E -> S`, §7.9.1), **non** le domaine d'indexation d'un Fork. L'**Axiome O** (§7.5 : aucun type commun à E et à S) ne porte que sur ce dernier ; le terme **coordonnée** reste réservé à la voie `~`/`^`. La transmission `>>` est la **composition** de deux signatures `E -> S`, sans conflit de type.

**Molette : le sens de correction, pas le flux.** À l'intérieur d'un Shump- (retour), la **molette** règle la **direction** de la correction, indépendamment du flux. Elle a deux crans, **invariants d'un axe à l'autre** :

| Cran | Axe thermique (`x = ΔT`) | Axes relationnels (Contexte, Intention, Rôle, sur E) |
|---|---|---|
| **Focaliser** (resserrer) | `Digg` (`ΔT<0`, refroidir) | `^` Convergence (argmin Divg) |
| **Généraliser** (élargir) | `Fly` (`ΔT>0`, réchauffer) | `~` Divergence (argmax Divg) |

*Focaliser* et *généraliser* sont les deux crans du sens de correction : la molette est la **même** opération de réglage, que l'axe soit thermique (le `ΔT` de la signature) ou relationnel (`^` / `~` sur E, §7.5). Elle n'oriente pas le flux (transmission), elle oriente le **retour**.

Transmission et molette sont des **lectures** de la signature Shump, pas des éléments du lexique : cardinalité **25** inchangée. *Focaliser* est le **nom du cran** ; *Préciser* est le **verbe du primitif** `^` (§3.3bis) : même direction.

### 6.5 Contraction W@[op] : Notation Compacte

```
W@[op]   ≡   |{ W : W variation } op
         ≡   Shump-(W, {ΔT=0, y=spectre, p=·, r=·}) >> Sync op
```

où `op` est l'un des quatre opérateurs `+`, `-`, `*`, `/` : entre crochets après `W@`, nu après `}` (§3).

| Notation contractée | Forme Linéaire | Effet |
|---|---|---|
| `W@[+]` | `\|{ W : W @(-1+1) } +` | Union du W de base et de sa variation ±1 |
| `W@[-]` | `\|{ W : W @(-1+1) } -` | Intersection, ce qui survit à la variation |
| `W@[*]` | `\|{ W : W @(-1+1) } *` | Sélection, meilleure variante (Globule A) |
| `W@[/]` | `\|{ W : W @(-1+1) } /` | Différence, ce qui distingue les variantes |

**Règle pédagogique :** la forme Linéaire doit être présentée **avant** la forme contractée. La compréhension passe par la composition explicite.

### 6.6 Shump- ciblé : Globule[Verbe]

Tout `Globule[Verbe]` est un Shump- ciblé :

```
Globule[Verbe](objet) ≡ objet shump-(objet, {x, y, p, r})
```

où le quadruplet (x, y, p, r) est dérivé du profil thermique du Globule et de la sémantique du Verbe. Exemple : `G[Check](objet) ≡ shump-(objet, {0, verification, critères_G, ·})`.

> La projection de la gouvernance (séparation des pouvoirs, isomorphisme Montesquieu) sur la notation Shump- est traitée dans le document Architecture. Hors périmètre formel.

### 6.7 DCIA Phase A comme Attention Shumpée

```
A_classique(W1..Wn) = Σ softmax(Q·Ki)·Vi
A_shumpée(W1..Wn)   = Σ Wi avec rétro-shump si Wi insuffisant
```

**Différence fondamentale :** l'attention classique (Transformer) pondère statiquement les têtes ; l'attention shumpée (DCIA Phase A) applique rétroactivement un shump- à toute tête Wi insuffisante selon les critères du Globule A.

```
A = Σ Wi
    si Σ Wi insatisfaisant selon critères_A :
        pour chaque Wi insuffisant : Wi' = shump-(Wi, {Δ_correctif, critère_manquant, contexte_A, ·})
        A = Σ Wi'
```

La Phase A n'est pas un agrégateur passif, c'est un mécanisme attentionnel adaptatif qui peut re-déclencher du calcul amont.

**Cas récursif (fractalité de Phase A) :**

```
A_fractale = |{ DCIA_1 : DCIA_2 : ... : DCIA_n } >> Sync
```

> §6.8 (genèse et filiation du Shump : origine, maturation, bootstrap cognitif, brevetabilité) et §6.9 (isomorphisme Shump ↔ AdaBOFT et ses conséquences d'architecture/brevetabilité) : voir documents Filiation et Architecture. Hors périmètre formel.

---

## 7. Algèbre de Raisonnement : Opérateurs de Composition et de Relation

### 7.1 Définitions Formelles (composition)

Soient A et B deux résultats de Globules :

```
A + B  =  ce que A et B rapportent, tout gardé              Union
A - B  =  ce que A et B établissent tous deux              Intersection
A * B  =  le meilleur des deux, jugé par Globule Attention  Sélection
A / B  =  ce que l'un établit et que l'autre n'établit pas  Différence
[E]    =  évaluer E en priorité            Priorité
```

### 7.2 Propriétés

- `+` : commutatif, associatif ; élément neutre : le résultat vide
- `-` : commutatif, associatif
- `*` : NON commutatif (l'ordre de présentation influence le jugement), associatif si transitif
- `/` : commutatif, associatif ; ce que l'autre résultat n'établit pas est consigné **non établi**, jamais réfuté (R6)

**Déterminisme de `} *`.** La Sélection de clôture `} *` est **déterministe** : elle suit l'**ordre de déclaration** des branches (évaluation et départage des ex aequo dans l'ordre d'écriture). Le même ordre départage les ex aequo de `~`/`^` (§7.5). Même principe que la **famille ordonnée** (§7.3) et que la **rejouabilité** (Doctrine §2bis). C'est une **règle sémantique** ; aucune grammaire à changer.

### 7.3 Composition des Axes : Récursion vs Balayage

**Deux régimes.** Trois axes orthogonaux, mais **deux régimes** (séquentiels tous les trois ; seul le Fork `|{}` est parallèle) : `@N` (Reframe, axe Question) est une **récursion**, rétroaction Sortie(k)→Entrée(k+1), sans accumulation, **×1**, n'engendre aucune famille. `@C(...)` (Turn, axe Contexte) et `@(-n+n)` (Rotate, axe Intention) sont des **balayages**, évaluations indépendantes, résultats accumulés, **×k**.

**Axe E.** L'axe `E` de `~`/`^` n'est **pas** défini par ces balayages : `E` est le **domaine d'entrée déclaré** du Fork (§3.3bis, §7.5).

> **Discriminant (exclusif).** Rétroaction d'entrée et accumulation de sortie ne coexistent jamais : Reframe rétroagit sans accumuler (×1) ; Turn/Rotate accumulent sans rétroagir (×k).
```
{ G @3 } @(-1+2)        =  Reframe(×1) · Rotate(4) → 4 points de balayage
{ { G @3 } @(-1+2) } @C(Infrastructure:Tresorerie:Strategie)  =  Reframe(×1) · Rotate(4) · Turn(3) → 12 points de balayage
```

**Escalade frugale.** Reframe raffine G en boucle (×1) ; Rotate (Intention, **interne**) puis Turn (Contexte, **externe**) balaient le G raffiné, le **cher** (Contexte) enveloppant le **pas cher** (Intention) : c'est l'**escalade frugale** (§7.9.4). Un balayage a pour **type** `E -> Family(S)` (la famille est un k-uplet **ordonné** indexé par les coordonnées).

**Consommation de la famille.** La famille se consomme de **trois façons typées** : **localisée** par `^`/`~` (`Family -> coordonnée`), **réduite** par un opérateur **déclaré**, écrit nu après la `)` du balayage (`Family(S) -> S`, qui réutilise `+ - * /` mais **n'est pas** un Sync de Fork ; après un `@I` primitif, aucun réducteur : erreur de compilation), ou **mesurée**.

**Réduction optionnelle.** La réduction est **optionnelle**. Cela lève la contradiction apparente d'un « Sync sur un balayage » : un balayage préservé n'est pas un Fork. La famille est indexée par Contexte × Intention ; l'axe Question (Reframe) raffine sans ajouter de dimension.

### 7.5 Opérateurs de Relation : `~` Divergence, `^` Convergence

**Motivation (pourquoi deux opérateurs, et pourquoi ce n'est pas une symétrie).** `~` et `^` ne sont pas deux primitifs indépendants dont l'un équilibrerait l'autre : ce sont les **deux extrema d'un seul et même champ** de divergence `D(x) = max_{i≠j} Divg(Wi(x), Wj(x))` sur l'espace d'entrée E, `~` en localisant l'`argmax` (la coordonnée où les branches s'écartent le plus), `^` l'`argmin` (celle où elles s'accordent le plus).

**Fait de type.** Retirer l'un reviendrait à conserver le maximum d'une fonction en jetant son minimum. Leur existence conjointe ne tient donc pas à un besoin de symétrie mais à un **fait de type** : tous deux retournent une coordonnée de E, ce qu'aucun opérateur de composition (qui rend une valeur de sortie dans S) ni la fusion de clôture `} -` (qui rend le minimum, une valeur, et non l'`argmin`, une coordonnée) ne produit. Les énoncés qui suivent établissent ce fait de type.

**Définitions.** En **préfixe d'un Fork** `|{ W1 : … : Wn }` dont les **branches** sont indexées par un domaine d'entrée E déclaré, et une métrique de divergence `Divg` déclarée en `[Metrics]` :

```
~ axe |{ W1 : … : Wn }  =  argmax_{x : E}  max_{i≠j} Divg(Wi(x), Wj(x))     (coordonnée de divergence maximale)
^ axe |{ W1 : … : Wn }  =  argmin_{x : E}  max_{i≠j} Divg(Wi(x), Wj(x))     (coordonnée de convergence maximale)
```

**Type de retour.** Une **coordonnée de E** (espace des entrées), non un élément de l'espace des sorties. C'est le fondement de leur irréductibilité.

**Théorème P1 (irréductibilité).** Aucune composition finie des primitifs des familles précédentes, ni le Construct `{Doubt}`, ne retourne une coordonnée de E. Le théorème a **deux niveaux** à ne pas confondre : **P1-type** (aucun primitif n'a pour codomaine E) et **P1-construction** (aucune composition finie n'a pour codomaine E). P1-construction n'est vrai que sous l'Axiome O ci-dessous.

*Esquisse (P1-type).* Les sorties des Workers sont des éléments de l'espace sémantique S ; les verbes de composition sont des transformations **sur S** (Flow = projection, Fork = réplication, Digg = contraction, Fly = enrichissement). La Sélection `*` réalise un `max`/`select` sur S (la valeur gagnante) ; aucun primitif ne réalise un `argmax`/`argmin` sur E (la coordonnée). `{Doubt}` a pour Linéaire Stay/Digg/Fly, valués sur S (§10bis). Aucun primitif n'a donc pour codomaine E. ∎ *(P1-type)*

**Axiome O (barrière de codomaine, clôture P1-construction).** L'Axiome O est une **garantie de TYPE** : aucun type n'est commun à `E` et à `S`. Le codomaine d'un Worker (l'espace des sorties `S`) est **disjoint en types** du domaine d'indexation `E` du Fork parent.

**Barrière de type.** Le compilateur rejette tout Worker dont la déclaration de sortie **type** comme une variable du domaine `E`. C'est une barrière **type-théorique**, non une affirmation information-théorique : l'encodage d'une coordonnée de `E` **dans** une valeur de `S` reste possible et **type-safe**, il ne produit simplement **pas** une valeur de type-coordonnée.

*Nécessité.* Sans cette barrière, P1-construction **ne tient pas au niveau des types**. Un Worker d'une branche pourrait recopier sa coordonnée `x` dans son payload, `W(x) = { résultat: f(x), x }`, et une Sélection `} *` suivie d'une lecture de champ récupérerait une **valeur** portant `x`.

**Fermeture par l'Axiome O.** L'Axiome O ferme cette voie **au niveau des types** : le champ ré-émis **type** comme une sortie de `S`, jamais comme une coordonnée de `E` ; la seule voie sanctionnée vers une **valeur de type-coordonnée** reste `~`/`^`. *Induction sur les règles de réduction (R1-R11) :* le codomaine est clos sous composition, si chaque primitif a pour codomaine `S` (base) et si aucune règle n'introduit `E` en sortie (pas typé sous Axiome O), alors toute composition finie a pour codomaine `S` (hérédité) ; d'où P1-construction. (Formulation équivalente : P1-construction tient **sous hypothèse de non-encodage** de type, exactement ce que l'Axiome O garantit.) L'Axiome O ne retire **aucune** expressivité. ∎ *(P1-construction)*

> **Portée.** La frontière « aucun type commun à `E` et à `S` » est un invariant de conception au-delà de `~`/`^` : toute extension future visant l'espace des entrées doit la respecter ou fournir sa propre preuve.

> **Nature de l'irréductibilité.** L'irréductibilité de `~`/`^` est **type-théorique**, non information-théorique : aucune composition de **valeurs** ne **type** comme une coordonnée de `E`. Le résultat est vrai et **suffisant pour P1**. Il ne prétend pas que l'information de coordonnée soit physiquement inatteignable (un encodage type-safe reste possible) ; il établit qu'aucune telle valeur n'a le **type** d'une coordonnée.

**Précondition (Fork, E fini).** Défini **seulement si** `~`/`^` préfixe un Fork dont E est déclaré explicitement et **fini**. E est fini de deux façons : par l'**énumération** des branches, ou par un **maillage déclaré** en `[Metrics]`, qui fait d'un E continu un E fini :

```lia
[Globales]
E : coordonnee de l espace des hypotheses : float : range[0,1]
[Metrics]
Divg : Cosinus
Maillage : E : Grille_Reguliere : 0.1
[Workers]
Grille_Reguliere : Maillage_Regulier
```

**Ligne Maillage.** La ligne `Maillage : E : Procédure : pas` nomme l'espace maillé, la procédure qui rend les coordonnées et le pas. Un E de type `float` est continu ; la Procédure est un **Worker** qui rend les coordonnées ; les bornes du maillage sont celles du `range` de E. E se déclare en `[Globales]` ou en `[Constraints]` (Globale ou Constante), de type `float` avec son `range`.

**Extremum à un pas près.** Le résultat est l'extremum **à un pas près** : une coordonnée construite, jamais une coordonnée dont on ne sait qu'elle existe.

**Deux erreurs de compilation.** Hors d'un Fork : indéfini (erreur de compilation, analogue à `*` sans Globule A). Sur un E continu sans ligne `Maillage` : **erreur de compilation**.

**Pas de preuve d'existence.** Aucune preuve de compacité ni de semi-continuité n'est demandée : l'existence d'un extremum non construit ne sert pas le raisonnement (R0).

**Métrique et coût.** `Divg` est obligatoire en `[Metrics]` ; `regularity` (C¹ ou Lipschitz) y est optionnel. Le coût croît avec la finesse du pas et la dimension de E (escalade par coût, §7.9.4) ; aucun primitif nouveau, compte 25.

**Argmax/argmin non unique (départage).** Si D est constante ou atteint son extremum en plusieurs coordonnées, `~`/`^` retournent la **première** dans l'**ordre d'écriture** : ordre des branches énumérées, ou ordre dans lequel la procédure de maillage rend les coordonnées (§7.2). Le type de retour reste une **coordonnée unique** de E (jamais une collection de coordonnées), ce qui préserve la compatibilité avec les opérateurs aval (`>> !`, `>> globule`).

**Incomposabilité (typage).** `~`/`^` ne participent pas à la table de prévalence des opérateurs de composition (§3.4) : ils sont **incomposables** avec `+ - * /`. Une expression telle que `|{A:B}~ + C` est un mismatch de type (coordonnée de E + sortie de S), rejetée à une phase de validation sémantique séparée, la précondition « E déclaré » n'étant pas exprimable dans une grammaire hors-contexte.

**Relation à `} -`.** `^` et la clôture `} -` opèrent dans des espaces disjoints : `} -` → S (intersection des résultats), `^` → E (coordonnée de convergence). Aucune relation d'inclusion n'est définie entre un objet de sortie et un objet d'entrée. La distinction de type est précisément ce qui rend `^` irréductible à `} -`.

**Relation à `{Doubt}`.** Complémentaires, non redondants : `{Doubt}` agit sur les sorties (Classe S) ; `~`/`^` localisent dans E.

> **Note de portée.** La structure géométrique du champ de divergence `D(x) = max_{i≠j} Divg(Wi(x), Wj(x))` (points critiques, bassins, séparatrices) n'est **pas** une propriété de `~`/`^`, c'est une propriété de `D`, hors du périmètre de cette spécification. Son étude (cadre d'analyse non-lisse, le champ étant lipschitzien et non-C¹ par construction du `max`) constitue un axe de recherche, non normatif ici.

### 7.6 Fermeture d'un Fork : Douter, Agréger, Flow

**Notation préfixe.** `~`/`^` se placent **avant** le Fork, la combinaison **après** : `~ R |{ CEO : DG : DSI : Archi : Admin } +`. La position désambiguïse : relation en préfixe (ce qu'on localise), combinaison en suffixe (comment on fusionne). Le Fork ne porte jamais `~`/`^` en suffixe.

**Phases de fermeture.** Pour `Rel axe |{ B(1) : … : B(n) } Comb >> suivant` (Rel : `~` ou `^` ; axe : `C`, `I`, `R`, seuls ou combinés, §4.2 ; Comb : `+`, `-`, `*` ou `/`) :
1. les branches s'exécutent → r1…rn ;
2. **Douter**, Rel caractérise la famille (Préciser `^` = convergence, Généraliser `~` = divergence) ;
3. position de convergence/divergence atteinte → **fini de douter** ;
4. **Agréger**, Comb fusionne r1…rn ;
5. **Flow**, l'agrégat part vers l'élément suivant.

**Deux phases.** Rel (évaluation) et Comb (résolution) sont des **phases séquentielles**, non exclusives : douter *puis* agréger *puis* avancer.

**Deux régimes de `{Doubt}`, cumulables dans un ordre.** Le `{Doubt}` **thermique** (paramétrique) porte sur le **contenu** des résultats (sorties des branches, axe ΔT) : c'est le doute de §10bis.3 (condition par branche, `Stay`/`Digg`/`Fly`). Le `{Doubt}` **relationnel** (contextuel, intentionnel ou de rôle) mobilise `~`/`^` pour localiser, sur la grille Contexte / Intention / Rôle (E), *où* l'on doute.

**Cumul relationnel et thermique.** Les deux ne sont **pas exclusifs** : ils sont **cumulables dans un ordre**, le **relationnel en externe** et le **thermique en interne**, soit `^ C {Doubt}|{…}` (op_relation et son axe, puis `{Doubt}` en préfixe du Fork, §4.2). L'ordre d'écriture **est** l'ordre d'exécution *inside-out* : la branche oscille d'abord en **température** (thermique, local), puis le doute se **propage** vers une nouvelle coordonnée de E (relationnel, global).

**Forme inverse impossible.** La forme inverse `{Doubt} ^ C |{…}` est **grammaticalement impossible** (non dérivable). **Image :** le doute est une vague dans l'espace Contexte, Intention, Rôle, Température ; elle oscille en température, puis se déplace vers une nouvelle coordonnée.

**Invariant.** Invariant conservé : `~`/`^` ne s'emploient jamais sans Fork, et un `{Doubt}` thermique de clôture n'exige pas de préfixe de relation.

**Affinités relation → combinaison.** La relation oriente le type de fusion qui a du sens :
- `~` Divergence → `-` Intersection (noyau commun robuste) + `/` Différence (les distinctions) = **discriminer** ;
- `^` Convergence → `+` Union (consensus agrégé) + `*` Sélection (représentant) = **consolider**.

**Affinité, pas grammaire.** Cette affinité n'est **pas une contrainte de grammaire** : la syntaxe autorise tout appariement (`~ … } +` se parse), mais un mésappariement produit un résultat **inutilisable** (union de branches contradictoires = incohérent ; intersection de branches convergentes = redondant ; différence de branches convergentes ≈ vide).

**Avertissement, pas rejet.** Le compilateur **avertit**, il ne **rejette pas**. C'est P0 / l'anti-platisme en acte : le langage magnifie le choix du rédacteur ; c'est le réel (l'utilisabilité du résultat) qui tranche, pas la grammaire.

**Écriture d'une Variable dans les branches (GF3).** Hors Construct, une branche de Fork n'écrit ni Globale ni WORM : on affecte après la Sync, à partir de ce qu'elle rend. Une Globale exportée (`export:`) dans une branche est une proposition, invisible des autres branches ; le Sync traite les propositions avec son opérateur et écrit la Globale une seule fois ; un opérateur qui ne peut pas rendre une valeur de son type est une erreur de compilation (§5.11).

**Échange des branches.** L'échange des branches d'un Fork est neutre pour `+`, `-` et `/` ; il compte pour `*` (ordre de déclaration, §7.2) et pour le masque de `{Dunn}` (§10bis.13). Voir §10bis.14.

**Fork ≠ balayage.** `~`/`^` opèrent **uniquement** sur un Fork `|{ }` écrit en clair. Un balayage `@C(…)` / `@(-n+n)` **ne se dé-sucre pas** en Fork (sinon le Fork serait redondant et le balayage deviendrait parallèle, contredisant « séquentiel sauf Fork », §7.3).

**Douter ou couvrir.** Deux formes disjointes : le **Fork** ramifie pour **douter** (parallèle, doutable, agrégeable) ; le **balayage** balaie pour **couvrir** (séquentiel, accumulatif, sans doute). On ne peut pas douter un balayage : pour douter sur des Contextes, on écrit `^ C |{ Infrastructure : Tresorerie : Strategie }`, pas `^(G @C(…))` ; pour douter sur des Rôles, `^ R |{ CEO : DG : DSI }`.

#### Table des quatre fermetures de Fork (clarification)

Le Fork admet deux qualificateurs indépendamment optionnels (grammaire §4.2, `op_relation? '|{' … '}' sync_modifier?`) : une relation Rel en préfixe (`~`/`^`, suivie de son axe) et une combinaison Comb en suffixe, écrite nue après `}` (`+`, `-`, `*`, `/`). Leurs quatre combinaisons définissent sans ambiguïté ce qui part en aval :

| Forme | Écriture | Rôle de Rel | Payload qui flue | Type | Ancrage |
|---|---|---|---|---|---|
| Fork nu | `\|{ B(1) : … : B(n) }` | aucun | agrégat, union implicite (branches-Workers ; branches-labels sans Sync : aiguillage, §5.7) | S | R6, R7, §3.1 |
| Comb seul | `\|{ B(1) : … : B(n) } Comb` | aucun | agrégat fusionné par Comb | S | R7, §3.1 |
| Rel seul | `Rel axe \|{ B(1) : … : B(n) }` | localise | coordonnée de E | E | §7.5, §7.7 |
| Rel + Comb | `Rel axe \|{ B(1) : … : B(n) } Comb` | douter (interne) | agrégat fusionné par Comb | S | §7.6 (phases) |

**Règle de payload (invariant).** La coordonnée de E ne flue que dans la forme Rel seul. Dès qu'une combinaison Comb est présente, c'est l'agrégat (valeur de S) qui part en aval, et la coordonnée localisée par Rel est consommée en interne à la phase douter (§7.6, phases 2-3). Le Fork nu est le cas particulier de Comb seul avec `Comb = +` implicite.

**Compatibilité aval (typage).** payload E (forme Rel seul) : compatible avec `>> !`, `>> globule`, `>> C(_)` / `>> @!_` / re-spawn sous l'Admonestation (relocalisation, §7.7, §10bis.9) ; incompatible avec `+ - * /` (mismatch coordonnée/sortie, rejet en validation sémantique, §7.5). payload S (formes nu, Comb seul, Rel + Comb) : compatible avec la composition normale.

**Invariance.** Consolidation, pas extension : aucun primitif, aucune règle de réduction modifiée, preuve §7.5 et compte de 25 intacts.

**Branche arrêtée (avec R8).** Une branche arrêtée ne livre rien ; la Sync opère sur les éléments existants ; `-` rend alors le résultat vide, consigné non établi.

### 7.7 Critère Unificateur du Doute

**Énoncé.** Le doute en LIA-Code se classe par **l'axe qu'il remet en cause**, et cet axe détermine le mécanisme :

| Doute | Axe (§6.4) remis en cause | Ce qu'il remet en cause | Mécanisme |
|---|---|---|---|
| **Thermique** | x = ΔT | **le RÉSULTAT** (la sortie, dans S) | masque `{Doubt}` sur les branches (Construct, §10bis) |
| **Relationnel** | y = Intention, p = Contexte, r = Rôle | **la GÉNÉRATION** (où l'on doute, dans E) | `~`/`^` en **préfixe** de Fork (primitifs, §3.3bis) |

**Couverture des quatre axes (§6.4), sans trou ni recouvrement.** Le Shump- a exactement quatre axes : ΔT, Intention, Contexte, Rôle. Le doute thermique couvre ΔT ; le doute relationnel couvre Intention, Contexte et Rôle. Tout doute exprimable porte donc sur ces axes : le thermique sur ΔT seul (il fige l'Intention, invariant §10bis.3) ; le relationnel sur un, deux ou trois des axes Intention, Contexte, Rôle (`~ ICR`, par paliers, §10bis.9), et il fige ΔT : il localise sans réchauffer.

**Partition exhaustive.** Aucun doute n'est à la fois thermique et relationnel sur le même axe : la partition thermique / relationnel est **exhaustive et disjointe**.

**Conséquence, ceci SAUVE la preuve §7.5.** L'apparent dilemme « `~`/`^` sont-ils des primitifs ou un simple régime de `{Doubt}` ? » est un **dilemme qui ne tient pas**. `~`/`^` rendent une **coordonnée de E** (leur type-coordonnée, §7.5) **précisément parce qu'ils doutent d'un autre axe que le résultat** : ils ne touchent pas la sortie (S), ils localisent l'entrée (E).

**Espaces de type disjoints.** Le doute thermique, lui, reste valué sur S. Les deux mécanismes occupent des **espaces de type disjoints** (S vs E) ; aucun ne peut donc se substituer à l'autre. Le critère unificateur est une **réconciliation**, pas une révision : il **confirme** l'irréductibilité §7.5 au lieu de l'éroder, et **le compte de primitifs reste 25**.

**Résolution = localiser PUIS relocaliser.** Le doute relationnel procède en **deux temps non commutatifs** portés par `>>` : (1) **mesurer**, `^`/`~` localisent la coordonnée `_` de E (un contexte, une intention ou un rôle) ; (2) **relocaliser**, cette coordonnée devient l'argument d'un **switch de contexte** `C(_)` (axe Contexte), d'un **Intent-Force** `@!_` (axe Intention) ou du **re-spawn sous l'Admonestation** trouvée (axe Rôle, opération du compilateur), qui **pose** le cadre au point localisé. Linéaire (consolidé §10bis.9) :

```
{Doubt} Contexte  ≡  ^ C |{ contextes }  >> C(_)  >> ⟨re-spawn⟩
{Doubt} Intention ≡  ^ I |{ intentions } >> @!_   >> ⟨re-spawn⟩
{Doubt} Rôle      ≡  ^ R |{ rôles }      >> ⟨re-spawn sous l'Admonestation _⟩
```

**La coordonnée `_` (S9a, S9b).** Le `_` prend la coordonnée de l'**axe de l'opérateur qui le lit** : `C(_)` axe C, `@!_` axe I, re-spawn axe R. La coordonnée ne traverse pas une frontière de Paragraphe. Le Turn ne lit pas `_` : `@C(_)` est une **erreur de compilation** ; seul `C(_)` relocalise le Contexte. `>> C(_)` reste **écrit** après `~ C |{…}` ou `^ C |{…}` : la relocalisation reste visible.

**Typage de la relocalisation.** Bien typé sous l'**Axiome O** : la coordonnée de E (contexte, intention ou rôle) est exactement l'argument attendu par `C(_)`, `@!_` ou le re-spawn, et l'Axiome O fait de `^ >> C(_)` la **seule voie légale** vers cette coordonnée. On **relocalise** le cadre (poser la valeur de l'axe), on **ne re-balaie pas** les branches : **pas de pléonasme** (§7.6 : « Fork ≠ balayage » interdit le re-fork des mêmes branches, ce que cette forme évite) ; c'est ce qui motive « pourquoi pas juste `C(ctx)` » : c'est `C`, à une coordonnée *calculée* par le doute.

**Zéro nouveau primitif.** Préciser/Généraliser restent les **verbes** de `^`/`~` (§3.3bis). `{Doubt}` demeure **Construct pur : zéro nouveau primitif**, il mobilise `^`/`~`, le switch `C` et l'Intent-Force, tous existants ; pour l'axe Rôle, le re-spawn sous l'Admonestation est une opération du compilateur, hors des primitifs (§10bis.9).

**Règle d'axe du doute relationnel.** L'axe (`C`, `I`, `R`, seuls ou combinés) est **DÉCLARÉ OBLIGATOIRE** : aucune inférence depuis la nature des agents (la règle `axe_inféré(agents)` est retirée, de même que la fausse analogie avec `}` nu). **Guide sémantique :** les branches qui font varier le **Contexte** relèvent de l'axe **C** (Turn) ; celles qui font varier l'**Intention** relèvent de l'axe **I** (Rotate) ; celles qui font varier le **Rôle**, l'Admonestation donnée à l'Agent, relèvent de l'axe **R**. Principe : **déclarer plutôt qu'inférer** (rejouabilité, §Doctrine).

> **Renvoi.** La *mécanique* du doute thermique (masque, Linéaire, invariants) est consolidée au chapitre **CONSTRUCTS (§10bis)**. La présente section §7.7 n'en énonce que la **doctrine**.

---

## 7.8 Lois structurelles

Lois formalisées ici en **langage pur**.

**Géométrie de E.** L'espace d'entrée se factorise selon les trois axes relationnels : Contexte, Intention, Rôle (§6.4, §10bis.9). Le **Contexte** est le champ (verbe **Turn**, iso-thermique, plan 2D). *La v1.0.0 écrivait `E = Domaine (Contexte) × Rôle (Intention)` et « le Contexte est le domaine ou le champ ».

Domaine ≠ Contexte : le Domaine est un paramètre du manifeste (`domain`, `domaines`, §4.1), pas une coordonnée de E.* L'**Intention** (verbe **Rotate**, profondeur 3D) **re-sème** la température : elle porte la température de départ `T_start`, indexée par le rôle DCIA.

**Rôles DCIA et Rôle.** Les **7 rôles DCIA** et les **7 niveaux thermiques** (§8.2) sont liés (un `T_start` par rôle) : ce sont des noms d'Intention. Le **Rôle**, quatrième axe (§6.4), est autre chose : le rôle donné à l'Agent dans son Admonestation (CEO, DG, DSI) ; il ne change que par le re-spawn (§10bis.9), et l'identité de l'Agent reste la même.

**Loi d'emboîtement.** Au sens opérationnel, le **rôle est inclus dans le contexte**. Le Fork porte les **contextes** (extérieur) ; à l'intérieur de chaque branche, le doute explore le **rôle** et la **température** (intérieur).

**Moteur de doute.** Générateur = **sortie hors Range** : un **constat**, construit côté Dehors ; une branche **sans sortie** est **non tenue** (rien n'est construit, rien n'est réfuté) ; boucle `Digg`/`Fly` ; sortie = **Stay**. Même moteur à verdict pour `{Doubt}` et `{Guess}` (§10bis.3, §10bis.10). Le `{Guess}` est un Construct appelé par Call ; ses deux sorties et son repli sont des issues de l'instance (§5.5).

**Exploration des Possibles et Occam.** La combinaison `{Guess}` + `{Doubt}` + `~`/`^` est une **recherche guidée** dans `E × T` vers la **cible du `{Guess}`**. Occam **élague** les branches qui n'approchent pas la cible **déclarée** (le critère peut être sémantique, monétaire ou mixte : c'est une métrique de `[Metrics]`). **Terminaison D2 :** `E` fini plus élagage monotone.

**Ré-entrance et forme récursive.** Une équation LIA-Code est **ré-entrante par définition**. Deux formes doivent rester lisibles : la forme **repliée** (le Fork est le self-spawn de l'équation, paramétré par contexte ; l'agrégat ré-entre) et la forme **Linéaire** (le pipeline linéaire).

**Loi d'universalité.** L'**orchestration** (l'équation) est l'invariant **domaine-agnostique** ; la spécialisation vit dans les **Workers**, les **Metrics** et les **contextes**, jamais dans le langage. C'est la thèse centrale du préprint.

---

## 7.9 Fondations Dérivées

Sections formalisées en **langage pur**.

### 7.9.1 Système de types : les conventions de passage

LIA-Code passe l'information selon **trois conventions**, un unique ABI :

- **By value = S (la sortie).** Le **contenu**. Gouverne le Flow et les opérateurs de composition `+ - * /`.
- **By address = E (la coordonnée).** La **localisation**. Gouverne `~`/`^` et le switch `C(_)`.
- **By type = signature `E -> S` (la nature).** Gouverne la **remplaçabilité** (W2, §5bis.2), le **polymorphisme** et la **composition**.

**Axiome O et passage d'information.** L'**Axiome O** (§7.5) est un **cas** de ce cadre : *by-value* (S) et *by-address* (E) sont des conventions **disjointes en type**. La fuite fermée par l'Axiome O est exactement « copier une adresse dans un emplacement by-value » : type-safe, mais le résultat n'est plus une adresse.

> **Horizon (non normatif).** *By-reference* et *by-name* (résolveur MetaContext) complètent l'ABI à **cinq** conventions ; formalisation renvoyée à une passe dédiée.

### 7.9.2 Le conditionnel émergent

**Pas de primitif `if`.** LIA-Code n'a **aucun primitif `if`** : le conditionnel **émerge** de la sélection sur une famille ou un Fork par un critère.

- `|{ A : B : C } *` = **switch** (sélection d'une branche) ; *la forme littérale v1.0.0 `{ A : B : C } *` n'est pas dérivable ; la forme Fork l'est* ;
- `~` / `^` = **if sur l'extremum** (localisation de la coordonnée) ;
- verdict `{Guess}` : **deux sorties et un repli** (`@PariTenu`, `@PariRefute`, et `@PariNonEtabli` quand rien n'est construit).

**Condition déclarative.** La condition vit dans la **métrique** ou le **verdict** (déclaratif), pas dans la syntaxe. Deux régimes : **eager** (Fork, évalue tout puis sélectionne) et **lazy** (séquentiel, court-circuite au premier satisfaisant, frugal). Cardinalité **inchangée** : le conditionnel est un **sous-produit gratuit**.

### 7.9.3 Stay = Reframe(R=0)

**Stay** est le **cas de base** de Reframe : la famille `D=0` est un seul mécanisme (reboucler tant que `R>0`, s'arrêter à `R=0` = Stay). Le critère de Stay est un **fixpoint expressif** (by-type) : la sortie est **stable en expressivité**, pas nécessairement en sémantique (by-value).

**Terminaison de Reframe.** Reframe reboucle tant que ré-injecter **augmente l'expressivité** ; Stay quand l'espace de sortie est **saturé**. Terminaison par **saturation expressive** (espace expressif borné). Le critère s'applique à un modèle **non-déterministe**.

> **Notation.** `R` est un **compteur décompté** par Reframe, pas une valeur qu'on écrit à zéro. `R=0` **écrit** est une **erreur de compilation**, par parité avec `@0` (§4.2). **Stay** n'est donc pas une forme écrite mais l'**état terminal atteint** quand `R` a été décompté jusqu'à 0.
>
> La forme **écrite** d'une action Stay dans un `[Doubt]` est `<< [cond && D=0]` (rejouer à delta thermique nul tant que la condition tient). Stay reste `Reframe(R=0)`, **cas de base**, pas un 26e primitif : cardinalité **25** intacte.

> **Compteur R, valeur par défaut.** En l'absence de clause `R=`, `R=1` par défaut (un tour), cohérent avec Reframe = récursion ×1 (§13.1) ; `<< D=0` / `<< D<0` / `<< D>0` nus valent **un tour**. `R` est un **budget maximal** : la **saturation expressive** peut terminer **par anticipation** (avant épuisement de `R`) ; l'état atteint est le même Stay.

### 7.9.4 Frugalité d'exécution : l'escalade par coût

Le principe **P1 (Économie)** gouverne le lexique **et** l'exécution. L'escalade a **trois échelons** ; on ne grimpe que lorsqu'il le faut :

- **Échelon 1, Température.** `Digg`/`Fly` rejoue une branche (change ΔT) = **frugal**.
- **Échelon 2, Intention.** `Rotate` / `@!` change l'Intention = **moyen**.
- **Échelon 3, Contexte.** `Turn` / `C` change le Contexte = **cher** (v1.0.0 : « change le domaine » ; voir ci-dessous).

Un `{Doubt}` relationnel combiné suit cette règle : il monte par paliers, l'Intention, puis le Contexte, puis le Rôle, posé en dernier (§10bis.9).

**Règle :** le moins cher d'abord ; on ne déplace la vague vers un axe plus coûteux que si le moins coûteux n'a **pas** levé le doute. C'est Occam **doublé** d'une économie de calcul. Cette loi justifie l'imbrication frugale de §7.3 (**Intention interne, Contexte externe** : le cher enveloppe le pas cher) et l'ordre inside-out du doute cumulé (§7.6 : thermique interne d'abord, relationnel externe ensuite).

Les échelons 1 à 3 restent dans le Domaine. `@I` est au-dessus. Rien n'est au-dessus de `@I`.

### 7.10 Examen des liens inter-Domaine (R-ID)

**Règle R-ID.** Avant de combiner deux Domaines (Far Jump, `@I{D::C}`, élargissement de la Frustration vers des domaines voisins), on examine leurs liens : ce que chaque Domaine apporte, et sur quoi porte le lien. Une combinaison inter-Domaine écrite sans cet examen donne un **avertissement** ; le Livre passe.

**Lien entre Domaines.** Le lien entre deux Domaines passe par le changement de Livre (§5.9) et par l'examen R-ID ; il n'a pas de forme écrite propre.

---

## 8. DCIA v2 : Modèle de Raisonnement

### 8.1 Les 4 Phases

| Phase | Lettre | Question | Fonction |
|-------|--------|----------|----------|
| **Décision** | D | "Quoi ?" | Routage, décomposition |
| **Contextualisation** | C | "Pour QUI ?" | Perspective métier |
| **Intention** | I | "Avec quel regard ?" | Profil Thermique Nommé |
| **Attention** | A | "Qu'émerge-t-il ?" | Connecteur multi-head, émergence |

### 8.2 Les 7 Intentions (Profils Thermiques Nommés)

| # | Intention | T (palier) | Caractère |
|---|-----------|-----------|-----------|
| 1 | **Analytique** | 0.05 | Froid. Rigueur maximale. |
| 2 | **Technique** | 0.20 | Précis. |
| 3 | **Curieux** | 0.35 | Exploratoire. |
| 4 | **Equilibre** | 0.50 | Point médian. |
| 5 | **Imaginatif** | 0.65 | Créatif. |
| 6 | **Prospectif** | 0.80 | Visionnaire. |
| 7 | **Delirium** | 0.95 | Chaud. Saut quantique. |

> **Spectre thermique discret.** Les 7 Intentions forment un **spectre discret** de **7 niveaux** régulièrement espacés : `0.05, 0.20, 0.35, 0.50, 0.65, 0.80, 0.95`, de pas (quantum) `δT = 0.15`. `δT = 0.15` est aussi le **pas minimum** (aucun pas plus fin) : le paradoxe de Zénon est **impossible par construction** et le Théorème D1 (§10bis.4) est **immédiat** (au plus 7 niveaux à parcourir). `δT = 0.15` par **défaut** si non déclaré ; déclaré, c'est une Constante de `[Constraints]`, jamais redéfinie ailleurs.
>
> Le tableau donne le palier de chaque Intention ; un balayage qui sortirait du spectre est ramené à 0.05 ou à 0.95 par le compilateur (R5b, §5.2). Les rôles se placent sur ces Intentions : le rôle Technicien travaille à l'Intention 2, Technique (§8.3).
>
> Cette correction répare l'incohérence interne entre un « spectre continu » et le « spectre thermique discret et fini » affirmé par D1.

> **T_max.** T_max est une Constante déclarée en `[Constraints]` ; 0,95 par défaut.

### 8.3 Alias Opérateurs

| Rôle métier | Intention de départ |
|-------------|---------------------|
| Average | Equilibre (4) |
| Expert | Technique (2) |
| Technician | Technique (2) |
| Manager | Prospectif (6) |

Le rôle Technicien (alias Technician) est à l'Intention 2 (Technique) ; il remplace la place de l'alias Technician à l'Intention 1 (Analytique) de la v1.0.0.

### 8.4 Deux Axes Dynamiques

| Axe | Phase | Nature | Balayage (séquentiel) | Modulation locale | Verrouillage |
|-----|-------|--------|------------------------|-------------------|--------------|
| **Intention** | I | Spectre **discret**, 7 niveaux [1→7] (δT = 0.15) | `@(-n+n)`, `@(+n-n)` (Rotate) | Digg/Fly | `@!N` |
| **Contexte** | C | Sélecteur discret nommé | `@C(C1:C2:C3)` (Turn) | `C(ctx)` | (aucun) |

D (Décision) et A (Attention) ne sont pas dynamiques, D est le point d'entrée, A le juge final. Les trois axes (ΔT, Intention, Contexte) sont strictement orthogonaux. Le Rôle, quatrième axe du Shump- (§6.4), porte l'Admonestation de l'Agent ; il n'a ni balayage ni modulation : il ne change que par le re-spawn du `{Doubt}` d'axe R (§10bis.9).

**Toutes ces formes sont séquentielles** (seul le Fork `|{ }` est parallèle, §7.3). Discriminant exclusif (§7.3) : **Reframe** (`@N`) est une récursion à rétroaction d'entrée (Sortie(k) → Entrée(k+1)), **non cumulative**, ×1, qui affine la réponse ou la question sans accumuler de sortie ; **Turn** (balaye le Contexte) et **Rotate** (balaye l'Intention) sont des balayages paramétriques qui **accumulent** leurs évaluations ×k.

L'axe `E` reste le **domaine d'entrée déclaré** du Fork, non défini par le balayage. `@I` (Savant Fou) reste un coup *one-shot* anti-stagnation.

**`@I`.** `@I` est un coup unique par branche ; 8 est la largeur maximale.

### 8.5 Fractalité en Phase A

```liacode
D >> C >> I >> |{ DCIA1 : DCIA2 : DCIA3 } >> Sync
```

La phase A peut orchestrer N sous-DCIAs via Fork. Hiérarchie par mode de raisonnement : agents **réflexifs** (MicroDCIA, phases D/C implicites, pattern connu) ; agents **délibératifs** (DCIA complet, D/C/I/A).

### 8.6 DCIA comme Entonnoir

```
D : Univers des Possibles → filtrage par décomposition
C : Contexte retenu → filtrage par intention
I : Convergence vers Probables → sélection par attention
A : Attracteur (ce qui émerge, singularité locale)
```

Le `gravity` du Manifeste contrôle l'intensité de l'entonnoir : gravity haute = convergence rapide ; gravity basse = divergence explorée.

---

## 9. Pipeline LSI v2.1 : Exemple Canonique

**LSI (LIA Smart Idea).** Nom de l'exemple canonique, tiré du *Smart Idea Hack*, une approche qui rend une question plus féconde au lieu de chercher un raccourci : on la décompose (W0), on la reformule (W1), on réduit l'espace des solutions (W2), on itère (W3) et on conteste (W4) avant la synthèse (A). v2.1 est la version de l'exemple.

### 9.1 Notation Condensée
```liacode
LSI(C=Infrastructure, I=Expert): W0 >> W1 >> W2 >> W3 @3 >> |{ W4 << D<0 : W3 @I } >> A
```
### 9.1b Avec Intent-Force
```liacode
LSI(C=Infrastructure, I=Expert): W0 >> W1 >> W2 @!1 >> W3 @3 >> |{ W4 << D<0 : W3 @I } >> A
```
### 9.1c Avec Singularité
```liacode
LSI(C=Infrastructure, I=Expert): W0 >> W1 >> W2 >> W3 @3 >> ! >> |{ W4 << D<0 : W3 @I } >> A
```

### 9.2 Les 6 Globules du Pipeline LSI

| Globule | Nom | Phase | Fonction |
|---------|-----|-------|----------|
| **W0** | Routeur | D | Décompose la question initiale. |
| **W1** | Reframeur | C | Reformule la question dans le contexte cible. |
| **W2** | Réducteur | I | Réduit l'espace des solutions. |
| **W3** | Cycleur | C | Itère sur les reformulations. |
| **W4** | Challengeur | I | Conteste la solution (Digg). |
| **A** | Attention | A | Synthèse finale. Émergence. |

---

## 10. Format Manifeste .lia

### 10.1 Définition

Un fichier `.lia` est un **manifeste** portant 6 fonctions simultanées : Programme, Documentation, Brevet, Compilation, Traçabilité, Identité.

### 10.2 Structure

```lia
# --- IDENTITE ---
Code(NOM_DU_MANIFESTE) {
    version: "x.y.z",
    lia: "1.0.2",
    auteur: "...",
    date: "YYYY-MM-DD",
    hash: "sha256:...",
    phase: D|C|I|A,
    intention: Intention,
    domaines: [Cyber, Finance],
    contextes: [Infrastructure, Tresorerie, Strategie, Social, Finance::Audit],
    max_branches: 8,
    gravity: 0.0-1.0,
    discovery: off | ask | auto,
    output_format: null | "<description>",
    parent: "PUID_parent" | null,
    licence: "LIA-IS Proprietary",
    adn_ref: "<ref>",
    domain: "<domaine>",
    perspective: "<rôle>",
    Ancillary[NOM_OUTIL] = "LIADN://…/NOM_OUTIL"
}

# --- CHAPITRES DU MAIN (préfixe Main. interne, non écrit) ---

[Globales]
    Detect : Detection score : float : range[0,20]
    T : Time elapsed : duration : unit[s,m,h,d]
    Auth : Auth state : enum : enum[valid,invalid,expired]
    Score : Score de risque : float : range[0,1]
    Note : Hypothese courante : texte
    E : Coordonnee de l espace des hypotheses : float : range[0,1]
[Metrics]
    Divg : Distance_Semantique
    Maillage : E : Grille_Reguliere : 0.1

# --- CHAPITRES SYSTEME DECLARES AVANT [Pipeline] ---

[Workers]
    W_Correlator : TimelineBuilder @1
    Grille_Reguliere : Maillage_Regulier
    A : Attention
[Workers.W_Sentinel]
    PatternMatcher @3

[Pipeline]
    W_Sentinel >> @Analyse >> A

[Hypotheses]
    H1 : Le pic de connexions precede l intrusion

# --- CHAPITRES DE RAISONNEMENT ---

[Detection.Analyse]
    $Score = W_Correlator
```

> `max_branches` ≤ 8 ; `domaines` et `contextes` qualifiés (§4.1) ; chapitres sans `Main.` (§4.1) ; `[Workers]` en lignes, Worker à corps par son seul paragraphe ; ligne `Maillage` en `[Metrics]` (§7.5) ; `[Workers]` et `[Constructs]` avant `[Pipeline]`, chapitres de raisonnement avant ou après ; déclaration de version `lia:` (§1bis : sans elle, erreur de compilation).
>
> Exemples : identifiants ASCII stricts. Ce bloc est un **gabarit** : ses valeurs méta-notées (`D|C|I|A`, `0.0-1.0`, `off | ask | auto`, `null | "<description>"`, `"PUID_parent" | null`) ne sont pas dérivables telles quelles.

> Le PUID du Globule courant est attribué par `Code()` à l'exécution ; il n'est pas un champ que le Rédacteur du Manifeste écrit. Le champ `parent: "PUID_parent"` référence l'identité du Globule père (lien de filiation), pas un élément du lexique.

### 10.3 Sémantique du champ `discovery`

| Valeur | Sémantique |
|--------|-----------|
| `off`  | Aucune navigation externe. Le Globule utilise son MasterCode embarqué. Mode autonome, zéro latence. |
| `ask`  | Navigation sur demande explicite. Mode interactif, l'opérateur contrôle chaque accès. |
| `auto` | Navigation automatique à chaque étape DCIA. Richesse maximale, latence accrue. |

**Règle absolue :** quelle que soit la valeur de `discovery`, le Manifeste est autoportant. `discovery` enrichit, il ne conditionne pas l'exécution.

### 10.4 Double Localisation HOT / COLD

- **Chemin HOT (Manifeste embarqué) :** chargé en mémoire au démarrage. Zéro latence. Détection temps réel.
- **Chemin COLD (archive) :** historique complet stocké hors-ligne ; le champ `adn_ref` pointe vers l'archive pour la forensique post-incident.

**Règle absolue :** le Manifeste est autoportant. Il ne dépend jamais d'un accès à l'archive pour fonctionner. L'archive enrichit, elle ne conditionne pas.

### 10.5 Bisimulation Clay : Observationnelle vs Comportementale

Deux Globules sont Clay-bisimilaires si et seulement si ils produisent les mêmes gravures dans les mêmes conditions. Les règles Clay (gravure R5-Clay, circulation R6-Clay) sont définies dans MDA-Spec-v1.1, distinctes des règles R1-R12 de cette spec.

**En clair.** Clay ne regarde que ce qui est gravé. Deux Globules sont Clay-bisimilaires quand, placés dans les mêmes conditions, ils laissent les mêmes traces gravées : vus de l'extérieur, on ne peut pas les distinguer. C'est une équivalence d'observateur, pas de mécanisme : elle dit « ils ont rendu la même chose », jamais « ils ont fait la même chose ». Les douze limites qui suivent en découlent ; la dernière le résume : Clay voit le résultat, pas l'intention.

12 limites identifiées : (1) Clay ne capture pas les états internes non gravés ; (2) ne distingue pas exécution réelle et simulée ; (3) granularité dépend de la fréquence de gravure ; (4) absence de gravure ≠ preuve d'absence d'activité ; (5) un résultat correct peut venir d'un chemin incorrect ; (6) ne détecte pas les optimisations internes ; (7) la composition de Clay-bisimulations n'en est pas nécessairement une ; (8) effets de bord non gravés invisibles ; (9) sémantique dépendante du schéma Clay ; (10) deux processus différents au même résultat sont indistinguables ; (11) ordre de gravure non déterministe en Fork ; (12) Clay ne capture pas l'intention, seulement le résultat.

### 10.6 Version et conversion

Un Livre `lia: "1.0.1"` reste écrit et jugé en v1.0.1 (§1bis). Le passage en v1.0.2 se fait par le **convertisseur**, qui écrit un **nouveau** Livre et ne réécrit jamais l'original ; tout ce qui n'est pas mécanique est signalé au Rédacteur du Manifeste, jamais réécrit en silence. LIA-Composer écrit la ligne `lia:` à l'enregistrement. Le témoin de référence de l'écriture v1.0.2 est le Livre Langston 1983 réécrit selon les règles de l'appel (§10bis.0), sans réducteur après `@I{D::C}`.

### 10.7 Outils : `[Tool.Nom]`

**Outil.** Un Outil est un **Worker déterministe qui agit** (GF4) : il exécute une commande et rend sa valeur. Ce n'est pas un Construct : il n'a pas de Linéaire en primitives. Le chapitre système `[Tool]` s'écrit une fois ; chaque Outil est un paragraphe `[Tool.Nom]`, fait de lignes `Clé : valeur`. `Target`, `Shell` et `Command` sont obligatoires, une fois chacune ; `Destructive`, `Export`, `ErrorHandler` sont facultatives, au plus une fois ; `Input` est facultative et peut être répétée ; toute autre clé est une erreur de compilation :
- `Target` : la machine visée ;
- `Shell` : le Shell qui exécute la commande ;
- `Command` : une **chaîne littérale**, fixe ; elle ne contient aucune Globale du Livre ; elle rend sa valeur ;
- `Destructive` : `No` ou `Yes` ; la marque est lue par l'exécuteur, sans changer le sens de la spec ;
- `ErrorHandler` : une **chaîne littérale** fixe, comme `Command`, sans Globale ; quand `Command` échoue, l'exécuteur la lance (même `Target`, même `Shell`) ; si elle réussit, l'Outil est tenu pour réussi : `Export` rend la valeur rendue par `ErrorHandler`, la Globale exportée reçoit ce que la commande de secours a rendu et le Livre continue comme si `Command` avait réussi ; le Rédacteur écrit donc un secours qui rend la même mesure ; si elle échoue, RunTime Error ;
- `Input` : le nom, sans `$`, d'une Globale déclarée ; l'exécuteur passe sa valeur à la commande en **argument**, jamais collée dans le texte de `Command`, qui reste fixe ; un Outil peut porter plusieurs lignes `Input`, passées dans l'ordre où elles sont écrites (premier argument, deuxième…) ;
- `Export` : le nom, sans `$`, de la Globale déclarée en `[Globales]` qui reçoit la valeur rendue ; c'est la seule écriture d'une Globale par un Outil, comme `export:` pour un Construct. Les deux graphies sont gardées : `Export` est une clé d'Outil, `export:` une ligne d'en-tête d'instance.

**Shells et machines**. `Shell` et `Target` nomment des entrées que l'exécuteur doit connaître ; une entrée inconnue au Run est une RunTime Error qui arrête le Livre. La liste des Shells autorisés et l'inventaire des machines (simulées ou réelles) sont des règles de l'exécuteur, pas de la spec.

**Appel.** `@Tool.Nom` est un **Call** qui revient, partout, même en dernière étape d'un pipeline ; la Globale exportée est vue à son retour. Un pipeline de commandes s'exécute dans l'ordre écrit et **s'arrête au premier échec** : un Outil qui échoue, sans `ErrorHandler` ou dont l'`ErrorHandler` échoue aussi, lève une RunTime Error qui arrête le Livre.

**Manifeste d'Outil**. Un Livre qui a un chapitre `[Tool]` est un **Manifeste d'Outil** : il ne contient aucun Construct (`{Guess}`, `{Within}`, `{Dunn}`) ni `@I` ; `[Tool]` et un Construct (ou `@I`) dans le même Livre : erreur de compilation. Un Manifeste de raisonnement appelle une fonction d'un Manifeste d'Outil (`@MCO::Memory.GetUsages`) par un **Call local** au Manifeste qui l'émet : l'Outil est une bibliothèque, sa fonction se déroule dans l'exécution de l'appelant ; ce n'est pas un Far Jump.

**Déclaration des Outils.** C'est au Rédacteur du Manifeste de déclarer les Livres d'Outil que le Manifeste va utiliser : `@MCO::…` est alors un Call qui revient, et tout autre `@Livre::…` un Far Jump. Un appel à un Manifeste d'Outil sans déclaration est une erreur bloquante. La déclaration s'écrit dans l'en-tête, une ligne par Manifeste d'Outil : `Ancillary[MCO] = "LIADN://…/MCO"`. Le nom entre crochets est le nom interne du Manifeste d'Outil, celui de son `Code(…)`, casse comprise (§5.7) : c'est par ce nom que le Manifeste appelant le désigne, dans la déclaration comme dans l'appel. L'adresse est une adresse `LIADN://` qui finit par ce nom, ou le chemin complet du Manifeste ; elle n'est écrite qu'à cet endroit : partout ailleurs, le Manifeste d'Outil est désigné par son nom (`@MCO::…`). Au Compute du Manifeste appelant, le Livre trouvé à l'adresse doit porter le nom déclaré : `Ancillary[MCO]` dont l'adresse mène à un Livre `Code(MCO_v2)` est une erreur bloquante. Le chemin complet sert à écrire et à essayer un Manifeste. Quand le Manifeste appelant est en Zone Immutable (§1bis), l'adresse désigne un artefact de cette Zone ; sinon, erreur bloquante. La résolution d'une adresse `LIADN://` relève du document Sécurité / MDA-Spec.

**Fin d'un Manifeste d'Outil : Compute, jamais Go.** Un Manifeste d'Outil **ne s'exécute jamais** : c'est une bibliothèque de fonctions pour l'interface avec le système, utilisée par le Manifeste qui l'appelle. Son pipeline se termine par `Compute`, qui vérifie qu'il respecte les contraintes du langage ; il n'a jamais de `Go`.

Le Manifeste appelant appelle ses fonctions par Call, dans son propre `Go`. Un `Go` écrit dans un Manifeste d'Outil, ou un `[Pipeline]` d'Outil qui ne finit pas par `Compute`, est une erreur de compilation ; le message dit clairement que le Manifeste est une bibliothèque de fonctions, donc sans `Go`.

**Structure DCIA d'un Manifeste d'Outil**. Le Main porte le Contexte (`domain`) ; le Chapitre porte le Contexte du travail ; le Paragraphe porte le besoin ; son pipeline enchaîne les Outils dans l'ordre écrit. La décision (D) se prend dans le raisonnement qui appelle le Livre.

**Version.** `[Tool.Nom]` est une écriture de la v1.0.2 ; `Tool` est un nom réservé. Dans un Livre `lia: "1.0.1"`, la forme reste `$Shell = … >> Executer`.

Exemple (surveillance de la mémoire, en deux Livres). Le Livre d'Outil `MCO` relève les mesures et arrête un processus ; il ne décide rien. Le Livre de raisonnement `Surveillance_Memoire` appelle ses fonctions par Call et décide : RAM au-dessus de son seuil, MIA présente à SIA les cinq processus les plus gourmands et SIA tranche, Laisser ou Stop ; avant l'arrêt, Conti donne un contre-avis, d'un modèle hors de ceux choisis pour les autres rôles, pour éviter les consensus mous, comme avant tout Outil `Destructive : Yes` ; swap au-dessus de son seuil, SIA vérifie que rien n'est compromis ; pic du swap au-dessus du seuil, LIA indique que la mémoire devrait être augmentée.

MIA, SIA, LIA et Conti sont des Workers déclarés sous `[Workers]`, avec leur rôle ; un Worker peut contenir un Agent (§5bis.1). Les Globales déclarées à l'identique dans les deux Livres sont celles du Livre appelant (§5.11).

```lia
Code(MCO) {
    lia: "1.0.2",
    domain: "Windows"
}
[Globales]
    MemoryUsage : Usage de la RAM en pourcentage : float : range[0,100]
    SwapUsage : Usage du fichier d echange en pourcentage : float : range[0,100]
    SwapPeakUsage : Pic d usage du fichier d echange en pourcentage : float : range[0,100]
    RAMTop5Process : Cinq processus les plus gourmands : texte
    ProcessToStop : Processus a arreter, nomme par SIA : texte
[Pipeline]
    @Memory.GetUsages >> Compute

[Memory.GetUsages]
    @Tool.GetRAMUsages >> @Tool.GetSwapUsages >> @Tool.GetSwapPeakUsage >> @Tool.GetRAMTop5Process
[Memory.Stop]
    @Tool.StopProcess

[Tool]
[Tool.GetRAMUsages]
    Target : LocalHost
    Shell : PowerShell
    Command : "$os = Get-CimInstance Win32_OperatingSystem ; [math]::Round((($os.TotalVisibleMemorySize - $os.FreePhysicalMemory) / $os.TotalVisibleMemorySize) * 100)"
    Destructive : No
    Export : MemoryUsage
[Tool.GetRAMTop5Process]
    Target : LocalHost
    Shell : PowerShell
    Command : "Get-Process | Sort-Object WorkingSet64 -Descending | Select-Object -First 5 Name, @{N='RAM_MB';E={[math]::Round($_.WorkingSet64/1MB,0)}}"
    Destructive : No
    Export : RAMTop5Process
[Tool.GetSwapUsages]
    Target : LocalHost
    Shell : PowerShell
    Command : "$p = Get-CimInstance Win32_PageFileUsage ; [math]::Round($p.CurrentUsage / $p.AllocatedBaseSize * 100)"
    Destructive : No
    Export : SwapUsage
[Tool.GetSwapPeakUsage]
    Target : LocalHost
    Shell : PowerShell
    Command : "$p = Get-CimInstance Win32_PageFileUsage ; [math]::Round($p.PeakUsage / $p.AllocatedBaseSize * 100)"
    Destructive : No
    Export : SwapPeakUsage
[Tool.StopProcess]
    Target : LocalHost
    Shell : PowerShell
    Command : "Stop-Process -Name $args[0] -Force"
    Input : ProcessToStop
    Destructive : Yes
```

`Input : ProcessToStop` : l'exécuteur passe la valeur de la Globale en argument ; avec plusieurs lignes `Input`, les arguments suivent l'ordre d'écriture ; la façon dont `Command` désigne l'argument (`$args[0]` en PowerShell) est une règle de l'exécuteur, selon le Shell.

```lia
Code(Surveillance_Memoire) {
    version: "0.1.0",
    lia: "1.0.2",
    intention: Technique,
    Ancillary[MCO] = "LIADN://…/MCO"
}

[Constraints]
    MaxMemoryUsage : Seuil d alerte RAM : float : range[0,100] = 80
    MaxSwapUsage : Seuil d alerte swap : float : range[0,100] = 80
[Globales]
    MemoryUsage : Usage de la RAM en pourcentage : float : range[0,100]
    SwapUsage : Usage du fichier d echange en pourcentage : float : range[0,100]
    SwapPeakUsage : Pic d usage du fichier d echange en pourcentage : float : range[0,100]
    RAMTop5Process : Cinq processus les plus gourmands : texte
    ProcessToStop : Processus a arreter, nomme par SIA : texte
    Decision : verdict de SIA sur les cinq processus : enum : enum[Laisser,Stop]
    Compromis : SIA trouve quelque chose de compromis : enum : enum[Oui,Non]
    Avis : contre-avis de Conti sur l arret : enum : enum[Accord,Refus]

[Workers]
    MIA : Maintenance
    SIA : Securite
    LIA : Live_Orchestration
    Conti : Surveillance
    Mesure : Mesure_Critere
    A : Attention

[Pipeline]
    @MCO::Memory.GetUsages >> @Releve.RAM
[Releve.RAM]
    Check( $MemoryUsage : @Releve.Critere_RAM : @Releve.RAMHaute ) >> @Releve.Swap
[Releve.RAMHaute]
    ## MIA presente a SIA les 5 processus les plus gourmands ; SIA tranche, Laisser ou Stop, et nomme le processus
    $Decision = [ $RAMTop5Process >> MIA >> SIA ]
    >> $ProcessToStop = [ $RAMTop5Process >> SIA ]
    >> Check( $Decision : @Releve.Critere_Stop : @Releve.Arret ) >> @Releve.Swap
[Releve.Arret]
    ## Conti donne un contre-avis avant l arret, Outil Destructive
    $Avis = [ $ProcessToStop >> Conti ]
    >> Check( $Avis : @Releve.Critere_Avis : @Releve.Stop ) >> @Releve.Swap
[Releve.Stop]
    @MCO::Memory.Stop >> @Releve.Swap
[Releve.Swap]
    Check( $SwapUsage : @Releve.Critere_Swap : @Releve.SwapHaut ) >> @Releve.Pic
[Releve.SwapHaut]
    ## MIA remonte l information a SIA ; SIA verifie que rien n est compromis
    $Compromis = [ $SwapUsage >> MIA >> SIA ]
    >> Check( $Compromis : @Releve.Critere_Compromis : @Releve.Alerte ) >> @Releve.Pic
[Releve.Alerte]
    A >> Go
[Releve.Pic]
    Check( $SwapPeakUsage : @Releve.Critere_Pic : @Releve.Augmentation ) >> Go
[Releve.Augmentation]
    ## LIA indique que la memoire devrait etre augmentee
    LIA >> Go
[Releve.Critere_RAM]
    ## critere : $MemoryUsage au-dessus de $MaxMemoryUsage
    Mesure << [$MemoryUsage > $MaxMemoryUsage]
[Releve.Critere_Stop]
    ## critere : SIA a tranche Stop
    Mesure << [$Decision = Stop]
[Releve.Critere_Avis]
    ## critere : Conti donne son accord a l arret
    Mesure << [$Avis = Accord]
[Releve.Critere_Swap]
    ## critere : $SwapUsage au-dessus de $MaxSwapUsage
    Mesure << [$SwapUsage > $MaxSwapUsage]
[Releve.Critere_Compromis]
    ## critere : SIA a trouve quelque chose de compromis
    Mesure << [$Compromis = Oui]
[Releve.Critere_Pic]
    ## critere : $SwapPeakUsage au-dessus de $MaxSwapUsage
    Mesure << [$SwapPeakUsage > $MaxSwapUsage]
```

---

## 10bis. CONSTRUCTS

> **Chapitre dédié.** Tout le matériel des *Constructs nommés* de LIA-Code est consolidé **ici, et nulle part ailleurs**. Le corps normatif (lexique §3, algèbre §7, exemples §9) ne porte que des **renvois** vers ce chapitre. `{Doubt}` est le Construct canonique.

### 10bis.0 Définition-cadre d'un Construct (P1-safe)

Un **Construct** est un assemblage de primitives de raisonnement ; une primitive seule n'est pas un Construct. Un **Construct nommé** (`{Doubt}`, `{Guess}`, `{Dunn}`, `{Within}`, `@I{…}` réductible) est une forme nommée/abrégée dont la sémantique est **entièrement définie par sa Linéaire vers les primitifs existants** (preuve P1 par la Linéaire) ; `@I{…}` n'est un Construct que réductible (tous les Contextes cibles prévus, Linéaire affichée), sinon c'est le primitif `@I`, qui ouvre le non prévu (§10bis.12) ; un Construct peut aussi s'écrire en linéaire, directement en primitifs (§10bis.14).

Un Construct **n'est pas un primitif** : il n'apparaît pas au lexique (§3) et **n'incrémente jamais le compte**, qui reste **25** (§3.7). Trois obligations pour tout Construct :

1. **Preuve de Linéaire** total vers des primitifs (toute forme du Construct se réécrit en primitifs, sans reste) ;
2. **Datation** honnête (date d'apparition de la forme, sans antidate) (datations : §13.4) ;
3. **Frontière des primitifs** : un Construct *mobilise* des primitifs, il ne les *contient* pas et n'en *crée* pas. En particulier, les opérateurs de relation `~`/`^` (primitifs #24/#25) restent définis en §3.3bis ; ce chapitre les **emploie** sans les redéfinir.

> **Linéaire.** La Linéaire est la forme qui découle de la Compilation, organisée en sections identifiables, donc rejouables, au travers des caractères `[` et `]`. Elle permet de rejouer une partie de l'équation, donc d'approcher la preuve ou la réfutation.
>
> **RÈGLE D'OR.** Pas de Construct sans Linéaire Complète. Tout Construct est présenté **AVEC sa Linéaire** : un Construct sans Linéaire affichée est une **boîte noire interdite**. **Critère d'admission :** si la Linéaire n'est pas **totale** (la forme ne se réécrit pas intégralement en primitifs), alors le prétendu Construct est un **primitif déguisé**, l'admission est refusée et la question **remonte au débat P1** (preuve d'irréductibilité requise pour un primitif).
>
> Le catalogue (§10bis.11) applique cette règle ligne à ligne. **Seule exception écrite :** le re-spawn sous l'Admonestation, relocalisation de l'axe R du `{Doubt}` relationnel, est une opération du compilateur, nommée comme telle, hors des 25 primitifs ; la Linéaire du `{Doubt}` est totale hors ce re-spawn (§6.4, §10bis.9).

*Cette définition pose le cadre **sans violer P1** : nommer « Construct » une composition ne lui confère aucun statut primitif, et le compte reste 25.*

**Plusieurs instances.** Un même Construct peut apparaître plusieurs fois dans un Livre. Toute instance est nommée, même seule dans le Livre. Elle se déclare une fois sous le chapitre `[Constructs]`, par son type et son nom (`[Guess.Nom]`) ; ses sous-paragraphes s'écrivent `[Nom.Sous]`. Le nom d'instance est unique dans le Livre et n'est pas aussi un nom de chapitre. En interne, le compilateur garde le nom complet `Main.Constructs.Guess.Nom.Sous` (WhereAmI, trace).

**Fonction appelée par Call**. Un Construct appelé (`{Guess}`, `{Within}`, `{Dunn}`) est une **fonction** : son appel est un **Call**, qui garde l'adresse de retour. L'appel s'écrit dans un pipeline par le nom court de l'instance, ses énoncés et ses issues : `>> {Tri}( $Mesure : @Revoir, , @Parier )`.

L'issue choisie s'exécute **dans l'instance** ; la fin de l'instance est le **Return implicite** ; l'exécution reprend à l'étape écrite après l'appel, qui est la **suite des issues sans place** (Fallback). Une place qui porte un label est un Goto : on ne revient pas, sauf dans une branche de Fork fermée par un Sync, où elle vaut Call (§5.7).

Dans `{Tri}( $Mesure : @Revoir, , ) >> A`, après `Dehors` l'exécution va à `Revoir` et `A` n'est pas joué ; pour rejoindre `A` après `Revoir`, le Rédacteur l'écrit à la fin de `Revoir`. Une instance compte pour **un seul Paragraphe** : un saut vers un label de l'instance y est un Jump, permis ; un Long Jump, un Far Jump ou un saut thermique qui vise l'extérieur, écrits dans l'instance, sont des erreurs de compilation ; on n'entre jamais dans une instance par un saut, on l'appelle.

Dans une issue, un Worker est un Call qui revient. Les valeurs que rend une instance passent par `export:`, écrit une fois dans son en-tête ; une variable écrite dans l'instance et lue après le Call sans y être exportée est une erreur de compilation.

L'appelant aiguille sur l'issue où l'instance a fini par les places de l'appel (§5.5). Une RunTime Error levée dans une instance n'est captée par aucun Construct englobant : elle arrête le Livre.

**Forme d'appel.** Un Construct s'appelle par le **nom court** de son instance, suivi, entre parenthèses, de ses **énoncés** puis de ses **issues** : `{Nom}( Énoncé1, …, Énoncén : Issue1, …, Issuen )`. Le nom court suffit parce que les instances et les Workers sont déclarés avant `[Pipeline]` (§4.1) et que leurs noms courts sont uniques dans le Manifeste ; le compilateur garde le nom long, `Main.Constructs.Within.Tri`, pour son organisation interne. L'appel se lit de gauche à droite : ce qui est jugé, puis selon quels critères, puis où aller.

- **Énoncés.** Avant le `:`, séparés par des virgules. L'énoncé ne s'écrit qu'à l'appel, jamais dans l'en-tête de l'instance. Un énoncé est une chaîne, ou une variable : la valeur que le Livre a produite et que le Construct juge.
  `{Tri}( $Mesure : … )` · `{Achat}( "c etabli", "c infirme" ) >> A` (sans aiguillage, l'appel ne porte que ses énoncés)
- **Critères.** Un `{Within}` ou un `{Guess}` peut recevoir ses deux critères à l'appel, juste après son énoncé : d'abord le critère du dedans (`{Within}`) ou d'acceptation (`{Guess}`), puis le critère opposable, celui du `_Dehors`, écrit sans négation. Un critère ne lit jamais une Variable (GF5) : une Globale ou une locale en place de critère est une erreur de compilation.
  `{Filtre}( $Mesure, "la mesure reste sous le seuil annonce", "la mesure depasse le seuil annonce" : … )`
- **Texte ou Constante.** Un critère, ou un énoncé écrit en texte, utilisé une seule fois dans le Livre, s'écrit en texte explicite ou, si le rédacteur le préfère, en Constante de type `texte`, déclarée en `[Constraints]` avec sa valeur et lue par `$Nom`. Utilisé en plusieurs endroits du Livre, il est une Constante.
  `{Filtre}( $Mesure, $SourceCitee, $SourceContredite : … )`
- **Issues.** Après le `:`, l'appel a autant de places que le Construct a d'issues, ni plus ni moins : par position, une place par issue, vide au besoin, `{Tri}( $Mesure : @Revoir, , )` ; `{Tri}( $Mesure : @Revoir, @Parier )` est une erreur de compilation.

  Un appel sans aucune issue (`{Achat}( "c etabli", "c infirme" ) >> A`) et les issues nommées, dont une seule peut être écrite, ne changent pas. Une place porte le label où l'exécution va quand l'instance finit sur cette issue, comme une voie d'aiguillage.

  Dans une branche de Fork fermée par un Sync, une place remplie vaut Call : dans `|{ {Tri}( $Mesure : @Revoir, , ) >> W3 : W2 } + >> A`, `Revoir` s'exécute, revient, `W3` reçoit son résultat, puis la branche arrive au Sync, qui reçoit ce que rend `W3` ; `A` est joué dans tous les cas. Les places suivent strictement l'ordre du binaire réfléchi.
  `{Tri}( $Mesure : @Revoir, , @Parier )`
- **Fallback.** Le Fallback d'un Construct vaut pour toute issue non traitée ou non prévue : une place laissée vide, ou une issue que l'appel ne nomme pas, prend le Fallback. Ce n'est pas le paragraphe de repli de l'instance (`[Nom.PariNonEtabli]` d'un `{Guess}`), qui s'exécute dans l'instance avant le Return implicite et reste à écrire (non-flottement, §10bis.10) : le Fallback est l'absence de renvoi.

  Le 11 d'un `{Guess}` et le 00 d'un `{Within}` à critère `Decidable` ne sont pas des issues non prévues : ils restent des erreurs d'exécution, que le Fallback ne masque pas.
- **Issues nommées.** Une place peut aussi nommer l'issue.
  `{Lien}( "lien plausible" : "PariTenu" >> @Debattre, "PariRefute" >> @Revoir )`
- **Écritures retirées.** L'appel nu (`{Tri}` ou `{Within.Tri}` sans parenthèses) et l'énoncé écrit dans l'en-tête de l'instance sont retirés en v1.0.2 : erreur de compilation (§1bis). `export:` reste dans l'en-tête de l'instance.
- Un Construct à plus d'issues, déclaré par le Rédacteur du Manifeste, n'a pas d'écriture en v1.0.2.

**Règles de l'appel.** Les points suivants complètent la forme d'appel.
1. *Énoncés.* Chaque énoncé se lie, par sa position, à une locale réservée de l'instance : un ou trois pour `{Guess}` et pour `{Within}`, l'énoncé seul (`$Pari`, `$Enonce`) ou l'énoncé puis ses deux critères, `{Parier}( "La mesure est stable", "ecart faible", "ecart fort" : @Tenu, @Refute )` ; deux pour `{Dunn}` (`$Pour` puis `$Contre`) ; un autre nombre est une erreur de compilation.

   Le compilateur connaît ce nombre quand il lit l'appel, parce qu'un Construct s'écrit avant d'être utilisé, comme une fonction (§4.1). Le compilateur écrit l'énoncé reçu en tête de la Linéaire.
2. *Critères.* Une instance reçoit ses critères par ses paragraphes (`[Nom.Critere]` et `[Nom.Critere_Dehors]`, ou `[Nom.CriteresAcceptation]` et `[Nom.CriteresAcceptation_Dehors]`) ou à chaque appel, jamais les deux ; passés à l'appel, ces paragraphes ne s'écrivent pas, et le compilateur les écrit dans la Linéaire avec le texte reçu.

   « Jamais les deux » vise le couple critère et critère opposé ; `Critere_Detail` reste un paragraphe ; les critères reçus sont propres à chaque appel, comme l'énoncé (règle 7). Un critère passé en texte est jugé comme un Check sémantique, même sur une mesure chiffrée ; un critère en contrainte, comme un Check discret ; la ligne `Decidable` ne s'écrit que dans `[Nom.Critere]`. Un `{Dunn}` ne reçoit pas de critère : ses deux énoncés sont ses textes.
3. *Texte répété.* Un même texte écrit dans plusieurs appels est une erreur de compilation, dont le message demande une Constante.
4. *Ordre des places,* en sautant les codes sans issue : `{Dunn}` 00 `NonEtabli`, 01 `Refute`, 11 `Incertain`, 10 `Tenu` (quatre places) ; `{Within}` 01 `Dehors`, 11 `Incertain`, 10 `Dedans` (trois places) ; `{Guess}` 01 `PariRefute`, 10 `PariTenu` (deux places) ; le repli `PariNonEtabli` (00) relève du Fallback et reste aiguillable par son nom ; le 00 de `{Dunn}` est une issue, avec sa place ; le 11 d'un `{Guess}` et le 00 d'un `{Within}` à critère `Decidable` restent des erreurs d'exécution, que le Fallback ne masque pas.

   Le compte des places est celui du type : une instance `{Within}` qui finit sur `Detail` ou `Portee` (défaut S3 du 11) s'aiguille avec des issues nommées.
5. *Fallback.* Il continue à l'étape écrite après l'appel, qui est la suite des seules issues sans place ; une place qui porte un label est un Goto, sans retour, sauf dans une branche de Fork fermée par un Sync, où elle vaut Call (§5.7) : l'étape écrite après l'appel reçoit alors le résultat de l'issue jouée, puis la branche arrive au Sync, `|{ {Tri}( $Mesure : @Revoir, , ) >> W3 : W2 } + >> A`. Quand l'appel est la dernière étape, le cadre finit, comme après toute dernière étape ; l'étape après l'appel reçoit la sortie de la dernière étape de l'issue jouée (règle du Call, §5.7) ; une valeur nommée passe par `export:`.
6. *Issues nommées.* Dans un même appel, les issues sont toutes nommées ou toutes par position ; une issue non citée prend le Fallback ; l'aiguillage nommé écrit après l'appel, `{Tri}( $Mesure ) >> |{ "Dehors" >> @Revoir }`, reste lu comme les mêmes issues nommées.
7. *Écritures retirées.* La forme longue `{Within.Tri}( … )` et l'appel par le label du paragraphe d'entrée (`@Tri`) sont retirés aussi ; une sortie de Check, une voie d'aiguillage ou un `Digg(@…)` qui mène à un Construct passe par un Paragraphe qui écrit l'appel ; les locales de l'instance sont propres à chaque appel ; les Livres `lia: "1.0.1"` ne changent pas.

**Exemples d'appel.** Les trois Constructs s'appellent de la même façon. Le Livre ci-dessous montre :
1. `{Tri}( $Mesure : @Revoir, , @Parier )` : un énoncé, la Globale `$Mesure`, et trois places par position, 01 `Dehors`, 11 `Incertain`, 10 `Dedans` ; la place du 11 est vide : `Incertain` prend le Fallback ;
2. `{Lien}( "lien plausible" : "PariTenu" >> @Debattre, "PariRefute" >> @Revoir )` : des issues nommées ; le repli `PariNonEtabli`, non cité, prend le Fallback ;
3. `{Achat}( "c etabli", "c infirme" )` : deux énoncés, `$Pour` puis `$Contre`, et pas d'issues ; les quatre issues sont câblées dans l'instance ; la Globale `Score` sort par l'`export:` de l'en-tête d'instance, seul moyen de rendre une valeur nommée au retour d'un Construct ;
4. `{Filtre}( $Mesure, "la mesure reste sous le seuil annonce", "la mesure depasse le seuil annonce" : @Conclure, , @Recouper )` : l'énoncé puis ses deux critères, en texte explicite, parce qu'ils ne servent qu'une fois ; l'instance `Filtre` n'écrit pas de paragraphe de critère ;
5. `{Filtre}( $Mesure, $SourceCitee, $SourceContredite : … )` : les mêmes places de critère, remplies par deux Constantes de `[Constraints]`, parce que ces critères servent en deux endroits du Livre.

Hors Construct, `$Mesure = W1` écrit directement la Globale, que `{Tri}` lit aussitôt.

```lia
Code(Ex_Appels_Constructs) {
    version: "0.1.0",
    lia: "1.0.2",
    intention: Analytique
}

[Constraints]
    SourceCitee : Critere de fiabilite : texte = "la source est citee et datee"
    SourceContredite : Critere opposable : texte = "une autre source datee contredit la mesure"
[Globales]
    Mesure : Resultat de l analyse : texte
    Score : Score de risque : float : range[0,1]

[Workers]
    W0 : Observation
    W1 : Analyse
    W2 : Etude
    A : Attention

[Constructs]
[Within.Tri]
[Tri.Critere]
    W2
[Tri.Critere_Dehors]
    W2
[Tri.Dehors]
[Tri.Incertain]
    W2
[Tri.Dedans]
    W2
[Guess.Lien]
[Lien.Operation]
    W2
[Lien.CriteresAcceptation]
    W2
[Lien.CriteresAcceptation_Dehors]
    W2
[Lien.PariRefute]
    A
[Lien.PariTenu]
    A
[Lien.PariNonEtabli]
    A
[Dunn.Achat]
    export: [Score]
[Achat.NonEtabli]
    A
[Achat.Refute]
    $Score = W2
[Achat.Incertain]
    A
[Achat.Tenu]
    $Score = W2
[Within.Filtre]
[Filtre.Dehors]
[Filtre.Incertain]
    W2
[Filtre.Dedans]
    W2

[Pipeline]
    W0 >> @Examen
[Raisonnement.Examen]
    ## 1. un enonce, trois places par position (01 Dehors, 11 Incertain vide, 10 Dedans)
    $Mesure = W1 >> {Tri}( $Mesure : @Revoir, , @Parier )
[Raisonnement.Revoir]
    W2 >> @Verifier
[Raisonnement.Parier]
    ## 2. issues nommees ; le repli PariNonEtabli, non cite, prend le Fallback
    {Lien}( "lien plausible" : "PariTenu" >> @Debattre, "PariRefute" >> @Revoir )
[Raisonnement.Debattre]
    ## 3. deux enonces, Pour puis Contre, sans issues ; Score sort par export:
    {Achat}( "c etabli", "c infirme" ) >> A
[Raisonnement.Verifier]
    ## 4. l enonce puis ses deux criteres, en texte explicite (une seule fois dans le Livre)
    {Filtre}( $Mesure, "la mesure reste sous le seuil annonce", "la mesure depasse le seuil annonce" : @Conclure, , @Recouper )
[Raisonnement.Recouper]
    ## 5. criteres en Constantes : ils servent ici et dans Conclure
    {Filtre}( $Mesure, $SourceCitee, $SourceContredite : @Conclure, , @Conclure )
[Raisonnement.Conclure]
    $Mesure = W2 >> {Filtre}( $Mesure, $SourceCitee, $SourceContredite ) >> A
```

**Écriture des paramètres.** Dans une forme écrite, « … » abrège tous les paramètres : ce n'est pas un trou, et la forme n'évite pas de les fournir tous.

### 10bis.1 `{Doubt}`, Construct canonique

`{Doubt}` est le **Construct canonique** de LIA-Code. Construit AU-DESSUS des primitifs existants, il a sa Linéaire dans le Manifeste. Analogie : macro-assembleur, les opcodes ne changent pas, le vocabulaire de composition s'étend.

Notation dans `[Pipeline]` : `{Doubt}`. Déploiement : résolu via le chapitre `[Doubt]` (§4.1).

**`{Doubt}` est le Construct de doute de LIA-Code**, l'interrogation *après* l'opération. Ses trois actions thermiques (Stay, Digg, Fly) couvrent la remise en cause sur l'axe ΔT (régime thermique, §10bis.8) ; son régime relationnel (§10bis.9) couvre les axes Contexte/Intention.

Son **frère** `{Guess}` (§10bis.10) porte le geste symétrique, le pari *avant* l'opération. P1 s'applique au niveau Construct comme au niveau primitif : **chaque Construct a une Linéaire intégrale en primitifs** (règle d'or §10bis.0). **Cardinalité primitive inchangée. Zéro ajout.**

**Obligation de manifeste.** `{Doubt}` étant un **Construct**, tout programme qui l'invoque **DOIT fournir son bloc `[Doubt]`** dans le manifeste, sinon **erreur de compilation**. C'est le **parallèle** de la règle de non-flottement de `{Guess}` (verdict à destinations câblées) : un Construct sans sa table de résolution est une boîte noire interdite (§10bis.0).

### 10bis.2 Grammaire EBNF : Extension Manifeste

```ebnf
(* Chapitre du Main : §4.1. *)
doubt_section   ::= '[Doubt]' doubt_entry*
doubt_entry     ::= 'B(' entier ')' ':' condition '>>' action
(* ciblage POSITIONNEL par branche B(k) ; au plus une entrée par branche *)
condition       ::= constraint_expr
action          ::= 'Stay' | 'Digg' | 'Fly' | 'Digg(' label ')' | 'Fly(' label ')'
```

> `doubt_comment` est retiré (§4.6). Un commentaire de fin d'entrée `B(k)` se place sur une ligne isolée commençant par `#`.

### 10bis.3 Construct `{Doubt}` : format et invariants

Le doute est **une condition par branche** du Fork impacté, pas un état global. La condition EST le doute.

**Règle de déploiement** pour chaque entrée Wi :

```
condition tenue + Stay     →  Wi << [condition && D=0]
condition tenue + Digg     →  Wi << [condition && D<0]
condition tenue + Fly      →  Wi << [condition && D>0]
condition non tenue        →  Wi inchangé
fork non cité           →  jamais doubté
```

**Les trois actions :**

| Action | ΔT | Sémantique |
|--------|----|-----------|
| `Stay` | D=0 | Même T, **Confirmation TERMINALE** : la branche **sort du doute** (non itérable). Critère : la sortie est **invariante** sous perturbation des deux axes (contexte enrichi ET intention raffinée) ; alors elle est évidente, convergée. |
| `Digg` | D<0 | T baisse, **Rigueur** : creuser, réduire l'incertitude |
| `Fly`  | D>0 | T monte, **Alternative** : explorer, générer du nouveau |

**INVARIANT ABSOLU :** axe y = Intention **INCHANGÉ** dans les trois cas. Seul l'axe x = ΔT est modulé. Axe z = Contexte : optionnel via `C(ctx)`.

**Table par branche.** Le bloc `[Doubt]` est une **table par branche** : `B(k) : bornes >> Digg | Fly`. **Ciblage POSITIONNEL** par `B(k)` (l'indice de branche dans le Fork), jamais par nom de Worker (source d'ambiguïté). **Unicité :** au plus **une** entrée par branche par section `[Doubt]`. **Invariant `Digg ET Fly = 0`** porté au niveau **nominal** (parité avec le masque §10bis.8) : une branche ne peut être à la fois `Digg` et `Fly`, violation = **erreur de compilation**.

**Moteur de doute (générateur).** Le générateur du doute est la **sortie hors Range** : une branche dont la sortie tombe **hors** du Range déclaré fait un **constat**, construit côté Dehors, qui déclenche le doute ; une branche **sans sortie** est **non tenue** (LISTE R3) ; **dans** le Range = **Stay**. Même moteur à verdict pour `{Doubt}` et pour `{Guess}` (§10bis.10) ; `{Within}` teste de la même façon dedans, dehors ou à la frontière (§10bis.15).

**Contrainte de conception, modulation séquentielle :** les branches doubtes sont traitées séquentiellement, dans l'ordre de déclaration. *Justification formelle :* en modulation parallèle, `Divg(Wi, Sigma[-])` dépend du consensus qui dépend de toutes les branches, dépendance circulaire qui invalide la terminaison indépendante par branche (Théorème D1). *Justification cognitive :* cohérent avec la limite Miller 1956 (7±2).

### 10bis.4 Théorème D1 : Terminaison par construction

**Énoncé :** pour tout fork Wi soumis à `{Doubt}`, la séquence de Shump- se termine en un nombre fini d'itérations.

**Preuve (borne thermique, spectre discret) :**

```
Le spectre thermique est DISCRET : 7 niveaux {0.05,0.20,0.35,0.50,0.65,0.80,0.95},
de quantum δT = 0.15 = pas MINIMUM (aucun pas plus fin). Zénon impossible.
Chaque Digg/Fly consomme au moins δT_min = 0.15 d'un budget thermique FINI.
N_Digg ≤ ⌊(T − T_min)/δT⌋ ≤ 6 < ∞   → plancher thermique.
N_Fly  ≤ ⌊(T_max − T)/δT⌋ ≤ 6 < ∞   → plafond thermique.
Stay est TERMINAL : il fait sortir la branche du doute (non itérable), il termine la branche.
À la borne, D<0 (resp. D>0) ne peut plus être satisfait → arrêt. D1 immédiat (au plus 7 niveaux). □
```

**Lien P4 :** D1 est la preuve formelle de « tout processus divergent dispose d'un mécanisme intrinsèque de correction », via la géométrie du spectre thermique discret et fini.

### 10bis.5 Conjecture C1 : Contractance et attracteur ! (Banach)

**Énoncé (conjecture, non démontré) :** sous conditions Digg-dominantes (majorité D<0, Divg décroissant vers 0), `{Doubt}` est un opérateur contractant de constante k < 1 dans [0,1]² = Divg × T, convergeant vers l'attracteur `!` comme unique point fixe (Banach).

**Statut :** k < 1 n'est pas établi pour le cas général (Fly peut être expansif). C1 n'est pas requise pour D1. Axe de recherche.

### 10bis.6 Fractalité de `{Doubt}`

Un `{Doubt}` peut contenir des `{Doubt}` → P3 (Fractalité) appliqué aux Constructs. Chaque niveau borné par D1 → récursion finie. Le renvoi d'une entrée `[Doubt]` à un Manifeste externe n'a pas de forme en v1.0.2 : il est reporté à la v1.0.3.

### 10bis.7 Exemple canonique complet

```lia
Code(Analyse_Strategique) {
    version:   "1.0.0",
    lia:       "1.0.2",
    intention:  Technique,
    contextes: [Infrastructure, Tresorerie, Gouvernance],
    gravity:    0.7
}

[Constraints]
    eps  : Seuil de divergence            : float : range[0,1] = 0.2
    tau  : Seuil de confiance minimum     : float : range[0,1] = 0.7
[Globales]
    Divg : Distance fork / consensus Sync : float : range[0,1]
    Conf : Score de confiance du fork     : float : range[0,1]
[Doubt]
## Table par branche POSITIONNELLE, modulation séquentielle (§10bis.3)
## Fork |{ W2 : W3 : W4 } → B(1)=W2, B(2)=W3, B(3)=W4
## B(1) : consensus manqué → rigueur
    B(1) : Divg(B(1), Sigma[-]) > $eps  >> Digg
## B(2) : divergence utile → explorer
    B(2) : Divg(B(2), Sigma[-]) > $eps  >> Fly
## B(3) : confiance faible → confirmer
    B(3) : Conf(B(3)) < $tau        >> Stay

[Workers]
    W0 : Routeur
    W1 : Reframeur @3
    W2 : Reducteur @!2
    W3 : Challengeur << D<0
    W4 : Explorateur @I
    A : Attention

[Pipeline]
    W0 >> W1 >> {Doubt}|{ W2 : W3 : W4 } - >> A
```

> **§10bis.2 et §10bis.7.** Les commentaires de fin d'entrée `B(k)` sont placés sur une ligne isolée ; les identifiants `Réducteur`, `ε`, `τ` sont remplacés par `Reducteur`, `eps`, `tau` ; `lia:` est déclaré ; les seuils s'écrivent `$eps`, `$tau` (§4.5). La forme corrigée est dérivable en v1.0.2 ; les Workers à modificateur s'écrivent en ligne sous `[Workers]` (`W1 : Reframeur @3`).

**Ancrage du doute.** Le doute paramétrique se lie à un Fork **OUVERT** : `{Doubt}` module les branches *avant* la fermeture, jamais après. La forme `} op >> {Doubt}` (doute après la Sync) est **interdite** : après fermeture il ne reste plus de branches à douter.

**Ordre normatif :** douter **par branche** PUIS agréger (Sync `op`). **Boucle (MODÈLE A, itératif, point fixe) :** Sync provisoire, doute par branche, `Digg`/`Fly`, re-Sync, borné par le budget thermique D1 (§10bis.4) ; à la **stabilité**, l'agrégat final avance (`Flow`).

Un « non établi » (00) remonté d'une branche sort de la boucle A et va au cadre appelant : on ne doute pas de ce qui n'est pas établi.

### 10bis.8 Masque thermique `{Doubt}(0b…)`, Construct

**Notation.** Forme **compacte** de `[Doubt]` pour un Fork de N branches (N ≤ 8) :

```
{Doubt}(0b<actif>) : [ Digg:0b<m_d>, Fly:0b<m_f> ]
```

Un **bit par branche**, poids `2^(k−1)` pour la branche `B(k)`, k de 1 à N (lecture **de droite à gauche** ; bit de poids faible = `B(1)`). `actif` désigne les branches doutées ; `Digg`/`Fly` portent l'action sur ces branches. **`Stay` est implicite** : il porte les branches doutées qui ne sont ni dans `Digg` ni dans `Fly`.

**Invariant BLOQUANT.** Aucun rang n'a son bit à 1 à la fois dans `Digg` et dans `Fly` : une branche ne peut être simultanément refroidie (`Digg`) et réchauffée (`Fly`), contradiction insoluble. Violation → **erreur de compilation**.

**Filtre NON bloquant.** Un bit positionné **hors de `actif`** mais désignant une **branche existante** (dans les bornes) est annulé (`Digg` et `Fly` ne gardent que les bits de `actif`) : coquille **signalée (WARNING)**, non bloquante, cohérent avec P0 (le langage magnifie, le réel tranche).

**Bornes du masque.** (i) Un bit d'index **≥ N** (branche **inexistante**) est une **erreur de compilation** (et non un WARNING). (ii) *Sans objet* : un Fork compte au plus 8 branches (§4.7). La v1.0.0 prévoyait ici l'erreur de compilation d'un masque compact sur un Fork N > 8 et le renvoi au `[Doubt]` nominal. (iii) La **plage compacte effective** est donc `[2, 8]` (borne basse : `n ≥ 2`, §4.2 ; borne haute : `N ≤ 8`).

**Preuve P1, Linéaire totale vers `[Doubt]` nominal (§10bis.3).** Pour chaque branche k de 1 à N, bit k−1 (bit de poids faible = B(1)) (la v1.0.0 numérotait ici les branches de 0 à N−1, et de `B(1)` à `B(n)` dans la table `[Doubt]`) :

```
actif[k−1]=0                              →  B(k) inchangé              (fork non cité)
actif[k−1]=1 et Digg[k−1]=1               →  B(k) << [cond_k && D<0]    (Digg)
actif[k−1]=1 et Fly[k−1]=1                →  B(k) << [cond_k && D>0]    (Fly)
actif[k−1]=1 et Digg[k−1]=0 et Fly[k−1]=0 →  B(k) << [cond_k && D=0]    (Stay implicite)
```

Une seule numérotation est visible du rédacteur, `B(1)` à `B(n)` ; le masque reste un codage.
Chaque bit à 1 produit **exactement** une entrée `[Doubt]` nominale ; l'invariant (aucun bit commun à `Digg` et `Fly`) exclut tout cinquième cas. La Linéaire est donc **totale** : le masque est un **Construct admissible, zéro nouveau primitif**, pur sucre syntaxique sur `{Doubt}` (§10bis.0).

**Exemple.** Fork `|{ W0 : W1 : W2 : W3 }`, douter W0/W1/W3, creuser W0 et W3, explorer W1 :

```
{Doubt}(0b1011) : [ Digg:0b1001, Fly:0b0010 ]
```

a pour Linéaire `B(1)=W0 ← Digg`, `B(2)=W1 ← Fly`, `B(4)=W3 ← Digg`, `B(3)=W2` intact (bit 2 de `actif` à 0 ; numérotation `B(1)` à `B(n)`). Ici `Stay = 0b0000` (aucune confirmation) ; aucun bit n'est commun à `Digg` et à `Fly` (invariant respecté).

### 10bis.9 `{Doubt}` relationnel, Linéaire

**Écriture.** Le `{Doubt}` relationnel s'écrit avec l'opérateur de relation, sans crochets, suivi de l'axe, puis du Fork : `~ C |{ … }` ou `^ C |{ … }` pour douter du **Contexte**, `~ I |{ … }` ou `^ I |{ … }` pour douter de l'**Intention**, `~ R |{ … }` ou `^ R |{ … }` pour douter du **Rôle**.

Le Rôle comme l'identité de l'Agent sont contenus dans son **Admonestation** : douter du Rôle, c'est remettre en cause l'Admonestation. Au re-spawn, **l'identité reste la même : le Rôle et le périmètre sont ceux de la nouvelle Admonestation**. Les axes se combinent : `~ ICR |{ … }` doute de l'Intention, puis du Contexte, puis du Rôle, par paliers ; chaque lettre figure une fois au plus, dans l'ordre que l'on veut : les paliers suivent toujours l'escalade frugale (§7.9.4).

Une telle ligne de pipeline n'est pas un en-tête de section. Quand la question n'est pas résolue, on ne remet pas en cause le résultat, ce qui sort du Fork : on remet en cause le Contexte, l'Intention ou le Rôle.

Le **régime relationnel** de `{Doubt}` (doctrine §7.7) localise *où* douter sur la grille Contexte / Intention / Rôle, **puis applique**. Linéaire P1 **totale** pour les axes C et I, mobilisant uniquement des primitifs existants, hors la relance `⟨re-spawn⟩` commune aux trois axes ; pour l'axe R, la relocalisation est le **re-spawn sous l'Admonestation** trouvée, une **opération du compilateur**, hors des 25 primitifs, qui n'a pas de Linéaire en LIA-Code : c'est la machinerie sous le langage, que la spec ne décrit pas :

```
{Doubt} C  ≡  ^ C |{ contextes }   >> C(_)  >> ⟨re-spawn⟩     (Préciser / Généraliser)
{Doubt} I  ≡  ^ I |{ intentions }  >> @!_   >> ⟨re-spawn⟩     (réattribuer l'Intention)
{Doubt} R  ≡  ^ R |{ rôles }       >> ⟨re-spawn sous l'Admonestation _⟩  (réattribuer le Rôle)
```

**Doute combiné, par paliers.** Un doute combiné ne pose pas tous ses axes d'un coup : il monte par paliers (P1, §7.9.4), le moins cher d'abord, l'Intention, puis le Contexte, puis le Rôle, quel que soit l'ordre d'écriture des lettres (`ICR` ou `CRI`). La mesure est faite une fois : `^`/`~` localisent la coordonnée `_` sur tous les axes cités, et chaque palier en lit sa part. Chaque palier relocalise un axe, puis relance. Si la question est alors résolue (sortie dans le Range : Stay, terminal, §10bis.3 et §10bis.4), le doute s'arrête à ce palier ; le palier suivant n'est joué que si le doute demeure. Un axe posé le reste quand on monte ; au dernier palier, tous les axes cités sont posés. Le coût d'un axe est son rang dans l'escalade, pas un compte d'instructions.

```
{Doubt} ICR  ≡  ^ ICR |{ … }  >> @!_   >> ⟨re-spawn⟩                   (palier 1 : l'Intention)
                              >> C(_)  >> ⟨re-spawn⟩                   (palier 2 : le Contexte, si le doute demeure)
                              >> ⟨re-spawn sous l'Admonestation _⟩     (palier 3 : le Rôle, si le doute demeure encore)
```

Un doute à deux axes ne garde que ses paliers : `~ IC` s'arrête au Contexte, `~ CR` commence au Contexte.
- **Mesure :** `^`/`~` (primitifs §3.3bis) localisent la coordonnée de E (argmin/argmax du champ de divergence).
- **Relocalisation :** un **switch de contexte** `C(_)` (axe C), un **Intent-Force** `@!_` (axe I) ou le re-spawn sous l'Admonestation trouvée (axe R) porte le cadre **à** la coordonnée `_` calculée en amont par `^`/`~`. On **relocalise** (poser la valeur de l'axe), on **ne re-balaie pas** les branches du Fork : **pas de pléonasme** (§7.6). C'est ce qui motive « pourquoi pas juste `C(ctx)` » : c'est `C`, mais à une coordonnée *calculée* par le doute.
- **Typage (Axiome O).** La coordonnée de E (contexte, intention ou rôle) **est** l'argument attendu par `C(_)`, `@!_` ou le re-spawn ; l'Axiome O fait de `^ >> C(_)` la **seule voie légale** vers cette coordonnée. Forme bien typée.
- **Frontière.** Le Construct **mobilise** `^`/`~` (et le switch `C` / l'Intent-Force) ; il ne les **contient** pas (définition en §3.3bis / §3.1). Zéro nouveau primitif : le re-spawn de l'axe R est une opération du compilateur, pas un primitif.

### 10bis.10 `{Guess}`, Construct

**Rôle.** Le **frère** de `{Doubt}` : `{Guess}` **parie AVANT** (avec un critère), là où `{Doubt}` **interroge APRÈS**.

**Forme.** `{Nom}( "pari" : … )`, ou `{Nom}( "pari", critère d'acceptation, critère opposable : … )`, est un **Call** (§10bis.0) : son énoncé est le pari, reçu dans `$Pari`, locale réservée de l'instance. Un `{Guess}` est un **Fork de deux Checks**. L'instance se déclare sous `[Constructs]` par `[Guess.Nom]`. Ses paragraphes s'écrivent `[Nom.Sous]` :
- `[Nom.Operation]` porte l'**opération résolvante** : le pari reste à gauche de l'opération ;
- `[Nom.CriteresAcceptation]` porte les critères d'acceptation du pari ; `[Nom.CriteresAcceptation_Dehors]`, écrit par le Rédacteur du Manifeste, porte le critère opposable, celui de la réfutation ; ces deux paragraphes ne s'écrivent pas quand les critères sont passés à l'appel (§10bis.0) ;
- les issues `[Nom.PariTenu]` (10), `[Nom.PariRefute]` (01) et le repli `[Nom.PariNonEtabli]` (00).

Une opération de `{Guess}` écrite hors de `[Nom.Operation]` est une erreur de compilation ; une instance `[Guess.Nom]` sans paragraphe `[Nom.Operation]` aussi. Une étape écrite après l'appel `{Nom}( … )` dans le pipeline appelant n'est pas le repli : c'est la **suite de l'appelant**, atteinte après les issues sans place (Fallback).

**Prouver ou réfuter.** `{Guess}` est un aiguillage à deux voies avec un repli pour la troisième ; il ne consomme pas la Surprise (un Construct qui la consomme est un `{Dunn}`). Il pose deux questions à ce qu'on affirme : peut-on le prouver, et peut-on le réfuter ? La preuve interroge `@CriteresAcceptation` et mène à `PariTenu` ; la réfutation, par un contre-exemple construit, interroge `@CriteresAcceptation_Dehors` et mène à `PariRefute`.

Sans preuve ni réfutation, l'exécution prend le repli `PariNonEtabli`, dans l'instance. Si la preuve et la réfutation aboutissent toutes deux, ce sont les critères qu'il faut revoir : c'est une **erreur d'exécution** (RunTime Error), qui arrête le Livre ; aucune issue n'est prise.

**Paragraphe `_Dehors`.** Le critère opposable s'écrit dans un paragraphe `<Critère>_Dehors`, écrit par le rédacteur, sans négation : c'est une réfutation construite, pas le contraire du critère. Il est exigé : un `{Guess}` dont le paragraphe `_Dehors` manque, sans critère opposable passé à l'appel, est une erreur de compilation. Même règle pour `{Within}` (§10bis.15).

**Linéaire (P1, totale).** C'est une affectation, l'opération et un Fork, écrits par le compilateur **dans l'instance** :

```
{Nom}( "P" : … )     avec   [Nom.Operation]
   a pour Linéaire, dans l'instance
$Pari = "P" >> @Operation >> |{ Check("$Pari tient @CriteresAcceptation") >> @PariTenu : Check("$Pari tient @CriteresAcceptation_Dehors") >> @PariRefute } >> @PariNonEtabli
```

L'affectation pose `$Pari`, locale de l'instance, avec l'énoncé reçu de l'appel (§5.11). `@Operation` vise le paragraphe `[Nom.Operation]` de l'instance (écrit nu, `Operation` serait un Worker) ; l'opération s'exécute ; le Fork de deux Checks rend le verdict. `$Pari` est un texte : les deux Checks sont **sémantiques** (§3.2) ; chacun est une assertion : tenu, il suit vers le saut de sa branche ; non tenu, il arrête la branche.

Ce Fork est **sans Sync** : chaque branche est un saut, et ces sauts sont des **Jumps dans l'instance**. Les deux Checks sont évalués avant qu'un saut parte : c'est la **barrière d'évaluation** ; la règle générale du Fork sans Sync n'est pas changée.

Au plus un saut part. La suite du Fork, le repli `@PariNonEtabli`, n'est atteinte que si aucun saut n'est parti, sans preuve ni réfutation (cas 00). Preuve et réfutation à la fois (cas 11) : erreur d'exécution. L'issue choisie s'exécute dans l'instance ; un Worker y est un Call qui revient ; la fin de l'instance est le **Return implicite**, et l'exécution reprend à l'étape écrite après l'appel, sauf si la place de l'issue porte un label (Goto, §10bis.0).

La Linéaire ne mobilise qu'une affectation, le Fork, deux Checks (#13) et des labels : aucune primitive nouvelle ; le compte reste 25.

Codes, en binaire réfléchi : repli `PariNonEtabli` 00, `PariRefute` 01, `PariTenu` 10 ; 11 (preuve et réfutation à la fois) : erreur d'exécution. **Ordre des bits.** Dans les trois Constructs à masque de 2 bits (`{Guess}`, `{Within}`, `{Dunn}`), le **bit de gauche** est le côté Tenu : la preuve (`{Guess}`), Dedans (`{Within}`) ou le Pour (`{Dunn}`) ; le **bit de droite** est l'**Opposable** : la réfutation, Dehors ou le Contre ; la Linéaire écrit toujours le côté Tenu dans la branche de gauche, et un Check tenu pose le bit de sa position.

Le cas 11 d'un `{Guess}` signale que l'énoncé de la preuve, celui de la réfutation, ou les deux, sont **mal formulés** : c'est une erreur d'exécution. Elle arrête le Livre et se consigne dans la trace ; elle n'est captée par aucun Construct englobant (§5.6).

**Repli.** Le repli `[Nom.PariNonEtabli]` s'écrit toujours, vide au besoin ; son absence est une erreur de compilation. `{Guess}` n'a pas de défaut S3 : `Detail` et `Portee` ne servent qu'au 11 de `{Within}` (§10bis.15).

**Aiguillage chez l'appelant.** L'appelant aiguille sur l'issue par les places de l'appel (§10bis.0, §5.5) : `{Nom}( "P" : "PariRefute" >> @Revoir )`. Une issue nommée seule est permise ; une issue non citée continue.

**Fork de deux Checks.** Un aiguillage à quatre voies est un Fork de deux Checks, l'un Établi, l'autre Réfuté, chacun avec sa voie de sortie : c'est l'écriture d'origine de `{Dunn}`. En v1.0.1, il se lisait comme un Fork de deux `{Guess}` ; en v1.0.2, un `{Guess}` est lui-même un Fork de deux Checks, et cette lecture ne vaut plus.

Au niveau de ce Fork, et là seulement, l'état 11 existe : établi et réfuté en même temps, c'est la Surprise ; 00, ni l'un ni l'autre, est la Frustration. C'est le Fork de deux Checks du §5.5, dont `{Within}` et `{Dunn}` ont la Linéaire.

**Verdict.** La Linéaire de `{Guess}` est unique ; seul le type du verdict est **hérité de l'opération** : opération à verdict discret → `Check` ; valeur → `Divg` (écart au pari) ; coordonnée → pari sur une branche (R4).

**INVARIANT BLOQUANT, non-flottement.** `{Guess}` est **bien formé ssi** son instance porte une **opération résolvante** (`[Nom.Operation]`), ses deux critères et ses issues : une **continuation** pour **TENU** (`PariTenu`), un **consommateur** pour **RÉFUTÉ** (`PariRefute`) et un **repli** pour **non établi** (`PariNonEtabli`, toujours écrit).

Un **verdict pendant** = **erreur de compilation**. Sans opération, aucun verdict ne peut se produire : un *pari flottant* est une abstraction, pas un pari, contre-exemples rejetés « je parie que Dieu existe », « … quand l'Humanité rencontrera d'autres espèces ».

L'**antériorité** du pari est **structurelle**, sa position à gauche de l'opération (non commutatif), **non** un ordre temporel-Phoenix.

**Critères.** Les critères de `{Guess}` ne lisent jamais une Variable : un critère est une **Constante**, figée avant le jugement, ou un **texte explicite** passé à l'appel (GF5, §10bis.0). Le critère porte un **énoncé mesurable**, distinct de l'énoncé qu'il juge ; un critère discret s'écrit en contrainte (§3.2) : c'est une **règle d'écriture** en v1.0.2 ; son contrôle statique viendra en v1.0.3.

**Couplage avec `{Doubt}`.** Un `{Guess}` peut porter un `{Doubt}` dans son opération, ou en écrire un dans son issue `PariRefute` (la réfutation est un point d'entrée naturel du doute) ; ce couplage n'est jamais exigé.

**Statut.** Zéro primitif. **Construct pur** (mobilise une affectation, un Fork de deux `Check` (#13) et, le cas échéant, `Divg`, tous existants).

Un `{Guess}` falsifiable suit `@I` (contrôle §4.7) : la question de la réfutation le rend falsifiable.

Exemple : §10bis.12.

### 10bis.11 Catalogue des Constructs

**La paire de la rigueur.** `{Guess}` **engage avant**, `{Doubt}` **éprouve après** : les deux bornes temporelles de la rigueur, toutes deux portées par le `>>`.

| Construct | Régime / forme | Linéaire | Invariant bloquant |
|---|---|---|---|
| `{Doubt}` thermique | `{Doubt}(0b…):[Digg/Fly]` (masque) | bitmask → `[Doubt]` nominal (§10bis.8) | aucune branche à la fois dans `Digg` et `Fly` ; débordement filtré (WARNING) |
| `{Doubt}` relationnel | `~`/`^` préfixe + axe déclaré (`C`, `I`, `R`, combinables) | `^ axe |{…} >> C(_) / @!_ / re-spawn sous l'Admonestation` (§10bis.9) ; combiné : par paliers, une relance après chaque palier | bien typé Axiome O ; relocalise sans re-fork ; axe R : exception écrite à la règle d'or, le re-spawn est une opération du compilateur (§10bis.0) |
| `{Guess}` | appel `{Nom}( "pari" : … )` ; instance `[Guess.Nom]`, `[Nom.Operation]`, `[Nom.CriteresAcceptation]`, `[Nom.CriteresAcceptation_Dehors]`, issues `PariTenu`, `PariRefute`, repli `PariNonEtabli` | dans l'instance : `$Pari = "pari" >> @Operation >> \|{ Check("$Pari tient @CriteresAcceptation") >> @PariTenu : Check("$Pari tient @CriteresAcceptation_Dehors") >> @PariRefute } >> @PariNonEtabli` : prouver ou réfuter (§10bis.10) | non-flottement (opération résolvante dans l'instance ; deux issues et un repli) ; paragraphe `_Dehors` exigé ; 11 d'un `{Guess}` : erreur d'exécution ; Call, Return implicite ; instance nommée |
| `{Dunn}` | appel `{Nom}( pour, contre : … )` ; instance `[Dunn.Nom]`, issues `NonEtabli`, `Refute`, `Incertain`, `Tenu` | Fork de deux Checks, dans l'instance ; contextuelle : `\|{ C(Pour) >> Check("$Pour") : C(Contre) >> Check("$Contre") } +` ; texte : `\|{ Check("$Pour") : Check("$Contre") } +` dans le Contexte courant (§10bis.13) | quatre issues, dans l'ordre du binaire réfléchi : 00 NonEtabli, Frustration : relance (Fork Creuser \| Élargir, Sync `+`, masques joints par l'Union bit à bit, ré-aiguillage), puis acquisition (Phoenix ; voie rapide ou lente via LIA ; banc de Validation Interne = `{Dunn}` ; confirmation humaine, gravure ; 8 itérations et budget) ; 01 Refute ; 11 Incertain, Surprise : même relance, puis issue Incertain (P0) ; 10 Tenu ; Call, Return implicite ; instance nommée |
| `{Within}` | appel `{Nom}( énoncé : … )` ; instance `[Within.Nom]`, `[Nom.Critere]`, `[Nom.Critere_Dehors]`, issues `Dehors`, `Incertain`, `Dedans` | dans l'instance : `$Enonce = … >> \|{ Check("$Enonce tient @Critere") : Check("$Enonce tient @Critere_Dehors") } + >> \|{ @Dehors : @Incertain : @Dedans }` (§10bis.15) | trois issues (01 Dehors, 11 Incertain, 10 Dedans ; défaut S3 du 11) ; paragraphe `_Dehors` exigé ; 00 : le compilateur ne le signale pas ; au Run, erreur d'exécution si le critère est marqué `Decidable`, sinon Return implicite « non établi », sans issue ; Call ; instance nommée |
| Constructs Digg/Fly | séquentiels `X << D<0 >> X << D>0`, `X << D>0 >> X << D<0` ; parallèle `\|{ X << D<0 : X << D>0 } +` ; identité Creuser/Élever `\|{ … : … } op` | écrits en primitifs (reprise `<<`, flux `>>`, Fork, Sync) (§10bis.14) | séquentiel non commutatif ; branche de Fork = séquence entière jusqu'au `:`, sans groupement |

> **Règle d'or (§10bis.0) appliquée :** chaque ligne affiche sa **Linéaire** totale vers des primitifs ; ces Linéaires sont écrites en entier dans leur paragraphe (§10bis.10, §10bis.13, §10bis.15). Un même Construct peut figurer plusieurs fois dans un Livre (§10bis.0).
>
> **Ne figurent PAS au catalogue :** `~`/`^` (primitifs §3.3bis, *mobilisés* par les Constructs) ni `!` (primitif §3.1), un Construct sans Linéaire totale serait un primitif déguisé, à renvoyer au débat P1. Seule exception, écrite : le re-spawn de l'axe R du `{Doubt}` relationnel (§10bis.0, §10bis.9).

### 10bis.12 `@I{C1 : … : Cn}`, Construct

**Statut.** `@I{C1 : … : Cn}` est un Construct seulement quand il est réductible : tous les Contextes cibles sont prévus (§5.10) et la Linéaire est affichée. Sinon ce n'est pas un Construct : c'est le primitif `@I`, qui ouvre le non prévu. La forme `@I{D1::C1 : … : Dn::Cn}` réalise un changement de Domaine, donc de Livre (§5.9).

**Linéaire.** La forme réductible a pour Linéaire un Fork des Contextes cités, puis en un verdict sur le commun et le distant des branches. Écriture de la Linéaire, où `W` est le Worker qui portait le `@I` : chaque branche bascule dans son Contexte par `C(Ci)`, puis `W` raisonne (`^` : coordonnée de convergence, dans E ; `-` : intersection des résultats, dans S). Aucune primitive nouvelle :

```
W @I{ C1 : … : Cn }   a pour Linéaire   ^ C |{ C(C1) >> W : … : C(Cn) >> W } -
```

Les branches suivent l'ordre d'écriture des Ci.

**Commun et distant.** Après la Sync, le **commun** des branches est rendu par l'Intersection `-`, le **distant** par la Différence `/` ; les deux sont rendus. Le verdict revient ensuite à l'étape suivante du cadre appelant ; un changement de Chapitre s'écrit par un Long Jump, rien n'est implicite.

**Un Agent par Livre.** Quand `@I{…}` ouvre plusieurs Livres (cibles qualifiées `D::C`), chaque Livre ouvert est porté par son propre Agent : chaque branche est une instance propre (ré-entrance stricte, §5.11), nommée par son Contexte, qui vit jusqu'à la Sync et rend le résultat de son `Go`.

**Une seule cible, primitif.** `@I{C}` à une seule cible est un saut simple : il n'y a rien à agréger, et un réducteur écrit après lui est une erreur de compilation. Le réducteur n'existe que sur la forme réductible : écrit après un `@I` **primitif** (cibles non prévues), c'est une erreur de compilation. Un Contexte non qualifié est pris dans le Domaine appelant. Les autres garde-fous de `@I` sont ceux du §4.7 : 1 à 8 cibles, `@I` jamais en dernière étape, toute cible déclarée dans `contextes`.

Exemple (forme réductible : les trois Contextes sont déclarés, et nommés hors cible de `@I` par un Turn, donc prévus ; `{Guess}` suit `@I` ; son instance est `[Guess.Lien]`, son opération `[Lien.Operation]`) :

```lia
Code(Ex_I_Reductible) {
    version: "0.2.0",
    lia: "1.0.2",
    intention: Technique,
    domain: "Medecine",
    domaines: [Medecine],
    contextes: [BioMecanique, OxygenationSang, TroublesCoronariens]
}

[Workers]
    W0 : Routeur
    W1 : Analyste
    W2 : Analyste
    A : Attention

[Constructs]
[Guess.Lien]
[Lien.Operation]
    W2
[Lien.CriteresAcceptation]
    W2
[Lien.CriteresAcceptation_Dehors]
    W2
[Lien.PariRefute]
    A
[Lien.PariTenu]
    A
[Lien.PariNonEtabli]
    A

[Pipeline]
    W0 >> W1 @C(BioMecanique : OxygenationSang : TroublesCoronariens) >> W1 @I{ BioMecanique : OxygenationSang : TroublesCoronariens } >> {Lien}( "lien plausible" )
```

Linéaire de la forme ciblée de l'exemple :

```
W1 @I{ BioMecanique : OxygenationSang : TroublesCoronariens }
   a pour Linéaire
^ C |{ C(BioMecanique) >> W1 : C(OxygenationSang) >> W1 : C(TroublesCoronariens) >> W1 } -
```

Livre en Linéaire : identique au Livre de l'exemple, sauf que `W1 @I{ BioMecanique : OxygenationSang : TroublesCoronariens }` y est remplacé par sa forme Linéaire (le `{Guess}` reste replié ; sa Linéaire : §10bis.10) :

```lia
Code(Ex_I_Reductible) {
    version: "0.2.0",
    lia: "1.0.2",
    intention: Technique,
    domain: "Medecine",
    domaines: [Medecine],
    contextes: [BioMecanique, OxygenationSang, TroublesCoronariens]
}

[Workers]
    W0 : Routeur
    W1 : Analyste
    W2 : Analyste
    A : Attention

[Constructs]
[Guess.Lien]
[Lien.Operation]
    W2
[Lien.CriteresAcceptation]
    W2
[Lien.CriteresAcceptation_Dehors]
    W2
[Lien.PariRefute]
    A
[Lien.PariTenu]
    A
[Lien.PariNonEtabli]
    A

[Pipeline]
    W0 >> W1 @C(BioMecanique : OxygenationSang : TroublesCoronariens) >> ^ C |{ C(BioMecanique) >> W1 : C(OxygenationSang) >> W1 : C(TroublesCoronariens) >> W1 } - >> {Lien}( "lien plausible" )
```

Exemple (`Buccal` est déclaré mais non prévu, `Agriculture::Sols` qualifié : la forme n'est pas réductible, c'est ici le primitif `@I`, sans réducteur ; `{Guess}` suit `@I`) :

```lia
Code(Ex_I_Cibles) {
    version: "0.2.0",
    lia: "1.0.2",
    intention: Technique,
    domain: "Medecine",
    domaines: [Medecine, Agriculture],
    contextes: [Cardio, Buccal, Agriculture::Sols]
}

[Workers]
    W0 : Routeur
    W1 : Analyste
    W2 : Analyste
    A : Attention

[Constructs]
[Guess.Lien]
[Lien.Operation]
    W2
[Lien.CriteresAcceptation]
    W2
[Lien.CriteresAcceptation_Dehors]
    W2
[Lien.PariRefute]
    A
[Lien.PariTenu]
    A
[Lien.PariNonEtabli]
    A

[Pipeline]
    W0 >> C(Cardio) >> W1 @I{Buccal : Agriculture::Sols} >> {Lien}( "lien plausible" )
```

### 10bis.13 `{Dunn}`, Construct

**Statut.** `{Dunn}` est un Construct, pas une primitive ; le compte reste 25 (§3.7). Grammaire : `construct_appel` (§4.2). C'est le troisième Construct nommé du raisonnement, après `{Doubt}` et `{Guess}` : `{Doubt}` module, `{Guess}` ose, `{Dunn}` instruit à charge et à décharge.

**Fork de deux Checks.** Un `{Dunn}` est un Fork de deux Checks, le Pour et le Contre (§5.5). Chaque branche se lit tenu ou non tenu ; en langage intuitionniste, pas de Not : « non tenu », « non établi », jamais « faux ». Les deux bits forment le masque, lu en binaire réfléchi (00, 01, 11, 10), et donnent les quatre sorties : les voies multiples viennent du Fork de deux Checks, jamais d'un Check seul.

**Énoncés à l'appel.** Comme `{Guess}` et `{Within}`, `{Dunn}` s'appelle par le nom court de son instance (§10bis.0) ; ses deux énoncés s'écrivent à l'appel, le Pour puis le Contre : `{Nom}( "c établi", "c infirmé" )`. Ils se lient à `$Pour` et `$Contre`, locales réservées de l'instance. **Écriture contextuelle** : quand le Livre déclare les Contextes `Pour` et `Contre` (`contextes: [Pour, Contre]`), chaque Check s'exécute dans son Contexte. Linéaire affichée :

```
{Nom}( "c établi", "c infirmé" )
   a pour Linéaire, dans l'instance
$Pour = "c établi" >> $Contre = "c infirmé" >> |{ C(Pour) >> Check("$Pour") : C(Contre) >> Check("$Contre") } +
```

**Écriture texte.** Sans ces Contextes, la Linéaire est `|{ Check("$Pour") : Check("$Contre") } +`, dans le Contexte courant. L'appel à arguments de la v1.0.1, `{Dunn.Nom}( … : … )`, est une écriture retirée en v1.0.2 : erreur de compilation (§1bis).

**Masque.** Le Fork de `{Dunn}` est parallèle ; sa fermeture rend un masque de 2 bits. Le masque a son codage propre : bit de gauche = Pour, bit de droite = Contre ; le Pour s'écrit toujours dans la branche de gauche. Il n'entre pas dans la numérotation `B(1)`…`B(n)` des branches de Fork, qui sert au `{Doubt}`. Les quatre états se lisent en binaire réfléchi, dans l'ordre 00, 01, 11, 10.

| Masque (Pour, Contre) | Verdict | État | Issue |
|---|---|---|---|
| 00 | NonEtabli | **Frustration** : rien ne tient | relance (Creuser et Élargir en Fork, fournie par le compilateur), puis acquisition si le Rédacteur l'écrit |
| 01 | Refute | Contre seul : réfutation construite | sortie Refute |
| 11 | Incertain | **Surprise** : les deux dossiers tiennent, le raisonnement n'est pas allé au bout | relance (Creuser et Élargir en Fork, fournie par le compilateur), puis, si le verdict ne change pas, sortie Incertain (remontée à P0) |
| 10 | Tenu | Pour seul : établi | sortie Tenu |

Un seul dossier tenu (01 ou 10) tranche : c'est la décision. La Surprise (11) et la Frustration (00) ne sont pas des erreurs : ce sont deux états du raisonnement, et chacun a sa relance. Le raisonnement reste dans le langage intuitionniste : un dossier non tenu n'est pas un dossier faux.

**Verdicts et sorties.** Les quatre verdicts portent les noms `NonEtabli` (00), `Refute` (01), `Incertain` (11), `Tenu` (10), sans accent. « Non tenu » reste la lecture de la sortie non tenue d'un Check (§3.2) ; le 01, Contre seul, est une réfutation construite, comme `@PariRefute` de `{Guess}` et `@Dehors` de `{Within}`.

« Non établi » vaut 00 dans tous les Constructs. Les Auteurs du langage nomment librement les paragraphes de sortie : ce sont ces quatre noms, que le Rédacteur du Manifeste reçoit imposés. Les quatre issues sont toutes écrites ; un autre sous-paragraphe de l'instance porte la Linéaire et n'est atteint que par un Jump interne ; un paragraphe jamais consommé reste une erreur (§4.7).

**Paragraphes de l'instance.** L'instance se déclare sous `[Constructs]` par `[Dunn.<Nom>]` ; ses issues s'écrivent `[<Nom>.NonEtabli]`, `[<Nom>.Refute]`, `[<Nom>.Incertain]`, `[<Nom>.Tenu]`, et ses paragraphes internes `[<Nom>.Interne_…]` (profondeur au plus 8, §4.1).

**Relance et acquisition.** La relance est fournie par le compilateur : c'est toujours le Fork Creuser | Élargir. L'acquisition (Phoenix, recherche, banc, question à l'humain) n'existe que si le Rédacteur du Manifeste l'écrit en paragraphes internes `Interne_…`, avec l'assistance du Composer.

Sans paragraphes d'acquisition, après la relance, un 00 qui demeure sort par `NonEtabli` et un 11 par `Incertain` ; la question à l'humain fait partie de l'acquisition : le Rédacteur l'écrit ; un `{Dunn}` appelé comme banc n'a de banc que si on le lui écrit.

Dans l'instance, ils se visent par leur nom court, `@Tenu` (Jump). Les variables de l'instance sont des locales de l'instance (§5.11).

**Quatre issues.** `{Nom}( … )` est un Call (§10bis.0) ; ses quatre issues sont câblées dans l'instance, dans l'ordre du binaire réfléchi, 00, 01, 11 (après la relance), 10 ; le compilateur les déduit des noms réservés de l'instance ; l'appel a quatre places d'issue, dans le même ordre.

Les quatre noms `NonEtabli`, `Refute`, `Incertain`, `Tenu` sont fournis par les Auteurs du langage : ils sont **imposés**, le rédacteur ne les choisit ni ne les renomme ; ils sont réservés aux issues ; un autre sous-paragraphe de l'instance porte la Linéaire et n'est atteint que par un Jump interne ; un sous-paragraphe au nom libre qu'aucun Jump ne vise serait une issue au nom libre : erreur de compilation. `{Dunn}` est bien formé si et seulement si ses quatre issues sont écrites (non-flottement, comme `{Guess}`) ; une issue qui ne fait que rendre la main s'écrit vide, réduite à son en-tête.

Un saut vers une issue depuis l'extérieur de l'instance est une erreur de compilation ; l'aiguillage nommé écrit après l'appel se lit comme les mêmes issues nommées dans l'appel (§10bis.0).

**Aiguillage sur l'issue.** L'appelant aiguille sur l'issue où l'instance a fini par les places de l'appel, par position ou par nom, sans opérateur de sortie :

```
{Nom}( "c établi", "c infirmé" : , @Revoir, @Escalade, )
{Nom}( "c établi", "c infirmé" : "Refute" >> @Revoir, "Incertain" >> @Escalade )
```

Règles : par position, les places suivent l'ordre 00, 01, 11, 10, et une place vide prend le Fallback ; par nom, une issue seule est permise, l'ordre est libre (le nom porte le sens), le nom d'issue s'écrit en chaîne, sans `@`, et n'est pas un label ; une issue non citée continue à l'étape qui suit l'appel ; pas de Sync. Cette forme vaut pour tout Construct.

**Plusieurs `{Dunn}`.** Un Livre peut porter plusieurs `{Dunn}` (§10bis.0). Chaque instance est nommée, même seule dans le Livre, et porte son propre jeu de sorties et de paragraphes. Tout ce qui se réfère à une instance (paragraphes, labels, variables) passe par son nom.

**La relance (00 et 11).** La Frustration et la Surprise ont la même relance : un **Fork de deux scénarios**, partis du même Contexte à la même température. **Creuser** (Digg, zoom avant) : on resserre le Contexte et on va dans le détail, pour comprendre la preuve.

**Élargir** (Fly, zoom arrière) : on élargit le Contexte et on cherche les synergies entre domaines voisins, pour en voir le Sens. Chacune des deux relances peut établir ou réfuter. Les deux branches se rejoignent par la Sync `+` : les deux masques de 2 bits se joignent **bit à bit par l'Union** (un bit tenu dans Creuser ou dans Élargir est tenu dans le verdict joint), et l'Union porte aussi le **masque d'avant la relance** : un bit tenu avant la relance reste tenu ; une preuve ou une réfutation construite n'est jamais perdue, puis le verdict joint est **ré-aiguillé** par le même aiguillage à quatre voies. « L'évaluation a évolué » se lit sur ce verdict joint : c'est un **changement de verdict**.
- 01 ou 10 (seulement après une Frustration) : la relance a tranché, sortie Refute ou Tenu ;
- 11 : la Surprise demeure ; après une Surprise, le masque gardé fait que le 11 reste 11 : la relance éclaire l'humain, elle ne tranche pas : sortie Incertain, la **remontée à P0** (HumanQuery) : l'humain tranche (« L'IA ne pense pas à la place de l'humain »). P0 n'est atteint qu'en dernier recours ;
- 00 : la Frustration demeure : le manque passe à l'**acquisition**.

**La Frustration (00).** Aucun dossier ne tient. La Frustration fait naître le besoin de contexte : où est l'information qui manque pour comprendre la situation ? On relance d'abord ; si le 00 demeure, on acquiert. Il n'y a pas de Check « définitif » du double non tenu.

Chaque 00 incrémente le **compteur de frustration** et consigne le manque nommé par le dossier (ce qui lui aurait fallu savoir, consulter ou mesurer). Un dossier qui tombe en nommant son manque compte aussi, même quand l'autre dossier tranche : un accord gagné peut porter une frustration. Le compteur est une donnée de trace (P0, rejouabilité), pas une voie.

**Voies d'acquisition de la Frustration.** La Frustration est un manque de connaissance : sa réponse est une **acquisition**. Le but est une **base Agent** qui porte un **savoir incrémentiel** : voie rapide en Mode Apprentissage, voie lente en Mode Run, au travers de LIA.

La chaîne d'acquisition est : **Search, Get, Filter, Crawl, Extract, Validate, HumanQuery, Memorize**. **Get** prend, dans la réponse `$Search`, les éléments à filtrer ; le **Filter** vient donc avant le **Crawl** ; **Memorize** est la gravure. Ces Workers sont locaux : leur réalisation est hors de la spec, qui ne les connaît que comme Workers, lignes de `[Workers]`, de la portée du Manifeste (§5.11).

| Ordre | Voie | Quand | Qui porte | Action |
|---|---|---|---|---|
| 1 | **Phoenix** | toujours, d'abord | l'Agent | chercher dans la Base Phoenix de l'Agent (Note de périmètre, en tête) ; ce qui est trouvé est injecté et ré-instruit |
| 2 | **Voie rapide** | en Mode Apprentissage ; en Mode Run aussi quand l'Agent est LIA elle-même | l'Agent | Search, Get, Filter, Crawl, Extract ; les pistes sont des **candidates** ; toute intégration d'un composant externe passe par l'audit puis la validation humaine (**Surveillance de l'Apprentissage**) |
| 2 | **Voie lente** | en Mode Run, pour un Agent autre que LIA | LIA, sur permission | l'Agent demande la permission à LIA, par un message du style « J'ai besoin d'accéder à Internet pour faire une recherche sur `$ObjetCherche` » ; LIA, qui a toujours accès à Internet en Run, regarde si la recherche n'est pas interdite par la liste `Recherches_Bloquees` ; si elle ne l'est pas, LIA porte Search, Get, Filter, Crawl, Extract, et le Crawl, exporté vers l'Agent, consomme du budget |
| 3 | **Validate** | après chaque voie | banc de Validation Interne | le savoir acquis est jugé par un `{Dunn}` (ci-dessous) |
| 4 | **HumanQuery** | savoir potentiel | l'Agent | l'humain confirme le savoir ; confirmé, il est **gravé** (**Memorize**) : dans **une seule base**, la **Base Phoenix de l'Agent**, la mémoire qui n'oublie jamais, celle que Phoenix First consulte d'abord ; puis ré-instruction |

Règles de la voie :
- une recherche bloquée est **signalée à l'humain**, puis ignorée ;
- une source peu fiable (`$Confiance`) reste ignorée, sans plus : **pas de Crawl** dans cette source ;
- le Crawl d'un résultat de recherche est exporté vers le consommateur et **consomme du budget** ;
- l'information acquise passe au **banc de Validation Interne**, qui confirme sa pertinence et sa valeur ;
- validée par le banc, l'information devient un **savoir potentiel**, non validé par l'humain (NonHumanValidated) ;
- un savoir potentiel mène à la **confirmation humaine**, qui permet la **mémoire** du savoir obtenu : c'est l'acquisition ;
- un savoir acquis n'est **jamais oublié**.

**Jugement du savoir acquis.** Le banc de Validation Interne est un `{Dunn}` joué sur le savoir acquis, avec ses quatre verdicts, dont les issues gardent leurs noms imposés ; on les lit ainsi : **Validé** = `Tenu` (10), le savoir est pertinent : il devient potentiel et va à la confirmation humaine ; **Réfuté** = `Refute` (01), le savoir n'est pas retenu ; **Frustrant** = `NonEtabli` (00), une nouvelle acquisition s'ouvre ; **Surprenant** = `Incertain` (11), après la relance, l'humain tranche.

Le Construct est fractal : la Frustration d'un `{Dunn}` ouvre une acquisition, dont le résultat est jugé à son tour par un `{Dunn}`.

**Borne.** La boucle Frustration, acquisition, Frustration est bornée deux fois : **8 itérations au plus**, comme les Fils de pensées, et le **budget thermique D1** (§5.2 : la dépense en instructions n'a pas de plafond, D1 reste une borne). Les 8 itérations forment **un seul compteur**, tenu par le compilateur hors des variables du rédacteur, comme le budget D1, et partagé par toute la chaîne d'acquisition, `{Dunn}` compris, comme le budget D1 partagé (§5.6).

La première borne atteinte arrête la boucle : le `{Dunn}` rend **NonEtabli** (00), et ce qui a été acquis est **consigné** ; une relance pourra reprendre plus tard.

Quand l'Agent qui acquiert est LIA elle-même, la voie est courte en Mode Apprentissage comme en Mode Run : LIA ne passe pas par elle-même.

Un manque que le système sait déjà combler (Phoenix) n'est ni une question pour l'humain ni une recherche. La HumanQuery de la Frustration se pose dans l'état 00 : elle ne sort pas par `Incertain` (11).

**Doctrine.** La Frustration relève de la Doctrine transverse (§2bis, alinéa **Frustration**).

**Terminaison.** Chaque ré-instruction (relance, connaissance acquise) est un saut : elle consomme le budget D1 partagé (§5.6). La boucle est finie par construction.

`{Dunn}` compte comme Check explicite (§5.5) : c'est un Fork de deux Checks.

**Invariant.** Les quatre issues d'un `{Dunn}` sont écrites dans l'instance (non-flottement) ; l'appelant aiguille sur leur nom.

Inclure un `{Dunn}` dans un `{Dunn}` ne les rend pas récursifs : `{Savoir}( … )` appelle une autre instance nommée, déclarée `[Dunn.Savoir]` (§10bis.0), par Call, avec sa propre Linéaire, celle de tout `{Dunn}`, affichée ci-dessous. Le compteur partagé de 8 itérations garde la chaîne finie.

« Le mode est apprentissage », « la recherche est permise », « la source est fiable » sont des **conditions discrètes** : la Linéaire les écrit en **Jump simple** (§5.7), un Check discret sur une valeur (`$Mode`, `$Permise`, `$Confiance`). Ces valeurs sont des Globales écrites par les Workers qui les produisent, par un pipe affecté (`$Connu = [ $ObjetCherche >> P ]`), sous l'`export:` de l'en-tête de l'instance.

La borne des 8 itérations n'est pas une variable : le compilateur la tient et rend NonEtabli quand elle est atteinte. Les énoncés à juger, eux, passent par le Fork de deux Checks du Construct.

**Voie B3+B4.** Des diagnostics détail et portée mêlés mènent à la voie B3+B4, compilée en Fork parallèle avec doute thermique : `{Doubt}(0b11) : [ Digg:0b01, Fly:0b10 ] |{ W3 : W4 } op`. L'aiguillage reste exclusif. L'opérateur `op` est écrit par le rédacteur selon l'objectif. Sans opérateur, la Sync est celle de R7 par défaut, `}` (Union, comme `} +`).

**Catalogue.** Ligne au catalogue §10bis.11.

Exemple (écriture contextuelle, quatre sorties) :

```lia
Code(Ex_Dunn_Contextuel) {
    version: "0.3.0",
    lia: "1.0.2",
    intention: Analytique,
    contextes: [Pour, Contre]
}

[Workers]
    W0 : Routeur
    A : Attention

[Constructs]
[Dunn.Achat]
[Achat.NonEtabli]
    A
[Achat.Refute]
    A
[Achat.Incertain]
    A
[Achat.Tenu]
    A

[Pipeline]
    W0 >> {Achat}( "c etabli", "c infirme" )
```

Linéaire totale (relance et acquisition ; labels sans guillemets ; les deux Checks du Pour et du Contre sont posés en Fork, suivis d'un aiguillage à quatre voies dans l'ordre 00, 01, 11, 10 ; la Linéaire est écrite dans l'instance ; la relance est un Fork de deux Calls, Creuser et Élargir, rejoints par `+` puis ré-aiguillés ; les conditions discrètes (borne, base Phoenix, mode, permission, réputation de la source, confirmation) s'écrivent en Check discret suivi d'un Goto ; le banc de Validation Interne est l'instance `Savoir` appelée, dont les issues NonEtabli (Frustrant), Refute, Incertain (Surprenant) et Tenu (Validé) sont aiguillées par position dans l'appel) :

```lia
Code(Ex_Dunn_Lineaire) {
    version: "0.5.0",
    lia: "1.0.2",
    intention: Analytique,
    contextes: [Pour, Contre]
}

[Constraints]
    ConfianceMin : reputation minimale d une source : float : range[0,1] = 0.5
[Globales]
    ObjetCherche : objet de la recherche, nomme par le manque : texte
    Confiance : reputation de la source : float : range[0,1]
    Mode : mode d execution, Apprentissage ou Run (LIA compte en Apprentissage) : enum : enum[Apprentissage,Run]
    Confirmation : reponse de l humain au savoir potentiel : enum : enum[Oui,Non]
    Connu : la base Phoenix de l Agent couvre le manque : enum : enum[Oui,Non]
    Permise : reponse de LIA a la demande d acces : enum : enum[Oui,Non]

[Workers]
    W0 : Routeur
    P : Phoenix
    Search : Recherche_Web
    Get : Selection
    Crawl : Collecte
    Filter : Filtrage
    Extract : Extraction
    LiaAsk : Demande_LIA
    LiaSearch : LIA_Recherche_Web
    LiaGet : LIA_Selection
    LiaCrawl : LIA_Collecte
    LiaFilter : LIA_Filtrage
    LiaExtract : LIA_Extraction
    Signal : Signalement
    H : HumanQuery
    Memorize : Gravure_Base_Phoenix_Agent
    Mesure : Mesure_Critere
    A : Attention

[Constructs]
[Dunn.Savoir]
[Savoir.NonEtabli]
    ## Frustrant : nouvelle acquisition, sous le meme compteur (aiguillage chez l appelant)
[Savoir.Refute]
    ## le savoir n est pas retenu
    A
[Savoir.Incertain]
    ## Surprenant : apres les relances, l humain tranche (aiguillage chez l appelant)
[Savoir.Tenu]
    ## Valide : savoir potentiel, non valide par l humain (aiguillage chez l appelant)
[Dunn.Achat]
    export: [Connu, Mode, Confiance, Permise, Confirmation]
    ## les deux enonces viennent de l appel ; Lineaire : entree, puis le Fork du Pour et du Contre
    @Interne_Instruire
[Achat.Interne_Instruire]
    |{ C(Pour) >> Check("$Pour") : C(Contre) >> Check("$Contre") } + >> |{ @Interne_Relance : @Refute : @Interne_Surprise : @Tenu }
[Achat.Interne_Relance]
    ## Frustration (00) : Fork Creuser | Elargir, meme Contexte, meme T, Sync +, puis re-aiguillage sur le verdict joint
    |{ @Interne_Creuser : @Interne_Elargir } + >> |{ @Interne_Manque : @Refute : @Incertain : @Tenu }
[Achat.Interne_Surprise]
    ## Surprise (11) : la meme relance ; l Union garde le masque d avant, le 11 reste 11 : sortie Incertain
    |{ @Interne_Creuser : @Interne_Elargir } + >> @Incertain
[Achat.Interne_Creuser]
    ## zoom avant : Contexte resserre, detail
    { |{ C(Pour) >> Check("$Pour") : C(Contre) >> Check("$Contre") } + } << D<0
[Achat.Interne_Elargir]
    ## zoom arriere : Contexte elargi, synergies entre domaines voisins
    { |{ C(Pour) >> Check("$Pour") : C(Contre) >> Check("$Contre") } + } << D>0
[Achat.Interne_Manque]
    ## borne : le compilateur tient les 8 iterations et le budget D1 ; atteinte, l instance rend NonEtabli, l acquis consigne
    @Interne_Phoenix
[Achat.Interne_Phoenix]
    ## Phoenix d abord : la base de Knowledge de l Agent ; ce qui est trouve re-instruit
    $Connu = [ $ObjetCherche >> P ]
    >> Check( $Connu : @Interne_Critere_Phoenix : @Interne_Instruire ) >> @Interne_Mode
[Achat.Interne_Mode]
    ## voie courte en Mode Apprentissage, et en Mode Run quand l Agent est LIA
    $Mode = [ W0 ]
    >> Check( $Mode : @Interne_Critere_Apprentissage : @Interne_VoieRapide ) >> @Interne_Permission
[Achat.Interne_VoieRapide]
    ## voie rapide : l Agent cherche lui-meme ; Get prend dans $Search les elements a filtrer ; source peu fiable ignoree, pas de Crawl
    $Confiance = [ $ObjetCherche >> Search >> Get >> Filter ]
    >> Check( $Confiance : @Interne_Critere_Confiance : @Interne_CollecteRapide ) >> @NonEtabli
[Achat.Interne_CollecteRapide]
    Crawl >> Extract >> @Interne_Banc
[Achat.Interne_Permission]
    ## voie lente (Mode Run) : l Agent demande a LIA l acces a Internet pour une recherche sur $ObjetCherche
    $Permise = [ $ObjetCherche >> LiaAsk ]
    >> Check( $Permise : @Interne_Critere_Permise : @Interne_VoieLente ) >> @Interne_Bloquee
[Achat.Interne_Bloquee]
    ## recherche bloquee (Recherches_Bloquees) : signalee a l humain, puis ignoree
    Signal >> @NonEtabli
[Achat.Interne_VoieLente]
    ## LIA porte Search, Get, Filter, Crawl, Extract ; source peu fiable ignoree, pas de Crawl
    $Confiance = [ $ObjetCherche >> LiaSearch >> LiaGet >> LiaFilter ]
    >> Check( $Confiance : @Interne_Critere_Confiance : @Interne_CollecteLente ) >> @NonEtabli
[Achat.Interne_CollecteLente]
    ## le Crawl est exporte vers l Agent et consomme du budget
    LiaCrawl >> LiaExtract >> @Interne_Banc
[Achat.Interne_Critere_Phoenix]
    ## critere : la base de l Agent couvre le manque
    Mesure << [$Connu = Oui]
[Achat.Interne_Critere_Apprentissage]
    ## critere : le mode est apprentissage (l Agent LIA compte en Apprentissage)
    Mesure << [$Mode = Apprentissage]
[Achat.Interne_Critere_Permise]
    ## critere : l objet cherche n est pas dans la liste Recherches_Bloquees
    Mesure << [$Permise = Oui]
[Achat.Interne_Critere_Confiance]
    ## critere : la reputation de la source est suffisante
    Mesure << [$Confiance >= $ConfianceMin]
[Achat.Interne_Critere_Confirme]
    ## critere : l humain confirme le savoir
    Mesure << [$Confirmation = Oui]
[Achat.Interne_Banc]
    ## banc de Validation Interne : le savoir acquis est juge par un {Dunn} ; Tenu = pertinent
    ## issues par position : 00 NonEtabli, 01 Refute, 11 Incertain, 10 Tenu
    {Savoir}( "le savoir est pertinent et a de la valeur", "le savoir est contredit" : @Interne_Manque, @NonEtabli, @Interne_Confirmer, @Interne_Confirmer )
[Achat.Interne_Confirmer]
    ## HumanQuery portee par l Agent : l humain confirme le savoir potentiel
    $Confirmation = [ H ]
    >> Check( $Confirmation : @Interne_Critere_Confirme : @Interne_Graver ) >> @NonEtabli
[Achat.Interne_Graver]
    ## Memorize, la gravure : une seule base, la Base Phoenix de l Agent ; un savoir acquis n est jamais oublie
    Memorize >> @Interne_Instruire
[Achat.NonEtabli]
    A
[Achat.Refute]
    A
[Achat.Incertain]
    A
[Achat.Tenu]
    A

[Pipeline]
    W0 >> {Achat}( "c etabli", "c infirme" )
```

Dans la Linéaire, les aiguillages qui suivent le Fork `+` restent positionnels, dans l'ordre du binaire réfléchi 00, 01, 11, 10, comme les sorties positionnelles ; l'ordre libre ne vaut que pour l'aiguillage nommé par verdict. Le paragraphe `Interne_Relance` sert à la Frustration : l'Union avec le masque d'avant (00) n'ajoute rien, et son ré-aiguillage envoie un 00 qui demeure à l'acquisition. Le paragraphe `Interne_Surprise` sert à la Surprise : la même relance est jouée, puis la sortie est `Incertain`, puisque l'Union avec le masque d'avant (11) rend toujours 11.

Lecture de la Linéaire. La Linéaire ne mobilise que Fork, `+`, `C()`, `Check`, labels, aiguillage exclusif à 4 voies, `<< D<0`, `<< D>0`, des Workers et une autre instance de `{Dunn}`, qui n'écrit pas d'acquisition : sa Linéaire est la relance fournie par le compilateur (inclusion, pas récursion). Aucune primitive nouvelle (P1) ; le compte reste 25.

Exemple (écriture texte, quatre sorties ; Linéaire dans le Contexte courant, ci-dessus) :

```lia
Code(Ex_Dunn_Texte) {
    version: "0.2.0",
    lia: "1.0.2",
    intention: Technique
}

[Workers]
    W0 : Routeur
    A : Attention

[Constructs]
[Dunn.Achat]
[Achat.NonEtabli]
    A
[Achat.Refute]
    A
[Achat.Incertain]
    A
[Achat.Tenu]
    A

[Pipeline]
    W0 >> {Achat}( "argument pour", "argument contre" )
```

Exemple (voie B3+B4, doute thermique ; ici `op` = `+`) :

```lia
Code(Ex_Voie_B3B4) {
    version: "0.2.0",
    lia: "1.0.2",
    intention: Technique
}

[Metrics]
    Divg : divergence_argumentative
[Constraints]
    tau  : Seuil de solidite : float : range[0,1] = 0.7
[Globales]
    Conf : Solidite de la branche : float : range[0,1]
[Doubt]
    B(1) : Conf(B(1)) < $tau >> Digg
    B(2) : Conf(B(2)) < $tau >> Fly

[Workers]
    W0 : Routeur
    W3 : Analyste
    W4 : Analyste
    A : Attention

[Pipeline]
    W0 >> {Doubt}(0b11) : [ Digg:0b01, Fly:0b10 ] |{ W3 : W4 } + >> A
```

### 10bis.14 Constructs Digg/Fly

**Rappel.** `Digg` est la reprise `X << D<0`, `Fly` la reprise `X << D>0` (Linéaire des formes lisibles, §4.2). Pas thermique δ = 0,15 par défaut, sur la plage [0,05 – 0,95]. Une reprise `<<` n'est pas un flux `>>`.

**Séquentiels (non commutatifs).** Deux Constructs, écrits en linéaire :
- reprendre le raisonnement après Creusement : `X << D<0 >> X << D>0` ;
- reprendre le raisonnement après Élévation : `X << D>0 >> X << D<0`.

**Parallèle.** `|{ X << D<0 : X << D>0 } +` : on agrandit le contexte sur les deux bords et on regarde ce qui émerge de `+`. Chaque branche ne fait qu'une reprise.

**Identité Creuser/Élever.** Les deux chemins séquentiels en Fork :

```
|{ X << D<0 >> X << D>0 : X << D>0 >> X << D<0 } op
```

Écriture linéaire **sans groupement** : une branche de Fork est une séquence entière jusqu'au `:`. Entourer une branche de `[ … ]` ou de `( … )` la rend non dérivable : ces groupements contiennent une expression de composition, pas un pipeline.

Lecture par opérateur de Sync :
- `-` : ce qui ne dépend pas de l'ordre ;
- `/` : l'effet de l'ordre ; si rien ne distingue les deux branches, creuser puis élever équivaut à élever puis creuser pour ce X ; *exemple, à l'extrême : la différence entre une pomme rouge et une pomme verte reste la même, quelle que soit la place des pommes* ;
- `+` : tout ce que les deux ordres apportent ;
- `*` : le meilleur gagne ; à égalité, la première branche écrite (§7.2).

Quand les branches sont trop longues pour la ligne, chaque Construct est écrit dans un paragraphe du chapitre et le Fork vise les labels : `|{ @Chapitre.Paragraphe1 : @Chapitre.Paragraphe2 } op`. Fermée par un Sync, chaque branche-label vaut Call (§5.7). Un Fork peut mêler Workers et labels dans ses branches ; il se ferme par un Sync comme les autres.

**Échange des branches.** Il est neutre pour `+`, `-` et `/`. Il reste positionnel pour `*` (ordre de déclaration, §7.2) et pour le masque de `{Dunn}` (l'échange change 10 en 01, §10bis.13).

**Portée.** Ces Constructs ne sont pas la relance de `{Dunn}` : la relance de la Frustration et de la Surprise est un Fork Creuser | Élargir, rejoint par `+` (§10bis.13).

Exemple (identité en linéaire, `/`) :

```lia
Code(Ex_Identite_Lineaire) {
    version: "0.1.0",
    lia: "1.0.2",
    intention: Analytique
}

[Workers]
    W0 : Observation
    X : Analyse
    A : Attention

[Pipeline]
    W0 >> |{ X << D<0 >> X << D>0 : X << D>0 >> X << D<0 } / >> A
```

Exemple (identité par labels) :

```lia
Code(Ex_Identite_Labels) {
    version: "0.1.0",
    lia: "1.0.2",
    intention: Analytique
}

[Workers]
    W0 : Observation
    X : Analyse
    A : Attention

[Pipeline]
    W0 >> |{ @Creuser_Elever : @Elever_Creuser } / >> A
[Identite.Creuser_Elever]
    X << D<0 >> X << D>0
[Identite.Elever_Creuser]
    X << D>0 >> X << D<0
```


### 10bis.15 `{Within}`, Construct

**Rôle.** `{Within}` fait l'aiguillage à plusieurs voies qu'un Check seul (§3.2) ne fait pas. Il teste si l'énoncé est dedans, dehors, ou à la frontière, comme le moteur de `{Doubt}` : dans le Range, Stay ; hors Range, doute (§10bis.3). La frontière est la Surprise (11) : dedans et dehors tiennent ensemble. La nouveauté est dans les arêtes ; les Frustrations sont les pointes de la forme construite.

**Forme.** `{Nom}( énoncé : … )`, ou `{Nom}( énoncé, critère du dedans, critère opposable : … )`, est un **Call** (§10bis.0) : l'énoncé jugé est reçu dans `$Enonce`, locale réservée de l'instance. L'instance se déclare sous `[Constructs]` par `[Within.Nom]`. Ses paragraphes s'écrivent `[Nom.Sous]` :
- `[Nom.Critere]` porte le critère du dedans, quand il n'est pas passé à l'appel ; la ligne `Decidable`, si le Rédacteur du Manifeste l'écrit, s'y place une seule fois et vaut pour le couple ;
- `[Nom.Critere_Dehors]`, écrit par le rédacteur, porte le critère opposable du dehors, sans négation : c'est une réfutation construite. Il est exigé quand le critère opposable n'est pas passé à l'appel : son absence est alors une erreur de compilation (même règle que `{Guess}`, §10bis.10) ;
- les issues `[Nom.Dehors]` (01), `[Nom.Incertain]` (11) et `[Nom.Dedans]` (10). Une issue qui ne fait que rendre la main s'écrit **vide**, réduite à son en-tête.

**Défaut du 11 (S3).** Sans paragraphe `Incertain`, le 11 suit le défaut : jugement sur `[Nom.Critere_Detail]`, tenu → issue `Detail`, sinon issue `Portee`. Si ni `Incertain` ni `Critere_Detail` ne sont écrits : erreur de compilation ; le rédacteur écrit `Critere_Detail`. `Portee` signifie « détail non établi », jamais une réfutation. `Detail` et `Portee` ne servent qu'à ce 11, avec un seul sens : la Surprise. Le Check à sortie y juge l'énoncé même s'il est un texte : c'est l'exception écrite au Choix du Check (§3.2).

**Décidabilité.** C'est le rédacteur qui déclare qu'un critère tranche, à la manière d'une instance `Decidable` de Lean 4 : pour toute valeur affectée, le Dedans ou le Dehors se construit dans le Contexte cité (LISTE R2). Un critère sans cette ligne est lu comme non décidable (critère sémantique). Une ligne `Decidable` écrite ailleurs que sur `[Nom.Critere]` est une erreur de compilation.

**Linéaire (P1, totale, forme en bits, S8a).** La Linéaire est écrite par le compilateur **dans l'instance** :

```
{Nom}( "E" : … )
   a pour Linéaire, dans l'instance
$Enonce = "E" >> |{ Check("$Enonce tient @Critere") : Check("$Enonce tient @Critere_Dehors") } + >> |{ @Dehors : @Incertain : @Dedans }
```

Les deux Checks n'ont pas de sortie propre : un Check tenu pose le bit de sa position (gauche Dedans, droite Dehors), non tenu, il le laisse à 0 ; aucun saut ne part avant que les deux bits soient posés. C'est le **critère** qui décide : critère écrit en contrainte (§3.2), deux Checks discrets sans sortie, `Check( $Enonce : @Critere )` et `Check( $Enonce : @Critere_Dehors )` ; critère en texte, deux Checks sémantiques, même sur une mesure chiffrée, comme `{Filtre}( $Mesure, "dedans", "dehors" : … )`.

Le masque de 2 bits se lit en binaire réfléchi (00, 01, 11, 10), comme `{Dunn}` (§10bis.13), mais sans les relances. Il se lit comme **deux détections en parallèle**, écrites dans un seul aiguillage : l'**aiguillage exclusif** (un seul des deux tient : 01 → `@Dehors`, 10 → `@Dedans`) et la **conjonction** (les deux tiennent ensemble : 11 → `@Incertain`, la frontière, la Surprise).

Les voies de l'aiguillage sont des **Jumps dans l'instance**. L'issue choisie s'exécute dans l'instance ; un Worker y est un Call qui revient ; la fin de l'instance est le **Return implicite**, et l'exécution reprend à l'étape écrite après l'appel, sauf si la place de l'issue porte un label (Goto, §10bis.0).

**Le 00.** Quand rien ne tient (00), aucune des deux détections ne répond : c'est une **hypothèse non vérifiée dans le périmètre défini** : elle ne se vérifie pas dans le Contexte cité. Ce 00 est normal : le compilateur ne le signale pas. Au **Run** :
- critère marqué `Decidable` : **erreur d'exécution**, qui arrête le Livre : pour un critère qui tranche, ni dedans ni dehors ne peut rester sans construction ;
- critère non marqué : le 00 reste **non établi** ; ce n'est pas une erreur, et on n'en tire ni le dedans ni le dehors : l'instance rend la main par le **Return implicite « non établi »**, **sans issue nommée** ; le fait est consigné dans la trace.

Le 00 n'a donc pas de paragraphe d'issue dans l'instance ; l'appelant peut lui donner une issue nommée `"NonEtabli"` dans l'appel (§5.5) ; la Linéaire est totale dans tous les cas. Elle ne mobilise qu'une affectation, le Fork, la Sync `+`, deux Checks, un aiguillage à trois voies et des labels : aucune primitive nouvelle ; le compte reste 25.

**Aiguillage chez l'appelant.** L'appelant aiguille sur l'issue par les places de l'appel (§10bis.0, §5.5) : par position, `{Tri}( $Mesure : @Revoir, , )`, ou par nom, `{Tri}( $Mesure : "Dehors" >> @Revoir )`. Une issue nommée seule est permise ; une issue non citée continue à l'étape qui suit l'appel. Après un 00, il n'y a pas de paragraphe d'issue : l'appelant peut nommer `"NonEtabli"`, qui reçoit ce 00 ; sans elle, il continue après l'appel.

**Lecture.** `{Within}` se lit comme un `{Guess}` dans un Contexte élargi : dedans (le pari tient), dehors (il est réfuté), rien de vérifié (erreur si le critère est décidable, « non établi » sinon). L'image s'arrête au 11 : erreur d'exécution dans `{Guess}` seul, Surprise dans `{Within}`.

Le 11 reste `@Incertain` avec sa relance, que le critère soit marqué `Decidable` ou non ; sur un critère discret écrit en contrainte (§3.2), le 11 est impossible : s'il survient, les bornes se chevauchent, et le compilateur le signale.

**Usage.** `{Within}` porte l'aiguillage du §5.5. Il pose sa question dans le Domaine courant et n'en change pas (§5.9). Ses critères ne lisent jamais une Variable : un critère est une **Constante**, figée avant le jugement, ou un **texte explicite** passé à l'appel (GF5, §10bis.0).

Codes des issues, en binaire réfléchi : 00 non établi (erreur d'exécution si le critère est `Decidable`, sinon Return implicite sans issue), 01 `Dehors`, 11 `Incertain`, 10 `Dedans`.

**Catalogue.** Ligne au catalogue §10bis.11.

Exemple (forme repliée ; l'issue `Dehors` est vide et l'appelant l'aiguille vers `@Revoir` ; les deux autres issues continuent vers `A`) :

```lia
Code(Ex_Within) {
    version: "0.3.0",
    lia: "1.0.2",
    intention: Analytique
}

[Globales]
    Mesure : Resultat de l analyse : texte

[Workers]
    W0 : Observation
    W1 : Analyse
    W2 : Etude
    A : Attention

[Constructs]
[Within.Tri]
[Tri.Critere]
    W2
[Tri.Critere_Dehors]
    W2
[Tri.Dehors]
[Tri.Incertain]
    W2
[Tri.Dedans]
    W2

[Pipeline]
    W0 >> W1 >> {Tri}( $Mesure : @Revoir, , ) >> A
[Raisonnement.Revoir]
    W2 >> A
```

Le même Livre, la Linéaire écrite dans l'instance (seul l'en-tête `[Within.Tri]` change, il reçoit `$Enonce` de l'appel ; le 00 n'a pas de voie : il rend la main sans issue) :

```lia
Code(Ex_Within_Lineaire) {
    version: "0.4.0",
    lia: "1.0.2",
    intention: Analytique
}

[Globales]
    Mesure : Resultat de l analyse : texte

[Workers]
    W0 : Observation
    W1 : Analyse
    W2 : Etude
    A : Attention

[Constructs]
[Within.Tri]
    |{ Check("$Enonce tient @Critere") : Check("$Enonce tient @Critere_Dehors") } + >> |{ @Dehors : @Incertain : @Dedans }
[Tri.Critere]
    W2
[Tri.Critere_Dehors]
    W2
[Tri.Dehors]
[Tri.Incertain]
    W2
[Tri.Dedans]
    W2

[Pipeline]
    W0 >> W1 >> {Tri}( $Mesure : @Revoir, , ) >> A
[Raisonnement.Revoir]
    W2 >> A
```

---

## 11. Système de Contraintes

### 11.1 Principe

Une contrainte est une **condition discrète, décidable**, attachée rétroactivement à une équation via l'opérateur `<<` (R4). Le système de contraintes est le mécanisme par lequel un Manifeste exprime des invariants.

### 11.2 Namespace de Variables : exemple (domaine cyber)

| Variable | Type | Description |
|----------|------|-------------|
| `D` | float [-10,+10] | Score de détection |
| `T` | duration | Temps écoulé dans la phase courante |
| `Auth` | enum | État authentification |
| `Priv` | enum | Niveau de privilège |

**Extensibilité :** un domaine finance déclarerait `Volatility`, `Exposure`, `Compliance` dans ses propres `[Globales]` : ce sont des grandeurs mesurées pendant le Run ; les seuils auxquels on les compare sont des Constantes de `[Constraints]`. Le parser charge les variables depuis le Manifeste. Aucune modification du core.

### 11.3 Paires Attaque / Défense : Absence de NOT

LIA-Code n'a pas d'opérateur NOT. Décision de design délibérée. La logique sous-jacente aux contraintes est **intuitionniste**, pas classique (R0). NOT est inutile car chaque scénario est décrit du point de vue de son acteur. La négation est remplacée par le changement de perspective : une réfutation est une construction, écrite du point de vue de l'autre acteur.

**Deux niveaux de comparaison (R5).**
- **Discret** : Constantes et variables déclarées, comparaison par valeur. Ce niveau est décidable : la valeur présente, la comparaison tranche ; `!=` et `||` y sont admis (§4.5). « Non établi » n'y vaut pas « réfuté » (R0) : un Check discret seul dont la variable n'a pas de valeur lève une RunTime Error ; dans un `{Guess}` ou un `{Within}`, une mesure absente reste non tenue, donc 00 (§3.2).
- **Sémantique** (`Check("…")`) : non décidable par défaut ; « non établi » n'y est jamais « réfuté ». Un critère sémantique ne tranche que si le Rédacteur du Manifeste le déclare `Decidable` (§10bis.15).

*Exemples canoniques d'équations applicatives illustrant ce mécanisme : voir préprint.*

---

## 12. Points Stabilisés

**12.1** Scope `{}` simple / `|{}` forké ; `>>` séquentiel partout ; `:` = **séparateur d'éléments** (branches, contextes, paires, en-têtes)., RÉSOLU
**12.2** Reframe/Rotate : application intérieur → extérieur., RÉSOLU
**12.3** Saturation des Intentions : WARNING compilateur non-bloquant., RÉSOLU
**12.4** `*` (Sélection) : critère fourni par Globule A. `*` sans A = erreur., RÉSOLU
**12.5** Comptage du lexique., RÉSOLU (**25 éléments**, §3.7). *Note rétroactive : des versions antérieures annonçaient « 24 éléments » en comptant le PUID parmi les structurels. Le PUID est l'identité de l'exécutant produite par `Code()` (§5.1), un attribut, non un élément du lexique. Le compte réel de primitifs était donc **23**, non 24. La correction retire le PUID et ajoute `~`/`^` : 23 → 25.*
**12.6** Turn / Context : séquentiels tous les deux ; seul le Fork est parallèle (§5.2). Trois axes orthogonaux. RÉSOLU
**12.7** Convention délimiteurs., RÉSOLU
**12.8** Absence de NOT (logique intuitionniste)., RÉSOLU
**12.9** Auto-application (LIA-Code décrit sa propre compilation)., RÉSOLU
**12.10** Axiome M1 : un LLM non entraîné, exposé à la spec via MetaContext, applique DCIA spontanément., VALIDÉ EMPIRIQUEMENT
**12.11** Stades cognitifs formalisés (échelle de stades de raisonnement)., FORMALISÉ
**12.12** Verbe[op] : 6×4=24 combinaisons, sémantique invariante, zéro nouveau primitif. **DÉRIVABLE** via `verbe_modifie` raccordé à `modificateur` (§4.3, §4.2)., RÉSOLU
**12.13** Nomenclature « Opérateurs de Composition » (catégorie #16-#19, appellation unique)., RÉSOLU
**12.14** Algèbre Shump formalisée (§6.4-6.7). Cardinalité invariante., RÉSOLU
**12.15** Construct `{Doubt}` : format `[Doubt]`, invariant Intention, Théorème D1., RÉSOLU

### 12.16 : Opérateurs de Relation `~`/`^` : RÉSOLU

**Énoncé :** deux opérateurs de relation sont ajoutés au lexique. Combinés au retrait du PUID (§12.5), le compte de primitifs passe de **23 à 25**. Ils retournent une **coordonnée du domaine d'entrée E** d'un Fork (`~` argmax, `^` argmin de la divergence inter-branches), notés **en préfixe** du Fork.

**Résultats établis :**
- Pilier P1 (irréductibilité) : les primitifs existants sont des transformations sur l'espace sémantique S ; aucun ne réalise un `argmax`/`argmin` sur E. La fermeture d'un Fork ne préserve pas l'indice de branche (vrai sous Axiome O, §7.5). `{Doubt}` reste valué sur S. → `~`/`^` irréductibles (§7.5).
- Précondition : `~`/`^` en préfixe d'un Fork, E **domaine d'entrée déclaré**, fini, ou maillé par une ligne `Maillage` s'il est continu, `Divg` en `[Metrics]`.
- Catégorie nouvelle « Opérateurs de Relation » (§3.3bis) : changement de type (entrée vs sortie), pas extension symétrique.

**Hors périmètre (axe de recherche) :** la structure géométrique du champ `D(x)` (points critiques, cadre d'analyse non-lisse) n'est pas une propriété des opérateurs et n'entre pas dans la spec.

**Validation :** arbitrage analytique.

### 12.17 : Typage de `!` (Singularité), RÉSOLU

`!` = **opérateur unaire rétroactif** (`S→S`, opérande gauche obligatoire, compression `gravity:1.0`, membre limite shump-) (§3.1). `A >> !` = compression(A) ; `! >> B` laisse passer (§9.1c valide) ; `!` sans amont = erreur. **Fermeture-singularité réfutée** : pas de primitif `}!`, c'est la composition `} + >> !`. Zéro nouveau primitif.

### 12.18 : Masque thermique `{Doubt}(0b…)`, RÉSOLU

Le masque thermique = **notation/Construct** de `[Doubt]` (§10bis.8), pas un primitif. Stay implicite, invariant bloquant : aucun bit commun à `Digg` et à `Fly` ; débordement filtré (WARNING). Linéaire P1 **totale** vers `[Doubt]` nominal.

### 12.19 : Critère unificateur du doute, RÉSOLU

Le doute se partitionne par axe (§7.7) : **thermique** (ΔT → résultat, `{Doubt}`) vs **relationnel** (Contexte / Intention / Rôle → génération, `~`/`^`). Partition exhaustive et disjointe des 4 axes (§6.4). **Sauve §7.5** (type-coordonnée préservé).

**Statut primitif-vs-régime de `~`/`^` réconcilié** ; **Résolution du doute relationnel corrigée** : le doute relationnel = **localiser PUIS appliquer** (`^ axe |{…} >> C(_) / @!_`, §10bis.9), non « la coordonnée seule ». Compte de primitifs inchangé : **25**.

### 12.20 : Chapitre CONSTRUCTS, RÉSOLU

Tout le matériel des Constructs isolé au chapitre §10bis. `{Doubt}` est un **Construct**, avec définition-cadre P1-safe et **règle d'or** (Linéaire obligatoire). Réorganisation / clarification de catégorie, **pas** d'ajout de primitif (25). Frontière : aucun primitif (`~`/`^`, `!`) dans le chapitre CONSTRUCTS.

### 12.21 : Construct `{Guess}`, RÉSOLU

`{Nom}( "pari" : … )` (instance `[Guess.Nom]` avec `[Nom.Operation]`) = **Construct** frère de `{Doubt}` (parier *avant* vs interroger *après*), appelé par Call. Linéaire totale, dans l'instance : `$Pari = "pari" >> @Operation >> |{ Check("$Pari tient @CriteresAcceptation") >> @PariTenu : Check("$Pari tient @CriteresAcceptation_Dehors") >> @PariRefute } >> @PariNonEtabli` : peut-on prouver ce qu'on affirme, peut-on le réfuter (§10bis.10).

**Invariant bloquant, non-flottement** : une opération résolvante dans l'instance ; **deux issues** (continuation TENU, consommateur RÉFUTÉ) et un repli non établi, §10bis.10. Linéaire unique ; seul le verdict vient de l'opération (§10bis.10). **Construct de pari résolu** (`{Guess}` admis). Zéro primitif.

### 12.22 : Clôture v1.0.0 (clés nues, notation Stay, transmission/molette), RÉSOLU

**Clés nues du manifeste** (`date`/`hash`/`parent`/`licence`) dérivables par `meta_champ ::= … | identifiant ':' valeur` ; liste `meta = meta_champ (',' meta_champ)* ','?` (>= 1 champ, virgule terminale optionnelle, `{}` et `{,}` rejetés) ; désambiguïsation des clés réservées (note §4.1).

Grammaire re-certifiée close (94 non-terminaux, 0 orphelin, 0 inatteignable) ; Annexe B : **CLOS**. **Notation Stay :** `R` est un compteur décompté ; `R=0` écrit = erreur de compilation (parité `@0`) ; Stay = état terminal atteint, forme écrite `<< [cond && D=0]` (§7.9.3).

**§6.4 :** lectures **transmission** (`S -> E`, sens de la synapse : `>>` transmet, `<<`/`@` retournent) et **molette** (sens de correction focaliser/généraliser, invariant thermique `Digg`/`Fly` et relationnel `^`/`~`). Cardinalité **25** inchangée.

### 12.23 : Clôture v1.0.1, RÉSOLU

Ce que la v1.0.1 ajoute à la v1.0.0 :
- **Livre.** Clé `lia` obligatoire. Main est un Chapitre : `[Main]`, ses sections système (`[Constraints]`, `[Metrics]`, `[Doubt]`, `[Globales]`, `[Hypotheses]`), `[Pipeline]`, les Workers `[Main.Workers.Nom]`, les Constructs `[Main.Constructs.<Construct>.<Nom>]`. Sections en arbre, 1 à 8 niveaux ; une ligne qui commence par `[` est toujours un en-tête.
- **Relation.** Opérateurs de relation sans crochets, `~` et `^`, suivis de l'axe `C`, `I` ou `R`, combinables : `~ C |{ … }`, `^ ICR |{ … }`.
- **Variables.** Toute variable lue ou écrite porte `$` ; `$Nom = valeur` est une étape ; une locale est déclarée par sa première affectation, son nom complet `$Chapitre.Paragraphe.Nom` est recomposé par `WhereAmI` ; les définitions restent locales au Livre.
- **Sauts.** Label sans guillemets, chemin de sections ; Jump dans le paragraphe, Long Jump `@Chapitre.Paragraphe`, Far Jump `@Livre::Chapitre.Paragraphe` ; Goto en dernière étape, Call suivi de `>>`, Return implicite ; chaque saut coûte une instruction du budget D1 ; le budget se compte en instructions exécutées.
- **Check.** Binaire, discret ou sémantique : discret, tenu, il saute, non tenu, il suit ; sémantique seul, tenu, il suit, non tenu, il arrête le pipeline qui le contient ; un Check seul n'ouvre pas d'aiguillage. Un Fork de deux Checks donne quatre voies, en binaire réfléchi 00, 01, 11, 10 ; 00 Frustration, 11 Surprise.
- **Constructs.** Instances nommées ; `{Guess}` (deux issues et un repli, toujours écrit), `{Within}` (trois issues, défaut du 11, `Decidable`), `{Dunn}` (quatre issues, relance Creuser | Élargir, acquisition bornée à 8 itérations) ; paragraphe `_Dehors` exigé pour `{Guess}` et `{Within}` ; Linéaire totale de chacun.
- **Compte.** 25 primitifs, inchangé.

### 12.24 : Clôture v1.0.2, RÉSOLU

Ce que la v1.0.2 change ou ajoute à la v1.0.1 (détail au §0) :
- **Cadre logique.** LIA-Code est construit sur la logique intuitionniste (R0) ; toutes les explications de la spec restent dans ce cadre.
- **Livre.** Chapitres sans `Main.` ; `[Workers]` en lignes ; `[Constructs]` écrit une fois, instances `[Guess.X]`, sous-paragraphes `[X.Sous]` ; chapitre déclaré par son premier paragraphe ; `[Workers]` et `[Constructs]` avant `[Pipeline]` ; chapitre de raisonnement avant ou après ; sans `lia:`, erreur de compilation.
- **Données.** Constante (valeur sur sa ligne), WORM (sans valeur à la déclaration, affecté une fois au Run) et Variable (réaffectable) ; hors Construct, une Globale ou un WORM s'écrit directement et se voit aussitôt ; ce qui sort d'un Construct sort par `export:`, vu des autres à la sortie de l'instance ; `[Pipeline]` n'écrit pas ; nom unique ; garde-fous GF1 à GF6.
- **Constructs.** Fonctions appelées par Call, `{Nom}( énoncés : issues )`, nom court ; appel nu retiré ; issues dans l'instance, Return implicite ; aiguillage sur le nom de l'issue ; 00 de `{Within}` = Return implicite « non établi » ; une instance est un seul Paragraphe.
- **Sauts.** Label court ; Long Jump vers un début de Paragraphe ; sortie de Check vers un Worker = Goto, sauf `W ! >> @Suite`.
- **Opérateurs.** Sync et réducteurs nus après `}` ou `)` ; Rotate `@(-n+n)` ; réducteur interdit après un `@I` primitif ; bornes négatives ; pipe affecté ; `~`/`^` sur un E fini, maillage déclaré pour un E continu.
- **Outils.** Chapitre `[Tool]` (§10.7).
- **Compte.** 25 primitifs, inchangé.

---

## Annexe C, Table de Dérivation (preuve de clôture)

Chaque forme normative de la spécification est mise en regard de la règle §4 qui la produit. Objectif : **zéro forme sans règle**. Les ambiguïtés résiduelles (précondition « E déclaré », appariement relation/combinaison) sont marquées **« validation sémantique séparée »**, comme le fait déjà §7.5 ; elles ne relèvent pas d'une grammaire hors-contexte.

| Forme (source) | Section | Règle productrice (§4) | Statut |
|---|---|---|---|
| `LSI(C=Infrastructure, I=Expert): …` | §9.1 | `condensed_header` → `header_field` | dérivable |
| `W0 >> W1 >> W2` | §9.1 | `pipeline ::= etape (connecteur etape)*` | dérivable |
| `W3 @3` | §9.1 | `etape → expression modificateur?`, `reframe` | dérivable |
| `W2 @!1` | §9.1b | `intent_force ::= '@!' (entier \| coord_ref)` | dérivable |
| `!` (singularité) | §9.1c | `etape → singularite` | dérivable |
| `\|{ W4 << D<0 : W3 @I }` | §9.1 | `scope` (3e alt.), `digg`, `rotate` | dérivable |
| `Code(id){ … }` + `[Constraints]` `[Doubt]` `[Pipeline]` `[Workers]` (`[Workers]` et `[Constructs]` avant `[Pipeline]`) | §10bis.7 | `programme → manifeste chapitre_main* pipeline_section chapitre_suite*` | dérivable |
| `date: "…"`, `hash: "sha256:…"`, `parent: …`, `licence: "…"` (clés nues) | §10.2 | `meta_champ → identifiant ':' valeur` | dérivable |
| `W1 : Reframeur @3` | §10bis.7 | `worker_decl ::= identifiant ':' identifiant modificateur?` | dérivable |
| `W2 : Reducteur @!2` | §10bis.7 | `worker_decl`, `intent_force` | dérivable |
| `W3 : Challengeur << D<0` | §10bis.7 | `worker_decl`, `digg` | dérivable |
| `Divg : Distance… : float : range[0,1]` | §10bis.7 | `var_decl → type_var`, `domaine_var` | dérivable |
| `B(1) : Divg(B(1), Sigma[-]) > $eps >> Digg` | §10bis.7 | `doubt_entry` (§10bis.2), `metric_call`, `fork_agg`, `value → variable` | dérivable |
| `{Doubt}\|{ W2 : W3 : W4 } -` | §10bis.7 | `scope` (`doubt_prefix? '\|{' … '}' sync_modifier?`) | dérivable |
| `{Doubt}(0b1011):[Digg:0b1001,Fly:0b0010]` | §10bis.8 | `doubt_prefix → mask_spec → binaire` | dérivable |
| `^ C \|{ contextes } >> C(_)` | §10bis.9 | `scope` (2e alt., `op_relation axe`), `context_switch`(`coord_ref`) | dérivable |
| `^ I \|{ intentions } >> @!_` | §10bis.9 | `scope` (2e alt.), `intent_force`(`coord_ref`) | dérivable |
| `{Nom}( énoncés : issues )` (appel d'un Construct) | §4.2, §10bis.0 | `construct_appel → enonce_appel, issue_appel` | dérivable |
| `[Constructs]`, `[Guess.Nom]`, `[Nom.Operation]` | §4.1, §10bis.10 | `constructs_section`, `section_raisonnement → chemin_section` | dérivable |
| `$Pari = "pari"` (Linéaire) | §4.2, §10bis.10 | `etape → affectation` | dérivable |
| `Decidable` (paragraphe critère) | §4.1, §10bis.15 | `section_raisonnement → decidable_ligne` | dérivable |
| `[Hypotheses]` `H1 : texte` | §4.1 | `hypotheses_section → hypothese_decl` | dérivable |
| `Check( $V : @Comparaison : @SiTenu )` (discret) | §3.2 | `check → variable, label, sortie` | dérivable |
| `Check("texte")` (sémantique) | §3.2 | `check → chaine` | dérivable |
| `@Chapitre.Paragraphe`, `@Livre::Chapitre.Paragraphe` | §5.7 | `label → chemin_label`, `nom_livre` (§4.6) | dérivable |
| `[A.B.C]` (section en arbre) | §4.1 | `section_raisonnement → chemin_section` | dérivable |
| `\|{ "Dehors" >> @Revoir }` (aiguillage sur l'issue, une voie ou plus) | §5.5, §10bis.15 | `aiguillage_nomme → voie_nommee` | dérivable |
| `W1 : Analyse` (Worker en ligne) | §4.1 | `workers_section → worker_decl` | dérivable |
| `export: [Score]` | §4.1, §5.11 | `lignes_paragraphe → export_ligne` | dérivable |
| `$Etat = [ $Question >> W6 >> W7 ]` (pipe affecté) | §4.2, §5.7 | `affectation → valeur_affectee → '[' (variable '>>')? pipeline ']'` | dérivable |
| `Maillage : E : Grille_Reguliere : 0.1` | §4.1, §7.5 | `metric_decl` | dérivable |
| `MaxMemoryUsage : Seuil : float : range[0,100] = 80` (valeur d'une Constante) | §4.1 | `var_decl → valeur_constante` | dérivable |
| `[Tool]`, `[Tool.Nom]` et lignes `Target`/`Shell`/`Command`/`Destructive`/`Export` | §4.1, §10.7 | `chapitre_libre → tool_section` | dérivable |
| `[Workers]` et `[Constructs]` avant `[Pipeline]` ; `[Hypotheses]`, `[Tool]` et chapitres de raisonnement avant ou après | §4.1 | `programme → manifeste chapitre_main* pipeline_section chapitre_suite*` | dérivable |
| `W1 ! >> @Suite` (sortie de Check) | §3.2, §5.7 | `sortie → globule continuation` | dérivable |
| Fork nu `\|{ B(1):…:B(n) }` | §7.6 | `scope` (3e alt., `doubt_prefix` absent) | dérivable |
| Comb seul `\|{ … } Comb` | §7.6 | `scope` (3e alt.) + `sync_modifier` | dérivable |
| Rel + Comb `Rel axe \|{ … } Comb` | §7.6 | `scope` (2e alt.) + `axe` + `sync_modifier` | dérivable |
| Verbe[op] `Digg[+]`, `Fork[-]` | §3.1, §12.12 | `verbe_modifie → verbe_compo '[' op_compo ']'` | dérivable |
| `{ { G @3 } @(-1+2) } @C(Infrastructure:Tresorerie:Strategie)` | §7.3 | `scope` `{ pipeline }` + `rotate` + `turn` | dérivable |
| réduction de famille `@(-1+2) +` | §7.3, §7.9.1 | `rotate reduce?`, `turn reduce?` | dérivable |
| `G @(+1-1)` (hauteur de vue d'abord) | §5.2, §8.4 | `rotate → '@(' '+' entier '-' entier ')'` | dérivable |
| `A + B - C` (composition) | §4.4 | `expression → terme → facteur → atome` | dérivable |
| `W@[+]` (contraction) | §6.5 | `contraction ::= '@' '[' op_compo ']'` | dérivable |
| `Wi << [cond && D<0]` | §10bis.3 | `constraint_mod` | dérivable |

**Formes marquées « validation sémantique séparée » (hors grammaire hors-contexte, comme §7.5) :**

- Précondition « E déclaré, fini ou maillé » de `~`/`^` (§7.5) : contrôle sémantique, non exprimable en EBNF.
- Appariement relation → combinaison (`~ … } +` se parse mais peut être inutilisable, §7.6) : WARNING sémantique, pas rejet grammatical.
- Incomposabilité « coordonnée de E + sortie de S » (§7.5, §7.6) : mismatch de type, validation séparée.
- **Axe toujours écrit :** en prose comme dans un Livre, un scope relationnel s'écrit avec son axe (`~ C |{…}`, `^ R |{…}`, `~ ICR |{…}`) ; sans axe, il ne se dérive pas (§4.2).
- **Clé nue non réservée** (`meta_champ → identifiant ':' valeur`, §4.1) : dérivable ; le **typage** des clés réservées et le **rejet** des valeurs mal typées relèvent de la validation sémantique séparée (§7.5, cf. note §4.1).

**Résultat.** Toute forme normative des §9 et §10bis est dérivable depuis `programme` ; les seules réserves sont explicitement des validations sémantiques, conformément à la doctrine §7.5. Clôture re-certifiée sur la v1.0.2 : 125 non-terminaux (121 au §4, 4 au §10bis.2), 0 orphelin, 0 inatteignable depuis `programme` ; grammaire exécutable `lia_v102.lark` rev18 (ligne d'en-tête `Ancillary[Nom] = "adresse"`, Globale avec valeur). Tous les blocs `lia` de cette spec se dérivent, sauf ceux qu'elle donne pour non dérivables (§4.2 groupement entre parenthèses, gabarit §10.2) et les fragments qui ne sont pas des Livres.

---

## Annexe D, Glossaire des sigles

Les sigles relient la spec, le CookBook du compilateur et le vérificateur. Un sigle nu `R1`…`R12` désigne toujours une règle de réduction du §5.2 ; une réécriture de la LISTE v1.0.2 se cite « LISTE R2 », sauf R0.

| Sigle | Sens | Où |
|---|---|---|
| P0 à P6 | Principes fondateurs ; P0 : l'IA ne pense pas à la place de l'humain ; P1 : économie (aucune primitive nouvelle) ; P3 : fractalité | §2 |
| R0 | Cadre intuitionniste : un énoncé n'est tenu que s'il est construit ; ni tiers exclu, ni élimination de la double négation, ni preuve par l'absurde, ni NOT | §1, §11.3 |
| R1 à R12 | Règles de réduction de l'exécution (Flow, Digg, Fly, Reframe, Rotate, Fork, Sync, Check, Compute, Go, Verbe[op], opérateurs de relation) ; sous-règles R5b, R5f, R8b | §5.2 |
| LISTE R2, R3 | Réécritures de la LISTE v1.0.2 : R2 décidabilité (`Decidable`), R3 sortie hors Range et branche sans sortie | §10bis.3, §10bis.15 |
| S1 | Un Construct s'appelait nu (appel nu retiré, énoncés et issues à l'appel) ; le compilateur déduit ses issues des noms réservés de l'instance | §10bis |
| S2 | Énoncés et pari s'affectaient dans l'en-tête de l'instance (retiré : ils s'écrivent à l'appel) | §10bis.10, §10bis.13, §10bis.15 |
| S3 | Défaut du 11 de `{Within}` (la Surprise) : jugement sur `Critere_Detail`, `Detail` ou `Portee` | §5.5, §10bis.15 |
| S5 | Worker simple en ligne sous `[Workers]` ; Worker à corps par son seul paragraphe | §4.1 |
| S6 | Une Constante lue à droite d'une comparaison est un seuil ; le mot « Seuil » est facultatif | §4.5 |
| S8a, S8b | Linéaire de `{Within}` en bits ; Fork de deux Checks à `@SiTenu` fermé par un Sync, admis avec un avertissement | §5.5 |
| S9a, S9b | Coordonnée `_` de l'axe de l'opérateur qui la lit ; `@C(_)` : erreur | §4.2 |
| GF1 à GF6 | Garde-fous des données : GF1 seuil = Constante ; GF2 trace des valeurs jugées et des affectations ; GF3 une branche de Fork n'écrit pas directement une Globale, ce qu'elle exporte est une proposition traitée au Sync ; GF4 calcul par un Worker déterministe ; GF5 critères des Constructs : Constante ou texte explicite, jamais une Variable ; GF6 `$Pari` | §5.11 |
| D1 | Théorème de terminaison : budget thermique borné | §10bis.4 |
| Auteurs du langage | Ceux qui fournissent le langage et ses Constructs (Yoda et Claude) ; ils imposent les noms réservés, dont les issues des Constructs | §10bis.13 |
| Rédacteur du Manifeste | Celui qui écrit un Manifeste (un Livre), humain ou IA ; nommé en toutes lettres à la première mention d'une section, puis « le rédacteur » | partout |
| Auteur du Manifeste | Le Rédacteur qui a écrit ce Manifeste ; le mot ne sert qu'au §2bis (Rejouabilité) | §2bis |

## Annexe E, Schémas (non normative)

Cette annexe dessine la grammaire du §4, puis la vie d'un appel de Construct (§10bis.0). Elle n'ajoute aucune règle : **le §4 fait foi**, et en cas d'écart le texte l'emporte sur le dessin.

Un dessin se suit de gauche à droite, comme une voie ferrée. Il montre ce qui se dérive, pas ce que les règles statiques refusent ensuite (§4.7).

### E.1 Plan de la grammaire

![Plan de la grammaire](Annexe-E-Schemas/fig-plan.svg)

*Figure E.1.* Plan de la grammaire. Le Livre se lit de haut en bas : manifeste, déclarations, Constructs, `[Pipeline]`, Paragraphes. La ligne 4, le pipeline, dessert les modificateurs, les Forks, les appels et les contraintes. À droite, la clé de lecture.

### E.2 La grammaire, ligne par ligne

Chaque planche porte le numéro et la couleur de sa ligne sur le plan. Une case blanche renvoie au dessin de même nom.

![Le Livre et le manifeste](Annexe-E-Schemas/fig-livre.svg)

*Figure E.2.* Un Livre et son manifeste (§4.1). La clé `lia:` est obligatoire ; le dessin ne le montre pas, c'est une règle statique. Une équation seule est un pipeline sans manifeste.

![Les clés du manifeste](Annexe-E-Schemas/fig-cles.svg)

*Figure E.3.* Les clés du manifeste (§4.1). Une clé réservée impose la forme de sa valeur ; les deux dernières voies servent aux clés libres. `Ancillary[Nom] = …` déclare un Manifeste d'Outil (§10.7).

![Les déclarations](Annexe-E-Schemas/fig-declarations.svg)

*Figure E.4.* Constantes, Globales et Workers simples (§4.1). Une Constante sans valeur écrite est un WORM (§5.11) ; une Globale s'écrit avec ou sans valeur.

![Les déclarations, suite](Annexe-E-Schemas/fig-mesures.svg)

*Figure E.5.* `[Metrics]`, `[Doubt]` et `[Hypotheses]` (§4.1, §10bis.2). `B(1)` est la première branche du Fork.

![Paragraphes et Constructs](Annexe-E-Schemas/fig-constructs.svg)

*Figure E.6.* Paragraphes et Constructs (§4.1). Un Worker à corps s'écrit comme un Paragraphe, `[Workers.Nom]`. Un sous-paragraphe porte un critère, l'opération ou une issue ; vide, il se réduit à son en-tête.

![Le pipeline](Annexe-E-Schemas/fig-pipeline.svg)

*Figure E.7.* Le pipeline et ses étapes (§4.2, §4.4). `!` est la Singularité ; elle n'ouvre jamais un pipeline.

![Le pipeline, suite](Annexe-E-Schemas/fig-affectation.svg)

*Figure E.8.* L'affectation et l'appel d'un Worker (§4.2, §5.11). Entre crochets, la variable reçoit la sortie du pipe.

![Les modificateurs](Annexe-E-Schemas/fig-modificateurs.svg)

*Figure E.9.* Ce qui suit une étape (§4.2, §4.3) : `@` et `<<`, ou un verbe composé.

![Blocs et Forks](Annexe-E-Schemas/fig-forks.svg)

*Figure E.10.* Blocs, Forks, axes et doute (§4.2). Un axe porte une à trois lettres, chacune une fois au plus.

![Check et appels de Constructs](Annexe-E-Schemas/fig-appels.svg)

*Figure E.11.* Le Check et l'appel d'un Construct (§4.2, §10bis.0). Par position, toutes les places sont écrites, vides au besoin.

![Les contraintes](Annexe-E-Schemas/fig-contraintes.svg)

*Figure E.12.* Les contraintes (§4.5). `D`, la température, est la seule grandeur écrite sans `$`.

![Les Outils](Annexe-E-Schemas/fig-outils.svg)

*Figure E.13.* Un Outil et ses lignes (§10.7). `Target`, `Shell` et `Command` sont obligatoires.

![Les mots de base](Annexe-E-Schemas/fig-mots.svg)

*Figure E.14.* Les mots de base (§4.6).

### E.3 La vie d'un appel de Construct

Les trois Constructs s'appellent de la même façon et diffèrent par ce qu'ils font du masque. Les places d'issue suivent le binaire réfléchi, en sautant les codes sans issue :

| Construct | 00 | 01 | 11 | 10 |
|---|---|---|---|---|
| `{Guess}`, deux places | `PariNonEtabli`, sans place | `PariRefute`, place 1 | erreur d'exécution | `PariTenu`, place 2 |
| `{Within}`, trois places | pas d'issue, ou erreur d'exécution si le critère est `Decidable` | `Dehors`, place 1 | `Incertain`, place 2 | `Dedans`, place 3 |
| `{Dunn}`, quatre places | `NonEtabli`, place 1 | `Refute`, place 2 | `Incertain`, place 3 | `Tenu`, place 4 |

Une place qui porte un label est un Goto, sans retour ; une place vide prend le Fallback, l'étape écrite après l'appel. Dans une branche de Fork fermée par un Sync, une place remplie vaut Call, et la branche revient au Sync.

![L'aller et le retour d'un appel](Annexe-E-Schemas/fig-aller-retour.svg)

*Figure E.15.* L'aller et le retour. L'énoncé entre dans l'instance, une seule issue y est jouée, l'instance rend la main ; l'appelant lit alors la place de cette issue.

![Vie d'un appel de {Guess}](Annexe-E-Schemas/fig-guess.svg)

*Figure E.16.* Un appel de `{Guess}` (§10bis.10). Le 00 joue le repli `PariNonEtabli`, toujours écrit, puis continue après l'appel, sauf si l'appelant nomme `"PariNonEtabli"`. Le 11 est une erreur d'exécution.

![Vie d'un appel de {Within}](Annexe-E-Schemas/fig-within.svg)

*Figure E.17.* Un appel de `{Within}` (§10bis.15). Le 00 n'a pas de paragraphe d'issue ; l'appelant peut nommer `"NonEtabli"`. Sans paragraphe `Incertain`, le 11 juge `Critere_Detail` et joue `Detail` ou `Portee`.

![Vie d'un appel de {Dunn}](Annexe-E-Schemas/fig-dunn.svg)

*Figure E.18.* Un appel de `{Dunn}` (§10bis.13). Le compilateur fournit la relance du 00 et du 11 ; le masque d'avant la relance est gardé, donc un 11 reste 11. L'acquisition n'existe que si le Rédacteur du Manifeste l'écrit ; elle est bornée à 8 itérations.

![Une place remplie, avec et sans Sync](Annexe-E-Schemas/fig-branche.svg)

*Figure E.19.* La même place, hors d'un Fork et dans une branche fermée par un Sync (§5.7, §10bis.0).

## 13. Historique et Filiation

### 13.1 Lignée

```
LIACode v0.3 (Juil. 2025)      Langage symbiotique verbeux, syntaxe dialogique
        ▼
LIA-Code v0.5.0 (7 Mar. 2026)  Langage minimal de 22 éléments (PUID pas encore présent)
        ▼
LIA-Code v0.5.1 (8 Mar. 2026)  Turn, Gravity, Discovery, MetaContext, P5
        ▼
LIA-Code v0.6.0 (8 Mar. 2026)  Système de contraintes formel. Grammaire EBNF.
        ▼
LIA-Code v0.6.1 (8 Mar. 2026)  P6 CoM. Intent-Force @!N. Singularité !. Annoncé « 24 éléments »
                                (= 23 primitifs + PUID compté à tort, voir note ci-dessous).
        ▼
LIA-Code v0.7.0 (21 Mar. 2026) Sync[op]. Codon {Flow,Fork,Digg,Fly}. Irréductibilité Fly.
        ▼
LIA-Code v0.8.0 (22 Mar. 2026) P0. Verbe[op] (6×4=24). Axiome M1. Stades cognitifs.
        ▼
LIA-Code v0.8.1 (1 Avr. 2026)  Toilettage taxonomie (Composition / Raisonnement).
        ▼
LIA-Code v0.8.2 (21 Mai 2026)  Consolidation nomenclature. Intégration formelle Shump (§6.4-6.7).
        ▼
LIA-Code v0.9.0 (31 Mai 2026)  §5bis Worker/Globule/Classes. §10bis Méta-instruction {Doubt}.
                                Théorème D1, Conjecture C1. (Toujours annoncé « 24 ».)
        ▼
LIA-Code v0.9.1 (juin 2026)    Opérateurs de relation [~]/[^] (preuve P1, §7.5).
                                Retrait du PUID du lexique (requalifié attribut du Globule).
                                Compte réel de primitifs : 23 → 25.
                                Retrait de l'ancienne structure (X,Y,Payload).
                                Mise en périmètre formel : applications, sécurité, gouvernance,
                                IP, historique → renvois ; exemples de session → préprint.
                                Phoenix : #1971-#1973.
        ▼
LIA-Code v0.9.2 (juin 2026)    Axiome O (barrière de types, clôture P1-construction).
                                P1 scindé : P1-type (primitifs) vs P1-construction (compositions).
                                Départage argmax/argmin non unique (ordre total → plus petite coordonnée).
                                Durcissement rejet compilateur sur E continu non compact.
                                Incomposabilité [~]/[^] avec op_combi (typage). Hygiène notation ^.
                                Phoenix : #1978.
        ▼
LIA-Code v0.9.3 (juin 2026)    Reframe = récursion ×1 (rétroaction entrée, sans accumulation de sortie).
                                Turn/Rotate = balayages paramétriques séquentiels ×k (accumulation ; l'axe E reste le domaine déclaré du Fork, non défini par le balayage).
                                Discriminant exclusif rétroaction/accumulation (§7.3). Arithmétique : 4 et 12 points de balayage.
                                Renommage « Fork paramétrique » → « famille paramétrique (Turn/Rotate) », « branches » → « points de balayage ».
                                Phoenix : #1983.
        ▼
LIA-Code v0.9.4 (juin 2026)    op_relation [~]/[^] en PRÉFIXE du Fork (EBNF §4.2) ; jamais en suffixe.
                                Verbes Préciser ([^]) / Généraliser ([~]), complément de Digg/Stay/Fly (§3.3bis, §7.6).
                                Fermeture du Fork = douter (relation) → agréger (combinaison) → Flow (§7.6).
                                {Doubt} ancré par nécessité : pas de doute sans [~]/[^] devant un Fork.
                                Affinités relation→combinaison (doc + warning, pas rejet, P0). Fork ≠ balayage @C.
                                Rétablissement « Fork »/« branches » (annule sur-correction balayage v0.9.3 sur [~]/[^]).
                                Retrait phrase « Transformer = mode dégradé » (§6.7).
                                Phoenix : #1992.
        ▼
LIA-Code v0.9.5 (juin 2026)    §7.5 : paragraphe « Motivation » en tête des opérateurs de relation.
                                [~]/[^] = deux extrema d'un seul champ D(x) (argmax/argmin), fait de type, non symétrie.
                                Irréductibilité réaffirmée : ni composition (sortie S) ni Sync[-] (min, valeur) ne rendent une coordonnée de E.
                                Désamorçage de l'inconfort « pourquoi deux opérateurs » en amont des définitions. Cas applicatifs maintenus hors spec.
                                §7.6 : deux régimes de {Doubt} (paramétrique sans préfixe / contextuel-intentionnel avec [~]/[^]) ; invariant [~]/[^] jamais sans Fork.
                                §8.4 : colonne « Parallèle » requalifiée (résiduel v0.9.3) ; @-n+n=Rotate, @C=Turn = balayages séquentiels, @I one-shot.
                                Cohérence de version (champ Version, footers, §3.7).
                                Phoenix : #2033, #2034, #2036, #2037.
        ▼
LIA-Code v0.9.6 (juin 2026)    Critère unificateur du doute (§7.7). Typage de `!` (#2097), R-5 réfuté (pas de `}!`).
                                Chapitre MACROS §10bis : `{Doubt}` reclassée méta → macro, règle d'or (dépliage).
                                Masque thermique `{Doubt}(0b…)` (R-9). Doute relationnel « mesurer PUIS appliquer » (R-12, #2110/#2111).
                                Macro `{Guess}` (#2108/#2109). Frontière primitifs / macros (#2104/#2105). Compte : 25.
                                Phoenix : #2095-#2111.
        ▼
LIA-Code v0.9.7 DRAFT (11 Juil. 2026)  Version de CONSOLIDATION des décisions de la session d'audit Fable (axes A1/A2/A3 clos).
                                Renommage des espaces de type : entrée X → E, sortie V/Output → S, branches b(n) → B(1)..B(n).
                                A1 : Fork singleton interdit (n >= 2) ; redéfinition de E (domaine, pas ensemble de branches) ;
                                     purge du résidu « Turn/Rotate définissent l'axe » ; doute ancré au Fork ouvert (F2) ;
                                     6 verbes composables + classe d'exclusion (F19) ; « : » = séparateur d'éléments (F20).
                                A2 : Check = producteur de verdict (F13) ; [Doubt] positionnel par B(k) (F14) ;
                                     {Guess} à deux destinations câblées (F15) ; bornes du masque [2,8] (F16) ;
                                     axe relationnel déclaré obligatoire (F17) ; Reframe @0 interdit (F18) ; moteur de doute (#2489).
                                A3 : spectre thermique DISCRET (7 niveaux, δT=0.15), D1 renforcé (F3) ; §8.2/§8.4 « continu » → « discret » ;
                                     retrait intégral du Codon Minimal §7.4 (migration vers littérature LIA-Factory) (F4) ;
                                     Axiome O = barrière de codomaine, irréductibilité TYPE-théorique + induction (F5).
                                Lois structurelles de session (géométrie de E, emboîtement, moteur de doute, Occam, ré-entrance, universalité).
                                Doctrine : rejouabilité, anti-platisme, triple-publication. RESTE OUVERT : grammaire A4/A5.
                                Phoenix : #2486-#2498.
        ▼
LIA-Code v0.9.8 DRAFT (11 Juil. 2026)  Clôture grammaire (A4) et sémantique opérationnelle (A5). Audit Fable COMPLET 21/21.
                                3 îlots EBNF branchés (etape/modificateur/programme) ; grammaire §4 CLOSE (94 NT, 0 orphelin, 0 inatteignable).
                                Fondations dérivées §7.9 : système de types (by value/address/type), conditionnel émergent, Stay=Reframe(R=0), frugalité d'exécution.
                                Annexe C Table de Dérivation (preuve de clôture forme à forme). Phoenix : #2499-#2511.
        ▼
LIA-Code v1.0.0 (11 Juil. 2026)  VERSION SCELLÉE. Trois points de clôture : C1 (clés nues du manifeste dérivables, §4.1/§10.2) ;
                                notation Stay/R=0 (R décompté, `R=0` écrit interdit, défaut R=1, forme écrite << [cond && D=0], §7.9.3) ;
                                §6.4 transmission (S(k) -> E(k+1)) et molette (focaliser/généraliser, invariant thermique/relationnel).
                                Audit Fable adversarial : GO (0 bloquant) ; 4 sérieux F1 (désambiguïsation clés), F2 (formes {} et {,} rejetées),
                                F5 (défaut R=1), F7 (portée Axiome O sur E) intégrés et vérifiés à la source. Cardinalité 25 ; clôture re-certifiée (94 NT).
                                Phoenix : #2512-#2517 (delta), scellement (bloc de gel).
        ▼
LIA-Code v1.0.1 BROUILLON (10 Nov. 2026)  Ajout pour complétude à la v1.0.0 scellée ; non scellé, non déposé (D44).
                                Lignée : audit Fable (06/11) ; ClassRoom Captation (07-08/11) ; décisions du 08/11 (Phoenix #2587-#2591) ;
                                décisions du 09/11 (Phoenix #2593-#2598) ; panel de deux modèles locaux (09/11, §2quater de l'addendum).
                                Décisions du 10/11 (D55-D64, Phoenix #2601-#2608 ; complément du rédacteur d'après la légende des sources du cahier).
                                Re-certification : 104 NT, 0 orphelin, 0 inatteignable, 0 référence non définie (outil NON certifié par un tiers).
                                Décisions du 10/11 au soir : D65-D69 (Phoenix #2614-#2618), intégrées à la rev3.
        ▼
LIA-Code v1.0.1 BROUILLON, passes du 28 Nov. 2026  Non scellé, non déposé, non certifié.
                                D70 (Phoenix #2648) : provenance hors du corps normatif ; ajouts au cahier (§4.5, ERRATUM `X = Y` ;
                                rattachement §11.3 ; constat #2644, correctif d'antériorité #2647).
                                Passe de nettoyage D70 : BROUILLON-rev2 (Phoenix #2650).
                                Vérification indépendante de la rev2 (Phoenix #2651).
                                D71 (Phoenix #2652) : extension de D70 (étiquettes v1.0.x, Candidat C1, C17, attributions, noms
                                de fichiers d'exemples, sessions) ; note d'outillage ; chronologies, datations et homonymes au §13 ;
                                Annexes A et B historiques, après le §19.
                                Passe de mise à jour rev3 (manifeste Phoenix #2653) : contenu aligné sur le cahier (D65-D69, §4.5,
                                §11.3), application de D71, correction d'un commentaire EBNF du §4.2 ; BROUILLON-rev3 (remise Phoenix #2654).
                                Vérification indépendante de la rev3 (Phoenix #2655) : conforme aux sept contrôles ; défaut de fond
                                relevé : l'écriture D68 du dépliage de `@I{…}` n'est pas dérivable.
                                D72 (Phoenix #2656) : écriture du dépliage `[^] Contexte |{ C(C1) >> W : … : C(Cn) >> W }[-]`, amende D68.
                                D73 (Phoenix #2656) : Domaine `Medecine` pour l'exemple du §10bis.12.
                                D74 (Phoenix #2657) : suite de D70 (statuts de suivi hors du corps ; titres ; renvoi des datations au §13.4 ;
                                commentaire en première colonne dans les exemples ; marqueurs renvoyés au cahier ; OUVERT nom de {Dunn}) ;
                                validation des avis de la vérification de la rev3.
                                Passe de mise à jour rev4 (manifeste Phoenix #2658) : application de D72-D74 ; BROUILLON-rev4 (remise Phoenix #2659).
                                Vérification indépendante de la rev4 (Phoenix #2660) : quatre avis sur les points à décider ; résidus non ASCII.
                                D75 (Phoenix #2661) : agrégat du Fork écrit `Sigma[...]`. D76 (Phoenix #2661) : ambiguïté `X = Y`, lecture par le
                                type déclaré de `X`. D77 (Phoenix #2662) : rejet de l'atome ambigu, règle étendue à `!=`. D78 (Phoenix #2662) :
                                validation des quatre avis de la vérification de la rev4. Manifeste de la passe rev5 (Phoenix #2662).
        ▼
LIA-Code v1.0.1 BROUILLON, passe rev5 (manifeste du 28 Nov. 2026, versions b du 8 Déc. et c du 9 Déc. 2026)  Non scellé, non déposé, non certifié.
                                30/11 et 08/12/2026 : `{Dunn}`, Surprise et Frustration (D79-D83), d'après la boucle SIA ↔ CONTI
                                (amendement, Phoenix #2703) ; validées par Yoda le 09/12/2026.
                                Outillage : grammaire v1.0.1 rev5 (D75), vérificateur rev6 (D76, D77), convertisseur rev2 (D75).
                                Passe de mise à jour rev5 : application de D75-D78 et D79-D83 ; résidus non ASCII ; BROUILLON-rev5.
                                Vérification indépendante de la rev5 (Phoenix #2755) : conforme.
                                D84 (#2731), D85-D86 (#2733-#2734) : réponses aux points à décider de la rev5.
                                D89-D94 (#2746-#2754) : Constructs Digg/Fly, échange des branches, branche-label sous Sync,
                                Construct au lieu de Macro ; D87-D88 retirés par D95.
                                D96-D97 (#2756) et D98 (#2758) : sorties de {Dunn} (vérification au Compute, nom du label, ordre libre) ;
                                datation du §13.4 gardée.
        ▼
LIA-Code v1.0.1 BROUILLON, passe rev6 (manifeste rev6c du 10 Déc. 2026)  Non scellé, non déposé, non certifié.
                                Outillage : vérificateur rev7b (D96, D98) ; grammaire v1.0.1 rev5 et convertisseur inchangés.
                                Passe de mise à jour rev6 : application de D84, D85, D89-D94, D96-D98 ; BROUILLON-rev6.
                                Remise de la rev6 (Phoenix #2759) ; vérification indépendante de la rev6 (#2760-#2761) : conforme avec réserves.
                                D99-D106 (#2762) : réponses aux réserves et aux points à décider de la vérification de la rev6 ;
                                D107-D108 (#2764).
        ▼
LIA-Code v1.0.1 BROUILLON, passe rev6d (manifeste rev6d du 11 Déc. 2026)  Non scellé, non déposé, non certifié.
                                Outillage : grammaire v1.0.1 rev6 (D102), vérificateur rev8 (D102, D106), re-certification
                                adaptée (D102) ; convertisseur inchangé.
                                Passe de mise à jour rev6d : application de D99-D106 et D108 ; BROUILLON-rev6d (Phoenix #2766).
                                D114-D117 (#2767) : réponses aux points à décider de la rev6d.
        ▼
LIA-Code v1.0.1 BROUILLON, passe rev6e (11 Déc. 2026)  Non scellé, non déposé, non certifié.
                                Outillage : grammaire v1.0.1 rev7 (D116, commentaires) ; vérificateur rev8 et convertisseur inchangés.
                                Passe rev6e : application de D114 et D115 au §0 et au §5.7 ; BROUILLON-rev6e (Phoenix #2768).
                                D118 (#2769) : noms des non-terminaux validés ; passe rev6f (retrait du marqueur) ; BROUILLON-rev6f.
                                Vérification indépendante de la rev6f (#2770) : conforme avec réserves.
                                D119-D120 (#2771) : D106 élargi ; hors périmètre = hors texte ; passe rev6g ; BROUILLON-rev6g.
                                Passe rev6h (12 Déc. 2026) : D109, D111-D113, D122-D135 (labels sans guillemets, `$`, Check binaire, {Within}) ; BROUILLON-rev6h.
                                Vérification indépendante de la rev6h : conforme avec réserves ; D136-D163 (#2790-#2804) ;
                                passe rev6i (12 Déc. 2026) : instances nommées, {Guess} à deux sorties (prouver ou réfuter),
                                {Dunn} en binaire réfléchi, ré-entrance stricte, portée des noms courts, @+n-n ; BROUILLON-rev6i.
                                Vérification indépendante de la rev6i (#2807) : conforme avec réserves ; D164-D168 (#2805-#2810) ;
                                passe rev6j (12 Déc. 2026) : sorties de {Dunn} NonTenu, NonEtabli, Incertain, Tenu ; Technicien (2) ;
                                vocabulaire intuitionniste (non tenu), @PariRefute ; {Guess} = Fork sans Sync (Goto) ; Call et Return implicite ; BROUILLON-rev6j.
                                Vérification indépendante de la rev6j : conforme avec réserves ; D169-D179 (#2811-#2819) ;
                                passe rev6k (12 Déc. 2026) : barrière d'évaluation, cas 11 de {Guess} en erreur d'exécution,
                                dépliage en binaire réfléchi, Frustration = acquisition (Phoenix, Web direct ou via LIA, HumanQuery) ; BROUILLON-rev6k.
                                Vérification indépendante de la rev6k : conforme avec réserves ; D180-D186 (#2820-#2828) ;
                                passe rev6l (12 Déc. 2026) : acquisition (voies rapide et lente, banc = {Dunn}, 8 itérations),
                                commentaire par Trim, repli de {Guess} = @PariNonEtabli ; BROUILLON-rev6l.
                                Vérification indépendante de la rev6l : conforme avec réserves ; D187-D194 (#2829-#2832) ;
                                passe rev6m (12 Déc. 2026) : {Within} = Fork Dedans/Dehors (frontière = 11, 00 non établi),
                                gravure, compteur partagé, {Dunn} inclus non récursif, Workers, Trim de tête ; BROUILLON-rev6m.
                                D195-D205 (#2834-#2859) ; passe rev6n (12 Déc. 2026) : chaîne Search, Get, Filter, Crawl,
                                Extract, Validate, HumanQuery, Memorize ; Agent LIA = voie courte ; gravure dans la Base Phoenix de l'Agent ; 00 de {Within} = erreur au Run si le critère est décidable ;
                                Worker = Paragraphe du Manifeste ; [Pipeline] = Main ; réserves R10 à R15 de la rev6m ;
                                BROUILLON-rev6n.
                                D206-D208 (#2864-#2866) ; passe rev6o (12 Déc. 2026) : {Dunn} NonEtabli 00, Refute 01 ;
                                Workers en [Main.Workers.Nom] ; 00 de {Within} non décidable = Fallback ; réserves R16 à R21 de la rev6n ;
                                lisibilité (test Conti) ; BROUILLON-rev6o.
                                Vérification indépendante de la rev6o (#2875) : conforme avec réserves R22 à R27 ;
                                D209-D220 (#2871-#2888) ; gel de la v1.0.1 (D210) ; passe rev6p (12 Déc. 2026) : ordre des bits,
                                marqueurs tranchés (règle, v1.0.2 ou hors spec), Main = Chapitre ([Main.Pipeline]),
                                jamais consommé = erreur, déclaration implicite des noms courts ; BROUILLON-rev6p.
                                Vérification indépendante de la rev6p : réserves R28 à R39 ; D221-D284 (13-14 Déc. 2026) ;
                                passe Rev6Finale : points ouverts tranchés, sections système sous Main, opérateurs de relation
                                sans crochets (axes C, I, R), budget en instructions, Check discret / sémantique, Linéaire ;
                                vérifications indépendantes de la Rev6Finale (conforme), revue adversariale ; Rev6Finale.
                                Dépôt e-Soleau INPI DSO2026050649 (14 Déc. 2026) ; publication Zenodo (15 Déc. 2026).
LIA-Code v1.0.2 (24 Déc. 2026)  Logique intuitionniste déclarée ; forme d'appel {Construct}( Énoncés : Issues ) ;
                                Variable, Constante, WORM ; export: réservé aux Constructs ; Outils [Tool.Nom] et
                                Manifeste d'Outil ; pas de Far Call ; Fork local, propositions traitées au Sync ;
                                critère de Check discret en contrainte ; 19 brouillons, trois relectures hostiles.
```

> **Note rétroactive (correction de catégorie, v0.9.1).** Le PUID, identité cryptographique de l'exécutant, **produite par `Code()`** (§3.2, §5.1), a été compté à tort comme primitif structurel (le « 24ᵉ élément ») de v0.6.1 à v0.9.0. C'est un **attribut du Globule**, non un élément du lexique : il n'apparaît dans aucune équation et n'est manipulé par aucune règle de réduction.
>
> Il est retiré du lexique en v0.9.1 et requalifié. En conséquence, le compte réel de primitifs sur la période v0.6.1→v0.9.0 était **23**, non 24 ; v0.9.1 = 23 + `[~]` + `[^]` = **25**. La v0.5.0 (22 éléments) n'est pas affectée : le PUID n'y figurait pas encore.

### 13.2 Ce qui survit de v0.3
Le modèle DCIA (affiné en v2), le concept de Globule, la fractalité, la récursion via spawn (devenue Fork/Sync), la dualité Actions Binaires / Actions LIACode.

### 13.3 Citations Fondatrices
- « La rotation d'un possible dans l'espace mental pour voir s'il peut devenir probable. »
- « Comme un .INI qui pilote un moteur générique : l'intelligence est dans le fichier. »
- « La pensée se déploie. »

### 13.4 Chronologies, datations et homonymes retirés du corps

Texte retiré du corps normatif (§1 à §12, Annexe C) en application de D71 (Phoenix #2652, consigne 8bis (c) du cahier), recopié ici sans modification. La provenance est permise dans cette section.

**Note de cardinalité du §3 (texte de la rev1).**

> *Note de cardinalité : v0.5.0 = 22 éléments. Passage à 24 (v0.6.1), dont le PUID, compté à tort comme structurel (voir §13). Sync[op] (v0.7.0), Verbe[op] (v0.8.0), {Doubt} méta (v0.9.0) : cardinalité primitive inchangée. v0.9.1 : ajout des deux opérateurs de relation `[~]`/`[^]` (preuve d'irréductibilité P1, §7.5) ET retrait du PUID du lexique (requalifié attribut du Globule, §5.1).
>
> Le compte réel de primitifs passe de 23 à 25. Tout passage de cardinalité est un ajout prouvé ou une correction de catégorie, jamais une extension de confort.*

**Note rétroactive du §12.5 (texte de la rev1).**

> **12.5** Comptage du lexique., RÉSOLU (mis à jour v0.9.1 : **25 éléments**, §3.7). *Note rétroactive : les versions v0.6.1 à v0.9.0 annonçaient « 24 éléments » en comptant le PUID parmi les structurels. Le PUID est l'identité de l'exécutant produite par `Code()` (§5.1), un attribut, non un élément du lexique. Le compte réel de primitifs était donc **23**, non 24. v0.9.1 corrige (retrait PUID) et ajoute `[~]`/`[^]` : 23 → 25.*

**Annexe B, en-tête et premier paragraphe (texte de la rev1 ; l'Annexe B entière figure dans les Annexes historiques).**

> « Annexe B, Grammaire A4/A5 : de v0.9.7 (ouvert) à v0.9.8 (clos) »
>
> v0.9.7 était une version de **consolidation des décisions**, **pas** la fermeture de la grammaire. **v0.9.8 ferme la grammaire (A4) et la sémantique opérationnelle (A5).** État des points auparavant ouverts :

**Datations d'antériorité (texte de la rev2).**

- §10bis.8 : **Datation (honnêteté forensique).** La forme **paramétrée** `{Doubt}(argument)` est **antérieure** (**~02/06/2026**, conversation Opus n°21) ; l'**encodage binaire** `0b<…>` des masques `Digg`/`Fly` est une **création du 12/06/2026**. Les deux dates sont consignées, sans antidater l'encodage.
- §10bis.11, colonne « Datation » du catalogue des macros : `{Doubt}` thermique : paramétré ~02/06 ; binaire 12/06/2026 · `{Doubt}` relationnel : v0.9.6 ; relocalisation v0.9.8 · `{Guess}` : v0.9.6 · `{Dunn}` : 06/11/2026 ; Surprise 30/11/2026 ; Frustration 08/12/2026.
- §10bis.13 : **Datation.** Forme datée du 06/11/2026. Ligne au catalogue §10bis.11. Réserve de nom (Opus) : choix de Yoda.
- §12.18 : Datation : paramétrée ~02/06, encodage binaire 12/06.

**Homonymes historiques D3/D4 de la v0.9.6 (texte de la rev1).** Les décisions D3 et D4 de la v0.9.6 (chapitre MACROS) sont sans rapport avec les décisions D3 et D4 du cahier v1.0.1 (production `dunn_macro`).

- §10bis, encadré d'ouverture : **Chapitre dédié (v0.9.6, D3/D4).** Tout le matériel *macro* de LIA-Code est consolidé **ici, et nulle part ailleurs**. Le corps normatif (lexique §3, algèbre §7, exemples §9) ne porte que des **renvois** vers ce chapitre. « Macro » et « méta-instruction » sont désormais **synonymes** ; `{Doubt}` en est la macro canonique.
- §12.20 : Tout le matériel macro isolé au chapitre §10bis (D3). `{Doubt}` reclassée **méta → macro** (D4), avec définition-cadre P1-safe et **règle d'or** (Linéaire obligatoire). Réorganisation / clarification de catégorie, **pas** d'ajout de primitif (25). Frontière : aucun primitif (`[~]`/`[^]`, `!`) dans le chapitre MACROS. Phoenix : #2095-#2111.

### 13.5 Provenance de la v1.0.1

En-tête de la v1.0.1 déposée (Rev6Finale, sha256 28f8385eb770…), recopié sans modification. La ligne « Classification » est la mention de la v1.0.1 avant son dépôt ; elle a été remplacée à la publication : dépôt e-Soleau INPI DSO2026050649 du 14/12/2026, publication Zenodo sous licence CC BY 4.0, qui reste la licence de la v1.0.1.

**LIA, Information Services**
**Version 1.0.1, Rev6Finale du 13 décembre 2026** (base : v1.0.0 scellée, juillet 2026, sha256 0a5178fae497…)
**Classification : Confidentiel. v1.0.0 : dépôt eSoleau INPI. v1.0.1 : non déposé ; aucun dépôt (eSoleau, Zenodo, Zone Immutable) sans ordre explicite de Yoda, après levée des bloquants (D44).**
**Blocs Phoenix : #310-402 (v0.6.1), #697-737 (v0.7.0), #742-813 (v0.8.0), #1280+ (v0.8.1), #1846-#1847-#1866 (v0.8.2), #1901+ (v0.9.0), #1971-#1973 (v0.9.1, opérateurs de relation [~]/[^]), #1978 (v0.9.2, Axiome O, clôture P1-construction), #1983 (v0.9.3, Reframe récursif ×1, balayage Turn/Rotate, renommage), #1992 (v0.9.4, op_relation préfixe, verbes Préciser/Généraliser, {Doubt} ancré, Fork≠balayage), #2033 (v0.9.5, §7.5 Motivation : [~]/[^] = deux extrema d'un seul champ, fait de type), #2095-#2111 (v0.9.6, critère unificateur du doute §7.7, typage `!` #2097 + R-5 réfuté, chapitre MACROS §10bis : masque thermique R-9, doute relationnel mesure-puis-action R-12 corrigé #2110/#2111, macro `{Guess}` #2108/#2109, frontière primitifs #2104/#2105), #2486-#2498 (v0.9.7 DRAFT, consolidation A1/A2/A3 : renommage type-espaces B(n)/E/S, Fork singleton interdit, Check-verdict, [Doubt] positionnel, masque bornes [2,8], axe relationnel déclaré, Reframe @0 interdit, spectre thermique discret 7 niveaux, retrait du codon §7.4, Axiome O barrière de codomaine), #2499-#2508 (v0.9.8 DRAFT, clôture grammaire A4 et sémantique A5 : 3 îlots EBNF branchés via etape/modificateur/programme, macros dérivables, axe déclaré F17, liaison de coordonnée `_` F10, formes limites F8, Verbe[op] dérivable §12.12, réduction de famille F11, `}[*]` déterministe F12, comparaison order-sur-E F21 ; sections dérivées : système de types, conditionnel émergent, Stay=Reframe(R=0), frugalité d'exécution ; audit Fable 21/21), #2512-#2517 (v1.0.0 : clôture C1 clés nues + notation Stay/R=0 + §6.4 transmission S(k)->E(k+1) et molette), audit Fable adversarial v1.0.0 = GO (0 bloquant ; sérieux F1/F2/F5/F7 intégrés et vérifiés source) ; grammaire re-certifiée close (94 NT, 0 orphelin, 0 inatteignable) ; version SCELLÉE. v1.0.1 : #2587-#2591 (décisions du 08/11/2026), #2593-#2598 (décisions du 09/11), #2600-#2610 (10/11 : décisions D55-D64, cahier, grammaire, vérificateur, convertisseur, manifeste de rédaction) ; règle de gel #2612 ; #2614-#2618 (10/11 : décisions D65-D69) ; #2644, #2647, #2648, #2650-#2658 (28/11 : constat et correctif d'antériorité `X = Y`, D70, passe D70, vérification de la rev2, D71, passe rev3, vérification de la rev3, D72-D73, D74, manifeste de la passe rev4) ; #2659-#2662 (28/11 : remise rev4, vérification de la rev4, D75-D76, D77-D78 et manifeste de la passe rev5) ; #2703 (08/12 : amendement {Dunn}, D79-D83 validées le 09/12) ; #2726-#2758 (09-10/12 : remise rev5, D84-D86, D89-D98, vérification indépendante de la rev5, manifeste de la passe rev6) ; #2759-#2765 (10-11/12 : remise rev6, vérification indépendante de la rev6, D99-D106, D107-D112, manifeste de la passe rev6d) ; #2766-#2771 (11/12 : remise rev6d, D114-D117, remise rev6e, D118, vérification indépendante de la rev6f, D119-D120) ; #2772 (11/12 : D121, périmètre de la passe suivante) ; #2778-#2786 (11-12/12 : D122-D134, orientation `{Within}` et points ouverts, Symphony) ; #2787 (12/12 : D135) ; #2790-#2804 (12/12 : D136-D163, réponses de Yoda à la vérification indépendante de la rev6h) ; #2805-#2810 (12/12 : D164-D168, vérification de la rev6i #2807) ; #2811-#2819 (12/12 : D169-D179, vérification de la rev6j) ; #2820-#2828 (12/12 : D180-D186, vérification de la rev6k) ; #2829-#2832 (12/12 : D187-D194, vérification de la rev6l) ; #2834-#2859 (12/12 : D195-D205, vérification de la rev6m) ; #2861-#2866 (12/12 : D206-D208, vérification de la rev6n) ; #2871-#2888 (12/12 : D209-D220, vérification de la rev6o) ; #2931-#3035 (13-14/12 : D221-D284, passe Rev6Finale et ses vérifications indépendantes) ; NON certifiée ; Rev6Finale vérifiée en indépendant (conforme)**

> **Statut de la v1.0.1 (Rev6Finale, 14/12/2026).** Passe définitive : tous les points encore ouverts de la rev6p (liste v1.0.2, réserves R28 à R39 de sa vérification indépendante) ont été tranchés par Yoda le 13/12/2026 (D221 à D269), plus la définition de la Transaction (D270) l'écriture du `{Doubt}` relationnel (D271, D272) le budget en instructions (D273, D278), le Rôle comme 4e axe du Shump- (D274-D276), le Check sémantique en assertion (D277) la Singularité de continuation (D279), le choix discret / sémantique du Check (D280), la consommation par un Check sémantique (D281) la notation de lecture `[Globale]$Nom` (D282) la forme discrète de la Linéaire de `{Within}` laissée au CookBook du compilateur (D283), la Linéaire (D284) et les réponses à la revue adversariale (D285-D288 : Checks sémantiques de `{Guess}`, locale en lecture seule, règle de réduction de l'aiguillage, budget libre ; D1 reste une borne de terminaison, D289) ; le texte ne porte plus de marqueur `[NON VALIDÉ]`, `[OUVERT]`, `[À CONFIRMER]`, `[À DÉCIDER]` ni `[À INSTRUIRE]`.
>
> Brouillons antérieurs vérifiés en indépendant jusqu'à la rev6p (conforme avec réserves R28 à R39) ; la Rev6Finale a été vérifiée par une instance distincte du rédacteur (conforme). Rédigé par CoWork (Opus) jusqu'à la rev5, par Claude (Opus) pour la rev6, par CoWork (Opus) pour les rev6d à rev6g et par Claude (Opus, rôle CoWork) pour les rev6h à la Rev6Finale, d'après le cahier des décisions v1.0.1 (`CAHIER-Decisions-LIA-Code-v1.0.1.md`, état du 13/12/2026, D289 et les mises à jour de D276 et D284, sha256 ce9e72127dd8…), qui fait foi pour la rédaction.
>
> Seules les entrées **DÉCIDÉ** et **ERRATUM** du cahier sont rédigées ; leur statut figure dans la table §0, pas dans le corps. Le texte v1.0.0 non touché est repris sans modification, avec sa numérotation ; les ajouts portent un numéro nouveau, bis ou ter.
>
> Provenance (décisions, blocs Phoenix, dates) : table §0 et §13 seulement. Journaux des passes : `JOURNAL-Redaction-v1.0.1.md`, `JOURNAL-Nettoyage-D70.md`, `JOURNAL-MiseAJour-rev3.md` à `JOURNAL-MiseAJour-rev6p.md`, `JOURNAL-MiseAJour-Rev6Finale.md`.
>
> Exemples extraits : `Exemples-Rev6Finale\` (passés au vérificateur de la Rev6Finale) et les dossiers `Exemples-…` des révisions antérieures. Les témoins restent dans un cahier d'exemples séparé (`Scratch\Temoins-v1.0.1\`, `Scratch\Conversion-v1.0.1\`).

### 13.6 Changements v1.0.1 (ancien §0)

Table du §0 de la v1.0.1 déposée, recopiée sans modification ; les numéros de section qu'elle cite sont ceux de la v1.0.1.

Une ligne par entrée **DÉCIDÉ** ou **ERRATUM** du cahier des décisions v1.0.1. Sources : `D#n` = décision n (blocs Phoenix entre parenthèses) ; `08/11` = décisions du 08/11/2026 (blocs #2587-#2591). Les entrées NON VALIDÉ, OUVERT et À CONFIRMER ne figurent pas ici ; elles sont marquées dans le texte. Les productions EBNF de la v1.0.1 sont au §4 ; les règles statiques au §4.7.

| # | Changement | Section | Source | Statut |
|---|---|---|---|---|
| 1 | v1.0.1 = ajout pour complétude à la v1.0.0 scellée ; dépôt après levée des bloquants, sans urgence | §1bis | 08/11 (#2587-#2591) ; D44 (#2597) | DÉCIDÉ |
| 2 | Une seule version déclarée par manifeste, couvrant le couple langage + organisation du Composeur ; sémantique de la version déclarée (non-rétroactivité F32a) | §1bis | D42, D43 (#2596) | DÉCIDÉ |
| 3 | Clé `lia: "1.0.1"` ; `version:` reste la version du manifeste ; clé réservée, valeur chaîne | §1bis, §4.1 | D61 (#2605) | DÉCIDÉ |
| 4 | Conversion explicite des manifestes v1.0.0 en v1.0.1, sans changement de sens silencieux | §1bis | D62 (#2606) | DÉCIDÉ |
| 5 | Manifeste en Zone Immutable non modifiable ; sa conversion produit un nouveau manifeste | §1bis | D63 (#2607) | DÉCIDÉ |
| 6 | Manifeste sans version rejeté ; `lia:` obligatoire ; v1.0.0 admis seulement comme source du convertisseur | §1bis | D64 (#2608) | DÉCIDÉ |
| 7 | Aucun primitif ne porte de contrôle implicite ; tout doute, toute captation s'écrit | §2bis | 08/11 (#2587-#2591) | DÉCIDÉ |
| 8 | La spec porte les propriétés observables ; le compilateur porte les mécanismes | §2bis, §15bis | 08/11 (#2587-#2591) | DÉCIDÉ |
| 9 | Relèvent du compilateur : piles et transactions ; labels et Jumps ; autorisation IA d'écrire des paragraphes d'un enfant ; résolution des chemins de labels ; labels implicites à l'ouverture des groupements | §2bis, §15bis | 08/11 (#2587-#2591) ; D21, D28, D52, D57 (#2593, #2594, #2598, #2601) | DÉCIDÉ |
| 10 | Lisibilité humaine avant tout ; Digg et Fly en toutes lettres | §2bis, §4.2 | D55 (#2601) | DÉCIDÉ |
| 11 | OnFinalize et tous les On… relèvent d'EDM | §2bis, §15 | D8 (#2593) | DÉCIDÉ |
| 12 | Logique intuitionniste ; budget thermique D1 partagé entre toutes les entrées | §2bis, §5.6 | 08/11 23:06 (#2587-#2591) | DÉCIDÉ |
| 13 | Rejouabilité (P0) : le manifeste contient aussi les messages de l'IA ; verdicts récupérables | §2bis | D35 (#2596) | DÉCIDÉ |
| 14 | PUID attribut hors lexique ; compte de primitifs : 25 | §2bis, §3.7 | D49 (#2597) | DÉCIDÉ |
| 15 | `@I` : trois formes (nu, `@I{C…}`, `@I{D::C…}`) ; 1 à 8 cibles ; 1 cible = saut simple, 2 à 8 = Fork ; suite traitée dans le cadre appelant | §3.1 | 08/11 (#2587-#2591) ; Q4 | DÉCIDÉ |
| 16 | `@` désigne une destination (`@I` = destination Savant Fou) | §3.1 | D11 (#2593) | DÉCIDÉ |
| 17 | Compute = commande du compilateur (vérifier, compiler) ; Go = lancer l'exécution (R9, R10) | §3.2, §5.2 | O-7 (bloc non précisé au cahier) | ERRATUM |
| 18 | `Check` n'accepte aucun modificateur ; `Check("c") << D<0` non dérivable | §3.2 | D37 (#2596) | DÉCIDÉ ; exemple réécrit avec le Check binaire (D132, ligne 139) ; contrôlé aussi en dernière étape du `[Pipeline]` (D136, ligne 147) |
| 19 | Labels et Jumps ne sont pas des primitives ; {Dunn} est un Construct ; compte 25 (conséquence) | §3.7 | D21 (#2593) ; §10bis.13 | DÉCIDÉ (conséquence) |
| 20 | `domaines` et `contextes` qualifiés ; contexte non qualifié = Domaine appelant ; rétrocompatible | §4.1 | Q5, 08/11 20:55 (#2587-#2591) | DÉCIDÉ |
| 21 | Section `[Globales]` | §4.1, §5.11 | D45 (#2597) | DÉCIDÉ |
| 22 | Type `texte` des globales | §4.1 | D60 (#2604) | DÉCIDÉ |
| 23 | Sections de raisonnement .INI `[Chapitre]`, `[Chapitre.Paragraphe]`, séparateur `.` | §4.1 | D25, D26, D28 (#2594) | DÉCIDÉ |
| 24 | `export: [...]` dans la section du paragraphe | §4.1, §5.11 | D46 (#2597) | DÉCIDÉ |
| 25 | Retrait de `chapitre_section`, `ref_chapitre` (`Chapitre::Nom`) et du mot réservé `Chapitre` | §4.1 | D24 (#2594) | DÉCIDÉ |
| 26 | Label = chaîne `"@…"` en position d'étape (1 à 3 niveaux) ; chaîne sans `@` = erreur statique | §4.2 | D10, D11, D28, D29 (#2593, #2594, #2595) | DÉCIDÉ ; forme chaîne remplacée par D122 (ligne 132) |
| 27 | Production `dunn_construct` | §4.2, §10bis.13 | D3, D4 (#2593) | DÉCIDÉ |
| 28 | Formes lisibles `<< Digg[constat]`, `<< Fly[constat]`, `Digg("@P")`, `Fly("@P")`, Constructs avec Linéaire affichée | §4.2, §5.8 | D55, D56, D57 (#2601) | DÉCIDÉ ; `Digg(@P)`, `Fly(@P)` par D122 (ligne 132) |
| 29 | `{ }` seul groupement de raisonnement ; `( )` groupement d'expressions ; `((… >> …) << D<0)` non dérivable | §4.2 | D57 (#2601) | DÉCIDÉ |
| 30 | `::` réservé à Domaine::Contexte ; `.` sépare les niveaux d'un chemin ; `identifiant` ASCII strict | §4.6 | D28 (#2594) | DÉCIDÉ ; `::` sépare aussi le Livre du chemin (D111, ligne 143) |
| 31 | Commentaire = ligne dont le premier caractère non blanc est `#` ; pas de commentaire en fin de commande ; retrait de `doubt_comment` et `text_to_eol` | §4.6, §10bis.2 | O-3, 08/11 20:57-20:59 (#2587-#2591) | DÉCIDÉ ; remplacée par D66, D69 ; règle reformulée par D182 (ligne 192) |
| 32 | Fork de 2 à 8 branches ; `max_branches` ≤ 8 | §4.7, §10.2 | O-8 (08/11) | ERRATUM |
| 33 | `@I{…}` : 1 à 8 cibles ; `@I` ne termine jamais une équation ; `{Guess}` falsifiable après `@I` (règles D2, D4 du vérificateur) | §4.7 | 08/11 (#2587-#2591) | DÉCIDÉ |
| 34 | Q5 : `domaines` déclaré ; Domaines de `D::C` dans `domaines` ; cibles de `@I{…}` dans `contextes` | §4.7 | 08/11 (#2587-#2591) | DÉCIDÉ |
| 35 | Aiguillage après Check : exclusif, 3 ou 4 voies | §4.7, §5.5 | 08/11 23:06-23:12 (#2587-#2591) | DÉCIDÉ ; voies multiples reprises par `{Within}` (D134, ligne 141) ; Linéaire en Fork de deux Checks (D194, ligne 204) |
| 36 | Pas de Sync `[op]` sur un aiguillage exclusif | §4.7, §5.5 | D1 (#2593) | DÉCIDÉ |
| 37 | Check explicite avant tout aiguillage ; `W4` n'est pas un Check implicite | §4.7, §5.5 | D2 (#2593) | DÉCIDÉ |
| 38 | Label de forme `@…`, au plus 3 niveaux | §4.7 | D11, D29 (#2593, #2595) | DÉCIDÉ ; profondeur des sections portée à 8 (D109, ligne 142) ; profondeur des labels : À DÉCIDER (§4.7) |
| 39 | Tout label du Livre a sa section, sinon le Livre est refusé | §4.7, §5.9 | D14 (#2593) | DÉCIDÉ |
| 40 | Far Jump vers un autre Livre : validé sous réserve, contrôlé au Compute de l'enfant | §4.7, §5.9 | D15 (#2593) | DÉCIDÉ |
| 41 | Même globale déclarée de façon identique dans tout le Working Set | §4.7, §5.11 | D50 (#2597) | DÉCIDÉ |
| 42 | Chaîne de `Digg("…")` / `Fly("…")` contrôlée comme un label | §4.7 | D55, D56, D57 (#2601) | DÉCIDÉ ; argument écrit en label sans guillemets (D122, ligne 132) |
| 43 | Clé `lia` réservée (valeur chaîne) | §4.7 | D61 (#2605) | DÉCIDÉ |
| 44 | Clé `lia` obligatoire ; manifeste sans `lia:` rejeté (contrôle statique) | §4.7 | D64 (#2608) | DÉCIDÉ |
| 45 | R8 réécrit : TENU / CASSÉ ; CASSÉ non capté arrête seulement le pipeline qui le contient ; à la racine « non établi » ; captation par aiguillage B1-B4 et {Dunn} | §5.2 | D40, D41 (#2596) | DÉCIDÉ ; R8 avec le Check binaire : À DÉCIDER (§5.2) ; CASSÉ se lit « non tenu » (D166, ligne 176) |
| 46 | Handler `.on` retiré ; §5.4 devient un renvoi à EDM ; détection synchrone (`Divg`, `[~]`/`[^]`, Check) | §5.2, §5.4, §15 | D9 (#2593) | ERRATUM |
| 47 | Aiguillage : référence vers un point de continuation ; B1 TENU, B2 CASSÉ, B3 INCERTAIN détail (Digg), B4 INCERTAIN portée (Fly) ; Digg et Fly écrits dans la branche | §5.5 | 08/11 22:04-23:12 (#2587-#2591) | DÉCIDÉ ; présenté par `{Within}` et `{Dunn}` (D133, D134) ; B2 se lit NON TENU (D166, ligne 176) ; B3 et B4 = relances de la Surprise de `{Within}` (D187, ligne 197) |
| 48 | Critère détail / portée = travail du composeur (Claude Code) | §5.5, §15bis | D39 (#2596) | DÉCIDÉ |
| 49 | Terminaison : « non établi » après épuisement d'un `@I`, sans Go ; boucle fermée par `>> !` ou épuisement de D1 ; chaque Jump consomme D1 ; `!` seul ne garantit pas la terminaison | §5.6 | 08/11 (#2587-#2591) ; D23 (#2593) | DÉCIDÉ |
| 50 | « Non établi » laissé au cadre appelant ; aucune remontée automatique | §5.6 | D36 (#2596) | DÉCIDÉ |
| 51 | LIA-Code est ré-entrant | §5.6 | 08/11 22:08 (#2587-#2591) | DÉCIDÉ ; Livres compris, ré-entrance stricte (D142, D162 ; lignes 153, 172) |
| 52 | La chaîne qui suit `>>` est un label de continuation | §5.7 | D10 (#2593) | DÉCIDÉ ; le label s'écrit sans guillemets (D122, ligne 132) |
| 53 | Jump (`"@P"`), Long Jump (`"@C.P"`), Far Jump (`"@L.C.P"`) | §5.7 | D11, D28 (#2593, #2594) | DÉCIDÉ ; écritures `@P`, `@C.P`, `@L::C.P` (D122, D111 ; lignes 132, 143) |
| 54 | Jump simple : choix binaire sur condition discrète et décidable, même Contexte, équation principale ; jamais sur le verdict d'un Check | §5.7 | D30 (#2595) | DÉCIDÉ ; écrit par le Check binaire (D132, ligne 139) ; articulation : À DÉCIDER (§5.7) |
| 55 | Après un Flow : autre réflexion (globule), attracteur (`!`) ou point d'Attention (A) | §5.7 | D22 (#2593) | DÉCIDÉ |
| 56 | Position du label : dernière étape = Goto ; suivi de `>>` = Call avec retour au cadre appelant | §5.7 | D58 (#2602) | DÉCIDÉ |
| 57 | Remise en cause à chaque fermeture de groupement (constat : décision) ; `<< Digg[…]` / `<< Fly[…]` reviennent à l'ouverture ; chaque reprise consomme D1 | §5.8 | D56, D57 (#2601) | DÉCIDÉ |
| 58 | Chapitres : Contexte courant ; découpage sans enchaînement obligé ; chapitre = Globule ou Agent | §5.9 | D17 (#2593) ; 08/11 22:52, 22:19 | DÉCIDÉ |
| 59 | Changement de Livre = unique moyen de changer de Domaine ; `@I{D::C}` ouvre le non prévu, `"@Livre…"` mène au prévu | §5.9 | D17, D20 (#2593) | DÉCIDÉ ; écriture `@Livre::…` (D111, D122 ; lignes 132, 143) |
| 60 | Prévu / non prévu ; Jumps vers le prévu seulement ; seul `@I` ouvre le non prévu ; manques et non-consommés identifiés par le Composeur | §5.10 | D13, D16 (#2593) | DÉCIDÉ |
| 61 | Manifeste enfant : contient toujours Compute et Go ; parent attend ou poursuit avec OnFinalize (EDM) | §5.9 | D7 (#2593) | DÉCIDÉ |
| 62 | Enfant écrit dans la section visée ; section absente = Livre refusé | §5.9 | D10, D14 (#2593) | DÉCIDÉ |
| 63 | Enfant d'un Far Jump soumis aux contraintes, connaissance et contexte du parent | §5.9 | D12 (#2593) | DÉCIDÉ |
| 64 | Manifeste non validé jamais consigné actif dans l'ADN ; validé et testé, passe en Zone Immutable, `@` référençable | §5.9 | D15 (#2593) | DÉCIDÉ |
| 65 | L'enfant consomme le budget D1 partagé du Working Set | §5.9 | D53 (#2598) | DÉCIDÉ |
| 66 | Échec de l'enfant au Compute tracé pour correction (manifeste enfant, PUID, lieu) | §5.9 | D54 (#2598) | DÉCIDÉ |
| 67 | Working Set = lignée des PUID issue du Manifeste Maître ; globales rattachées ; PUID absent du code | §5.11 | D49 (#2597) | DÉCIDÉ |
| 68 | Globales partagées dans tout le Working Set | §5.11 | D48 (#2597) | DÉCIDÉ ; maintenu par D143 (ligne 154) ; Livre enfant appelé deux fois : D162 (ligne 172) |
| 69 | Mémoire locale d'un paragraphe vide à chaque entrée (modèle `SetLocal`) | §5.11 | D47 (#2597) | DÉCIDÉ ; SetLocal à chaque niveau (D143, D147 ; lignes 154, 157) |
| 70 | Globale modifiée seulement par l'export en sortie de paragraphe | §5.11 | D19, D46 (#2593, #2597) | DÉCIDÉ |
| 71 | Même nom = même globale ; déclarations identiques exigées | §5.11 | D50 (#2597) | DÉCIDÉ |
| 72 | Exports concurrents : Fork combiné à la Sync par l'opérateur écrit ; enfants asynchrones dans l'ordre d'arrivée, tracés avec le PUID | §5.11 | D51 (#2597) | DÉCIDÉ ; étendu aux données locales (D145, ligne 156) |
| 73 | Branche arrêtée : ne livre rien ; Sync sur les éléments existants ; `[-]` rend alors le vide | §7.6 | D40 (#2596) | DÉCIDÉ |
| 74 | Domaine ≠ Contexte ; le Domaine est un paramètre du manifeste, pas une coordonnée de E | §7.8 | O-6 (bloc non précisé au cahier) | ERRATUM |
| 75 | Forme littérale du switch non dérivable ; forme Fork dérivable | §7.9.2 | O-3 | ERRATUM |
| 76 | Échelons 1 à 3 dans le Domaine ; `@I` au-dessus ; rien au-dessus de `@I` | §7.9.4 | (bloc non précisé au cahier) | ERRATUM |
| 77 | T_max déclaré, 0,95 par défaut | §8.2 | 25/10, C15 | DÉCIDÉ |
| 78 | `@I` coup unique par branche ; 8 = largeur maximale (F21 dissous) | §8.4 | 08/11 (#2587-#2591) | DÉCIDÉ |
| 79 | §10.2 : `max_branches` ≤ 8 (exemple `max_branches: 100` corrigé) ; `domaines`, `contextes` qualifiés, `[Globales]`, `lia:` | §10.2 | O-8 | ERRATUM |
| 80 | Exemples : identifiants ASCII stricts | §10.2, §10bis | O-3 | ERRATUM |
| 81 | Commentaires de fin d'entrée `B(k)` sur ligne isolée ; `Réducteur`, `ε`, `τ` → `Reducteur`, `eps`, `tau` | §10bis.2, §10bis.7 | O-3 ; témoin `ex-10bis2-v101-corrige.lia` | ERRATUM |
| 82 | Masque : numérotation alignée sur `B(1)` à `B(n)` ; branche k ↔ bit k−1 (poids faible = B(1)) | §10bis.8 | D59 (#2603) | ERRATUM DÉCIDÉ |
| 83 | Masque : plage [2, 8] ; cas N > 8 sans objet (conséquence de O-8 ; statut implicite au cahier) | §10bis.8 | O-8 | ERRATUM (conséquence) |
| 84 | `{Guess}` : falsifiable après `@I` (D4) ; deux destinations écrites (F15) | §10bis.10 | D4 ; F15 | DÉCIDÉ ; forme et sorties remplacées par D124 (ligne 134), puis par D159 (ligne 169) |
| 85 | `@I{C1 : … : Cn}` Construct réductible si tous les Contextes sont prévus ; sinon primitif `@I` (ligne 121) | §10bis.12 | D16 (#2593) | DÉCIDÉ |
| 86 | {Dunn} : Construct, pas une primitive ; écriture contextuelle et sa Linéaire ; chaîne = argument du Construct | §10bis.13 | D3, D4, D29 (#2593, #2595) ; 08/11 | DÉCIDÉ |
| 87 | {Dunn} : couplage à l'aiguillage par masque 2 bits ; 11 = contradiction, remonte à P0 ; compte comme Check explicite ; Fork parallèle | §10bis.13 | D31 (#2595) | DÉCIDÉ ; amendée par D79 ; Fork de deux Checks (D133, ligne 140) |
| 88 | Voie B3+B4 : Fork parallèle avec doute thermique `{Doubt}(0b11) : [ Digg:0b01, Fly:0b10 ]` ; aiguillage exclusif | §10bis.13 | D32, D33 (#2595) | DÉCIDÉ |
| 89 | Opérateur `[op]` de la voie B3+B4 écrit par le rédacteur selon l'objectif | §10bis.13 | D38 (#2596) | DÉCIDÉ |
| 90 | Pour et Contre CASSÉ sans diagnostic → « non établi », sans relance | §10bis.13 | D34 (#2595) | DÉCIDÉ ; « double CASSÉ » se lit « double non tenu » (D166, ligne 176) |
| 91 | Renvoi EDM complété : OnFinalize et On… (D8) ; ancien §5.4 (D9) | §15 | D8, D9 (#2593) | DÉCIDÉ |
| 92 | Commentaire : `#` est le premier caractère de la ligne ; blancs en tête non admis, à supprimer (remplace « premier caractère non blanc » de la ligne 31) | §4.6 | D66 (#2615) | DÉCIDÉ ; même effet, formulation par D182 (ligne 192) |
| 93 | Blancs de tête d'une ligne de commentaire supprimés à la validation (normalisation, pas de rejet) | §4.6 | D69 (#2618) | DÉCIDÉ ; même effet, formulation par D182 (ligne 192) |
| 94 | `@I{C1 : … : Cn}` réductible : Linéaire = Fork des Contextes cités, puis verdict sur le commun et le distant des branches | §10bis.12 | D67 (#2616) | DÉCIDÉ |
| 95 | Écriture de la Linéaire de `@I{C1 : … : Cn}` : `[^]\|{ C1 : … : Cn }[-]` (`[^]` coordonnée de convergence, dans E ; `[-]` intersection des résultats, dans S) | §10bis.12 | D68 (#2617) | DÉCIDÉ ; remplacée par D72 |
| 96 | {Dunn} : position des bits du masque, Contre = bit 0 (poids faible), Pour = bit 1 ; codes inchangés (10 = Pour seul, 01 = Contre seul) | §10bis.13 | D65 (#2614) | DÉCIDÉ |
| 97 | Ambiguïté héritée `X = Y` de `constraint_atom` (comparaison à un seuil ou valeur d'énumération) ; portée : niveau discret seulement ; correction retenue : lecture par le type déclaré de `X` (D76, D77) | §4.5, §11.3 | cahier, ajout du 28/11/2026 ; Phoenix #2644 (constat), #2647 (correctif d'antériorité) | ERRATUM |
| 98 | Écriture de la Linéaire de `@I{C1 : … : Cn}` : `[^] Contexte \|{ C(C1) >> W : … : C(Cn) >> W }[-]`, où W est le Worker qui portait le `@I` ; chaque branche bascule dans son Contexte par `C(Ci)`, puis W raisonne ; aucune primitive nouvelle (amende la ligne 95) | §10bis.12 | D72 (#2656) | DÉCIDÉ |
| 99 | Domaine `Medecine` (`domain: "Medecine"`, `domaines: [Medecine]`) pour le manifeste de l'exemple de `@I{C1 : … : Cn}` | §10bis.12 | D73 (#2656) | DÉCIDÉ |
| 100 | Agrégat du Fork écrit `Sigma[op]` (ASCII) au lieu de `Σ[op]` ; production `fork_agg ::= 'Sigma' '[' op_compo ']'` ; textes v1.0.0 réécrits par le convertisseur | §4.6 ; EBNF `fork_agg` (§4.5) | D75 (#2661) | DÉCIDÉ |
| 101 | Lecture d'un atome `X = Y` / `X != Y` (Y identifiant) par le type déclaré de `X`, sans changement de grammaire : valeur d'énumération si `X` est `enum` et `Y` dans son domaine ; sinon seuil, `Y` variable déclarée | §4.5, §4.7 | D76 (#2661) | DÉCIDÉ |
| 102 | `Y` à la fois valeur d'énumération de `X` et variable déclarée : rejet (erreur de compilation) ; la règle de type couvre `=` et `!=` | §4.5, §4.7 | D77 (#2662) | DÉCIDÉ |
| 103 | {Dunn} : 11 = Surprise ; relance interne en Digg, puis en Fly, jugée sur l'évolution de l'évaluation ; remonte à P0 par `@Dunn.HumanQuery` seulement si l'évaluation reste constante aux deux (amende la ligne 87) | §10bis.13 | D79 (09/12 ; amendement #2703) | DÉCIDÉ ; sortie renommée `@Dunn.<Nom>.Incertain` (D164, ligne 174) |
| 104 | {Dunn} : quatre sorties câblées, désignées par le nom du label, ordre libre (ligne 118) ; préfixe `Dunn.` ; la Linéaire est le chapitre `[Dunn]` du manifeste, avec les paragraphes des quatre sorties (toujours écrits tous les quatre) et les paragraphes internes `[Dunn.Interne_…]` | §10bis.13 | D80 (09/12 ; amendement #2703) | DÉCIDÉ ; ordre : D98 (ligne 118), abrogée par D152 (ligne 162) ; nom d'instance (D137, ligne 148) |
| 105 | {Dunn} : 00 = Frustration ; chaque 00 incrémente un compteur de trace et consigne le manque nommé ; un dossier qui tombe en nommant son manque compte aussi ; le diagnostic du double CASSÉ (ligne 90) s'applique d'abord | §10bis.13 | D81 (09/12 ; amendement #2703) | DÉCIDÉ ; « double CASSÉ » se lit « double non tenu » (D166, ligne 176) ; voies d'acquisition (D174, ligne 184) |
| 106 | {Dunn} : trois voies de la Frustration : Fonction S disponible ; recherche d'outil (phase d'apprentissage seulement, intégration soumise à la Surveillance de l'Apprentissage) ; HumanQuery (savoir humain) | §10bis.13 | D82 (09/12 ; amendement #2703) | DÉCIDÉ ; amendée par D174 (ligne 184) : voies d'acquisition |
| 107 | Doctrine transverse : « La frustration est le moteur de l'Apprentissage et du Changement (Évolution). » ; le §10bis.13 y renvoie | §2bis, §10bis.13 | D83 (09/12 ; amendement #2703) | DÉCIDÉ |
| 108 | {Dunn} : le « non établi » du double CASSÉ (ligne 90) est la sortie `@Dunn.NonEtabli`, verdict de la Frustration (00), et non une terminaison distincte | §10bis.13 | D84 (09/12 ; #2731) | DÉCIDÉ ; sortie renommée `@Dunn.<Nom>.NonTenu` (D164, ligne 174) |
| 109 | Champ texte d'une déclaration (description d'une variable de `[Constraints]`) : texte libre ; la règle ASCII stricte vise les identifiants ; `Σ` y est admis | §1bis | D85 (09/12 ; #2733) | DÉCIDÉ |
| 110 | Parallèle Digg/Fly `\|{ X << D<0 : X << D>0 }[+]` ; `Digg` = `X << D<0`, `Fly` = `X << D>0` (reprises, pas de flux) ; pas thermique δ = 0,15 par défaut | §10bis.14 | D89 (10/12 ; #2746-#2754) | DÉCIDÉ |
| 111 | Constructs Digg/Fly séquentiels (non commutatifs) `X << D<0 >> X << D>0` et `X << D>0 >> X << D<0` ; parallèle : chaque branche ne fait qu'une reprise | §10bis.14 | D90 (10/12 ; #2746-#2754) | DÉCIDÉ |
| 112 | Échange des branches d'un Fork neutre pour `[+]`, `[-]`, `[/]` ; positionnel pour `[*]` (F12) et pour le masque de `{Dunn}` | §7.6, §10bis.14 | D91 (10/12 ; #2746-#2754) | DÉCIDÉ |
| 113 | Identité Creuser/Élever `\|{ X << D<0 >> X << D>0 : X << D>0 >> X << D<0 }[op]`, en linéaire sans groupement ou par labels ; lecture de `[-]`, `[/]`, `[+]`, `[*]` | §10bis.14 | D92 (10/12 ; #2746-#2754) | DÉCIDÉ |
| 114 | Dans un Fork fermé par un Sync, une branche-label vaut Call ; sans Sync, aiguillage (Goto) (précise la ligne Goto/Call, D58) | §5.7 | D93 (10/12 ; #2746-#2754) | DÉCIDÉ |
| 115 | Construct au lieu de Macro (majuscule) ; Construct = assemblage de primitives (D100) ; `{Doubt}`, `{Guess}`, `{Dunn}`, `@I{…}` réductible Constructs nommés ; « Pas de Construct sans Linéaire Complète » ; Check de la Surprise « l'évaluation a évolué » | §10bis, §10bis.13 | D94 (10/12 ; #2746-#2754) | DÉCIDÉ |
| 116 | {Dunn} : quatre sorties non câblées = erreur de vérification au Compute, avant le Go | §10bis.13 | D96 (10/12 ; #2756) | DÉCIDÉ ; noms des sorties : D164 (ligne 174) |
| 117 | Datation de `{Dunn}` complétée au §13.4, gardée telle quelle | §13.4 | D97 (10/12 ; #2756) | DÉCIDÉ |
| 118 | {Dunn} : sorties désignées par le nom du label (paragraphes du chapitre `[Dunn]`), ordre d'écriture libre, quatre sorties différentes ; masque relié à la sortie par le nom (amende l'ordre positionnel de la ligne 104) | §10bis.13 | D98 (10/12 ; #2758) | DÉCIDÉ ; abrogée par D152 (ligne 162) |
| 119 | {Dunn} : le « non établi » du double CASSÉ (ligne 108) reste écrit « sans relance du Fork » (ligne 90) ; seule « terminaison propre » est retirée | §10bis.13 | D99 (11/12 ; #2762) | DÉCIDÉ ; « double CASSÉ » se lit « double non tenu » (D166, ligne 176) |
| 120 | Une primitive n'est pas un Construct ; un Construct est un assemblage de primitives ; Fork, balayage, Reframe, Turn, Rotate seuls sont des primitives (« formes ») (précise la ligne 115) | §7.6, §8.4, §10bis.0 | D100 (11/12 ; #2762) | DÉCIDÉ |
| 121 | `@I{…}` est un Construct seulement quand il est réductible (tous les Contextes cibles prévus, Linéaire affichée) ; sinon, primitif `@I`, qui ouvre le non prévu | §5.10, §10bis.0, §10bis.12 | D101 (11/12 ; #2762) | DÉCIDÉ |
| 122 | Aucune contradiction dans le document : tout est aligné sur Construct, y compris la grammaire (non-terminaux de `{Guess}` et `{Dunn}` renommés), le vérificateur, la re-certification et les titres des points stabilisés | §4.2, §10bis.13, §12.20, §12.21, Annexe C | D102 (11/12 ; #2762) | DÉCIDÉ |
| 123 | Le terme « méta-instruction » disparaît : il n'y a que des primitives de raisonnement et des Constructs qui permettent de s'en servir | §3, §7.5, §10bis, §12.15 | D103 (11/12 ; #2762) | DÉCIDÉ |
| 124 | {Dunn} : dans la Linéaire, l'aiguillage interne reste positionnel (ordre du masque 10, 01, 11, 00) ; les sorties nommées (ligne 118) visent l'aiguillage de sortie écrit par le rédacteur | §10bis.13 | D104 (11/12 ; #2762) | DÉCIDÉ ; ordre du masque : binaire réfléchi (D152, ligne 162 ; NON VALIDÉ pour l'aiguillage interne, §10bis.13) |
| 125 | Aucun renvoi à l'éditeur dans la spec v1.0.1 (amende la ligne 116) | §10bis.13 | D105 (11/12 ; #2762) | DÉCIDÉ |
| 126 | {Dunn} : aiguillage des sorties nu ; préfixé par `{Doubt}` ou suivi d'un modificateur, il est refusé ; une sortie écrite en Long Jump vers le même Livre, avec le nom du Livre en tête (`@<Livre>::Dunn.X`, écriture de D111 et D122), est acceptée | §10bis.13 | D106 (11/12 ; #2762) | DÉCIDÉ |
| 127 | Échange des branches (ligne 112) : règle énoncée seule ; l'image des pommes est gardée à titre d'exemple, à l'extrême, attachée à `[/]`, et ne justifie pas la règle pour `[+]` et `[-]` | §10bis.14 | D108 (11/12 ; #2764) | DÉCIDÉ |
| 128 | Le Far Jump implique un changement de Livre ; un label écrit avec le nom du Livre courant (`@<Livre>::Chapitre.Paragraphe`, dont `@<Livre>::Dunn.X`, ligne 126 ; écriture de D111 et D122) reste un Long Jump | §5.7, §10bis.13 | D114 (11/12 ; #2767) | DÉCIDÉ |
| 129 | Accord au masculin : `{Guess}` est le « frère » de `{Doubt}` | §10bis.1, §10bis.10, §12.21 | D115 (11/12 ; #2767) | DÉCIDÉ |
| 130 | Noms des non-terminaux `guess_construct` et `dunn_construct` (ligne 122) | §4.2, Annexe C | D118 (11/12 ; #2769) | DÉCIDÉ |
| 131 | {Dunn} : l'aiguillage des sorties est nu : ni préfixe `{Doubt}`, ni relation `[~]`/`[^]`, ni Sync, ni modificateur (élargit la ligne 126) | §10bis.13 | D119 (11/12 ; #2771) | DÉCIDÉ |
| 132 | Label sans guillemets : `@Paragraphe`, `@Chapitre.Paragraphe`, `@Livre.Chapitre.Paragraphe` ; idem `Digg(@P)`, `Fly(@P)` (remplace la forme chaîne des lignes 26, 28, 42, 52, 53) | §4.2, §4.6, §5.7 | D122 (11/12 ; #2778-#2784) | DÉCIDÉ |
| 133 | Un même Construct peut apparaître plusieurs fois dans un Livre (rappel) | §10bis.0, §10bis.13 | D123 (11/12 ; #2778-#2784) | DÉCIDÉ |
| 134 | `{Guess}` s'écrit `{Guess}("Voici mon Pari" : @Tenu, @Casse, @Incertain)` : un pari, puis ses sorties, câblées dans le Construct ; `:` sépare le pari des sorties, `,` les sorties ; la virgule « Pari, Critère >> » disparaît | §3.5, §10bis.10, §10bis.11, §12.21 | D124 (11/12 ; #2778-#2784) | DÉCIDÉ ; forme remplacée par D159 (ligne 169) |
| 135 | Le pari est la variable `$Pari`, qui contient le texte du pari | §10bis.10 | D125, D127 (11/12 ; #2778-#2784) | DÉCIDÉ |
| 136 | Tout ce qui existe dans la grammaire ou est défini à la compilation n'est pas un label (verbes et mots-clés, Workers, Contextes, Domaines, variables) ; `@I` et `@C` ne sont jamais des labels | §4.6, §4.7 | D126 (11/12 ; #2778-#2784) | DÉCIDÉ |
| 137 | Toute variable s'écrit `$nom`, seuils compris (`Conf < $tau`) ; réalise en v1.0.1 l'orientation C-d du §4.5 | §3.1, §4.5, §4.6 | D128 (11/12 ; #2778-#2784) | DÉCIDÉ |
| 138 | Check sur variable ; chaque sortie est une action (Worker, `Digg(@P)`, `Fly(@P)`) ou un label ; dans le Check, `:` sépare les éléments, `,` les sorties d'une liste | §3.2, §4.2 | D129, D130, D131 (11/12 ; #2778-#2784) | DÉCIDÉ ; D129, D130 amendées par D132 |
| 139 | Check = IfTrue binaire `Check( $Variable : @Comparaison : @SiTenu )` ; `$Variable` valeur discrète ou chaîne sémantique ; `@Comparaison` porte le critère ; TENU : Goto vers `@SiTenu` ; sortie False : étape suivante | §3.2, §4.2, §5.2, §5.5, §5.7 | D132 (11/12 ; #2778-#2784) | DÉCIDÉ ; confirmée par D136 (ligne 147) |
| 140 | {Dunn} = Fork de deux Checks ; les deux bits forment le masque (10, 01, 11, 00) ; les voies multiples viennent du Fork de Checks, pas d'un Check seul | §5.5, §10bis.13 | D133 (11/12 ; #2778-#2784) | DÉCIDÉ ; codes en binaire réfléchi (D148, D152 ; lignes 158, 162) ; production du bit : À DÉCIDER (point 6) |
| 141 | Construct `{Within}( $Variable : @Comparaison : @Dedans, @Dehors, @Incertain )`, Linéaire par deux Checks binaires ; Linéaire de `{Guess}` par `{Within}` | §5.5, §10bis.10, §10bis.11, §10bis.15 | D134 (12/12 ; #2778-#2784) | DÉCIDÉ ; Linéaire de `{Guess}` remplacée par D159 (ligne 169) ; frontière = 11, Surprise (D187, ligne 197) ; 00 = non établi (D193, ligne 203) ; Linéaire en Fork de deux Checks (D194, ligne 204) |
| 142 | Sections en arbre `[A.B.C…]`, profondeur au plus 8 | §4.1, §4.7, §10bis.13 | D109 (11/12 ; bloc non précisé au cahier) | DÉCIDÉ |
| 143 | Far Jump `@Livre::Chapitre.Paragraphe` : `::` sépare le Livre du chemin, `.` les niveaux du chemin (amende l'écriture des lignes 30 et 53) | §4.6, §5.7 | D111 (11/12 ; bloc non précisé au cahier) | DÉCIDÉ |
| 144 | Write Once : un nom déjà défini dans les Constructs et les autres équations ne peut pas être redéfini ; une seconde définition est une erreur | §4.7, §5.7 | D112 (11/12 ; bloc non précisé au cahier) | DÉCIDÉ ; nom d'instance de Construct (D137, ligne 148) |
| 145 | Aiguillage nommé par verdict, sans opérateur de sortie, pour les sorties des Constructs seulement | §4.2, §10bis.13 | D113 (11/12 ; bloc non précisé au cahier) | DÉCIDÉ ; ordre libre gardé (D152, ligne 162) ; noms de verdict alignés sur D164 : NON VALIDÉ (§10bis.13) |
| 146 | Le nom du Livre, dans un label et dans un Far Jump, respecte strictement son écriture, casse comprise | §4.7, §5.7 | D135 (12/12 ; #2787) | DÉCIDÉ |
| 147 | Check : `Check( $Variable : @Comparaison : @SiTenu )`, la deuxième position est `@Comparaison` ; `Check(…) << D<0` reste refusé en dernière étape du `[Pipeline]`, où la grammaire le lirait comme contrainte du programme (D37) | §3.2, §4.7 | D136 (12/12 ; #2790) | DÉCIDÉ |
| 148 | Toute instance de Construct est nommée (`{Guess.Nom}`, `{Dunn.Nom}`, `{Within.Nom}`), même seule dans le Livre ; ses sections portent ce nom (`[Dunn.Achat.Etabli]`) | §4.2, §4.7, §10bis.0, §10bis.10, §10bis.13, §10bis.15 | D137 (12/12 ; #2790) | DÉCIDÉ |
| 149 | `{Guess}` à quatre sorties sur deux bits | §10bis.10 | D138 (12/12 ; #2790) | DÉCIDÉ ; lecture corrigée par D157, forme remplacée par D158 puis D159 (lignes 167 à 169) |
| 150 | Une branche de `{Dunn}` se lit NonTenu, NonEtabli, Incertain, Tenu ; en langage intuitionniste, pas de Not : « non tenu », « non établi », jamais « faux » ; la sortie False du Check se lit « non tenu » | §10bis.13 | D139 (12/12 ; #2790) | DÉCIDÉ ; codes par D148 (ligne 158) ; noms des sorties par D164 (ligne 174) |
| 151 | « … » dans une forme veut dire tous les paramètres, pas un trou | §10bis.0 | D140 (12/12 ; #2790) | DÉCIDÉ |
| 152 | Portée des noms courts (`@Label`, `$Variable`, `@Comparaison`) : le paragraphe qui les contient ; étanchéité entre Paragraphe, Construct et Chapitre ; une instance ne sort que par ses sorties câblées ; `[Constraints]` pour tout le Manifeste, `[Globales]` pour tous les Chapitres du Livre | §4.7, §5.7, §5.11 | D141 (12/12 ; #2790) | DÉCIDÉ |
| 153 | Les Livres eux-mêmes sont ré-entrants | §5.6, §5.11 | D142 (12/12 ; #2791) | DÉCIDÉ |
| 154 | Un seul mot, SetLocal, qui agit au niveau où il est émis (Livre, Chapitre, Paragraphe, Construct) ; SetChapitre et SetConstruct abandonnés ; D48 maintenu | §5.11 | D143 (12/12 ; #2791) | DÉCIDÉ |
| 155 | Visibilité descendante : donnée locale au Livre vue et modifiable par tout le Livre ; locale au Chapitre, par tout ce Chapitre et tous ses Constructs | §5.11 | D144 (12/12 ; #2791) | DÉCIDÉ |
| 156 | Écritures concurrentes sur une même donnée locale (de Livre ou de Chapitre) : règle de D51 | §5.11 | D145 (12/12 ; #2791) | DÉCIDÉ |
| 157 | SetLocal est un mot écrit dans le manifeste ; sa place détermine sa portée | §4.1, §5.11 | D147 (12/12 ; #2792) | DÉCIDÉ |
| 158 | Codes d'une branche de `{Dunn}` en binaire réfléchi : NonTenu 00, NonEtabli 01, Incertain 11, Tenu 10 | §10bis.13 | D148 (12/12 ; #2793) | DÉCIDÉ ; amendée par D206 (ligne 216) : NonEtabli 00, Refute 01 |
| 159 | Rester dans le langage intuitionniste ; états du masque : Surprise (11), Frustration (00) | §10bis.13 | D149 (12/12 ; #2794) | DÉCIDÉ |
| 160 | La Frustration fait naître le besoin de contexte ; la Surprise demande détail d'abord (`I-1+1`) ou hauteur de vue d'abord (`I+1-1`) | §10bis.13 | D150 (12/12 ; #2794) | DÉCIDÉ |
| 161 | Grammaire étendue : `@+n-n` dérivable ; l'ordre d'écriture devient l'ordre de passage (`@-n+n` détail d'abord, `@+n-n` hauteur d'abord) | §3.1, §4.2, §4.6, §5.2, §8.4 | D151 (12/12 ; #2794) | DÉCIDÉ ; amende R5b |
| 162 | Les sorties suivent toujours le binaire réfléchi 00, 01, 11, 10, quel que soit leur nom : ordre obligatoire pour les sorties positionnelles ; l'aiguillage nommé (D113) reste en ordre libre ; D98 abrogée | §10bis.13 | D152 (12/12 ; #2794) | DÉCIDÉ ; abroge D98 (ligne 118), amende D80 (ligne 104) |
| 163 | `@-2+2` rejoue la même hypothèse sur le spectre [I−2, I+2], par pas ΔT = 0,15, de deux deltas négatifs à deux deltas positifs : 4 arêtes à reparcourir | §5.2 | D153 (12/12 ; #2795) | DÉCIDÉ |
| 164 | Bornes [1, 7] du balayage d'Intention : les sept Intentions déjà écrites | §5.2, §8.2 | D154 (12/12 ; #2796) | DÉCIDÉ ; précisée par D156 (ligne 166) |
| 165 | Balayage hors bornes : ni erreur ni troncature ; le compilateur force le minimum à T = 0,05 et le maximum à T = 0,95 (7 paliers de 0,15) | §5.2, §8.2 | D155 (12/12 ; #2797) | DÉCIDÉ |
| 166 | Technicien est un rôle, placé à l'Intention 2 (Technique), pas le nom d'une Intention | §8.2, §8.3 | D156 (12/12 ; #2798) | DÉCIDÉ ; confirmée par D165 (ligne 175) |
| 167 | `{Guess}` a trois sorties et se réalise sans `{Dunn}` ; `@Comparaison` est un paramètre, pas une sortie | §10bis.10 | D157 (12/12 ; #2799) | DÉCIDÉ ; forme remplacée par D159 (ligne 169) |
| 168 | Forme de référence `{Guess.Nom}("pari" : @CriteresAcceptation : @PariIncertain, @PariCasse, @PariTenu)` ; `@CriteresAcceptation` porte les critères d'acceptation du pari | §10bis.10 | D158 (12/12 ; #2800) | DÉCIDÉ ; forme remplacée par D159 (ligne 169) |
| 169 | `{Guess.Nom}("pari" : @CriteresAcceptation : @PariCasse, @PariTenu)` : juste un Fork à écrire et à utiliser, deux Goto ; repli sur le label `@PariIncertain` qui suit la fin du Fork ; remplace, pour `{Guess}`, la Linéaire par `{Within}` | §4.2, §4.7, §10bis.10, §10bis.11, §12.21 | D159 (12/12 ; #2801) | DÉCIDÉ ; sortie de réfutation renommée `@PariRefute` (D166, ligne 176) ; Fork sans Sync, Goto (D167, ligne 177) |
| 170 | Les deux Checks de `{Guess}` : peut-on prouver ce qu'on affirme (`@PariTenu`), peut-on réfuter ce qu'on affirme (`@PariCasse`) ; ni l'un ni l'autre : `@PariIncertain` | §10bis.10 | D160 (12/12 ; #2802) | DÉCIDÉ ; `@PariRefute` (D166, ligne 176) |
| 171 | Un seul paragraphe `@CriteresAcceptation`, interrogé en preuve puis en réfutation (contre-exemple construit) ; si les deux aboutissent, ce sont les critères qu'il faut revoir | §10bis.10 | D161 (12/12 ; #2803) | DÉCIDÉ ; les deux à la fois : erreur d'exécution (D175, ligne 185) |
| 172 | Ré-entrance stricte : un Livre enfant appelé deux fois a, à chaque appel, ses propres `[Globales]` et ne rend au parent que ses `export:` | §5.11 | D162 (12/12 ; #2804) | DÉCIDÉ |
| 173 | Un palier saturé n'est parcouru qu'une fois : depuis T = 0,20, `@-2+2` fait 3 arêtes | §5.2 | D163 (12/12 ; #2804) | DÉCIDÉ |
| 174 | Les quatre sorties de `{Dunn.Nom}` portent les noms des lectures du masque, dans l'ordre du binaire réfléchi : `NonTenu` (00, Frustration), `NonEtabli` (01), `Incertain` (11, Surprise), `Tenu` (10) ; Etabli, Infirmé, HumanQuery ne sont plus des noms de sortie | §10bis.11, §10bis.13 | D164 (12/12 ; #2805) | DÉCIDÉ ; amendée par D206 (ligne 216) |
| 175 | Le rôle Technicien est à l'Intention 2 (Technique) ; l'alias Technician de la v1.0.0 à l'Intention 1 est remplacé | §8.3 | D165 (12/12 ; #2806) | DÉCIDÉ |
| 176 | Vocabulaire intuitionniste : CASSÉ disparaît du texte ; la sortie False du Check se lit « non tenu » (« non établi » à la racine) ; la sortie de la réfutation construite de `{Guess}` se nomme `@PariRefute` | §3.2, §5.2, §5.5, §7.9, §10bis.3, §10bis.10, §10bis.11, §10bis.12, §12 | D166 (12/12 ; #2808) | DÉCIDÉ ; les lignes du §0 gardent les formes d'origine des décisions ; Cassé, NonTenu et Ko : même sens (D169, ligne 179) |
| 177 | La Linéaire de `{Guess}` est un Fork sans Sync : chaque branche est un Goto ; la suite du Fork (`@PariIncertain`) n'est atteinte que si aucun Goto n'est parti ; si la preuve et la réfutation tiennent toutes deux, aucun Goto ne part | §5.7, §10bis.10 | D167 (12/12 ; #2809) | DÉCIDÉ ; barrière d'évaluation (D172, ligne 182) ; ordre de Gray (D173, ligne 183) ; cas 11 : erreur d'exécution (D175, ligne 185) |
| 178 | Fork fermé par un Sync : les branches sont des Calls ; le Sync opère sur le contenu que chaque Call rapporte au retour ; Return implicite en fin du paragraphe appelé | §5.7 | D168 (12/12 ; #2810) | DÉCIDÉ |
| 179 | Cassé, NonTenu et Ko ont le même sens : la sortie False du Check, qui se lit « non tenu » ; dans `{Guess}`, `@PariRefute` reste distinct de « non tenu » (réfutation construite) | §5.2, §10bis.10 | D169 (12/12 ; #2811) | DÉCIDÉ |
| 180 | `{Guess}` est un aiguillage à deux voies (le pari tient : `@PariTenu` ; il est réfuté : `@PariRefute`) avec un repli pour la troisième ; manifestes à l'ancienne forme : TENU vers `@PariTenu`, CASSÉ vers `@PariRefute` | §10bis.10 | D170 (12/12 ; #2812) | DÉCIDÉ ; cas 11 : erreur d'exécution (D175, ligne 185) |
| 181 | Choix d'auteur de la réécriture des 8 manifestes à l'ancienne forme de `{Guess}` acceptés | témoins (hors texte) | D171 (12/12 ; #2813) | DÉCIDÉ |
| 182 | Barrière d'évaluation : dans l'aiguillage à trois voies d'un Check, les deux Checks sont évalués avant qu'un Goto parte ; règle propre à cet aiguillage | §5.7, §10bis.10 | D172 (12/12 ; #2814) | DÉCIDÉ |
| 183 | La Linéaire de `{Guess}` écrit ses Checks dans l'ordre du binaire réfléchi : réfutation, puis preuve | §10bis.10, §10bis.11, §12 | D173 (12/12 ; #2814) | DÉCIDÉ |
| 184 | La Frustration est un manque de connaissance, donc une acquisition : Phoenix d'abord ; puis, en mode apprentissage, Web suivi d'une HumanQuery ; sinon HumanQuery | §10bis.11, §10bis.13 | D174 (12/12 ; #2814) | DÉCIDÉ ; voie Web selon le mode (D177, ligne 187) ; but, chaîne et jugement de l'acquisition (D180, D181, D183, D184, D185 ; lignes 190 à 195) |
| 185 | Cas 11 d'un aiguillage à trois voies (les deux Checks tiennent) : erreur d'exécution ; le repli `@PariIncertain` ne reçoit que 00 | §4.7, §5.2, §5.7, §10bis.10 | D175 (12/12 ; #2815) | DÉCIDÉ ; repli renommé `@PariNonEtabli` (D186, ligne 196) ; vaut pour `{Guess}` seul ; le 11 de `{Within}` est la Surprise (D201, ligne 211) |
| 186 | `{Guess}` ne consomme pas la Surprise : un Construct qui la consomme est un `{Dunn}` | §10bis.10 | D176 (12/12 ; #2816) | DÉCIDÉ |
| 187 | Voie Web de la Frustration selon le mode : directe en Mode Apprentissage ; en Mode Run, au travers de LIA, sur permission (plus de budget), réponses filtrées par LIA sur un critère de pertinence | §10bis.11 | D177 (12/12 ; #2817) | DÉCIDÉ ; critère du filtre : À DÉCIDER ; déroulé de la voie LIA (D178, ligne 188) ; HumanQuery après la voie LIA (D179, ligne 189) |
| 188 | Voie LIA en Mode Run : demande de permission à LIA sur `$ObjetCherche`, contrôle de la liste `Recherches_Bloquees`, puis scraping filtré par la réputation du site (`$Confiance`) | §10bis.11 | D178 (12/12 ; #2818) | DÉCIDÉ ; recherche interdite : signalée à l'humain, puis ignorée (D183, ligne 193) |
| 189 | En Mode Run, la HumanQuery suit la voie LIA, comme elle suit la recherche Web directe en Mode Apprentissage | §10bis.11 | D179 (12/12 ; #2819) | DÉCIDÉ ; la HumanQuery est la confirmation humaine du savoir potentiel (D181, D183 ; lignes 191, 193) |
| 190 | But de l'acquisition : base Agent de savoir incrémentiel, rapide en Mode Apprentissage, lente en Mode Run au travers de LIA ; chaîne Search, Crawl, Filter, Extract, Validate, HumanQuery ; le savoir jugé important par l'humain entre dans la base de Knowledge de l'Agent, que Phoenix consulte d'abord | §10bis.13 | D180 (12/12 ; #2820, #2821) | DÉCIDÉ ; gravure : Phoenix puis base de l'Agent (D188, ligne 198) ; chaîne amendée par D195 (ligne 205) |
| 191 | Voie lente : LIA porte Search, Crawl, Filter, Extract, après validation de la permission ; l'Agent porte la HumanQuery ; l'humain valide avant la gravure dans la base de l'Agent | §10bis.13 | D181 (12/12 ; #2822) | DÉCIDÉ ; voie rapide : NON VALIDÉ (l'Agent) ; Get compris (D195, ligne 205 : NON VALIDÉ) ; Agent LIA : voie courte (D196, ligne 206) |
| 192 | Commentaire : Trim des espaces de la ligne, puis `#` en premier caractère ; un `#` après autre chose que des espaces est refusé | §4.6 | D182 (12/12 ; #2823) | DÉCIDÉ ; espaces de tête seulement (D192, ligne 202) |
| 193 | Règles de l'acquisition : recherche bloquée signalée à l'humain puis ignorée ; source peu fiable ignorée, sans Crawl ; Crawl exporté, il consomme du budget ; banc de Validation Interne ; savoir potentiel ; confirmation humaine, mémoire ; jamais oublié | §10bis.13 | D183 (12/12 ; #2824) | DÉCIDÉ |
| 194 | Le jugement du savoir acquis est un `{Dunn}` : Validé = Tenu, Réfuté = NonEtabli, Frustrant = NonTenu, Surprenant = Incertain | §10bis.13 | D184 (12/12 ; #2825) | DÉCIDÉ ; inclusion, pas récursion (D190, ligne 200) ; codes par D206 (ligne 216) : Réfuté = Refute, Frustrant = NonEtabli |
| 195 | Boucle Frustration, acquisition, Frustration bornée par 8 itérations, comme les Fils de pensées, et par le budget | §10bis.13 | D185 (12/12 ; #2826, #2827) | DÉCIDÉ ; un seul compteur partagé (D189, ligne 199) |
| 196 | Le repli de `{Guess}` se nomme `@PariNonEtabli` ; Incertain ne désigne que 11 | §4.7, §5.2, §10bis.10, §10bis.11, §12 | D186 (12/12 ; #2828) | DÉCIDÉ ; Incertain = 11 dans tout le Livre, `{Within}` compris (D187, ligne 197) |
| 197 | La frontière de `{Within}` (`@Incertain`) est l'état 11, la Surprise : dedans et dehors tiennent ensemble ; B3 et B4 sont ses relances ; Incertain a un seul sens dans le Livre | §5.5, §10bis.15 | D187 (12/12 ; #2829) | DÉCIDÉ |
| 198 | Gravure du savoir confirmé : Phoenix d'abord, puis la base de l'Agent | §10bis.13 | D188 (12/12 ; #2830) | DÉCIDÉ ; amendée par D197 (ligne 207) : une seule base, la Base Phoenix de l'Agent |
| 199 | Un seul compteur de 8 itérations, partagé par toute la chaîne d'acquisition, `{Dunn}` inclus | §10bis.13 | D189 (12/12 ; #2830) | DÉCIDÉ ; « dodécaèdre » : réglé par D264 |
| 200 | Un `{Dunn}` inclus dans un `{Dunn}` ne les rend pas récursifs | §10bis.13 | D190 (12/12 ; #2831) | DÉCIDÉ |
| 201 | Les Workers sont des noms courts de portée paragraphe | §5.11 | D191 (12/12 ; #2831) | DÉCIDÉ ; amendée par D200 (ligne 210) : portée Chapitre |
| 202 | Trim des espaces de tête seulement | §4.6 | D192 (12/12 ; #2831) | DÉCIDÉ |
| 203 | Le cas 00 de `{Within}` (ni dedans ni dehors) est traité comme non établi | §10bis.15 | D193 (12/12 ; #2831) | DÉCIDÉ ; amendée par D202 (ligne 212) : erreur d'exécution au Run ; puis D205, D208 (lignes 215, 218) : erreur si le critère est décidable, Fallback sinon |
| 204 | Linéaire de `{Within}` : Fork de deux Checks, Dedans et Dehors (10 Dedans, 01 Dehors, 11 Incertain, 00 non établi) | §5.5, §10bis.11, §10bis.15 | D194 (12/12 ; #2832) | DÉCIDÉ ; 00 : erreur d'exécution, sans voie (D202, ligne 212) ; D205, D208 (lignes 215, 218) : erreur si décidable, Fallback sinon |
| 205 | Chaîne d'acquisition : Search, Get, Filter, Crawl, Extract, Validate, HumanQuery, Memorize ; Get prend dans `$Search` les éléments à filtrer ; Filter avant Crawl ; Memorize = gravure ; Workers locaux, réalisation hors spec | §10bis.13 | D195 (12/12 ; #2834, #2835) | DÉCIDÉ |
| 206 | Quand l'Agent qui acquiert est LIA, la voie est courte en Mode Apprentissage comme en Mode Run | §10bis.13 | D196 (12/12 ; #2836) | DÉCIDÉ |
| 207 | La gravure (Memorize) se fait dans une seule base, la Base Phoenix de l'Agent ; pas d'écriture double | §10bis.13 | D197 (12/12 ; #2837) | DÉCIDÉ |
| 208 | Le 00 de `{Within}` devient une 4e sortie câblée (repli) ; lecture : aiguillage exclusif (jamais 11) en parallèle avec la conjonction (la Surprise) | §10bis.15 | D198 (12/12 ; #2842) | DÉCIDÉ ; 4e sortie retirée par D202 (ligne 212), lecture gardée |
| 209 | Le repli 00 de `{Within}` se nomme `@Repli`, sans « non établi » | §10bis.15 | D199 (12/12 ; #2843) | DÉCIDÉ ; retiré par D202 (ligne 212) |
| 210 | Un Worker est un Paragraphe, comme un Construct ; portée du Chapitre où il est déclaré ; un seul rôle dans ce Chapitre | §5.11 | D200 (12/12 ; #2844, #2845, #2853) | DÉCIDÉ ; précisée par D203 (ligne 213) : le Chapitre d'un Worker est son Manifeste |
| 211 | Le cas 11 = erreur d'exécution (D175) vaut pour `{Guess}` seul ; le repli de `{Guess}` n'est plus dit « INCERTAIN » | §0, §10bis.10, §12 | D201 (12/12 ; #2844, #2854, #2855) | DÉCIDÉ ; le 11 signale des énoncés mal formulés |
| 212 | Le 00 de `{Within}` est une hypothèse non vérifiée dans le périmètre : avertissement à la compilation, erreur d'exécution au Run ; trois sorties | §5.5, §10bis.11, §10bis.15 | D202 (12/12 ; #2846, #2856) | DÉCIDÉ ; 00 = « cette hypothèse ne se vérifie pas dans le Contexte cité » ; amendée par D205 (ligne 215) : erreur au Run si le critère est décidable, non établi sinon |
| 213 | Un Worker appartient au Manifeste : `[Workers]` en tête du Manifeste ; portée du Manifeste et de tout ce qu'il contient | §5.11 | D203 (12/12 ; #2857) | DÉCIDÉ ; amendée par D207 (ligne 217) : écriture `[Main.Workers.Nom]` |
| 214 | Le premier Chapitre du Manifeste est Main : c'est la section `[Pipeline]`, qui contient la formule d'amorçage du raisonnement (lecture, pas de renommage) | §4.1 | D204 (12/12 ; #2858) | DÉCIDÉ ; amendée par D218 (ligne 228) : `[Main]` puis `[Main.Pipeline]` |
| 216 | Sorties de `{Dunn.Nom}` : NonEtabli 00 (Frustration), Refute 01 (Contre seul, réfutation construite), Incertain 11, Tenu 10 ; « non établi » vaut 00 dans tous les Constructs ; NonTenu reste la lecture du False du Check | §10bis.11, §10bis.13 | D206 (12/12 ; #2864) | DÉCIDÉ ; amende les lignes 158, 174, 194 |
| 217 | Un Worker s'écrit comme le paragraphe `[Main.Workers.Nom]` ; ses définitions sont locales ; `[Workers]` n'est plus l'écriture | §4.1, §5.11, §10bis.13 | D207 (12/12 ; #2865) | DÉCIDÉ ; amende la ligne 213 |
| 218 | Critère non décidable : le 00 de `{Within}` est le Fallback, l'étape écrite après le `{Within}`, câblée par l'auteur ; critère décidable : erreur au Run | §5.5, §10bis.11, §10bis.15 | D208 (12/12 ; #2866) | DÉCIDÉ |
| 215 | Le 00 de `{Within}` est une erreur d'exécution au Run si le critère `@Comparaison` est décidable dans le Contexte cité, « non établi » sinon (pas de tiers exclu) ; avertissement de compilation gardé | §5.5, §10bis.11, §10bis.15 | D205 (12/12 ; #2859) | DÉCIDÉ ; amende D202 (ligne 212) ; précisée par D208 (ligne 218) : « non établi » = Fallback |
| 219 | Ordre des bits : le bit de gauche est le côté Tenu (preuve, Dedans, Pour), le bit de droite l'Opposable (réfutation, Dehors, Contre), quel que soit l'ordre d'écriture des Checks | §10bis.10, §10bis.13, §10bis.15 | D209 (12/12 ; #2871, #2872) | DÉCIDÉ |
| 220 | Gel de la v1.0.1 : les points encore à décider sortent du texte vers la liste v1.0.2 ; version finale sans annotation | §0 | D210 (12/12 ; #2873) | DÉCIDÉ |
| 221 | Les marqueurs NON VALIDÉ acceptés par Yoda deviennent règle, sens inchangé | partout | D211 (12/12 ; #2878) | DÉCIDÉ |
| 222 | Un `$nom` court, de portée paragraphe, est déclaré implicitement | §4.7 | D212 (12/12 ; #2879) | DÉCIDÉ |
| 223 | En-tête de section en double : erreur dès l'écriture (parseur) | §4.7 | D213 (12/12 ; #2880) | DÉCIDÉ |
| 224 | Paragraphe ou Construct jamais consommé : erreur | §4.7 | D214 (12/12 ; #2881) | DÉCIDÉ (provisoire) |
| 225 | Budget D1 de `@-n+n` compté en arêtes (`@-2+2` = 4) | §5.2 | D215 (12/12 ; #2882) | DÉCIDÉ |
| 226 | « L'évaluation a évolué » = changement de verdict | §10bis.13 | D216 (12/12 ; #2883) | DÉCIDÉ |
| 227 | Conditions discrètes de la Linéaire de la Frustration en Jump simple | §10bis.13 | D217 (12/12 ; #2884) | DÉCIDÉ |
| 228 | Main est un Chapitre : `[Main]`, `[Main.Pipeline]` (amorçage), `[Main.Workers]`, `[Main.Workers.Nom]` ; `[Pipeline]` seul = forme ancienne | §4.1, §4.7 | D218 (12/12 ; #2885) | DÉCIDÉ ; amende la ligne 214 |
| 229 | Vocabulaire : les noms des opérateurs v1.0.0 restent ; notation ensembliste et portes logiques retirées | §3.3, §7.1, §10bis.8 | D219 (12/12 ; #2886, #2888) | DÉCIDÉ |
| 230 | Marqueurs renvoyés en v1.0.2 ou hors spec (LIA-Factory) | — | D220 (12/12 ; #2887) | DÉCIDÉ ; la liste v1.0.2 a été soldée par D221 à D269 |
| 231 | Un Check à 4 voies se lit comme un Fork de deux `{Guess}` (Établi, Réfuté) ; masque en binaire réfléchi 00, 01, 11, 10 ; 11 = Surprise | §5.5, §10bis.13 | D221 (13/12 ; #2891) | DÉCIDÉ |
| 232 | Le 00 est la Frustration (ni prouvé ni réfuté) ; deux relances : Creuser (Contexte resserré, Digg) et Élargir (Contexte élargi, synergies entre domaines voisins, Fly) | §10bis.13 | D222 (13/12 ; #2892) | DÉCIDÉ |
| 233 | Sur le 00 et le 11 : Digg d'abord (la preuve), puis Fly (le Sens) | §10bis.13 | D223 (13/12 ; #2893) | DÉCIDÉ |
| 234 | La relance du 00 et du 11 est un Fork d'un Digg et d'un Fly, partis du même Contexte à T identique ; la forme séquentielle serait un Rotate `@-1+1` | §10bis.13 | D224 (13/12 ; #2894, #2895) | DÉCIDÉ |
| 235 | Jump dans le Paragraphe ; hors du Paragraphe, Long Jump `@Chapitre.Paragraphe` ; changement de Livre, Far Jump | §4.7, §5.5, §5.7 | D225 (13/12 ; #2897) | DÉCIDÉ |
| 236 | Le Fork Digg | Fly se rejoint par une Sync `[+]`, puis le verdict joint est ré-aiguillé ; « l'évaluation a évolué » se juge sur ce verdict | §10bis.13 | D226 (13/12 ; #2931) | DÉCIDÉ |
| 237 | Frustration de `{Dunn}` : relance d'abord, puis acquisition ; plus de Check « le double non tenu est définitif » | §10bis.13 | D227 (13/12 ; #2932) | DÉCIDÉ |
| 238 | Le 11 d'un Fork de deux `{Guess}` n'existe qu'au niveau du Fork ; le 11 d'un `{Guess}` seul reste une erreur d'exécution | §10bis.10, §10bis.13 | D228 (13/12 ; #2933) | DÉCIDÉ |
| 239 | Check discret (IfTrue/IfFalse sur une valeur) et Check sémantique `Check("texte")` (fait appel au raisonnement) ; les deux sont binaires | §3.2, §4.2, §5.2 | D229 (13/12 ; #2934) | DÉCIDÉ |
| 240 | Un Check seul n'ouvre pas d'aiguillage : True saute, False suit ; l'aiguillage à 4 voies suit un Fork de deux Checks | §4.7, §5.5, §10bis.13 | D230 (13/12 ; #2935) | DÉCIDÉ |
| 241 | L'Opposable s'écrit dans le paragraphe `<Critère>_Dehors`, écrit par l'auteur, exigé ; même règle pour `{Within}` et `{Guess}` | §5.5, §10bis.10, §10bis.15 | D231 (13/12 ; #2936) | DÉCIDÉ |
| 242 | Affectation : `$Nom = valeur`, étape à part, Write Once | §4.2, §10bis.10, §10bis.15 | D232 (13/12 ; #2937) | DÉCIDÉ |
| 243 | Sans étape après un `{Within}`, son 00 est rendu par le Return implicite de la fin du paragraphe, « non établi » consigné | §5.5, §10bis.15 | D233 (13/12 ; #2938) | DÉCIDÉ |
| 244 | La décidabilité d'un critère est déclarée par l'auteur : ligne `Decidable` dans la section du paragraphe critère | §4.1, §10bis.15 | D234 (13/12 ; #2939) | DÉCIDÉ |
| 245 | Sorties repliées de `{Within}` en binaire réfléchi : `@Dehors` 01, `@Incertain` 11, `@Dedans` 10 | §3.2, §10bis.15 | D235 (13/12 ; #2940) | DÉCIDÉ |
| 246 | Labels de 1 à 8 niveaux, comme les sections | §4.7, §5.7 | D236 (13/12 ; #2941) ; amende D11, D29 | DÉCIDÉ |
| 247 | Toute variable lue ou écrite porte `$` ; noms appelés, noms déclarés et liste `export:` sans `$` | §4.5 | D237 (13/12 ; #2942) | DÉCIDÉ |
| 248 | Une ligne qui commence par `[` est toujours un en-tête de section | §4.1, §4.7 | D238 (13/12 ; #2943) | DÉCIDÉ |
| 249 | Variable locale déclarée implicitement ; nom complet `$Chapitre.Paragraphe.Variable` recomposé par l'instruction interne WhereAmI ; définitions locales au Livre ; `$Livre::…` interdit ; `export:` récupérés après avoir joué | §4.5, §5.11 | D239 (13/12 ; #2944) ; amende D143, D147 (plus de mot SetLocal) | DÉCIDÉ |
| 250 | Chapitre nommé comme une section système : erreur du parseur | §4.7 | D240 (13/12 ; #2945) | DÉCIDÉ |
| 251 | Sections système sous Main (`[Main.Constraints]`, `[Main.Metrics]`, `[Main.Doubt]`, `[Main.Globales]`, `[Main.Hypotheses]`) ; Constructs nommés sous `[Main.Constructs]` ; paragraphes propres au Main `[Main.Nom]` ; formes seules lues avec un avertissement | §4.1, §4.7, §10bis.13 | D241 (13/12 ; #2946) ; amende D218 | DÉCIDÉ |
| 252 | `@A.B.C` sans `::` est toujours un chemin de sections du Livre courant | §5.7 | D242 (13/12 ; #2947) | DÉCIDÉ |
| 253 | Sortie écrite en action (Worker) : Call, puis `>> Continuation` ou `! >> @Continuation` | §3.2, §5.5 | D243 (13/12 ; #2948) | DÉCIDÉ |
| 254 | R8 : le « non établi » ne vient que d'un 00 | §5.2 | D244 (13/12 ; #2949) | DÉCIDÉ |
| 255 | Jump simple = Check discret suivi d'un Goto ; Check sémantique suivi d'un Goto = branchement raisonné | §5.7 | D245 (13/12 ; #2950) | DÉCIDÉ |
| 256 | Six points confirmés : tabulation puis `#` refusée ; Dunn/Guess/Within sans accolades ; R5 sans push ni pop ; Domaine ≠ Contexte aux §6.4/§6.7 ; deux niveaux du §11.3 ; `!=` | §4.5, §4.6, §4.7, §5.2, §6.4, §6.7, §11.3 | D246 (13/12 ; #2951) | DÉCIDÉ |
| 257 | Paragraphes de sortie de `{Dunn}` exigés seulement s'ils sont visés | §10bis.13 | D247 (13/12 ; #2952) ; amende D80 | DÉCIDÉ |
| 258 | Masque de `{Dunn}` : codage propre (bit de gauche Pour, bit de droite Contre), hors de `B(1)`…`B(n)` | §10bis.13 | D248 (13/12 ; #2953) | DÉCIDÉ |
| 259 | Livre enfant : lit les globales et contraintes du parent, écrit les siennes | §5.11 | D249 (13/12 ; #2954) | DÉCIDÉ |
| 260 | Banc de Validation Interne : un `{Dunn}` joué sur le savoir acquis ; Tenu = pertinent | §10bis.13 | D250 (13/12 ; #2955) | DÉCIDÉ |
| 261 | R-ID : combinaison inter-Domaine non examinée = avertissement | §7.10 | D251 (13/12 ; #2956) | DÉCIDÉ |
| 262 | Pas de forme `Livre @I(-2+3)` : Call puis `@-2+3` | §5.2 | D252 (13/12 ; #2957) | DÉCIDÉ |
| 263 | Saturation hors bornes : avertissement | §5.2 | D253 (13/12 ; #2958) | DÉCIDÉ |
| 264 | Tout saut compte une arête au budget D1 | §5.6, §5.7 | D254 (13/12 ; #2959) | DÉCIDÉ |
| 265 | Notes historiques B3/B4 hors de la spec (témoins) | §5.5 | D255 (13/12 ; #2960) | DÉCIDÉ |
| 266 | Fork à deux voies : opérateurs de Sync, sans règle propre | §5.5 | D256 (13/12 ; #2961) | DÉCIDÉ |
| 267 | « Saut avant » remplacé par les Jumps | §5.7 | D257 (13/12 ; #2962) | DÉCIDÉ |
| 268 | Sauts appariés : Call/Return, 8 niveaux au plus | §5.7 | D258 (13/12 ; #2963) | DÉCIDÉ |
| 269 | LIEN / PONT entre Domaines : couvert par R-ID | §7.10 | D259 (13/12 ; #2964) | DÉCIDÉ |
| 270 | `@I{…}` à plusieurs cibles : un Agent par Livre ouvert | §5.9, §10bis.12 | D260 (13/12 ; #2965) | DÉCIDÉ |
| 271 | Couplage `{Guess}` / `{Doubt}` optionnel | §10bis.10 | D261 (13/12 ; #2966) | DÉCIDÉ |
| 272 | Commun des branches d'un `@I{C1 : … : Cn}` par l'Intersection `[-]`, distant par la Différence `[/]` | §10bis.12 | D262 (13/12 ; #2967, #2991) | DÉCIDÉ |
| 273 | Après le verdict d'un `@I{…}` : suite dans le cadre appelant | §10bis.12 | D263 (13/12 ; #2968) | DÉCIDÉ |
| 274 | Acquisition arrêtée à 8 itérations : NonEtabli 00, acquis consigné | §10bis.13 | D264 (13/12 ; #2969) | DÉCIDÉ |
| 275 | Boucle A du `{Doubt}` : un « non établi » remonté en sort | §6.7 | D265 (13/12 ; #2970) | DÉCIDÉ |
| 276 | §12.23 : bilan court des règles de la v1.0.1 | §12.23 | D266 (13/12 ; #2971) | DÉCIDÉ |
| 277 | `@I{C}` à une seule cible suivi d'un réducteur : erreur du parseur | §3.1, §4.7 | D267 (13/12 ; #2972) | DÉCIDÉ |
| 278 | Garde-fous de `@I` : ceux du §4.7 | §3.1, §4.7 | D268 (13/12 ; #2973) | DÉCIDÉ |
| 279 | `{Dunn}` est le nom définitif du Construct | §10bis.13 | D269 (13/12 ; #2989) | DÉCIDÉ |
| 280 | Transaction : ce qui va du message transmis à l'Agent (`$Prompt`) à sa réponse (`$Answer`) ; ce qui traverse un Worker | §5bis.1 | D270 (13/12 ; #2993) | DÉCIDÉ |
| 281 | Une ligne de pipeline qui commence par un opérateur de relation déclare un `{Doubt}` relationnel ; ce n'est pas un en-tête | §4.1, §10bis.9 | D271 (13/12 ; #2994) | DÉCIDÉ ; écriture amendée par D272 (ligne 282) |
| 282 | Opérateurs de relation sans crochets : `~`, `^`, suivis de l'axe `C` (Contexte), `R` (Rôle, l'Admonestation) ou `I` (Intention), combinables (`~ CIR |{ … }`) ; D238 sans exception | §3.3bis, §4.2, §4.7, §7.5, §10bis.9 | D272 (13/12 ; #2995, mises à jour #2996, #2997 et #2999) | DÉCIDÉ |
| 283 | Le budget se compte en instructions LIA-Code exécutées ; une arête ou un saut vaut une instruction ; coût d'un axe du `{Doubt}` relationnel = instructions de sa Linéaire | §5.2, §5.7, §10bis.9 | D273 (13/12 ; #3001) | DÉCIDÉ |
| 284 | CEO, DG, DSI sont des Rôles (axe R) ; les exemples de Contextes prennent de vrais Contextes | §3.1, §5.2, §7.3, §7.6, §9.1, §10.2, §10bis.7 | D274 (13/12 ; #3005) | DÉCIDÉ |
| 285 | Le Rôle (l'Admonestation) est le 4e axe du Shump- : `Shump-(cible, {x, y, p, r})` ; le doute relationnel couvre Intention, Contexte, Rôle, un ou plusieurs à la fois | §6.4, §7.7, §8.4 | D275 (13/12 ; #3006) ; amende la doctrine du §7.7 | DÉCIDÉ |
| 286 | Re-spawn sous l'Admonestation (axe R) = opération du compilateur, hors des primitifs ; l'identité reste la même, seul le rôle change | §10bis.9, §7.7 | D276 (13/12 ; #3007, mises à jour #3022 et #3024) | DÉCIDÉ |
| 287 | Check sémantique seul = assertion, sortie attendue True : True suit, False arrête le pipeline qui le contient | §3.2, §4.2, R8, §5.5 | D277 (13/12 ; #3008) | DÉCIDÉ |
| 288 | Au budget, chaque étape exécutée compte une instruction | §5.2, §5.7 | D278 (13/12 ; #3009) | DÉCIDÉ |
| 289 | `! >> @Continuation` gardé : Singularité, contexte compressé | §3.2 | D279 (13/12 ; #3010) | DÉCIDÉ |
| 290 | Check discret sur une variable discrète (`int`, `float`, `duration`, `enum`), sémantique sur un texte, une hypothèse, un raisonnement ; {Within} et {Dunn} suivent ce choix | §3.2, §5.5, §10bis.13, §10bis.15 | D280 (13/12 ; #3019) | DÉCIDÉ |
| 291 | Un paragraphe cité par son chemin dans le texte d'un Check sémantique est consommé par ce Check | §4.7 | D281 (13/12 ; #3025) | DÉCIDÉ |
| 292 | Nom complet d'une globale = chemin de sa section (`$Main.Globales.Nom`) ; `[Globale]$Nom` en est une notation de lecture, la grammaire ne change pas | §4.7, §5.11 | D282 (13/12 ; #3026) | DÉCIDÉ |
| 293 | La forme discrète de la Linéaire de `{Within}` (sortie de chaque Check discret) relève du CookBook du compilateur, pas de la spec | §10bis.15 | D283 (13/12 ; #3029) | DÉCIDÉ |
| 294 | « Linéaire » remplace « dépliage » : la forme issue de la Compilation, en sections identifiables, donc rejouables, par `[` et `]` ; elle permet le rejeu d'une partie de l'équation, donc l'approche de la preuve ou de la réfutation | partout | D284 (14/12 ; #3034, mise à jour #3035) | DÉCIDÉ |
| 295 | Linéaire de `{Guess}` : deux Checks sémantiques sur `$Pari`, chacun suivi du Goto de sa branche | §10bis.10 | D285 (14/12 ; #3036) | DÉCIDÉ |
| 296 | Une locale se lit hors de son paragraphe par son nom complet, en lecture seule | §5.11 | D286 (14/12 ; #3037) | DÉCIDÉ |
| 297 | L'aiguillage exclusif est un Construct ; sa règle de réduction est écrite au §5.5 | §5.5 | D287 (14/12 ; #3038) | DÉCIDÉ |
| 298 | Budget libre (illimité) pour le moment : pas de plafond déclaré ; on compte la dépense en instructions exécutées | §5.2 | D288 (14/12 ; #3039) | DÉCIDÉ |
| 299 | Le budget thermique D1 n'est pas le plafond de dépense : il reste une borne de terminaison, avec les 8 itérations et les 8 niveaux | §5.2, §5.6, §10bis.13 | D289 (14/12 ; #3042) | DÉCIDÉ |

---

## 14. Applications Sécurité : *(renvoi)*

> Les applications de LIA-Code à la cybersécurité (langage de kill chain, Rédacteur de Manifestes de sécurité) et l'adressage `LIADN://` sont traités dans le **document Sécurité / MDA-Spec**. Hors périmètre formel de cette spécification d'algèbre.

## 15. Event-Driven Manifests (EDM) : *(renvoi)*

> Le manifeste réactif (`on_match`, `on_complete`, `on_schedule`) relève de l'orchestration événementielle au-dessus du langage. Spécification dans **MDA-Spec-v1.1**. Hors périmètre formel.

> **v1.0.1 (D8, D9).** Relèvent aussi d'EDM : `OnFinalize` et tous les `On…` (D8) ; l'ancien §5.4, auto-correction par handler `.on("divergence_detected")` (D9).

## 15bis. Document compilateur : *(renvoi, hors spec)*

> Mécanismes à décrire dans le **document compilateur** (non rédigé). La spec n'en garde que les propriétés observables (§5.5 à §5.11) :
> - résolution des chemins de labels (D28) ;
> - Jumps et consommation de D1 (D21, D23) ;
> - piles et cadres locaux ; transactions (08/11) ;
> - labels implicites à l'ouverture de chaque groupement `{ }` (D57) ;
> - autorisation de réécriture par l'IA et génération des manifestes enfants (D52) ;
> - ordre d'application des exports asynchrones (D51) ;
> - traçage par PUID (D49, D54) ;
> - critère détail / portée, établi par le composeur (D39).

## 16. Documents Liés

| Document | Version | Contenu |
|---|---|---|
| MDA-Spec (Manifest Driven Architecture) | v1.1 | Éléments MDA, Espaces, Quatuor CoM, Clay Protocol, EDM, LIADN:// |
| CoM-System-Spec | v1.1 | Quatuor Matcher/Composer/Checker/Assembler |
| Document Sécurité / CONTI-0-Spec | (aucun) | Applications sécurité, Constitution ADN, effecteur Ring 0 |
| Document Architecture (Geodesia) | (aucun) | Personnification, isomorphisme Shump↔AdaBOFT, gouvernance |
| Document Filiation | (aucun) | Genèse du Shump, historique de conception |
| Préprint LIA-Code | v0.5.x | Récit de conception, résultats Classroom, exemples applicatifs |
| Nomenclature FR des Primitifs | v1.0 | Traduction bilingue impérative |
| Document compilateur LIA-Code *(v1.0.1)* | (à rédiger) | Mécanismes renvoyés par la spec (§15bis) |
| CookBook du compilateur LIA-Code v1.0.2 | brouillon en cours | Contrôles du compilateur et leurs codes (§14) ; règles marquées LECTURE |
| Grammaire `lia_v102.lark` et vérificateur `check_deriv_v102` | en cours | Dérivabilité et contrôles statiques de la v1.0.2 ; un Livre `lia: "1.0.1"` passe à `check_deriv_v101` |
| LISTE-v1.0.2 | en cours | Liste des changements de la v1.0.2 et de leurs sources |
| Cahier d'exemples et témoins v1.0.1 *(v1.0.1)* | (séparé) | Témoins et conversions (`Scratch\Temoins-v1.0.1\`, `Scratch\Conversion-v1.0.1\`), hors spec |
| Cahier des décisions LIA-Code v1.0.1 | état du 14/12/2026 | Décisions et statuts (DÉCIDÉ, ERRATUM, NON VALIDÉ, OUVERT, À CONFIRMER) ; fait foi pour la rédaction |
| Note d'outillage LIA-Code v1.0.1 | rev5 | Descriptions d'outils, chiffres de re-certification, ambiguïtés de transcription |
| Manifeste jouable `Revue-Geodesia.lia` *(cas d'école v0.9.6)* | v1.2 | Exerce le masque thermique (EXT-2), le contenu de Worker (EXT-1), les deux régimes de doute (§7.7), les affinités §7.6 |

> **Cas d'école (v0.9.6).** Le manifeste jouable `MANIFESTE-JOUABLE-Revue-Geodesia.lia` **v1.2** (pipeline corrigé par Fable : `>> {Doubt}` isolé post-Fork retiré ; masques thermiques `conv`/`div` rattachés **dans** chaque sous-Fork, conformément à §7.7 / §10bis.9 ; préambule doctrinal corrigé par Opus en v1.2 : glose R-12 périmée et règle de payload §7.6) illustre la passe v0.9.6.
>
> Il sera **re-validé lorsque EXT-1/EXT-2 deviendront natifs** (disparition du préambule d'extensions). *La v1.2 du fichier est fournie par Fable (pipeline) et Opus (préambule), et n'est pas encore déposée dans ce workspace ; citation par référence en attendant son intégration. Dépôt : décision Yoda, reste ouvert.*

## 17. Propriété Intellectuelle : *(renvoi)*

> Propriété exclusive de Luc Chevry ; œuvre originale de co-création Humain-IA. Dépôt eSoleau INPI (#5 déposé 25 mars 2026). Le détail des éléments brevetables est tenu dans le **dossier brevet**, hors de cette spécification.

## 18. Constitution ADN : *(renvoi)*

> La Constitution ADN (`gravity:1.0`) et le protocole d'amendement à séparation des pouvoirs relèvent de la gouvernance et de la sécurité. Voir **document Sécurité**. Hors périmètre formel.

## 19. CONTI-0 : Effecteur Ring 0 : *(renvoi)*

> L'effecteur Ring 0, la chaîne de confiance TPM → noyau, et le pipeline d'observation relèvent de l'architecture matérielle/logicielle. Voir **document Sécurité / CONTI-0-Spec**. Hors périmètre formel.

---

## Annexes historiques (non normatives)

Texte d'origine (rev1), recopié à l'identique ; non normatif (D71, consigne 8bis (d) du cahier).

## Annexe A, Réservoir : Pistes Ouvertes sous P1 (v0.9.6)

Réservoir des pistes exploratoires, **non normatives**, consignées pour suite éventuelle. Toute admission future passe par une **preuve P1** (irréductibilité pour un primitif, Linéaire pour une macro).

**Ouvertes :**
- **R-1**, Opérateur d'orthogonalité de causes (mesurer l'indépendance de deux chaînes causales). À instruire sous P1.
- **R-2**, Fork suspendu / trace de P0 (capturer l'état d'un Fork non encore fermé, traçabilité du Principe Zéro). À instruire sous P1.
- **R-6**, Fork de Forks hétérogènes mêlant `[^]`/`[~]` (localisation relationnelle sur des branches elles-mêmes forkées). À instruire sous P1.
- **R-11**, Syntaxe de contenu de Worker (cf. EXT-1 du manifeste jouable) : forme normative du corps d'un Worker. À instruire sous P1.
- **R-16 (post-1.0.0)**, Désambiguïsation `constraint_clause` vs modificateur en fin de programme : `… << D=0` se parse comme `reframe`/`digg` **ou** comme `constraint_clause ::= '<<' constraint_expr`. Pré-existant v0.9.8 (non-régression), consigné par l'audit Fable v1.0.0 (F10). Piste : crochets obligatoires sur `constraint_clause`, ou précédence déclarée.

**Résolues / réfutées (clôturées) :**
- **R-3**, Gravité : **résolu** (intégré, `gravity` / Singularité).
- **R-5**, Fermeture-singularité `}!` : **réfuté** (composition `}[+] >> !`, §3.1, §12.17).
- **R-9**, Masque thermique : **intégré** comme macro (§10bis.8, §12.18).
- **R-10**, Statut primitif-vs-régime de `[~]`/`[^]` : **réconcilié** par le critère unificateur (§7.7, §12.19).
- **R-12**, Résolution du doute relationnel : **corrigé (#2110/#2111)**, *localiser PUIS appliquer* (`[^] axe |{…} >> C(_) / @!_`, §7.7, §10bis.9), et non « la coordonnée seule » de la première formulation #2101.
- **R-13**, Macro de pari `{Guess}` : **résolu, admise** comme macro (Linéaire totale `>> Check/Divg`, invariant de non-flottement, §10bis.10).

---

## Annexe B, Grammaire A4/A5 : de v0.9.7 (ouvert) à v0.9.8 (clos)

v0.9.7 était une version de **consolidation des décisions**, **pas** la fermeture de la grammaire. **v0.9.8 ferme la grammaire (A4) et la sémantique opérationnelle (A5).** État des points auparavant ouverts :

- **F6 (EBNF trouée) : CLOS.** Les non-terminaux orphelins sont posés et atteignables depuis `programme` (§4, Annexe C).
- **F7 (`[Metrics]`, déclaration d'axe, signature de Worker) : CLOS.** `metrics_section`, `axe`, `worker_decl` (§4.1).
- **F8 (formes normatives non dérivables) : CLOS.** `<< D=0` récupéré par parité Digg/Fly ; toutes les formes §9/§10bis dérivables (Annexe C).
- **F9 (scope du modificateur) : CLOS.** `etape ::= (expression | scope) modificateur?` (§4.2).
- **F10 (liaison de coordonnée dans `@C`) : CLOS.** Jeton `coord_ref = '_'` + relocalisation `C(_)` / `@!_` (§4.2, §10bis.9).
- **F11 (réduction des familles Turn/Rotate) : CLOS.** `reduce` optionnel, `Family(S) -> S` (§4.2, §7.3).
- **F12 (non-déterminisme de `}[*]`) : CLOS.** `}[*]` déterministe = ordre de déclaration (§7.2).
- **F17 (axe du doute relationnel) : CLOS.** `axe` obligatoire après `op_relation` dans le scope relationnel (§4.2).
- **F21 (comparaison de coordonnées) : CLOS.** Ordre total sur E déclaré (`order`, §4.1) ; départage `[^]`/`[~]` et `}[*]`.
- **Candidat C1 (méta-grammaire §10.2, clés nues + virgule terminale) : CLOS (v1.0.0).** `meta_champ ::= … | identifiant ':' valeur` rend dérivable toute clé nue du manifeste (`date`, `hash`, `parent`, `licence`, §4.1, §10.2) ; `meta ::= meta_champ (',' meta_champ)* ','?` (>= 1 champ, virgule terminale optionnelle, formes `{}` et `{,}` rejetées, F2). Désambiguïsation des clés réservées par note normative §4.1 (F1). Clôture re-certifiée (94 non-terminaux, 0 orphelin, 0 inatteignable).

**Non tranché et NON gravé (ne PAS intégrer) :** couplage obligatoire/optionnel `{Guess}`/`{Doubt}`, critère d'élagage Occam formel, sélection multi-critères, garde d'entrée, bloc `[Defaults]`, IDE (RUN / pas-à-pas / débugger), ABI complet à cinq conventions (by-reference, by-name), modèle de licence.

---

*© 2025-2026 Luc Chevry. Spécification publiée sous licence CC BY-NC 4.0. Usage commercial : sur accord de Luc Chevry. Antériorité : v1.0.0 et v1.0.1, dépôts e-Soleau INPI (v1.0.1 : DSO2026050649, 14/12/2026).*
*v1.0.2 du 24/12/2026, d'après les décisions de Yoda gravées dans Phoenix (projet LIA-Code ; provenance au §0) ; exemples vérifiés par le vérificateur v1.0.2 (grammaire rev18).*
*v1.0.1 : Rev6Finale du 14/12/2026, déposée (e-Soleau DSO2026050649) et publiée sous licence CC BY 4.0, qui reste la sienne (Zenodo, DOI des releases 10.5281/zenodo.25237697).*
*Blocs Phoenix : #310-402 (v0.6.1), #697-737 (v0.7.0), #742-813 (v0.8.0), #1280+ (v0.8.1), #1846-1866 (v0.8.2), #1901+ (v0.9.0), #1971-1973 (v0.9.1), #1978 (v0.9.2), #1983 (v0.9.3), #1992 (v0.9.4), #2033-2038 (v0.9.5), #2486-#2498 (v0.9.7 DRAFT).*

**Historique des versions.** La lignée condensée figure en §13.1. L'historique détaillé, Delta par version (v0.9.1 à v0.9.7), est consolidé dans `CHANGELOG.md` (dossier `Spec/`), source unique de vérité. Le Delta v0.9.7 figure aussi dans `CHANGELOG-v097-DRAFT.md`.
