## Descriptif de la carte 
- Un PIC 18F458
- Deux PIR
- Deux leds (rouge et verte)
- Deux afficheurs 7 segments
- Deux décodeurs
- Un crystal de 20MHz
- Trois condensateurs ( 2x 15 pF et 1x 680 nF)
- Des résistances
- Une entrée port COM
- Une entrée pour l'alimentation

## Mode d'emploi de la carte
Notre PIC est alimenté de 5V,les afficheurs, les PIR et les leds y sont liées. Dans le pic se trouve le code C qui va donner des instructions par rapport aux composants cités au-dessus. Les afficheurs, les leds, le crystal sont sécurisés par des résistances et des condensateurs. Le port COM va servir à lire et écrire des données par rapport au code python.

## Les tests et résultats 
Dans un premier temps, nous avons testé un compteur sur un seul afficheur 7 segments. L'étape suivante a été de brancher un décodeur 4511 et un afficheur 7 segments à cathodes communes supplémentaire pour afficher les dizaines. Ces 2 étapes ont été assez rapides à obtenir, une petite difficulté pour activer les afficheurs l'un après l'autre.  
Nous avons eu comme objectif suivant d'incrémenter les afficheurs via le PIR sensor. Cette étape qui fût assez difficile néanmoins une fois mis correctement en place, nous avons pu obtenir gain de cause.  
Ensuite, nous sommes passés du côté des leds qui devaient être en toggle et en constante en fonction du seuil.  
Pour finir, le code python a été la partie la plus rapide. Nous savions que le port COM fonctionnait bien grâce à Terminal.exe. 
Nous avons simplement dû modifier la variable de seuil grâce à un input dans l'interface Python qui communique avec notre COMPIM relié aux ports RC6 (transmetteur) et RC7 (receveur) de notre PIC.

## Conformité au cahier de charges

## Le planning du projet 
- Etape 1 : Nous avons dans un premier temps commencés par faire la simulation en partie. Nous avons effectué les premières démos avec le code C.
- Etape 2 : Nous avons fait le schéma Eagle avec son board, c'était une deuxième échéance précise à ne pas rater.
- Etape 3 : Dans un troisième temps, nous avons entièrement fini le schéma Proteus.
- Etape 4 : La quatrième étape fut de faire le code C entièrement fonctionnel pour le PIC(18F458).
- Etape 5 : Nous avons ensuite, réalisé la partie python. C'est la partie la plus rapide ainsi que sa liaison avec le port COM.

## Les principaux problèmes rencontrés  
Notre PIR sensor (provenant du fichier RAR sur Moodle) ne fonctionnait pas : erreur de violation d'accès ou aucune réaction lors des changements d'états logiques. Après l'avoir remplacé par le PIR sensor inclus avec Proteus mais en lui fournissant le .hex de la bibliothèque du site "the engineering project", les erreurs ont disparues.

## Les limites et améliorations du système   

## Conclusion

## Bibliographie
https://www.theengineeringprojects.com/2016/01/pir-sensor-library-proteus.html  
https://pythonhosted.org/pyserial/  
https://ww1.microchip.com/downloads/en/DeviceDoc/41159e.pdf  
