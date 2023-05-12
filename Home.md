# ICA006 Dokumentatsioon, Grupp 1

## 1. RAID
* 2x raid 0

## 2. Linuxi installeerimine
* Lingi image [fail](https://ubuntu.com/download/server)
* Reboot
* Seadistus

## 3. CEPH-i install
* ssh-keygen -q -N ""
* vi ~/.ssh/config
* **Lisa masinad ja ssh kasutajad config faili**
  * Host node01
    * Hostname node01
    * User root
  * Host node02
    * Hostname node02
    * User root
  * Host node03
    * Hostname node03
    * User root
* chmod 600 ~/.ssh/config
* ssh-copy-id node01, ssh-copy-id node02, ssh-copy-id node03
* for NODE in node01 node02 node03 do ssh $NODE "apt update; apt -y install ceph" done
* uuidgen (fsid asemele)
* vi /etc/ceph/ceph.conf
* ![Capture](https://github.com/RReino/ICA006/assets/99139232/f0276387-8f58-4bf3-8a8c-10f58a37818c)
* ceph-authtool --create-keyring /etc/ceph/ceph.mon.keyring --gen-key -n mon. --cap mon 'allow *'
* ceph-authtool --create-keyring /etc/ceph/ceph.client.admin.keyring --gen-key -n client.admin --cap mon 'allow *' --cap osd 'allow *' --cap mds 'allow *' --cap mgr 'allow *'
* ceph-authtool --create-keyring /var/lib/ceph/bootstrap-osd/ceph.keyring --gen-key -n client.bootstrap-osd --cap mon 'profile bootstrap-osd' --cap mgr 'allow r'
* ceph-authtool /etc/ceph/ceph.mon.keyring --import-keyring /etc/ceph/ceph.client.admin.keyring
* ceph-authtool /etc/ceph/ceph.mon.keyring --import-keyring /var/lib/ceph/bootstrap-osd/ceph.keyring
* FSID=$(grep "^fsid" /etc/ceph/ceph.conf | awk {'print $NF'})
* NODENAME=$(grep "^mon initial" /etc/ceph/ceph.conf | awk {'print $NF'})
* NODEIP=$(grep "^mon host" /etc/ceph/ceph.conf | awk {'print $NF'})
* monmaptool --create --add $NODENAME $NODEIP --fsid $FSID /etc/ceph/monmap
* mkdir /var/lib/ceph/mon/ceph-node01
* ceph-mon --cluster ceph --mkfs -i $NODENAME --monmap /etc/ceph/monmap --keyring /etc/ceph/ceph.mon.keyring
* chown ceph. /etc/ceph/ceph.*
* chown -R ceph. /var/lib/ceph/mon/ceph-node01 /var/lib/ceph/bootstrap-os
* systemctl enable --now ceph-mon@$NODENAME
* ceph mon enable-msgr2
* ceph config set mon auth_allow_insecure_global_id_reclaim false
* ceph mgr module enable pg_autoscaler
* mkdir /var/lib/ceph/mgr/ceph-node01
* ceph auth get-or-create mgr.$NODENAME mon 'allow profile mgr' osd 'allow *' mds 'allow *'
* ceph auth get-or-create mgr.node01 | tee /etc/ceph/ceph.mgr.admin.keyring
* cp /etc/ceph/ceph.mgr.admin.keyring /var/lib/ceph/mgr/ceph-node01/keyring
* chown ceph. /etc/ceph/ceph.mgr.admin.keyring
* chown -R ceph. /var/lib/ceph/mgr/ceph-node01
* systemctl enable --now ceph-mgr@$NODENAME
* ceph -s

* for NODE in node01 node02 node03
do
    if [ ! ${NODE} = "node01" ]
    then
        scp /etc/ceph/ceph.conf ${NODE}:/etc/ceph/ceph.conf
        scp /etc/ceph/ceph.client.admin.keyring ${NODE}:/etc/ceph
        scp /var/lib/ceph/bootstrap-osd/ceph.keyring ${NODE}:/var/lib/ceph/bootstrap-osd
    fi
    ssh $NODE \
    "chown ceph. /etc/ceph/ceph.* /var/lib/ceph/bootstrap-osd/*; \
    parted --script /dev/sdb 'mklabel gpt'; \
    parted --script /dev/sdb "mkpart primary 0% 100%"; \
    ceph-volume lvm create --data /dev/sdb1"
done

* ceph -s, ceph osd tree, ceph df, ceph osd df

# CEPH plokk seadme kasutamine
### Node01
* ssh-copy-id dlp
* ssh dlp "apt -y install ceph-common"
* scp /etc/ceph/ceph.conf dlp:/etc/ceph/
* scp /etc/ceph/ceph.client.admin.keyring dlp:/etc/ceph/
* ssh dlp "chown ceph. /etc/ceph/ceph.*"

### Virtuaal server

* ceph osd pool create rbd 32
* ceph osd pool set rbd pg_autoscale_mode on
* rbd pool init rbd
* ceph osd pool autoscale-status
* rbd create --size 10G --pool rbd rbd01
* rbd ls -l
* rbd map rbd01
* rbd showmapped
* mkfs.xfs /dev/rbd0
* mount /dev/rbd0 /mnt
* df -hT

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
