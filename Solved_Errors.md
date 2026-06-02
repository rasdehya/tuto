 List of Errors and the way i have fixed them
==============================================
### Une croix a la place du curseur au demarrage
    xfwm4 --replace


### rSync : error (code 12)

    bash: ligne 1: rsync: commande introuvable
    rsync: connection unexpectedly closed (0 bytes received so far) [sender]
    rsync error: error in rsync protocol data stream (code 12) at io.c(231) [sender=3.2.7]

> I simply had no rSync installed on the server side.
> So the fix was as simple as :

    apt install rsync

### Attention : les droits du répertoire personnel « ~/.gnupg » ne sont pas sûrs

chmod 0600 /root/.gnupg

