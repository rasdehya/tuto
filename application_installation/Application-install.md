# POST INSTALLATION ON DEBIAN

# Applications for Command Line Interface

## System utilities
    apt install -y tmux vim nano git curl wget btop
    apt install -y sqlite3
    apt install -y apt-transport-https software-properties-common lsb-release
    apt install -y gpg dirmngr ca-certificates
---
## Disk encryption
    #apt install -y cryptsetup-ssh cryptsetup-suspend 
---
## Bluetooth 
    apt install -y blueman bluez-firmware


# Python

    apt install -y python3 pipx ipython
## Pipx bug
`pipx` create a `/home/$USER/~/.local/share` folder inside your home, instead of using `~/.local/share`. Export an environment variable in your `.profile` or `.bashrc` 

    echo export PIPX_HOME=~/.local/share/pipx >> .profile

## NodeJS
    cd ~ && git clone https://github.com/nvm-sh/nvm.git .nvm && cd .nvm
```
    cat << EOF ~/.profile
    export NVM_DIR="$HOME/.nvm"
    [ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"  # This loads nvm
    [ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion"  # This loads nvm bash_completion

    EOF
```

    nvm install node npm


# Desktop Environment

## A very minimalistic Xfce
    apt install -y libxfce4ui-utils thunar xfce4-appfinder xfce4-panel xfce4-session xfce4-settings xfce4-terminal xfconf xfdesktop4 xfwm4
### Monitor ALL xfce4-settings in terminal
    pip install --user watch-xfce-xfconf                                # It gives a complete xfconf-query command
### Extend Thunar capabilities with python
    apt install thunarx-python
    pipx install thunar-plugins
---
## Start without lightdm
    apt install -y xinit
---
## Some nice icons
    apt install paper-icon-theme moka-icon-theme papirus-icon-theme
---
## Qt adwaita support
    sudo apt install qt5ct adwaita-qt
    echo export QT_QPA_PLATFORMTHEME=qt5ct | tee -a /etc/bash.bashrc

## NetworkManager and openvn:
    apt install -y network-manager-openvpn network-manager-gnome network-manager-openvpn-gnome
---
## Virtualization
    apt-get install -y virtinst libvirt-daemon-system qemu-system-x86
---
## Systemd logs
    apt install gnome-logs
---
## Backup Time Machine
    apt install -y backintime-common timeshift                      
---
## Disk Usage
    apt install -y baobab
---
## Key storage
    apt install -y keepassxc
---
## Firewall
    apt install -y gufw
---
## Messaging
    apt install -y thunderbird-l10n-fr birdtray                         # Birdtray is for thunderbird working in background
    apt install -y hexchat                                      
---
## Multimedia
    apt install -y vlc mplayer 
    apt install -y mixxx clementine
    apt install -y shotwell 
---
## Internet, P2P
    apt install -y deluge
    apt install -y nicotine 
    apt install -y firefox-esr-l10n-fr 
---
## Metadata
    apt install -y metadata-cleaner
---
## Database
    apt install -y sqlitebrowser
---
## Outils de configuration
    apt install -y grub-customizer 
    apt install -y lightdm-gtk-greeter-settings                         # Grub and lightdm GUI configuration tool
    apt install -y dconf-editor                                         # In-app settings

---
## Firefox
### Import the Mozilla APT repository signing key:
    wget -q https://packages.mozilla.org/apt/repo-signing-key.gpg -O-  | tee /etc/apt/trusted.gpg.d/firefox.asc
### Next, add the Mozilla APT repository to your sources list:
    echo "deb [signed-by=//etc/apt/trusted.gpg.d/firefox.asc] https://packages.mozilla.org/apt mozilla main" | tee -a /etc/apt/sources.list.d/mozilla.list > /dev/null
### Install
    # For the latest build aka firefox nightly
    # apt-get update && apt-get install firefox-nightly-l10n-fr
    apt install -y firefox-l10n-frproc

---
## Sublime Text
    wget -qO - https://download.sublimetext.com/sublimehq-pub.gpg | tee /etc/apt/trusted.gpg.d/sublime-text.gpg
    echo "deb https://download.sublimetext.com/ apt/stable/" | tee /etc/apt/sources.list.d/sublime-text.list
    apt install apt-transport-https
    apt update
    apt install sublime-text
---
## PyCharm
    curl -s https://s3.eu-central-1.amazonaws.com/jetbrains-ppa/0xA6E8698A.pub.asc | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/jetbrains-ppa-archive-keyring.gpg > /dev/null
    echo "deb [signed-by=/etc/apt/trusted.gpg.d/jetbrains-ppa-archive-keyring.gpg] http://jetbrains-ppa.s3-website.eu-central-1.amazonaws.com any main" | sudo tee /etc/apt/sources.list.d/jetbrains-ppa.list > /dev/null
    apt update
    apt install -y pycharm-community

## OBS Studio
    gpg --no-default-keyring --keyring /etc/apt/trusted.gpg.d/deb-multimedia.gpg --keyserver keyserver.ubuntu.com --recv-keys 5C808C2B65558117
    echo "deb [signed-by=/etc/apt/trusted.gpg.d/deb-multimedia.gpg] https://www.deb-multimedia.org $(lsb_release -sc) main non-free" | tee /etc/apt/sources.list.d/deb-multimedia.list
### Creating a Pinning Configuration File
```
cat << EOF |tee /etc/apt/preferences.d/deb-multimedia-pin
Package: obs-studio obs-plugins libobs0
Pin: origin www.deb-multimedia.org
Pin-Priority: 900

Package: *
Pin: origin www.deb-multimedia.org
Pin-Priority: 1
EOF
```
    apt update
    apt install -y obs-studio

---
## Albert. Spotlight on steroid
    echo 'deb http://download.opensuse.org/repositories/home:/manuelschneid3r/Debian_Testing/ /' | tee /etc/apt/sources.list.d/home:manuelschneid3r.list
    curl -fsSL https://download.opensuse.org/repositories/home:manuelschneid3r/Debian_Testing/Release.key | gpg --dearmor | tee /etc/apt/trusted.gpg.d/home_manuelschneid3r.gpg > /dev/null
    apt update
    apt install albert
    
