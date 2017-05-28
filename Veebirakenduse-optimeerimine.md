# Back end
Põhiline optimeerimine, mis on tehtud serveri poolel on andmete salvestamine serverisse. Andmeid ei võeta andmebaasist vaid serverist, põhiline motivatsioon kasutada sellist lahendust oli limiteeritud ühendused arv andmebaasile. Lisaks sellele on andmed juba hoitud formaadis mida brauser oskab kasutada(json). 

Andutu lahendus teeb asju kiiremaks, aga kui saiti oleks suurem kasutajaskond antud lahendus ei suudaks anda positiivset tulemust. Praegu hoiame andmeid lihtsalt tekstifialis, suurema kasutajaskonnaga tuleks see asendada mõne dünaamilisema lahendusega. Õnneks see lahendus on siiski toimiv söögikohtade hoidmiseks, kuna need on enamus ajast staatilised.
# Front end
Kuna projektil pole suurt front endi siis võimalikud optimeerimised on suhteliselt väiksed. Andmete laadimiseks serveris kasutame AJAX’it, niiet need laetakse peale JS sisse laadimist tausta protsessina.

## Testimine
Kasutasime [Google PageSpeed Insights](https://developers.google.com/speed/pagespeed/insights/)’i. Teenus laeb veebilehe sisse ja pakub soovitusi.

### Cache päiste kasutamine
Kahjuks seda me ei saa teha, kuna [heroku](https://devcenter.heroku.com/articles/http-caching) ei võimalda seda teha php back end'i puhul.
Kui see oleks võimalik siis võiks kasutada seda järgmistel failidel: header.html, footer.html, ref.css ja script.js

### Serveri poolne kokku pakkimine
Heroku võimaldab selle tegemist, aga teades, kui ebastabiilne on Hekoku ei hakkanud sellega riskima.
Lissaks sellele pakkisime kokku [JS](https://github.com/IHallik/hindamine/blob/master/scripts/script-min.js).

# Tulemused
Kuna Heroku ei võimalda teha palju siis muudatused väga ei muutnud saiti poolt antavat hinnangut, mobili rating läks 66 pealt 83 peale ja arvuti 86 pealt 93 peale.