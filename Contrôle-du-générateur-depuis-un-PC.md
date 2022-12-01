> - Modèle : Agilent E4438C
> - Type : ESG
> - Connectique supportée (interfaces de communication) :
>     - LAN (10BASE-T voire 100BASE-T Ethernet) [sous prot. VXI-11 (recommandé), Sockets, TELNET*, FTP*]
>     - GPIB
>     - RS-232


(1) On choisit la communication via LAN (Ethernet) sous protocole VXI-11. On se munit donc d'un câble Ethernet.

(2) On installe "Agilent IO Libraries" sur son PC.

*REMARQUE : "The TELNET and FTP protocols do not require IO libraries to be installed on your computer." (Guide PDF p.18)

(3) Configuration du générateur. Les réglages se font sur l'interface du générateur (Menu 'Utility') en suivant le guide (PDF p.39). On suit les étapes 'Configuring the VXI–11 for LAN (ESG/PSG)' puis 'Manually Configuring the ESG/PSG LAN' OU 'Configuring the DHCP LAN (ESG/PSG)'.

(4) Mise en réseau privé (connexion PC-Générateur). Si le PC connaît DHCP, on peut utiliser ce mode de gestion des adresses IP. Sinon, on gère à la main (cf. PDF p.44). Pour tester la connexion, on vérifie déjà que la LED verte (arrière de l'appareil, au niveau de la prise ethernet) s'allume. On réalise ensuite un test de réseau avec la commande (Windows) 'ping -n 10 [hostname]' (avec DHCP) ou 'ping -n 10 [IP address]' (sans DHCP).

(5) Envoi de requêtes. Dans une interface Python, on installe le module pyVISA afin de pouvoir envoyer des requêtes au générateur. Les requêtes sont formulées en langage SCPI (norme pour les instruments de mesure). Le script suivant permet de renvoyer la marque, le modèle et le numéro de série de l'appareil :

  `import pyvisa`

  `rm = pyvisa.ResourceManager()`

  `scope = rm.open_resource('TCPIP::<IP adress>::INSTR')`

  `print('Detected : '+scope.query("*IDN?"))`

(6) Réglage du mode SWEEP (balayage en fréquences). On crée une fonction/classe qui permet d'envoyer les commandes décrites p.30 de 'SCPI Programming Guide'.