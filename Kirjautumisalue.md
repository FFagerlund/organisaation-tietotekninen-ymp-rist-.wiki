* Palvelin, yhteiset palvelut ja tunnukset | Työasema

* WS01\matti -> koneen ws01 tunnuksella matti Firma\matti -> AD firma tunnukella matti
* [Matti@firma.intra](mailto:Matti@firma.intra) -> kirjautumisalue firma.intra tunnuksella matti .\ matti -> kirjaudutaan paikalliseen (konsoliin) tunnuksella matti (jos ei tiedä koneen nimeä)

# Kirjautupispalvelin

Domain controller
Vastaa käyttäjä kannasta Koneelle annetan tunnus ja salasana Kone salaa ja sekoittaa salasanan 27fjs8fgyfy656hg Kone lähettää viestin verkkoon, "tarvitaan kirjautumispalvelua" tunnus ja salasana (sekoitettuna) BORADCAST ja dedikoitu viesti suoraan DC-koneelle (DNS), BROADCAST pysähtyy reitittemeen, ei liiku verkosta toiseen Joku DC vastaa ja kertoo, onko tunnus ja salasanayhdistelmä oikein Jos on, käyttäjä pääsee koneelle Jos väärin, salasana tarkistetaan vielä AD:n (active directory) PDC-emulaattorilta
--------------- yksikään DC ei vastaa-------------------- Kirjaudutaan Cached-tiedoilla, Windows työasema muistaa 10 viimeisintä kirjautujaa

Diaarinumero on kerrankäytettävissä **Suositellaan vähintään kahta domain controlleria **