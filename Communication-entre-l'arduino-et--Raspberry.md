La communication entre l'arduino et le raspberry est faite grâce aux modules serialport. 


## Transmission Raspberry \<-> Arduino :
La fonction principale faisant la communication ce retrouve dans le fichier serialport.js et ce nomme sendToMega.
Afin de réduire la transmission de paquet entre les deux appareils, voici la forme du message envoyé.

* les caractères `<` et `>` sont utilisés afin de détecter le début et la fin du paquet transmis.
* le deuxième caractère peut-être `t` pour tint ou un `b` pour bulb

**Pour les ampoules LEDS**
* Éteint toutes les ampoules : `<b:0:0:0:0:0:0:0:0>`
* allume toutes les ampoules : `<b:255:255:255:255:255:255:255:255>`
* Allume l'ampoule 1 et 3 à 50% : `<b:125:0:125:0:0:0:0:0>`


**Pour les TINTS**
* Éteint tous les tints : `<t:0:0:0:0:0:0:0:0>`
* allume tous les tints : `<t:1:1:1:1:1:1:1:1>`
* allume les tints 1 et 3 : `<t:1:0:1:0:0:0:0:0>`

## Transmission Arduino \<-> Raspberry :
Afin de recevoir les informations des senseurs, dans le fichier serialport.js nous écoutons les données envoyé par l'arduino via serial `parser.on('data', (data) =>`. 
Voici la nom des senseurs que nous réceptionnons : 
* **sensSoundGlobal** : Senseur analogue de captation de son, présent à coté du bureau
* **sensSoundInte** : Senseur de pique de son digital, présent derrière le bureau
* **sensPir** : PIR senseur analogue présent dans le hall d'entrée au rez-de-chaussée

Les informations sont reçu sous le format suivant : `nom_du_senseur:valeur`
Pour limiter le nombre de transfert de données, des conditions sont mise en place pour directement dans le code arduino. Vous pouvez le retrouvez dans le git `arduino/sketchbook/habitus.ino`

Une fois les données reçus, elle sont directement transmise vers le serveur digitalOcean pour être stocké et l'état des senseurs sont enregistré dans l'objet global suivant : 
```
global.sensors = {
  cellUp : 0,
  cellDown : 0,
  pir : 0,
  globalSound : 0,
  loudSound : 0,
  globalActivity : 0,
}
```

Pour plus d'information sur le transfert des données vers le serveur DigitalOcean, c'est ici : 
<https://github.com/LaboratoireInsertio/Habitus/wiki/Fonctionnement-de-la-communication-Raspberry-vers-DigitalOcean>