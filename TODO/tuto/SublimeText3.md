# **Installation et configuration de Sublime Text 3**

<!-- MarkdownTOC -->

- [**Installation sur un systeme Linux Debian**](#installation-sur-un-systeme-linux-debian)
- [**Trucs et Astuces**](#trucs-et-astuces)
    - [Connaitre toutes les commandes et actions faites dans sublime texte](#connaitre-toutes-les-commandes-et-actions-faites-dans-sublime-texte)
    - [Envoyer des commandes SublimeTexte depuis le terminal](#envoyer-des-commandes-sublimetexte-depuis-le-terminal)
    - [Installing Package Control from command line:](#installing-package-control-from-command-line)
    - [Installing packages from command line:](#installing-packages-from-command-line)

<!-- /MarkdownTOC -->





## **Installation sur un systeme Linux Debian**
***

Install the GPG key:

    wget -qO - https://download.sublimetext.com/sublimehq-pub.gpg | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/sublimehq-archive.gpg > /dev/null

Ajouter l'adresse du depot dans un fichier .list

    echo "deb https://download.sublimetext.com/ apt/dev/" | sudo tee /etc/apt/sources.list.d/sublime-text.list
   

Mise a jour des depots et installation de Sublime Text avec la commande `apt` :heart: :beer:

    sudo apt-get update
    sudo apt-get install sublime-text


:error: If this fails ensure apt is set up to work with https sources:

    sudo apt-get install apt-transport-https
    sudo apt-get install sublime-text



:+1: **Tips:** Le script a copier coller.

    wget -qO - https://download.sublimetext.com/sublimehq-pub.gpg | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/sublimehq-archive.gpg > /dev/null
    echo "deb https://download.sublimetext.com/ apt/stable/" | sudo tee /etc/apt/sources.list.d/sublime-text.list
    sudo apt-get update
    sudo apt-get install -y sublime-text
    [ $? != 0 ] && sudo apt-get install -y apt-transport-https && sudo apt-get install -y sublime-text

## **Trucs et Astuces**
***

#### Connaitre toutes les commandes et actions faites dans sublime texte
Ecrire dans la console de sublime texte (Ctrl-Alt-7): 

    sublime.log_commands(True)


> :warning: **Warning:** Do not push the big red button.
Et encore mieux, pourquoi pas Créer un plugin Sublime Text maison pour activer cette fonction de deboguage

#### Envoyer des commandes SublimeTexte depuis le terminal

#### Installing Package Control from command line:
Il existe un tas de commandes, vous les trouverez dans le manuel ici ou ici, ou reprendre l'astuce decrites juste au dessus

    subl --command "log_commands"
    subl --command "install_package_control"

#### Installing packages from command line:

##### Pour le Html, Css et Javascript
subl --command "advanced_install_package {\"packages\": \"Emmet,\"}"
##### Pour Markdown
subl --command "advanced_install_package {\"packages\": \"Markdown Table Creator\"}"
subl --command "advanced_install_package {\"packages\": \"Markdown HTML Preview\"}"
subl --command "advanced_install_package {\"packages\": \"Markdown TOC,Markdown Preview\",}"



