# Comparaison des technologies
## Maria DB

MariaDB est un système de gestion de base de données relationnelle totalement open source. Ce système a été créé par Michael Wideniussous en 2009 en tant que dérivé open source du logiciel MySQL. Il utilise le langage SQL afin de pouvoir ajouter, modifier et supprimer des données dans les tables. 

### Avantages et Inconvénients

| **Avantages**  | **Inconvénients** |
| ------------- | ------------- |
| Mises à jour fréquentes | Pas totalement compatible avec MySQL |
| 100% Open source | Mise en cache pourrait être plus rapide |
| Fonctionne avec de nombreux languages |  |
| Bonnes performances | |
| Fonctionnalités riches | |
| Il utilise le language standard SQL | |

## MYSQL

Le système MySQL est très similaire à MariaDB, c'est à dire un système de base de données relationnel utilisant le langage SQL afin d'ajouter, modifier et supprimer des données. Il est distribué sous la licence GLP et sous une licence propriétaire.
### Avantages et Inconvénients

| **Avantages**  | **Inconvénients** |
| ------------- | ------------- |
| Base de donnée relationelle | Prévu pour fonctionner parfaitement avec PHP  |
| Multi utilisateurs | Ne gère pas les requètes impriquées |
| Multi plateforme | |
| Il utilise le language standard SQL | |
| Beaucoup de documentation + grande commmunautée ||

## Mongo DB
MongoDB (cela vient de l'anglais "humongous" qui peut être traduit en "énorme" ou "gigantesque") est un système de gestion de base de données orienté documents. Il ne nécessite aucun schéma prédéfini des données. Il fait partie des bases de données de type NoSQL et est écrit en language C++.

### Avantages et Inconvénients

| **Avantages**  | **Inconvénients** |
| ------------- | ------------- |
| Orienté document | Ne fonctionne pas avec un sytème de table |
| Excellentes performances | Nouveau langage a apprendre |
| Système de gestion en JSON |

## PostgreSQL
PostgreSQL est un systèmes de gestion de base de données relationnelle et objet. C'est un outil libre sous licence BSD qui est premièrement apparu en 1996. Postgres remonte au système de gestion de base de données Ingres qui lui même veut dire INtelligent Graphic RElational System. La base de données est écrite en C.

### Avantages et Inconvénients

| **Avantages**  | **Inconvénients** |
| ------------- | ------------- |
| Prise en charge de type de données avancées (JSON, array, paire clé valeur, adresse réseaux, données géométriques, etc) | Ne fonctionne pas avec un sytème de table |
| Excellentes performances du à sa légerté  | Pas le plus rapide |
| Possibilité de répliquer la base de données et de faire du load balancing | Méthodes d'usage parfois complexe |
| Intégration dans python en asynchrone |
| Communauté active et diversifié | 

# Choix de technologie
Notre choix s'est porté sur PostgreSQL. Le système convient parfaitement pour la gestion de donnée, il permet la redondance et le load balancing entre des bases de données répliquées. Nous avons également conscience des difficultés de prise en main de cette technologie. Cependant, les avantages de la prise en charge d'un spectre de type de données aussi vaste nous sera d'une grande aide.

# Schéma Base de donnée
![](https://i.imgur.com/JSroISu.png) 