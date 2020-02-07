# Gestion de projet : Quoridor
Le quoridor est un jeu de plateau d'ont le but est d'atteindre l'autre côté du plateau de 9x9 cases avant sont adversaire. Les deux joueurs jouent tour à tour et choisissent entre avancer d'une case ( pas de déplacements diagonnaux ) ou poser une barrière pour bloquer l'autre joueur ( un chemin doit toujours être possible ). Chaque joueur ne dispose cependant que de 10 barrières.

### 07/02/2020 :
Pistes de fonctionnement : création d'une matrice de 18 par 18 ( notre plateau est composé de 9 sur 9 cases mais il faut prendre en compte les barrières ).  
Ajout des règles du jeu au début du carnet de bord.  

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