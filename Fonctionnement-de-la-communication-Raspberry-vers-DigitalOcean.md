L'ensemble des données récolter avec les différents senseurs ce trouve être transmises vers le serveur DigitalOcean, pour être stocker dans une base de données mongoDB

## Communication Raspberry -> DigitalOcean
Afin d'y parvenir une connexion avec Websocket est établi dans grâce au module `socket.io-client`. De cette manière nous nous connectons directement sur le serveur DigitalOcean. La configuration de ce module ce retrouve être dans le fichier app_rasp.js

```
var io = require('socket.io-client'),
  socket = io.connect(config.server, {
    reconnect: true
  });
```
Ainsi il suffit d'appeler socket.emit pour transmettre de l'information exemple pour le senseur de pique de son:
```
socket.emit("data", "sound_loud", {
  x: new Date().getTime(),
  y: 1
});
```
Si le serveur distant reçois un message emit pour data il insérera les données dans la base mongoDB sous la collection "sound_loud". Vous pouvez voir la fonction dans le fichier `digital_ocean/sockets.js` : 
```
socket.on('data', function(sensor, data) {
```

## Communication DigitalOcean -> Raspberry

Le fonctionnement pour la réception d'information du serveur DigitalOcean est exactement le même. Nous utilisons le web socket. Voir dans le fichier `app_rasp.js`. dans cette exemple nous récupérons la valeur de l'activité global qui est calculé sur le serveur DigitalOcean et envoyé vers le Raspberry
```
socket.on('globalActivity', function(globalActivity){
    sensors.globalActivity = globalActivity.value;
});
```