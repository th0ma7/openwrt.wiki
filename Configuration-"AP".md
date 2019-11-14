# Affichage des noms de clients connecté
blablabla à retravailler...

En référence à ma propre réponse ici:
* https://github.com/openwrt/luci/issues/724#issuecomment-553701058

All commands below are to be executed from the Acess Point (AP).  Basically the idea is to ensure your AP are ssh'trusted to your main router where the DHCP server is running so it's possible to `scp` every 15 minutes the dhcp leases file from, assuming all are running OpenWRT.

Create a `ssh` private+public dropbear key:
```
root@openwrt:~# dropbearkey -t rsa -f ~/.ssh/id_dropbear
Generating 2048 bit rsa key, this may take a while...
Public key portion is:
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQCEn1FWEJvF1MamXSDoB82OKDFvVSAVjYdMpRQuXLhqVZR3y9zlQDhIuATe9OxkE81i7vBgFygD5QYJZ2HsauLTkQlGG9BDFLtxMPpNxM6y7XYazgWVssa+VZeUpaBPLkBz7lvD1y0qB92QlLcxQf6YIZfFT/Pjb3GuF7G3PLtG/09cM5Qh4D09bF/1vdPNFp1Ez6uk5UebfrTYoir3dFSx0E53gUIUicvYwUrP3t18znnKKqi/hh2Tq5YnCgYnJk9fSbcH6vEt/XSN2CZ3oaADm1uGT240ZPyWS+XPInmO3qbGyOQlUN45oNbINJNAMedTqfG/KRl4pHN8qSKKDxNR root@my-ap-wifi
Fingerprint: sha1!! 90:34:d7:63:b0:db:4c:1e:23:9f:77:c5:f5:13:b7:ca:b8:e2:9d:0b
```
Extract the public key to a file:
```
root@openwrt:~# dropbearkey -y -f ~/.ssh/id_dropbear | grep "^ssh-rsa " >> .ssh/id_dropbear.pub
```
Copy AP root account public key to your main router so it can be trusted:
```
root@openwrt:~# cat ~/.ssh/id_dropbear.pub | ssh root@192.168.80.1 "cat >> /etc/dropbear/authorized_keys && chmod 0600 /etc/dropbear/authorized_keys && chmod 0700 /etc/dropbear"
```
Create a `cron` job and restart the cron daemon:
```
root@openwrt:~# echo "0/15 * * * * scp root@192.168.80.1:/tmp/dhcp.leases /tmp" > /etc/crontabs/root
root@openwrt:~# chmod 600 /etc/crontabs/root
root@openwrt:~# /etc/init.d/cron restart
```
You can use `logread` to watch for `cron` daemon output such as:
```
root@openwrt:~# logread -f
Wed Nov 13 21:39:00 2019 cron.info crond[12505]: USER root pid 12515 cmd scp root@192.168.80.1:/tmp/dhcp.leases /tmp
```
And confirm file is being updated in `/tmp`:
```
# ls -1la /tmp/dhcp.leases 
-rw-r--r--    1 root     root          1755 Nov 13 21:45 /tmp/dhcp.leases
```

And voilà!  The main status page should now show associated stations names...