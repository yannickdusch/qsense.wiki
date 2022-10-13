Pour les besoins de notre expérience, nous souhaitons reproduire le modèle d'antenne microstrip proposé dans la publication de Kento Sasaki, Yasuaki Monnai, Soya Saijo, et al. intitulée "_Broadband, large-area microwave antenna for optically detected magnetic resonance of nitrogen-vacancy centers in diamond_" (2016). Cette antenne est prévue pour transmettre autour de 2,87 GHz, ce qui correspond à la bande de fréquence permettant d'exciter les états fondamentaux porteurs des doublets d'électron de spin ±1.

Le projet sera développé sur le logiciel KiCad6.0.

> Aides au développement : 
> - "Designing a PCB patch antenna for Wifi and Bluetooth | KiCad | Philip Salmony" (YouTube)
> - antenna-theory.com

**I] Généralités - Considérations sur le régime HF**

L'antenne est alimentée par un circuit amont (typiquement : circuit 50Ω). Pour transmettre un maximum de puissance, il est nécessaire de réaliser une adaptation d'impédance. Cette adaptation est progressive le long de la ligne de courant et peut se faire via l'adoption d'une certaine forme pour la tige de l'antenne. Dans notre cas, la publication emploie une méthode d'adaptation linéaire. Les impédances source et de charge sont alors reliées linéairement. Ceci explique la forme trapézoïdale de la tige.

**II] Modélisation et paramétrage**

Pour concevoir le prototype de l'antenne, nous nous basons sur les paramètres fournis dans la publication (valeurs en mm). L'objectif premier est de reproduire à l'identique cette antenne, puis de réaliser quelques variantes.

![image](https://user-images.githubusercontent.com/92740883/195638154-58d862cc-1353-4917-a05a-afbf2dcad291.png)

**III] Prototypage maison**

Pour la v01 du prototype, on utilise un modèle à trois couches ( Cu | FR4 | Cu ). L'antenne est découpée dans la couche supérieure et est alimentée à sa base par un connecteur coaxial (SMA). On néglige pour l'instant la couche de résine sur le dessus.

Cette première version est conçue intégralement dans le _PCB Editor_ de KiCad. On n'associe aucun schéma électrique à l'antenne (_Schematic Editor_ sur KiCad) et on n'importe donc pas d'empreintes de composants dans le _PCB Editor_. On commence par tracer la forme de l'antenne sur la couche 'Margin', puis on trace par-dessus la zone à remplir de cuivre en plaçant autant de points que nécessaire (on travaille ici sur la couche 'F.Cu'). Pour un remplissage optimal, on efface au préalable le dessin d'appui (couche 'Margin').

Ce processus est suffisant pour un prototype "fait maison". Dans l'optique d'une fabrication faite par un prestataire extérieur (mieux doté en matériel), on ajoute l'empreinte du connecteur SMA en bord de carte.

**IV] Commande chez un fabricant**

![image](https://user-images.githubusercontent.com/92740883/195625244-9960b9f8-8ed2-4737-86ad-8839328263e1.png)

![image](https://user-images.githubusercontent.com/92740883/195627709-bd76e593-f0ce-43a7-ba1a-1d4a68508465.png)

**V] Tests et traitement de données**