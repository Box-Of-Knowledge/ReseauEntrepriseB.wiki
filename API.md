# Organisation API
Dans cette section, on regroupera les différentes fonctionnalités nécessaires sur l'API.


| Methode | Path       | Description                        |
|---------|------------|------------------------------------|
| POST    | /users     | créer un utilisateur               |
| GET     | /allusers  | affichage de tous les utilisateurs |
| GET     | /users/:id | afficher un utilisateur précis     |
| PUT     | /users/:id | modifier un utilisateur            |
| DELETE  | /users/:id | supprimer un utilisateur           |

## Users
  **_Préfixe : '/api/user'_**

|  POST  | /register              | Créer un utilisateur                                       |
|:------:|------------------------|------------------------------------------------------------|
| POST   | /login                 | Authentifier l'utilisateur                                 |
| GET    | /infos/ :id            | Récupérer les champs d'informations relatifs à un étudiant |
| PUT    | /modify/ :id           | Modifier le mot de passe d'un étudiant                     |
| PUT    | /changePass/ :id       | Modifier le mot de passe d'un étudiant                     |
| DELETE | /delete                | Permettre de supprimer un compte utilisateur               |
|        |                        |                                                            |
| GET    | /refresh_token         | Rafraîchir le token d'authentification d'un étudiant       |
| GET    | /delete_token          | Supprimer le token attribué à un étudiant                  |
| POST   | /formation/register/id | Permettre à un formateur de s'inscrire à une formation     |

## Former
  **_Préfixe : '/api/former'_**

|  POST  | /register        | Permettre à un formateur de se créer un utilisateur         |
|:------:|------------------|-------------------------------------------------------------|
| POST   | /login           | Authentifier un formateur                                   |
| GET    | /infos/ :id      | Récupérer les champs d'informations relatifs à un formateur |
| PUT    | /modify/ :id     | Permettre de modifier le nom d'un formateur                 |
| PUT    | /changePass/ :id | Modifier le mot de passe d'un formateur                     |
| DELETE | /delete          | Supprimer un compte formateur                               |
|        |                  |                                                             |
| GET    | /refresh_token   | Rafraîchir le token d'authentification d'un formateur       |
| GET    | /delete_token    | Supprimer le token attribué à un étudiant                   |
|        |                  |                                                             |
| POST   | /createForm/ :id | Permettre à un formateur de créer une formation             |
| GET    | /formation/ :id  | Récupérer une formation créée par un formateur              |
| PUT    | /formation/ :id  | Permettre de changer le titre d'une formation               |
| DELETE | /formation/ :id  | Permettre à un formateur de supprimer une formation         |

## Comment
  **_Préfixe : '/api/comment'_**

|  POST  | / :id | Permettre à un utilisateur de poster un commentaire à propos d'une formation             |
|:------:|-------|------------------------------------------------------------------------------------------|
| PUT    | / :id | Permettre à un utilisateur de modifier un commentaire existant à propos d'une formation  |
| DELETE | / :id | Permettre à un utilisateur de supprimer un commentaire existant à propos d'une formation |

## Formations
  **_Préfixe : '/api/formations'_**

| GET |   | Récupérer toutes les formations créées                                  |
|:---:|---|-------------------------------------------------------------------------|
| GET |   | Permettre de récupérer toutes les formations suivies par un utilisateur |