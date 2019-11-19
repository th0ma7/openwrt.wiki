EN COUR DE RÉDACTION

Par défaut OpenWRT utilise `dnsmasq` pour le service de base et de redirection.  Pour des raisons de performance, de risques de piratage, de fiabilité ou autres il peut parfois s'avérer intéressant d'utiliser un résolveur récursif tel que `unbound`.

Info DNS:
* https://www.opendns.com/
* https://blog.cloudflare.com/dns-resolver-1-1-1-1/
* https://www.lifewire.com/free-and-public-dns-servers-2626062

Références:
* https://openwrt.org/docs/guide-user/services/dns/unbound
* https://forum.openwrt.org/t/quad9-dns-encryption/9420/14
* https://forums.torguard.net/index.php?/topic/1426-lede-openwrt-proper-setup-for-new-native-unbound-dns-over-tls-feature-starting-with-unbound-171/

# Installation de `unbound`
Installer `unbound`:
```
root@openwrt:~# opkg update
root@openwrt:~# opkg install unbound-daemon unbound-control luci-app-unbound luci-i18n-unbound-fr ca-bundle
```
Si besoin de désinstaller:
```
root@th0ma7-router:~# opkg remove luci-i18n-unbound-fr luci-app-unbound unbound-control unbound-daemon unbound-daemon-heavy libunbound-heavy libevent2-pthreads7 libevent2-7 libevent2-core7 
```
Installer la vesrion complète de `odhcpd`:
```
root@openwrt:~# opkg remove odhcpd-ipv6only
root@openwrt:~# opkg install odhcpd
```
Retirer `dnsmasq`:
```
root@openwrt:~# opkg remove dnsmasq
```
Mettre en place les configurations de base:
```
PROPOSÉ:
uci set unbound.@unbound[0].dhcp4_slaac6='1'
uci set unbound.@unbound[0].resource='small'
uci set unbound.@unbound[0].unbound_control='1'
uci set unbound.@unbound[0].enabled='1'
uci set unbound.@unbound[0].protocol='ip4_only'
NOUVEAU:
uci set unbound.@unbound[0].luci_expanded='1'
uci set unbound.@unbound[0].extended_luci='1'
```
Ajouter une zone forward^!^:
```
forward-zone:
  name: "."
  forward-addr: 9.9.9.9@853        # quad9.net 
  forward-addr: 146.185.167.43@853 # securedns.eu Europe
  forward-addr: 89.233.43.71@853   # unicast.censurfridns.dk Europe
  forward-ssl-upstream: yes
```