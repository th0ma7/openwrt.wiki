L'idée ici est d'être en mesure de créer une image maison "sur-mesure".  Ensuite il nous est alors possible de créer ou modifier des paquets à la pièce pour nos besoins.

# Compiler une image spécifique
* https://openwrt.org/docs/guide-developer/quickstart-build-images

Extraire le dépôt git OpenWRT:
```
$ mkdir git-openwrt
$ cd git-openwrt
$ git clone https://github.com/openwrt/openwrt.git
Cloning into 'openwrt'...
remote: Enumerating objects: 1, done.
remote: Counting objects: 100% (1/1), done.
remote: Total 523205 (delta 0), reused 0 (delta 0), pack-reused 523204
Receiving objects: 100% (523205/523205), 181.93 MiB | 6.69 MiB/s, done.
Resolving deltas: 100% (356846/356846), done.
```
Accéder à la branche désirée:
```
$ cd openwrt
$ git branch -a
* master
  remotes/origin/HEAD -> origin/master
  remotes/origin/lede-17.01
  remotes/origin/master
  remotes/origin/openwrt-18.06
  remotes/origin/openwrt-19.07
$ git checkout remotes/origin/openwrt-19.07
```
Mise a jour et installation des flux:
```
$ ./scripts/feeds update -a
$ ./scripts/feeds install -a
```
Configurer OpenWRT:
```
$ make menu_config
```
Sélectionner l'image cible à produire:
```
Target System (...)  --->

┌──────────────────────── Target System ────────────────────────┐
│  Use the arrow keys to navigate this window or press the      │  
│  hotkey of the item you wish to select followed by the <SPACE │  
│  BAR>. Press <?> for additional information about this        │  
│ ┌───────────────────────────────────────────────────────────┐ │  
│ │            ( ) Allwinner A1x/A20/A3x                      │ │  
│ │            ( ) AppliedMicro APM821xx                      │ │  
│ │            ( ) Atheros AR231x/AR5312                      │ │  
│ │            (X) Atheros AR7xxx/AR9xxx                      │ │  
│ │            ( ) Atheros ATH79 (DTS)                        │ │  
│ │            ( ) Broadcom BCM27xx                           │ │  
│ └────────────────┴(+)───────────────────────────────────────┘ │  
├───────────────────────────────────────────────────────────────┤  
│                    <Select>      < Help >                     │  
└───────────────────────────────────────────────────────────────┘  
```
Sélectionner le sous-profil à utiliser:
```
Target Profile (Default Profile (all drivers))  --->

┌─────────────────────── Target Profile ────────────────────────┐
│  Use the arrow keys to navigate this window or press the      │
│  hotkey of the item you wish to select followed by the <SPACE │
│  BAR>. Press <?> for additional information about this        │
│ ┌────^(-)───────────────────────────────────────────────────┐ │
│ │( ) TP-LINK RE450 v1                                       │ │
│ │( ) TP-LINK TL-MR6400 v1                                   │ │
│ │( ) TP-LINK TL-WDR3500 v1                                  │ │
│ │( ) TP-LINK TL-WDR3600 v1                                  │ │
│ │(X) TP-LINK TL-WDR4300 v1                                  │ │
│ │( ) TP-LINK TL-WDR4300 v1 (IL)                             │ │
│ └────┴(+)───────────────────────────────────────────────────┘ │
├───────────────────────────────────────────────────────────────┤
│                    <Select>      < Help >                     │
└───────────────────────────────────────────────────────────────┘

Target Profile (TP-LINK TL-WDR4300 v1)  --->
```
Sauvegarder la configuration puis quitter:
```
< Save >  &  < Exit >
```
Amorcer le processus de compilation:
```
$ make -j `nproc`
```

# Compiler un paquet spécifique:
* https://openwrt.org/docs/guide-developer/single.package
Afin de compiler des paquets spécifiques sélectionner les options:
```
[*] Build the OpenWrt Image Builder
[*]   Include package repositories (NEW)
[*] Build the OpenWrt SDK
[*] Package the OpenWrt-based Toolchain
```
Sélectionner le paquet en particulier à compiler:
```
Network  ---> IP Addresses and Names  --->
<*> stubby................................ stubby - (daemon that uses getdns)
```
Compiler le tout
```
$ make -j`nproc`
```
Installer les outils:
```
make tools/install
make toolchain/install
```
Pour atteindre `stubby` on doit d'abord compiler toutes ses dépendances:

<br>`unbound`:
```
$ make -j1 V=s package/unbound/compile
$ make -j1 V=s package/unbound/check
$ make -j1 V=s package/unbound/install
```
`libidn2`:
```
$ make -j1 V=s package/libidn2/compile
$ make -j1 V=s package/libidn2/check
$ make -j1 V=s package/libidn2/install
```
`getdns`:
```
$ make -j1 V=s package/getdns/compile
$ make -j1 V=s package/getdns/check
$ make -j1 V=s package/getdns/install
```
Compiler le paquet désiré (`stubby`):
```
$ make -j1 V=s package/stubby/compile
$ make -j1 V=s package/stubby/check
$ make -j1 V=s package/stubby/install
$ make package/index
```
Si erreur on peut nettoyer et recommencer:
```
$ make package/getdns/clean
```