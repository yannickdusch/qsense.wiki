# Structure globale
La structure du programme est la suivante :  
```
│   main.py
│
├───app
│   │   menu.py
│   │   settings.json
│   │   settings.py
│   │   theme.py
│   │   utils.py
│   │
│   ├───exports
│   ├───pages
│   │   │   home.py
│   │   │   login.py
│   │   │   odmr.py
│   │   │   pico_ui.py
│   │   │   pulse_ui.py
│   │   │   rabi.py
│   │   │
│   │   └───subscripts
│   │           AFG3252.py
│   │           MF3D.py
│   │           pico.py
│   │           pulse.py
│   │           spinapi.py
│   │
│   └───resources
│           odmr.png
│           pico.png
│           pulse.png
```

Le fichier `main.py` sert de point d'entrée au programme : c'est lui qui doit être exécuté pour pouvoir démarrer l'interface.  
Le dossier `app`, quant à lui, contient tout le reste de l'application.  
La racine du dosssier `app` contient tous les fichiers utilisés par l'ensemble de l'application :  
* `menu.py` contient la liste des pages et leur lien à afficher dans le menu en haut à droite de l'interface  
* `settings.json` contient différents paramètres au format JSON, utilisables par n'importe quel module du programme  
* `settings.py` contient les fonctions nécessaires pour accéder aux paramètres de settings.json  
* `theme.py` contient la mise en forme globale des pages : c'est ici que sont définis le header et le footer, qui seront appliqués sur chaque page de l'UI
* `utils.py` contient quelques fonctions utilitaires liées à l'UI, utilisées dans la plupart des pages  

Le dossier `app` contient également les sous dossiers :  
* `exports`, initialement vide, sert à stocker les fichiers exportés par l'utilisateur pour qu'il puisse y accéder  
* `resources` contient les images utilisées sur la page d'accueil
* `pages` contient la plus grande partie de l'interface, à savoir les différentes pages en elles-mêmes

Le dossier `pages` contient, à sa racine, toutes les différentes pages, telles que `pico_ui.py` ou `odmr.py`. Il contient également le sous-dossier `subscripts`, qui sert à contenir les différents modules permettant la communication avec les instruments, tels que `pico.py` ou `pulse.py`  
# Détails par fichier