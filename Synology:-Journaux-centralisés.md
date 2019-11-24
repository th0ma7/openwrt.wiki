Accéder au `Centre des paquets`:
<br><img src="https://github.com/th0ma7/synology/blob/master/images/synology-packagecenter-icon.png" width="80">

Installer l'application `Centre des Journaux`:

Créer une règle de réception des journaux:
<br><img src="https://github.com/th0ma7/openwrt/blob/master/images/synology-CentreDesJournaux-R%C3%A9ceptionDesJournaux.png" width="600">

Configurer nos OpenWRT afin d'acheminer les journaux vers le serveur Synology:
```
aaa
```

Créer une règle de pare-feu afin de permettre l'acheminement des journaux sur le `LAN`:
```
aaa
```

Résultat final:
<br><img src="https://github.com/th0ma7/openwrt/blob/master/images/synology-CentreDesJournaux-VueEnsemble.png" width="600">