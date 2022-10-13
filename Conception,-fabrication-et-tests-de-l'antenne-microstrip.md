Pour les besoins de notre expérience, nous souhaitons reproduire le modèle d'antenne microstrip proposé dans la publication de Kento Sasaki, Yasuaki Monnai, Soya Saijo, et al. intitulée "_Broadband, large-area microwave antenna for optically detected magnetic resonance of nitrogen-vacancy centers in diamond_" (2016).

Le projet sera développé sur le logiciel KiCad6.0.

> Aides au développement : 
> - "Designing a PCB patch antenna for Wifi and Bluetooth | KiCad | Philip Salmony" (YouTube)
> - antenna-theory.com

**I] Généralités - Considérations sur le régime HF**

L'antenne est alimentée par un circuit amont (typiquement : circuit 50Ω). Pour transmettre un maximum de puissance, il est nécessaire de réaliser une adaptation d'impédance. Cette adaptation est progressive le long de la ligne de courant et peut se faire via l'adoption d'une certaine forme pour la tige de l'antenne. Dans notre cas, la publication emploie une méthode d'adaptation linéaire. Les impédances source et de charge sont alors reliées linéairement. Ceci explique la forme trapézoïdale de la tige.

**II] Modélisation et paramétrage**

**III] Prototypage maison**

**IV] Commande chez un fabricant**

**V] Tests et traitement de données**