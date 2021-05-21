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
Notre PIC est alimenté de 5V, les afficheurs, les PIR et les leds y sont liées. Dans le pic se trouve le code C qui va donner des instructions par rapport aux composants cités au-dessus. Les afficheurs, les leds, le crystal sont sécurisés par des résistances et des condensateurs. Le port COM va servir à lire et écrire des données par rapport au code python.

## Les tests et résultats 
Dans un premier temps, nous avons testé un compteur sur un seul afficheur 7 segments. L'étape suivante a été de brancher un décodeur 4511 et un afficheur 7 segments à cathodes communes supplémentaire pour afficher les dizaines. Ces 2 étapes ont été assez rapides à obtenir, une petite difficulté pour activer les afficheurs l'un après l'autre.  

Nous avons eu comme objectif suivant d'incrémenter les afficheurs via le PIR sensor. Cette étape fût assez difficile, néanmoins une fois mis correctement en place, nous avons pu obtenir gain de cause.  

Ensuite, nous sommes passés du côté des leds qui devaient être en toggle et en constante en fonction du seuil.  

Pour finir, le code python a été la partie la plus rapide. Nous savions que le port COM fonctionnait bien grâce à Terminal.exe. 
Nous avons simplement dû modifier la variable de seuil grâce à un input dans l'interface Python qui communique avec notre COMPIM relié aux ports RC6 (transmetteur) et RC7 (receveur) de notre PIC.

## Répartition du travail
Originellement, le travail devait être réparti entre 4 personnes, chacune ayant un domaine (ex: Eagle, soudure PCB, interface Python, code C...). Malheureusement, le départ de nos 2 autres membres nous a retardé car les tâches sur lesquelles ils étaient supposés travailler n'étaient pas commencées.       
 
De ce fait, étant donné que nous avons déjà réalisé plusieurs projets ensemble, Simon Kinet et moi-même (Christopher Fauconnier) avons adopté une approche moins stricte (utilisation de Trello, GitHub recevant des commits de chacun tous les X temps...). Nos modifications se faisaient à l'aide de partages d'écrans sur discord et d'appels audios pour travailler sur nos codes, schémas.

## Le planning du projet 
- Etape 1 : Nous avons dans un premier temps commencés par faire la simulation en partie. Nous avons effectué les premières démos avec le code C.
- Etape 2 : Nous avons fait le schéma Eagle avec son board, c'était une deuxième échéance précise à ne pas rater.
- Etape 3 : Dans un troisième temps, nous avons entièrement fini le schéma Proteus.
- Etape 4 : La quatrième étape fut de faire le code C entièrement fonctionnel pour le PIC(18F458).
- Etape 5 : Nous avons ensuite, réalisé la partie python. C'est la partie la plus rapide ainsi que sa liaison avec le port COM.  

Nous n'avons pas utilisé Trello car nous étions que 2, dès lors, toute communication se faisait via Discord en message privé. 

## Les principaux problèmes rencontrés  
Initialement, notre groupe comportait 2 membres supplémentaires (Blervaque Thomas et Schampaert Sebaztian) mais ils ont quitté le projet avant le congé de Pâques car manque d'implication, de réaction.

Notre PIR sensor (provenant du fichier RAR disponible avec le lien sur Moodle) ne fonctionnait pas : erreur de violation d'accès ou aucune réaction lors des changements d'états logiques. Après l'avoir remplacé par le PIR sensor inclus avec Proteus mais en lui fournissant le .hex de la bibliothèque du site "the engineering project", les erreurs ont disparues.

Problèmes d'activation de port (le B0 et le B1) avec le code C: le compteur s'incrémentait tout seul car l'interruption du PIR était activé dans notre boucle principale. Ce problème a été corrigé avec le changement de PIR sensor.

## Les limites et améliorations du système   
Bien que notre simulation soit entièrement fonctionnelle, elle n'est pas parfaite. Parmi les points à améliorer, on peut citer:  
- l'interface Python ne peut modifier le seuil qu'avec une valeur comprise entre 0 et 9
- Les personnes actuellement dans le magasin ne sont pas affichées sur notre interface Python
- Le surplus de personnes par rapport au seuil n'est pas calculé et donc affiché  
- Nous n'avons pas eu l'occasion de faire toutes les soudures liées au PCB
- Il y a également pas de point d'entrée pour le 2 afficheurs sur le board Eagle
## Codes
### code C

<details>

```
#include <Examen.h>
#include <stdio.h>
#include <stdlib.h>

char buffer[1];
boolean flag = 0;
int client = 0;
int dizaine_client = 0;
int somme = dizaine_client*10 + client;
int seuil = 3;

// interruption lors d'un changement d'état sur le port B0, on incrémente le nombre de clients de 1 unité.
#INT_EXT 
void  EXT_isr(void) 
{
   client++;
   if(client == 10){
      client = 0;
      dizaine_client++;
   }
}

// interruption lors d'un changement d'état sur le port B1, on diminue le nombre de clients de 1 unité.
#INT_EXT1
void  EXT1_isr(void) 
{
   client--;
   if(client == -1 && dizaine_client == 0){ //si on est déjà à 0, on reste à 0.
      client = 0;
   }else if(client == -1){ //sinon on diminue la dizaine et nos unités passent à 9.
      client = 9;
      dizaine_client--;
   }
}

//on écoute l'interruption via le port COM3 du COMPIM et on lève un drapeau
#INT_RDA
void  RDA_isr(void) 
{
   buffer[0] = getc();
   flag = 1;
}

void main()
{
   setup_adc_ports(AN0);
   setup_adc(ADC_CLOCK_INTERNAL);

   enable_interrupts(INT_EXT);
   enable_interrupts(INT_EXT1);
   enable_interrupts(INT_RDA);
   enable_interrupts(GLOBAL);
   setup_low_volt_detect(FALSE);

   while(TRUE)
   {
      int somme = dizaine_client*10 + client;
      output_d(client);
      delay_ms(200);
      output_d((dizaine_client<<4));
      delay_ms(200);
      
      
      printf("%d ", somme); //sert à afficher la valeur actuelle sur terminal.exe
      
      
      if(somme >= seuil){ //lorsqu'on atteint le seuil, la led rouge clignote et la verte s'éteint.
         output_bit(pin_b4, 0);
         output_toggle(pin_b2);
      }else{ //sinon la led verte reste allumée et la rouge s'éteint.
         output_bit(pin_b4, 1);
         output_bit(pin_b2, 0);
      }
      
      if(flag){ //lors de l'interruption du port COM
         flag = 0;
         seuil = atoi(buffer); // le seuil devient la valeur écrite dans l'application python.
       }
   }
}
```
</details>

### Code Python

<details>

```
from tkinter import *
import serial

#Connexion au port COM
ser = serial.Serial()
ser.baudrate = 9600
ser.port = 'COM2'
ser.open()
print("Le port est pris : " + str(ser.is_open))

#Fonction qui défini le seuil
def Click():
    read = Box.get()
    ser.write(read.encode())
    Seuil.config(text='Vous avez défini le seuil à : '+read)
    return read


#Fonction qui ferme la liason avec le port COM
def fermeture():
    ser.close()
    print("Le port est pris : " + str(ser.is_open))
    root.destroy()

#Fonction qui permet d'espacer dans l'interface graphique
def invisible():
    Invisible = Label(root, text='').pack()
    return Invisible

#Partie graphique
root = Tk()
root.geometry("400x300")

invisible()

Title = Label(root, text='Simulation du projet en éléctronique digitale')
Title.pack()

invisible()

Box = Entry(root, width=20)
Box.pack()

invisible()

Btn = Button(root, text='Entrez', command=Click)
Btn.pack()

invisible()

Seuil = Label(root, text='')
Seuil.pack()

root.protocol("WM_DELETE_WINDOW", fermeture)
root.mainloop()
```
</details>

## Conclusion
Nous sommes heureux d'avoir pu travailler sur ce projet malgré les difficultés rencontrées. Malheureusement, nous n'avons pas su travailler sur notre circuit imprimé en laboratoire suite à nos retards et à une charge de travail répartie entre 2 personnes. Cependant, nos codes et simulation fonctionnent comme nous le désirions.

## Enrichissement personnel
- ### Christopher Fauconnier :  
Ce projet m'a permis de mettre en oeuvre les notions apprises lors des labos de première et de deuxième année. Le fait de ne plus travailler uniquement sur du matériel mais également sur une couche logicielle fût super intéressant.  
La liaison entre le PIC18F458 qui exécute du C et le COM qui emploie du Python est relativement effrayante quand on ne sait pas par où commencer, la documentation permet de mieux comprendre le fonctionnement ainsi que les capsules vidéos sur Moodle.  
La charge de travail est raisonnable et je pense qu'avec un groupe de 4 personnes, nous aurions pu finir entièrement le projet sur base de notre simulation.  

- ### Simon Kinet :  
Ce projet m'a d'abord appris énormément sur du côté humain, du respect des uns et des autres. Nous avons pris du plaisir à faire la simulation, la partie Eagle, c'est un projet réellement agréable! Je suis néanmoins déçu de ne pas avoir pu finir l'entièreté du cahier des charges, mais cela était impossible dans notre cas.

## Bibliographie
https://www.theengineeringprojects.com/2016/01/pir-sensor-library-proteus.html  
https://pythonhosted.org/pyserial/  
https://ww1.microchip.com/downloads/en/DeviceDoc/41159e.pdf  
