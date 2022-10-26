# PHP asennus
``` dnf -y install php```
### Käynnistetään apache uudelleen ja tarkistetaan php-fpm toimivuus
```systemctl restart httpd```
# Asennetaan MariaDB palvelin
```dnf -y install mariadb-server```

## Määritellään oletus merkistö tietokannalle
```nano /etc/my.cnf.d/charset.cnf```


![Screenshot from 2022-10-26 10-04-18](https://user-images.githubusercontent.com/111054156/197957468-28711538-61ca-4479-b20b-3cdfea783c46.png)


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


![Screenshot from 2022-10-26 10-05-25](https://user-images.githubusercontent.com/111054156/197957694-b6203da0-0621-4fc0-8a15-f6b8a84229b4.png)



### Käynnistetään palvelu uudelleen
```systemctl restart php-fpm```

# ladataan wordpress ja puretaan ladattu paketti /var/www hakemiston alle
```wget https://wordpress.org/latest.tar.gz```
```tar zxvf latest.tar.gz -C /var/www/```

### Korjataan wordpress hakemiston oikeudet alihakemistoineen
```chown -R apache. /var/www/wordpress```
### Määritellään Wordpress palvelun asetukset apacheen
```nano /etc/httpd/conf.d/wordpress.conf```


![Screenshot from 2022-10-26 10-07-29](https://user-images.githubusercontent.com/111054156/197958025-157c90ba-0f7e-4d5b-9558-a50c612cdf87.png)


### käynnistetään Apache uudelleen
```systemctl restart httpd```

### määritellään seLinux poikkeukset
```setsebool -P httpd_can_network_connect on```
```setsebool -P domain_can_mmap_files on```
```setsebool -P httpd_unified on``` 
### määritellään osTIcket tietokanta ja tunnus-asetukset 
mysql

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