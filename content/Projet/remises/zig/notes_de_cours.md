+++
title = "Notes de cours"
weight = 2
+++

## Qu'est-ce que Zig

Zig est un language de programmation bas niveau, concu pour etre rebuste, efficace, reutilisable et maintenable. Il a ete cree par [Andrew Kelley](https://andrewkelley.me/) et annonce publiquement en 2016. Son objectif etait de creer un language "plus pragmatique que C" : conserver le controle bas niveau, la portabilite et la simplicite d'execution de C, mais sans preprocesseur ni macros, avec des erreurs explicites et une gestion de la memoire plus sure.

#### Positionnement face a C et autres languages

Comparativement au CPP, Zig ne depend pas de C : il peut s'integrer avec libc (la bibliotheque standard du C), mais un programme Zig peut tres bien compile sans elle. Cela ne l'empeche pas de comprendre, interpreter, compiler et linker du C. Zig peut aussi exporter des fonctions avec l'ABI C pour les rendres appelable depuis C, Python, Rust, etc.

|Aspect|C|C++|Rust|Zig|
|-:|:-:|:-:|:-:|:-:|
|**Controle memoire**|Manuel|Manuel|Verifie par le compilateur|Manuel mais explicite|
|**Erreurs**|Codes de retour|Exceptions / code de retour|Result / ?| Valeurs d'erreur obligatoires|
|**Metaprogrammation**|preprocesseur|preprocesseur / templates|macros procedurales|comptime|
|**Surcharge d'operateurs**|Non|Oui|Oui|Non|
|**Interoperabilite C**|Native|Native|Via FFI|Tres forte|
|**Compilation multiples platformes**|Chaine d'outils separee|Chaine d'outils separee|Chaine d'outils separee|Integree au compilateur|

Zig n'a pas de flux de controle cache : Pas de proprietes implicites, pas de surcharge d'operateurs, pas d'allocations invisibles, pas de macros ni d'expeptions. Ce qui ce passe est ce qui est ecrit et ce que tu lis, tout est explicite. Ces critere ne sont pas aleatoire, il ont ete minusieusement selectionner dans le buts de rendre le code plus claire et produire  des logiciels plus robustes, optimaux et reutilisables.

#### Utilite et cas d'usage

Zig n'a pas encore atteint la version 1.0, et sa bibliotheque standard change encore beaucoup. Cela la rend moins attraillante pour de grandes entreprises avec beaucoup d'argent en jeu, mais cela n'a pas empecher une grande communauter open-source a se developper autour.

Ce language est particulierement adapte aux programmes proches du materiel et sensibles aux performances : outils de ligne de commande, serveurs a faible latence, bases de donnees, noyaux ou pilotes, systemes embarques, logiciels temps reel, plugins WebAssembly et bibliotheques exposees via l'ABI C.

Pour le bien de ce cours, nous allons utiliser la version 0.17 qui est, en date du 2 octobre 2026, la derniere version publier.

## Introduction et commandes

#### Installation

Vue que Zig est en developpement constant, nous allons utiliser [ZVM (Zig Version Manager)](https://www.zvm.app/), qui va nous permettre d'installer notre version facilement et controller les futures versions quand elles sortirons.

L'installation de ZVM consiste d'une simple commande dependament de ton systeme opperatif:

**Windows PowerShell:**
```ps
irm https://www.zvm.app/install.ps1 | iex
```
**Linux bash:**
```bash
curl https://www.zvm.app/install.sh | bash
```

Apres un redemarrage pour lier le chemain vers l'executable de ZVM, on peut maintenant l'utiliser. ZVM a plusieurs fonctions et outils, mais dans le cadre de ce cours, nous allons seulement utiliser `zvm use`. Pour en apprendre plus sur les options de ZVM, je vous recommande d'utiliser la commande `zvm --help` et de rechercher les differents guides sur leurs site, car ZVM n'offre pas de "cheat-sheet" des options.

Un coups que nous avons ZVM d'installer, nous pouvons roulez ces deux commandes:
```bash
zvm install 0.17.0
zvm use 0.17.0
```

Ces commendes sont plutot explicite, la premiere installe zig 0.17.0, avec le compilateur et toutes les fichiers de la librairie standard, tandis que la seconde commande dit d'activer la zig 0.17.0 dans le shell. Pour valider que tout fonctionne, la commande `zig version` doit afficher `0.17.0`.

#### Aide-memoire des commandes

Comparativement a C++, tout en zig passe par le meme executable. En effet, la commande `zig` agit comme compilateur, outil de build, formateur et gestionnaire de tests. Pour nous aider a nous reperer a travers tout cela, je vous propose cette "cheatsheet" qui comporte les commandes que l'on va avoir le plus de besoin; Pour avoir la liste complete, utilisez `zig --help` et `zig <commande> --help`.

|Commande|Role|
|:-|:-|
|**Compiler et executer un fichier**||
|`zig run main.zig`|Compile et execute immediatement|
|`zig run main.zig -- arg1 arg2`|Idem, en passant des arguments au programme (apres `--`)|
|`zig test main.zig`|Execute les blocs `test` du fichier|
|**Compiler un projet**||
|`zig build`|Compile le projet|
|`zig build run`|Compile et execute (si `build.zig` definit un etape `run`)|
|`zig build test`|Execute les tests du projet|
|`zig build -Doptimize=ReleaseSafe`|Compile avec un mode d'optimisation precis|
|`zig build -Dtarget=x86_64-windows`|Compile pour une autre plateforme|
|**Autres outils**||
|`zig fmt fichier.zig`|Reformate le code selon le style officiel|
|`zig std`|Ouvre la documentation de la bibliothèque standard dans le navigateur|
|`zig targets`|Liste les plateformes de compilation disponibles|
|`zig zen`|Affiche le « Zen de Zig »|

Pour la continuation des notes de cours, nous recommandons vraiment de se familiarizer avec certaines de ces commandes, pour etre capable de tester le code demontrer.

## Syntaxe et types de base

#### Hello, World

Zig a plusieurs particulariter dans sont language, et donc je pense que la meilleur facon de commencer est avec le classique :
```zig
const std = @import("std");

pub fn main() void {
    const world = "World";
    std.debug.print("Hello, {s}\n", .{world});
}
```

ce code affiche "Hello, World" dans le terminal, et bien qu'il semble simple, il cache beaucoup de complexiter, donc examinons le.

- `@import(...)` : importe un module ou fichier a partir de son nom. Toute les fonctions implementer par le compilateur et non la librairie standard commence par le `@`.
- `const std = @import("std");` : assosie la variable constante `std` a la librairie standard. Pour acceder a un composant dans la librairie, du doit donc faire `std.quelque_chose`.
- `pub` : rend la fonction publique, permet d'etre vue a travers un importation, au lieu d'etre limiter au fichier actuel. Le compilateur en a besoin pour etre capable de trouver la fonction main.
- `fn main() void` : definit une fonction avec le nom main, qui retoure un void (donc rien).
- `const world = "World";` : le type de la variable constante (dans ce cas, `*const [5:0]u8` ou `[]const u8`) est deviner par le compilateur avec la valeur d'initialization. On aurais aussi put ecrire `const w : []const u8 = "a";` peut explicitement dire le type.
- `std.debug.print` : formate un string, et l'affiche dans le terminal en tant qu'erreur (stderr).
- `{s}` : dit au formateur que la variable a cette position devrait etre un string. `{d}` est pour les nombres, et `{}` pour les boolean.
- `.{world}` : ceci est appeller un [tuple](https://zigtutorial.org/tuples/). La facon la plus simple de l'expliquer est une liste d'argument de differente types qui existe uniquement a compile time. Plus sur eux un peut plus tard.

Cet example etait beaucoup d'un seul coups, donc allons-y plus doucement.

#### Variables

En Zig, une variable peut être soit de type `const`, soit de type `var`. Contrairement au C, où il est possible de supprimer le caractère constant d’une variable à l’aide d’astuces liées aux pointeurs, le compilateur Zig empêche ce genre d’astuces, car les constantes en Zig peuvent être éliminées lors de l’optimisation; de plus, même si l’on utilise une astuce pour pouvoir les modifier, cela entraîne un comportement indéfini. Aussi, Zig prefere par convention les `const`, donc si tu a un `var` que tu ne modifie pas, le compilateur vas le rejeter.

Generalement, la type de la variable va etre inferer par le compilateur selon la valeur que tu lui assigne, mais tu peut le specifier toi-meme, en ecrivant `: <type>` apres le nom de la variable. Parlant de types, Zig en compore plusieurs, et on vas les explorer au fur et a messure que l'on avance. Pour le moment, je vais presenter les classiques :

|Categorie|Types|
|:-|:-|
|Boolean|bool|
|entier signier|i8, i16, i32, i64, i128, isize|
|entier non-signier|u8, u16, u32, u64, u128, usize|
|nombre a virgule|f16, f32, f64, f80, f128|

Mais zig offre aussi des entiers a taille specifiques, sous la syntaxe `iN` et `uN`. donc `i7` et `u200` sont tout a fait valide. Il y a des limites par contre, de 0 bit, jusqu'a 65535. Par contre, la majoriter de ces types sont arrondi a l'octet, et les bits non-utiliser sont considerer comme du padding.

Ceux-ci sont les plus simple a comprendre pour le moment. Evidemant, tout ce qui est struct, enums, unions, pointers ou autres sont aussi des types valides, mais ils serons explorer plus tard.

il y a aussi deux prefixe de types, dont `?` pour les optionnel, et `!` pour les erreur, donc `?u64` veux dire : un entier non-signier qui peut etre null au lieu d'une valeur. Et `!f64` veux dire : soit un essemble d'erreur (plus la dessus plus tard) ou un float the 64 bits. Faire attention a ne pas confondre `?` avec undefined, je vous invite a regarder le scripts en dessous pour plus de detail:

```zig
const std = @import("std");

pub fn main() void {
    const age = 25; // type inféré par le compilateur
    const prix: f64 = 19.99; // type explicite
    const petit: u7 = 100; // entier de 7 bits (0 à 127)
    // le prochain est un slice, plus la dessus dans la section sur la memoire
    const nom: ?[]const u8 = null; // optionnel : une valeur ou null

    var compteur: u32 = 0; // var : peut être modifiée
    compteur += 1;

    var plus_tard: i32 = undefined; // pas encore initialisée
    plus_tard = 42;

    std.debug.print("{d} {d} {d} {} {d} {d}\n", .{ age, prix, petit, nom == null, compteur, plus_tard });
}
```

Zig recommande d'utiliser le snake_case pour le nom des variables.

#### Opperateurs

Bien que zig n'offre pas de surcharge d'operateurs, par contre les types de base dans Zig viennent avec un riche ecosysteme d'opperateur par default:

|Operateurs|Description|Types concerner|
|:-|:-|:-|
|+, - (a-b), - (-a), *|Opérateurs arithmétiques, avec détection du dépassement (voir ci-dessous)|Types numerique|
|/, %|Opperateur division|entier non-signer et float uniquement|
|+%, -%, *%|Opperateur "wrapping", atteindre le max retourne au debut|Type numerique|
|+\|, -\|, *\||Opperateur "saturing", atteindre le max bloque au max|Type numerique|
|==, !=, >, <, >=, <=|Opperateur de comparaison|Types numerique, boolean ou applicable|
|and, or, ! (!a)|Opperateur logique|boolean|
|&, \|, ^, ~ (~a), \<\<, \>\>|Opperateur "bitwise"|entier uniquement|

Zig est plutot strict sur ce qui se passe quand le resultat d'une opperation depasse ce que le type peut contenir; Si le compilateur peut le voir à la compilation, c'est une erreur de compilation. Sinon, tout dépend du mode d'optimisation (le -Doptimize de l'aide-mémoire). En Debug et ReleaseSafe, le dépassement est détecté à l'exécution et le programme plante. En ReleaseFast et ReleaseSmall, le compilateur suppose qu'il n'arrive jamais, et le résultat est un comportement indéfini. C'est pour cette raison que +% et +| existent: ils te permettent de choisir toi-même ce qui arrive (retour au début ou blocage au maximum), peu importe le mode de compilation. Pour plus de détails, voir [ce lien](https://zigtutorial.org/integer-overflow/).

Ont peut aussi voir qu'on ne peut pas vraiment diviser un entier signer avec les opperateurs. Pour ce faire, on doit utiliser l'une des plusieurs functions implementer par le compilateur, d'ont : `@divTrunc`, `@divFloor`, `@rem` et `@mod`.

Une bonne partie de ces opperateurs peuvent etre fait "sur-place", avec le signe `=` a la fin, comme `+=` ou `-%=`.

D'autre opperateur existe, mais ceux-ci sont les plus important pour commencer.

#### Fonctions

Tous language implemente des fonctions d'une facon ou d'une autre, et tous legerement different. Pour cette raison, nous croyons que la meilleur facon de presenter les fonctions est de l'est comparer au C++ :
1. Les parametres ne peuvent pas etre changer, ils sont tous considerer comme `const`. Si tu souhaite modifier la valeurs d'un caller, tu doit le passer dans un pointeur (*i32). 
2. Tu ne peut pas ignorer un argument d'une fonction. Si tu en a pas de besoin, tu doit le disgarder manuellement.
3. Aucun overloading et aucun parametre par default. un nom veux dire une fonction, ce que tu ecrit est ce qui se passe.
4. Tu ne peut pas ignorer la valeur de retour. Cela est pour deux raison : premierement, ca evite des erreurs d'oublie, et deuxiemement, vue que les erreurs sont retourner, le language te force a gerer les erreurs, et non juste les ignorer.
5. l'ordre de definition des fonctions n'ont pas d'importance dans le fichier. Dans C++, quelque chose doit etre definit avant d'etre utiliser, en Zig, tant que la definition existe dans le fichier, il va etre correct.

```zig
const std = @import("std");

pub fn main() void {
    _ = retOne(true); // tu doit quand-meme faire quelque chose avec le return, meme si tu en a pas de besoin, dans cette example, disarder
    var a = addOne(1);
    incr(&a);
    std.debug.print("{d}\n", .{a});
}

fn incr(p: *u32) void {
    p.* = p.* + 1; // plus sur les pointer un peu plus tard
}
fn retOne(useless: bool) u32 {
    _ = useless; // disarder la variable que l'on utilise pas
    return 1;
}
fn addOne(v: u32) u32 {
    return v + 1;
}
```

Zig recommande d'utiliser le camelCase pour le nom des fonctions. PascalCase si elle retoure un type, mais plus la dessus dans la section comptime.

#### Structures

Zig n'a pas de classe ni d'heritage, au lieux, pour stocker plusieurs donnees, tu utilise des structures. il y a 3 types de structures: un `struct`, plusieurs champs, mais leurs ordres n'est pas guarentie par le compilateur et peut le changer; un `extern struct` utilise l'ordre de de `C`, pour communiquer avec du code pas ecrit en Zig; et un `packed struct`, ou on utilise chaque bit possible sans aucun padding ni alignement entre les champs, le compilateur utilise l'entier avec la some des bits des champs et utilise des opperateurs "bitwise" pour extraire les valeurs.

Un champ est defini par un nom, suivi par une specification du types obligatoire, suivi par une valeur par default si desirer. A la fin d'un field, au lieu de mettre un `;`, tu doit mettre une virgule. Tu peut aussi mettre des variables dans ta structure: un `const` est partager mais non-modifiable; et un `var` est partager et modifiable, similaire au `static` dans C++. Pour expliquer simplement, les champs font partie de la structure, tandis que les variables et constantes font partie du namespace de la structure. 

Nommer une structure est similaire au importation, tu doit initializer une variable constante avec la structure.

Il y a plusieurs options pour initializer une structures, vous pouvez regarder le code si-dessous pour 2 examples (toutes les resultats mis en commentaire on ete calculer sur un ordinateur 64bits, selon ton architecture, ils peuvents changer):

```zig
const std = @import("std");

const Foo = struct {
    const valeur : i256 = -1; // i256 pour demontrer que valeur ne vas pas etre dans la structure
    a: bool = true,
    b: u30,
    c: bool,
};
const Bar = extern struct {
    var valeur : i256 = 100;
    a: bool,
    b: u32, // u30 est invalide dans une structure externe, car C n'a pas d'equivalent
    c: bool,
};
const Baz = packed struct {
    a: bool,
    b: u30,
    c: bool,
};

pub fn main() void {
    std.debug.print(
        "Foo: size = {d}, align = {d}\n",
        .{ @sizeOf(Foo), @alignOf(Foo) },
    ); // Foo: size = 8, align = 4

    std.debug.print(
        "Bar: size = {d}, align = {d}\n",
        .{ @sizeOf(Bar), @alignOf(Bar) },
    ); // Bar: size = 12, align = 4

    std.debug.print(
        "Baz: size = {d}, align = {d}\n",
        .{ @sizeOf(Baz), @alignOf(Baz) },
    ); // Baz: size = 4, align = 4

    std.debug.print("Foo.valeur = {d}\n", .{Foo.valeur});
    
    std.debug.print("Bar.valeur before = {d}\n", .{Bar.valeur});
    Bar.valeur = 200;
    std.debug.print("Bar.valeur after = {d}\n", .{Bar.valeur});

    const foo = Foo{ .b = 10, .c = false };
    std.debug.print(
        "Foo instance: a = {}, b = {d}, c = {}\n",
        .{ foo.a, foo.b, foo.c },
    );

    const bar : Bar = .{ .a = false, .b = 5, .c = true };
    std.debug.print(
        "Bar instance: a = {}, b = {d}, c = {}\n",
        .{ bar.a, bar.b, bar.c },
    );
}
```

Tu peux mettre des fonctions dans une structure, mais ce sont des fonctions ordinaires qui vivent dans le namespace de la structure; Il n'y a ni syntaxe spéciale pour les méthodes, ni mot-clé this. Par contre, quand le premier paramètre d'une fonction est du type de la structure (ou un pointeur vers celui-ci), Zig permet de l'appeler avec un point: `compteur.incrementer()` au lieu de `Compteur.incrementer(&compteur)`. C'est aussi pourquoi `self` n'est pas un mot-clé, c'est seulement le nom habituel que l'ont donne au premier paramètre. Pour modifier l'instance, ce paramètre doit être un pointeur (*Compteur), et la variable sur laquelle tu appelles la fonction doit être un var. Le code suivant montre les deux écritures:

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

Zig recommande d'utiliser le PascalCase pour le nom des structures et autres types.

#### Flux de controle

La syntax des flux de controle de base (if, while, for, switch) ressemblent a celles de C++, donc je vais me concentrer sur ce qui est different :
1. `if`, `while` et `switch` sont des expressions, elle retournent donc une value. `const partie = if(n %2 == 0) "pair" else "impair";` est donc valide.
2. Un `switch` doit etre exhaustif, et chaque valeur possible doit etre couverte, sinon il faut une branche else. Il n'y a pas de passage implicite a la branche suivante, donc on a pas besoin de `break`. Les plages de valeurs utilise `...` et incluent la fin. `1...3` veut dire 1, 2 et 3.
3. Pas de `for(;;)` ni de `do while`. le `for` parcourt une sequence, et le `while` peut recevoir une expression de continuation, qui s'execute a chaque tour : `while(i < 10) : (i+=1)`. `break` et `continue` existe encore.
4. les captures `|x|`. le `for` donne la valeur courante entre barres verticale : `for(0..5) |i|` repete avec i de 0 a 4 (Les plages de valeurs utilise `..` et exlut la fin contrairement au switch). Cette capture est aussi utiliser pour les optionnel comme `?u32` : `if(opt) |v|` execute le bloc uniquement si opt n'est pas null, et v contient alors la valeur. Comme pour les arguments d'une fonction, Zig refuse une capture inutilisee. Si tu n'en a pas besoin, ecris `|_|`.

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

On les as utiliser tout au long des notes de cours sans jamais les expliquer, donc je pence qu'il est bon-temps que l'on vous presente les pointeurs dans Zig. La syntaxe pour un pointeur est plutot simple, `*T` pour son type, on creer une reference avec `&x`, et on le dereference avec `p.*`. Bien que la syntaxe elle-meme est simple, Zig ajoute une coupe de regles que Zig impose que est plutot different de C ou C++. Par example, un pointeur ne peut pas etre null a pars si tu le dit explicitement avec `?*T` et tu ne peut pas faire d'arithemtique sur un pointer. 

Un pointeur qui est `*const T` est considerer comme lecture-seul, tandis que `*T` est lecture-ecriture. c'est cette regle qui nous permet de faire une fonction qui marche aussi sur des variables constante.

Aussi, bien que l'on doit utiliser `p.*` pour dereferencer, Zig nous permet de simplement faire `p.valeur`, sans fleche (`->`) comme en C++.

---

Un tableau est tres similaire au C++, la syntaxe du type est `[N]T`, ou N est connus a compilation. `[3]u8` et `[4]u8` sont donc considerer comme des types different. Pour l'initializer, tu peut aussi ecrire `[_]u8{1,2,3}` pour laisser le compilateur compter le nombre d'element. Un tableau est considerer comme une seul valeur, donc la passer copie chaques elements, Donc un tableau en Zig ne devient jamais un pointeur silencieusement comme cela peut arriver dans C++, si tu en veux un pointeur vers un tableau, tu doit ecrire `*[N]T` explicitement. Un tableau a un champ `len` qui te permet d'avoir sa taille, cette derniere est une constante et ne peut pas changer.

Tu a aussi `[*]T`, mais c'est plus un pointeur vers plusieurs element ou on ne connais pas la taille total qu'un tableau, car oui, comparativement au C, Zig fait la distinction entre un pointeur vers un element et un pointeur vers plusieurs element, et le Slice rent cette distinction tres visible.

---

Un slice `[]T` est un pointeur plus une longeur, donc on sais ou il fini. Cela est le point central, car C est connus pour avoir eux plusieurs problemes avec ces champs de textes, car il sont null-terminated, si un client ne met pas un `\0` a la fin de son texte, cela pouvais creer des problemes tres grave. Zig contourne ce probleme, en envoyant a la fois le pointeur ET la taille, donc le programme peut savoir d'arreter de lire la liste de charactere avant d'atteindre le `\0`. Un fait important est que le slice n'est pas le proprietaire de la memoire, seulement une vue a l'interieur. Si le vrai proprietaire de la memoire decide de la liberer, la slice deviens invalide.

Creer un slice est assez simple, tu prend un tableau ou pointeur et tu dit : `var s = ptr[start..len]`, ou si tu souhaite qui se rendre a la fin : `var s = ptr[start..]`.

Similairement au opperateur mathematique, la securiter d'un Slice depend de l'optimisation choisi a la compilation. Dans une compilation en mode secure (Debug et ReleaseSafe), tout acces a un slice est bound-checked, donc un index qui est hors du split est detecter et le programme plante, autrement, c'est un comportement indéfini.

Dans la section Hello, World, on avait vue une variable string, il est temps de l'expliquer; Comparativement au C++, ou l'on a `std::string`, ou C qui a `const char *`, Zig n'a pas de conceptualization pour les charactere. Le texte en Zig est donc un tableau ou un slice. En general, les `string litteral`, donc le texte ecrit dans le code et connus a la compilation, son stocker comme des `*const [N:0]u8` et est utiliser en tant que `[]const u8`. le `:0` veux simplement dire qu'il y a un element de plus que N, qui est un null-terminator (`\0`).

Tu peut utiliser `for(slice) |elem|` pour passer a travers les elements d'un tableau ou d'une slice.

#### Memoire et lifecycle

La, on va commencer a vraiment utiliser la librairie standard de Zig, et bien que l'on va en voir un bout important, je vous conseille d'explorer `zig std` pour vous familiarizer avec Zig et voir tout ce qui offre.

Zig, contrairement a d'autre language qui effectue de la gestion de memoire automatiquement, laisse toute cette responsabilite au programmeur. Cela ne veux pas dire que le language ne t'aide aucunement, bien au contraire, Zig a fait des efforts considerable pour rentre la gestion de memoire facile et intuitive. Par example, au lieu d'avoir un allocateur global avec `new` ou `malloc`, quand une fonction en zig a besoin d'allouer de la memoire, on passe generalement un allocateur en argument. Cette convention a pour but que le programmeur sache quel fonction alloque vraiment de la memoire, et de rendre explicite qui est responsable de liberer cette memoire a la fin.

Un allocateur est une structure equiper de pointeur vers des fonctions qui permet de allouer et de liberer de la memoire. Zig en propose plusieurs dans sa bibliotheque standard, mais ont peut ausssi faire nos propres allocateur. Le choix de l'allocateur depend de nos besoins : certains sont concus pour le debogage tandis que d'autre pour la performances; il y a en a meme certains qui permettent de limiter les allocations a une zone de memoire predefinie.

voici une liste d'allocateur que Zig offre par default:
|Allocateur|Specialiter|
|:-|:-|
|`std.heap.page_allocator`|Demande une page de memoire directement a l'os. Thread-Safe|
|`std.heap.smp_allocator`|Allocateur designer pour ReleaseFast. Thread-Safe|
|`std.heap.c_allocator`|wrapper dessus l'allocateur de la bibliotheque standard de C (necessite de lier libc)|
|`std.heap.wasm_allocator`|Petit allocator rapide, designer pour le WebAssembly|
|`std.heap.FixedBufferAllocator`|Allocateur sur une region de memoire que tu lui donne seulement|
|`std.testing.allocator`|Utiliser durant les tests pour verifier si toutes la memoire a ete correctement librer|

Tu a aussi des wrapper comme `std.heap.SafeAllocator` qui te permet de choisir un allocateur de ton choix et de lui rajouter de la securiter, dont un rapport complet de toutes les leaks de memoires detectable entre-autre.

Zig offre aussi les mots cles `errdefer` et `defer`. `errdefer` execute le code situer juste apres lui avant de quitter son contexte si il retourne avec un erreur, tandis que `defer` l'execute avant de quitter son contexte, que ce soit avec un erreur ou normalement. Ces deux sont vraimant pratique, par example ils permettrent de librer un allocation de memoire si une autre partie d'une fonction a echouer sans devoir faire de complexes state-machines, reduisant ainsi le risque de faire des fuites de memoires.

```zig
const std = @import("std");

fn creerTableau(allocator: std.mem.Allocator) ![]u32 {
    // Allocate memory for 5 elements.
    const tableau = try allocator.alloc(u32, 5);
    errdefer allocator.free(tableau);

    // Initialize the elements.
    @memset(tableau, 0);

    // Other operations could fail here.

    return tableau;
}

pub fn main() !void {
    // Reserve 1024 bytes on the stack.
    var buffer: [1024]u8 = undefined;

    // Create an allocator using our buffer.
    var fixed_allocator = std.heap.FixedBufferAllocator.init(&buffer);
    const allocator = fixed_allocator.allocator();

    // Allocate our array.
    const tableau = try creerTableau(allocator);
    defer allocator.free(tableau);

    // Modify and display the array.
    tableau[0] = 10;
    tableau[1] = 20;
    tableau[2] = 30;

    std.debug.print("Tableau: {any}\n", .{tableau});
}
```

#### Erreurs

Les erreurs en Zig ne sont pas des exceptions comme en C++, mais en fait des valeurs retourner par la fonctions. C++, n'importe quel fonction peut lever une erreur, et rien dans sa signature de l'indique, tandis que dans zig, tu le vois dans le type de retour, avec le signe `!`, ce qui contribue a la bonne gestion d'erreur car tu ne peut pas les oublier par accident.

Il y a plusieurs pieces importantes a ce systeme par contre. `const MathErreur = error{ DivisionParZero }` cree un groupe d'erreur avec l'erreur `DivisionParZero` dedans. Tu peut preciser les possible erreurs retourner par une fonction, avec `fn doSomething() MathError!u32` et `fn doSomething() error{DivisionParZero}!u32` ou tu peut laisser le compilateur generer le groupe lui-meme sans le presizer toi-meme `fn doSomething() !u32`.

Dans une fonction, tu peut retourner une erreur en utilisant `return error.DivisionParZero` ou `return MathError.DivisionParZero`, les deux compiles.

Pour gerer une fonction qui retourne un erreur, tu a plusieurs choix:
- Utiliser `try doSomething()` retourne l'erreur directement (propagation de l'erruer).
- Utiliser `doSomething() catch 0;` pour mettre une valeur par default. Les optionnaux comme `?u32` on `orelse` comme equivalent.
- Plusieurs valeurs dependament de l'erreur `doSomething() catch |e| switch(e) { error.DivisionParZero => 99, }`.
- Utiliser un if pour gerer manuellement les deux situation `if(doSomething()) |v| {...} else |e| { std.debug.print("{s}", .{@errorName(e);}) }`.

En mode Debug, si une erreur se fait retourner dans le main, le programme vas afficher le chemain de `return` que l'erreur a passer avant d'arrive au main, permettant de debugger le code plus facilement. pour que cela marche evidement, il faut que la fonction main retourne un erreur, sous la forme d'un `!void`.

Ce systeme est bien efficace, mais il a une limitation majeur comparativement a d'autre language comme rust avec ces `Result`, l'erreur ne peut pas apporter des donner. Un erreur comme `error.NotFound` ne peut pas apporter avec lui le chemain vers le fichier qu'il n'a pas trouver. Tu doit toi-meme transferer ces donnees si tu en a de besoin. En echange, toute erreur est exhaustif, et le compilateur te force a generer tout les cas dans un switch case, donc ajouter un erreur dans la fonction est detecter a la compilation et evite donc qu'une erreur ce fasse oublier par accident.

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

## Comptime, Generique et interaction avec le C

#### Comptime et generique

Le mot-cle `comptime` veut dire "doit etre connu pendant la compilation". Un type est une valeur comme une autre, donc une fonction peut en recevoir et en retourner. C'est ce qui remplace les `template` de C++ et les macros de C, sans syntaxe speciale.

```zig
fn maximum(comptime T: type, a: T, b: T) T {
    return if (a > b) a else b;
}
```

Le premier parametre est un type, et les deux autres l'utilisent. Le compilateur genere une version de la fonction pour chaque `T`. Si `T` ne supporte pas `>`, c'est une erreur de compilation.

On peut aussi retourner un type :

```zig
fn Pile(comptime T: type, comptime capacite: usize) type {
    return struct {
        const Self = @This(); // le type de la structure en cours de definition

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

`PileDeInt` est une structure avec un tableau de 10 `i32` et deux fonctions ecrites pour ce type. Elle porte un nom en PascalCase, comme tout type.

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

`anytype` accepte n'importe quel type. Le `inline for` deroule la boucle a la compilation, parce que la liste des champs n'existe qu'a ce moment-la.

Ce sujet est vaste, alors voici [un lien](https://learningzig.org/lessons/19-generics-and-anytype) pour aller plus loin.

#### Interaction avec C

Dans les anciennes versions de Zig, on avait les fonctions `@cImport` et `@cInclude`, et plusieurs tutoriels en ligne les utilisent encore. Fais bien attention, car ces deux fonctions ont ete retirees dans la version 0.17, et les options du `build.zig` comme `std.Build.Step.TranslateC` sont maintenant obsoletes.

Pour importer du C, on utilise maintenant la commande `zig translate-c`. Elle prend du code C et le traduit en Zig, mais elle affiche le resultat dans le terminal. Il faut donc rediriger la sortie standard (stdout) dans un fichier, que l'on peut ensuite importer comme n'importe quel fichier Zig :

```bash
zig translate-c header.h > header.zig
```

```zig
const c = @import("header.zig");
```

Comme le fichier traduit ne fait que declarer les fonctions, il faut aussi lier la librairie C au moment de l'execution, par exemple avec `zig run main.zig -lc`.

Il y a aussi quelques options que tu peux ajouter a la commande :

|Option|Exemple|Description|
|:-|:-|:-|
|-I|-I./include|Ajoute un chemin dans lequel ton fichier C pourrait avoir besoin d'un `#include`|
|-D|-DDEBUG=1|Ajoute la definition `DEBUG` avec une valeur de 1|
|-cflags ... --|-cflags -fshort-enums --|Passe des arguments au compilateur C|
|-target|-target x86_64-macos-gnu|Traduit pour une plateforme specifique|

Tu peux aussi ecrire toi-meme la declaration, avec le mot-cle `extern "c"`, pour dire que la fonction vient d'une source externe (cet exemple doit etre execute avec `zig run main.zig -lc`) :

```zig
extern "c" fn puts(s: [*:0]const u8) c_int;

pub fn main() void {
    _ = puts("Salut depuis le C");
}
```

Dans l'autre sens, rendre ton code Zig utilisable depuis C est assez simple. Le mot-cle `export` rend une fonction atteignable a partir de C. Il faut ensuite compiler le projet en tant que librairie, avec `zig build-lib mathtest.zig` (statique) ou avec l'option `-dynamic` (partagee).

```zig
export fn add(a: c_int, b: c_int) c_int { return a + b; }
```

Dans les deux directions, Zig essaie de rendre l'interaction la plus agreable possible, en offrant des types specifiques comme `c_int`, `c_uint`, `c_long`, `c_char` et autres.

## Conclusion

Nous avons fait une exploration plutot profonde de la syntaxe de Zig, ainsi que de certaines fonctionnalites plus avancees. Les fichiers de projet comme `build.zig` et une grande partie de la librairie standard sont hors de la portee de ces notes, donc nous te recommandons de continuer a te renseigner et a approfondir tes connaissances.

Merci d'avoir lu jusqu'a la fin.

**Bibliographie**
- https://izrino.github.io/zig-docs/en/0.17.0/
- https://ziglang.org/documentation/0.17.0/
- https://ziglang.org/learn/overview/
- https://assets.theregister.com/2026/05/28/202616/
- https://en.wikipedia.org/wiki/Zig_(programming_language)

**YouTube a voir**
- https://www.youtube.com/watch?v=kxT8-C1vmd4
- https://www.youtube.com/watch?v=dYGSPyp41vY
- https://www.youtube.com/watch?v=pnnx1bkFXng