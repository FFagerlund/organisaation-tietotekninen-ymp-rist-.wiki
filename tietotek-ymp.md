[videot](https://raseko-my.sharepoint.com/personal/47360_edu_raseko_fi/_layouts/15/onedrive.aspx?id=%2Fsites%2FTiVi20KA-Syksy22%2FJaetut%20asiakirjat%2FGeneral%2FRecordings&listurl=https%3A%2F%2Fraseko%2Esharepoint%2Ecom%2Fsites%2FTiVi20KA-Syksy22%2FJaetut%20asiakirjat&viewid=7fa95bcd-adb0-4d9e-9db2-f9d4ca0f0998)
# DHCP

### [Dynamic host configuration protocol](https://en.wikipedia.org/wiki/Dynamic_Host_Configuration_Protocol) 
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

[Media access control](https://en.wikipedia.org/wiki/Medium_access_control#:~:text=more...%20more...%20In%20IEEE%20802%20LAN%2FMAN%20standards%2C%20the,with%20the%20wired%2C%20optical%20or%20wireless%20transmission%20medium.)  
* a1 b2 c3 d4 e5 f6  
* verkkolaitteen osoite 
* Yksikäsitteinen 
* reitittimen samalla puolella olevassa verkossa, eli samassa verkossa olevat koneet juttelevat keskenään MAC-osoitteilla  
* [arp](https://en.wikipedia.org/wiki/Address_Resolution_Protocol) 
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

# Verkot ja lähiverkot

Protokollat 
* [Netbios](https://en.wikipedia.org/wiki/NetBIOS)          (harvoin) IBM
* Netbeui
* Ipxspx            (kadonnut)     Novell
* TCP/IP v.4      Yleensä aina 
* TCP/IP v.6      "tulossa"  (operaattoriverkot)

# Tunnus

* Tunnus ->  Ryhmä -> oikeudet -> resurssi  
* Käyttäjälle ei määritellä yleensä oikeuksia poikkeuksena (kothakemisto sposti) ryhmät
* Ryhmät Toimenkuvat/ Työtehtävät 
* Organisaatio rakenne Osastot/tiimit/toimipisteet 
* Kohde / oikeus perusteisetryhmät
* Palvelin-yhteiset-r
* Palvelin-yhteiset-rw
* Ulkoistettu ylläpitö ei havaitse mihin käyttäjä pitää lisätä

# Laskenta, aliverkot/yliverkot 

* 182.168.196.10/255.255.255.0 
* 192.168.196.X ovat samassa verkossa, x=255
* 0 verkon numero ei saa käyttää osoitteena (verkon ensimmäinen osoite) 
* 255 yleiskutsuosoite, ei saa käyttää (verkon viiminen osoite)
* 192.168.196.10/24
* Aliverkon peite 
* 1111111.1111111.1111111.0000000 
* Ensimmäisen 0 jälkeen tulee vain 0
* IPv4 subnet calculator
* 182.168.196.10/255.255.255.0 
* 1100 0000 1010 1000 1100 0100 00001010 
* 11111111 11111111 11111111 000000000 
* Bitittäinen kerto lasku, kaikki ne koneet joiden kertolaskun tulos on sama, ovat samassa verkossa 
* 8 kpl 1 on 255
* 192.168.196.0-255 
* Nämä ovat bittimuodossa jotta ihmiset ymmärtää paremmin koneet kuitenkin käyttävät binääristä laskutapaa

# TCP/IP v.4

* IP address 
* Koneen oma osoite, yksittäinen 
* Subnetmask, netmask, mask Verkkopeite,iposoite+peite missäverkossa kone on  
* gateway, default gateway 
* Reititin, minkä takana muut verkot  
* Gateway vähän niiku risteys reititin ohjaa oikealle tielle 
* Vmware tekee omat verkko-osoitteet 
* Linuxiin jotta pystyy keskustelemaab virtuaalikoneiden kanssa 

# Käyttäjä

Käyttäjä    ---> jako   palvelin  
               Sharing 
               Rajoittava"suppilo",  
mitä oikeudet korkeintaan voivat olla 

tiedosto järjestelmä 
Security 
Oikeudet tarkemmin 

# Kirjautumisalue 
 Palvelin, yhteiset palvelut ja tunnukset 
          |
       Työasema     

WS01\matti    -> koneen ws01 tunnuksella matti 
Firma\matti     -> AD firma tunnukella matti  
[Matti@firma.intra](mailto:Matti@firma.intra) -> kirjautumisalue firma.intra tunnuksella matti 
.\ matti   -> kirjaudutaan paikalliseen (konsoliin) tunnuksella matti (jos ei tiedä koneen nimeä)

# Kirjautupispalvelin

Domain controller     
Vastaa käyttäjä kannasta 
Koneelle annetan tunnus ja salasana 
Kone salaa ja sekoittaa salasanan 27fjs8fgyfy656hg 
Kone lähettää viestin verkkoon, "tarvitaan kirjautumispalvelua" tunnus ja salasana (sekoitettuna) BORADCAST ja dedikoitu viesti suoraan DC-koneelle (DNS), BROADCAST pysähtyy reitittemeen, ei liiku verkosta toiseen 
Joku DC vastaa ja kertoo, onko tunnus ja salasanayhdistelmä oikein 
Jos on, käyttäjä pääsee koneelle 
Jos väärin, salasana tarkistetaan vielä AD:n (active directory) PDC-emulaattorilta     
 --------------- yksikään DC ei vastaa-------------------- 
 Kirjaudutaan Cached-tiedoilla, Windows työasema muistaa 10 viimeisintä kirjautujaa

**Diaarinumero on kerrankäytettävissä**
**Suositellaan vähintään kahta domain controlleria **  

# NIS 
* [Network information system](https://en.wikipedia.org/wiki/Network_information_system)
* [Unix](https://en.wikipedia.org/wiki/Unix) 
* Lanserver 
* OS2/IBM + microsoft 
* Novell directory service 
* Novell, client-ohjelmisto mikä asennettiin koneelle 
* Windows domain service, Lanserver V2 
* Active directory, windows 2000 
* Radius + kerberos 
* Yleisesti käytetään NIS + radius + kerberos 

# Komennot

Monen käyttäjän luonti 
For /f  "tokens=1,2,3 delims=," %a in (Documents/tunnukset.txt) do net user %a %b /COMMENT:%c /ADD /DOMAIN 
Tehtiin ADM windows powershellissä 
Tehtiin jaettu kansio parempaan paikkaan (cmd) 
________________
net use * /D /Y 
(Rem) pause  
net use t: \\dc01\jaetut 
(rem) pause 
Rem:iä voi käyttää dokumentointiin

# Salasanan muokkaus
Password policy/Account lockout policy 

# Single sing-on 

^Ei tarvii kirjautua kaikkialle uudestaan montakertaa 
Organisaatiorakenne, osastot, toimipisteet 
Toimenkuvat, projektit 
Kohde/oikeus perusteiset ryhmät 
SRV01-tiedostot-R 
SRV01-tiedostot-RW 
Solut 

2G    500         puhelin ja data ei toimi yhtäaikaa 
3G    100 
4G    40 
5G    20 

|group    |    rights           |
|---------|---------------------|
|Myynti   |myynti RW, hallinto R|
|Varasto  |myynti R, hallinto RW| 
|Hallinto |hallinto RW          |

# subnet
[Subnet](https://www.cloudflare.com/learning/network-layer/what-is-a-subnet/) kertoo mikä IP osoite kuuluu mihin toimipisteeseen 

## Levyt
- sata ssd / mekaaninen  5400 / 7200
- m.2 sata / pcie
- sas 10400 / 15200

# Sisäverkot 

(ei toimi ilman NAT-palvelua)
192.168.x.x  16 -> 255.255.x.x
172.16-31.x.x 12-> 255.240.x.x
10.x.x.x      8 -> 255.x.x.x
(menee mustaan aukkoon ei käytettävissä)

MS IP-osoite automaattinen
169.254.x.x  16   255.255.0.0

[blogi](https://paaomablog.wordpress.com/)
[dy.fi](https://www.dy.fi/)
[ripe.net](https://www.ripe.net/)

        

  

 
