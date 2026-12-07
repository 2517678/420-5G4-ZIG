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

Zig n'a pas encore atteint la version 1.0, et sa bibliotheque standard change encore beaucoup. Cela la rend moin attraillante pour de grandes entreprises avec beaucoup d'argent en jeu, mais cela n'a pas empecher une grande communauter open-source a se developper autour.

Ce language est particulierement adapte aux programmes proches du materiel et sensibles aux performances : outils de ligne de commande, serveurs a faible latence, bases de donnees, noyaux ou pilotes, systemes embarques, logiciels temps reel, plugins WebAssembly et bibliotheques exposees via l'ABI C.

Pour le bien de ce cours, nous allons utiliser la version 0.17 qui est, en date du 2 octobre 2026, la derniere version publier.

## Introduction a l'ecriture de programmes

#### Installation

Vue que Zig est en developpement constant, nous allons utiliser [ZVM (Zig Version Manager)](https://www.zvm.app/), qui va nous permettre d'installer notre version facilement et controller les futures versions quand elles sortirons.

