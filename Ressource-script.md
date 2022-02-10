# Pourcentage utilisation du CPU et de la swap du serveur

```bash
#!/bin/bash
# CPU
top -b -n 1 | grep Cpu > cpu.tmp # permet de'obtenir les informations cpu
IDLEMEM=$(awk '{print $8}' cpu.tmp | head -c 2) # pourcentage de cpu non utilisée
FULLCPU=100
USEDCPU=$(($FULLCPU-$IDLEMEM)) # pourcentage de cpu utilisée

# MEMORY
top -b -n 1 | grep Mem | head -n 1 > mem.tmp # permet d'obtenir les informations mémoire
USEDMEM=$(awk '{print $8}' mem.tmp | cut -d '.' -f1) # pourcentage de mémoire utilisée
TOTALMEM=$(awk '{print $4}' mem.tmp | cut -d '.' -f1) # memoire total
USEDMEMPERCENTAGE=$(($USEDMEM * 100 / $TOTALMEM )) #pourcentage d'utilisation

# SWAP
top -b -n 1 | grep Mem | tail -n 1 > swap.tmp # permet d'obtenir les informations SWAP
USEDSWAP=$(awk '{print $7}' swap.tmp | cut -d '.' -f1) # pourcentage de SWAP utilisée
TOTALSWAP=$(awk '{print $3}' swap.tmp | cut -d '.' -f1) # SWAP total
USEDSWAPPERCENTAGE=$(($USEDSWAP * 100 / $TOTALSWAP )) # pourcentage d'utilisation

# CLEAN UP
rm cpu.tmp mem.tmp swap.tmp # Suppression fichier temporaire

# DISPLAY permet l'affichage correct des logs
CPUUSAGETHRESHOLD=90
MEMUSAGETHRESHOLD=90
SWAPUSAGETHRESHOLD=90
echo "[$(date)] Cpu%: $USEDCPU Mem%: $USEDMEMPERCENTAGE Swap%: $USEDSWAPPERCENTAGE" >> ressources.log
if [ $USEDMEMPERCENTAGE -ge $MEMUSAGETHRESHOLD ] || [ $USEDCPU -ge $CPUUSAGETHRESHOLD ] || [ $USEDSWAPPERCENTAGE -ge $SWAPUSAGETHRESHOLD ]
then
    echo "[$(date)] Cpu%: $USEDCPU Mem%: $USEDMEMPERCENTAGE Swap%: $USEDSWAPPERCENTAGE" >> threshold.log
fi

# ARCHIVAGE des logs
LOGLINELIMIT=10000 # nombre max de ligne
LOGLINECOUNT=$(wc -l ressources.log | cut -d ' ' -f 1)
if [ $LOGLINECOUNT -ge $LOGLINELIMIT ]
then
    echo "log rotation"
    mv ressources.log ressources.old
fi
```

# Description ressource script

Ce script permet de récupérer les données et pouvoir monitorer les différents serveurs que nous utilisons.

## La première partie s'occupe du CPU des serveurs.
Nous récupérons les informations du CPU pour connaitre le pourcentage de CPU utilisé et non utilisé.

## La seconde partie s'occupe de la mémoire des serveurs.
Nous récupérons les informations de la mémoire des serveurs pour connaitre le pourcentage d'utilisation.

## La 3ème partie s'occupe du swap.
Nous récupérons les informations swap des serveurs ainsi que le pourcentage de swap utilisé et total pour connaitre le pourcentage d'utilisation.

## Nettoyage
Permets de supprimer les fichiers qui ont été stocké temporairement et qui ont été utilisés avant.

## Affichage
Permets d'afficher correctement et clairement les données dans les logs.

## Archivage
Un nombre de ligne maximale dans les logs a été défini ce qui permet de ne pas surcharger et que tout reste claire et lisible.