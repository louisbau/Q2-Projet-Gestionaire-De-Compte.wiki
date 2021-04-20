# User story 2 : Ajout de jeux

En tant qu'utilisateur du programme, j'aimerais avoir la possibilité d'ajouter les jeux auxquels je joue sur le site web afin de créer une liste contenant tous mes jeux.

La liste de jeu devra être modifiable via un bouton qui servira pour ajouter un jeu à la liste.

<p align="center">[[img/us_ajout_jeu.jpg]]</p>

Ici le jeu "Minecraft" a été ajouté.

<p align="center">[[img/us_ajout_jeu_2.jpg]]</p>

Une fois le jeu ajouté, une requête sera envoyé à la base de données pour vérifier si le jeu est déjà entré dans la table `application`.

Si le jeu est déjà encodé dans la base de données alors un message sera affiché pour en informer l'utilisateur.

Si le jeu n'est pas encore dans la base de données, alors il est encodé dans la table `application`.