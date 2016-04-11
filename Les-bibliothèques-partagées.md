Ce projet exige qu'on utilise la bibliothèque `glimagimp`.  
Ce qui est à savoir : 
- La version binaire ("[Librarie Graphique](https://elearning.u-pem.fr/mod/resource/view.php?id=23264)") est pour Linux 64-bit;
- L'exécutable du projet **_doit_** être lié avec elle par l'option `-lglimagimp` à la compilation (C'est indiqué dans le fichier texte `INSTALL` présent dans [les sources de `glimagimp`](https://elearning.u-pem.fr/mod/resource/view.php?id=23265));
- Pour que l'exécutable sache où se trouve `glimagimp.so`, il faut réciter une incantation à la con avant de
lancer le programme : `export LD_LIBRARY_PATH=$LD_LIBRRAY_PATH:lib` (assumant que `glimagimp.so` se trouve dans le dossier `lib` du projet, et que vous lancez votre exécutable depuis son dossier parent, ex. `./bin/imagimp`).

Il y a quelques problèmes qui se posent : 
- C'est chiant de tout le temps devoir penser à faire `export LD_LIBRARY_PATH=$LD_LIBRRAY_PATH:lib`;
- Qu'est-ce qui se passe si je suis sous Windows ou OS X ? (Indice : Ca ne marche pas.)
- Qu'est-ce qui se passe si je suis sous Linux, mais 32-bits ? (Indice : non plus.)
  
Normalement ces problèmes ont déjà été résolus dans mon dépôt. Si vous ne voulez pas vous casser la tête, vous pouvez juste le télécharger dans son intégrité et supprimer les fichiers qui sont dans `src/` (sauf ceux de `src/glimagimp`) afin d'écrire les vôtres.  
_C'est du sens commun, mais je ne veux pas d'embrouilles avec leur détecteur de plagiat._

Cependant, tout ça mérite des explications que je tente d'exposer sur cette page.  

## Les bibliothèques partagées (Shared Objects, Dynamically Loaded Libraries)
## Installation "normale" des bibliothèques partagées
## Installation "bricolée", méthode du prof
## Installation "bricolée", ma méthode