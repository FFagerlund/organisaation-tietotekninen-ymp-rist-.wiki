[linux rakenne](https://raseko-my.sharepoint.com/personal/47360_edu_raseko_fi/_layouts/15/onedrive.aspx?id=%2Fpersonal%2F47360%5Fedu%5Fraseko%5Ffi%2FDocuments%2Fict%2Dopinnot%2FLinux%20rakenne%2Epdf&parent=%2Fpersonal%2F47360%5Fedu%5Fraseko%5Ffi%2FDocuments%2Fict%2Dopinnot)
[ict](https://raseko-my.sharepoint.com/personal/47360_edu_raseko_fi/_layouts/15/onedrive.aspx?id=%2Fpersonal%2F47360%5Fedu%5Fraseko%5Ffi%2FDocuments%2Fict%2Dopinnot)

* ```ctrl l``` clear
* ```ctrl z``` lopettaa ohjelman
* ```su -l```  
* ```pwd``` print working directory 
* ```ls``` (list) listaa kansion sisällön
* ```cd``` change directory
* ```mkdir``` make directory

|d rwx   | ***  | *** | omistaja rhmä|
|----|----|------|---|
|  omistaja | ryhmä | muut |



|R=4|   Luku|
|---|---| 
|W=2|   Kirjoitus|
|X=1|   Suoritus|

(0)770


~kertoo että olllaan kotihakemistossa 
```cd``` vie kotiin
mkdir ~/harjoitus
* cp -R/etc/. harjoitus/. 
kopioi etc kansion harjoitus kansioon
* (\)cp -a /etc/. harjoitus/. kenon lisääminen cp eteen ajaa komennon ilman kysymättä joka tiedostosta varmiustusta
cd komennolla hakemistoon
ls listaa mitä kansiossa on 
ls -l
su -l _-> pä käyttäjä
ln -s harjoitus/inittab (slinkki)
softlink
vi /harjoitus/testi
i insert

