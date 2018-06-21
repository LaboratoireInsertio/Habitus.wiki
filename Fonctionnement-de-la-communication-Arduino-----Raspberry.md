La communication entre l'arduino et le raspberry est faite grâce aux modules serialport. 



## Transmission vers l'arduino : 
La fonction principale faisant la communication ce retrouve dans le fichier serialport.js et ce nomme sendToMega.
Afin de réduire la transmission de paquet entre les deux appareils, voici la forme du message envoyé

`<` et `>` sont utilisés afin de détecter le début et la fin du paquet transmis
le premier caractères est `t` pour tint ou un `b` pour bulb

**Pour les ampoules LEDS**
* Éteint toutes les ampoules : `<b:0:0:0:0:0:0:0:0>`
* allume toutes les ampoules : `<b:255:255:255:255:255:255:255:255>`
* Allume l'ampoule 1 et 3 à 50% : `<b:125:0:125:0:0:0:0:0>`


**Pour les TINTS**
* Éteint tous les tints : `<t:0:0:0:0:0:0:0:0>`
* allume tous les tints : `<t:1:1:1:1:1:1:1:1>`
* allume les tints 1 et 3 : `<t:1:0:1:0:0:0:0:0>`

