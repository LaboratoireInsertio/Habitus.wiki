Metabase est une plateforme open source permettant de paramétrer et visualiser les données présentes dans une base de données MongoDB. Il est possible de visualiser les données actuellement enregistrer  à partir de ce lien : [http://138.197.140.245:3000/public/dashboard/45319466-318a-42cb-b5e0-38e05220f62e](http://138.197.140.245:3000/public/dashboard/45319466-318a-42cb-b5e0-38e05220f62e)

Afin d'accéder à un plus grand nombre de fonctionnalités, il est obligatoire d'avoir un compte sur la plateforme.  Vous pouvez en faire la demande sur **Slack channel #habitus**

* Lien pour se connecter à Metabase : [http://138.197.140.245:3000](http://138.197.140.245:3000)
* Lien pour visualiser le dashboard : <http://138.197.140.245:3000/public/dashboard/45319466-318a-42cb-b5e0-38e05220f62e>

## Lancement de Metabase au démarrage du serveur
Un script et normalement présent sur le serveur pour lancer Metabase à son démarrage. Il ce trouve être dans le dossier `/etc/init.d/script_launch_metabase.sh` il contient la simple ligne suivante : `screen -d -S metabase -m java -jar ~/metabase/metabase.jar`


## Démarrer l'application manuellement
1. Regarder si un screen existe ce nommant metabase `screen -ls` si c'est le cas passé à l'étape 3.
2. Tapez `screen -d -S metabase -m java -jar metabase.jar` Ceci la lancer l'application dans un screen
3. Entrez dans le "screen" en tapant `screen -r metabase`
4. Si l'application à planter vous pouvez la relancer en tapant `java -jar metabase.jar`
5. Deconnectez-vous du screen en faisant `CTRL + A` puis `D` (Detach)


## Arrêter l'application sur le serveur
1. Entrez dans le screen en tapant : `screen -r metabase`
2. fermer le screen en faisant `CTRL + A` puis `K` (kill)



## Installation de Metabase sur la plateforme DigitalOcean

**Étapes :**
1. Connectez-vous sur le serveur DigitalOcean
2. Installation des dépendances : `sudo apt-get install openjdk` La version 1.7 ou plus est requise
3. placez vous dans le home `cd ~/` créer le dossier metabase `mkdir metabase` et déplacez vous dedans `cd metabase`
4. télécharger le fichier jar : `wget http://downloads.metabase.com/v0.29.3/metabase.jar`
5. Lancez l'application `screen -d -S metabase -m java -jar metabase.jar` Ceci va lancer l'application avec l'interface screen. Afin de voir les logs de Metabase taper `screen -r metabase`

Pour plus d'information : [https://www.metabase.com/docs/latest/](https://www.metabase.com/docs/latest/)