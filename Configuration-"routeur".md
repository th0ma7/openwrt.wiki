La configuration proposée qui suit a pour but de mettre en place quelques configurations de base sur votre routeur OpenWRT.

# Nom de machine (`hostname`)
La première modification que j'effectue est d'assigner un nom au périphérique:
```
root@openwrt:~# uci set system.@system[0].hostname=th0ma7-router
root@openwrt:~# uci commit system
```
Il est possible de forcer la prise en charge immédiate du nouveau nom d'hôte sans redémarrer:
```
root@openwrt:~# echo $(uci get system.@system[0].hostname) > /proc/sys/kernel/hostname
root@th0ma7-router:~#
```

# Fuseau horaire (timezone `TZ`)
Une des premières étapes de configuration que j'effectue sur tous mes systèmes est d'ajuster la date et l'heure et de m'assurer que ceux-ci demeurent exacts. Cela permet par la suite de confirmer certains attributs via l'heure affichée dans les journaux (logs) ou encore l'heure de modification de fichiers.

Pour changer le fuseau horaire pour America/Montreal :
```
root@openwrt:~# uci set system.@system[0].zonename='America/Montreal'
root@openwrt:~# uci set system.@system[0].timezone='EST5EDT,M3.2.0,M11.1.0'
root@openwrt:~# uci changes system
root@openwrt:~# uci commit system
root@openwrt:~# /etc/init.d/system restart
```
La liste des fuseaux est disponible ici: https://oldwiki.archive.openwrt.org/doc/uci/system#time_zones

# Serveur NTP et Synchronisation de l'heure
Par défaut OpenWRT est pré-configuré afin de synchroniser son heure via les serveurs:
* 0.openwrt.pool.ntp.org
* 1.openwrt.pool.ntp.org
* 2.openwrt.pool.ntp.org
* 3.openwrt.pool.ntp.org

Aucune configuration n'est nécessaire pour conserver l'heure à jour. Par contre on peut utiliser notre routeur afin de synchroniser l'heure des périphériques au sein de notre LAN. Pour se faire il ne suffit que d'activer la configuration serveur et de réinitialiser le démon ntpd:
```
root@openwrt:~# uci set system.ntp.enable_server='1'
root@openwrt:~# uci changes system
root@openwrt:~# uci commit
root@openwrt:~# /etc/init.d/sysntpd restart
```
Référence: https://openwrt.org/docs/guide-user/advanced/ntp_configuration

# Plage IP par défaut
Il est une mauvaise habitude de conserver la plage IP par défaut. Celle-ci permet souvent de déterminer quelle distribution ou modèle de routeur il est question simplement via sa plage réseau utilisée. Par conséquent je change systématiquement la plage réseau du LAN via:
```
root@openwrt:~# uci set network.lan.ipaddr='192.168.80.1'
root@openwrt:~# uci set network.lan.broadcast='192.168.80.255'
root@openwrt:~# uci changes network
root@openwrt:~# uci commit
```
Redémarrer le réseau (si câblé) sinon reboot (si WIFI):
```
root@openwrt:~# /etc/init.d/network restart
```

# Plage DHCP par défaut
J'utilise le démon DHCP pour la quasi totalité des périphériques sur mon réseau LAN. Cependant j'aime bien spécifier et limiter la plage IP sur laquelle les périphériques seront situés logiquement.

Je change donc la plage DHCP du réseau LAN afin qu'elle débute à 100 et se termine à 149 (limite de 30 adresses).
```
root@openwrt:~# uci set dhcp.lan.start='100'
root@openwrt:~# uci set dhcp.lan.limit='30'
```
**OPTIONNEL:** J'assigne la passerelle par défaut (gateway) associée à l'adresse de mon routeur (192.168.80.1):
```
root@openwrt:~# uci set dhcp.lan.dhcp_option='3,192.168.80.1'
```
**OPTIONNEL:** J'ajoute mon routeur à titre de DNS primaire ainsi que les DNS de google à titre de résolution secondaire:
```
root@openwrt:~# uci add_list dhcp.lan.dhcp_option='6,192.168.80.1,8.8.8.8,8.8.4.4'
```
J'applique les changements de configuration:
```
root@openwrt:~# uci changes dhcp.lan
root@openwrt:~# uci commit
```
Je redémarre ensuite le démon DHCP en réinitialisant les baux existants:
```
root@openwrt:~# /etc/init.d/dnsmasq stop
root@openwrt:~# > /tmp/dhcp.leases
root@openwrt:~# /etc/init.d/dnsmasq start
```

Sur mon client Linux il est ensuite possible de valider le résultat:
```
whoami@localhost:~$ nmcli device show | grep IP4
IP4.PASSERELLE:                         192.168.80.1
IP4.DNS[1]:                             192.168.80.1
IP4.DNS[2]:                             8.8.8.8
IP4.DNS[3]:                             8.8.4.4
```
Référence: https://openwrt.org/docs/guide-user/base-system/dhcp

# WIFI
Le réseau sans fil est désactivé par défaut. Il est donc primordial d'ajuster certains paramètre avant de l'activer.

Afin que notre périphérique respecte les normes locales il est nécessaire d'ajuster la zone géographique par défaut (exemple: CA=Canada):
```
root@openwrt:~# uci set wireless.radio0.country=CA
root@openwrt:~# uci set wireless.radio1.country=CA
```
Voir la liste des codes: https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2#Decoding_table

Changer le nom des réseaux 2.4Ghz et 5Ghz (exemple: th0ma7):
```
root@openwrt:~# uci set wireless.@wifi-iface[0].ssid='th0ma7'
root@openwrt:~# uci set wireless.@wifi-iface[1].ssid='th0ma7'
```

D'avis de certains il est préférable d'utiliser des noms différents afin de distinguer le 2.4Ghz du 5Ghz. Cependant les nouveaux périphériques tenteront automatiquement d'utiliser celui qui obtiendra la meilleure performance basé sur plusieurs critères dont notamment la puissance du signal.

Activer l’encryption et définir le mot de passe par défaut:
```
root@openwrt:~# uci set wireless.@wifi-iface[0].encryption='psk2'
root@openwrt:~# uci set wireless.@wifi-iface[0].key='********'
root@openwrt:~# uci set wireless.@wifi-iface[1].encryption='psk2'
root@openwrt:~# uci set wireless.@wifi-iface[1].key='********'
```

Activer les interfaces WIFI:
```
root@openwrt:~# uci set wireless.radio0.disabled=0
root@openwrt:~# uci set wireless.radio1.disabled=0
```
Appliquer les changements:
```
root@openwrt:~# uci changes wireless
root@openwrt:~# uci commit wireless
```
Démarrer les réseaux WIFI (wlan0/wlan1):
```
root@openwrt:~# wifi
```
Référence: https://wiki.openwrt.org/doc/uci/wireless

# Utilisation de la bande passante (`bandwidthd`)
Le logiciel `bandwidthd` permet d'obtenir un sommaire de l'utilisation de notre bande passante telle qu'utilisée par chacun des périphérique sur notre réseau.

On installe bandwidthd:
```
root@openwrt:~# opkg install bandwidthd
```
Par défaut `bandwidthd` fait l'analyse des paquets uniquement sur l'interface br-lan. Puisque j'utilise un adressage IP différent que celui par défaut je dois changer la plage sous-réseau à surveiller:
```
root@openwrt:~# uci set bandwidthd.@bandwidthd[0].subnets='192.168.80.0/24'
root@openwrt:~# uci commit
```
Puis activer par défaut bandwidthd à l'initialisation du routeur et démarrer le démon:
```
root@openwrt:~# /etc/init.d/bandwidthd enable
root@openwrt:~# /etc/init.d/bandwidthd start
```
Le résultat est disponible en temps réel à l'adresse de notre routeur tel que http://192.168.80.1/bandwidthd/

# UPnP
L'abbréviation UPnP signifie “Universal Plug and Play”. L'utilisation de l'UPnP permet aux application d'effectuer la redirection de port via votre routeur automatiquement, vous sauvant du trouble de faire une configuration manuelle.
```
root@openwrt:~# opkg update
root@openwrt:~# opkg install miniupnpd luci-app-upnp luci-i18n-upnp-fr
root@openwrt:~# /etc/init.d/miniupnpd enable
root@openwrt:~# /etc/init.d/miniupnpd start
root@openwrt:~# /etc/init.d/firewall restart
```
La configuration par défaut d'OpenWRT|LEDE active le protocole UPnP uniquement sur votre interface LAN. Ainsi si vous faites confiance à l'ensemble des périphériques de votre réseau l'utilisation de l'UPnP est en soi sécuritaire. À noter que la configuration initiale est changée avec la version LEDE 17.01.3 et le secure_mode est actif par défaut. Il est requis d'activer les services via l'interface ou en ligne de commande:
```
root@openwrt:~# uci set upnpd.config.enabled=1
root@openwrt:~# uci commit
```
La configuration finale par défaut:
```
root@openwrt:~# uci show upnpd.config
upnpd.config=upnpd
upnpd.config.download='1024'
upnpd.config.upload='512'
upnpd.config.internal_iface='lan'
upnpd.config.port='5000'
upnpd.config.upnp_lease_file='/var/upnp.leases'
upnpd.config.uuid='xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx'
upnpd.config.enabled='1'
```

Références:
* http://www.note.id.lv/2013/12/enable-upnp-on-openwrt.html
* https://wiki.openwrt.org/doc/howto/upnp
* https://www.howtogeek.com/122487/htg-explains-is-upnp-a-security-risk/

# Journaux à distance
Il peut s'avérer intéressant d'agglomérer les journaux (`logs`) en un lieu unique.  Ce qui suit permet de distribuer vers une destination l'ensemble des journaux de votre routeur principal.

Configure le service de journal vers la destionation voulue (`192.168.80.10:514` en `UDP`)
```
root@openwrt:~# uci set system.@system[0].log_ip='192.168.80.10'
root@openwrt:~# uci set system.@system[0].log_port='514'
root@openwrt:~# uci set system.@system[0].log_proto='udp'
root@openwrt:~# uci changes system
root@openwrt:~# uci commit system
root@openwrt:~# /etc/init.d/system restart
```

Créer une règle de pare-feu afin de permettre aux journaux d'être distribués sur le LAN:
```
root@openwrt:~# uci add firewall rule
root@openwrt:~# uci set firewall.@rule[-1].name='ACCEPT-LOG-DEVICE-LAN'
root@openwrt:~# uci set firewall.@rule[-1].dest='lan'
root@openwrt:~# uci set firewall.@rule[-1].dest_port='514'
root@openwrt:~# uci set firewall.@rule[-1].target='ACCEPT'
root@openwrt:~# uci set firewall.@rule[-1].proto='udp'
root@openwrt:~# uci set firewall.@rule[-1].enabled='1'
root@openwrt:~# uci changes firewall
root@openwrt:~# uci commit
root@openwrt:~# /etc/init.d/firewall restart
```

Redémarrer le serveur de journaux:
```
root@openwrt:~# /etc/init.d/log restart
```
Le suivi de l'état des journaux locaux avec `logread -f` devrait afficher ceci:
```
Tue Nov 12 23:19:00 2019 daemon.info logread[3909]: Logread connected to 192.168.80.10:514
```