Une LUT est un tableau qui représente une fonction discrète associant une valeur d'entrée à une valeur de sortie.  
On pourrait "juste" stocker directement ladite fonction, mais il faudrait calculer sa valeur à chaque fois pour chaque entrée. Les LUTs sacrifient alors de l'espace mémoire pour plus de vitesse, car les résultats de la fonction y sont pré-calculés.  
  
Typiquement, on implémentera les LUTs de la sorte, à raison de 8 bits par canal :  
```C
/* uint8_t représente un octet positif. C'est pareil que unsigned char, mais c'est plus beau. */
#include <stdint.h> /* uint8_t */
typedef struct {
    uint8_t r[256], v[256], b[256];
} LUT_RVB;
/* Pour les ajustements indépendant des canaux, comme luminosité, 
 * contraste et inversion, on pourrait vouloir implémenter nos LUTs
 * comme ceci, si on veut préserver 512 octets. */
typedef struct {
    uint8_t gris[256];
} LUT;
```
Les pixels "traités" d'un calque sont alors calculés comme suit : 
```
Effacer pixels finaux;
Copier pixels de l'image originale vers les pixels finaux;
pour chaque LUT dans la liste
    pour chaque pixel des pixels finaux
        pixel.R = LUT.R[pixel.R];
        pixel.V = LUT.G[pixel.V];
        pixel.B = LUT.B[pixel.B];
```

[Ce PDF](http://www.xcitex.com/Resource%20Center/ProAnalyst/Application%20Notes/App%20Note%20151%20-%20Image%20Processing%20Brightness,%20Contrast,%20Gamma%20and%20Exponential.pdf) (voir après le milieu de la page 4) est une excellente ressource pour voir comment doivent se comporter les LUTs de luminosité, de contraste, et d'inversion.  
Vous savez maintenant créer les LUTs exigées par l'énoncé. Mais il reste le sépia !  
[Ce fichier](https://github.com/srhartono/Globulator/blob/master/ImageJ/luts/sepia.lut) représente une LUT (RVB) Sépia. On peut s'en servir comme base pour implémenter nos LUTs, qui pourraient faire varier le Sépia avec divers paramètres.

[La documentation de GIMP au sujet du blending](https://docs.gimp.org/en/gimp-concepts-layer-modes.html) est intéressante pour les modes de fusion de calque.