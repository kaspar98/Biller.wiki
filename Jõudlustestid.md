Jõudlustestide sooritamiseks kasutasime teenust [loadimpact](https://loadimpact.com).

Testid toimusid 15 minutit, kus esimese minutiga lisandus lehele kuni 20 kasutajat. Testiti avalehte, sisselogimist, sündmuse lisamist, bilansilehte, profiili, kasutajate otsimist, statistikalehte ning väljalogimist. Tegevused toimusid 10-sekundiliste intervallidega. Testimise käigus ei tekkinud vigu.

![](https://i.imgur.com/zRkPoze.png)

Kui vaadata testiperioodi algust, siis paistab, et kasutajate lisandumine ei tekitanud lehele probleemselt palju lisakoormust. Vahepeal tekkisid graafikusse imelikud tõusud, mis olid nähtavad ka eelnevatel testidel, kus avalehte refreshiti iga 10 sekundi tagant.

![](https://i.imgur.com/pRzr2Dg.png)

Tabelist on näha, et paljudel lehtedel oli keskmine päringute vastamise aeg vahemikus 12-34ms. 63ms läks aega statistika lehel ja 188s läks sisselogimisel. Sisselogimisel oli ka kõige suurem miinimum aeg: 121ms.