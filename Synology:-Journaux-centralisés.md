# Synology

Accéder au `Centre des paquets`:
<br><img src="https://github.com/th0ma7/synology/blob/master/images/synology-packagecenter-icon.png" width="80">

Installer l'application `Centre des journaux`:
<br><img src="https://github.com/th0ma7/openwrt/blob/master/images/synology-centredepaquets-centredesjournaux.png">

Démarrer l'application:
<br><img src="https://github.com/th0ma7/openwrt/blob/master/images/synology-centredesjournaux-icone.png" width="120">

Dans la section `Réception des journaux` créer une règle de réception des journaux:
<br><img src="https://github.com/th0ma7/openwrt/blob/master/images/synology-centredesjournaux-reception.png">
<br><img src="https://github.com/th0ma7/openwrt/blob/master/images/synology-CentreDesJournaux-R%C3%A9ceptionDesJournaux.png" width="600">

# OpenWRT
Configurer nos OpenWRT afin d'acheminer les journaux vers le serveur Synology:
```
aaa
```

Créer une règle de pare-feu afin de permettre l'acheminement des journaux sur le `LAN`:
```
aaa
```

# Résultat
<br><img src="https://github.com/th0ma7/openwrt/blob/master/images/synology-CentreDesJournaux-VueEnsemble.png" width="600">