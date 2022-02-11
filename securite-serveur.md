# La sécurisation de notre Serveur

## Détaille technique : 

- CPU : Intel Xeon-E 2136 - 6 c / 12 t - 3,3 GHz / 4,5 GHz
- Mémoire : De 64 Go DDR4 ECC
- Stockage : 500 Go SSD NVMe
- BP publique : 500 Mbit/s

Serveur France : 

**IP PUBLIQUE - 51.255.70.232**

Serveur Canada : 

**IP PUBLIQUE -  51.79.19.105**

## Identification des risques :

### Une attaque DDoS :


Une attaque DDoS vise à rendre un serveur, un service ou une infrastructure indisponible. L'attaque peut prendre différentes formes : une saturation de la bande passante du serveur pour le rendre injoignable, un épuisement des ressources système de la machine, l'empêchant ainsi de répondre au trafic légitime.

L’attaque DOS peut également devenir une attaque DDOS (Distributed Denial of Service) si le
pirate utilise un réseau zombie.

![Une représentation de l'attaque DDoS](https://www.ovh.com/fr/files/IlluZombie.png)


**Solution :**

_1. Mise en place de  pare-feux pour des attaques d'application sophistiquée_ <br>
_2. Pour notre part, nous avons une couverture [ANTI-DDoS](https://www.ovh.com/fr/anti-ddos/gestion-attaque-ddos.xml) déjà préparer._

### Une attaque (Brute Force) sur le mot de passe :

Les attaques par brute force consistent à trouver un mot de passe ou une clé en testant successivement toutes les combinaisons possibles.
Cette méthode est en général considérée comme la plus simple concevable. Elle permet de casser tout mot de passe en un temps fini indépendamment de la protection utilisée, mais le temps augmente avec la longueur du mot de passe. 

**Solution :** 

_1. La meilleure des solutions est de ne plus utiliser de mot de passe, mais l'authentification par clé ou passphrase_ <br>
_2. Utilisation de mots de passe robustes_ <br>
_3. Utiliser la plus grande gamme de symboles et de caractères possibles_ <br>
_4. Éviter l’emploi de mots communs_ <br>
_5. Limitation temporelle des connexions(Fail2Ban)_ 

### Attaque sur un port non utilisé :

Durant la configuration du serveur, nous utilisons différents services qui nécessitent l'utilisation de ports spécifiques pour leurs utilisations.
Les ports qui n'ont pas utilités devront être fermés afin d'éviter des attaques sur ces ports non utiliser.


**Solutions :**

_1. Vérifier quelle sont les ports ouverts de notre VPS (netstat -taupe |grep LISTEN)_ <br>
_2. N'utiliser que les ports nécessaires aux services_

### Usurpation d'identité  :

L'usurpation d'identité est un type de cyberattaque qui emploie de diverses manières la falsification d'identité (spoof).
C'est pour cela que nous utilisons toute connexion à notre Serveur en SSH pour notre confidentialité, intégrité et authentification.

**Solutions :**

_1. Connexion SSH au Serveur (Obligatoire)_ <br>
_2. Désactiver l’authentification par mot de passe_ <br>
_3. Protéger votre clé privée par une passphrase._

## Mise en place de la sécurité sur le Serveur

Avant d'effectuer quoi que ce soit nous effectuons des mises à jour des paquets, très souvent pour des raisons de sécurité. Le maintien à jour de votre distribution est donc un point capital pour sécuriser notre Serveur.

Cette mise à jour passera par deux étapes.

* La mise à jour de la liste des paquets :

> sudo apt-get update

* La mise à jour des paquets eux-mêmes :

> sudo apt-get upgrade

Cette opération est à effectuer régulièrement afin de conserver un système à jour.


## 1 . Modifier le port d’écoute par défaut du service SSH

L’une des premières actions à effectuer sur votre serveur est de configurer le service SSH en changeant le port d’écoute. Il est défini sur le port 22 par défaut. 
Par conséquent, les tentatives de piratage de serveurs par des robots cibleront ce port. La modification de ce paramètre à l’aide d’un autre port est une mesure simple pour renforcer la protection de votre serveur contre les attaques automatisées.

## 2. Authentification par clé : 

Certaine membre de l'équipe qui s'occupe du serveur , s'authentifie à l'aide de **clé privée + Passphrase**.

Linux 
Commande pour générer la clé : ssh-keygen -t rsa -b 4096 -C 

* Un nom de clé
* Algorithme : RSA
* Taille de clé : 4096
* Comment : un commentaire 

> Pour se connecter l'utilisateur doit mettre sa clé privée pour s'authentifier, ensuite il se connecte avec sa **PassPhrase**.

## 3. Utilisation de FailBan

> * Fail2ban bloque les adresses IP appartenant à des hôtes qui tentent de casser la sécurité du système, pendant une période configurable (mise en quarantaine).
> * Il lit les logs de divers services (SSH, Apache, FTP…) à la recherche d'erreurs d'authentification répétées et ajoute une règle iptables pour bannir l'adresse IP de la source.
> * Il permet de ralentir les attaques par force brute, ainsi que les attaques par déni de service.


Les fichiers de configuration de fail2ban se trouve dans **/etc/fail2ban**, 2 fichiers me seront utiles : 

> * fail2ban.conf : C’est le fichier de configuration principal avec les options par défaut pour le service fail2ban.<br>

> * jail.conf : Dans ce fichier, vous trouverez les choses que vous voulez surveiller (fail2ban appelle cela “jails »). Vous définissez ici la configuration principale pour un futur test, comme le port de service et le fichier log concerné<br>

_Configuration du fichier jail.conf_

Ce fichier est beaucoup plus intéressant, il contient tous les services à monitorer

1. Vérifiez l'adresse d'envoi des mails d'avertissement : 

> [DEFAULT]
> destemail = he201794@students.ephec.be

2. Pour activer la surveillance d'un service, il suffit de placer la variable « enabled » à « true »
Par défaut la protection du service SSH est activée, pas les autres : Si votre SSH n'écoute pas sur le port 22, pensez à le changer… (port = N° de port) 

> [sshd]
> enabled = true
> port    = ssh
> filter  = sshd
> logpath  = /var/log/auth.log
> maxretry = 6

## Iptables

Nous autoriser les accès : 

- WEB, DNS,MAIL qui est redirigé vers le pare-feu de la DMZ
-  500 ISAKMP et 4500 NAT-T en UDP pour le pare-feu trusted,Lan pour le VPN

