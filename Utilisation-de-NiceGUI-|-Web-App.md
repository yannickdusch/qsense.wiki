# Outils utilisés
L'interface utilise le framework NiceGUI. La création des éléments de l'UI et la mise en page sont en grande partie documentées sur le [site de NiceGUI](https://nicegui.io/reference), mais des exemples plus précis et spécifiques à notre cas d'utilisation seront détaillés plus loin.  
NiceGUI étant lui même basé sur le framework Quasar, il est possible d'affecter des classes/props Quasar à n'importe quel élément NiceGUI. Une liste des différentes classes est disponible dans [la documentation de Quasar](https://quasar.dev/) (Plus spécifiquement, les onglets "Style & Identity" et "Layout and Grid")

# Mise en page 
La création d'interface et la mise en page de différents éléments de NiceGUI repose sur l'indentation et l'incapsulation ; Il est possible de créer des conteneurs, dans lesquels on peut stocker des éléments, ou d'autres conteneurs. On peut également affecter des classes/props Quasar aux conteneurs ou éléments, pour, par exemple, modifier leur alignement, taille, etc...
Une fois tous les éléments créés, on peut lancer l'interface grâce à `ui.run()` 
Les conteneurs peuvent être : 
* Une ligne : `ui.row()`
* Une colonne : `ui.column()`
* Une "carte" : `ui.card()`
* Un "menu" : `ui.menu()`
* Un "dialog" i.e. une popup : `ui.dialog()`
* ...  

Par exemple :
```python
from nicegui import ui

with ui.row():
    ui.label("1")
    ui.label("2")
    ui.label("3")

ui.run()
```
Permet d'obtenir trois labels de texte sur une même ligne :  
[Exemple 1]()  
Un autre exemple, ou l'on créer des sous-conteneurs : 
```python
from nicegui import ui

with ui.column():
    with ui.row():
        ui.label("1")
        ui.label("2")
        ui.label("3")
    with ui.row():
        ui.label("4")
        ui.label("5")
        ui.label("6")

ui.run()
```
Permet d'obtenir deux lignes de labels de texte :  
[Exemple 2]()  
On peut également donner un nom aux différents éléments et conteneurs, pour les modifier par la suite ; ce n'est qu'au moment de leur déclaration (lors de l'appel à ui.xxx() ) que leur mise en page et position sont définies, toute modification de l'élément/conteneur par la suite n'aura pas d'effet sur celles-ci.    

```python
from nicegui import ui

with ui.card() as example_card:
    with ui.row() as example_row:
        example_label = ui.label("1")

example_label.set_text("2") # On change la valeur du texte
with example_row: # On rajoute un élément dans example_row, donc à la suite du label
    ui.label("3")
with example_card: # On rajoute un élément dans la card, donc à la suite de example_row:
    ui.label("An example card")

ui.run()
```
Permet d'obtenir :  
[Exemple 3]()  

On peut appliquer des classes Quasar aux lignes/colonnes pour changer l'alignement/la position des éléments à l'intérieur, aux labels pour changer le style du texte, etc... à l'aide de la méthode `.classes()` : on fournit en argument un str contenant les différentes classes, séparées par des espaces. On peut également supprimer des classes en ajoutant un argument `remove="<classes à enlever>"`
Par exemple :  
```python
from nicegui import ui

ui.label("Un exemple").classes("text-h5") # On applique le style html h5 pour créer un titre
with ui.column().classes("items-end"): # On aligne les éléments de la colonne sur la droite (pour aligner à gauche : "items-start", au centre : "items-center", ...)
    ui.label("Label 1")
    ui.label("Deuxième label")
    ui.label("Dernier label")

ui.run()
```
On obtient :  
[Exemple 4]()

# Eléments intéractifs
## Menus, Dialogs
## Boutons
##

# Structure d'une page

# Exemples
## Création d'une carte pour contrôler un instrument