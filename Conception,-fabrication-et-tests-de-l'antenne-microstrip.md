Pour les besoins de notre expérience, nous souhaitons reproduire le modèle d'antenne microstrip proposé dans la publication de Kento Sasaki, Yasuaki Monnai, Soya Saijo, et al. intitulée "_Broadband, large-area microwave antenna for optically detected magnetic resonance of nitrogen-vacancy centers in diamond_" (2016). Cette antenne est prévue pour transmettre autour de 2,87 GHz, ce qui correspond à la bande de fréquence permettant d'exciter les états fondamentaux porteurs des doublets d'électron de spin ±1.

Le projet sera développé sur le logiciel KiCad6.0.

> Aides au développement : 
> - "Designing a PCB patch antenna for Wifi and Bluetooth | KiCad | Philip Salmony" (YouTube)
> - antenna-theory.com

**I] Généralités - Considérations sur le régime HF**

L'antenne est alimentée par un circuit amont (typiquement : circuit 50Ω). Pour transmettre un maximum de puissance, il est nécessaire de réaliser une adaptation d'impédance. Cette adaptation est progressive le long de la ligne de courant et peut se faire via l'adoption d'une certaine forme pour la tige de l'antenne. Dans notre cas, la publication emploie une méthode d'adaptation linéaire. Les impédances source et de charge sont alors reliées linéairement. Ceci explique la forme trapézoïdale de la tige.

**II] Modélisation et paramétrage**

Pour concevoir le prototype de l'antenne, nous nous basons sur les paramètres fournis dans la publication (valeurs en mm). L'objectif premier est de reproduire à l'identique cette antenne, puis de réaliser quelques variantes.

![Schéma antenne](https://user-images.githubusercontent.com/92740883/195640668-3fd56b8c-d822-4a2d-9ad0-7a5d3237b617.PNG)


Les paramètres importants sont ici _g_, _r_, _R_ et _s_. Ces paramètres sont reliés aux grandeurs électriques de l'antenne.

La publication nous donne (dans l'approximation du circuit LRC pour l'antenne) :
- _L0 ∝ r_
- _R0 ∝ 1/(R-s-r)_
- _C0 ∝ (R+s-r)/g_

Ainsi : _Ω0² = 1/(L0*C0)_ ∝ _g/(r(R+s-r))_

Et donc à pulsation constante : _g ∝ r(R+s-r)_.

En posant g0 = 0,1 mm et r0 = 0,5 mm, on peut lier _g_ et _r_ par la relation (pour _R_ et _s_ constants aux valeurs données ci-dessus) : _g/g0 = (r(R+s-r))/(r0(R+s-r0))_

Ce qui donne la relation adimensionnée _52g = 10,9r - r²_

Ainsi en théorie, si on fixe l'une ou l'autre des valeurs on est capable de retrouver l'autre pour que la fréquence centrale de l'antenne soit conservée.

**III] Prototypage maison**

Pour la v01 du prototype, on utilise un modèle à trois couches ( Cu | FR4 | Cu ). L'antenne est découpée dans la couche supérieure et est alimentée à sa base par un connecteur coaxial (SMA). On néglige pour l'instant la couche de résine sur le dessus. Les épaisseurs souhaitées sont de 18 µm pour le cuivre et 1,6 mm pour le FR4.

Cette première version est conçue intégralement dans le _PCB Editor_ de KiCad. On n'associe aucun schéma électrique à l'antenne (_Schematic Editor_ sur KiCad) et on n'importe donc pas d'empreintes de composants dans le _PCB Editor_. On commence par tracer la forme de l'antenne sur la couche 'Margin', puis on trace par-dessus la zone à remplir de cuivre en plaçant autant de points que nécessaire (on travaille ici sur la couche 'F.Cu'). Pour un remplissage optimal, on efface au préalable le dessin d'appui (couche 'Margin'). Sur la couche 'Edge.Cuts', on définit la forme de la carte (rectangle de 60 x 20 mm).

Ce processus est suffisant pour un prototype "fait maison". Dans l'optique d'une fabrication faite par un prestataire extérieur (mieux doté en matériel), on ajoute l'empreinte du connecteur SMA en bord de carte.

On réalise par la même occasion et suivant le même procédé deux autres prototypes pour lesquels on change certains paramètres. Les différentes versions de l'antenne ont été réalisées à la main en changeant à chaque fois la valeur du gap _g_. Seule la valeur du petit rayon _r_ a été modifiée en conséquence pour conserver (en théorie) la valeur de la fréquence centrale. On s'appuie pour cela sur la relation (adimensionnée) : _52g = 10,9r - r²_

On obtient au final : 
- v01 : g = 0,1 => r = 0,5 [version originale]
- v02 : g = 0,2 => r = 1,06
- v03 : g = 0,3 => r = 1,69

Les trois prototypes sont fabriqués de manière artisanale par un procédé d'insolation.

**IV] Commande chez un fabricant**

On veut cette fois réaliser fidèlement l'antenne proposée dans la publication de Sasaki, Monnai et Saijo. Dans le _PCB Editor_ de KiCad, on rajoute au modèle v01 l'empreinte du connecteur SMA. Cette empreinte a été réalisée à la main à partir des dimensions connues du connecteur dont on dispose (les valeurs sont données en mm).

![Empreinte SMA](https://user-images.githubusercontent.com/92740883/195808890-2633d037-0fb4-4932-b746-81c455939be6.PNG)


On définit de plus un schéma électrique dans le _Schematic Editor_ auquel on associe l'empreinte du connecteur.

![image](https://user-images.githubusercontent.com/92740883/195625244-9960b9f8-8ed2-4737-86ad-8839328263e1.png)


Le PCB est commandé chez _Eurocircuits_. Passer par un fabricant spécialisé permet de gagner en précision et en finitions (l'antenne est livrée avec la couche de résine protectrice sur le dessus). On ajoute quelques informations et repères sur la couche 'F.Silkscreen' pour faciliter l'identification et l'utilisation de l'antenne.

![image](https://user-images.githubusercontent.com/92740883/195627709-bd76e593-f0ce-43a7-ba1a-1d4a68508465.png)


**V] Tests et traitement de données**

On teste en premier lieu les trois premiers prototypes d'antenne (v01, v02, v03) grâce à un analyseur. Le connecteur SMA est soudé directement sur le cuivre en bout d'antenne.

![Prototypes Antennes](https://user-images.githubusercontent.com/92740883/195810263-c29ff7ba-d32f-4fec-a3e9-eb571823f5bc.jpg)


L'analyseur permet de réaliser un balayage en fréquences. Il envoie un signal sur un port émetteur (noté 1) et mesure la quantité de puissance réfléchie vers ce même port (coefficient S11). On doit observer un creux de réflexion autour de la fréquence centrale de l'antenne.

En balayant de 1 à 4 GHz, on obtient ainsi une courbe de réflexion (exprimée en dB) en fonction de la fréquence. Les trois courbes sont réalisées puis affichées avec MatLab.

![Reponse_antennes](https://user-images.githubusercontent.com/92740883/195792520-8b51a9b1-745f-486d-aa02-1cfe7310dfbe.png)


On voit que l'on perd en qualité à mesure que l'on s'écarte du design original. En effet, on observe que la fréquence centrale et le facteur de qualité diminuent lorsque les valeurs de _g_ et _r_ augmentent. On peut en déduire que la formule liant _g_ et _r_ (à fréquence centrale constante) calculée au-dessus n'est pas valide.

On teste de la même manière l'antenne fabriquée par _Eurocircuits_ dont la carte est présentée ci-dessous avec son connecteur SMA.

![Antenne Eurocircuits](https://user-images.githubusercontent.com/92740883/195841109-e0514903-8e69-4d70-8843-d7f770c373e6.jpg)


On trace la courbe de réflexion dans un tableur.

![image](https://user-images.githubusercontent.com/92740883/195848717-a6133f1c-e517-4159-a15d-bc0d3b4a5d0c.png)

Il est alors intéressant de comparer la réponse de cette antenne avec celle du prototype v01.

![image](https://user-images.githubusercontent.com/92740883/195858106-6e24cae0-3f8b-4f24-9f60-f3e11d0738c5.png)
