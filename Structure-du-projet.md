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


#Serveur
Le serveur est utilisé pour répondre aux sollicitations du client.
Il faut qu'il écoute les communications.