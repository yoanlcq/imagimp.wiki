Ce projet exige qu'on utilise la bibliothèque `glimagimp`.  
Ce qui est à savoir : 
- La version binaire ("[Librarie Graphique](https://elearning.u-pem.fr/mod/resource/view.php?id=23264)") est pour Linux 64-bit;
- L'exécutable du projet **_doit_** être lié avec elle par l'option `-lglimagimp` à la compilation (C'est indiqué dans le fichier texte `INSTALL` présent dans [les sources de `glimagimp`](https://elearning.u-pem.fr/mod/resource/view.php?id=23265));
- Pour que l'exécutable sache où se trouve `glimagimp.so`, il faut réciter une incantation à la con avant de
lancer le programme : `export LD_LIBRARY_PATH=$LD_LIBRRAY_PATH:lib` (assumant que `glimagimp.so` se trouve dans le dossier `lib` du projet, et que vous lancez votre exécutable depuis son dossier parent, ex. `./bin/imagimp`).

Il y a quelques problèmes qui se posent : 
- C'est chiant de tout le temps devoir penser à faire `export LD_LIBRARY_PATH=$LD_LIBRRAY_PATH:lib`; (Quand on connait pas on se dit "ça veut dire quoi ce truc ? :/")
- Qu'est-ce qui se passe si je suis sous Windows ou OS X ? (Indice : Ca ne marche pas.)
- Qu'est-ce qui se passe si je suis sous Linux, mais 32-bits ? (Indice : non plus.)
  
Normalement ces problèmes ont déjà été résolus dans mon dépôt. Si vous ne voulez pas vous casser la tête, vous pouvez juste le télécharger dans son intégrité et supprimer les fichiers qui sont dans `src/` (sauf ceux de `src/glimagimp`) afin d'écrire les vôtres.  
**Soyez cools. J'veux pas d'embrouilles avec leur détecteur de plagiat.**

Cependant, tout ce bazar mérite des explications que je tente de donner sur cette page.  
Comme ça vous saurez faire vos propres Makefiles tout propres et brilliants ! ;)

## Les bibliothèques partagées (Shared Objects, Dynamically Loaded Libraries)
#### C'est quoi ?
C'est presque comme un fichier `.o`, dans le sens où il contient du code **binaire** compilé pour **votre architecture et OS**. La différence, c'est que ce fichier là est conçu pour être chargé **à l'exécution** par les programmes qui en ont besoin.  
Les Unix-like les appellent "Shared Objects" (so) et Windows les appelle "Dynamically Loaded Libraries" (DLL).
Vu qu'ils aiment bien être différents chez Mac, il tentent de cacher ça dans des "Frameworks", ce qui est, d'un point de vue complètement neutre : nul, moche et tordu. Passons !

#### Ca sert à quoi ?
Généralement, vos utilisateurs ont leurs propres versions des bibliothèques partagées dont votre programme a besoin. Votre programme ne doit pas **embarquer** tout ce code avec lui. A la place, il en **dépend**.  
C'est mieux pour ces raisons : 
- Votre exécutable est plus léger.
- Les bibliothèques partagées installées chez l'utilisateur sont optimisées pour sa machine.
- La plupart des bibliothèques partagées sont communément utilisées (Ex. la bibliothèque math), et ce serait con que chaque exécutable vienne avec sa propre copie du code.

Exemple simple : `printf()` et `cos()`. Quand vous compilez votre programme qui utilise ces fonctions, vous le faites dépendre **implicitement** de la bibliothèque standard et de la bibliothèque mathématique standard (sous Linux, `libc.so` et `libm.so`. Sous Windows, je sais pas c'est bizarre).  
Quand vous distribuez ce programme, et que votre utilisateur le lance, c'est **sa** version de `cos()` qui est invoquée, qui peut très bien différer de **votre** version de `cos()`. Peut-être qu'il a un super CPU et que sa version est optimisée pour ça.  
Un autre excellent exemple serait OpenGL. Quand vous distribuez votre programme, vous n'embarquez pas votre driver OpenGL avec. A la place, les fonctions OpenGL sont chopées depuis le driver de votre utilisateur.

## En quoi ça nous concerne ?
On a déjà _lié_ plusieurs fois nos exécutables avec des bibliothèques partagées. C'est l'option `-l` à la compilation ! `-lSDL -lSDL_image -lGL` etc.  
Si vous distribuez votre exécutable, et que le **loader** de votre **utilisateur** ne trouve pas les bibliothèques partagées requises par votre programme, **_il ne pourra pas l'exécuter_**.  
Sous Linux, cela lance une erreur du genre : `./imagimp/bin/imagimp: error while loading shared libraries: libglimagimp.so: cannot open shared object file: No such file or directory`.  

Généralement, les bibliothèques partagées sont installées dans un dossier standard, où votre OS **sait** qu'il doit chercher ici.  
Sous Linux, c'est `/usr/lib/` voire `/usr/lib/x86_64-linux-gnu`.  
Sous Windows, je sais pas c'est bizarre. Ca peut suffire de placer les DLL dans le dossier de l'exécutable, mais ça remet en question leur utilité. 

Quand on utilise une bibliothèque partagée qui **n'est pas installée dans les dossiers standards**, on a certaines précautions à prendre : 
- On doit dire où se trouve la bibliothèque partagée, **à la compilation**;
- On doit dire où se trouve la bibliothèque partagée, **pour l'exécution**;

Ces deux étapes sont malheureusement distinctes. La première est facile à réaliser : Si votre bibliothèque partagée est dans votre dossier `lib`, vous devez juste compiler avec l'option `-Llib` (juste avant les `-l`).

Pour la deuxième, je connais deux façons de faire, que je présente ci-dessous.
  
## Installation "bricolée", méthode du prof
Sous Linux (et OS X peut-être ?), il y a un moyen d'indiquer au **loader d'exécutables** le chemin d'un dossier personnalisé où chercher les bibliothèques partagées. On peut le faire par ce qu'on appelle une _variable d'environnement_, qui s'appelle en l'occurrence `LD_LIBRARY_PATH`.  
Si votre bibliothèque partagée est dans votre dossier `lib`, alors vous allez vouloir faire ce qui suit : 
```bash
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:lib/
```
`export` est un built-in de votre shell pour étendre la modification de votre variable à une variable d'environnement. Cette modification n'est active que pour le terminal où vous l'avez commise.
Les deux points `:` indiquent la **concaténation de chemins**. C'est comme une addition de chemins.

Normalement, vous n'aurez pas de problèmes à exécuter `./bin/votre_executable`.

## Installation "bricolée", ma méthode
La méthode ci-dessus est quand même vachement intrusive (en plus d'être juste chiante). Il y a un moyen "standard" de faire ce qu'on a fait, et ça implique l'**éditeur de liens** (qui est inclus avec GCC).  
Basiquement, il suffit de compiler avec ces lignes (si on a la bibliothèque partagée `glimagimp` dans le dossier `lib`) : 
`-Llib -Wl,-rpath,lib -Wl,-rpath,../lib -lglimagimp`  
`-Wl` signifie "tiens, passe cette option à l'éditeur de liens".  
`-rpath` est une option de l'éditeur de liens qui permet d'embarquer, **dans l'exécutable**, des chemins qui précisent où trouver les bibliothèques partagées introuvables ailleurs.  

C'est la méthode que j'utilise dans ce dépôt. A vous de choisir, cela dit.

## Comment créer ma propre bibliothèque partagée ?
Dans ce dépôt, je garde juste les sources de `glimagimp`, qui sont recompilées en bibliothèque partagée par mon `Makefile` au besoin. Ce n'est pas inintéressant de savoir comment on peut faire ça : 
- Compiler les fichiers `.o` nécéssaires avec l'option `-fPIC` ("Position-Independant Code");
- Coller tous les fichier `.o` ensemble avec les options `-fPIC` et `-shared`.
Sous Windows, vos fichiers sources doivent spécifier les fonctions exportées pour des DLL. C'est facilement fait avec l'attribut `__declspec(dllexport)`, de la sorte :  
```C
__declspec(dllexport) int foo(int bar);
```  
Je ne vais pas m'étendre sur le sujet, mais si ça vous intéresse vous pouvez Googler ça ou me poser des questions. ;)

## Comment voir les dépendances d'un exécutables ?
Sous Linux, l'utilitaire `ldd` vous permet d'afficher à la console les dépendences d'un exécutable que vous lui donnez en argument. C'est **pratique pour repérer les dépendences manquantes**.
Faites le sur divers programmes, parfois vous allez halluciner. ;)

## Wrapping up
J'espère que cette petite intro aux bibliothèques partagées a été claire et que si vous aviez des problèmes, elle les a résolus. Si vous rencontrez un problème, vous pouvez m'en parler, et comme ça je peux aussi enrichir cette page au besoin. ;) See ya.