Dans le cadre du cours d'électronique digitale, il nous a été demandé de former un groupe de 4 étudiants et de travailler avec un microcontrolleur PIC18F458 ainsi que de créer un circuit imprimé sur base de notre solution.  

## Finalité du projet :  

Suite à la crise sanitaire liée à la Covid19, les mesures de sécurité se sont vues renforcer dans de nombreux domaines. Dans notre cas, il s'agit des magasins pouvant recevoir un nombre limité de personnes.  
Afin de garantir un environnement sain, nous avons réalisé un compteur de personnes entrant par une porte, et un décrementeur lorsqu'elles sortent par une autre porte. Le nombre maximum de personnes dans le magasin est à 3 par défaut mais il est modifiable grâce à l'interface Python.  
Deux leds sont connectées à notre microcontrôleur PIC :  
- La première reste constamment allumée en vert tant que la limite n'est pas atteinte. Si le nombre de personnes est égal ou supérieur à la limite, elle s'eteint.
- La deuxième est rouge et elle se met à clignoter quand le nombre maximum de personnes est atteint sinon elle reste éteinte.

## Modalités du projet : 

- [x] Utilisation du microcontrôleur PIC18F458
- [x] Afficher le nombre de personnes sur 2 afficheurs 7 segments à cathodes communes
- [x] Interdire l'accès en activant une LED rouge lorsqu'on atteint le seuil critique défini
- [x] Afficher une LED verte en permanence si on se situe en dessous du seuil critique
- [x] Communiquer avec une application Python qui affiche le nombre de personnes dans la zone et qui permet de définir le seuil
- [ ] Concevoir un circuit intégré sur base notre simulation (grâce à Eagle)