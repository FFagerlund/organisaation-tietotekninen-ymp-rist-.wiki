Monen käyttäjän luonti For /f "tokens=1,2,3 delims=," %a in (Documents/tunnukset.txt) do net user %a %b /COMMENT:%c /ADD /DOMAIN Tehtiin ADM windows powershellissä Tehtiin jaettu kansio parempaan paikkaan (cmd)
***
net use * /D /Y (Rem) pause
net use t: \dc01\jaetut (rem) pause Rem:iä voi käyttää dokumentointiin

## Salasanan muokkaus

Password policy/Account lockout policy

gpupdate /force pakottaa policy päiviyksen