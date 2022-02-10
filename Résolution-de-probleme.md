# Rapport sur le fix de sécu :

## Pour se connecter au serveur en rescue :

Après s’être connecté sur votre compte ovh, allez sur la page du serveur, cliquer sur boot et choisissez l’option rescue
boot. La suite est instinctive (appuyez sur next). Vous devrez recevoir ce résultat.

![img.png](img.png)

Redémarrez ensuite le serveur. Le bouton restart se trouve caché derrière le bouton status.

Vous recevrez un mail qui vous indique que le serveur a bien été passé en mode rescue. Dans le mail se trouve aussi le
mot de passe pour la connexion. Ce mot de passe est unique et sera différent à chaque restart en mode rescue.

## Monter les disques réels sur le serveur :

Les actions suivantes viennent de cette
[documentation](https://support.us.ovhcloud.com/hc/en-us/articles/115001754490-How-to-Use-Rescue-Mode-on-a-Dedicated-Server)
.

Premièrement,

Faites « parted -l » pour lister tous les disques physiquement présents sur le serveur. Les deux partitions
intéressantes sont les deux ‘md…’

```
Error: /dev/md127: unrecognised disk label
    Model: Linux Software RAID Array (md)
    Disk /dev/md127: 489GB
    Sector size (logical/physical): 512B/512B
    Partition Table: unknown
    Disk Flags:

Model: Linux Software RAID Array (md)
    Disk /dev/md126: 21.5GB
    Sector size (logical/physical): 512B/512B
    Partition Table: loop
    Disk Flags:
```

Md127 correspond à local dans le serveur trouvable via proxmox.

« Sudo lvdisplay » pour afficher réellement où est monté le disque md127.

Il faut monter le md127 avec les résultats du lvdisplay PATH. Ici : « mount /dev/vg/data [DESTINATION]»

Md126 contient lui les fichiers de configuration.

« mount /dev/md126 [DESTINATION] »

## En cas de problème de config :

Le fichier de configurations est situé dans /etc/network et le fichier s’appelle interfaces.

Tous les problèmes ne sont pas forcément résolus ainsi, il s’agit d’un problème spécifique au Networking.

Suite au crash, le contenu du fichier interfaces situé dans le dossier est effacé. Il faut récupérer le contenu du
fichier interfaces.old situé dans le même dossier et le copier dans le fichier interfaces.

Rebootez ensuite et le problème est censé être réglé.

## En cas de problème d’installation de package :

Il faut soit installer de nouveaux packages ou désinstaller les problématiques. C’est impossible de faire ça tel quel.
Il est nécessaire de changer la racine (« chroot »).

Pour des raisons de scripts d’installation, tout une série de dossiers doivent être monté sur la nouvelle machine. Pour
ceci, il faut suivre les 4 commandes ci-dessous.

```
# cd /location/of/new/root
# mount -t proc /proc proc/
# mount -t sysfs /sys sys/
# mount --rbind /dev dev/
``` 

Pour quitter l’environnement chroot, il est nécessaire d’entrer la commande « exit »

Ensuite pour bien démonter le disque il faut faire « umount -l [DESTINATION] »

## Redémarrer le serveur en mode disque :

Il faut faire l’inverse de la première étape :

Après s’être connecté sur votre compte ovh, allez sur la page du serveur, cliquer sur boot et choisissez l’option boot
from hard drive. La suite est instinctive (appuyez sur next).

Redémarrez ensuite le serveur. Le bouton restart se trouve caché derrière le bouton status.

Vous recevrez un mail qui vous indique que le serveur a bien été passé au mode de base.