Le premier objectif de ce projet est de parvenir à réaliser une simple expérience d'ODMR. On souhaite pouvoir observer, à champ nul, la baisse de luminescence caractéristique qui survient lorsque le diamant est excité à la fréquence de 2,87 GHz. Pour ce faire, on réalise un montage composé d'un chemin optique permettant d'éclairer le diamant avec un laser, puis de récolter les photons issus de la désexcitation des centres NV ; d'une chaîne RF permettant de générer et amplifier un signal réalisant un balayage en fréquences. Ci-dessous, on présente le schéma détaillé du montage.

![Montage 1er ODMR](https://user-images.githubusercontent.com/92740883/214257743-7c6c5585-2810-4884-95d5-33061df58a89.png)

La caractérisation du VCO, réalisée sur un analyseur de spectre et dont on a tiré la courbe ci-après, a permis de pouvoir régler le signal rampe fourni par le générateur de fonctions. On remarque ainsi que la fréquence 2,87 GHz est atteinte pour une consigne de 5,3V en entrée du VCO (sous réserve que le circuit soit adapté en impédance). Pour espérer observer une baisse de luminescence, il faut donc générer un signal rampe qui passe par cette valeur. Pour l'expérience, on choisit l'intervalle 4-6V.

![image](https://user-images.githubusercontent.com/92740883/218516190-fab1c864-6f2e-4fad-bc38-2599608804c6.png)


Ci-dessous, une image de la toute première courbe obtenue. L'intensité délivrée par le capteur est faible, mais l'on observe bien une baisse de luminosité pour un certain niveau de tension.

![1ers résultats](https://user-images.githubusercontent.com/92740883/214260705-6bd29e32-35e5-4104-932f-9a023eee566c.jpg)


En utilisant un picoscope (montage ci-dessous), on peut extraire ces courbes avec un ordinateur (logiciel _PicoScope 6_) pour pouvoir ensuite les traiter.

![Montage ODMR 1 1 2](https://user-images.githubusercontent.com/92740883/217030168-adbe18fa-f40f-4250-bd1f-2a954b678251.png)

On obtient alors, toujours à champ nul :

![image](https://user-images.githubusercontent.com/92740883/217030094-21d81762-0110-4074-aeb5-0487c8a726b4.png)

Si l'on considère la courbe de caractérisation du VCO sur la bande 4-6V (présentée ci-dessous), on peut en extraire une équation linéaire.

![image](https://user-images.githubusercontent.com/92740883/217292740-91c0db64-5b42-4119-b9d9-98e69005d42c.png)

Ces valeurs permettent alors de convertir les tensions (mesurées par le picoscope) en fréquences et ainsi d'afficher, sur une période, la tension de sortie du photodétecteur en fonction de la fréquence. On réalise au passage une autre acquisition de ce genre, en ajoutant cette fois-ci un champ magnétique externe (de norme inconnue) généré par un aimant permanent. On affiche ci-dessous les deux courbes obtenues.

![image](https://user-images.githubusercontent.com/92740883/217294643-9932bab8-3775-409d-bb44-f0f158c6838e.png)


On réalise d'autres essais sur une plage de fréquences plus grande (on élargit la plage de tensions en entrée du VCO à 3-7V). On fait une mesure d'abord sans puis avec champ. Les résultats sont présentés ci-dessous. Des courbes d'interpolation (lorentziennes) sont ajoutées.

![cwodmr_nofield](https://user-images.githubusercontent.com/92740883/218519309-485bc9e7-49c9-4eb5-a22d-40ec910bede8.png)

![cwodmr_field](https://user-images.githubusercontent.com/92740883/218519329-000240a5-f2b1-4712-b3f2-1440d7c8b73e.png)


Si l'on veut augmenter la précision de la mesure, on peut faire en sorte d'amplifier le signal délivré par le détecteur. Ci-dessous, on présente un montage utilisant un modèle de photodétecteur différentiel qui permet de renvoyer un signal amplifiant fortement la différence de mesure entre ses deux capteurs. On utilise le picoscope pour pouvoir récupérer les courbes sur un ordinateur.

![Montage ODMR 1 2](https://user-images.githubusercontent.com/92740883/215446419-9c145022-1771-44ef-91ff-ba1baf3d321b.png)


On peut vouloir également faire de l'imagerie. En utilisant la caméra ORCA-Flash4.0 V3 de Hamamatsu, on peut observer l'image du diamant luminescent et noter des baisses périodiques d'intensité lumineuse.

![Montage ODMR 1 3](https://user-images.githubusercontent.com/92740883/215446834-b1a15de8-adf1-4768-99d0-d2c5cd577fa3.png)


![Setup_Camera3_reduced](https://user-images.githubusercontent.com/92740883/215707696-8a8cfcc1-b43d-4554-8316-860cea9df7e9.jpg)
