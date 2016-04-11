Ce projet exige qu'on utilise la bibliothèque `glimagimp`.  
Vu qu'elle est directement distribuée sous forme binaire (Linux 64-bit) juste à côté de l'énoncé, il y a certaines précautions (moches) à prendre, comme changer la variable d'environnement `LD_LIBRARY_PATH` sous *nix (Linux, OS X).
Il y a quelques problèmes qui se posent : 
- C'est chiant de tout le temps devoir penser à faire `export LD_LIBRARY_PATH=$LD_LIBRRAY_PATH:lib`;
- Qu'est-ce qui se passe si je suis sous Windows ou OS X ? (Indice : Ca ne marche pas.)
- Qu'est-ce qui se passe si je suis sous Linux, mais 32-bits ? (Indice : non plus.)
  
Normalement ces problèmes ont déjà été résolus dans mon dépôt. Si vous ne voulez pas vous casser la tête, vous pouvez juste le télécharger dans son intégrité et supprimer les fichiers qui sont dans `src/` sauf ceux de `src/glimagimp` afin d'écrire les vôtres.
**_Je ne veux pas d'embrouilles avec leur détecteur de plagiat._**

Cependant, tout ça mérite des explications que je tente d'exposer sur cette page.  

## Les bibliothèques partagées (Shared Objects, Dynamically Loaded Libraries)
## Installation "normale" des bibliothèques partagées
## Installation "bricolée", méthode du prof
## Installation "bricolée", ma méthode