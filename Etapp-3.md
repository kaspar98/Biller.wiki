
# Võtted:
* VÕTTE NIMI - KUST LEITAV VEEBILEHEL - KUST LEITAV KOODIS
* **3.3 Agregeeritud andmete esitamine ()** - /profiil tabis ütleb palju kokku sõpru on - /db/mysql.js
* **3.4 Javascript-ga lehel muudatuste tegemine vastusena kasutaja tegevustele** - http://localhost:5000/test - /public/scripts/test.js
* **3.7 AJAX viited (bookmarks)** - /profiil tabis "Leia kõik minu sõbrad" nupu AJAX töötab bookmarkidega - /public/scripts/profiil.js
* **3.8 XML-põhiste keelte kooskasutus** - navbaril logo, /bilanss tabis valem - /views/partials/_navbar.handlebars ja /views/bilanss.handlebars
* **3.9 Meldimise (i.k. log in) järel näidatakse lehte, millele kasutaja soovis minna** - töötab iga lehega - /helpers/auth.js
* **3.10 CDN failide test** - /Statistics tabis proovib graafiku tegemiseks saada skripti lehelt https://canvasjs.com/assets/script/canvasjs.min.js, kui ei tööta, siis lehelt https://cdnjs.cloudflare.com/ajax/libs/canvasjs/1.7.0/canvasjs.js - /public/scripts/statistics.js
* **3.11 Automaatteavitus** - peale regamist saad sisestatud emailile meili - /routes/signup.js
* **3.12 Faililaadimisevorm** - /profiil tabis saad laadida ja eemaldada profiilipilti - /routes/profiil.js
* **4.3 Autentimine (Google Account)** - /config/passport.js ja /routes/login.js
* **4.4 AJAX kasutamine** - /profiil tabis "Leia kõik minu sõbrad" nupp teeb AJAX requesti - /public/scripts/profiil.js ja /routes/profiil.js
* **4.6 Võrguühenduseta kasutatav vähemalt osa funktsionaalsust** - Oled avalehel -> eemaldad netiühenduse -> lood sündmuse -> taastad netiühenduse -> värskendad -> sündmus on olemas sinu sündmuste all ja andmebaasis - /public/scripts/index.js ja /routes/index.js
* **4.9 Otsingumootoritele optimeerimine** - /views/layouts/main.handlebars
* **5.2. Külastajate statistika kogumine** - Kogutakse järgmist infot: landing page, landing time ja date, browser, OS; tabis /Statistics kuvatakse popimat brauserit ja OSi, tabelina landing page'ide jaotust, diagrammina külastamiste kellaegade jaotust - /routes/statistics.js ja /public/scripts/statistics.js ja /views/statistics.handlebars

# Jooksvad:
* 
* CSS kehtivus (2p)
* Kujundus, sisu ja loogika on eraldatud (2p)
* 
* Veebilehitsejate tugi (1p)
* Aknasuuruste tugi (1p)
* Heade praktikate järgimine (3p)