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
Tegime ära, aga Pingdom leiab, et saab veel paremini.
### Expires headers
Tegime ära, aga Pingdom ei arva nii.
![](https://i.imgur.com/DfjDqtZ.png)
### Üleslaetud pildid salvestatakse suurusega 200x200 px.
![Üleval optimiseeritud pilt, all ilma optimisatsioonita.](https://i.imgur.com/4ZVAgxD.png)

## Tegemata jäetud optimisatsioonid:
### Use a Content Delivery Network (CDN)
Tegelikult tuleb juba osa content CDN-st.
### Eliminate render-blocking resources
Nõudis css-i ja js-i inline kirjutamist seega seda ei teinud.

# Pärast optimeerimist:
## Pingdom
Skoor +1, loadtime -268ms, page size -9KB
![](https://i.imgur.com/taSKyX4.png)
## PageSpeed
Skoor +1
First Contentful Paint +0.1s
![](https://i.imgur.com/ADfE10l.png)
![](https://i.imgur.com/LeErM0T.png)