Pour cette expérience, on souhaite pouvoir appliquer à l'échantillon de diamant un champ magnétique homogène permanent dont on pourrait contrôler l'intensité et la direction à l'aide d'un électroaimant.

Les bobines de Helmholtz tridimensionnelles (trois paires de bobines disposées perpendiculairement deux à deux) peuvent permettre de créer un champ homogène dans une zone relativement étendue à des intensités plutôt faibles (on s'en sert généralement pour compenser le champ magnétique terrestre). On souhaite cependant pouvoir créer un champ homogène de plus haute intensité dans une zone plus réduite (de la taille de notre échantillon).

On s'intéresse donc au design d'électroaimant proposé dans la publication de Jianing Li, Huaping Wang, Qing Shi et al. intitulée "_Biped Walking of Magnetic Microrobot in Oscillating Field for Indirect Manipulation of Non-Magnetic Objects_" (2020). Illustration ci-dessous.

![Électroaimant](https://user-images.githubusercontent.com/92740883/197227287-72475d00-6e74-417d-b2ca-0285cd8c13ef.PNG)


Ce modèle, prévu à l'origine pour faire se déplacer des objets magnétiques, doit pouvoir intégrer le montage en laissant de la place à l'antenne et au diamant au milieu ainsi qu'à la tête de microscope qui viendra s'insérer par le haut.

**I] Description de l'électroaimant**

Ce design comporte huit bobines de cuivre (avec cœur en fer) qui se répartissent dans les huit sommets d'un parallélépipède dont les plans diagonaux sont des carrés. Ces huit bobines sont des cylindres dont les axes pointent vers le centre de la structure (zone où l'on placera l'échantillon).

**II] Simulations**

Afin de comprendre comment se comporte le champ magnétique dans la zone d'intérêt, on procède en amont à des simulations sur le logiciel _Comsol Multiphysics_.

En premier lieu, on simule en 2D les quatre bobines appartenant à un même plan diagonal.

Cette première simulation permet de comprendre comment coupler l'intensité des courants alimentant les quatre bobines d'un même plan diagonal pour pouvoir contrôler l'orientation du champ dans ce plan. Ci-dessous on introduit les paramètres considérés pour définir l'orientation du champ dans le plan y-z (même démarche dans le plan x-z).

![Champ bobines plan yz](https://user-images.githubusercontent.com/92740883/197263690-306f42d9-5aa8-4051-bb02-0beabc2e78f4.png)


Afin de produire un champ magnétique homogène orienté selon un angle φ (en radians) par rapport à l'axe y, on peut appliquer aux bobines des courants continus d'intensités égales à (I étant une amplitude fixée pour le problème) : 
- I1 = I*cos(φ + 3π/4)
- I2 = I*cos(φ + π/4)
- I3 = I*cos(φ - π/4)
- I4 = I*cos(φ - 3π/4)

De même, dans le plan x-z, où l'orientation serait définie par un angle Ψ (en radians) par rapport à l'axe (-x), on a des courants définis tels que : 
- I1' = I'*cos(Ψ + 3π/4)
- I2' = I'*cos(Ψ + π/4)
- I3' = I'*cos(Ψ - π/4)
- I4' = I'*cos(Ψ - 3π/4)

**III] Évaluation du champ magnétique**

Afin de garantir l'homogénéité du champ produit dans la zone de travail, on doit trouver un critère qui puisse permettre d'évaluer cette homogénéité. Ainsi, en fonction des dimensions de la région d'intérêt, on va définir une marge d'erreur acceptable pour laquelle on veut que le champ entre deux points de cette région ne diffère pas d'au plus cette marge. Si on considère le champ magnétique en deux points de l'espace (grandeurs vectorielles), on peut par exemple considérer la norme du vecteur différence et vérifier qu'elle reste inférieure à la marge d'erreur fixée.