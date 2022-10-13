Welcome to the FRENCH VERSION of the qsense wiki!

**INTRODUCTION :**

Nous souhaitons mesurer le spectre ODMR d'un échantillon de diamant comportant des centres NV.
On suppose en premier lieu que le laser émet en continu pendant tout le processus (le domaine optique reste statique). Voir ci-dessous un schéma du montage mis en œuvre.

![Diagramme Fonctionnel laser continu](https://user-images.githubusercontent.com/92740883/194595312-83c5235b-64e4-4cf3-8a72-d62adeae8e20.png)

Nous emploierons deux méthodes pour la mesure du spectre ODMR.

• Méthode pas à pas : on acquiert les données (mesure de luminosité provenant du centre NV) une par une pour un nombre fini de fréquences dans la plage considérée. Les données sont acquises à chaque occurrence d'une boucle 'for' (à chaque tour : réglage fréquence -> excitation antenne -> acquisition image -> extraction luminosité pixel cible).

• Méthode continue : les données sont acquises en continu pendant un balayage en fréquences.

Dans un second temps, nous nous concentrerons sur l'utilisation d'un laser pulsé. Voir ci-dessous un schéma du montage mis en œuvre.

![Diagramme Fonctionnel laser pulsé](https://user-images.githubusercontent.com/92740883/194595649-e917f075-3446-4714-afd9-b14d1ac8de71.png)
