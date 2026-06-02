# Plex Media Server
apt install curl 
curl -fsSL https://downloads.plex.tv/plex-keys/PlexSign.key | gpg --dearmor | tee /etc/apt/trusted.gpg.d/plex.gpg > /dev/null
echo "deb [signed-by=/etc/apt/trusted.gpg.d/plex.gpg] https://downloads.plex.tv/repo/deb public main" | tee /etc/apt/sources.list.d/plexmediaserver.list


# Pi-Hole

[Pense bete pihole](https://www.mathix.org/wiki/doku.php?id=wiki:piholesudo)

    curl -sSL https://install.pi-hole.net | bash
## Install Regex list :
    curl -sSl https://raw.githubusercontent.com/mmotti/pihole-regex/master/install.py | python3
## Add new list
sudo sqlite3 /etc/pihole/gravity.db "INSERT INTO adlist (address, enabled, comment) VALUES ('https://domain.com/blocklist.txt', 1, 'comment');"
sqlite3 /etc/pihole/gravity.db "INSERT INTO adlist (address, enabled, comment) VALUES ('https://easylist-downloads.adblockplus.org/liste_fr%2Beasylist.txt', 1, 'comment');"
sqlite3 /etc/pihole/gravity.db "INSERT INTO adlist (address, enabled, comment) VALUES ('https://easylist.to/easylist/easyprivacy.txt', 1, 'comment');"
sqlite3 /etc/pihole/gravity.db "INSERT INTO adlist (address, enabled, comment) VALUES ('https://easylist.to/easylist/easylist.txt', 1, 'comment');"


# Point Acces Wifi
## Back up de la config wifi :
    sudo cp /etc/wpa_supplicant/wpa_supplicant.conf /etc/wpa_supplicant/wpa_supplicant.conf.org
    sudo rm -f /etc/wpa_supplicant/wpa_supplicant.conf
## Installation :
    wget -q https://git.io/voEUQ -O /tmp/raspap && bash /tmp/raspap



# Serveur NFS
    apt-get install nfs-kernel-server -y

## Create mounting folder
    # mkdir /media/HDD1
## Change owner and permissions :
    chown -R $USER:$USER /media/HDD1
    find /media/HDD1 -type d -exec chmod 755 {} \;
    find /media/HDD1 -type f -exec chmod 644 {} \;
## Get the UID and GID with the command `id $USER` :
    UID=$(id $USER | cut -d '=' -f  2 | cut -d '(' -f 1)
    GID=$(id $USER | cut -d '=' -f  3 | cut -d '(' -f 1)
## Edit the file /etc/exports :
    nano /etc/exports
## Copy this line with the correct UID and GID you got with the id $USER command :
    echo "/media/HDD1 *(rw,all_squash,insecure,async,no_subtree_check,anonuid=$UID,anongid=$GID)" | tee -a /etc/exports
## Update the table used by the nfs server :
    exportfs -ra
## Activate the service :
    systemctl enable --now nfs-server.service

## access from all computers ('*'), readonly ('ro'), access for user nobody ('all_squash')
/nfs/allread    *    (ro,all_squash,insecure)
 
## ("all_squash").  Remember that "rw" doesn't automatically allow writes; the user "nobody" must have write access to the path on the filesystem.
 /nfs/allwrite   192.168.1.0/24(rw,all_squash,insecure)
 

# Serveur Samba

    apt-get install samba samba-common-bin
## Edit the conf file :
    nano /etc/samba/smb.conf
    chown -R root:users /partage
    chmod -R ug=rwx, o=rx /partage


# Maintenance a distance avec Cockpit

sudo apt-get update
sudo apt-get install cockpit
sudo systemctl enable cockpit.socket
#https://192.168.100.121:9090



# ACL: Donner les droit a un user sur un dossier precis

sudo apt update && sudo apt install acl -y
## Donne les droits de lecture (r) et accès (x) à l'utilisateur caddy
sudo setfacl -R -m u:caddy:rx /var/www/homelab
## Assure-toi que les futurs fichiers créés héritent aussi de ce droit
sudo setfacl -R -d -m u:caddy:rx /var/www/homelab