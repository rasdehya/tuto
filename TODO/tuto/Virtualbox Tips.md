# VIRTALBOX TIPS


## Ajoutez un répertoire de partage à VirtualBox

    VBoxManage sharedfolder add "xp" -name dossierpartage -hostpath "/home"

Pour connaître le nom de votre machine virtuelle :

/home est le chemin absolu que vous voulez partager. 

:warning: Attention, ce dossier doit appartenir au groupe vboxusers
    
    chgrp vboxusers la_cible_du_repertoire_à_partager

## Accès au partage
Les dossiers partagés seront automatiquement montés dans /media
Pour ajouter votre utilisateur au groupe vboxsf entrez la commande suivante dans un terminal :
    
    sudo adduser $USER vboxsf

Créer d'abord un dossier de partage par exemple dans le dossier media avec la commande :

    sudo mkdir -p /media/monpartage
Puis rendez accessible le dossier partagé en entrant dans un terminal :

    sudo mount -t vboxsf dossierpartage pointdemontage





Si vous rencontrez l'erreur "/sbin/mount.vboxsf: mounting failed with the error: Protocol error

    sudo mount.vboxsf

La commande mount est exécutée avec les droits administrateur si cela limite les accès en écriture à vos documents, vous pouvez forcer l'accès de l'utilisateur sur le dossier monté, avec la commande:

    sudo mount -t vboxsf -o uid=`id -u` -o gid=`id -g` sharename /mnt/partage

## Suppression d'un répertoire de partage

    VBoxManage sharedfolder remove "xp" -name "dossierpartage"