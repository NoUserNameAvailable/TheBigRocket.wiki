#Lancement du programme
Une fois les fichiers compilés via le makefile, lancer les deux exécutables : serveur et client  
Pour le serveur fork : ./serveur2.o  
Pour le serveur thread : ./serveur2_thread.o
Pour le client : ./client2.o  

Attention, le serveur fork et le serveur thread ne peuvent pas être lancés en même temps.  

Le serveur reste en attente  

#Consultation
Entrer une chaîne de caractère sous la forme "C x" où 'x' est le jour souhaité  

#Réservation
Entrer une chaîne de caractère sous la forme "R x y" où 'x' est le jour souhaité et 'y' le nombres de places que l'on veut réserver  
Le client peut réserver des places dans les 4999 jours, et demander des places dans une limite de 999.  

#Cas d'utilisation
Lancer le serveur  
Lancer un client  
Ecrire sur le client C 1  
Affichage du résultat sur la fenêtre du client  
Ecrire sur le client R 1 5  
Affichage du résultat sur la fenêtre du client  
Ecrire sur le client C 1  
Affichage du résultat sur la fenêtre du client  
Ecrire sur le client R 1 12  
Affichage du résultat sur la fenêtre du client  
Ecrire sur le client C 1  
Affichage du résultat sur la fenêtre du client  