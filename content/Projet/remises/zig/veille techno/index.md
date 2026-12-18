+++
title = "Veille technologique"
weight = 1
+++

<h2 style="text-align: center; font-weight: 200; font-size: 3rem">Veille technologique - ZIG</h2>

<br>

## 1. Premier prompt LLM

Pour commencer notre recherche nous avons décider de comparer l'information fournis par le LLM perplexity qui génère des réponses en interrogeant directement le web à une recherche web classique ainsi que les connaissances que nous possédions déjà. Perplexity utilise une aggrégation de modèles différents pour faire ces recherches, il n'est donc pas possible de lui attribuer un modèle spécifique.

> [!info]
> Accomplis une recherche approfondie sur le langage de programmation Zig en séparant en catégories l'information trouvée.
Une part devrait être sur les origines de zig, la raison de sa création, son état présent, son utilité qui le sépare des autres langages ainsi que les configurations de base nécessaire pour faire son utilisation sur linux et windows
Une deuxième partie sur les bases de la programmation en Zig, sa syntaxe et ses particularités. Passage en revue de toutes les fonctionnalités les plus basiques pour commencer même à en faire l'utilisation.
La troisième finale part doit expliquer les propriétés propre appartenant a zig ainsi que leurs utilisations avec des exemples.
Donne toutes les sources aux endroits où elles ont leur place.

## 2. Réponse de Perplexity

{{% expand title="Voici la réponse généré:" %}}
> [!info]
>Zig est un langage de programmation système généraliste, conçu pour être robuste, optimal, réutilisable et maintenable, avec une forte compatibilité avec l’écosystème C. Il est encore avant la version 1.0, mais dispose déjà d’un compilateur, d’une bibliothèque standard, d’un système de build, de tests et d’une gestion explicite de la mémoire.
>
>##### **Origines et état actuel**
>
>**Pourquoi Zig a été créé**
>
>Zig a été créé par Andrew Kelley et annoncé publiquement en 2016. Kelley travaillait alors sur une station de travail audio numérique et cherchait un langage aussi direct et performant que C, tout en réduisant ses pièges et en améliorant l’interopérabilité avec les bibliothèques C.
>
>Son objectif initial était de créer un langage « plus pragmatique que C » : conserver le contrôle bas niveau, la portabilité et la simplicité d’exécution de C, mais sans préprocesseur ni macros, avec des erreurs explicites et une gestion de mémoire plus sûre.
>
>**Positionnement face à C et aux autres langages**
>
>Zig ne dépend pas de C : sa bibliothèque standard peut s’intégrer à libc, mais un programme Zig peut être compilé sans elle. Il peut aussi importer directement des en-têtes C avec <mark>**@cImport**</mark>, compiler du C via <mark>**zig cc**</mark>, et exporter des fonctions Zig avec l’ABI C pour être appelées depuis C, Python, Rust, etc.
>
>|**Aspect**|**Zig**|**C**|**C++**|**Rust**|
|:-:|:-:|:-:|:-:|:-:|
|Contrôle mémoire|Manuel, explicite|Manuel|Manuel|Vérifié par le compilateur|
|Erreurs|Valeurs d’erreur obligatoires|Codes de retour|Exceptions / codes|Result / ?|
|Macros / préprocesseur|Aucun|Oui|Oui|Macros procédurales|
|Surcharge d’opérateurs|Non|Non|Oui|Oui|
|Interopérabilité C|Très forte, native|Native|Native|Via FFI|
|Compilation croisée|Intégrée au compilateur|Chaîne d’outils séparée|Chaîne d’outils séparée|Chaîne d’outils séparée|
>
>Zig n’a pas de flux de contrôle caché : pas de propriétés implicites, pas de surcharge d’opérateurs, pas d’allocations invisibles, pas de macros ni d’exceptions. Si le code appelle foo() puis bar(), il n’y a pas de mécanisme implicite qui peut interrompre l’exécution entre les deux.
>
>
>**État présent**
>
>Zig n’a pas encore atteint la version 1.0. Les versions numérotées existent, mais les évolutions du langage peuvent encore introduire des changements incompatibles ; la documentation officielle recommande donc de suivre la branche master ou les versions nightly si l’on veut rester proche de la communauté et des ressources récentes.
>
>La documentation officielle décrit Zig comme un langage et une chaîne d’outils pour produire des logiciels robustes, optimaux et réutilisables. Elle met notamment l’accent sur la gestion explicite des cas limites, dont l’échec d’allocation mémoire, et sur la réutilisation du même code dans des environnements aux contraintes très différentes.
>
>
>**Utilité et cas d’usage**
>
>Zig est particulièrement adapté aux programmes proches du matériel et sensibles aux performances : outils en ligne de commande, serveurs à faible latence, bases de données, noyaux ou pilotes, systèmes embarqués, logiciels temps réel, plugins WebAssembly et bibliothèques exposées via l’ABI C.
>
>Son avantage distinctif est de pouvoir servir à la fois comme langage d’application système et comme remplaçant pragmatique de la chaîne C/C++ : il peut compiler du C, importer des en-têtes C, produire des bibliothèques C ABI et effectuer de la compilation croisée sans installer séparément une chaîne d’outils pour chaque cible.
>
>
>**Installation sur Linux**
>
>La méthode la plus simple consiste à télécharger l’archive officielle correspondant à votre architecture, à l’extraire, puis à ajouter le dossier contenant <mark>**zig**</mark> au <mark>**PATH**</mark>.
>
>```bash
># Exemple : archive extraite dans ~/zig
>echo 'export PATH="$HOME/zig:$PATH"' >> ~/.bashrc
>source ~/.bashrc
>```
>
>zig version
>Zig est aussi disponible dans plusieurs gestionnaires de paquets Linux, mais la documentation prévient que ces dépôts peuvent ne pas être à jour ; le téléchargement officiel est donc généralement préférable.
>
>**Installation sur Windows**
>
>Sur Windows, téléchargez l’archive officielle, extrayez-la, puis ajoutez son emplacement au PATH. La documentation propose deux variantes PowerShell : une pour l’utilisateur courant et une pour l’ensemble du système, cette dernière nécessitant un PowerShell administrateur.
>
>```powershell
># Pour l'utilisateur courant
>[Environment]::SetEnvironmentVariable(
>  "Path",
>  [Environment]::GetEnvironmentVariable("Path", "User") + ";C:\chemin\vers\zig-windows-x86_64-version",
>  "User"
>)
>```
>Redémarrez ensuite PowerShell, puis vérifiez avec <mark>**zig version**</mark>. Zig est également installable via Chocolatey avec <mark>**choco install zig**</mark>.
>
>**Premier projet**
>
>Créez un projet minimal avec :
>
>```bash
>mkdir hello-world
>cd hello-world
>zig init-exe
>zig build run
>```
><mark>**zig init-exe**</mark> crée notamment <mark>**build.zig**</mark> et <mark>**src/main.zig**</mark>, tandis que <mark>**ig build run**</mark> compile puis exécute le programme.
>
>Pour un fichier unique, vous pouvez aussi faire :
>
>```zig
>const std = @import("std");
>
>pub fn main() void {
>    std.debug.print("Hello, world!\n", .{});
>}
>```
>```bash
>zig build-exe hello.zig
>./hello
>```
>Cette forme est présentée dans la documentation comme le « Hello World » standard de Zig.
>
>##### **Bases de la programmation Zig**
>
>**Structure d’un programme**
>
>Un fichier Zig est implicitement un namespace : il peut contenir des constantes, variables, fonctions, types et tests. Les déclarations de premier niveau sont indépendantes de leur ordre d’apparition dans le fichier.
>
>```zig
>const std = @import("std");
>
>pub fn main() void {
>    std.debug.print("Bonjour\n", .{});
>}
>```
>- <mark>**@import("std")**</mark> importe la bibliothèque standard.
>- <mark>**pub**</mark> rend une déclaration publique, donc accessible depuis un autre fichier.
>- <mark>**fn**</mark> déclare une fonction.
>- <mark>**void**</mark> signifie que la fonction ne retourne rien.
>- <mark>**main**</mark> est le point d’entrée du programme.
>
>**Variables et constantes**
>
>Zig privilégie <mark>**const**</mark> : une constante ne peut pas être réassignée. Utilisez <mark>**var**</mark> seulement lorsque la valeur doit changer.
>
>```zig
>const age: u8 = 30;
>var counter: u32 = 0;
>
>counter += 1;
>```
>Les variables doivent être initialisées lors de leur déclaration. Pour retarder volontairement l’initialisation, Zig fournit undefined, qui signifie que la valeur n’a pas encore de signification et ne doit pas être lue avant d’être écrite.
>
>```zig
>var x: i32 = undefined;
>x = 42;
>```
>**Types de base**
>
>Zig possède des types numériques explicites, des booléens, des flottants, des pointeurs, des slices, des tableaux et des types entiers de largeur arbitraire.
>
>|**Catégorie**|	**Exemples**|	**Usage**|
|:-:|:-:|:-:|
|Entiers signés|	i8, i32, i64, isize|	Valeurs pouvant être négatives|
|Entiers non signés|	u8, u32, u64, usize|	Compteurs, tailles, adresses|
|Flottants|	f16, f32, f64, f128|	Calculs réels|
|Booléen|	bool|	true ou false|
|Optionnel|	?T|	Valeur présente ou null|
|Erreur|	!T|	Valeur ou erreur|
|Pointeur|	*T, [*]T|	Référence à une donnée|
|Slice|	[]T|	Vue sur une séquence|
>
>Zig supporte par exemple <mark>**i7**</mark>, <mark>**u13**</mark> ou <mark>**u65535**</mark> : les entiers peuvent avoir une largeur arbitraire, jusqu’à 65 535 bits.
>
>**Fonctions**
>
>Les paramètres ont toujours un type explicite. Le type de retour est indiqué après les paramètres.
>
>```zig
>fn add(a: i32, b: i32) i32 {
>    return a + b;
>}
>
>pub fn main() void {
>    const result = add(2, 3);
>    std.debug.print("{d}\n", .{result});
>}
>```
>Les fonctions peuvent être génériques grâce à des paramètres évalués à la compilation, introduits par <mark>**comptime**</mark>.
>
>```zig
>fn maximum(comptime T: type, a: T, b: T) T {
>    return if (a > b) a else b;
>}
>```
>**Conditions et boucles**
>
>Zig utilise <mark>**if**</mark>, <mark>**while**</mark> et <mark>**for**</mark>. Contrairement à beaucoup de langages, les blocs <mark>**if**</mark> et <mark>**while**</mark> sont des expressions : ils peuvent produire une valeur.
>
>```zig
>const x: i32 = 7;
>
>const label = if (x > 0) "positif" else "négatif ou nul";
>```
>```zig
>var i: u32 = 0;
>
>while (i < 5) : (i += 1) {
>    std.debug.print("{d}\n", .{i});
>}
>```
>```zig
>const values = [_]u8{ 10, 20, 30 };
>
>for (values) |value| {
>    std.debug.print("{d}\n", .{value});
>}
>```
>**Structures, énumérations et unions**
>
>Une <mark>**struct**</mark> regroupe des champs nommés. C’est aussi le mécanisme de base des espaces de noms en Zig.
>
>```zig
>const Person = struct {
>    name: []const u8,
>    age: u8,
>
>    fn greet(self: Person) void {
>        std.debug.print("Bonjour, {s}!\n", .{self.name});
>    }
>};
>
>pub fn main() void {
>    const alice = Person{ .name = "Alice", .age = 30 };
>    alice.greet();
>}
>```
>Une <mark>**enum**</mark> représente un ensemble fini de valeurs nommées :
>
>```zig
>const Status = enum {
>    idle,
>    running,
>    failed,
>};
>
>const current: Status = .running;
>```
>Une <mark>**union**</mark> permet à une même zone mémoire de contenir l’un de plusieurs types, tandis que <mark>**tagged union**</mark> associe explicitement une étiquette au contenu actif.
>
>**Tableaux, slices et chaînes**
>
>Un tableau possède une taille fixe connue à la compilation :
>
>```zig
>const numbers = [3]u32{ 1, 2, 3 };
>```
>Une slice est une vue sur une séquence de données, avec une longueur :
>
>```zig
>const numbers = [_]u32{ 1, 2, 3, 4 };
>const first_two = numbers[0..2];
>```
>Les chaînes sont des tableaux d’octets UTF-8 terminés par un octet nul ; leur type encode à la fois la longueur et la terminaison nulle. Une chaîne peut donc être convertie en slice ou en pointeur vers une séquence terminée par <mark>**\0**</mark>.
>
>```zig
>const message = "Bonjour";
>std.debug.print("{s}\n", .{message});
>```
>**Pointeurs et optionnels**
>
>Un pointeur Zig normal ne peut pas être nul. Pour représenter l’absence de valeur, on utilise un type optionnel ?T.
>
>```zig
>var maybe: ?i32 = null;
>
>if (maybe) |value| {
>    std.debug.print("{d}\n", .{value});
>} else {
>    std.debug.print("aucune valeur\n", .{});
>}
>```
><mark>**orelse**</mark> fournit une valeur de repli :
>
>```zig
>const value = maybe orelse 0;
>```
>Cette approche évite d’utiliser des pointeurs nuls comme valeur ordinaire : un pointeur non optionnel ne peut pas valoir l’adresse nulle.
>
>**Gestion des erreurs**
>
>Les erreurs Zig sont des valeurs, pas des exceptions. Une fonction qui peut échouer retourne une union d’erreur, écrite <mark>**!T**</mark>.
>
>```zig
>fn divide(a: f64, b: f64) !f64 {
>    if (b <mark>** 0) return error.DivisionByZero;
>    return a / b;
>}
>
>pub fn main() !void {
>    const result = try divide(10, 2);
>    std.debug.print("{d}\n", .{result});
>}
>```
>- <mark>**return**</mark> error.DivisionByZero; retourne une erreur.
>- <mark>**try**</mark> expression propage l’erreur vers l’appelant si elle survient.
>- <mark>**catch**</mark> permet de la gérer localement.
>- <mark>**unreachable**</mark> affirme qu’une erreur ne peut pas se produire ; l’utiliser à tort provoque un comportement indéfini dans les modes de compilation non sûrs.
>
>```zig
>const result = divide(10, 2) catch |err| {
>    std.debug.print("Erreur : {s}\n", .{@errorName(err)});
>    return;
>};
>```
>**Tests intégrés**
>
>Zig intègre les tests au langage avec le mot-clé <mark>**test**</mark>. La commande <mark>**zig test**</mark> compile et exécute les tests du fichier.
>
>```zig
>const std = @import("std");
>
>fn addOne(n: i32) i32 {
>    return n + 1;
>}
>
>test "addOne ajoute un" {
>    try std.testing.expectEqual(42, addOne(41));
>}
>```
>```bash
>zig test mon_fichier.zig
>```
>Les tests peuvent être nommés par une chaîne ou par un identifiant ; dans ce second cas, ils servent aussi de doctest associé à la déclaration testée.
>
>**Propriétés propres à Zig**
>
><mark>**comptime**</mark> : exécution à la compilation
><mark>**comptime**</mark> permet d’exécuter du code pendant la compilation. Cela sert à générer des types, valider des invariants, calculer des constantes ou spécialiser des fonctions.
>
>```zig
>fn List(comptime T: type) type {
>    return struct {
>        items: []T,
>        len: usize,
>    };
>}
>
>const IntList = List(i32);
>const FloatList = List(f64);
>```
>Ici, <mark>**List**</mark> n’est pas un mécanisme générique à l’exécution : c’est une fonction qui retourne un type. <mark>**List(i32)**</mark> et <mark>**List(f64)**</mark> produisent deux types distincts.
>
>```zig
>comptime {
>    const x: u8 = 255;
>    // Erreur de compilation : débordement
>    _ = x + 1;
>}
>```
>Un débordement détectable à la compilation devient une erreur de compilation, même indépendamment du mode de build.
>
>**Allocateurs explicites**
>
>Zig ne cache pas les allocations mémoire. Toute fonction ou structure qui doit allouer reçoit généralement un <mark>**Allocator**</mark> en paramètre ; l’appelant choisit donc la stratégie d’allocation.
>
>```zig
>const std = @import("std");
>
>pub fn main() !void {
>    var gpa = std.heap.GeneralPurposeAllocator(.{}){};
>    defer _ = gpa.deinit();
>
>    const allocator = gpa.allocator();
>
>    const buffer = try allocator.alloc(u8, 32);
>    defer allocator.free(buffer);
>
>    @memset(buffer, 0);
>}
>```
>Cette conception rend les dépendances mémoire visibles et permet d’utiliser Zig dans des contextes très contraints : noyau, embarqué, temps réel ou cible freestanding.
>
><mark>**defer**</mark> et <mark>**errdefer**</mark>
><mark>**defer**</mark> exécute du code à la sortie du bloc courant, quel que soit le chemin d’exécution. <mark>**errdefer**</mark> ne s’exécute que si une erreur est retournée.
>
>```zig
>fn example(allocator: std.mem.Allocator) !void {
>    const data = try allocator.alloc(u8, 64);
>    defer allocator.free(data);
>
>    // Si une erreur survient après cette ligne,
>    // errdefer libère aussi les ressources acquises.
>    errdefer allocator.free(data);
>}
>```
><mark>**defer**</mark> sert à la libération de toute ressource : mémoire, fichiers, verrous, connexions réseau, etc. <mark>**errdefer</mark>** est particulièrement utile pour annuler proprement une opération partielle en cas d’échec.
>
>**Sécurité paramétrable**
>
>Zig propose quatre modes de compilation : <mark>**Debug**</mark>, <mark>**ReleaseSafe**</mark>, <mark>**ReleaseFast**</mark> et <mark>**ReleaseSmall**</mark>. Les vérifications de sécurité peuvent être activées ou désactivées selon le mode, voire localement dans une portion de code.
>
>|**Mode**|	**Optimisations**|	**Vérifications de sécurité**|
|:-:|:-:|:-:|
|Debug|	Non|	Oui|
|ReleaseSafe|	Oui|	Oui|
|ReleaseFast|	Oui|	Non|
|ReleaseSmall|	Oui|	Non|
>
>```zig
>var x: u8 = 255;
>x += 1; // Panique en Debug / ReleaseSafe
>```
>En mode sûr, un débordement provoque un arrêt contrôlé avec trace. En mode non sûr, ce même code devient un comportement indéfini ; Zig permet donc de choisir précisément où conserver les garde-fous et où les retirer pour la performance.
>
>**Arithmétique explicite**
>
>Les opérateurs standards +, - et * provoquent un comportement illégal en cas de débordement. Zig fournit aussi des opérateurs de wrapping et de saturation pour exprimer explicitement l’intention.
>
>```zig
>const a: u8 = 255;
>
>const wrapped = a +% 1; // 0
>const saturated = a +| 1; // 255
>```
>|**Opérateur**|	**Comportement**|
|:-:|:-:|
|**+**|	Débordement interdit|
|**+%**|	Retour au début de l’intervalle|
|**+\|**|	Sature à la valeur maximale|
|**-**|	Débordement interdit|
|**-%**|	Retour à la fin de l’intervalle|
|**-\|**|	Sature à la valeur minimale|
>
>Cette distinction évite qu’un débordement soit accidentellement silencieux, tout en laissant le contrôle nécessaire aux algorithmes bas niveau.
>
>**Réflexion et métaprogrammation**
>
>Zig permet d’inspecter les types à la compilation avec <mark>**@typeInfo**</mark>. La bibliothèque standard l’utilise notamment pour implémenter le formatage de texte en Zig, plutôt que de le coder en dur dans le compilateur.
>
>```zig
>const Header = struct {
>    magic: u32,
>    name: []const u8,
>};
>
>fn printFields(comptime T: type) void {
>    const info = @typeInfo(T).@"struct";
>
>    inline for (info.field_types, info.field_names) |FieldType, field_name| {
>        std.debug.print("{s}: {s}\n", .{
>            field_name,
>            @typeName(FieldType),
>        });
>    }
>}
>
>pub fn main() void {
>    printFields(Header);
>}
>```
>Ce programme affiche les noms et types des champs de Header à la compilation.
>
>**Intégration C sans FFI**
>
><mark>**@cImport**</mark> importe directement des types, variables, fonctions et macros simples depuis un en-tête C. Zig peut aussi traduire certaines fonctions C inline en Zig.
>
>```zig
>const c = @cImport(@cInclude("stdio.h"));
>
>pub fn main() void {
>    _ = c.printf("Bonjour depuis C\n");
>}
>```
>Zig peut également compiler du C directement :
>
>```bash
>zig build-exe hello.c -lc
>```
>Il peut enfin exporter une fonction Zig pour qu’un programme C l’appelle :
>
>```zig
>export fn add(a: i32, b: i32) i32 {
>    return a + b;
>}
>```
>```bash
>zig build-lib mathtest.zig
>zig build-lib mathtest.zig -dynamic
>```
>Cela produit respectivement une bibliothèque statique ou partagée utilisable depuis du code C.
>
>**Compilation croisée native**
>
>Zig peut compiler pour une autre architecture ou un autre système d’exploitation sans installer de chaîne d’outils séparée. La cible est passée avec <mark>**-target**</mark>.
>
>```bash
>zig build-exe hello.zig -target x86_64-windows
>zig build-exe hello.zig -target aarch64-linux
>zig build-exe hello.zig -target x86_64-macos
>```
>Zig embarque aussi des libc pour de nombreuses cibles ; avec -lc, il peut construire et réutiliser une libc telle que musl, ce qui permet notamment de produire des exécutables statiques.
>
>**Système de build intégré**
>
><mark>**zig build**</mark> orchestre la compilation, les tests, l’installation et l’exécution. Un projet initialisé avec <mark>**zig init**</mark> contient un <mark>**build.zig**</mark> et un <mark>**build.zig.zon**</mark>.
>
>```bash
>zig init
>zig build
>zig build test
>zig build run
>```
>Le système de build prend en charge les cibles, les modes d’optimisation, les dépendances, les bibliothèques système, les étapes personnalisées et la mise en cache des artefacts.
>
>**Ce qui distingue réellement Zig**
>
>- **Contrôle sans magie** : pas de macros, de préprocesseur, de surcharge d’opérateurs ou d’exceptions implicites.
>- **Mémoire explicite** : les allocations sont passées ou gérées explicitement via des allocateurs.
>- **Erreurs comme valeurs** : les erreurs font partie du type de retour et ne peuvent pas être ignorées.
>- **comptime unifié** : génération de types, validation et calculs à la compilation dans le même langage.
>- **Interopérabilité C très directe** : import d’en-têtes, compilation de C et export d’ABI C.
>- **Compilation croisée intégrée** : une seule installation de Zig peut cibler plusieurs plateformes.
>- **Sécurité ajustable** : les vérifications peuvent être conservées globalement ou désactivées localement pour la performance.
>
>Zig est donc particulièrement pertinent si vous voulez la proximité de C, mais avec une syntaxe moderne, des erreurs explicites, des tests intégrés et une chaîne de compilation plus cohérente. En revanche, il demande d’accepter une gestion mémoire manuelle et un écosystème encore jeune, avec une stabilité API moindre qu’un langage déjà en version 1.0.

{{% /expand %}}

[Réponse en pdf](Zig_Perplexity.pdf)

## 3. Analyse de la réponse

L'explication généré plus haut est bien complète et s'attaque a une multitude de détails et de points importants à la programmation en zig comme la déclaration de variable unique en signed ou unsigned, les splices, la gestion d'erreurs, les tests intégrés et l'exécution à la compilation. Il serait très difficile d'obtenir une telle quantité d'informations, labelliser de manière a ce qu'un débutant puisse le comprendre par de simples recherches manuelles directe ou même avec l'aide d'un autre LLM comme Gemini 4. Cependant, le modèle à commis une erreur fatale dans le cadre spécifique du cours que nous voulons donner: toutes l'informations est basées sur la version 0.16.0 alors que la version la plus à jour et celle que nous utilisons est 0.17.0. Ce problème est particulièrement claire lorsque nous considérons l'intégration à C, car la version que nous utilisons, contrairement à la version que le LLM a décidé d'utiliser, ne peut plus directement utiliser de Header écrit en C ce qui rend l'intégration plus ardu et consiste a une méthode complètement différente.

**L'information correcte**

Pour avoir les informations appropriés dans le cadre de notre cours, il serait favorable d'utiliser les ressources et la documentation officiel de Zig, car elles sont non seulement adapté à la version la plus récente de Zig (0.17.0) sur laquelle nous avons créer nos notes, mais également parce qu'elles sont conçus pour une utilisation directe en programmation ce qui en plus d'être plus utile a également la conséquence d'être beaucoup plus pousser dans les détails.

## 4. Audit des citations

**Citations du LLM**

- https://ziglang.org/documentation/master/index.html

Ceci est la documentation officiel de Zig, exactement celle qu'il est recommender d'utiliser et le LLM accomplis un bon travail à resumer les informations importantes et les caractéristiques de programmation en Zig présenter dans la page, mais il semble que les autres sources insistant sur la compatibilité en C l'ont poussé à utiliser de la documentation de la version 0.16.0 afin de conformer.

- https://andrewkelley.me/post/intro-to-zig.html

Ce lien mène au message d'annoncement de Zig fait par Andrew Kelley en 2016, le modèle l'a uniquement utiliser pour obtenir de l'information sur l'origine de Zig, donc son utilisation de l'article est correct malgré sa vieillesse, mais il est tout de même important de vérifier que du code désuet de la première version de Zig ne se trouve pas parmis l'information trouvée.

- https://en.wikipedia.org/wiki/Zig_(programming_language)

Cet article Wikipedia contient de l'information importante sur l'histoire de Zig et ces caractéristiques le séparant d'autres langages, mais il n'est pas a jour avec la version 0.17.0, il porte donc une partie de la faute pour laquelle le LLM à utiliser de la documentation pour 0.16.0.

- https://assets.theregister.com/2026/05/28/202616/

Cet article a comme sujet une interview avec Andrew Kelley, le créateur de Zig. Il contient une bonne quantité d'information sur la raison d'être de Zig et son histoire sans tomber vers de l'information n'étant plus à jour.

- https://www.centerconsulting.com/code-library/languages/zig

Ceci est un autre article contenant de l'information sur l'origine de Zig, ces caractéristiques et sa raison d'être, cependant il est également coupable de contenir de l'information désuet pour la version 0.17.0 à propos des headers en C et l'import direct de librairie. Il porte également une partie de la faute pour laquelle le LLM à utiliser de la documentation pour 0.16.0.

- https://zig.guide/getting-started/installation/

Quoi que correcte, cet article n'est pas utile pour notre cours puisque nous faisons l'utilisation de ZVM une machine virtuelle conçu pour la programmation en Zig.


- https://bloghints.com/programming-languages/zig-programming-language.php

Exactement comme l'article de centerconsulting.com, celui-ci porte sur l'origine de Zig, ces caractéristiques et sa raison d'être et il conserve également le défaut de contenir de l'information désuet pour la version 0.17.0 à propos des headers en C et l'import direct de librairie.

- https://langindex.dev/languages/zig/

Cette source ne m'est pas accessible.

## 5. Source pivot

La ressource primaire auquel le LLM a fait référence pour l'information qu'il a fait part est la documentation officiel de Zig: https://ziglang.org/documentation/master/index.html, les phrases et definition ne sont pas directement recopier, mais plutôt traduite puis recontextualisé de manière simple comme demandé dans le prompt initiale.

## 6. Sources retenues pour les notes de cours

Pour écrire la section théorique de nos notes de cours, nous avons sélectionné, principalement, la documentation officiel de zig, comme le LLM l'avait fait. Cette ressource est mise à jour régulièrement et est créée par les développeurs dérrière zig, elle est donc la meilleur ressource possible en ce qui est de l'information sur la programmation dans ce langage. Pour la section au départ de nos notes de cours sur l'origine et l'histoire de Zig, nous avons fait l'utilisation directe des sources que LLM a utilisé dans cette section de sa réponse, c'est-a-dire: le blog officiel d'Andrew Kelley (le créateur de Zig) et l'article de TheRegister reportant sur une interview avec Andrew. Nous avons utiliser ces articles, puisqu'ils semblaient être les plus en vue du fait que l'information qu'ils contiennent viens directement du créateur du langage de programmation. 

## 7. Ressources Youtube

Le langage n'a pas de chaine Youtube officiel pour discuter de l'état du langage, mais je recommande ces deux chaines qui font des vidéos d'analyse sur les changements à chaque nouvelles version de Zig.

https://www.youtube.com/@pokelego_dev

https://www.youtube.com/watch?v=fhO3Bru6hYI

https://www.youtube.com/@CodeWithCypert

https://www.youtube.com/watch?v=yWZxuZoH3j0

> [!info] Info
> La chaine de pokelego_dev porte un beaucoup plus centraliser sur Zig hors d'un simple survol des nouvelles versions, alors que CodeWithCypert ne se concentre pas entièrement sur ce
> langage dans ces vidéos.