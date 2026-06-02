### Transmission-gtk se ferme tout seul 

Error: `*** invalid %N$ use detected ***`

cp -v /usr/share/applications/transmission-gtk.desktop $HOME/.local/share/applications
sed -i 's/Exec=transmission-gtk/Exec=LANG=C transmission-gtk/'
