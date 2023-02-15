Afin d'alimenter les états de spin ±1 des centres NV, il faut générer un signal de fréquence 2,87 GHz (si le champ magnétique externe est nul) à proximité de l'échantillon. Il est donc nécessaire d'intégrer une chaîne RF au montage. Cette chaîne doit permettre de générer, d'amplifier puis de transmettre un signal RF avec l'antenne conçue pour l'expérience.

**Ajout d'un Switch**

Si l'on veut pouvoir contrôler précisément les instants et durées d'émission du signal RF, on doit intégrer à la chaîne un switch dont on présente ci-dessous le câblage.

![Câblage Switch RF](https://user-images.githubusercontent.com/92740883/215824432-eea0a773-92bc-4e51-a073-19a850dd477b.png)


On réalise un test qualitatif du comportement du Switch commandé par le générateur de pulses. On envoie en entrée du Switch un signal sinusoïdal de fréquence arbitraire, et sur la TTL un signal créneau délivré par le PulseBlasterUSB.

![Switch Pulse](https://user-images.githubusercontent.com/92740883/219076368-16c15de7-2673-4165-b860-099137b4d54e.png)
