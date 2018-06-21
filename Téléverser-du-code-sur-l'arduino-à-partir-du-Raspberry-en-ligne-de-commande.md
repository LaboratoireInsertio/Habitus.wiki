Étant donnée que l'arduino ce retrouve connecter en permanence sur le raspberrypi il est pratique de pouvoir téléverser du code. Pour ce faire nous utilisons `arduino-mk`. Normalement déjà installé via le script pour l'installation des dépendences du Raspberry, voici tout de même la commande: `sudo apt-get install arduino-mk`

**Étapes :**
1. Si vous êtes en dehors d'insertio, connectez-vous sur le raspberrypi via cloud9 : <http://insertio.dlinkddns.com:8383/> Si vous êtes dans les locaux : <http://192.168.0.108:8383> vous pouvez aussi le faire via SSH. Si vous avez besoin des accès : **Slack channel #habitus**
2. placez-vous dans le dossier arduino `cd ~/habitus/arduino/sketchbook`
3. si vous affichez le contenu `ls` vous verrez un fichier Makefile qui contient les paramètres nécessaire pour la compilation
  ```
  ARDUINO_DIR = /usr/share/arduino
  ARDUINO_PORT = /dev/ttyACM*
  USER_LIB_PATH = /home/pi/habitus/arduino/lib
  BOARD_TAG = mega2560
  include /usr/share/arduino/Arduino.mk
  ```
3. Avant de pousser le code il est important d'arrêter l'application node qui à une communication serial établi. Pour ce faire tapez la ligne de commande : `pm2 stop rasp`
4. En tapant la commande `make upload clean` vous allez automatiquement compiler le fichier habitus.ino, le pousser sur l'arduino et nettoyer.
5. N'oubliez pas de relancer l'Application en tapant `pm2 start rasp`


Pour plus d'informations sur arduino-mk voici un tutoriel en video : <https://www.youtube.com/watch?v=qAM2S27FWAI>
