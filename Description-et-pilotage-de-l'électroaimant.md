Pour cette expérience, on souhaite pouvoir appliquer à l'échantillon de diamant un champ magnétique homogène permanent dont on pourrait contrôler l'intensité et la direction à l'aide d'un électroaimant.

Les bobines de Helmholtz tridimensionnelles (trois paires de bobines disposées perpendiculairement deux à deux) peuvent permettre de créer un champ homogène dans une zone relativement étendue à des intensités plutôt faibles (on s'en sert généralement pour compenser le champ magnétique terrestre). On souhaite cependant pouvoir créer un champ homogène de plus haute intensité dans une zone plus réduite (de la taille de notre échantillon).

On s'intéresse donc au design d'électroaimant proposé dans la publication de Jianing Li, Huaping Wang, Qing Shi et al. intitulée "_Biped Walking of Magnetic Microrobot in Oscillating Field for Indirect Manipulation of Non-Magnetic Objects_" (2020). Illustration ci-dessous.

![Électroaimant](https://user-images.githubusercontent.com/92740883/197227287-72475d00-6e74-417d-b2ca-0285cd8c13ef.PNG)


Ce modèle, prévu à l'origine pour faire se déplacer des objets magnétiques, doit pouvoir intégrer le montage en laissant de la place à l'antenne et au diamant au milieu ainsi qu'à la tête de microscope qui viendra s'insérer par le haut.

**I] Description de l'électroaimant**

Ce design comporte huit bobines de cuivre (avec cœur en fer) qui se répartissent dans les huit sommets d'un parallélépipède dont les plans diagonaux sont des carrés. Ces huit bobines sont des cylindres dont les axes pointent vers le centre de la structure (zone où l'on placera l'échantillon).

**II] Simulations**

Afin de comprendre comment se comporte le champ magnétique dans la zone d'intérêt, on procède en amont à des simulations sur le logiciel _Comsol Multiphysics_. On travaille en solution statique avec le module "_AC/DC | Magnetic Fields (mf)_".

En premier lieu, on simule en 2D les quatre bobines appartenant à un même plan diagonal (modèle présenté ci-dessous). Les dimensions de la structure (côté _L_ du carré) et des bobines (longueurs _h__ et _l_ et diamètres _w_ et _c_ du cœur et de la bobine) sont passées en paramètres globaux. On paramètre également l'intensité des quatre courants mis en jeu. Les bobines (cuivre, cœur en fer) sont placées dans de l'air. On définit un domaine infini aux abords de la région simulée. 

![Simu2D_électroaimant](https://user-images.githubusercontent.com/92740883/197492676-c6e7d2ba-9c11-4dad-ab1d-9ee673e8b49e.PNG)


Cette première simulation permet de comprendre comment coupler l'intensité des courants alimentant les quatre bobines d'un même plan diagonal pour pouvoir contrôler l'orientation du champ dans ce plan. Ci-dessous on introduit les paramètres considérés pour définir l'orientation du champ dans le plan y-z (même démarche dans le plan x-z).

![Champ bobines plan yz](https://user-images.githubusercontent.com/92740883/197536528-6cd16a23-0dd3-49ac-8462-26a1789a4a74.png)


Afin de produire un champ magnétique homogène orienté selon un angle α (en radians) par rapport à l'axe (y), on peut appliquer aux bobines des courants continus d'intensités égales à (I étant une amplitude fixée pour le problème) : 
- I1 = I*cos(α + 3π/4)
- I2 = I*cos(α + π/4)
- I3 = I*cos(α - π/4)
- I4 = I*cos(α - 3π/4)

> De même, dans le plan x-z, où l'orientation serait définie par un angle β (en radians) par rapport à l'axe (-x), on a des courants définis tels que : 
> - I1' = I'*cos(β + 3π/4)
> - I2' = I'*cos(β + π/4)
> - I3' = I'*cos(β - π/4)
> - I4' = I'*cos(β - 3π/4)

À titre d'illustration, on présente ci-dessous les résultats de la simulation pour _L_ = 12 cm ; _c_ = 15*√2 mm ; _w_ = 8 mm ; _l_ = 5 cm ; _h__ = 6 cm ; α = π/2 et I = 1 A. À noter que les paramètres sont fixés arbitrairement pour l'instant (on choisit des valeurs plausibles). On trace les lignes de champs (en gris) ainsi que le champ vectoriel représentatif (en bleu, échelle logarithmique), que l'on vient affiner au centre (zone de 5x5 mm² affichée en rouge). Dans cette zone où l'on viendra placer l'échantillon, le champ généré semble homogène en première approche. L'intensité du champ dépend de I.

![image](https://user-images.githubusercontent.com/92740883/197482900-13bb80be-f9dd-46e5-9b7b-819dd0b3bd36.png)


On réalise ensuite une simulation en trois dimensions avec les mêmes considérations. Les effets observés dans les deux plans diagonaux perpendiculaires sont ajoutés l'un à l'autre. Le passage en 3D permet de comprendre comment définir les courants dans les huit bobines pour pouvoir contrôler l'orientation du champ dans l'espace (définie pour l'instant par les deux angles α et β). On y (re)définit les paramètres géométriques suivants : 
- _L_ : dimension caractéristique de la structure (hauteur du parallélépipède)
- _l_ : longueur des bobines
- _l__ : longueur des cœurs de bobines
- _rex_ : rayon externe des bobines
- _rin_ : rayon interne des bobines (rayon des cœurs)

![image](https://user-images.githubusercontent.com/92740883/197526750-3400ca05-66ac-4f22-8cef-32374d9b9b8c.png)

Pour des raisons pratiques, on décide de passer en coordonnées sphériques pour la description et le contrôle du champ magnétique dans l'espace. Ainsi, le champ (vectoriel) en un point peut être défini par ses coordonnées (B,θ,φ) où B est son intensité (sa norme), θ son angle (en radians) par rapport à l'axe vertical (z) et φ l'angle (en radians) de sa projection sur le plan x-y par rapport à l'axe (x).

![Coordonnées sphériques champ](https://user-images.githubusercontent.com/92740883/197601102-2c36f29d-57eb-45a0-a37b-4f94d4b2c173.png)

Sous ces coordonnées, on définit alors les courants qu'il faut appliquer aux huit bobines pour générer un champ dans la direction voulue. En partant des conditions aux limites, on extrapole pour trouver : 
- Ix1 = -I*[sin(φ)*sin(θ) + cos(θ)/2]
- Ix2 = I*[sin(φ)*sin(θ) - cos(θ)/2]
- Ix3 = I*[sin(φ)*sin(θ) + cos(θ)/2] = -Ix1
- Ix4 = -I*[sin(φ)*sin(θ) - cos(θ)/2] = -Ix2
- Iy1 = I*[cos(φ)*sin(θ) - cos(θ)/2]
- Iy2 = -I*[cos(φ)*sin(θ) + cos(θ)/2]
- Iy3 = -I*[cos(φ)*sin(θ) - cos(θ)/2] = -Iy1
- Iy4 = I*[cos(φ)*sin(θ) + cos(θ)/2] = -Iy2

où Ixi désigne le courant traversant la bobine i du plan de normale l'axe (x) et Iyj désigne le courant traversant la bobine j du plan de normale l'axe (y). I est une intensité constante fixée pour l'expérience. Le fonctionnement par paires de bobines opposées permet de ne travailler qu'avec quatre valeurs d'intensités.

Ci-dessous, on montre le résultat de simulation en 3D pour des paramètres _L_ = 12 cm ; _l_ = 5 cm ; _l__ = 6 cm ; _rex_ = 1,2 cm ; _rin_ = 0,6 cm ; θ = π/2 ; φ = 0 et I = 1 A. Sont affichées les lignes de champ (en gris) ainsi que la densité de flux magnétique dans la région centrale (champ vectoriel rouge, cube 5x5x5 mm3).

![image](https://user-images.githubusercontent.com/92740883/197772006-484c5554-dc90-4b20-b688-6256bf252dc2.png)


En supposant le problème linéaire (i.e. le champ généré au centre du dispositif est proportionnel à la somme des courants circulant dans les huit bobines identiques), on peut montrer que la norme du champ (son intensité B) est proportionnelle à I (en fait au produit N*I, où N est le nombre de spires dans les bobines) et ne dépend pas de θ et φ. Voir démonstration ci-dessous. Ainsi, on peut espérer pouvoir contrôler l'intensité du champ généré en réglant la seule valeur de I, en ayant pris soin de choisir de bonnes valeurs pour N et les paramètres géométriques lors de la fabrication pour éviter de devoir travailler avec des valeurs de courant trop grandes.

[[Démonstration]](https://github.com/yannickdusch/qsense/files/10345540/Demonstration.B.ne.depend.pas.de.theta.et.phi.pdf)

**III] Évaluation du champ magnétique et caractérisations**

> Dans cette partie, on s'intéresse à plusieurs choses : 
> - l'intensité du champ moyen dans la zone centrale en fonction des paramètres géométriques de la structure
> - l'homogénéité du champ dans la zone centrale en fonction des paramètres géométriques de la structure
> - l'intensité du champ moyen dans la zone centrale en fonction du produit N*I

Afin de garantir l'homogénéité du champ produit dans la zone de travail, on doit trouver un critère qui puisse permettre d'évaluer cette homogénéité. Ainsi, en fonction des dimensions de la région d'intérêt, on va définir une marge d'erreur acceptable pour laquelle on veut que le champ entre deux points de cette région ne diffère pas d'au plus cette marge. Si on considère le champ magnétique en deux points de l'espace (grandeurs vectorielles), on peut par exemple considérer la norme du vecteur différence et vérifier qu'elle reste inférieure à la marge d'erreur fixée.

![Écart à la moyenne champ](https://user-images.githubusercontent.com/92740883/198035591-40f5e5f8-4661-46cc-b0db-2d6f84eb0821.png)


Pour tout point d'évaluation du champ, on calcule la valeur τ = 100*||dB||/||Bmoy|| (taux d'erreur en pourcentage), puis on s'intéresse au maximum de τ sur l'ensemble des points d'évaluation du champ. C'est ce τMAX que l'on veut garder inférieur à la marge fixée.

On réalise une série de simulations pour voir comment évoluent l'intensité du champ moyen (Bmoy) et l'écart à la moyenne (τMAX) en fonction des paramètres géométriques _l__ et _rin_. Tous les autres paramètres sont fixés pour l'occasion. On s'arrange pour qu'il n'y ait jamais de contact physique entre les bobines/cœurs de bobines. Le champ risque d'être faussé si l'on ne prend pas ces précautions.
> _L_ = 12,0 cm ; _l_ = 5,0 cm ; _rex_ = 1,2 cm ; N = 1000 ; I = 0,5 A ; θ = 2π/5 rad ; φ = 5π/12 rad (direction quelconque)

Pour chaque simulation, on exporte les données (5x5x5 = 125 points de mesure du champ dans la zone centrale) au format CSV.

À _rin_ fixé (0,5 cm), on observe notamment que l'intensité du champ moyen et l'écart à la moyenne croissent avec _l__.

![image](https://user-images.githubusercontent.com/92740883/198624282-93fe5db0-6e11-4d22-8c8e-e8a29504fa46.png)


De même, à _l__ fixé, l'intensité du champ moyen tend à croître avec _rin_.

![image](https://user-images.githubusercontent.com/92740883/198630840-70c0eb1d-2b4a-47b2-84c3-3e048314e5f5.png)


En revanche, l'écart à la moyenne ne semble pas suivre de tendance particulière, hormis croître grossièrement avec _l__. Il est possible ici que ce paramètre soit influencé par le maillage de la simulation.

![image](https://user-images.githubusercontent.com/92740883/198632034-69fc75c4-bc06-4157-a8d7-ee756eff9278.png)


On fixe maintenant les valeurs de _l__ et _rin_ pour voir comment évoluent Bmoy et τMAX en fonction de _l_. 
> _L_ = 12,0 cm ; _l__ = 6,7 cm ; _rin_ = 0,8 cm ; _rex_ = 1,2 cm ; N = 1000 ; I = 0,5 A ; θ = 2π/5 rad ; φ = 5π/12 rad

![image](https://user-images.githubusercontent.com/92740883/198983651-60fe7c62-b03e-4383-8b75-ded864c69a61.png)


Bmoy croît linéairement avec _l_. L'intensité du champ moyen augmente lorsque _l_ tend vers _l__. τMAX en revanche ne suit pas de tendance particulière.


On s'intéresse ensuite à l'évolution de Bmoy en fonction du produit N*I (exprimé en sp.A [spires.Ampère] pour l'occasion). On fixe les paramètres géométriques.
> _L_ = 12,0 cm ; _l__ = 6,7 cm ; _l_ = 6,0 cm ; _rin_ = 0,8 cm ; _rex_ = 1,2 cm ; θ = 2π/5 rad ; φ = 5π/12 rad

![image](https://user-images.githubusercontent.com/92740883/200340027-4633361d-92db-4264-ace8-1b958605a836.png)


On retrouve bien la dépendance linéaire. On a également représenté τMAX qui reste ici constant.

Pour l'expérience ODMR, on veut pouvoir générer des champs statiques de l'ordre de 0 à 50 mT. Pour l'homogénéité, on s'autorise une marge d'erreur de 5% (i.e. on veut τMAX < 5%) sur l'ensemble de la zone de travail. On définit pour cette dernière un pavé de 5x5x1 mm3. À partir des résultats précédents, on fixe les paramètres à des valeurs que l'on juge optimales.

> _l__ = 6,7 cm ; _l_ = 6,0 cm ; _rin_ = 0,8 cm ; _rex_ = 1,2 cm ; I = 0,8 A ; N = 2000 (soit N*I = 1600 sp.A)

On réalise de plus quelques simulations (avec cette fois 5x5x3 = 75 points d'évaluation du champ) pour voir comment évoluent le champ moyen et τMAX en fonction de la dimension principale de la structure : la hauteur _L_. Considérer une tranche plus fine dans la hauteur (axe (z)) pour la zone d'évaluation du champ permet en outre de diminuer naturellement le τMAX calculé (car si {A} ⊂ {B}, alors τMAXa <= τMAXb). Ces résultats, présentés ci-dessous, nous permettent alors de déterminer une valeur minimale de _L_ assurant le respect de cahier des charges.

![image](https://user-images.githubusercontent.com/92740883/200335873-1591b64a-e61b-42b8-b5bf-5eb274ce1b7e.png)


Ainsi, pour _L_ = 13,0 cm (et N*I = 1600 sp.A), on peut espérer générer un champ moyen de 22,52 mT pour lequel l'erreur sur l'homogénéité ne dépasse pas 4,38 % dans la région d'intérêt.

À noter que le choix de _L_ dépend également des contraintes du montage de l'expérience. Il faut en outre que l'électroaimant contienne assez d'espace libre pour que la tête du microscope puisse être approchée du diamant par le dessus. On veillera donc à ne pas choisir de valeur trop petite pour _L_ lors de l'étape du dimensionnement.

On réalise enfin de nouvelles simulations pour caractériser le champ selon la forme des cœurs de bobine (chanfrein sur l'arrête circulaire du côté pointant vers le centre). On introduit pour cela un paramètre _c_ décrivant la cote du chanfrein (en mm).

![Cote chanfrein](https://user-images.githubusercontent.com/92740883/200958248-55ff330b-6f9b-4c0d-b586-c4319f80f9ec.png)


On fixe les autres paramètres de simulation : 
> _L_ = 13,0 cm ; _l__ = 7,0 cm ; _l_ = 6,0 cm ; _rin_ = 0,8 cm ; _rex_ = 1,0 cm ; I = 0,5 A ; N = 3000

![image](https://user-images.githubusercontent.com/92740883/200885577-2f21d2cd-76e5-45f2-8c4e-bf3367b629f9.png)


Ainsi, on observe que l'intensité du champ moyen diminue lorsque la cote du chanfrein augmente (i.e. lorsque la section de la pointe des cœurs de bobine diminue).

On en profite pour vérifier numériquement que la norme du champ au centre reste constante, peu importe la direction dans laquelle on le génère (i.e. B est indépendant de (θ,φ)). On réalise pour cela quelques simulations de champ généré dans différentes directions à I constant (axes (1,0,0) ; (0,1,0) ; (0,0,1) et (-1,-1,-1)). Les résultats sont présentés ci-dessous.

![image](https://user-images.githubusercontent.com/92740883/211019644-af196fac-b4fe-4a6c-8b0a-9b74a497476b.png)

On observe ainsi de légères variations de la valeur de B (valeur du champ au centre de l'électroaimant). Pour s'assurer que la norme ne varie pas avec les angles, on peut éventuellement choisir de la réguler à l'aide d'un correcteur PID. Plus globalement, on va chercher à réguler les trois coordonnées sphériques (B,θ,φ) à l'aide d'un correcteur PID.

**IV] Dimensionnement du prototype**

Cette étape doit permettre de déterminer - en tenant compte des caractérisations précédentes - les valeurs réelles des paramètres qui viendront alimenter une ultime simulation et serviront à la fabrication du prototype.

Pour pouvoir dimensionner l'électroaimant, il faut tout d'abord connaître les paramètres de la bobine. Celle-ci est définie par un rayon interne _rin_ (rayon du cœur) ; un rayon externe _rex_ ; une longueur _l_ et une épaisseur de fil _e_. Ces données permettent en l’occurrence de calculer le nombre de couches K = (_rex_ - _rin_)/_e_ ; le nombre de rangées M = _l_/_e_ et donc le nombre de tours N = K*M.

On peut alors calculer avec une bonne approximation la longueur de fil de cuivre _f_ qui constitue une bobine. On a :  _f_ = M × K × 2π(_rin_ + K × _e_/2)

[[Démonstration]](https://github.com/yannickdusch/qsense/files/9965860/Calcul.de.la.longueur.du.fil.constituant.la.bobine.pdf)

![Calcul longueur fil bobine Qsense](https://user-images.githubusercontent.com/92740883/200616720-f71aab86-59cd-46d7-9949-c0defdc8b3c5.png)


Sachant que la résistivité du cuivre à 20° vaut ρ = 1,724E-8 Ω.m, on peut calculer la résistance du fil : R = ρ × _f_/(π(_e_/2)²).

La puissance dissipée par effet joule dans une bobine vaut alors P = R × i² [W] où i ∈ {Ix1 ; Ix2 ; Iy1 ; Iy2}. Cette donnée permettra de calculer l'intensité maximale de courant à ne pas dépasser pour ne pas endommager la bobine.

**V] Alimentation**

On a vu que la génération du champ 3D implique l'utilisation de quatre courants (un courant par paire de bobines opposées). En effet, on a trouvé que |Ix3| = |Ix1| ; |Ix4| = |Ix2| ; |Iy3| = |Iy1| et |Iy4| = |Iy2|. On peut donc se limiter à quatre sources de courant indépendantes. On note désormais Ix1 = I1 ; Ix2 = I2 ; Iy1 = I3 et Iy2 = I4, ce qui donne :

- I1 = -I*[sin(φ)*sin(θ) + cos(θ)/2]
- I2 = I*[sin(φ)*sin(θ) - cos(θ)/2]
- I3 = I*[cos(φ)*sin(θ) - cos(θ)/2]
- I4 = -I*[cos(φ)*sin(θ) + cos(θ)/2]

> et donc : Ix1 = I1 ; Ix2 = I2 ; Ix3 = -I1 ; Ix4 = -I2 ; Iy1 = I3 ; Iy2 = I4 ; Iy3 = -I3 ; Iy4 = -I4

**VI] CAO et fabrication**

On propose un modèle de structure simple et aéré fabricable par impression 3D. Les différentes pièces, identiques, peuvent s'emboîter entre elles. L'espace laissé au dessus, en dessous et sur les côtés permet de faire passer des éléments d'optique, des supports, l'échantillon, ainsi que l'antenne et le capteur MV2.

![CAO électroaimant](https://user-images.githubusercontent.com/92740883/211028264-ab7ce2af-ac2b-4175-81fd-d049abd3d851.png)


De plus, afin de garantir le maintien des éléments au centre de la structure, on propose un design de support dans lequel on pourra insérer l'antenne (à travers) et le capteur (en butée), et destiné à accueillir l'échantillon de diamant en son centre.

On définit une v1 composée de deux pièces séparée (Dessus/Dessous) pour faciliter l'impression à plat.
Des studs sont ajoutés aux quatre coins pour prévenir l'encastrement.

![image](https://user-images.githubusercontent.com/92740883/211033710-fa7d3aff-2ff4-4c7d-915e-22eeebf6e74d.png)


> Impression 3D le 25/11/22 sur Prusa MK3+ (PLA Silver, remplissage 100%).
>
> Remarque : pièces très fines, encastrement impossible sur les studs (trops grossiers à ce niveau d'impression), donc rabotage et fixation avec de la colle forte. Malgré tout, la rigidité est bonne et le maintien des PCB satisfaisant.

![image](https://user-images.githubusercontent.com/92740883/211037917-fcc2f3cf-759b-4397-a96e-c99312ddf513.png)


On définit une v2 sur laquelle on supprime les studs (surfaces de contacts laissées plates).
On élargit les deux pièces (+2 mm de chaque côté). Les pièces sont prévues dès la conception pour être fixées avec de la colle forte.

![image](https://user-images.githubusercontent.com/92740883/211034202-1f6b85d0-3c33-4382-8159-f5ec027f8068.png)


