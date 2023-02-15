Afin d'alimenter les états de spin ±1 des centres NV, il faut générer un signal de fréquence 2,87 GHz (si le champ magnétique externe est nul) à proximité de l'échantillon. Il est donc nécessaire d'intégrer une chaîne RF au montage. Cette chaîne doit permettre de générer, d'amplifier puis de transmettre un signal RF avec l'antenne conçue pour l'expérience.

**Ajout d'un Switch**

Si l'on veut pouvoir contrôler précisément les instants et durées d'émission du signal RF, on doit intégrer à la chaîne un switch dont on présente ci-dessous le câblage.

![Câblage Switch RF](https://user-images.githubusercontent.com/92740883/215824432-eea0a773-92bc-4e51-a073-19a850dd477b.png)


On réalise un test qualitatif du comportement du Switch commandé par un générateur de pulses (PulseBlasterUSB de _SpinCore_). On envoie en entrée du Switch un signal sinusoïdal de fréquence arbitraire délivré par un générateur de fonctions, et sur la TTL un signal créneau délivré par le PulseBlasterUSB. À l'aide d'un picoscope, on observe les signaux en sortie du PulseBlasterUSB (vers TTL, en bleu) et en sortie de Switch (OUT1, en rouge). On observe bien que le Switch est passant lorsque la TTL est au niveau bas (< 0,8 V), et bloquant (signal détourné vers OUT2) lorsque la TTL est au niveau haut (> 2 V).

![Switch Pulse](https://user-images.githubusercontent.com/92740883/219076368-16c15de7-2673-4165-b860-099137b4d54e.png)
