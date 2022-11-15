* Tehdään setup serveriin muutoksia =
* Remove roles and features poistettiin sieltä windows defender antivirus
* Tehtiin koneesta ad eli lisättiin active directory domain services
1. promote this server
2. new forest
3. root firma.intraDNS asetuksia muutetaan
4. forwarders

![image](https://user-images.githubusercontent.com/111054156/201865079-afb950b3-7a07-40aa-b56e-1c701b81e489.png)

* Sitten mennään disk management
* Otettiin toinen levy käyttöön

***
[Järjestelmien monistus ~ ict-opinnot](http://ict-opinnot/Shared%20Documents/J%C3%A4rjestelmien%20monistus%20wds-bdd-waik.pdf)
otetaan IE enhanced security config pois käytöstä (yleensä ei oteta pois)

[windows automated installation kit windows 11](https://learn.microsoft.com/en-us/windows-hardware/get-started/adk-install)

Täytyy olla tarkka minkä niistä lataa


![image](https://user-images.githubusercontent.com/111054156/201870464-47f2ea86-af69-4e36-9214-1e710a3414ee.png)

Valittiin ylempi 2004 versio


![image](https://user-images.githubusercontent.com/111054156/201873727-184a693a-9035-4dd8-9bd4-7bbd20e39ace.png)



1. Voi käynnistää sovellukset niinkuin haluaa
2. Työkalut joilla tehdään automaatti asennus
3. Pystyy configuroimaan / tekee valmiita paketteja jotka käynnistyy kun kone aukeaa
4. ^
5. Tarkotettu käyttäjä asetuksen muuttamiseen kesken asennuksen
6. voidaan etäältä vaihtaa aktivointi avain
7. voidaan testata kuinka nopea järjestelmä on / erilaisia mittareita
8. App-v voi tehdä template pohjia (harvinainen)
9. App-v jos tehdään virtuaali sovelluksia esim win xp jolla käytetään officea
10. voi yhdistää koneet usb:n kautta (älä laita perus usb johtoa) (mut ketää ei käytä tätä anyway)



* Vaihdetaan serverin asennusmedia 


Windows system image manager = 
Työkalu jolla rakennetaan automaatti asennus tiedosto

Distribution share luodaan virtuaali kovalevyyn tiedosto 

kopioidaan DVD levyltä kaikki /E: levyn setup kansioon


![image](https://user-images.githubusercontent.com/111054156/201878167-431adb30-d3db-4516-854b-f9e7f6d7ac47.png)


Windows image

Valittiin sieltä setup kansio jonka alta valittiin sources ja sieltä install

Anwser file siitä uusi anwser file


![image](https://user-images.githubusercontent.com/111054156/201880825-e1367a48-d780-4804-a174-31999eadc882.png)


disk hiiren 2 add setting to

sen jälkeen sen pitäisi näkyä anwser file kohdassa

![image](https://user-images.githubusercontent.com/111054156/201881196-fd0c1085-d4bf-4578-977c-b194372ee49c.png)


create partition

new

![image](https://user-images.githubusercontent.com/111054156/201881474-faa6e3ec-8866-4e69-97b5-db84d504075f.png)


![image](https://user-images.githubusercontent.com/111054156/201881658-bbd3c5ba-d248-4a9b-a3f2-7e288e5bc251.png)

toinen 


modify partition

new

![image](https://user-images.githubusercontent.com/111054156/201882086-4efb67ae-d8c4-42f1-90a7-0eced67e39c2.png)


![image](https://user-images.githubusercontent.com/111054156/201882144-e22eb6f7-152f-4da3-9d80-5a7f1d01df21.png)

toinen


Tässä oli vasta noin 10 % koko asennuksesta
Näissä pitää tietää mitä laittaa lohkoihin tietoja ei kerrota missään


[windows 10 unattended generator](https://schneegans.de/windows/unattend-generator/)
helpoin tapa saada suurin piirtein toimiva automaatti asennus

***

ladataan DHCP server ja Win Deployment services

Win Deployment services =
 configure server

***
DHCP lisätään scope
