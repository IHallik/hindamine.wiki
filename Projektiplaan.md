# Kasutatavad tehnoloogiaid ja kodeerimiskeeled
* HTML5
* CSS3
* JS + jQuery
* PHP
* MySQL andmebaas

Meie veebileht hakka töötama LAMP stakil (Linux operating system, the Apache HTTP Server, MySQL database, PHP). Linux server, Apache ja PHP tuleb [Heroku]( https://www.heroku.com/) poolt. MySQL andmebaas on Heroku kolmanda osapoole poolt pakutav teenus milleks on [cleardb]( https://elements.heroku.com/addons/cleardb). 
Lokaalses arenduses kasutame [WAMP]( http://www.wampserver.com/en/)-i mis võimaldab kasutada Apache-t, PHP ja MySQL andmebaasi Windowsi masinal.

# Meeskonna ja rolli kirjeldus

# Funktsionaalsus
* Postituse tegemine
* Positutes muutmine
* Postitusele kommenteerimine
* Konto loomine
* Administreerivad tööriistade (postituse/kommentaari kustutamine)

# Etapp 2
Antud etapis tegeleme põhiliselt sellega, et me saaks _front end_ asjad korda nii, et me ei peaks neid enam tulevikus väga muutma(keelte toe, ajax bookmarks ja muu selline). Teiseks muudame andmebassi vastavaks meie projektiga, sellega kaasnevad vajadus muuta PHP koodi. Kui muudatused nii _fron-_ kui ka _back end_-is on tehtud saab ära teha esimesed kaks funktsionaalsusust, milleks oleksid postituse tegemine ja kommenteerimine.

* Andmebaasi muudatused
* Varasema php kokku viimine andmesi muudatustega  
* _Front end_ korralik loomine ja korda seadmine
* Varasema JS ühendamine uue _front end_-iga

#Etapp 3
Esialgne funktsionaalsus on olema kui nüüd lisame kasutajad ja nendega kaasnevad funktsionaalsused, nimelt konto loomine, postituste muutmine ja admin tööriistad.

* Kontode lisamine
* Kontodega seonduvad võimalused
 * Varasemate postituste muutmine
 * Privaatsed postitused
 * Admin kasutaja
 
#Etapp 4
#Etapp 5
#Etapp 6
* Päringute arvu ja mahu piiramine (6p)
* Automaattestid (6p)
* Jõudlustestid (6p)

#Etapp 7
Antud etapi pole hetkel midagi planeeritud. Jätame viimased kaks nädalat polstriks kui midagi peaks halvasti minema.


# Punktid:
## Etapp 2
* jooksvad (12p)
* 40% Funktsionaalsusest (2p)
   * Postituse tegemine
   * Postitusele kommenteerimine
* Javascript-ga lehel muudatuste tegemine vastusena kasutaja tegevustele 

### Lihtsad võtted:
* interaktiivne ehk rakendusesisene abiinfo (1 * 1.4 = 1.4p)

### Keskmise keerukusega võtted:
* Mitmekeelne kasutajaliides (3 * 1.4 = 4.2p)


##Kokku: 19.6p
## Etapp 3
* jooksvad (12p)

### Keskmise keerukusega võtted:
* Autentimine (3 * 1.2 = 3.6p)
* Autoriseerimine (3 * 1.2 = 3.6p)
* AJAX kasutamine (3 * 1.2 = 3.6p)
* Veebilehe sisu esitamine kaardil (3 * 1.2 = 3.6p)

### Keerukamad võtted:
* Autentimine ID kaardiga (6 * 1.2 = 7.2p)

##Kokku: 33.6p
