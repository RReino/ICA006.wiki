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

# CEPH plokk seadme kasutamine [virtuaal server]
* Kopeeri node01 SSH public key virtuaal serverisse
* Installi Ceph common
* Kopeeri vajalikud failid virtuaal serverisse [ceph.conf, ceph.client.admin.keyring].
* Tee plokk seade ning mounti see virtuaal serveri kettale.

# Kustutamine
* rbd unmap /dev/rbd/rbd/rbd01
### Plokk seade
* rbd rm rbd01 -p rbd
### Pool
* ceph osd pool delete rbd rbd --yes-i-really-really-mean-it

# Web application and database deploy
## Web application
### Install Apache web server
* sudo apt update && sudo apt upgrade
* sudo apt install openssh-server
* sudo systemctl enable --now ssh
* sudo systemctl status ssh
* sudo apt-get install apache2
* http://192.168.180.27 - peaks näitama Apache lehte
  **Kui tuleb error**
  * sudo apt-get install ufw
  * sudo ufw allow http
  * sudo ufw allow https

### Install MySQL server
* sudo apt-get install mysql-server
* sudo systemctl status mysql

### Install PHP
* sudo apt-get install php libapache2-mod-php php-mcrypt php-mysql php-cgi php-curl php-json
* php -v

### Make a directory for domain
* cd /var/www
* sudo mkdir -p /var/www/hdd-cluster.com/
* sudo chown -R node01:node01 /var/www/hdd-cluster.com
* sudo chmod -R 755 /var/www/hdd-cluster.com 

### Create sample page
* nano /var/www/hdd-cluster.com/index.html

### Create a Virtual Host File and Activate It
* sudo nano /etc/apache2/sites-available/domainname.com.conf
  * <VirtualHost *:80>
    * ServerAdmin admin@hdd-cluster.com
    * ServerName hdd-cluster.com
    * ServerAlias www.hdd-cluster.com
    * DocumentRoot /var/www/hdd-cluster.com
    * ErrorLog ${APACHE_LOG_DIR}/error.log
    * CustomLog ${APACHE_LOG_DIR}/access.log combined
  * < /VirtualHost>

### Enable the virtual host configuration
* sudo a2ensite domainname.com
* sudo a2dissite 000-default.conf
* sudo systemctl restart apache2
* sudo apache2ctl configtest

## Install MySQL server and create database
* sudo apt-get install mysql-server
* mysql -u root -p
* CREATE DATABASE hdd;
* USE hdd;
* CREATE TABLE IF NOT EXISTS devices ( device_id int(5) NOT NULL AUTO_INCREMENT, size int(50) DEFAULT NULL, install_date DATE DEFAULT NULL, PRIMARY KEY(device_id) );





### Anomaaliad
* Update installer
