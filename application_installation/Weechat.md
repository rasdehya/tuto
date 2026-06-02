# Installation

### Install package
     apt update
     apt install weechat

### Create a user for running WeeChat:

### Enable the new service:

    systemctl enable weechat.service


### Create directories to hold the certificate and scripts:

    mkdir -p ~/.config/weechat/ssl ~/.config/weechat/python

### Add certificates
    openssl req -x509 -new -newkey rsa:4096 -sha256 -days 1096 -nodes -out libera.pem -keyout libera.pem
    openssl req -x509 -new -newkey rsa:4096 -sha256 -days 1096 -nodes -out relay.pem -keyout relay.pem

    mv relay.pem ~/.config/weechat/ssl
    mv libera.pem ~/.config/weechat/ssl


# Configure WeeChat


### Enter the following commands to enable and configure SSL:
```
/server add libera irc.libera.chat/6697
/set irc.server.libera.ssl on
/set irc.server.libera.autoconnect on
/set irc.server.libera.autojoin "#weechat"


/set irc.server.libera.sasl_mechanism plain
/set irc.server.libera.sasl_username rasdehya
/set irc.server.libera.sasl_password EasypassIRC2024,
```

### Configure Username, Nicknames and default messages:

```
/set irc.server.libera.realname ""
/set irc.server.libera.username "rasdehya"
/set irc.server.libera.nicks "rasdehya,rasdehya_,rasdehya__"
/set irc.server.libera.msg_part "Parted"
/set irc.server.libera.msg_quit "Goodbye!"
```

### To control which messages you see in the chat, you can add filters.
```
/set irc.look.smart_filter on
/filter add irc_smart * irc_smart_filter *
```
### Add mouse support
```
/mouse enable
```
# Connect through a remote interface

### Set up the relay on the server side


/set irc.server.libera-proxy.ssl on

/server add libera-proxy 192.168.1.2/9000
/set irc.server.libera-proxy.sasl_mechanism plain
/set irc.server.libera-proxy.sasl_username rasdehya
/set irc.server.libera-proxy.sasl_password EasypassIRC2024,

### Keep WeeChat running in background

    apt install weechat-headless

### Create a systemd service.
```
cat >>EOF |tee /etc/systemd/system/weechat.service
[Unit]
Description=Weechat Daemon
After=network.target

[Service]
User=weechat
Type=simple
ExecStart=/usr/bin/weechat-headless

[Install]
WantedBy=multi-user.target
EOF
```

### Automatic away if no clients attached to relay
##### Save the script at https://weechat.org/scripts/source/detach_away.py.html/ as /home/ircuser/.weechat/python/detach_away.py
```
/script load detach_away.py
```
