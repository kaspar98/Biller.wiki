# Eesmärgid:
* Kiirem lehe laadimisaeg
* Kiirem lehe kuvamisaeg
* Edastavate andmemahtude (bandwidth) vähendamine
* **Salvestatavte andmemahtude (storage) vähendamine**
* Serveri koormuse vähendamine

# Enne optimiseerimist:
## Pingdom
![](https://i.imgur.com/sW8WXj2.png)
![](https://i.imgur.com/BSYRNfo.png)
## PageSpeed
![](https://i.imgur.com/ye69jFu.png)
![](https://i.imgur.com/j3woHBa.png)
![](https://i.imgur.com/1bG8Jaa.png)

# Optimisatsioonid:
## Soovitatud optimisatsioonid:
* Use a Content Delivery Network (CDN)
* Compress components with gzip
* Add Expires headers
* Eliminate render-blocking resources

## Tehtud optimisastsioonid:
### Compression
tegime ära, aga Pingdom leiab, et saab veel paremini.
### Expires headers
tegime ära, aga Pingdom ei arva nii.
### Üleslaetud pildid salvestatakse suurusega 200x200 px.
![Üleval optimiseeritud pilt, all ilma optimisatsioonita.](https://i.imgur.com/4ZVAgxD.png)

## Tegemata jäetud optimisatsioonid:
### Use a Content Delivery Network (CDN)
Tegelikult tuleb juba osa content CDN-st, aga 
### Eliminate render-blocking resources
Nõudis css-i ja js-i inline kirjutamist seega seda ei teinud.

# Pärast optimeerimist:
## Pingdom
![](https://i.imgur.com/taSKyX4.png)
## PageSpeed
![](https://i.imgur.com/JYd6hNh.png)
![](https://i.imgur.com/UM2Bk0E.png)