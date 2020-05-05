# Gestion de projet : Quoridor
Le quoridor est un jeu de plateau d'ont le but est d'atteindre l'autre côté du plateau de 9x9 cases avant sont adversaire. Les deux joueurs jouent tour à tour et choisissent entre avancer d'une case ( pas de déplacements diagonaux ) ou poser une barrière pour bloquer l'autre joueur ( un chemin doit toujours être possible ). Chaque joueur ne dispose cependant que de 8 barrières.   
   
### 05/05/2020 :    
Travail sur la fonction de vérification de barrière présente,fonction de victoire, orientation des barrières et déplacement des barrières au clavier, optimisation du code.   

### 14/04/2020 :    
[Killian] Recherche sur la mise en réseau sur le site openclassrooms pour faire une partie joueur vs joueur en réseau. Et création du début du site web de présentation en html. 
   
### 27/03/2020 :   
[Maxime] Création d'un fichier de variables globales pour une simplification du code et une meilleure organisation.   
Travail sur les entrée claviers, les boutons et les messages qui apparaissent sur la fenêtre.   
Travail sur la fonction principale et le déroulement de la partie.
   
### 24/03/2020 :    
Travail de mise en commun, fin des directions pour le clavier, fenêtre terminé avec bouton et message. Organisation du projet   
   
### 22/03/2020 :   
[Maxime] La conversion d'image de P3 à P6 fonctionne désormais parfaitement et l'image affichée sur la fenêtre est de bonne taille. Il n'y à aussi plus besoins de "PIL" pour fonctionner.   
Organisation et clarification du projet.   
   
### 21/03/2020 :   
[Maxime] Travail sur l'affichage de l'image du jeu avec Tkinter, suivant de nombreux tests il semble que la librairie "PIL" ne soit pas forcément utile pour l'affichage mais elle sera peut être nécessaire pour redimensionner l'image en raison de la petite taille de l'image sur la fenêtre.
Travail sur la conversion de P3 à P6, qui ne fonctionne toujours pas pour le moment, l'image apparaît comme "décalée".
![](https://image.noelshack.com/fichiers/2020/12/6/1584789015-capture.png)
![](https://image.noelshack.com/fichiers/2020/12/6/1584789084-capture.png)   
[VOIR CODE IMAGE](https://github.com/MaximePremont/Quoridor/blob/master/Fenetre.py)
   
### 13/03/2020 :    
[Killian] Travail sur les fonctions de déplacement de la sélection de la case, de l’algorithme, et création d'une fonction pour vérifier que des barrière sont toujours présentes et les décompter.   
   
### 05/03/2020 :    
[Killian] Travail sur l'algorithme et sur les fonctions de déplacement de pions et barrières avec les flèches de clavier et sur la fonction vérification de barrière présente.   

### 04/03/2020 :   
[Maxime] Travail sur l'affichage de la fênetre. Il est impossible d'afficher des images en P3, mais en P6 cela fonctionne. Travail sur un moyen de conversion de P3 à P6.

### 27/02/2020 :   
Recherche sur l'utilisation des touches de clavier (avec tkinter) et création du début de la fonction clavier (Killian)   
   
### 21/02/2020 :  
Création complète des fonctions de génération du plateau avec les pions, la case sélectionnée et les barrières.  
[VOIR CODE](https://github.com/MaximePremont/Quoridor/blob/master/Quoridor.py)

### 14/02/2020 : 
Création des fonctions de bases "pion_present", "barrire_presente" et "creer_matrice" en python [VOIR CODE](https://github.com/MaximePremont/Quoridor/blob/master/Quoridor.py). Travail sur la création d'une fenêtre affichant l'image avec Tekinter et PIL.  
Première répartition du travail : Travail sur la génération de l'image de base ( Killian ), travail sur la création de fenêtre et la logique d'affichage ( Maxime ).

### 07/02/2020 :
Pistes de fonctionnement : création d'une matrice de 17 par 17 ( notre plateau est composé de 9 sur 9 cases mais il faut prendre en compte les barrières ).  
Ajout des règles du jeu au début du carnet de bord.  
Choses à faire :
* Mettre à jour les valeurs des pions pour que ce soit des coordonnées
* Fonction de test "ce pion est-t-il sur telle case ?"
* Fonction de test "Y a-t-il une barrière ici ?"
* Créer un ficher texte ( a ajouter sur git ) des différents algorithmes.  
Logique : Un pion peut se déplacer sur les cases impaires, et les barrières peuvent se placer sur les cases paire. En conséquence, on peut vérifier le possibilité d'un mouvement de pion en regardant la case paire d'à côté dans le sens du mouvement.
Fonction qui pourrait donner 0 pas de pion, 1 pion joueur 1, 2 pion joueur 2 présent.

### 31/01/2020 :
Création du projet git, rédaction du README et mise en place du cahier de bord ( ici ! ).  
Première liste basique des choses à faire :
* Affichage fenêtre
1. Fonction update de la fenêtre
* Génération image
1. Gen plateau de base
2. Gen pion
3. Gen barrières
4. Gen sélection
* Gestion logique
1. Coordonnées pion
2. Coordonnées barrières
3. Coordonnées sélection
* Système
1. Calcul chemin vers l'arrivée ( blocage si pas de chemin )
* IA