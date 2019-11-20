EN COUR DE RÉDACTION

Par défaut OpenWRT utilise `dnsmasq` pour le service de base et de redirection.  Pour des raisons de performance, de risques de piratage, de fiabilité ou autres il peut parfois s'avérer intéressant d'utiliser un résolveur récursif tel que `unbound` ou `stubby`.

Personnellement je recommande d'utiliser `stubby` puisqu'il utilise moins d'espace sur des routeurs dont la capacité de stockage est réduite.  De plus il s'avère que `unbound` crash au démarrage et est passablement plus compliqué à configurer.  En comparaison `stubby` est fort simple d'utilisation et entièrement compatible `uci` afin d'y gérer sa configuration.

La solution proposé consiste à configurer `stubby` de sorte que:unbound
1. Écouter aux requêtes sur le port 5453 plutôt que 53
2. Rediriger les requêtes en mode TLS vers les serveurs DNS de notre choix (ex: quad9.net)

Ensuite il s'agit d'ajuster `dnsmasq` afin de:
1. Résoudre les adresses locales à notre réseau directement
2. Faire pointer `dnsmasq` vers `stubby` pour toutes les autres requêtes

# `stubby`
Par défaut utilise les service DNS de cloudflare-dns.com.  La configuration peut cependant être adaptée pour utiliser quad9.net ou autres:
* https://www.lifewire.com/free-and-public-dns-servers-2626062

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
* https://github.com/openwrt/packages/blob/master/net/stubby/files/README.md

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
Tester la résolution DNS à partir d'un client:
```
$ dig @192.168.80.1 -t A +noall +answer www.google.com
www.google.com.		131	IN	A	172.217.13.100
```

Références:
* https://openwrt.org/docs/guide-user/base-system/dhcp_configuration
