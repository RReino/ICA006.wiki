# ICA006 Dokumentatsioon, Grupp 1

## 1. RAID
* 2x raid 0

## 2. Linuxi installeerimine
* Lingi image [fail](https://ubuntu.com/download/server)
* Reboot
* Seadistus

## 3. CEPH-i install [node01]
* Genereeri SSH-key node01 peal ning ssh-copy see koikidele masinatele.
* Installi CEPH kõikidele masinatele.
* Konfigureeri monitor ja manager daemon.
* Konfigureeri OSD igale masinale.
* Kontrolli CEPHI staatust.

## 4. CEPH plokk seadme kasutamine [virtuaal server]
* Kopeeri node01 SSH public key virtuaal serverisse
* Installi Ceph common
* Kopeeri vajalikud failid virtuaal serverisse [ceph.conf, ceph.client.admin.keyring].
* Tee plokk seade ning mounti see virtuaal serveri kettale.

## Kustutamine
* rbd unmap /dev/rbd/rbd/rbd01
### Plokk seade
* rbd rm rbd01 -p rbd
### Pool
* ceph osd pool delete rbd rbd --yes-i-really-really-mean-it

## 5. Web application and database deploy
### Web application
* Install Apache web server
* Install MySQL server
* Install PHP
* Make a directory for domain
* Create sample page
* Create a Virtual Host File and Activate It
* Enable the virtual host configuration
* Install MySQL server and create database


### Anomaaliad
* Update installer
