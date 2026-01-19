# Présentation

Le projet Aquamancy permet la remontée et l'analyse de données de sondes de température pour une utilisation avec des aquariums.

Il se découpe en trois parties
* Aquamancy (Server) -> Le raspberry pi qui récolte et stock les données des sondes
* AquamancyHealthCheck -> Une application sur le cloud Azure pour vérifier l'état de santé du raspberry pi
* AquamancyMicroController -> La sonde pour l'aquarium

## Schéma simplifié

<img width="989" height="1681" alt="Aquamancy drawio" src="https://github.com/user-attachments/assets/ca34098e-6d5e-4913-8fd6-7ee41cdc0be2" />

source :
 https://drive.google.com/file/d/1_xpUfxHvmOfOnSvqXQetSVYd9ivZO329/view?usp=sharing
# Aquamancy (Server)

## Description
Il récolte les données remontées par les sondes et les affiches sur un dashboard sous la forme d'une application web (asp.net core en C#)

## Hardware
* Raspbery pi 4 local sous Raspbery OS (IP : 192.168.1.126)
* Un écran pour l’affichage du dashboard (via cable micro HDMI)

## Software
Le code de l'application est dispo ici : https://github.com/letneu/aquamancy/tree/main/Aquamancy

Pré-requis : Visual Studio 2026 comunity avec le module asp.net core

## Compilation et déploiement
Visual studio 2026 avec le module ASP.NET core
Prévoir la compilation pour cibler de l'ARM64/linux
Déplacer tout le dossier du resultat de la compilation sur le raspbery pi serveur.
Il n'y a pas besoin d'un serveur web externe type nginx ou apache, l'application contient son propre serveur interne (Kestrel)

## Configuration
L'application web asp.net core Aquamancy est lancée depuis 2 services linux

_/etc/systemd/system_

### aquamancyservice.md
Permet le lancement automatique de l'application Aquamancy (Server)
L'application est "self-hostée" dans le sens ou il n'y a pas de serveur http externe type Apache ou nginx, il suffit juste de run "Aquamancy"

### kioskservice.md
Permet de lancer automatiquement le navigateur en fullscreen vers la page du dashboard après le démarrage du raspbery pi

### appsettings.json
_/home/admin/Desktop/publish_
Fichier de configuration de l'application Aquamancy (Server), permet de passer en mode debug et personnaliser certains fonctionnements de l'application

### Services internes
Aquamancy (Server) possède deux services qui tournent directement à l’intérieur de l'application web (voir schéma simplifié plus haut)

**DeadManSwitchService**
_Toutes les x min, envoie un ping à AquamancyHealthCheck pour valider la dispo de l'application_

**DiscordNotifierService**
_Toutes les x min, vérifie pour toutes les sondes si elles sont dans la plage de temperature autorisées, sinon envoie une alerte via Discord_

## Debug et logs

Commande pour récupérer les logs en direct de l'application en mode tail : 
sudo journalctl -u aquamancy -f

Pour éviter de surcharger le raspbery qui est délicat et sensible (mais il fait de son mieux), il n'y a pas d'output de log texte.

## Base de données
L'application Aquamancy (Server) dépend d'une base de données pour fonctionner
Il s'agit d'une instance mariaDB accessible via le port 3306 depuis le réseau local

TODO : Prévoir un job pour que la table temperature_readings reste < à 500k lignes
TODO : Optimisation des indexes

# AquamancyHealthCheck

## Description
Il vérifie l'état de santé de Aquamancy (Server) et envoie une notification en cas de défaillance
Il est en dehors du réseau local de manière à pouvoir détecter une coupure de courant/réseau depuis l’extérieur
A noter que les deux applications se surveillent mutuellement, si AquamancyHealthCheck ne répond pas correctement à Aquamancy (Server) lors d'un ping, Aquamancy (Server) va envoyer un message Discord pour prévenir qu'il n'est plus monitoré.

## Software
Le code de l'application est dispo ici : https://github.com/letneu/aquamancy/tree/main/AquamancyHealthCheck

Pré-requis : Visual Studio 2026 comunity avec le module asp.net core

## Compilation et déploiement
Visual studio 2026 avec le module ASP.NET core
Déploiement Azure par defaut

## Hardware
Container d'application web Azure (compte de Voltneu) sur un plan gratuit

# AquamancyMicroController

## Description
Il s'agit d'un microcontrôleur équipé d'une sonde de température et d'une diode d'état

## Software
Le code de l'application est dispo ici : https://github.com/letneu/aquamancy/tree/main/AquamancyMicroControlers

Pré-requis : Thonny

## Gestion des erreurs
En cas de fonctionnement normal la led doit rester allumée et s’éteindre brièvement lors de l'envoi des données au serveur
En cas d'erreur, la led va clignoter un certain nombre de fois, faire une pause puis clignoter à nouveau et ce pendant 60 sec

Il est possible de determiner la nature de l'erreur en fonction du nombre de clignotements 

* 2 : Erreur de connexion à la sonde de temperature
* 3 : Erreur de connexion au wifi -> Vérifier le fichier config.json en utilisant thonny ou mpremote en branchant la sonde sur le pc
* 4 : Erreur de lecture de la sonde de temperature
* 5 : Erreur de communication avec le serveur > Vérifier le fichier config.json en utilisant thonny ou mpremote en branchant la sonde sur le pc
* 6 : Erreur de récupération de l'ID unique de la machine
* 7 : Erreur de lecture du fichier de configuration > Vérifier le fichier config.json en utilisant thonny ou mpremote en branchant la sonde sur le pc

Le script embarque également un watchdog qui va redémarrer le microcontrôleur si il ne termine pas une boucle d'envoi classique en moins de 20 min
Les redémarrages peuvent êtres monitorés via la colonne "last_booted_at" de la table Probe

## Compilation et déploiement
Il suffit de déployer le main.py en utilisant Thonny
Au premier lancement un fichier config.json sera créé avec une configuration par défaut contenant les credentials du wifi et l'url du serveur, il est possible de l'éditer soit avec Thonny soit avec mpremote

## Hardware
* Microcontrôleur Raspbery pico 2 wifi
* Sonde de température DS18B20 en mode onewire  + résistance
* Led de couleur + résistance

## Software
* Le script "main" en python permettant la récupération et l'envoie de la température via wifi vers Aquamancy (Server)
Lors de l'envoi de la temperature vers Aquamancy (Server) celui ci répond avec un certain nombre de paramètres dont la fréquence de l'envoi du microcontrôleur afin que celle ci puisse se mettre à la fréquence précisée dans la table "probes"
Le microcontrôleur envoi également la qualité de la réception du wifi qui est stockée dans la colonne rssi de la table Probe
Lorsqu'un microcontrôleur communique la colonne last_communication_date de la table Probe est mise à jour
Lorsqu'un microcontrôleur redémarre la colonne last_booted_at de la table Probe est mise à jour
