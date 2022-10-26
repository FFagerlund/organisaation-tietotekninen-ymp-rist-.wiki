```
dnf -y install php
php -v
systemctl restart httpd
dnf -y install mariadb-server
nano /etc/my.cnf.d/charset.cnf
systemctl enable --now mariadb 
mysql_secure_installation 
firewall-cmd --add-service=mysql
firewall-cmd --runtime-to-permanent
 dnf -y install php-pear php-mbstring php-pdo php-gd php-mysqlnd php-enchant enchant hunspell
nano /etc/php-fpm.d/www.conf
systemctl restart php-fpm
mysql
wget https://wordpress.org/latest.tar.gz 
tar zxvf latest.tar.gz -C /var/www/ 
chown -R apache. /var/www/wordpress 
nano /etc/httpd/conf.d/wordpress.conf
systemctl restart httpd
setsebool -P httpd_can_network_connect on
setsebool -P domain_can_mmap_files on 
setsebool -P httpd_unified on 
mysql
mysql
dnf -y install epel-release
sudo dnf module install php:remi-8.0 -y
dnf -y install hhtps://rpms.remirepo.net/enterprise/remi-release-9.rpm
dnf -y install yum-utils
dnf module reset php -y
dnf module reset php -y
dnf -y install hhtps://rpms.remirepo.net/enterprise/remi-release-9.rpm
dnf -y install https://rpms.remirepo.net/enterprise/remi-release-9.rpm
dnf module reset php -y
dnf module install php:remi-8.0 -y
dnf -y install php php-{fpm,mysqlnd,pear,cgi,common,curl,gettext,zip,opcache,apcu,imap,intl,gd,bcmath} -y
yum -y install curl wget unzip vim
ls
ls /home/user/downloads/
ls /home/user/Downloads/
cd /var/www
mkdir osTicket
ls
cd osTicket/
unzip /home/user/Downloads/osTicket
unzip /home/user/Downloads/osTicket-v1.17.zip
ls -l
cd upload/include/
cp ost-sampleconfig.php ost-config.php
chown -R apache:apache /var/www/osTicket
ls
cd
nano /etc/httpd/conf.
nano /etc/httpd/conf.d/osT.conf
systemctl restart httpd
mysql
cd /var/www/osticket/upload/
cd /var/www/osTicket/upload/
chmod 0644 include/ost-config.php
rm -Rf setup
```

mariaDB
```
create\040database\040testi;
grant\040all\040privileges\040on\040testi.*\040to\040wpuser@'localhost'\040identified\040by\040'Q2werty';\040
flush\040privileges;\040
CREATE\040DATABASE\040osticket_db;
GRANT\040ALL\040PRIVILEGES\040ON\040osticket_db.*\040TO\040osticket_user@localhost\040IDENTIFIED\040BY\040"Q2werty";
FLUSH\040PRIVILEGES;
```