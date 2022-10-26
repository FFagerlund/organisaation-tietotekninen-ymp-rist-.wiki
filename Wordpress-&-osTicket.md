```su -l ```

# PHP asennus
``` dnf -y install php```
### Käynnistetään apache uudelleen ja tarkistetaan php-fpm toimivuus
```systemctl restart httpd```
```systemctl status php-fpm```
# Asennetaan MariaDB palvelin
```dnf -y install mariadb-server```

## Määritellään oletus merkistö tietokannalle
```nano /etc/my.cnf.d/charset.cnf```

```
[mysqld]
character-set-server = utf8mb4

[client]
default-character-set = utf8mb4
```


## Määritetään MariaDB käynnistymään automaatisesti
```systemctl enable --now mariadb``` 
### Suoritetaan oletusasetusten scripti
```mysql_secure_installation``` 

## Määritellään MariaDB palomuuriasetukset
```firewall-cmd --add-service=mysql```
```firewall-cmd --runtime-to-permanent```

### Asennetaan lopun Wordpress alustan tarvitsemat php-moduulit
```dnf -y install php-pear php-mbstring php-pdo php-gd php-mysqlnd php-enchant enchant hunspell```

## Muutetaan tiedostoa lisäämällä tiedoston loppuun
```nano /etc/php-fpm.d/www.conf```
```
; MH muutos 25.10.2022 10:15
;

php_value[max_execution_time] = 600
php_value[memory_limit] = 2G
php_value[post_max_size] = 2G
php_value[upload_max_filesize] = 2G
php_value[max_input_time] = 600
php_value[max_input_vars] = 2000
php_value[date.timezone] = Europe/Helsinki
```



### Käynnistetään palvelu uudelleen
```systemctl restart php-fpm```

### mysql

 
```
MariaDB [(none)]> create database wordpress; 
Query OK, 1 row affected (0.00 sec)

MariaDB [(none)]> grant all privileges on wordpress.* to wordpress@'localhost' identified by 'password'; 
Query OK, 0 rows affected (0.00 sec)

MariaDB [(none)]> flush privileges; 
Query OK, 0 rows affected (0.00 sec)
```

# ladataan wordpress ja puretaan ladattu paketti /var/www hakemiston alle
```wget https://wordpress.org/latest.tar.gz```
```tar zxvf latest.tar.gz -C /var/www/```

### Korjataan wordpress hakemiston oikeudet alihakemistoineen
```chown -R apache. /var/www/wordpress```
### Määritellään Wordpress palvelun asetukset apacheen
```nano /etc/httpd/conf.d/wordpress.conf```

```
Timeout 600
ProxyTimeout 600

Alias /wordpress "/var/www/wordpress/"
<Directory "/var/www/wordpress">
    Options FollowSymLinks
    AllowOverride All
    Require all granted
</Directory>

```

### käynnistetään Apache uudelleen
```systemctl restart httpd```

### määritellään seLinux poikkeukset
```setsebool -P httpd_can_network_connect on```
```setsebool -P domain_can_mmap_files on```
```setsebool -P httpd_unified on``` 
### määritellään osTIcket tietokanta ja tunnus-asetukset 
mysql
```
MariaDB [(none)]> create database wordpress; 
Query OK, 1 row affected (0.00 sec)

MariaDB [(none)]> grant all privileges on wordpress.* to wordpress@'localhost' identified by 'password'; 
Query OK, 0 rows affected (0.00 sec)

MariaDB [(none)]> flush privileges; 
Query OK, 0 rows affected (0.00 sec)
```

## asennetaan kaksi lisärepositoryä (remi ja epel)
```dnf -y install epel-release```
```sudo dnf module install php:remi-8.0 -y```
```dnf -y install hhtps://rpms.remirepo.net/enterprise/remi-release-9.rpm```
```dnf -y install yum-utils```

### Resetoidaan PHP moduli-asetukset ja asennetaan PHP 8.0 Remi-reposta 
```dnf module reset php -y```
```dnf module reset php -y```
```dnf -y install hhtps://rpms.remirepo.net/enterprise/remi-release-9.rpm```
```dnf -y install https://rpms.remirepo.net/enterprise/remi-release-9.rpm```
```dnf module reset php -y```
```dnf module install php:remi-8.0 -y```

# asennetaan muut tarvittavat moduulit
```dnf -y install php php-{fpm,mysqlnd,pear,cgi,common,curl,gettext,zip,opcache,apcu,imap,intl,gd,bcmath} -y```

# asennetaan apusovellukset
```yum -y install curl wget unzip vim```

### Luodaan osTciket kansio ja puretaan ladattu sovellus sinne
```cd /var/www```
```mkdir osTicket```
```cd osTicket/```
```unzip /home/user/Downloads/osTicket-v1.17.zip```

### luodaan asetus-tiedosto
```cd upload/include/```
```cp ost-sampleconfig.php ost-config.php```

## määritellään osticket hakemiston oletus-oikeudet apachelle
```chown -R apache:apache /var/www/osTicket```
cd
## määritellään osTicket sivuston apache-asetukset
```nano /etc/httpd/conf.d/osT.conf```

### käynnistetään apache uudelleen
```systemctl restart httpd```

***

```cd /var/www/osticket/upload/```
```cd /var/www/osTicket/upload/```
```chmod 0644 include/ost-config.php```
```rm -Rf setup```
***
mariaDB
```
create\040database\040testi;
grant\040all\040privileges\040on\040testi.*\040to\040wpuser@'localhost'\040identified\040by\040'Q2werty';\040
flush\040privileges;\040
CREATE\040DATABASE\040osticket_db;
GRANT\040ALL\040PRIVILEGES\040ON\040osticket_db.*\040TO\040osticket_user@localhost\040IDENTIFIED\040BY\040"Q2werty";
FLUSH\040PRIVILEGES;
```