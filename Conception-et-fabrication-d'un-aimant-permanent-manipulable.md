Dans un premier temps, on peut vouloir se passer complètement de l'électroaimant. On se contente alors d'appliquer un champ magnétique externe généré par un aimant permanent. En utilisant le capteur MV2 placé juste en dessous de l'échantillon, on peut connaître en bonne approximation l'intensité et la direction du champ que l'on applique en approchant l'aimant.

Pour des soucis de praticité, on veut se doter d'un outil qui permette de manipuler avec aisance l'aimant permanent.

On utilise des petits aimants de récupération, tous de forme cylindrique et de dimensions quelconques. L'aimant plus gros que l'on crée par assemblage se compose de deux parties dont les dimensions sont présentées ci-dessous.

![Aimant permanent schéma](https://user-images.githubusercontent.com/92740883/218553584-937de637-e1ec-46da-97ad-9e7e02a2e3e4.png)


L'outil conçu prend la forme d'une pince. Ses extrémités creuses (trous cylindriques dont les dimensions sont celles présentées ci-dessus) viennent accueillir les deux parties de l'aimant (la partie la plus large venant sur le dessus). La pince est fabriquée par impression 3D.

![image](https://user-images.githubusercontent.com/92740883/217588525-940dfbca-291c-4c55-bfa8-e1e2f2469c10.png)


Ses dimensions sont présentées ci-dessous.

![Dessin pince aimant](https://user-images.githubusercontent.com/92740883/218686916-20615176-ce84-47c2-9d21-b55980bd48ae.png)


Le champ généré est dirigé de l'une des parties à l'autre. Une simple pression sur le manche permet de rapprocher les deux côtés, intensifiant le champ qui règne dans la zone d'intérêt, où le champ est supposé parallèle aux faces circulaires des aimants. Une rapide simulation (stationnaire 2D, sur _Comsol_) permet de visualiser qualitativement le champ que l'on génère avec un tel aimant. Pour la simulation, on a choisi par défaut le néodyme N35.

![image](https://user-images.githubusercontent.com/92740883/218499009-3f3e7e68-c3a5-4ba3-bb85-dd37eb8e66d2.png)


On présente ci-dessous le résultat d'une simulation 3D. Le champ de vecteurs est situé dans un pavé droit de 4×4×2 mm³, à égale distance des axes de révolution des deux aimants.

![image](https://user-images.githubusercontent.com/92740883/219320171-54251e4b-a982-4b05-8eaf-432cb5b18998.png)


On se propose de comparer les résultats de simulation avec des résultats expérimentaux. Pour cela, on se dote du capteur MagVector MV2 et l'on s'arrange pour disposer l'aimant permanent comme montré ci-dessous.

![Test Permagnet](https://user-images.githubusercontent.com/92740883/219606965-42f0f82b-cea5-44f8-9414-4a64d4ef2e1b.png)


On exporte les résultats de simulation 3D afin d'en traiter les données (5×5×3 = 75 vecteurs de champ). Le champ moyen calculé vaut (dans le repère (x,y,z)) : 
- Bx = -15,4824 mT
- By = 0,0034 mT
- Bz = 0,6826 mT

Dans le repère (X,Y,Z) du capteur on a donc : 
- BX = By = 0,0034 mT
- BY = -Bx = 15,4824 mT
- BZ = -Bz = -0,6826 mT

Ce qui nous donne, en coordonnées sphériques : 
- Bsim = 15,50 mT
- ϴsim = 1,6149 rad = 0,51π rad
- ϕsim = 1,5706 rad = 0,50π rad

On réalise une mesure à l'aide du programme MF3Dplot.py développé dans le cadre de l'utilisation du capteur.

![Mesure Aimant](https://user-images.githubusercontent.com/92740883/219689711-a074b7aa-b1bd-4336-b7bf-077380735c2b.png)


On obtient : 
- Bm = 10,55 mT
- ϴm = 0,5π rad
- ϕm = 0,5π rad

L'aimant réel est donc un peu moins puissant que l'aimant au néodyme N35 de la simulation.