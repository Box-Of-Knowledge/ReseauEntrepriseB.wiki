# Box of Knowledge: rapport du 09/02/2022

![](https://i.goopics.net/pqsyz9.jpg)

La troisième journée a commencé de manière positive, les problèmes de pannes survenus sur le serveur principal ont été
résolus et nous avons pu continuer chacun à travailler sur nos différentes parties.

## Mails et DNS

Le DNS interne est complètement configuré et en place. En revanche nous rencontrons des difficultés au niveau des
délégations pour le DNS externe.

Nous avons mis en place de la Vm du serveur mail pour le serveur France. Nous avons ensuite créé une base de données
avec une table qui contient les utilisateurs avec leur adresse mail ainsi qu’une table avec le nom de domaine. Une fois
terminé, nous avons installé des paquets pour Postfix (
qui gère les envois et les réceptions de mails) et pour Dovecot (qui permet la consultation des mails).Dovecot est un
serveur IMAP(port 993) et Pop3 (port 995).

Les deux serveurs ont été configurés par la suite.

Des tests ont été lancés pour vérifier si Postfix accède aux bonnes valeurs dans MySQL. On a donné les permissions
spécifiques à la boîte mail pour permettre son accès à certains utilisateurs uniquement. Les configurations SSL sont en
place, cependant nous attendons que les certificats soient disponibles pour pouvoir les installer. Nous avons également
testé l’envoi de mail depuis le serveur, les tests sont tous passés.

En effet on récupère bien les adresses et le corps du message. Cependant la réception de courrier depuis l’extérieur ne
fonctionne pas encore, nous pensons que c’est un problème qui vient du DNS externe qui n’est pas encore opérationnel.
Pour finir nous avons activé SpamAssassin dans le but de gérer les spams en imposant une limite de mails qu’on reçoit.

Il nous reste à faire pour le service mail de vérifier la réception des mails une fois le DNS externe en place et de
lancer SSL une fois les certificats disponibles.

## Sécurité

Un ordinateur dans le domaine a été créé afin de permettre une connexion à distance au domaine.

## Active Directory

Une AD a été mise en place et configurée pour le serveur France.

## Monitoring

Un serveur de monitoring a été mis en place pour monitorer les différents services disponibles. Cependant les outils
eux-mêmes n’ont pas encore été installés.

## Site Web

Le côté backend s’est concentré sur la création de la base de données PostgreSQL à partir du schéma réalisé. Nous nous
sommes rendu compte qu’il y avait des modifications à réaliser au niveau de certaines contraintes Foreign Key qui
n’acceptait pas plusieurs possibilités (exemple : un étudiant qui ne pouvait pas s'inscrire à plusieurs formations.).
Les routes API sont sur le point d’être finalisées pour en partie permettre l’inscription/connexion et quelques
sécurités de confidentialité ont été mises en place avec Argon. Le frontend a avancé sur les fonctionnalités d’ajout et
d’affichage des formations disponibles avec l’utilisation des méthodes de l’API REST. Des erreurs CORS sont apparues
mais celles-ci ont été corrigées en autorisant les requêtes provenant du localhost.

## Script

Des scripts ont été créés pour permettre le monitoring de la consommation GPU et RAM des serveurs pour la sécurité et
d’autres pour faciliter la création de la base de données du service Mail. Nous avons également pensé à utiliser Github
Actions pour permettre de mettre en place des aspects DevOps sur le github.

## Réunions

Ce matin à 08h30, nous nous sommes réunis pour faire comme chaque matin pour faire un bref résumé de nos états
d'avancements, des difficultés rencontrées et ensuite nous sommes repartis à nos différentes tâches en groupes.

Lors de la réunion intergroupe de ce mercredi à 17h20, nous avons également parlé des soucis qui sont apparus dans la
journée au niveau de la connectivité à internet, reboot et de versions qui se sont également produits pour le 2ème
groupe.

## Conclusion de la journée de ce mercredi 09/02/2022

En conclusion, l’avancement sur les différents services cités ci-dessus a été plus efficace qu’hier dû au fait des
problèmes serveurs moins récurrents. Cela a rendu la réalisation du projet plus agréable.

# TimeSheet

![](https://i.goopics.net/mjxlkc.jpg)

![](https://i.goopics.net/aelnvj.jpg)

![](https://i.goopics.net/phnbu1.jpg)