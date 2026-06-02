## Xfconf
xfconf-query  -c xfwm4 -l
xfconf-query  -c xfwm4 -vm

xfconf-query  -c xsettings -p /Net/ThemeName -s Adwaita-dark
xfconf-query  -c xfwm4 -p /general/theme -s Default-empty

## Thunar
##### Thunar custom actions
touch %d/ NewFile 