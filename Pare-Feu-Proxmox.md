# Installation d'un Pare-Feu PFsense sur Proxmox : 
1. Télécharger l'image iso sur le site [pfsense site](https://www.pfsense.org/download/), la placer sur le superviseur Proxmox.

      Pour mettre une image iso dans Proxmox, aller dans Datacenter (en haut à gauche du site) -> ns
serveur -> local (serveur) -> ISO image.

![](https://i.goopics.net/4if7qi.jpg)

  Une fois l'image Upload vous pouvez commencez l'installation de votre pare-feu.

2. Création de la machine virtuel pare-feu PFsense

  Aller sur Create VM (en haut à droite),
  * General : Donner un nom au pare-feu pour le séparer des autres

![](https://i.goopics.net/0acu2b.jpg)

  * OS : Sélectionner l'image iso de pfsense télécharger au préalable

![](https://i.goopics.net/b5j56g.jpg)

  * System : Choisir VirtIO SCSI, et cocher Qemu agent

![](https://i.goopics.net/16f4jd.jpg)

  * Hard Disk : Choisir VirtIO Block

![](https://i.goopics.net/tcaubc.jpg)

  * CPU : Laisser tout à 1
  * Memory : Laisser à 2048 MiB
  * Network : Choisir vmbr1 (vmbr0 jamais touché !!), le model : VirtIO (paravirtualized), désactiver le pare-feu

![](https://i.goopics.net/pffye5.jpg)

  Nous ajouterons une carte-réseau pour le pare-feu qui permet d'avoir une main sur le Wan et Lan (routeur).

  * Confirmer

  -Ajouter la deuxième carte-réseau : 

  Cliquer sur le pare-feu -> Hardware -> Add (au dessus à gauche) -> Network Device.
  Choisissez le pont crée sur le serveur dans network et désactiver le pare-feu.

# Configuration du Pare-feu PFsense : 
  Démarrer le pare-feu avec start.

  * Installer pfsense
  * Choisir clavier français
  * Partition : Auto (ZFS), installer, choisir stripp car pas de raid
  * Sélectionner le disque Vtbd0, il est vide mais écraser
  * Configurer les vlan : n
  * Mettre vtnet0 en WAN et vtnet1 en LAN

  Wan : 
  * Vtnet0 (vmbr1)
  * 2 pour configurer son interface, choisir 1 pour configurer le WAN
  * Non ne pas configurer le Wan avec du DHCP
  * Donner une adresse se trouvant dans le réseau de vmbr1,

![](https://i.goopics.net/9ol1kk.jpg)

  L’adresse 10.10.1.252 /24 est attribuer au pare-feu et 10.10.1.254 est mis comme passerelle 
par défaut vue que c’est vmbr1 qui donne accès à internet, à l’adresse IP publique du serveur 
physique.
  * Entrer, entrer pour IPV6 et non pour le HTTP

  Pour voir que votre interface WAN à accès à internet , tenter de faire un ping sur un IP publique 
comme 8.8.8.8

  Lan : Appuyer sur deux, et deux pour choisir le LAN
  *  Lan vtnet1 (vmbr2)
  * Choisir l’IP de l’interface LAN du pare-feu , son masque , enter , 
  * Dhcp server : yes
  * http : non

  Pour tester si le LAN fournit un serveur DHCP et Internet vous devez mettre une machine sur le 
même réseau que l’interface LAN (ici vmbr2).

# Administration du Pare-feu : 

  Pour administrer le pare-feu nous avons plusieurs possibilités : 
  * En console se connecter physiquement sur le Pare-Feu
  * En SSH, mais cela doit être activer avant
  * Plus facile avec l’interface web d’administration

# Interface web d’administration
  Pour accéder à l’interface réseau , vous devez avoir une machine sur le même réseau de l’interface 
Lan du pare-feu et entre dans le navigateur l’IP de l’interface du pare-feu.

  https://ip-firewall

  Utilisateur : admin
  Mot de passe : pfsense

  * Configuration de base
  * Changer le mot de passe du compte admin par défaut !!

# Sécurité : 
  * Changement de mot de passe du compte admin de base
  * Changement de base du port d’interface administration : 
  Le port n’est plus 80,443 mais 8875 pour les pare-feu de paris et 8876 pour le pare-feu 
de France.
  https://ip-firewall:port
  * Activation de la connexion en SSH et changement de port , plus 22 mais 55556
  * Activer la Supervision du pare-feu : https://www.certilience.fr/2019/02/securisation-depfsense-la-solution-de-pare-feu-opensource/

# Redirection et autorisation de Trafics : 
  Ici l’exemple est une demande DNS au serveur est rediriger vers le serveur DNS virtuel.
1. Rediriger les requêtes DNS qui arrivent sur mon interface serveur vers mon interface vmbr0 
liée au vmbr1, vmbr1 à l’adresse IP : 10.10.1.254 et sur le réseau 10.10.1.0/24 et à comme 
mon interface WAN de mon pare-feu DMZ qui as comme adresse 10.10.1.253.
  C’est à l’adresse 10.10.1.253 que sont rediriger toute les requêtes DNS et WEB
Voici les lignes à rajouter directement sur le serveur en shell .

  **DNS TCP**

    iptables -t nat -A PREROUTING -p tcp -d 51.255.70.232 --dport 53 -i vmbr0 -j DNAT --todestination 10.10.1.253:53 

  **DNS UDP**

    iptables -t nat -A PREROUTING -p udp -d 51.255.70.232 --dport 53 -i vmbr0 -j DNAT --todestination 10.10.1.253:53 

  **HTTP**

    iptables -t nat -A PREROUTING -p tcp -d 51.255.70.232 --dport 80 -i vmbr0 -j DNAT --todestination 10.10.1.253:80 

  **HTTPS**

    iptables -t nat -A PREROUTING -p tcp -d 51.255.70.232 --dport 443 -i vmbr0 -j DNAT --todestination 10.10.1.253:443

# Nat et Règle du pare-feu :

  Nat Redirection de trafics DNS du pare-feu au serveur DNS dans la DMZ.

![](https://i.goopics.net/06arbq.jpg)

![](https://i.goopics.net/whkp77.jpg)

![](https://i.goopics.net/ht7hjk.jpg)

  Pour voir si il y as du traffics qui arrive sur le Pare-feu, aller voir les logs : 

  Status->System Logs->Firewall , vous pouvez supprimer les logs dans les paramètres

  **Règles :**

![](https://i.goopics.net/q5rp0w.jpg)

![](https://i.goopics.net/bv9f52.jpg)

![](https://i.goopics.net/mvg9x1.jpg)

![](https://i.goopics.net/ix35kr.jpg)