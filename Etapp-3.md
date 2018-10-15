Kokku 49p

# Jooksvad:
* HTML kehtivus (Validaatoris error: Attribute alt not allowed on element a at this point. Otsingumootoritele optimeerimise punkt 4. olid need alt atribuudid nõutud)(2p)
* CSS kehtivus (2p)
* Kujundus, sisu ja loogika on eraldatud (2p)
* WCAG AAA (2p)
* Veebilehitsejate tugi (1p)
* Aknasuuruste tugi (1p)
* Heade praktikate järgimine (3p)

# Võtted:
* VÕTTE NIMI - KUST LEITAV VEEBILEHEL - KUST LEITAV KOODIS
* **3.3 Agregeeritud andmete esitamine (1.2p)** - /profiil tabis ütleb palju kokku sõpru on - /db/mysql.js
* **3.4 Javascript-ga lehel muudatuste tegemine vastusena kasutaja tegevustele (1.2p)** - http://localhost:5000/test - /public/scripts/test.js
* **3.5. Leheosade hilisem laadimine (1.2p)** - /profiil tabis, kui on profiilipilt üles laetud, siis laeb seda pärast muude asjade laadimist - /public/scripts/profiil.js
* **3.7 AJAX viited (bookmarks) (1.2p)** - /profiil tabis "Leia kõik minu sõbrad" nupu AJAX töötab bookmarkidega - /public/scripts/profiil.js
* **3.8 XML-põhiste keelte kooskasutus (1.2p)** - navbaril logo, /bilanss tabis valem - /views/partials/_navbar.handlebars ja /views/bilanss.handlebars
* **3.9 Meldimise (i.k. log in) järel näidatakse lehte, millele kasutaja soovis minna (1.2p)** - töötab iga lehega - /helpers/auth.js
* **3.10 CDN failide test (1.2p)** - /Statistics tabis proovib graafiku tegemiseks saada skripti lehelt https://canvasjs.com/assets/script/canvasjs.min.js, kui ei tööta, siis lehelt https://cdnjs.cloudflare.com/ajax/libs/canvasjs/1.7.0/canvasjs.js - /public/scripts/statistics.js
* **3.11 Automaatteavitus (1.2p)** - peale regamist saad sisestatud emailile meili - /routes/signup.js
* **3.12 Faililaadimisevorm (1.2p)** - /profiil tabis saad laadida ja eemaldada profiilipilti - /routes/profiil.js
* **4.3 Autentimine (Google Account) (3.6p)** - /config/passport.js ja /routes/login.js
* **4.4 AJAX kasutamine (3.6p)** - /profiil tabis "Leia kõik minu sõbrad" nupp teeb AJAX requesti - /public/scripts/profiil.js ja /routes/profiil.js
* **4.6 Võrguühenduseta kasutatav vähemalt osa funktsionaalsust (3.6p)** - Oled avalehel -> eemaldad netiühenduse -> lood sündmuse -> taastad netiühenduse -> värskendad -> sündmus on olemas sinu sündmuste all ja andmebaasis - /public/scripts/index.js ja /routes/index.js
* **4.9 Otsingumootoritele optimeerimine (3.6p)** - /views/layouts/main.handlebars
* **5.2. Külastajate statistika kogumine (7.2p)** - Kogutakse järgmist infot: landing page, landing time ja date, browser, OS; tabis /Statistics kuvatakse popimat brauserit ja OSi, tabelina landing page'ide jaotust, diagrammina külastamiste kellaegade jaotust - /routes/statistics.js ja /public/scripts/statistics.js ja /views/statistics.handlebars