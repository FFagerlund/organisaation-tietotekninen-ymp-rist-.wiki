# DHCP

### Dynamic host configuration protocol 
* Annetaan IP-osoitetietoja kysyville järjestelmille  
* Asetukset automaattisesti 

# Standartointi

Laitteisto 
* Pyritään siihen, että vain yhden valmistajan ongelmia 
* Laitteistoajurien hallinta helpompaa 
* Pitkän elinkaaren laitteet 
* Firmware hallinta + BIOS/UEFI 
* Koneen käyttöikä 3-5v, takuu 
* Ostetaanko/Liisatanko 
* Asennukset 
* Työasemat, kj + ohjelmistot 
* Lisenssit (Kotikäyttö/työkäyttö/palvelukäyttö) 
* Lisenssi-kirjanpito 
* "käyttöliittymä" 
* Group policy, Logon scripts 
* "Kone joka aamu samanlainen" sammutuksen jälkeen

# IP-osoitteet

192.168.0.0/16 
172.16.31.00/16 
10.0.0.0/8 
* Ei voi käyttää "oikeassa" internetissä, vaativat osoitteen väärenöspalvelun NAT 
* Operaattoriosoite voi myös olla erikois-osoite 
* Operaatorilaite 
* Joko NAT tai bridge tilassa  
* Bridge tila on huono siksi, että kaikki jolla on sama osoite voi "kiusata" konetta, mutta NAT tilassa ei.
* Bridge voi olla nopeampi, koska NAT verkko vaatii osoitteen "väärentämisen"

# MAC-osoite, liikennöinti 

Media access control  
* a1 b2 c3 d4 e5 f6  
* verkkolaitteen osoite 
* Yksikäsitteinen 
* reitittimen samalla puolella olevassa verkossa, eli samassa verkossa olevat koneet juttelevat keskenään MAC-osoitteilla  
* arp 
* liikenne toiseen verkkoon tehdään ip-osoitteella 

# Osoite

* 8.8.8.8 numeroosoitteilla voidaan liikennöidä suoraan 
* Tekstipohjaiset osoitteet 
* Nimi -> numero 
* Numerosta-> nimi 
* DNS selvittää numeron ja numerosta nimen 
* Osoite muoto 
* Koneennimi.domani 
* Domain muotoa nimi.nimialue (fi,se,com,net,org) 
* Internetissä oleva domani nimi pitää ostaa 

# Reititys, hypyt

* Tracert näyttää liikennoijien välissä  olevien reitittimien määrän ja reitin (jos suoja asetukset sallii) 
* Tracert komento (traceroot linuxisssa) "vika komento "jolla pääsee katsomaan miten liikenne kulkee / missä voi olla vika verkkoyhteyksissä 
* Jos hyppyjen määrä menee yli 30, ongelmia odotettavissa. Harvoin mennään yli 20 
Järjestelmässä määritelty max, hop count merkittäin  verkkoliikennepakettiin 
Trace pystyy katsomaan myls visuaalisella yleensä maksullisella reititn työkalulla. Visual route
tärkeä tietää kenen palvelutarjoajan kautta data tulee  

# Oikeudet

* Tunnus -> kuuluu ryhmään -> ryhmä -> oikeudet -> resurssi -> -> 
* Käyttäjälle ei määritellä yleensä oikeuksia poikkeuksena (kothakemisto sähköposti) ryhmät
* Ryhmät  
* Toimenkuvat / työtehtävät 
* Organisaatio rakenne osastot/tiimit/toimipisteet 
* Kohde/ oikeus perusteiset ryhmät 
* Palvelin-yhteiset-r  
* Palvelin-yhteiset-rw  
* Ulkoistettu ylläpitö ei havaitse mihin käyttäjä pitää lisätä 



  

 
