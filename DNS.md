EN COUR DE RÉDACTION

Par défaut OpenWRT utilise `dnsmasq` pour le service de base et de redirection.  Pour des raisons de performance, de risques de piratage, de fiabilité ou autres il peut parfois s'avérer intéressant d'utiliser un résolveur récursif tel que `unbound`.

La solution proposé consiste à configurer `unbound` de sorte que:
1. Écouter aux requêtes sur le port 5453 plutôt que 53
2. Rediriger les requêtes en mode TLS vers les serveurs DNS de notre choix (ex: quad9.net)

Ensuite il s'agit d'ajuster `dnsmasq` afin de:
1. Résoudre les adresses locales à notre réseau directement
2. Faire pointer vers `unbound` pour les requêtes externes

Options de services DNS:
* https://www.opendns.com/
* https://blog.cloudflare.com/dns-resolver-1-1-1-1/
* https://www.lifewire.com/free-and-public-dns-servers-2626062

# `unbound`
Installer `unbound`:
```
root@openwrt:~# opkg update
root@openwrt:~# opkg install unbound-daemon unbound-control luci-app-unbound luci-i18n-unbound-fr ca-bundle
```
_Si besoin de désinstaller (19.07):_
```
root@th0ma7-router:~# opkg remove luci-i18n-unbound-fr luci-app-unbound unbound-control unbound-daemon unbound-daemon-heavy libunbound-heavy libevent2-pthreads7 libevent2-7 libevent2-core7 ca-bundle
```
Installer la vesrion complète de `odhcpd`:
```
root@openwrt:~# opkg remove odhcpd-ipv6only
root@openwrt:~# opkg install odhcpd
```
Configurer `unbound` adin d'écouter aux requêtes sur le port 5353:
```
uci set unbound.@unbound[0].listen_port='5453'
```
Ajouter et activer une nouvelle zone "forward":
```
uci add unbound zone
uci set unbound.@zone[-1].enabled='1'
uci set unbound.@zone[-1].fallback='1'
uci set unbound.@zone[-1].resolv_conf='1'
uci set unbound.@zone[-1].zone_type='forward_zone'
uci set unbound.@zone[-1].tls_upstream='1'
uci set unbound.@zone[-1].zone_name='.'
uci add_list unbound.@zone[-1].zone_name='arpa.'
uci add_list unbound.@zone[-1].zone_name='in-addr.arpa.'
uci add_list unbound.@zone[-1].zone_name='ip6.arpa.'
```
Intégrer les serveurs primaires/secondaires IPv6 et IPv4 de quad9.net:
```
uci set unbound.@zone[-1].server='2620:fe::fe@853'
uci add_list unbound.@zone[-1].server='9.9.9.9@853'
uci add_list unbound.@zone[-1].server='2620:fe::9@853'
uci add_list unbound.@zone[-1].server='149.112.112.112@853'
```
OPTIONNEL: Il est possible d'en ajouter d'autres si désiré (ex: cloudflare-dns.com):
```
uci add_list unbound.@zone[-1].server='2606:4700:4700::1111@853'
uci add_list unbound.@zone[-1].server='1.1.1.1@853'
uci add_list unbound.@zone[-1].server='2606:4700:4700::1001@853'
uci add_list unbound.@zone[-1].server='1.0.0.1@853'
```
Valider les changements:
```
uci changes unbound
```
Activer et redémarrer le service
```
root@openwrt:~# /etc/init.d/unbound enable
root@openwrt:~# /etc/init.d/unbound start
```
Tester la résolution DNS à partir d'un client:
```
$ dig @192.168.80.1 -p5453 -t A +noall +answer www.google.com
;; connection timed out; no servers could be reached
```
Crash de unbound:
* https://github.com/openwrt/packages/issues/8364
```
Instance unbound::unbound s in a crash loop 6 crashes, 0 seconds since last crash
```

Options `uci` de `unbound`:
* https://github.com/openwrt/packages/blob/openwrt-19.07/net/unbound/files/README.md

Références:
* https://openwrt.org/docs/guide-user/services/dns/unbound
* https://medium.com/@rahlquist/dns-over-tls-with-serialized-queries-from-dnsmasq-passed-to-unbound-on-openwrt-18-6-02-e7c5cc80e008

# `stubby`
Installer `stubby`:
```
# root@openwrt:~# opkg install stubby
```
Permettre au réseau local d'accéder au service DNS:
```
uci add_list stubby.global.listen_address='192.168.80.1@5453'
```
Valider et appliquer les changements
```
uci changes stubby
uci commit
```
Redémarrer le service pour que les changements prennent effet:
```
root@th0ma7-router:/etc/config# /etc/init.d/stubby restart
```
Tester la résolution DNS à partir d'un client:
```
$ dig @192.168.80.1 -p5453 -t A +noall +answer www.google.com
www.google.com.		186	IN	A	172.217.13.132
```

Références:
https://github.com/openwrt/packages/blob/master/net/stubby/files/README.md

# `dnsmasq`
Ajuster `dnsmasq` afin de:
1. Résoudre les adresses locales à notre réseau directement
2. Faire pointer vers `unbound` pour les requêtes externes
```
uci set dhcp.@dnsmasq[0].noresolv='1'
uci delete dhcp.@dnsmasq[0].server
uci add_list dhcp.@dnsmasq[0].server='127.0.0.1#5453'
```
Valider et appliquer les changements:
```
uci changes dhcp
uci commit dhcp
```
Redémarrer le service `dnsmqsq` afin de prendre en charge les chagements:
```
root@openwrt:~# /etc/init.d/dnsmasq restart
udhcpc: started, v1.30.1
udhcpc: sending discover
udhcpc: no lease, failing
udhcpc: started, v1.30.1
udhcpc: sending discover
udhcpc: no lease, failing
```

Références:
* https://openwrt.org/docs/guide-user/base-system/dhcp_configuration
