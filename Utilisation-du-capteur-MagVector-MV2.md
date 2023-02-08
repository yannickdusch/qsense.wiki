Afin de contrôler le champ magnétique produit au centre de l'électroaimant, on décide d'utiliser un capteur de champ 3 axes à effet Hall (réf. : _MagVector MV2_ de chez _Metrolab_). Ce capteur, avec lequel on communique via une carte _Genuino_ (_Arduino Uno_) par liaison SPI, permettra de récupérer en temps réel la donnée des trois composantes du champ directement sous l'échantillon et l'antenne (on doit s'assurer ici de rester dans la zone de travail définie).

Les composantes du champ sont mesurées selon trois axes propres au capteur et définis ci-dessous.

![image](https://user-images.githubusercontent.com/92740883/201928420-76b0e2cf-41a0-411b-a613-ae40a2a82857.png)

Ces trois axes (x,y,z) ne sont de fait pas confondus avec les axes (X,Y,Z) qui servent de références pour les coordonnées sphériques avec lesquelles on a défini les courants d'alimentation. On cherche alors à calculer les valeurs des composantes du champ selon ces derniers. On présente ci-dessous les relations liant les repères (x,y,z) et (X,Y,Z).

![Repères électroaimant capteur](https://user-images.githubusercontent.com/92740883/201932924-32189cbb-04c2-43c4-aa3b-e74f2e53c24b.png)

Ainsi, si le capteur renvoie les composantes Bx, By et Bz pour le champ magnétique, on peut récupérer les valeurs de BX, BY et BZ à l'aide des relations : 
- BX = cos(α)Bx - sin(α)By
- BY = - sin(α)Bx - cos(α)By
- BZ = -Bz

La norme (intensité) du champ magnétique s'écrit par ailleurs (élevée au carré) : B² = BX² + BY² + BZ² = Bx² + By² + Bz².

> Remarque : pour l'expérience, on travaillera a priori avec α = π/4.

Dans le cas d'une utilisation plus rudimentaire (sans électroaimant ; avec un champ externe généré par un aimant permanent), on peut se donner le référentiel suivant : 

![Schéma assemblage PCBs](https://user-images.githubusercontent.com/92740883/217549575-eadc77de-6bfb-41da-96f5-9db147765a7c.png)


Ainsi, avec α = -π/2, on a directement : 
- BX = By
- BY = Bx
- BZ = -Bz

Pour récupérer la donnée des angles (θ,φ) à partir des valeurs de BX, BY, et BZ (coordonnées sphériques définies dans le repère (X,Y,Z)), on propose les formules suivantes :

![image](https://user-images.githubusercontent.com/92740883/201948683-2c27348f-29f9-44a7-b9f4-6de54eaf363a.png)


**I] Communication SPI et acquisition des données sous Arduino**

On communique avec le capteur via une carte _Genuino_. On propose deux modes d'acquisition des données : un mode continu (1 : le capteur envoie en permanence ses données avec un paramétrage préétabli) et un mode "à la demande" (2 : le capteur n'envoie ses données qu'après avoir reçu la consigne correspondante). On s'inspire des fonctions proposées par _Metrolab_, ainsi que du travail d'Oskar Bjoerkqvist ([github.com/oskarbjo/Metrolab_magvector_scripts](https://github.com/oskarbjo/Metrolab_magvector_scripts)), pour rédiger les codes dataMV2.ino (1) et triggerMV2.ino (2) (cf. dossier [MV2 Arduino](https://github.com/yannickdusch/qsense/tree/main/MV2%20Arduino)).

Selon la documentation du _MagVector MV2_ (disponible sur [metrolab.com](https://www.metrolab.com/fr/products/magvector-mv2/)), le protocole de communication avec le capteur passe par l'envoie de paquets (bus) de données de 16 bits. Ces paquets définissent alors une commande que le capteur sera en mesure d'interpréter. Ci-dessous est présenté un récapitulatif des commandes possibles.

![Data SPI](https://user-images.githubusercontent.com/92740883/204825151-35980678-4864-44a1-8c2b-1ae98dbd385a.png)


**II] Traitement des données sous Python**

L'exploitation du capteur se fait via un programme Python. Une interface permet à l'utilisateur de recevoir et de traiter les données pour les rendre explicites (la carte _Genuino_ ne transmet que des valeurs binaires proportionnelles au champ).

Le programme processMV2.py permet de lire les données envoyées par le capteur, les convertir (coordonnées sphériques) puis les afficher en direct à l'écran  sous la forme d'une fenêtre.

Le programme askMV2.py permet d'envoyer une consigne au capteur via une invite de commande et de recevoir en retour les valeurs du champ converties. On se sert des coefficients (sensibilité et compensation en mode digital/analogique) fournis par la documentation du capteur pour réaliser ces conversions.

Le programme MF3Dplot.py permet d'afficher en direct le champ magnétique sous forme d'un vecteur à trois dimensions. Sa projection sur le plan (x-y) est aussi affichée. Si activée lors de l'appel de la classe dédiée 'MF3D', la décomposition en coordonnées sphériques (φ et θ) est aussi affichée au format polaire.