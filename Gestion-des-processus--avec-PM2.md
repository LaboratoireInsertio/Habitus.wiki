que ce soit coté Raspberry ou sur le serveur DigitalOean. Le module PM2 est utilisé pour gérer les processus (applications) qui tourne sur les différentes machines. Voici une liste de commande ce faisant à partir du terminal : 

* Afficher les processus en cours :  `pm2 list`
* Monitorer l'ensemble des processus : `pm2 monit`
* Affichage des logs : `pm2 log`


## Lancement des processus automatiquement au démarrage du serveur
Afin de permettre de garder les applications actif, pm2 permet d'enregistrer l'état des processus en cours pour pouvoir les relancer si les serveurs plante ou si ils sont redémarré. La ligne de commande permettant cela est : <br> `pm2 save`. <br>

Si le redémarrage ne fonctionne pas sur le RaspberryPi il est nécessaire d'ajouter le service dans le PATH : <br>
`sudo env PATH=$PATH:/usr/local/bin pm2 startup systemd -u pi --hp /home/pi`

## Redémarrage des applications lors d'un plantage
pm2 va automatiquement relancer l'application qui plante si cela arrive. Il est possible d'aller voir la raison en affichant les logs : `pm2 logs`


