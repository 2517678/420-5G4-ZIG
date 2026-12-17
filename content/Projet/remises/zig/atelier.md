+++
title = "Atelier"
weight = 3
+++

> [!info] Déroulement
> L'atelier dure entre 2 h et 3 h et se fait en trois parties. Chaque partie prépare la suivante : les mini-exercices de la partie 1 te donnent les outils pour réparer la calculatrice de la partie 2, et la partie 3 réutilise directement le code que tu auras réparé.
>
> |Étape|Durée suggérée|
> |:-|:-:|
> |Mise en route|10 min|
> |Partie 1 : mini-exercices|50 min|
> |Partie 2 : corriger la calculatrice|60 min|
> |Partie 3 : calculatrice RPN|40 min|

## Mise en route

Clone le dépôt de départ : **https://github.com/2517678/atelier-zig**

```bash
git clone https://github.com/2517678/atelier-zig.git atelier-zig
cd atelier-zig
zig version   # doit afficher 0.17.0
```

Le dépôt contient :

```text
atelier-zig/
├── partie1/          01_compilateur.zig ... 07_memoire.zig
└── calculatrice/
    ├── calculatrice.zig   (partie 2)
    ├── rpn.zig            (partie 3)
    └── entrees/           fichiers d'entrée pour tester la calculatrice
```

Il n'y a pas de `build.zig` : chaque fichier se compile seul, avec les commandes de l'aide-mémoire des notes de cours.

|Commande|Quand l'utiliser|
|:-|:-|
|`zig run fichier.zig`|Compiler et exécuter le `main`|
|`zig test fichier.zig`|Exécuter les blocs `test` du fichier|
|`zig fmt fichier.zig`|Reformater le fichier avant la remise|

> [!info] Les blocs `test`
> Les notes de cours mentionnent `zig test` sans montrer la syntaxe d'un test, alors la voici. Un test est un bloc nommé qui retourne une erreur si une vérification échoue :
>
> ```zig
> test "addition" {
>     try std.testing.expect(1 + 1 == 2);                  // condition vraie
>     try std.testing.expectEqual(5, maFonction(2, 3));    // attendu, puis obtenu
>     try std.testing.expectEqualStrings("abc", texte);    // compare deux chaînes
>     try std.testing.expectEqualSlices(i32, &[_]i32{ 1, 2 }, tableau); // compare deux slices
>     try std.testing.expectError(error.MonErreur, fonctionQuiEchoue());
> }
> ```
>
> - Les tests sont déjà écrits dans chaque fichier, sous la ligne `// ===== TESTS : ne pas modifier =====`. Tu ne dois pas les modifier : c'est ton code qui doit les faire passer.
> - Un test qui échoue affiche la vérification qui a échoué (pour `expectEqual`, la valeur attendue et la valeur obtenue), puis les autres tests continuent.
> - Un test qui plante (`panic`) arrête tous les tests suivants. C'est un bogue à corriger, pas un simple échec.
> - `zig test` exécute aussi les tests des fichiers importés avec `@import`.

## Partie 1 : mini-exercices

L'exercice 1 est un programme qui ne compile pas : tu dois le corriger. Les exercices 2 à 7 contiennent des fonctions à compléter et les tests qui les vérifient. Ces fonctions de départ compilent, mais retournent une fausse valeur : les tests échouent tant que tu ne les as pas complétées.

> [!warning] Attention
> Les fonctions de départ contiennent des lignes comme `_ = a;` pour éviter l'erreur "paramètre inutilisé". Dès que tu utilises le paramètre, retire cette ligne, sinon le compilateur refuse le code (`pointless discard of function parameter`).

|#|Fichier|Notions des notes|Durée|Utile pour|
|:-:|:-|:-|:-:|:-|
|1|`01_compilateur.zig`|Variables, Fonctions, Opérateurs|6 min|Partie 2|
|2|`02_operateurs.zig`|Opérateurs|8 min|Partie 2 (modes n, w, s)|
|3|`03_switch.zig`|Flux de contrôle|7 min|Parties 2 et 3|
|4|`04_slices.zig`|Pointeurs, tableaux et slices|7 min|Partie 2 (Windows)|
|5|`05_erreurs.zig`|Erreurs|8 min|Parties 2 et 3|
|6|`06_struct.zig`|Fonctions, Structures, Pointeurs|7 min|Partie 3|
|7|`07_memoire.zig`|Mémoire et cycle de vie|8 min|Partie 3 (bonus)|

#### 1. Le compilateur est strict

Le `main` de `01_compilateur.zig` contient 5 erreurs de compilation. Lance `zig run 01_compilateur.zig` et corrige-les une à une, sans supprimer d'appel de fonction ni changer les valeurs `40` et `200`. Le programme doit afficher :

```text
total : 42
moitie : 21
petit : 200
```

Le compilateur ne montre pas toutes les erreurs d'un coup : quand une erreur disparaît, une autre peut apparaître. Lis toujours la première ligne du message (`fichier:ligne:colonne: error: ...`). Quand tout fonctionne, lance `zig fmt 01_compilateur.zig`.

> [!tip]- Indice
> Les cinq règles en cause sont toutes dans les notes : une `var` jamais modifiée, la plage de valeurs d'un `u7`, une valeur de retour ignorée, la division d'un entier signé et un paramètre inutilisé.

#### 2. Opérateurs normaux, "wrapping" et "saturating"

Complète `ajouterWrap`, `ajouterSat`, `divPlancher` et `divTronque`, puis lance `zig test 02_operateurs.zig`. Le dernier test passe déjà : lis-le, il montre ce qui arrive à un `i9` qui dépasse 255. C'est le type utilisé par la calculatrice de la partie 2.

Lance ensuite `zig run 02_operateurs.zig`, décommente la dernière ligne du `main`, relance et lis le message d'erreur au complet : tu reverras ce message dans la partie 2. Remets ensuite la ligne en commentaire.

#### 3. `switch` et optionnels

Complète `appreciation` (avec des plages `0...59`), `estOperateur` et `valeurOuDefaut` (avec une capture `if (valeur) |v|`). Garde ta solution de `estOperateur` : tu en auras besoin dans la partie 3.

#### 4. Slices et fins de ligne Windows

Sous Windows, la touche Entrée envoie deux caractères : `\r` puis `\n`. Un programme qui lit une ligne jusqu'au `\n` garde donc un `\r` à la fin, et `"12\r"` n'est pas un nombre valide. Complète `retirerCR`, qui retire ce `\r` final, puis `compterCar`.

> [!tip]- Indice
> Vérifie d'abord la longueur : `ligne[ligne.len - 1]` sur une ligne vide fait planter le programme. Pour retirer le dernier caractère, crée une slice `ligne[0 .. ligne.len - 1]`.

#### 5. Erreurs

Complète `lireNote`, `lireNoteOuZero` et `messageErreur`. Les fonctions `validerAge` et `lireAge` de la section "Erreurs" des notes font presque la même chose.

#### 6. Pointeurs et structures

Complète `echanger`, puis les fonctions `ajouter` et `moyenne` de la structure `Statistiques`. Remarque pourquoi `ajouter` reçoit un `*Statistiques` alors que `moyenne` reçoit un `*const Statistiques` : c'est la même idée que le `Compteur` des notes.

#### 7. Mémoire et allocateurs

Complète `convertirTous`, en t'inspirant de `creerTableau` dans la section "Mémoire et cycle de vie". Les deux premiers tests utilisent `std.testing.allocator`, qui détecte la mémoire jamais libérée.

Pour remplir le tableau, tu as besoin de l'indice de chaque texte. Un `for` peut parcourir une slice et une plage en même temps : `for (textes, 0..) |texte, i|` donne chaque élément dans `texte` et son indice dans `i` (0, 1, 2, ...). Tu peux aussi utiliser un `while` avec une expression de continuation, comme dans les notes.

Quand tous les tests passent, mets ton `errdefer` en commentaire et relance `zig test 07_memoire.zig`. Lis le rapport de fuite de mémoire, puis remets le `errdefer`.

## Partie 2 : corriger la calculatrice

Le fichier `calculatrice/calculatrice.zig` est la calculatrice présentée en classe, réorganisée en petites fonctions faciles à tester. Elle lit deux nombres de type `i9` (de -256 à 255), un opérateur et un mode :

- `n` (normal) : un dépassement doit retourner l'erreur `Depassement` au lieu de faire planter le programme;
- `w` (wrapping) : un dépassement recommence de l'autre côté de la plage;
- `s` (saturating) : un dépassement reste bloqué au minimum ou au maximum.

Malheureusement, quelqu'un a introduit plusieurs erreurs dans le code : des erreurs de compilation, des bogues de logique, des plantages, une fonction disparue et un problème avec les fins de ligne Windows. Ton travail est de tout réparer.

> [!info] Le code fourni pour lire et écrire dans le terminal
> Les notes de cours n'expliquent pas la lecture au clavier, alors le début du `main` est fourni, entre les lignes `===== CODE FOURNI =====` et `===== FIN DU CODE FOURNI =====`. Il ne contient aucune erreur, ne le modifie pas. Pour le comprendre :
>
> - `init.io` est l'objet que *Zig* donne au `main` pour faire des entrées et des sorties.
> - La lecture (`stdin`) et l'écriture (`stdout`) passent chacune par un tampon de 1024 octets. `.interface` donne accès aux fonctions de lecture et d'écriture.
> - `stdout.print(...)` écrit dans le tampon, pas directement à l'écran. `flush()` vide le tampon vers l'écran; il faut donc le faire avant d'attendre que l'utilisateur écrive.
> - `takeDelimiter('\n')` lit jusqu'au `\n` et retourne la ligne sans le `\n`, mais avec le `\r` sous Windows. Elle retourne `null` quand il n'y a plus rien à lire, d'où le `orelse`.

#### Démarche

1. **Faire compiler** avec `zig run calculatrice.zig`. Commence par `zig run` : `zig test` ne vérifie pas le `main` au complet, alors certaines erreurs n'apparaissent qu'avec `zig run`.
2. **Faire passer les tests** avec `zig test calculatrice.zig`. Les tests qui peuvent planter sont placés à la fin du fichier.
3. **Tester avec les fichiers d'entrée.** Au lieu de tout taper à la main, tu peux envoyer un fichier au programme :

```bash
# Linux, macOS
zig run calculatrice.zig < entrees/normal.txt
printf '5\r\n3\r\n+\r\nn\r\n' | zig run calculatrice.zig   # simuler une entrée Windows
```

```powershell
# Windows (PowerShell n'accepte pas `<`, on passe donc par cmd)
cmd /c "zig run calculatrice.zig < entrees\normal.txt"
```

|Fichier|Entrées|Dernière ligne attendue|
|:-|:-|:-|
|`normal.txt`|5, 3, +, n|`Resultat : 8`|
|`crlf.txt`|5, 3, +, n (fins de ligne Windows)|`Resultat : 8`|
|`depassement_n.txt`|200, 100, +, n|`Resultat : Erreur : Depassement`|
|`depassement_w.txt`|200, 100, +, w|`Resultat : -212`|
|`depassement_s.txt`|200, 100, +, s|`Resultat : 255`|
|`division_zero.txt`|5, 0, /, n|`Resultat : Erreur : DivisionParZero`|
|`mode_invalide.txt`|5, 3, +, x|`ERREUR : mode invalide`|

> [!warning] Attention
> Avant de corriger le mode normal, lance `depassement_n.txt` une première fois et lis le message : c'est le même plantage que dans l'exercice 2 de la partie 1. Ensuite seulement, corrige-le.

#### Indices

Chaque indice correspond à un message ou à un symptôme. N'ouvre que celui dont tu as besoin.

> [!tip]- `local variable is never mutated`
> C'est la même règle que dans l'exercice 1 de la partie 1.

> [!tip]- `error union ... is ignored`
> Comme une valeur de retour (exercice 1), une erreur possible ne peut pas être ignorée. Une fonction qui peut échouer doit être appelée avec `try` : regarde les autres appels de la même fonction dans le fichier.

> [!tip]- `switch must handle all possibilities`
> Un `switch` sur un `u8` doit couvrir les 256 valeurs. Que doit faire la calculatrice si le mode n'est ni `n`, ni `w`, ni `s` ? Le tableau des fichiers d'entrée donne le résultat attendu pour `mode_invalide.txt`, et la vérification de `tmpMode`, juste au-dessus du `switch`, montre comment l'afficher.

> [!tip]- `use of undeclared identifier`
> Une fonction a disparu. Regarde comment elle est appelée et compare avec ses deux voisines : elle leur ressemble beaucoup. Relis le tableau des opérateurs dans les notes.

> [!tip]- `signed integers must use @divTrunc, @divFloor...`
> La calculatrice arrondit ses divisions vers le bas. Relis l'exercice 2 de la partie 1.

> [!tip]- `not a member of destination error set`
> Une fonction retourne une erreur qui n'est pas dans l'ensemble d'erreurs déclaré dans son type de retour. Regarde la déclaration de `ErreurCalcul`.

> [!tip]- Un test du mode wrapping échoue
> Compare les opérateurs de `calculerWrap` avec ceux du tableau des notes : "wrapping" s'écrit avec `%`, "saturating" avec `|`.

> [!tip]- Les tests `retirerCR` et `lireLigne` échouent, ou `crlf.txt` donne `InvalidCharacter`
> Tu as déjà écrit la solution dans l'exercice 4 de la partie 1. Une fois `retirerCR` corrigée, il faut aussi l'appeler au bon endroit : toute ligne lue passe par `lireLigne`.

> [!tip]- `panic: division by zero`
> Une division par zéro doit devenir l'erreur `error.DivisionParZero`, retournée avant de diviser.

> [!tip]- `panic: integer overflow` dans `calculerNormal`
> Un `i9` peut être assigné à un `i32` sans conversion, et un calcul sur deux `i32` de cette taille ne peut pas déborder. Calcule donc le résultat en `i32`, vérifie qu'il est entre `MIN` et `MAX`, puis reviens en `i9` avec `@intCast`, comme `validerAge` dans les notes. Sinon, retourne `error.Depassement`. Pour la division, continue d'appeler `diviser` : c'est elle qui vérifie la division par zéro.

> [!tip]- Tous les tests passent, mais un fichier d'entrée donne le mauvais résultat
> Les tests ne vérifient pas le `main`. Compare chaque mode avec la fonction qu'il appelle.

## Partie 3 : calculatrice en notation polonaise inverse

En notation polonaise inverse (RPN), l'opérateur est écrit après ses deux opérandes, et il n'y a jamais besoin de parenthèses :

|Notation habituelle|Notation RPN|Résultat|
|:-|:-|:-:|
|`3 + 4`|`3 4 +`|7|
|`(3 + 4) * 2`|`3 4 + 2 *`|14|
|`10 - 3`|`10 3 -`|7|

Pour évaluer une expression, tu lis les mots un à un avec une pile :

- un nombre est empilé;
- un opérateur dépile deux nombres, calcule, puis empile le résultat;
- à la fin, il doit rester exactement un nombre dans la pile : c'est le résultat.

Le fichier `calculatrice/rpn.zig` réutilise ta calculatrice de la partie 2 avec `const calc = @import("calculatrice.zig");`.

> [!info] Partie 2 incomplète ?
> Si ta partie 2 ne fonctionne pas encore, demande le fichier `calculatrice_secours.zig` à l'enseignant, place-le dans le dossier `calculatrice` et suis le commentaire au début de `rpn.zig`.

Sont déjà fournis :

- la `Pile(T, capacite)` des notes de cours, avec `empiler` et `depiler`;
- `Decoupeur`, qui découpe une ligne en mots séparés par des espaces. Sa fonction `suivant` retourne le prochain mot, ou `null` quand il n'en reste plus. Tu l'utilises avec `while (decoupeur.suivant()) |mot| { ... }`, qui fonctionne comme `if (opt) |v|`, mais qui recommence tant que la valeur n'est pas `null`;
- le code de lecture et d'écriture, et les tests.

#### À faire

1. **`sommet` et `estVide`** dans la `Pile` (7 min). `sommet` retourne l'élément du dessus sans le retirer.
2. **`estOperateur`** : copie ta solution de l'exercice 3 de la partie 1.
3. **`evaluer(expression)`** (25 min) :
   - crée une pile `PileNombre` et un `Decoupeur`;
   - pour chaque mot d'un seul caractère qui est un opérateur, dépile `b`, puis `a` (sinon `error.PileVide`), et empile `try calc.calculerNormal(a, b, op)`. Le bloc après `orelse` peut aussi quitter la fonction : `const b = pile.depiler() orelse return error.PileVide;` donne la valeur dépilée, ou retourne l'erreur si la pile est vide;
   - pour tout autre mot, empile `try calc.convertirNombre(mot)`;
   - à la fin, il doit rester exactement un élément, sinon `error.ExpressionInvalide`.
4. **Le `main`** (5 min) : à la place du commentaire `A FAIRE`, appelle `evaluer(ligne)` et affiche `= <valeur>` ou `Erreur : <nom de l'erreur>`.

Valide avec `zig test rpn.zig` (les tests de la partie 2 s'exécutent aussi), puis essaie-la :

```text
$ zig run rpn.zig
Calculatrice RPN (ligne vide pour quitter)
> 3 4 + 2 *
= 14
> 5 0 /
Erreur : DivisionParZero
>
```

> [!tip]- Indice : `10 3 -` donne -7
> L'ordre des opérandes compte. Le deuxième nombre écrit est sur le dessus de la pile : il sort donc en premier.

> [!tip]- Indice : le test avec 17 nombres échoue
> La pile a une capacité de 16. Que retourne `empiler` quand elle est pleine, et est-ce que tu propages cette erreur ?

#### Bonus

Pour ceux qui ont terminé, dans l'ordre suggéré :

1. `evaluerLot(allocator, expressions: []const []const u8) ![]calc.Nombre` évalue plusieurs expressions et retourne un tableau alloué de résultats. Écris aussi ses tests avec `std.testing.allocator`, dont un où une expression échoue, sans fuite de mémoire. C'est l'exercice 7 de la partie 1 appliqué à la calculatrice.
2. Écris une nouvelle fonction `evaluerMode(expression, mode: u8)` qui utilise aussi `calculerWrap` et `calculerSaturation` selon le mode, avec ses propres tests. Ne modifie pas `evaluer` : ses tests doivent continuer de passer.
3. Ajoute les commandes `dup` (copier le dessus de la pile) et `swap` (échanger les deux éléments du dessus).

## Remise et évaluation

Remets ton dossier `atelier-zig` au complet. Avant la remise, lance `zig fmt partie1 calculatrice`.

|Critère|Points|
|:-|:-:|
|**Partie 1** : tests réussis des 7 exercices|25|
|**Partie 2** : tests réussis et erreurs corrigées|32|
|**Partie 2** : résultats des fichiers d'entrée, dont `crlf.txt`|8|
|**Partie 3** : `sommet` et `estVide`|5|
|**Partie 3** : `evaluer`|15|
|**Partie 3** : `main`|5|
|**Qualité** : `zig fmt`, code fourni et tests intacts, aucune ligne `_ = ...;` inutile, aucun contournement (`catch unreachable`, tests modifiés)|10|
|**Bonus**|+5|
|**Total**|100|
