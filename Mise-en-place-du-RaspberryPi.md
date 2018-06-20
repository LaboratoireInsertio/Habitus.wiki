Deux options ce présente afin de mettre en place le raspberryPi: 

### Option A : Restaurer à partir d'une image existante

**Liste des pré-requis :**
* Une carte microSD 8Go ou plus
* Un lecteur de carte
* L'application [etcher.io](https://etcher.io) d'installé

**Étapes :** 
1. Récupérer l'image présente sur le serveur insertio : http://138.197.140.245/backup/raspbian_insertio_habitus.dmg
2. Insérer la carte micro SD grâce à l'adaptateur dans votre ordinateur
3. Lancer etcher.io, sélectionner l'image précédemment téléchargé et sélectionner la carte SD comme disque
4. Flasher et attender :)  

Si vous souhaitez créer une nouvelle image Voici la démarche à suivre sur Mac : 
[https://computers.tutsplus.com/articles/how-to-clone-raspberry-pi-sd-cards-using-the-command-line-in-os-x--mac-59911](https://computers.tutsplus.com/articles/how-to-clone-raspberry-pi-sd-cards-using-the-command-line-in-os-x--mac-59911)

### Option B : Installation du système d'exploitation Raspbian lite sur le Raspberry

**Liste des pré-requis :**
* Une carte microSD 8Go ou plus
* Un lecteur de carte
* L'application [etcher.io](https://etcher.io) d'installé
* Clavier + écran + raspberry connecté sur le réseau via câble ethernet
* alimentation usb pour le RaspberryPi


**Étapes :**

1. Télécharger le système d’exploitation Raspian stretch lite sur le site officiel de Raspberry [https://www.raspberrypi.org/downloads/raspbian](https://www.raspberrypi.org/downloads/raspbian)/
2. Connectez le Raspberry  PI avec la carte SD sur un écran + souris + clavier + câble réseau ethernet
3. Lancer l'application etcher.io, sélectionner l'image raspbian lite précédemment téléchargé et sélectionner la carte SD comme disque de destination
4. Flasher et attender :)
5. Insérez la carte SD dans le raspberry et démarrer le
6. Connectez-vous avec l'identifiant et le mot de passe par défaut pi : raspberry
7. **IMPORTANT!** lancez la commande : `sudo raspi-config` et modifier le mot de passe par défaut
8. **IMPORTANT!** Toujours dans la configuration allez dans interface Options > SSH  et activer le.
9. Redémarrez.

#### Installation des dépendances
Afin de faciliter la tâches, un script existe afin d'executer toutes les commandes nécessaires pour installer les dépendances :
 
**Étapes :** 
1. Depuis le terminal sur le raspberry tapez la ligne suivante pour récupérer le script: 
`wget https://raw.githubusercontent.com/LaboratoireInsertio/Habitus/develop/script_installation.sh`
2. Mettez le executable en tapant la commande : `sudo chmod a+x script_installation.sh`
3. Executez le : `./script_installation.sh`
4. Patientez le script prends facilement 20 minutes à s'exécuter. 