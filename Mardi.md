# Box of Knoweldge: rapport du 08/02/2022

![](https://i.goopics.net/pqsyz9.jpg)

## Résumé journalier du 08/02

La deuxième journée a démarré dans la difficulté puisque notre serveur a planté durant la soirée du 07. Après un Reset
et avoir rattrapé les problèmes de la veille, nous avons assisté à l’introduction au Cyber Security Challenge.

Le groupe s'est ensuite retrouvé au complet sur notre channel Discord et nous nous sommes réparti les rôles pour
accélérer l’avancement. Quatre gros sujets ont été travaillés :

## Mail et dns

Nous avons débuté les configurations mail et DNS. Pour commencer nous avons créé les deux vm dédiées au mail sur les
deux serveurs canada/france. Nous avons monté une image iso d’ubuntu server sur chacun d’entre eux et configurer les
éléments de bases de celles-ci. L’accès à internet n’étant pas opérationnel, l’installation de packages n'était pas
possible. Nous avons donc laissé en standby les serveurs mail pour nous concentrer sur la rédaction des fichiers DNS
externe en local. Une fois la connexion établie, il suffira de les copier-coller.

Le principal problème étant l’instabilité des serveurs ovh, que ce soit de notre faute ou non, ils devenaient souvent
inaccessibles et un reset global était alors nécessaire.

Une solution via SSH est possible à l’aide de codes récupérations pour aller supprimer les éléments perturbateurs et
relancer l’hyperviseur.

## Web

Au niveau du web,nous avons continué en local la mise en place du frontend et le backend de l’application.

Concernant le backend, le serveur nodejs avec express est fonctionnel en local et nous avons donc dû commencer à mettre
en place l’API Rest et créer une première structure de la base de données.

Le frontend avec les technologies de React et Bootstrap a plutôt avancé sur la mise en forme des premières
fonctionnalités de l’application avec la page d’accueil, l’inscription, la connexion et la liste des formations
disponibles. Nous devons donc toujours continuer et finaliser de développer le côté opérationnel de ces
fonctionnalités (User Stories) principales.

Les différentes règles RGPD ont également été rédigées et sont accessibles via notre Wiki Github et seront disponibles
par la suite sur le site de Box of Knowledge. Nous devons également réfléchir à comment nous allons servir les fichiers
via Docker avec le serveur Web.

## Premier schéma de la base de données WEB :

![](https://i.goopics.net/q71pjb.png)

## Sécurité

Après la panne du serveur la nuit du premier jour, nous avons réussi à tout relancer et continuer notre travail. Dans un
premier temps pour assurer la sécurité sur les deux serveurs nous avons retiré les droits root. Nous avons ensuite créé
un script permettant de créer de nouveaux utilisateurs. Avant de modifier notre serveur, nous effectuons des mises à
jour des différents paquets pour des raisons de sécurité.

Des paquets obsolètes peuvent contenir des potentielles failles de sécurité c’est pourquoi il est important de tenir
régulièrement son serveur à jour. Il faut avant tout mettre à jour la liste des paquets avec la commande sudo apt-get
update. Il faut ensuite mettre les paquets à jour avec la commande sudo apt-get upgrade.

Après toutes ses opérations, nous avons installé les bon paquets et Fail2ban sur un des serveurs. Afin d’éviter toutes
attaques par force brute nous avons modifié **le port 22 par défaut par le port 55555**. Nous avons ensuite mis en place
la jail. Pour finir nous avons installé la machine virtuelle Windows qui a pris énormément de temps.

Sur Proxmox nous avons créé des groupes d’utilisateurs et mis en place le network.

Malgré nos avancements, nous avons rencontré beaucoup de difficultés au niveau des serveurs. Nous avons eu le même souci
que lundi, c'est-à-dire que le serveur nous a encore lâché malgré l’aide du professeur.

## Réunions

La fin de la journée de ce mardi s’est terminée avec une réunion de fin de journée avec l’ensemble du groupe comme lors
de la première journée. Nous avons parlé de l’avancée de cette journée et posé nos questions par rapport à la
sécurisation, le WEB, le DNS et le mail pour pouvoir mettre en commun l’état d’avancement...

Lors de la réunion intergroupe, nous avons pu parler au groupe A des problèmes mutuels rencontrés lors de cette
journée (Problème de connectivité à internet, indisponibilité des serveurs,...). Nous avons eu la chance de recevoir
l’aide de Mathieu Walravens du groupe A qui avait également rencontré et résolu ce même problème avec son groupe. Cela
nous a permis d’y voir plus clair sur les raisons éventuelles de ces pannes de serveurs.

## Conclusion de la journée de ce mardi 08/02/2022

Pour conclure, cette journée aura été dure car notre rythme a été brisé par un nombre important de problèmes avec les
serveurs, crash et problèmes de mises à jour entre autres. Malgré tout, le groupe reste satisfait du travail accompli et
pars confiant pour le reste de la semaine.

# TimeSheet

![](https://i.goopics.net/k446su.jpg)

![](https://i.goopics.net/ixiyo1.jpg)

![](https://i.goopics.net/mhb15s.jpg)

![](https://i.goopics.net/er1q8z.jpg)

![](https://i.goopics.net/3vjkrc.jpg)

![](https://i.goopics.net/lpys7d.jpg)

![](https://i.goopics.net/47kby4.jpg)

![](https://i.goopics.net/76hdjt.jpg)

![](https://i.goopics.net/flhs37.jpg)

![](https://i.goopics.net/2lkjn1.jpg)

![](https://i.goopics.net/6i7agu.jpg)