### XFCE[](https://doc.ubuntu-fr.org/tutoriel/application_demarrage#xfce)

[Lancez](https://doc.ubuntu-fr.org/tutoriel/comment_lancer_application "tutoriel:comment_lancer_application") le **Gestionnaire de paramètres** et ouvrez **Session et démarrage** (ou bien entrez la commande `xfce4-session-settings` dans un terminal).

Sélectionnez l'onglet "**Démarrage automatique**" et cliquez sous le bouton **+Ajouter**, en bas à gauche. Dans la fenêtre qui s'ouvre, vous avez 3 zones. "Nom" et "description" sont libres, mais dans la zone "commande", vous devez saisir votre script ou votre application :

### Méthode par ajout d'un lanceur[](https://doc.ubuntu-fr.org/tutoriel/application_demarrage#methode_par_ajout_d_un_lanceur)

Cette méthode est plus technique, mais devrait fonctionner pour presque tous les environnements.

Pour chaque programme à ajouter, il suffit de lui créer son **[lanceur (page dédiée)](https://doc.ubuntu-fr.org/raccourci-lanceur "raccourci-lanceur")** ([\*.desktop](http://standards.freedesktop.org/desktop-entry-spec/latest/ "http://standards.freedesktop.org/desktop-entry-spec/latest/")) dans le dossier `~/.config/autostart/`

Exemple minimal de fichier lanceur pour [le navigateur Chromium](https://doc.ubuntu-fr.org/chromium-browser "chromium-browser") (préchargement par l'option `--no-startup-window`) :

```
[Desktop Entry]
Type=Application
Exec=/usr/bin/chromium-browser --no-startup-window
X-GNOME-Autostart-enabled=true #Si cette ligne est sur true, alors l'application se lancera automatiquement
Name=Chromium
```


### Afficher l'ensemble des tâches au démarrage[](https://doc.ubuntu-fr.org/tutoriel/application_demarrage#afficher_l_ensemble_des_taches_au_demarrage)

Les tâches présentes dans le gestionnaire de démarrage ne s'affichent pas toutes par défaut.

Ne faites pas ces modifs par simple curiosité, parce que lors d'une mise à niveau, vous serez interrogés sur remplacer ou conserver le fichier de configuration pour chacune des applications (c'est pénible). Ou alors, n'oubliez pas de revenir à la configuration par défaut comme indiqué.

Il existe une manipulation pour faire apparaître l'ensemble des tâches, dans un terminal entrez :

```
sudo sed -i 's/NoDisplay=true/NoDisplay=false/g' /etc/xdg/autostart/*.desktop
```

Au prochain lancement, le gestionnaire de démarrage affichera toutes les tâches lancées.  
Pour revenir à la configuration par défaut, suivez le chemin inverse :

```
sudo sed -i 's/NoDisplay=false/NoDisplay=true/g' /etc/xdg/autostart/*.desktop
```



### Lancer sa propre séquence grâce à un script: [Source](https://doc.ubuntu-fr.org/tutoriel/application_demarrage#lancer_sa_propre_sequence_grace_a_un_script)
Voici un exemple de script de démarrage pour lancer une séquence de programmes.

```
  #!/bin/bash
  clipit                    #se lance dès l'ouverture de session
  sleep 10                  #attend 10 secondes
  libreoffice-writer     
  sleep 2                   #attend 2 secondes
  vlc
  exit 0
```

### Méthode system D [](https://doc.ubuntu-fr.org/tutoriel/application_demarrage#methode_system_d1)


1\. Créer un fichier <MonService>.service dans $HOME/.config/systemd/user avec cette commande

```
systemctl --user edit <MonService> --full --force 
```

qui ouvrira l'application [nano](https://doc.ubuntu-fr.org/https/nano "https:nano") et y insérer les directives

```
[Unit]
Description=<Mettre une description>
[Service]
Type=oneshot 
ExecStart=<Un fichier exécutable stocké dans mon $HOME>
[Install]
WantedBy=multi-user.target
```

Au besoin modifier le fichier avec l'une de ces commandes

```
systemctl --user edit  <MonService> --full
systemctl --user edit  <MonService> 
```

2\. Vérifier que le contenu du fichier est vraisemblable :

```
systemd-analyze  verify <Monservice> $HOME/.config/systemd/user/<MonService>.service>
```

3\. Faire une première exécution :

```
systemctl --user start <MonService>
```

4\. Valider cette exécution pour le prochain démarrage de l'ordinateur :

```
systemctl --user enable <MonService>
```

Cette liste permet de savoir à quoi sert chaque application. Vous pourrez ainsi désactiver celles qui vous sont inutiles.

| Programme | Description | Statut |
| --- | --- | --- |
| AT SPI D-Bus Bus | "Assistive Technology Service Provider Interface" pour les fonctions d'accessibilité intégrée aux applications | Désactivable si vous n'avez pas besoin des fonctionnalités d'accessibilité |
| Backup Monitor (**Moniteur de sauvegarde**) | Sauvegarde planifiée du système à intervalle régulier |  |
| Bluetooth manager | Gestionnaire de connexions aux périphériques Bluetooth |  |
| Certificate and key storage (**Stockage de certificats et de clés**) | Utilisé par le trousseau GNOME pour les applications nécessitant un certificat ou une clé de cryptage | Désactivable si vous n'utilisez pas de certificats de chiffrement |
| Chat (**Discussion**) | Affichage les notifications du logiciel Telepathy |  |
| Check for new hardware drivers | Vérifie s'il y a un nouveau composant matériel installé (autre qu'une clé/disque USB) |  |
| Disk Notifications | Vous alerte de l'état de santé de votre disque dur (utile si votre disque dur est compatible avec la technologie SMART) |  |
| Evolution Alarm Notify | Notifications du calendrier et courriel | Inutile si vous n'utilisez pas les alarmes du calendrier d'[Evolution](https://doc.ubuntu-fr.org/evolution "evolution") |
| Files (**Fichiers**) | Permet à [Nautilus](https://doc.ubuntu-fr.org/nautilus "nautilus") (GNOME) d'afficher des fichiers sur le bureau (inutile avec Unity) |  |
| GNOME Login Sound | Son joué après la connexion d'un utilisateur |  |
| GNOME Settings Daemon (**Service de paramètres GNOME**) | Prend en compte les réglages dans GNOME (thèmes, icônes, etc…) | Recommandé pour tous |
| GPG Password Agent (**Agent de mot de passe GPG**) | [Trousseau de clés GNOME : agent PGP](https://doc.ubuntu-fr.org/gnupg "gnupg") | Inutile si vous n'utilisez pas de clés GPG pour signer ou chiffrer des données |
| GSettings Data Conversion (**Conversion des données GSettings**) | Permet de convertir les anciens fichiers de configuration gnome |  |
| Mount Helper (**Assistant de montage**) | Après avoir branché un périphérique USB l'ouvre automatiquement (sinon vous devrez l'ouvrir vous même en cliquant sur le disque externe qui apparaît dans Nautilus). |  |
| Network (**Réseau**) | Gestion des interfaces réseaux (Wifi, ethernet, etc..) |  |
| NVDIA X Server Settings | pour les cartes graphiques [Nvidia](https://doc.ubuntu-fr.org/nvidia "nvidia") |  |
| Onboard | [OnBoard](https://doc.ubuntu-fr.org/onboard "onboard") est un clavier virtuel |  |
| Orca Screen Reader (**Orca screen reader**) | [Orca](https://doc.ubuntu-fr.org/orca "orca") permet aux utilisateurs non/mal-voyants d'utiliser Ubuntu | Désactivable si vous n'avez pas besoin des fonctionnalités d'accessibilité pour la vocalisation ou le braille |
| Personal File Sharing (**Partage de fichiers personnels**) | [Partage](https://doc.ubuntu-fr.org/partage "partage") de fichiers personnels en réseau |  |
| PolicyKit Authentication Agent | Permet aux applications de vous demander le mot de passe de l'administrateur si besoin |  |
| Power Manager | Gère la mise en veille du PC |  |
| Print Queue Applet |  |  |
| PulseAudio Sound System (**Système de son PulseAudio**) | pour avoir du [son](https://doc.ubuntu-fr.org/audio "audio") |  |
| Remote Desktop (**Partage de bureau**) | Permet de prendre le contrôle à distance au PC |  |
| Screensaver (**Économiseur d'écran**) | Effet dégradé progressif de la luminosité puis affichage de l'écran de veille |  |
| Secret Storage Service (**Service de stockage secret**) | [Trousseau de clés GNOME : service secret](https://doc.ubuntu-fr.org/gnupg "gnupg") |  |
| SSH Key Agent (**Agent de clés SSH**) | Agent GNOME qui charge vos clés [SSH](https://fr.wikipedia.org/wiki/SSH "https://fr.wikipedia.org/wiki/SSH") pour permettre aux applications l'accès à ces clés | Désactivable si vous n'utilisez pas de clés SSH |
| Update Notifier (**Notificateur de mises à jour**) | Vérifie automatiquement la disponibilité de mises à jour |  |
| User folders update |  |  |
| Visual Assistance |  |  |
| Volume Control |  |  |
| [Zeitgeist](https://doc.ubuntu-fr.org/zeitgeist "zeitgeist") (**Zeitgeist Datahub**) | Enregistre dans un journal les activités de l'utilisateur et les événements de Gnome |  |

Sources : [ici](https://askubuntu.com/questions/11415/which-startup-applications-can-i-safely-turn-off "https://askubuntu.com/questions/11415/which-startup-applications-can-i-safely-turn-off") et [là](http://gnomeshell.wordpress.com/2011/08/28/manage-the-startup-applications/ "http://gnomeshell.wordpress.com/2011/08/28/manage-the-startup-applications/").
