+++
title = "Notes de cours"
weight = 2
+++

## Qu'est-ce que *Zig*

*Zig* est un langage de programmation bas niveau, conçu pour être robuste, efficace, réutilisable et maintenable. Il a été créé par [Andrew Kelley](https://andrewkelley.me/) et annoncé publiquement en 2016. Son objectif était de créer un langage "plus pragmatique que *C*" : conserver le contrôle bas niveau, la portabilité et la simplicité d'exécution de *C*, mais sans préprocesseur ni macros, avec des erreurs explicites et une gestion de la mémoire plus sûre.

#### Positionnement face à *C* et aux autres langages

Comparativement à *C++*, *Zig* ne dépend pas de *C* : il peut s'intégrer avec `libc` (la bibliothèque standard du *C*), mais un programme *Zig* peut très bien être compilé sans elle. Cela ne l'empêche pas de comprendre, interpréter, compiler et lier du *C*. *Zig* peut aussi exporter des fonctions avec l'ABI *C* pour les rendre appelables depuis *C*, *Python*, *Rust*, etc.

|Aspect|*C*|*C++*|*Rust*|*Zig*|
|-:|:-:|:-:|:-:|:-:|
|**Contrôle de la mémoire**|Manuel|Manuel|Vérifié par le compilateur|Manuel mais explicite|
|**Erreurs**|Codes de retour|Exceptions / codes de retour|`Result` / `?`|Valeurs d'erreur obligatoires|
|**Métaprogrammation**|Préprocesseur|Préprocesseur / templates|Macros procédurales|`comptime`|
|**Surcharge d'opérateurs**|Non|Oui|Oui|Non|
|**Interopérabilité avec *C***|Native|Native|Via FFI|Très forte|
|**Compilation multiplateforme**|Chaîne d'outils séparée|Chaîne d'outils séparée|Chaîne d'outils séparée|Intégrée au compilateur|

*Zig* n'a pas de flux de contrôle caché : pas de propriétés implicites, pas de surcharge d'opérateurs, pas d'allocations invisibles, pas de macros ni d'exceptions. Ce qui se passe est ce qui est écrit et ce que tu lis, tout est explicite. Ces critères ne sont pas aléatoires, ils ont été minutieusement sélectionnés dans le but de rendre le code plus clair et de produire des logiciels plus robustes, optimaux et réutilisables.

#### Utilité et cas d'usage

*Zig* n'a pas encore atteint la version 1.0, et sa bibliothèque standard change encore beaucoup. Cela le rend moins attrayant pour de grandes entreprises avec beaucoup d'argent en jeu, mais cela n'a pas empêché une grande communauté open source de se développer autour.

Ce langage est particulièrement adapté aux programmes proches du matériel et sensibles aux performances : outils en ligne de commande, serveurs à faible latence, bases de données, noyaux ou pilotes, systèmes embarqués, logiciels en temps réel, plugins WebAssembly et bibliothèques exposées via l'ABI *C*.

Pour les besoins de ce cours, nous allons utiliser la version 0.17, qui est, en date du 2 octobre 2026, la dernière version publiée.

## Introduction et commandes

#### Installation

Puisque *Zig* est en développement constant, nous allons utiliser [ZVM (Zig Version Manager)](https://www.zvm.app/), qui nous permet d'installer la version voulue facilement et de gérer les futures versions quand elles sortiront.

L'installation de ZVM consiste en une simple commande, selon ton système d'exploitation :

**Windows PowerShell :**

```powershell
irm https://www.zvm.app/install.ps1 | iex
```

**Linux bash :**

```bash
curl https://www.zvm.app/install.sh | bash
```

Après un redémarrage, qui permet de lier le chemin vers l'exécutable de ZVM, tu peux maintenant l'utiliser. ZVM a plusieurs fonctions et outils, mais dans le cadre de ce cours, nous allons seulement utiliser `zvm install` et `zvm use`. Pour en apprendre plus sur les options de ZVM, je te recommande d'utiliser la commande `zvm --help` et de chercher les différents guides sur leur site, car ZVM n'offre pas d'aide-mémoire des options.

Une fois ZVM installé, nous pouvons exécuter ces deux commandes :

```bash
zvm install 0.17.0
zvm use 0.17.0
```

Ces commandes sont plutôt explicites : la première installe *Zig* 0.17.0, avec le compilateur et tous les fichiers de la bibliothèque standard, tandis que la seconde active *Zig* 0.17.0 dans le shell. Pour valider que tout fonctionne, la commande `zig version` doit afficher `0.17.0`.

#### Aide-mémoire des commandes

Comparativement à *C++*, tout en *Zig* passe par le même exécutable. En effet, la commande `zig` agit comme compilateur, outil de build, formateur et gestionnaire de tests. Pour nous aider à nous y retrouver, nous te proposons cet aide-mémoire, qui comporte les commandes dont nous aurons le plus besoin. Pour avoir la liste complète, utilise `zig --help` et `zig <commande> --help`.

|Commande|Rôle|
|:-|:-|
|**Compiler et exécuter un fichier**||
|`zig run main.zig`|Compile et exécute immédiatement|
|`zig run main.zig -- arg1 arg2`|Idem, en passant des arguments au programme (après `--`)|
|`zig test main.zig`|Exécute les blocs `test` du fichier|
|**Compiler un projet**||
|`zig build`|Compile le projet|
|`zig build run`|Compile et exécute (si `build.zig` définit une étape `run`)|
|`zig build test`|Exécute les tests du projet|
|`zig build -Doptimize=ReleaseSafe`|Compile avec un mode d'optimisation précis|
|`zig build -Dtarget=x86_64-windows`|Compile pour une autre plateforme|
|**Autres outils**||
|`zig fmt fichier.zig`|Reformate le code selon le style officiel|
|`zig std`|Ouvre la documentation de la bibliothèque standard dans le navigateur|
|`zig targets`|Liste les plateformes de compilation disponibles|
|`zig zen`|Affiche le "Zen de *Zig*"|

Pour la suite des notes de cours, je te recommande vraiment de te familiariser avec certaines de ces commandes, afin d'être capable de tester le code présenté.

## Syntaxe et types de base

#### Hello, World

*Zig* a plusieurs particularités dans son langage, donc je pense que la meilleure façon de commencer est avec le classique :

```zig
const std = @import("std");

pub fn main() void {
    const world = "World";
    std.debug.print("Hello, {s}\n", .{world});
}
```

Ce code affiche "Hello, World" dans le terminal. Bien qu'il semble simple, il cache beaucoup de complexité, donc examinons-le.

- `@import(...)` : importe un module ou un fichier à partir de son nom. Toutes les fonctions implémentées par le compilateur, et non par la bibliothèque standard, commencent par `@`.
- `const std = @import("std");` : associe la constante `std` à la bibliothèque standard. Pour accéder à un composant de la bibliothèque, tu dois donc écrire `std.quelque_chose`.
- `pub` : rend la fonction publique, ce qui permet de la voir à travers une importation au lieu de la limiter au fichier actuel. Le compilateur en a besoin pour trouver la fonction `main`.
- `fn main() void` : définit une fonction nommée `main` qui retourne `void` (donc rien).
- `const world = "World";` : le type de la constante (dans ce cas, `*const [5:0]u8`, utilisé comme `[]const u8`) est deviné par le compilateur à partir de la valeur d'initialisation. Nous aurions aussi pu écrire `const world: []const u8 = "World";` pour indiquer le type explicitement.
- `std.debug.print` : formate une chaîne de caractères et l'affiche dans le terminal, sur la sortie d'erreur (`stderr`).
- `{s}` : indique au formateur que la valeur à cette position est une chaîne de caractères. `{d}` est pour les nombres, et `{}` pour les booléens.
- `.{world}` : ceci s'appelle un [tuple](https://zigtutorial.org/tuples/). La façon la plus simple de l'expliquer est une liste d'arguments de types différents qui existe uniquement à la compilation. Nous y reviendrons plus tard.

Cet exemple en contenait beaucoup d'un seul coup, donc allons-y plus doucement.

#### Variables

En *Zig*, une variable peut être déclarée soit avec `const`, soit avec `var`. Contrairement à *C*, où il est possible de supprimer le caractère constant d'une variable à l'aide d'astuces liées aux pointeurs, le compilateur *Zig* empêche ce genre d'astuces, car les constantes en *Zig* peuvent être éliminées lors de l'optimisation. De plus, même si l'on utilise une astuce pour les modifier, cela entraîne un comportement indéfini. Aussi, *Zig* préfère par convention les `const`, donc si tu as une `var` que tu ne modifies pas, le compilateur la rejette.

En général, le type de la variable est inféré par le compilateur selon la valeur que tu lui assignes, mais tu peux le spécifier toi-même en écrivant `: <type>` après le nom de la variable. Parlant de types, *Zig* en compte plusieurs, et nous les explorerons au fur et à mesure. Pour le moment, nous allons présenter les classiques :

|Catégorie|Types|
|:-|:-|
|Booléen|`bool`|
|Entiers signés|`i8`, `i16`, `i32`, `i64`, `i128`, `isize`|
|Entiers non signés|`u8`, `u16`, `u32`, `u64`, `u128`, `usize`|
|Nombres à virgule|`f16`, `f32`, `f64`, `f80`, `f128`|

*Zig* offre aussi des entiers de taille spécifique, avec la syntaxe `iN` et `uN`. Ainsi, `i7` et `u200` sont tout à fait valides. Il y a des limites, par contre : de 0 bit jusqu'à 65535 bits. La majorité de ces types sont arrondis à l'octet, et les bits non utilisés sont considérés comme du "padding".

Ceux-ci sont les plus simples à comprendre pour le moment. Évidemment, tout ce qui est `struct`, `enum`, `union`, pointeur ou autre est aussi un type valide, mais nous les explorerons plus tard.

Il y a aussi deux préfixes de types : `?` pour les optionnels et `!` pour les erreurs. Ainsi, `?u64` veut dire "un entier non signé qui peut être `null` au lieu d'une valeur", et `!f64` veut dire "soit un ensemble d'erreurs (plus de détails plus tard), soit un nombre à virgule de 64 bits". Fais attention à ne pas confondre `?` avec `undefined`. Nous t'invitons à regarder le code ci-dessous pour plus de détails :

```zig
const std = @import("std");

pub fn main() void {
    const age = 25; // type inféré par le compilateur
    const prix: f64 = 19.99; // type explicite
    const petit: u7 = 100; // entier de 7 bits (0 à 127)
    // la prochaine est une slice, plus de détails dans la section sur la mémoire
    const nom: ?[]const u8 = null; // optionnel : une valeur ou null

    var compteur: u32 = 0; // var : peut être modifiée
    compteur += 1;

    var plus_tard: i32 = undefined; // pas encore initialisée
    plus_tard = 42;

    std.debug.print("{d} {d} {d} {} {d} {d}\n", .{ age, prix, petit, nom == null, compteur, plus_tard });
}
```

*Zig* recommande d'utiliser le `snake_case` pour le nom des variables.

#### Opérateurs

Bien que *Zig* n'offre pas de surcharge d'opérateurs, les types de base viennent avec un riche écosystème d'opérateurs par défaut :

|Opérateurs|Description|Types concernés|
|:-|:-|:-|
|`+`, `-` (`a - b`), `-` (`-a`), `*`|Opérateurs arithmétiques, avec détection du dépassement (voir ci-dessous)|Types numériques|
|`/`, `%`|Opérateurs de division|Entiers non signés et nombres à virgule uniquement|
|`+%`, `-%`, `*%`|Opérateurs "wrapping" : atteindre le maximum retourne au début|Types numériques|
|`+\|`, `-\|`, `*\|`|Opérateurs "saturating" : atteindre le maximum bloque au maximum|Types numériques|
|`==`, `!=`, `>`, `<`, `>=`, `<=`|Opérateurs de comparaison|Types numériques, booléens et autres types comparables|
|`and`, `or`, `!` (`!a`)|Opérateurs logiques|Booléens|
|`&`, `\|`, `^`, `~` (`~a`), `<<`, `>>`|Opérateurs "bitwise"|Entiers uniquement|

*Zig* est plutôt strict sur ce qui se passe quand le résultat d'une opération dépasse ce que le type peut contenir. Si le compilateur peut le voir à la compilation, c'est une erreur de compilation. Sinon, tout dépend du mode d'optimisation (le `-Doptimize` de l'aide-mémoire). En `Debug` et `ReleaseSafe`, le dépassement est détecté à l'exécution et le programme plante. En `ReleaseFast` et `ReleaseSmall`, le compilateur suppose qu'il n'arrive jamais, et le résultat est un comportement indéfini. C'est pour cette raison que `+%` et `+|` existent : ils te permettent de choisir toi-même ce qui arrive (retour au début ou blocage au maximum), peu importe le mode de compilation. Pour plus de détails, voir [ce lien](https://zigtutorial.org/integer-overflow/).

Nous pouvons aussi remarquer qu'il n'est pas vraiment possible de diviser un entier signé avec ces opérateurs. Pour ce faire, il faut utiliser l'une des fonctions implémentées par le compilateur, dont `@divTrunc`, `@divFloor`, `@rem` et `@mod`.

Une bonne partie de ces opérateurs peuvent être appliqués "sur place" avec le signe `=` à la fin, comme `+=` ou `-%=`.

D'autres opérateurs existent, mais ceux-ci sont les plus importants pour commencer.

#### Fonctions

Tous les langages implémentent des fonctions d'une façon ou d'une autre, et tous le font légèrement différemment. Pour cette raison, je crois que la meilleure façon de présenter les fonctions est de les comparer à *C++* :

1. Les paramètres ne peuvent pas être modifiés, ils sont tous considérés comme `const`. Si tu souhaites modifier la valeur chez l'appelant, tu dois passer un pointeur (`*i32`).
2. Tu ne peux pas ignorer un argument d'une fonction. Si tu n'en as pas besoin, tu dois le rejeter explicitement.
3. Aucune surcharge et aucun paramètre par défaut : un nom veut dire une fonction, et ce que tu écris est ce qui se passe.
4. Tu ne peux pas ignorer la valeur de retour. Il y a deux raisons à cela : premièrement, cela évite des oublis, et deuxièmement, comme les erreurs sont retournées, le langage te force à les gérer et non à les ignorer.
5. L'ordre de définition des fonctions n'a pas d'importance dans le fichier. En *C++*, quelque chose doit être défini avant d'être utilisé; en *Zig*, tant que la définition existe dans le fichier, c'est correct.

```zig
const std = @import("std");

pub fn main() void {
    _ = retOne(true); // tu dois quand même faire quelque chose avec le retour, même si tu n'en as pas besoin; dans cet exemple, nous le rejetons
    var a = addOne(1);
    incr(&a);
    std.debug.print("{d}\n", .{a});
}

fn incr(p: *u32) void {
    p.* = p.* + 1; // plus de détails sur les pointeurs un peu plus tard
}
fn retOne(useless: bool) u32 {
    _ = useless; // rejette le paramètre que tu n'utilises pas
    return 1;
}
fn addOne(v: u32) u32 {
    return v + 1;
}
```

*Zig* recommande d'utiliser le `camelCase` pour le nom des fonctions, et le `PascalCase` si elles retournent un type (plus de détails dans la section sur `comptime`).

#### Structures

*Zig* n'a ni classe ni héritage. Au lieu de cela, pour stocker plusieurs données, tu utilises des structures. Il y a trois sortes de structures :

- une `struct` ordinaire, avec plusieurs champs, mais dont l'ordre n'est pas garanti par le compilateur, qui peut le changer;
- une `extern struct`, qui utilise l'ordre de *C* pour communiquer avec du code non écrit en *Zig*;
- une `packed struct`, où chaque bit est utilisé sans aucun "padding" ni alignement entre les champs : le compilateur utilise l'entier dont la taille correspond à la somme des bits des champs et utilise des opérateurs "bitwise" pour extraire les valeurs.

Un champ est défini par un nom, suivi d'une spécification de type obligatoire, puis d'une valeur par défaut si désirée. À la fin d'un champ, au lieu de mettre un `;`, tu dois mettre une virgule. Tu peux aussi mettre des variables dans ta structure : une `const` est partagée mais non modifiable, et une `var` est partagée et modifiable, de façon similaire à `static` en *C++*. Pour expliquer simplement, les champs font partie de la structure, tandis que les variables et les constantes font partie de l'espace de noms (namespace) de la structure.

Nommer une structure est similaire à une importation : tu dois initialiser une constante avec la structure.

Il y a plusieurs façons d'initialiser une structure. Tu peux regarder le code ci-dessous pour deux exemples (tous les résultats en commentaire ont été calculés sur un ordinateur 64 bits; selon ton architecture, ils peuvent changer) :

```zig
const std = @import("std");

const Foo = struct {
    const valeur: i256 = -1; // i256 pour démontrer que valeur ne sera pas dans la structure
    a: bool = true,
    b: u30,
    c: bool,
};
const Bar = extern struct {
    var valeur: i256 = 100;
    a: bool,
    b: u32, // u30 est invalide dans une structure externe, car C n'a pas d'équivalent
    c: bool,
};
const Baz = packed struct {
    a: bool,
    b: u30,
    c: bool,
};

pub fn main() void {
    std.debug.print(
        "Foo : taille = {d}, alignement = {d}\n",
        .{ @sizeOf(Foo), @alignOf(Foo) },
    ); // Foo : taille = 8, alignement = 4

    std.debug.print(
        "Bar : taille = {d}, alignement = {d}\n",
        .{ @sizeOf(Bar), @alignOf(Bar) },
    ); // Bar : taille = 12, alignement = 4

    std.debug.print(
        "Baz : taille = {d}, alignement = {d}\n",
        .{ @sizeOf(Baz), @alignOf(Baz) },
    ); // Baz : taille = 4, alignement = 4

    std.debug.print("Foo.valeur = {d}\n", .{Foo.valeur});

    std.debug.print("Bar.valeur avant = {d}\n", .{Bar.valeur});
    Bar.valeur = 200;
    std.debug.print("Bar.valeur après = {d}\n", .{Bar.valeur});

    const foo = Foo{ .b = 10, .c = false };
    std.debug.print(
        "Instance de Foo : a = {}, b = {d}, c = {}\n",
        .{ foo.a, foo.b, foo.c },
    );

    const bar: Bar = .{ .a = false, .b = 5, .c = true };
    std.debug.print(
        "Instance de Bar : a = {}, b = {d}, c = {}\n",
        .{ bar.a, bar.b, bar.c },
    );
}
```

Tu peux mettre des fonctions dans une structure, mais ce sont des fonctions ordinaires qui vivent dans l'espace de noms de la structure. Il n'y a ni syntaxe spéciale pour les méthodes, ni mot-clé `this`. Par contre, quand le premier paramètre d'une fonction est du type de la structure (ou un pointeur vers celui-ci), *Zig* permet de l'appeler avec un point : `compteur.incrementer()` au lieu de `Compteur.incrementer(&compteur)`. C'est aussi pourquoi `self` n'est pas un mot-clé : c'est seulement le nom habituel que l'on donne au premier paramètre. Pour modifier l'instance, ce paramètre doit être un pointeur (`*Compteur`), et la variable sur laquelle tu appelles la fonction doit être une `var`. Le code suivant montre les deux écritures :

```zig
const std = @import("std");

const Compteur = struct {
    valeur: u32,

    fn incrementer(self: *Compteur) void { self.valeur += 1; }

    fn afficher(self: *const Compteur) void {
        std.debug.print("Valeur : {d}\n", .{self.valeur});
    }
};

pub fn main() void {
    var compteur = Compteur{ .valeur = 10 };
    const compteurConst = Compteur{ .valeur = 20 };

    std.debug.print("Valeur initiale : {d}\n", .{compteur.valeur});

    // Appel explicite de la fonction avec le pointeur
    Compteur.incrementer(&compteur);
    std.debug.print("Après le premier appel : {d}\n", .{compteur.valeur});

    // Appel à travers l'instance
    compteur.incrementer();
    std.debug.print("Après le deuxième appel : {d}\n", .{compteur.valeur});

    // Une fonction qui accepte un pointeur constant
    Compteur.afficher(&compteurConst);

    // Appel à travers une instance constante
    compteurConst.afficher();

    // ERREUR : impossible de modifier une instance constante
    // compteurConst.incrementer();
}
```

*Zig* recommande d'utiliser le `PascalCase` pour le nom des structures et des autres types.

#### Flux de contrôle

La syntaxe des flux de contrôle de base (`if`, `while`, `for` et `switch`) ressemble à celle de *C++*, donc nous allons nous concentrer sur ce qui est différent :

1. `if`, `while` et `switch` sont des expressions, elles retournent donc une valeur. `const parite = if (n % 2 == 0) "pair" else "impair";` est donc valide.
2. Un `switch` doit être exhaustif : chaque valeur possible doit être couverte, sinon il faut une branche `else`. Il n'y a pas de passage implicite à la branche suivante, donc on n'a pas besoin de `break`. Les plages de valeurs utilisent `...` et incluent la fin : `1...3` veut dire 1, 2 et 3.
3. Pas de `for (;;)` ni de `do while`. Le `for` parcourt une séquence, et le `while` peut recevoir une expression de continuation, qui s'exécute à chaque tour : `while (i < 10) : (i += 1)`. `break` et `continue` existent encore.
4. Les captures `|x|`. Le `for` donne la valeur courante entre barres verticales : `for (0..5) |i|` répète avec `i` de 0 à 4 (dans un `for`, les plages utilisent `..` et excluent la fin, contrairement au `switch`). Cette capture est aussi utilisée pour les optionnels comme `?u32` : `if (opt) |v|` exécute le bloc uniquement si `opt` n'est pas `null`, et `v` contient alors la valeur. Comme pour les arguments d'une fonction, *Zig* refuse une capture inutilisée. Si tu n'en as pas besoin, écris `|_|`.

```zig
const std = @import("std");

pub fn main() void {
    // for sur une plage, avec un switch comme expression
    for (0..5) |i| {
        const taille = switch (i) {
            0 => "zéro",
            1...3 => "petit",
            else => "grand", // obligatoire : switch exhaustif
        };
        std.debug.print("{d} : {s}\n", .{ i, taille });
    }

    // while avec expression de continuation
    var n: u32 = 1;
    while (n < 100) : (n *= 2) {}

    // capture sur un optionnel
    const opt: ?u32 = if (n > 50) n else null;
    if (opt) |v| {
        std.debug.print("n = {d}\n", .{v});
    } else {
        std.debug.print("n est trop petit\n", .{});
    }
}
```

#### Pointeurs, tableaux et slices

Nous les avons utilisés tout au long des notes de cours sans jamais les expliquer, donc je pense qu'il est temps de te présenter les pointeurs en *Zig*. La syntaxe d'un pointeur est plutôt simple : `*T` pour son type, `&x` pour créer une référence et `p.*` pour la déréférencer. Bien que la syntaxe soit simple, *Zig* impose quelques règles plutôt différentes de celles de *C* ou *C++*. Par exemple, un pointeur ne peut pas être `null` à moins de le dire explicitement avec `?*T`, et tu ne peux pas faire d'arithmétique sur un pointeur `*T`.

Un pointeur `*const T` est considéré comme en lecture seule, tandis qu'un pointeur `*T` est en lecture-écriture. C'est cette règle qui nous permet de faire une fonction qui fonctionne aussi sur des variables constantes.

Aussi, bien que l'on doive utiliser `p.*` pour déréférencer, *Zig* nous permet d'écrire simplement `p.valeur`, sans flèche (`->`) comme en *C++*.

---

Un tableau est très similaire à celui de *C++*. La syntaxe du type est `[N]T`, où `N` est connu à la compilation. `[3]u8` et `[4]u8` sont donc considérés comme des types différents. Pour l'initialiser, tu peux aussi écrire `[_]u8{1, 2, 3}` pour laisser le compilateur compter le nombre d'éléments. Un tableau est considéré comme une seule valeur, donc le passer copie chaque élément. Un tableau en *Zig* ne devient donc jamais un pointeur silencieusement, comme cela peut arriver en *C++*; si tu veux un pointeur vers un tableau, tu dois écrire `*[N]T` explicitement. Un tableau a un champ `len` qui te donne sa taille; celle-ci est une constante et ne peut pas changer.

Il existe aussi `[*]T`, mais c'est plus un pointeur vers plusieurs éléments, dont on ne connaît pas la taille totale, qu'un tableau. En effet, contrairement à *C*, *Zig* fait la distinction entre un pointeur vers un élément et un pointeur vers plusieurs éléments, et la slice rend cette distinction très visible.

---

Une slice `[]T` est un pointeur plus une longueur, donc on sait où elle finit. C'est le point central, car *C* est connu pour avoir eu plusieurs problèmes avec ses chaînes de caractères, qui sont terminées par un `\0` (null-terminated). Si un client ne met pas de `\0` à la fin de son texte, cela peut créer des problèmes très graves. *Zig* contourne ce problème en envoyant à la fois le pointeur et la taille, donc le programme sait où arrêter de lire sans dépendre d'un `\0`. Un fait important est qu'une slice n'est pas propriétaire de la mémoire : elle n'est qu'une vue à l'intérieur. Si le vrai propriétaire de la mémoire décide de la libérer, la slice devient invalide.

Créer une slice est assez simple : tu prends un tableau ou un pointeur et tu écris `var s = ptr[debut..fin]`, ou `var s = ptr[debut..]` si tu souhaites aller jusqu'à la fin.

Comme pour les opérateurs mathématiques, la sécurité d'une slice dépend de l'optimisation choisie à la compilation. Dans une compilation en mode sécuritaire (`Debug` et `ReleaseSafe`), tout accès à une slice est vérifié ("bounds-checked"). Un index hors des limites est donc détecté et le programme plante. Autrement, c'est un comportement indéfini.

Dans la section "Hello, World", nous avons vu une variable de type chaîne de caractères; il est temps de l'expliquer. Contrairement à *C++*, où l'on a `std::string`, ou à *C*, qui a `const char *`, *Zig* n'a pas de type dédié aux caractères. Le texte en *Zig* est donc un tableau ou une slice. En général, les littéraux de chaîne, donc le texte écrit dans le code et connu à la compilation, sont stockés comme des `*const [N:0]u8` et utilisés en tant que `[]const u8`. Le `:0` veut simplement dire qu'il y a un élément de plus que `N`, qui est un terminateur nul (`\0`).

Tu peux utiliser `for (slice) |elem|` pour parcourir les éléments d'un tableau ou d'une slice.

#### Mémoire et cycle de vie

Là, nous allons commencer à vraiment utiliser la bibliothèque standard de *Zig*. Bien que nous en verrons une partie importante, je te conseille d'explorer `zig std` pour te familiariser avec *Zig* et voir tout ce qu'il offre.

Contrairement à d'autres langages qui gèrent la mémoire automatiquement, *Zig* laisse toute cette responsabilité au programmeur. Cela ne veut pas dire que le langage ne t'aide aucunement, bien au contraire : *Zig* a fait des efforts considérables pour rendre la gestion de la mémoire facile et intuitive. Par exemple, au lieu d'avoir un allocateur global avec `new` ou `malloc`, quand une fonction en *Zig* a besoin d'allouer de la mémoire, on lui passe généralement un allocateur en argument. Cette convention a pour but que le programmeur sache quelle fonction alloue vraiment de la mémoire, et de rendre explicite qui est responsable de la libérer à la fin.

Un allocateur est une structure équipée de pointeurs vers des fonctions qui permettent d'allouer et de libérer de la mémoire. *Zig* en propose plusieurs dans sa bibliothèque standard, mais nous pouvons aussi faire nos propres allocateurs. Le choix de l'allocateur dépend de nos besoins : certains sont conçus pour le débogage, d'autres pour la performance, et il y en a même qui permettent de limiter les allocations à une zone de mémoire prédéfinie.

Voici une liste des allocateurs que *Zig* offre par défaut :

|Allocateur|Spécialité|
|:-|:-|
|`std.heap.page_allocator`|Demande une page de mémoire directement au système d'exploitation (thread-safe)|
|`std.heap.smp_allocator`|Allocateur conçu pour `ReleaseFast` (thread-safe)|
|`std.heap.c_allocator`|Enveloppe ("wrapper") de l'allocateur de la bibliothèque standard de *C* (nécessite de lier `libc`)|
|`std.heap.wasm_allocator`|Petit allocateur rapide, conçu pour WebAssembly|
|`std.heap.FixedBufferAllocator`|Allocateur sur une région de mémoire que tu lui donnes seulement|
|`std.testing.allocator`|Utilisé durant les tests pour vérifier que toute la mémoire a été correctement libérée|

Tu as aussi des enveloppes ("wrappers") comme `std.heap.SafeAllocator`, qui te permettent de choisir un allocateur et de lui rajouter de la sécurité, dont un rapport complet de toutes les fuites de mémoire détectables, entre autres.

*Zig* offre aussi les mots-clés `errdefer` et `defer`. `errdefer` exécute le code qui le suit juste avant de quitter son contexte, seulement si celui-ci retourne une erreur, tandis que `defer` l'exécute avant de quitter son contexte, que ce soit avec une erreur ou normalement. Ces deux mots-clés sont vraiment pratiques : par exemple, ils permettent de libérer une allocation de mémoire si une autre partie d'une fonction échoue, sans devoir faire de complexes machines à états, ce qui réduit le risque de fuites de mémoire.

```zig
const std = @import("std");

fn creerTableau(allocator: std.mem.Allocator) ![]u32 {
    // Alloue la mémoire pour 5 éléments.
    const tableau = try allocator.alloc(u32, 5);
    errdefer allocator.free(tableau);

    // Initialise les éléments.
    @memset(tableau, 0);

    // D'autres opérations pourraient échouer ici.

    return tableau;
}

pub fn main() !void {
    // Réserve 1024 octets sur la pile.
    var buffer: [1024]u8 = undefined;

    // Crée un allocateur à partir de notre tampon.
    var fixed_allocator = std.heap.FixedBufferAllocator.init(&buffer);
    const allocator = fixed_allocator.allocator();

    // Alloue notre tableau.
    const tableau = try creerTableau(allocator);
    defer allocator.free(tableau);

    // Modifie et affiche le tableau.
    tableau[0] = 10;
    tableau[1] = 20;
    tableau[2] = 30;

    std.debug.print("Tableau : {any}\n", .{tableau});
}
```

#### Erreurs

En *Zig*, les erreurs ne sont pas des exceptions comme en *C++*, mais bien des valeurs retournées par la fonction. En *C++*, n'importe quelle fonction peut lever une erreur sans que rien dans sa signature l'indique; en *Zig*, tu le vois dans le type de retour, avec le signe `!`. Cela contribue à une bonne gestion des erreurs, car tu ne peux pas les oublier par accident.

Ce système comporte plusieurs pièces importantes, par contre. `const ErreurMath = error{ DivisionParZero };` crée un groupe d'erreurs contenant l'erreur `DivisionParZero`. Tu peux préciser les erreurs possibles retournées par une fonction, avec `fn faireQuelqueChose() ErreurMath!u32` ou `fn faireQuelqueChose() error{DivisionParZero}!u32`, ou tu peux laisser le compilateur générer le groupe lui-même, sans le préciser, avec `fn faireQuelqueChose() !u32`.

Dans une fonction, tu peux retourner une erreur avec `return error.DivisionParZero` ou `return ErreurMath.DivisionParZero`. Les deux compilent.

Pour gérer une fonction qui retourne une erreur, tu as plusieurs choix :

- Utiliser `try faireQuelqueChose()` retourne l'erreur directement (propagation de l'erreur).
- Utiliser `faireQuelqueChose() catch 0;` pour mettre une valeur par défaut. Les optionnels comme `?u32` ont `orelse` comme équivalent.
- Choisir une valeur selon l'erreur : `faireQuelqueChose() catch |e| switch (e) { error.DivisionParZero => 99, }`.
- Utiliser un `if` pour gérer manuellement les deux situations : `if (faireQuelqueChose()) |v| {...} else |e| { std.debug.print("{s}", .{@errorName(e)}); }`.

En mode `Debug`, si une erreur est retournée dans `main`, le programme affiche le chemin de `return` que l'erreur a parcouru avant d'arriver à `main`, ce qui permet de déboguer le code plus facilement. Pour que cela fonctionne, évidemment, la fonction `main` doit pouvoir retourner une erreur, sous la forme `!void`.

Ce système est très efficace, mais il a une limitation majeure comparativement à d'autres langages comme *Rust* avec ses `Result` : l'erreur ne peut pas transporter de données. Une erreur comme `error.NotFound` ne peut pas porter avec elle le chemin du fichier qu'elle n'a pas trouvé. Tu dois transférer toi-même ces données si tu en as besoin. En échange, toute erreur est exhaustive, et le compilateur te force à couvrir tous les cas dans un `switch`. Ajouter une erreur dans une fonction est donc détecté à la compilation, ce qui évite qu'une erreur soit oubliée par accident.

```zig
const std = @import("std");

const ErreurAge = error{
    Negatif,
    TropVieux,
};

fn validerAge(age: i32) ErreurAge!u8 {
    if (age < 0) return error.Negatif;
    if (age > 150) return error.TropVieux;
    return @intCast(age);
}

// Le type de retour `!u8` laisse le compilateur déduire l'ensemble d'erreurs
fn lireAge(texte: []const u8) !u8 {
    const n = try std.fmt.parseInt(i32, texte, 10); // propage l'erreur si le texte est invalide
    return validerAge(n);
}

pub fn main() void {
    // catch : valeur par défaut en cas d'erreur
    const a = lireAge("25") catch 0;
    std.debug.print("a = {d}\n", .{a});

    // catch avec capture : on peut inspecter l'erreur
    const b = lireAge("abc") catch |err| {
        std.debug.print("Erreur : {s}\n", .{@errorName(err)});
        return;
    };
    std.debug.print("b = {d}\n", .{b});
}
```

## Comptime, génériques et interaction avec *C*

#### Comptime et génériques

Le mot-clé `comptime` veut dire "doit être connu pendant la compilation". Un type est une valeur comme une autre, donc une fonction peut en recevoir et en retourner. C'est ce qui remplace les `template` de *C++* et les macros de *C*, sans syntaxe spéciale.

```zig
fn maximum(comptime T: type, a: T, b: T) T {
    return if (a > b) a else b;
}
```

Le premier paramètre est un type, et les deux autres l'utilisent. Le compilateur génère une version de la fonction pour chaque `T`. Si `T` ne supporte pas `>`, c'est une erreur de compilation.

Une fonction peut aussi retourner un type :

```zig
fn Pile(comptime T: type, comptime capacite: usize) type {
    return struct {
        const Self = @This(); // le type de la structure en cours de définition

        donnees: [capacite]T = undefined,
        taille: usize = 0,

        fn empiler(self: *Self, valeur: T) !void {
            if (self.taille == capacite) return error.Pleine;
            self.donnees[self.taille] = valeur;
            self.taille += 1;
        }

        fn depiler(self: *Self) ?T {
            if (self.taille == 0) return null;
            self.taille -= 1;
            return self.donnees[self.taille];
        }
    };
}

const PileDeInt = Pile(i32, 10);
```

`PileDeInt` est une structure avec un tableau de 10 `i32` et deux fonctions écrites pour ce type. Elle porte un nom en `PascalCase`, comme tout type.

Enfin, `@typeInfo` permet d'analyser un type pendant la compilation :

```zig
const std = @import("std");

const Etudiant = struct {
    nom: []const u8,
    age: u8,
    actif: bool,
};

fn afficherChamps(valeur: anytype) void {
    const info = @typeInfo(@TypeOf(valeur)).@"struct";

    inline for (info.fields) |champ| {
        std.debug.print("{s}\n", .{champ.name});
    }
}
```

`anytype` accepte n'importe quel type. Le `inline for` déroule la boucle à la compilation, parce que la liste des champs n'existe qu'à ce moment-là.

Ce sujet est vaste, alors voici [un lien](https://learningzig.org/lessons/19-generics-and-anytype) pour aller plus loin.

#### Interaction avec *C*

Dans les anciennes versions de *Zig*, il y avait les fonctions `@cImport` et `@cInclude`, et plusieurs tutoriels en ligne les utilisent encore. Fais bien attention, car ces deux fonctions ont été retirées dans la version 0.17, et les options du `build.zig` comme `std.Build.Step.TranslateC` sont maintenant obsolètes.

Pour importer du *C*, nous utilisons maintenant la commande `zig translate-c`. Elle prend du code *C* et le traduit en *Zig*, mais elle affiche le résultat dans le terminal. Il faut donc rediriger la sortie standard (`stdout`) dans un fichier, que tu peux ensuite importer comme n'importe quel fichier *Zig* :

```bash
zig translate-c header.h > header.zig
```

```zig
const c = @import("header.zig");
```

Comme le fichier traduit ne fait que déclarer les fonctions, il faut aussi lier la bibliothèque *C* au moment de l'exécution, par exemple avec `zig run main.zig -lc`.

Il y a aussi quelques options que tu peux ajouter à la commande :

|Option|Exemple|Description|
|:-|:-|:-|
|`-I`|`-I./include`|Ajoute un chemin dans lequel ton fichier *C* pourrait avoir besoin d'un `#include`|
|`-D`|`-DDEBUG=1`|Ajoute la définition `DEBUG` avec une valeur de 1|
|`-cflags ... --`|`-cflags -fshort-enums --`|Passe des arguments au compilateur *C*|
|`-target`|`-target x86_64-macos-gnu`|Traduit pour une plateforme spécifique|

Tu peux aussi écrire toi-même la déclaration, avec le mot-clé `extern "c"`, pour dire que la fonction vient d'une source externe (cet exemple doit être exécuté avec `zig run main.zig -lc`) :

```zig
extern "c" fn puts(s: [*:0]const u8) c_int;

pub fn main() void {
    _ = puts("Salut depuis C");
}
```

Dans l'autre sens, rendre ton code *Zig* utilisable depuis *C* est assez simple. Le mot-clé `export` rend une fonction atteignable à partir de *C*. Il faut ensuite compiler le projet en tant que bibliothèque, avec `zig build-lib mathtest.zig` (statique) ou avec l'option `-dynamic` (dynamique).

```zig
export fn add(a: c_int, b: c_int) c_int { return a + b; }
```

Dans les deux directions, *Zig* essaie de rendre l'interaction la plus agréable possible, en offrant des types spécifiques comme `c_int`, `c_uint`, `c_long`, `c_char` et autres.

## Conclusion

Nous avons fait une exploration plutôt profonde de la syntaxe de *Zig*, ainsi que de certaines fonctionnalités plus avancées. Les fichiers de projet comme `build.zig` et une grande partie de la bibliothèque standard sont hors de la portée de ces notes, donc je te recommande de continuer à te renseigner et à approfondir tes connaissances.

Merci d'avoir lu jusqu'à la fin.

**Bibliographie**

- https://izrino.github.io/zig-docs/en/0.17.0/
- https://ziglang.org/documentation/0.17.0/
- https://ziglang.org/learn/overview/
- https://assets.theregister.com/2026/05/28/202616/
- https://en.wikipedia.org/wiki/Zig_(programming_language)

**Vidéos YouTube à voir**

- https://www.youtube.com/watch?v=kxT8-C1vmd4
- https://www.youtube.com/watch?v=dYGSPyp41vY
- https://www.youtube.com/watch?v=pnnx1bkFXng
