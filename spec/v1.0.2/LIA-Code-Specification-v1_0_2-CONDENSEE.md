# LIA-Code v1.0.2 : Spécification Formelle (condensée)

Cette spécification est purement formelle : elle définit le langage (lexique, grammaire, sémantique) et sa couche d'exécution (le Manifeste). Elle est la version condensée, pour un compilateur IA, de la spécification LIA-Code v1.0.2 du 24 décembre 2026, qui fait foi.

© 2025-2026 Luc Chevry. Spécification publiée sous licence CC BY-NC 4.0. Usage commercial : sur accord de Luc Chevry.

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

> Le PUID n'est pas compté : c'est un attribut produit par `Code()`, pas un élément du lexique (§3.5, §5.1).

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

Règles contrôlées hors EBNF. Sauf mention, une règle non tenue est une erreur de compilation. La table complète des contrôles du compilateur, avec leurs codes, est dans le CookBook du compilateur v1.0.2 ; elle ne fait pas partie de la spec.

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

> Le PUID, l'Intention et la Phase sont des **attributs de l'exécutant**, pas des éléments du langage. Le PUID est l'identité que `Code()` confère au Globule ; il n'apparaît dans aucune équation et n'est manipulé par aucune règle de réduction. Il ne fait donc pas partie du lexique des 25 éléments (correction de catégorie).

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

> **Compteur R, valeur par défaut.** En l'absence de clause `R=`, `R=1` par défaut (un tour), cohérent avec Reframe = récursion ×1 ; `<< D=0` / `<< D<0` / `<< D>0` nus valent **un tour**. `R` est un **budget maximal** : la **saturation expressive** peut terminer **par anticipation** (avant épuisement de `R`) ; l'état atteint est le même Stay.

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
2. **Datation** honnête (date d'apparition de la forme, sans antidate) ;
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
| 1 | **Phoenix** | toujours, d'abord | l'Agent | chercher dans la Base Phoenix de l'Agent ; ce qui est trouvé est injecté et ré-instruit |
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

## Annexe C, Table de Dérivation (preuve de clôture)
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

## 15. Event-Driven Manifests (EDM) : *(renvoi)*

> Le manifeste réactif (`on_match`, `on_complete`, `on_schedule`) relève de l'orchestration événementielle au-dessus du langage. Spécification dans **MDA-Spec-v1.1**. Hors périmètre formel.

## 15bis. Document compilateur : *(renvoi, hors spec)*

> Mécanismes du **document compilateur**. La spec n'en garde que les propriétés observables (§5.5 à §5.11) :
> - résolution des chemins de labels ;
> - Jumps et consommation de D1 ;
> - piles et cadres locaux ; transactions ;
> - labels implicites à l'ouverture de chaque groupement `{ }` ;
> - autorisation de réécriture par l'IA et génération des manifestes enfants ;
> - ordre d'application des exports asynchrones ;
> - traçage par PUID ;
> - critère détail / portée, établi par le composeur.
