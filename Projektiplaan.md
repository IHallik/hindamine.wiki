# Kasutatavad tehnoloogiaid ja kodeerimiskeeled
* HTML5
* CSS3
* JS + jQuery
* PHP
* MySQL andmebaas

Meie veebileht hakka töötama LAMP stakil (Linux operating system, the Apache HTTP Server, MySQL database, PHP). Linux server, Apache ja PHP tuleb [Heroku]( https://www.heroku.com/) poolt. MySQL andmebaas on Heroku kolmanda osapoole poolt pakutav teenus milleks on [cleardb]( https://elements.heroku.com/addons/cleardb). 
Lokaalses arenduses kasutame [WAMP]( http://www.wampserver.com/en/)-i mis võimaldab kasutada Apache-t, PHP ja MySQL andmebaasi Windowsi masinal.


# Meeskonna ja rolli kirjeldus

Liiked:
* Innar Hallik 
* Mariana Urvik
* Oliver Vinkel

Meie meeskonnas tegeleb back-endiga kõige rohkem Innar. Front-endiga Mariana ja Oliver. 
See pole paika seatud rangelt - ülesanded plaanime jagada võrdselt.
Ametlik projektijuht puudub.
Ülesannete jaoks loome peatselt taskid ning jagame need ära. 
Projektile plaanime kulutada nii palju aega, et peaksime tähtaegadest kinni. Planeerime panustada rohkem aega projekti alguses 4 etappi.
Arendamine toimub suuremas osas eraldi - vastavalt vajadusele arendame ka koos.

# Funktsionaalsus
* Postituste tegemine
* Postituste muutmine
* Postituste kommenteerimine
* Konto loomine
* Administreerivad tööriistade (postituse/kommentaari kustutamine)


_Kuna 2 tiimi liiget peavad see semester ka lõputööd tegema, planeerisime suurema osa projektist esimeseks neljaks etapiks._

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
Antud etapi pole hetkel midagi planeeritud. Jätame viimased etappid polstriks kui midagi peaks halvasti minema.

# Punktid
### etapp 1
* Andmete salvestamine andmebaasi – 1.6
* Andmebaasi andmete esitamine (sh. JOIN lause) – 1.6
* Agregeeritud andmete esitamine – 1.6
* Andmete surumine (st. data push) – 4.8
* AJAX kasutamine – 4.8
* Rakenduse ülesseadmine testkeskkonda(tähtajaline, 2. etapp)  - 7.2
* Rakenduse koodirepositooriumi üles seadmine -1
* Prototüüp – 3 
* Projektiplaan – 6

#### kokku: 31.6
### etapp 2
* Jooksvad – 12
* Javascript-ga lehel muudatuste tegemine vastusena kasutaja tegevustele – 1.4
* Leheosade hilisem laadimine – 1.4
* interaktiivne ehk rakendusesisene abiinfo– 1.4
* AJAX viited (bookmarks) – 1.4
* CDN failide test  – 1.4
* Võrguühenduseta kasutatav vähemalt osa funktsionaalsust - 4.2
* mitmekeelne kasutajaliides - 4.2
* funktsionaalsus - 2

#### kokku: 29.4

### etapp 3
* Jooksvad – 12
* Meldimise - 1.2
* Autentimine - 3.6
* Veebilehel sisu esitamine kaardil - 3.6
* XML-põhiste keelte kooskasutus – 3.6
* Autoriseerimine – 3.6
* Funktsionaalsus - 3

#### Kokku: 30.6
### etapp 4
Selles ettapis teeme ära keerukamada asjad mis on mõeldud kuuendaks etappiks.
* Jooksvad – 12
* Päringute arvu ja mahu piiramine  (tähtajaline, 6. etapp) -8.4
* Automaattestid (tähtajaline, 6. etapp) - 8.4
* Jõudlustestid (tähtajaline, 6. etapp) - 8.4

#### Kokku: 37.2

### etapid 5-7
* Jooksvad 12

#### Kokku: 36
## Kokku: 164.8