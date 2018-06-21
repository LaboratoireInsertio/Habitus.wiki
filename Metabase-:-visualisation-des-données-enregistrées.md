Metabase est une plateforme open source permettant de paramétrer et visualiser les données présentes dans une base de données MongoDB. Il est possible de visualiser les données actuellement enregistrer  à partir de ce lien : [http://138.197.140.245:3000/public/dashboard/45319466-318a-42cb-b5e0-38e05220f62e](http://138.197.140.245:3000/public/dashboard/45319466-318a-42cb-b5e0-38e05220f62e)

Afin d'accéder à un plus grand nombre de fonctionnalités, il est obligatoire d'avoir un compte sur la plateforme.  Vous pouvez en faire la demande sur **Slack channel #habitus**




## Installation de Metabase sur la plateforme DigitalOcean

**Étapes :**
1. Connectez-vous sur le serveur DigitalOcean
2. Installation des dépendances : `sudo apt-get install openjdk` La version 1.7 ou plus est requise
3. placez vous dans le home `cd ~/` créer le dossier metabase `mkdir metabase` et déplacez vous dedans `cd metabase`
4. télécharger le fichier jar : `wget http://downloads.metabase.com/v0.29.3/metabase.jar`
5. Lancez l'application ` java -jar metabase.jar`

Pour plus d'information : [https://www.metabase.com/docs/latest/](https://www.metabase.com/docs/latest/)