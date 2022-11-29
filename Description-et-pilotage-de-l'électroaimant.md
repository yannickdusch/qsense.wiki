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
- Ix1 = -I*[sin(φ)*sin(θ) + cos(θ)/√2]
- Ix2 = I*[sin(φ)*sin(θ) - cos(θ)/√2]
- Ix3 = I*[sin(φ)*sin(θ) + cos(θ)/√2] = -Ix1
- Ix4 = -I*[sin(φ)*sin(θ) - cos(θ)/√2] = -Ix2
- Iy1 = I*[cos(φ)*sin(θ) - cos(θ)/√2]
- Iy2 = -I*[cos(φ)*sin(θ) + cos(θ)/√2]
- Iy3 = -I*[cos(φ)*sin(θ) - cos(θ)/√2] = -Iy1
- Iy4 = I*[cos(φ)*sin(θ) + cos(θ)/√2] = -Iy2

où Ixi désigne le courant traversant la bobine i du plan de normale l'axe (x) et Iyj désigne le courant traversant la bobine j du plan de normale l'axe (y). I est une intensité constante fixée pour l'expérience. Le fonctionnement par paires de bobines opposées permet de ne travailler qu'avec quatre valeurs d'intensités.

Ci-dessous, on montre le résultat de simulation en 3D pour des paramètres _L_ = 12 cm ; _l_ = 5 cm ; _l__ = 6 cm ; _rex_ = 1,2 cm ; _rin_ = 0,6 cm ; θ = π/2 ; φ = 0 et I = 1 A. Sont affichées les lignes de champ (en gris) ainsi que la densité de flux magnétique dans la région centrale (champ vectoriel rouge, cube 5x5x5 mm3).

![image](https://user-images.githubusercontent.com/92740883/197772006-484c5554-dc90-4b20-b688-6256bf252dc2.png)


En supposant le problème linéaire (i.e. le champ généré au centre du dispositif est proportionnel à la somme des courants circulant dans les huit bobines identiques), on peut montrer que la norme du champ (son intensité B) est proportionnelle à I (en fait au produit N*I, où N est le nombre de spires dans les bobines) et ne dépend pas de θ et φ. Voir démonstration ci-dessous. Ainsi, on peut espérer pouvoir contrôler l'intensité du champ généré en réglant la seule valeur de I, en ayant pris soin de choisir de bonnes valeurs pour N et les paramètres géométriques lors de la fabrication pour éviter de devoir travailler avec des valeurs de courant trop grandes.

[[Démonstration]](https://github.com/yannickdusch/qsense/files/9858822/Demonstration.B.ne.depend.pas.de.theta.et.phi.pdf)

**III] Évaluation du champ magnétique et caractérisations**

> Dans cette section, on s'intéresse à plusieurs choses : 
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

- I1 = -I*[sin(φ)*sin(θ) + cos(θ)/√2]
- I2 = I*[sin(φ)*sin(θ) - cos(θ)/√2]
- I3 = I*[cos(φ)*sin(θ) - cos(θ)/√2]
- I4 = -I*[cos(φ)*sin(θ) + cos(θ)/√2]

> et donc : Ix1 = I1 ; Ix2 = I2 ; Ix3 = -I1 ; Ix4 = -I2 ; Iy1 = I3 ; Iy2 = I4 ; Iy3 = -I3 ; Iy4 = -I4

**VI] Contrôle du champ magnétique**

Afin de contrôler le champ magnétique produit au centre de l'électroaimant, on décide d'utiliser un capteur de champ 3 axes à effet Hall (réf. : _MagVector MV2_ de chez _Metrolab_). Ce capteur, avec lequel on communique via une carte _Genuino_ (_Arduino Uno_) par liaison SPI, permettra de récupérer en temps réel la donnée des trois composantes du champ directement sous l'échantillon et l'antenne (on doit s'assurer ici de rester dans la zone de travail définie plus haut).

Les composantes du champ sont mesurées selon trois axes propres au capteur et définis ci-dessous.

![image](https://user-images.githubusercontent.com/92740883/201928420-76b0e2cf-41a0-411b-a613-ae40a2a82857.png)

Ces trois axes (x,y,z) ne sont de fait pas confondus avec les axes (X,Y,Z) qui servent de références pour les coordonnées sphériques avec lesquelles on a défini les courants. On cherche alors à calculer les valeurs des composantes du champ selon ces derniers. On présente ci-dessous les relations liant les repères (x,y,z) et (X,Y,Z).

![Repères électroaimant capteur](https://user-images.githubusercontent.com/92740883/201932924-32189cbb-04c2-43c4-aa3b-e74f2e53c24b.png)

Ainsi, si le capteur renvoie les composantes Bx, By et Bz pour le champ magnétique, on peut récupérer les valeurs de BX, BY et BZ à l'aide des relations : 
- BX = cos(α)Bx - sin(α)By
- BY = - sin(α)Bx - cos(α)By
- BZ = - Bz

La norme (intensité) du champ magnétique s'écrit par ailleurs (élevée au carré) : B² = BX² + BY² + BZ² = Bx² + By² + Bz².

> Remarque : pour l'expérience, on travaillera a priori avec α = π/4.

Pour récupérer la donnée des angles (θ,φ) à partir des valeurs de BX, BY, et BZ (coordonnées sphériques définies dans le repère (X,Y,Z)), on propose les formules suivantes :

![image](https://user-images.githubusercontent.com/92740883/201948683-2c27348f-29f9-44a7-b9f4-6de54eaf363a.png)

**VII] Acquisition des données**

On communique avec le capteur via une carte _Genuino_. On propose deux modes d'acquisition des données : un mode continu (1 : le capteur envoie en permanence ses données avec un paramétrage préétabli) et un mode "à la demande" (2 : le capteur n'envoie ses données qu'après avoir reçu la consigne correspondante). On s'inspire des fonctions proposées par _Metrolab_, ainsi que du travail d'Oskar Bjoerkqvist ([github.com/oskarbjo/Metrolab_magvector_scripts](https://github.com/oskarbjo/Metrolab_magvector_scripts)), pour rédiger les codes dataMV2.ino (1) et triggerMV2.ino (2).