
Olet atk-tukihenkilönä ottamassa käyttöön [lähiverkkojärjestelmää](https://fi.wikipedia.org/wiki/Lähiverkko) pienessä ohjelmointitalossa. Toimistossa on 15 työasemaa sekä palvelin, joka jakaa yhteisiä resursseja.

Käyttäjiä on neljää perustyyppiä: Ohjelmoija, projektipäällikkö, hallinto-henkilökunta.

Palvelimella on tallennettuna yrityksen työhakemistot. Hakemistot ovat data-hakemiston alla,
joka on jaettu verkkoon nimellä data. Hakemistoina ovat mallipohjat, asiakasrekisteri,
sopimukset ja asiakirjat. Mallipohjat-hakemistossa muutos-oikeudet on annettu vain projektisihteerille. Sopimukset-hakemistoon pääsevät hallinto-henkilökunta ja projektipäälliköt.
Projektisihteerillä ja toimitusjohtajalla on oikeus muuttaa sopimukset-hakemistossa olevia
tiedostoja, muut voivat vain lukea tietoja. Muissa hakemistoissa käyttäjät saavat käsitellä
tiedostoja normaalisti. Käyttäjille luodaan myös omat kotihakemistot.
Tämän lisäksi palvelimelta löytyy hakemisto projektit, joka on jaettu verkkoon. Projektihakemistossa on alihakemisto jokaiselle projektille. Projektihakemistossa ohjelmoijilla ja
projektipäälliköillä on muutosoikeudet oman projektinsa hakemistoihin. Projektijakemisto voi
sijaita myös data-hakemiston alla.
Luo edellä kuvattu Active Directory. Luo tarvittavat käyttäjät, ryhmät, käyttöoikeudet,
hakemistot ja verkkojaot. Kokeile toimivatko tunnukset ja pääsetkö käyttämään verkossa
olevia hakemistoja ja tulostinta. Tarvittavat asiat luodaan duuni-organisaatioyksikön alle.
Määrittele tarvittavat asetukset käyttäjätunnuksiin, joilla käyttäjät saavat itselleen
automaattisesti tarvitsemansa resurssit.
Palvelimella on myös asennettuna tulostin. Tulostin on jaettuna verkkoon. Muiden käyttäjien
koneet käyttävät palvelimen tulostinta. Tulostimen osoite annetaan myöhemmin