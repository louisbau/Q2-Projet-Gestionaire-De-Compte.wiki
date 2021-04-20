# User Stories Personnelles :

En tant qu'utilisateur du programme, j'aimerais un formulaire d'inscription pour le site web, afin de permettre aux utilisateurs de s'inscrire sur le site web.

## 1.Création du formulaire d'inscription

Le formulaire d'inscription contiendra 2 champs : email et mot-de-passe, ainsi qu'un bouton de validation du formulaire.

Conditions des champs :  

* les champs email et mot de passe doivent être remplis pour la validation
* email unique et doit contenir '@'


![image](https://user-images.githubusercontent.com/63115818/115460023-0b7c0200-a228-11eb-892c-94c633330d84.png)

* Une fois le formulaire valider, une requête sera envoyé à la base de données pour vérifier si le email est déjà utilisé dans la table user email

* Si le email n'est pas disponible, message de prévention pour prévenir email non disponible

* Si le email est libre, encodage dans la table user, auto incrémentation de l'ID, encodage de l'email qui est le même introduit par l'utilisateur dans le champ email, role_user doit être égale à 'ROLE_USER' et mot de passe crypter






