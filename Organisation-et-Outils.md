# Organisation

## Workflow : 

Le principe de base du workflow de branche par fonctionnalité est que chaque fonctionnalité est développée dans une branche prévue à cet effet plutôt que dans la branche master. Grâce à cette encapsulation, plusieurs développeurs peuvent travailler aisément sur une même fonctionnalité sans modifier la base de code principale.

Les branches permettent non seulement de développer des fonctionnalités de manière isolée, mais aussi de discuter des changements grâce aux pull requests.
Une fois qu'un développeur a terminé de travailler sur une fonctionnalité, il ne fait pas directement un merge dans master. Au lieu de cela, il « pushe » la branche de fonctionnalité vers le serveur central et fait une pull request pour demander de merger ses ajouts dans master.
Les autres développeurs ont ainsi la possibilité d'examiner les changements avant que ceux-ci ne soient intégrés à la base de code principale.

## Commencez par la branche master : 

Toutes les branches de fonctionnalité sont créées à partir de l'état du code d'un projet.

Pull des derniers commits, puis réinitialise la copie de la branche master pour qu'elle soit la plus récente.

git checkout master
git fetch origin 
git reset --hard origin/master

## Créer une nouvelle branche : 

création d'un branche

git branch <nom_branche>

Une nouvelle branhce nommée <nom_branche>, -b : indiquera à Git de créer la branche

git checkout -b <nom_branche>

## Mettre à jour : 

git merge master

## Status

git status <nom_branche>

## Ajoutez : 

git add <nom_branche>

## Commitez : 

git commit <nom_branche>

## Push la branche de fonctionnalité vers master : 

import d'une branche source vers ma branche

git merge <branche_source>

Cette commande push new-feature vers master

git push -u origin new-feature

# Outils
Lien vers notre Trello --> https://trello.com/projetgestionnairedecomptes

Lien vers notre Clockify --> https://clockify.me/tracker