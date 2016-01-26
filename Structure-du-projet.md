#Client
un client est représenté à travers une console de commande. 
Il peut effectuer deux types de requêtes :
* consulter les disponibilités pour un jour donné
* réserver des places pour un jour donné

##Consulter les disponibilités (à vérifier)
Le client utilise la requête suivante : "C 1"  
C : argument de consultation  
1 : jour demandé  (0 pour le jour d'aujourd'hui, 1 pour le jour suivant ...)  

Le résultat est affiché sur la console.

##Réserver des places
Le client utilise la requête suivante : "R 1 4"  
R : argument de réservation  
1 : réservation pour le jour (0 pour le jour d’aujourd’hui, 1 pour le jour suivant ...)   
4 : le nombre de places demandées, ici 4    

Le résultat est alors affiché sur la console, deux possibilités :
* réservation valide et précision des horaires
* réservation impossible


***

#Serveur
Le serveur possède une structure de données,  avec la taille et un tableau contenant le jour et le nombre de places pour chaque horaire de ce jour.  
Le serveur est utilisé pour répondre aux sollicitations du client.
Il faut qu'il écoute les communications.

##Traitement d'une requête
###Requête Consultation
Le serveur s'attend à recevoir : "C 1" (pas besoin d'indiquer le nombre de places souhaitées)  
Le serveur va créer un fils qui va être chargé de retourner les disponibilités au client.  
Retour attendu :  
* le nombre de places disponibles pour la date indiquée
```
Nombre de places disponibles pour le jour <1> : <45>
```
Retour avec erreur :  
* date inconnue (date<=0 ou date>date_max) 
 
###Requête Réservation
Le serveur s'attend à recevoir : "R 1 5"  
Le serveur va créer un fils qui va être chargé de réserver les places et de retourner les horaires des fusées réservées pour le client.  
Retour attendu :  
* date et heure par fusée et nombre de places
```
Places réservées pour le jour 1:
Places réservées pour l'horaire 8h : 5 (navette complète) 
```
Retour avec erreur :  
* date inconnue (date<=0 ou date>date_max)
* nombre de places inconnu (nb_place<=0 et nb_place mal formaté) 
* pas assez de place pour le jour demandé -> proposition d'un autre jour

##Structure de données
``struct Array {  
    int ** array;  
    size_t used;  
    size_t size;  
};  
typedef struct Array Array;  
 ``
Une structure permet de gérer la taille et le tableau.  
Exemple de tableau : [ [0, 8, 14, 14, 8, 8], [1, 8, 14, 14, 8, 8] ]  
Le premier nombre (0 dans le premier tableau) décrit le numéro du jour, et les nombres suivants décrivent le nombre de places disponibles pour chaque horaire.  

##Fork
Chaque requête envoyée par le client, le serveur fait un fork, et le fils traite la requête.

##Thread
Même fonctionnement que le fork, sauf que le serveur crée un thread.  
On utilise la même méthode de réservation que celle développée dans la version fork.  

#Communication Serveur - Client
Le serveur et le client communiquent avec une mémoire partagée (shmat, shmput, shmget)  
Plusieurs clients peuvent être lancés en même temps sans gêner le bon fonctionnement du serveur.  
L'avantage est que le serveur est facilement en écoute des messages envoyés par le client.  
L'inconvénient est que le client et le serveur doivent tous les deux avoir la même id de mémoire partagée.  
