# Outils utilisés
L'interface utilise le framework NiceGUI. La création des éléments de l'UI et la mise en page sont en grande partie documentées sur le [site de NiceGUI](https://nicegui.io/reference), mais des exemples plus précis et spécifiques à notre cas d'utilisation seront détaillés plus loin.  
NiceGUI étant lui même basé sur le framework Quasar, il est possible d'affecter des classes/props Quasar à n'importe quel élément NiceGUI. Une liste des différentes classes est disponible dans [la documentation de Quasar](https://quasar.dev/) (Plus spécifiquement, les onglets "Style & Identity" et "Layout and Grid")

# Mise en page et création d'éléments
La création d'interface et la mise en page de différents éléments de NiceGUI repose sur l'indentation et l'incapsulation ; Il est possible de créer des conteneurs, dans lesquels on peut placer des éléments, ou d'autres conteneurs. On peut également affecter des classes/props Quasar aux conteneurs ou éléments, pour, par exemple, modifier leur alignement, taille, etc...
Une fois tous les éléments créés, on peut lancer l'interface grâce à `ui.run()` 
Les conteneurs peuvent être : 
* Une ligne : `ui.row()`
* Une colonne : `ui.column()`
* Une "carte" : `ui.card()`
* Un menu : `ui.menu()`
* Un "dialog" i.e. une popup : `ui.dialog()`
* ...  
Et les conteneurs peuvent être :  
* Un label de texte : `ui.label()`
* Un bouton : `ui.button()`
* Un input (de nombre) : `ui.number()`
* Un input (de texte) : `ui.input()`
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
![Exemple 1](https://github.com/yannickdusch/qsense/blob/main/Web%20App/doc/nicegui_example_1.png)  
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
![Exemple 2](https://github.com/yannickdusch/qsense/blob/main/Web%20App/doc/nicegui_example_2.png)  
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
![Exemple 3](https://github.com/yannickdusch/qsense/blob/main/Web%20App/doc/nicegui_example_3.png)  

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
![Exemple 4](https://github.com/yannickdusch/qsense/blob/main/Web%20App/doc/nicegui_example_4.png)  

On peut aussi supprimer un ou tous les éléments d'un conteneur, grâce aux méthodes `<container>.remove(<element>)` ou `<container>.clear()` :  
```python
from nicegui import ui

with ui.row() as example_row_1:
    label_1 = ui.label("1")
    label_2 = ui.label("2")
with ui.row() as example_row_2:
    label_3 = ui.label("3")
    label_4 = ui.label("4")

example_row_1.remove(label_1)
example_row_2.clear()

ui.run()
```
![Exemple 5](https://github.com/yannickdusch/qsense/blob/main/Web%20App/doc/nicegui_example_5.png)  

# Eléments intéractifs  
NiceGUI permet de créer de nombreux éléments permettant d'intéragir avec l'utilisateur : les plus utiles sont détaillés dans cette section
### Note :
La plupart des éléments intéractifs permettent d'exécuter une fonction lorsque leur valeur est changée : pour cela, il faut passer le nom de la fonction en argument (on_click ou on_change) lors de la création de l'éléments ; par exemple : `ui.button(on_click=<nom fonction>)`  
Il n'est en revanche pas possible de passer directement des arguments à cette fonction ; pour cela, il faut définir une autre fonction sans arguments qui, elle même, appelle la fonction voulue ; pour cela, on utilise la notation lambda : `ui.button(on_change=lambda : <nomfonction>(<arguments>))`
Il est également possible de récupérer des informations sur l'event d'intéraction (i.e. par exemple lorsque l'utilisateur clique sur un bouton), telles que l'ID du bouton cliqué, quel utilisateur a cliqué, etc...  
Pour plus de détails, voir la partie plus bas sur les boutons
## Dropdown, Number, Input
L'utilisateur peut rentrer des informations de différentes façons
Pour sélectionner une valeur parmi une liste de valeurs prédéfinie, le plus simple est d'utiliser une dropdown selection via `ui.select()`:  
```python
from nicegui import ui

ui.select({1:"Valeur 1", 2:"Valeur 2", 3:"Valeur 3"}, value=2)

ui.run()
```
![Exemple 6](https://github.com/yannickdusch/qsense/blob/main/Web%20App/doc/nicegui_example_6.png)  
Le premier argument donné à `ui.select()` permet de définir les différentes valeurs possibles, soit sous forme de dictionnaire, soit sous forme de liste L'argument value permet de définir la valeur sélectionnée par défaut  
On peut ensuite récupérer la valeur actuellement sélectionnée via `<element>.value()` (Par exemple, pour mettre à jour un instrument en fonction des paramètres rentrés par l'utilisateur). De même, on peut manuellement sélectionner une valeur avec `<element>.set_value(<valeur>)`

L'utilisateur peut également entrer directement des valeurs numériques via `number.input()` :  
```python
from nicegui import ui

def some_function():
    texte = "Valeur rentrée : %d" % number.value
    label.set_text(texte)

number = ui.number("Entrez une valeur", value=1, format="%.2f", on_change=some_function)
label = ui.label("Valeur rentrée : 1")

ui.run()
```
![Exemple 7](https://github.com/yannickdusch/qsense/blob/main/Web%20App/doc/nicegui_example_7.png)  
Le premier argument de `ui.number()` correspond au nom à afficher, `value` à la valeur par défaut, `format` permet de formatter le nombre affiché (ici, 2 chiffres après la virgule), et `on_change` la fonction à exécuter lorsque la valeur est modifiée.  
Note :  
La fonction renseignée dans `on_change` est appelée au moindre changement, même si l'utilisateur est encore en train de modifier le nombre, y compris lorsque le champs à remplir est vide : `<number>.value` peut alors retourner `None`

`ui.input` fonctionne de façon analogue à `ui.number`, mais permet de rentrer du texte : 

```python
from nicegui import ui

def some_function():
    texte = "Valeur rentrée : %s" % input.value
    label.set_text(texte)

input = ui.input("Entrez une valeur", value="azerty", on_change=some_function)
label = ui.label("Valeur rentrée : azerty")

ui.run()
```

![Exemple 8](https://github.com/yannickdusch/qsense/blob/main/Web%20App/doc/nicegui_example_8.png)  
## Boutons
On peut simplement créer des boutons avec `ui.button()`
Le premier argument est le texte du bouton. On définit ensuite une fonction à exécuter lorsque le bouton est cliqué, que l'on passe en second argument `on_click` :    
```python
from nicegui import ui

def some_function():
    ui.label("Bouton cliqué")

ui.button("Ceci est un bouton", on_click=some_function)
ui.run()
```
Avant le clic:  
![Exemple 9a](https://github.com/yannickdusch/qsense/blob/main/Web%20App/doc/nicegui_example_9_a.png)  
Après le clic:  
![Exemple 9b](https://github.com/yannickdusch/qsense/blob/main/Web%20App/doc/nicegui_example_9_b.png)  
On peut aussi récupérer des informations sur l'event de clic, notamment l'ID du bouton cliqué, ou même des informations sur l'utilisateur.  
Pour cela, il faut indiquer à NiceGUI, lors de la définition de la fonction, qu'elle prend en argument l'event de clic ; il faut donc importer l'event en lui même, et le rajouter dans les arguments :
```python
from nicegui import ui
from nicegui.events import ClickEventArguments

def some_function(e:ClickEventArguments):
    texte = "ID du bouton cliqué : %d" % e.sender.id
    ui.label(texte)

ui.button("Ceci est un bouton", on_click=some_function)

ui.run()
```
![Exemple 10](https://github.com/yannickdusch/qsense/blob/main/Web%20App/doc/nicegui_example_10.png)  
On peut alors récupérer l'ID du bouton cliqué via e.sender.id ; cela peut notamment servir si l'on a un ensemble de boutons réalisant différentes actions, que l'on souhaite relier à une unique fonction. Par exemple :  
```python
from nicegui import ui
from nicegui.events import ClickEventArguments

def some_function(e:ClickEventArguments):
    id = e.sender.id
    if id == button_1.id:
        ui.label("Le bouton 1 a été cliqué")
    elif id == button_2.id:
        ui.label("Cette fois, c'est le bouton 2")

button_1 = ui.button("Bouton 1", on_click=some_function)
button_2 = ui.button("Bouton 2", on_click=some_function)

ui.run()
```
![Exemple 11](https://github.com/yannickdusch/qsense/blob/main/Web%20App/doc/nicegui_example_11.png)  
Un autre exemple se trouve dans `home.py`, lorsqu'il faut rediriger l'utilisateur vers la bonne page d'expérience en fonction de quel bouton a été cliqué

Il n'est pas possible de passer à la fonction des arguments autres que ceux de l'event : on peut contourner cela en passant des arguments via une fonction lambda, mais il n'est alors plus possible de récupérer les arguments de l'event, c'est l'un ou l'autre. Par exemple :  
```python
from nicegui import ui
def some_function(texte):
    ui.label(texte)

ui.button("Bouton 1", on_click=lambda: some_function("Bouton cliqué"))

ui.run()
```
![Exemple 12](https://github.com/yannickdusch/qsense/blob/main/Web%20App/doc/nicegui_example_12.png)  
## Menus, Dialogs
Les menus et dialogs sont des éléments qu'il faut "ouvrir" et "fermer" manuellement
Un menu est similaire à une sélection dropdown, mais, au lieu de contenir des valeurs, il contient d'autres éléments intéractifs (les `ui.menu_item()`), qui se comportent comme des boutons. On peut ouvrir ou fermer un menu avec `<menu>.open() ou <menu>.close()`
```python
from nicegui import ui
from nicegui.events import ClickEventArguments

def some_function(e:ClickEventArguments):
    texte = "ID de l'item cliqué : %d" % e.sender.id
    ui.label(texte)

example_menu = ui.menu()
open_button = ui.button("Ouvrir le menu", on_click=example_menu.open)
with example_menu:
    ui.menu_item("Un item", on_click=some_function)
    ui.menu_item("Un autre item", on_click=some_function)
    ui.separator()
    ui.menu_item("Fermer le menu", on_click=example_menu.close)

ui.run()
```
Avant l'ouverture du menu :  
![Exemple 13a](https://github.com/yannickdusch/qsense/blob/main/Web%20App/doc/nicegui_example_13_a.png)  
Après :   
![Exemple 13b](https://github.com/yannickdusch/qsense/blob/main/Web%20App/doc/nicegui_example_13_b.png)  
(Il faut penser à rajouter le dernier bouton pour fermer le menu une fois qu'il est ouvert)

Les dialogs sont des conteneurs qui apparaissent au dessus de tout le reste : ils peuvent servir à afficher un message spécial (notamment les messages d'erreur de l'interface, voir `utils.py`
```python
from nicegui import ui

example_dialog = ui.dialog()
ui.button("Ouvrir le dialog", on_click=example_dialog.open)
with example_dialog:
    with ui.card():
        ui.label("Un message")
        ui.button("Fermer", on_click=example_dialog.close)

ui.run()
```
![Exemple 14](https://github.com/yannickdusch/qsense/blob/main/Web%20App/doc/nicegui_example_14.png)  

## Affichage de données
NiceGUI permet d'afficher des graphes en intégrant directement matplotlib :  utiliser `ui.plot()` permet de créer un conteneur dans lequel se situe une figure matplotlib (sorte d'espace de travail), que l'on peut ensuite utiliser comme dans n'importe quel programme utilisant matplotlib (il ne faut en revanche pas exécuter plt.show()).
Si l'on souhaite faire un graphe dynamique, il faut fournir comme argument `close=False` à `ui.plot()` pour indiquer à matplotlib de ne pas fermer la figure, si l'on veut pouvoir la modifier par la suite
```python
from nicegui import ui
from matplotlib import pyplot as plt

data_x = [0,1,2,3]
data_y = [5,4,6,9]
with ui.plot(close=False) as some_plot:
    plt.plot(data_x, data_y)

# ...

with some_plot:
    plt.clf() # On vide la figure
    data_x.append(4)
    data_y.append(15)
    plt.plot(data_x, data_y)

ui.run()
```
![Exemple 15](https://github.com/yannickdusch/qsense/blob/main/Web%20App/doc/nicegui_example_15.png)  
# Structure d'une page
La création d'une page est détaillée [sur cette page](https://github.com/yannickdusch/qsense/wiki/Cr%C3%A9ation-d'une-nouvelle-page-%7C-Web-App)
Une page peut globalement être séparé en plusieurs parties :  
* Les importations des libraries et des fichiers locaux
* La définition des fonctions permettant de créer la page
* La définition des fonctions utilisées par l'interface (i.e. l'initialisation des différents instruments, les fonctions à exécuter lors de l'appui des différents boutons, ...
* La création du layout de l'interface
* Les fonctions diverses ; par exemple, la fonction à exécuter lorsque l'utilisateur quitte la page
Remarque :
Il n'y a pas besoin d'appeler ui.run() dans le fichier d'une page, puisque la fonction qui permet de créer la page (dans laquelle se situe tout le contenu) est appelée dans main.py, à la fin duquel se situe ui.run())

Par exemple :  
```python
# Imports globaux
from nicegui import app, ui
from nicegui.events import ClickEventArguments
from fastapi.responses import RedirectResponse
from fastapi.requests import Request

# Imports locaux
from .subscripts.pico import Picoscope
from ..theme import frame
from ..settings import get_setting
from ..utils import Error
from ..utils import enable
from ..utils import disable
from .login import is_authenticated

# Définition de la page
def create_pico_ui(): # Fonction exécutée par main.py
    settings = get_setting('pico') # Récupération des paramètres
    @ui.page('/pico') # Restreint la page à cette URL
    def pico_ui_page(request: Request): # On passe la requête FastAPI
        if not is_authenticated(request): # Vérification de l'authentification
            return RedirectResponse('/login')
        else:
            with frame('Contrôle Picoscope 5444D', request): # On récupère le thème (header/footer)
                
                # Définition des fonctions

                # Variables utiles
                error = Error()
                global get_data_in_progress
                get_data_in_progress = False

                # Fonctions d'initialisation 
                def init_pico():
                    # Initialiser ..

                # ....
                # Création de l'interface
                with ui.column():
                    with ui.row(): 
                        with ui.card(): # Initialisation du picoscope
                            ui.label("Initialisation").classes("text-h6")
                            with ui.row():
                                with ui.column():
                                    ui.label("Picoscope").classes("text-subtitle2")
                                    with ui.row():
                                        connect_button = ui.button('Connect', on_click=init_pico)
                                        enable(connect_button)
                # ...
                # Divers
                def on_disconnect(): # Lors de la déconnexion de l'utilisateur (page fermée)
                    if disconnect_button.enabled: 
                        data_update.active = False # On stoppe la collecte de donnée si elle est toujours en cours
                        pico.ps.close() # Et on ferme le Pico
                app.on_disconnect(on_disconnect) # On règle l'app pour qu'elle exécute on_disconnect lorsqu'un utilisateur ferme la page, pour libérer la connexion au picoscope
```

# Exemples
## Création d'une carte pour contrôler un instrument
## Création d'un graphique intéractif 
On cherche à créer un graphique 