#Client
un client est représenté à travers une console de commande. 
Il peut effectuer deux types de requêtes :
* consulter les disponibilité pour un jour donné
* réserver des places pour un jour donné

##Consulter les disponibilités (à vérifier)
Le client utilise la requête suivante : "C 1 7"  
C : argument de consultation  
1 : jour demandé, 1 pour le jour d'aujourd'hui, 2 pour demain...   
7 : le nombre de places demandées  

Le résultat est affiché sur la console.

##Réserver des places
Le client utilise la requête suivant : "R 1 4"  
R : argument de réserve ration  
1 : réservation pour le jour, ici 1 pour le jour d’aujourd’hui, 2 pour demain ...   
4 : le nombre de place demandées, ici 4    

Le résultat est alors afficher sur la console, deux possibilités :
* réservation valide et précision des horaires
* réservation impossible


***

#Serveur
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
* date et heure par fusée et nombre de place
```
Places réservées pour le jour 1:
Fusee 8h : 3 places
Fusse 12h : 2 places
```
Retour avec erreur :  
* date inconnue (date<=0 ou date>date_max)
* nombre de places inconnu (nb_place<=0 et nb_place mal formaté) 
* pas assez de place pour le jour demandé -> proposition d'un autre jour

***
#Diagrammes
##Use cases
###Le client consulte des horaires
[lien](https://www.draw.io/#G0B2eRcIShAJdcdWVhUWRmU3Y1ckE)
