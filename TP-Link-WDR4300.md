# TP-Link WDR4300

Je possède entre autre un TL-WDR4300-v1.3 dont je suis plutôt satisfait. Il me sert de routeur principal à titre de point d'entrée sur mon réseau. La procédure qui suit présume que le routeur a déjà été imagé avec OpenWRT et que l'on désire appliquer une mise à jour.

# Documentations
* [OpenWRT Quick Start Guide](https://openwrt.org/docs/guide-quick-start/start)
* [OpenWRT Wiki TP-Link WDR4300](https://openwrt.org/toh/tp-link/tl-wdr4300)
* [TP-Link Site Officiel](https://www.tp-link.com/fr-ca/home-networking/wifi-router/tl-wdr4300)

# Images disponibles

Pour les intéressés voici les différentes images disponibles pour ce modèle de routeur. Personnellement je recommande à plus récente version OpenWRT:

Version [OpenWRT 18.06.5](https://downloads.openwrt.org/releases/18.06.0/targets/ar71xx/generic/):
* [openwrt-18.06.5-ar71xx-generic-tl-wdr4300-v1-squashfs-factory.bin](https://downloads.openwrt.org/releases/18.06.5/targets/ar71xx/generic/openwrt-18.06.5-ar71xx-generic-tl-wdr4300-v1-squashfs-factory.bin)
* [openwrt-18.06.5-ar71xx-generic-tl-wdr4300-v1-squashfs-sysupgrade.bin](https://downloads.openwrt.org/releases/18.06.5/targets/ar71xx/generic/openwrt-18.06.5-ar71xx-generic-tl-wdr4300-v1-squashfs-sysupgrade.bin)
* [sha256sums](https://downloads.openwrt.org/releases/18.06.5/targets/ar71xx/generic/sha256sums)

# Mise à jour
Se connecter au routeur via SSH:
`whoami@localhost:~$ ssh root@router`

Télécharger et vérifier l’image. Personnellement j'ai une forte préférence à utiliser la plus récente version officielle:
```
root@openwrt:~# cd /tmp
root@openwrt:~# wget --no-check-certificate https://downloads.openwrt.org/releases/18.06.0/targets/ar71xx/generic/openwrt-18.06.0-ar71xx-generic-tl-wdr4300-v1-squashfs-sysupgrade.bin
root@openwrt:~# wget --no-check-certificate https://downloads.openwrt.org/releases/18.06.0/targets/ar71xx/generic/sha256sums
root@openwrt:~# sha256sum -c sha256sums 2>/dev/null | grep OK
openwrt-18.06.0-ar71xx-generic-tl-wdr4300-v1-squashfs-sysupgrade.bin: OK
```
ATTENTION: À FAIRE SUR RÉSEAU CABLÉ, PAS SUR WIFI!

Lancer le processus de mise à jour - laisser aller le processus même s'il semble demander une confirmation!
```
root@openwrt:~# sysupgrade -v /tmp/openwrt-18.06.0-ar71xx-generic-tl-wdr4300-v1-squashfs-sysupgrade.bin
Image metadata not found
Saving config files...
...
etc/passwd
etc/profile
etc/rc.local
etc/shadow
etc/shells
etc/sysctl.conf
etc/sysctl.d/local.conf
killall: watchdog: no process killed
Sending TERM to remaining processes ... uhttpd luci luci ntpd netifd dnsmasq odhcpd ubusd askfirst dynamic_dns_upd logd rpcd 
Sending KILL to remaining processes ... askfirst 
Switching to ramdisk...
Performing system upgrade...
Unlocking firmware ...

Writing from <stdin> to firmware ...  
Appending jffs2 data from /tmp/sysupgrade.tgz to firmware..
    
Upgrade completed
Rebooting system...
umount: can't unmount /dev/pts: Resource busy
umount: can't unmount /dev: Resource busy
umount: can't unmount /tmp: Resource busy
packet_write_wait: Connection to 192.168.80.1 port 22: Broken pipe
```

Résultat OpenWRT 18.06.5:
```
BusyBox v1.28.4 () built-in shell (ash)

  _______                     ________        __
 |       |.-----.-----.-----.|  |  |  |.----.|  |_
 |   -   ||  _  |  -__|     ||  |  |  ||   _||   _|
 |_______||   __|_____|__|__||________||__|  |____|
          |__| W I R E L E S S   F R E E D O M
 -----------------------------------------------------
 OpenWrt 18.06.5, r7897-9d401013fc
 -----------------------------------------------------
root@openwrt:~# uname -a
Linux openwrt 4.9.198 #0 Tue Nov 5 14:12:18 2019 mips GNU/Linux
```
## Paquets recommandés (Post mise-à-jour)
Je recommande l'installation de quelques paquets optionnels auxquels je fais référence dans les procédures suivantes:
* Configuration initiale: "routeur"
* Bell Fibe WAN PPPoE
* Adresse WAN et DDNS
* Réseau invité (guest)

Dans mon cas j'utilise les outils suivants:
* DDNS & wget pour l'association d'un nom de domaine à mon adresse WAN dynamique
* SQM afin de limiter la bande passante sur mon réseau guest et le bufferboat sur le réseau WAN.
* bandwidthd afin de faire la surveillance du traffic réseau pour chacun des périphériques - N'EST PLUS DISPONIBLE AVEC 18.06
*  UPNP pour certaines applications de streaming et jeux

Suivant la mise à jour la configuration a été conservée cependant je dois donc réinstaller ces outils:
```
root@openwrt:~# opkg update
root@openwrt:~# opkg install wget ddns-scripts luci-i18n-ddns-fr sqm-scripts luci-app-sqm bandwidthd miniupnpd luci-app-upnp luci-i18n-upnp-fr
```

Ensuite j'efface les fichiers de configuration proposés par défaut (`/etc/config/*-opkg`):
```
root@openwrt:~# rm -f /etc/config/ddns-opkg /etc/config/sqm-opkg /etc/config/upnpd-opkg /etc/config/bandwidthd-opkg
```

Remise en place de la résolution native DNS (essentiellement pour DDNS):
```
root@openwrt:~# ls -la /etc/resolv.conf
lrwxrwxrwx    1 root     root       16 Feb  2  2016 /etc/resolv.conf -> /tmp/resolv.conf
root@openwrt:~# rm /etc/resolv.conf
root@openwrt:~# ln -nsf /tmp/resolv.conf.auto /etc/resolv.conf
root@openwrt:~# ls -la /etc/resolv.conf
lrwxrwxrwx    1 root     root       16 Feb  2  2016 /etc/resolv.conf -> /tmp/resolv.conf.auto
```
Je redémarre ensuite afin de confirmer que tous les services s'initient adéquatement à l'amorce du système:
```
root@openwrt:~# reboot
```

### LUCI en mode SSL et langue Française

L'interface d'administration graphique Luci n'est pas installé par défaut en français ni avec le soutien SSL.  Installer les paquets suivants:
```
root@openwrt:~# opkg update
root@openwrt:~# opkg install luci-ssl luci-i18n-base-fr
root@openwrt:~# /etc/init.d/uhttpd enable
root@openwrt:~# /etc/init.d/uhttpd start
```

Référence: http://wiki.openwrt.org/doc/howto/luci.essentials

# WIFI à 40MHz (300Mbps)
Il est possible sur plusieurs routeur d'optimiser la puissance du signal wifi 802.11n à 40MHz (300Mbps). Cependant par défaut OpenWRT ajuste le mode à 20MHz avec une vitesse maximale théorique de 130Mbps:
```
root@openwrt:~# ubus call network.wireless status | grep htmode
                        "htmode": "HT20",
                        "htmode": "HT20",
```
On valide que notre routeur permet le mode à 40MHz sur chaque bande:
```
root@openwrt:~# iw phy phy0 info
Wiphy phy0
        Band 1:
                Capabilities: 0x11ef
                        HT20/HT40

root@th0ma7-router:~# iw phy phy1 info
Wiphy phy1
        Band 2:
                Capabilities: 0x11ef
                        HT20/HT40
```
On augmente cette valeur à 40MHz avec un débit théorique à 300Mbps:
```
root@openwrt:~# uci set wireless.radio0.htmode=HT40
root@openwrt:~# uci set wireless.radio1.htmode=HT40
root@openwrt:~# uci changes wireless
root@openwrt:~# uci commit
```
On redémarre:
```
root@openwrt:~# reboot
```
On valide que le mode à 40MHz est bien actif suivant le redémarrage:
```
root@openwrt:~# ubus call network.wireless status | grep htmode
                        "htmode": "HT40"
                        "htmode": "HT40"
```
Référence: https://wiki.openwrt.org/doc/uci/wireless#mhz_channel_width_up_to_300_mbps_for_80211n_devices_only