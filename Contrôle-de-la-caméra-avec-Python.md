**Utilisation de la caméra :**

> Modèle : Hamamatsu Orca-Flash4.0 V3 (n° C13440-20CU)

> Connectique : USB3.0 (40 fr/s pour 2048x2048 px en sortie 16 bits)

On veut pouvoir exploiter la caméra avec un programme Python. On travaille avec JupyterLab / Jupyter Notebook / Spyder (Anaconda).
Le programme développé s'appuie sur une librairie qu'il faut installer au préalable :
- LImA : "pip install hamamatsu[lima]"

Pour l'acquisition, on doit se concentrer sur une certaine "région d'intérêt" (ROI) qui correspond à une fenêtre de NxM pixels (N,M <= 2048).
Selon l'échantillon que l'on place en dessous et le nombre de défauts (centres NV) que l'on veut pouvoir observer en même temps, il est nécessaire de pouvoir contrôler la tailler de la ROI.
Une ROI moindre permettra de plus de transmettre des données plus rapidement (idéal pour une capture vidéo).

> Fonctions à développer :
> - setROI() : réglage de la ROI
> - setmode() : réglage du mode d'acquisition (pas à pas / continu)
> - getframe() : acquisition d'une image sous les paramètres donnés (durée d'acquisition, moyennage, taille d'image)
> - getstream() : lancement d'une acquisition en continu avec interruption manuelle
 