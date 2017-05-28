Tesimiseks kasutamae [assertible](https://assertible.com/).

Teenus võimaldab teha HTML requeste ja vaadata nende sisu, alates Status code'ist kui HTML validatsioonini.

Kasutame tegime 7 erinevat testi.

![tests](https://imgur.com/v4IMRrZ)

Testidest 3 kontrollivad HTML lehteded laadimist ja nended korreksust, 3 testivad, kas andmebaas vastab infoga GET requestidele ja üks saadab POST requesti ning selle järel GET requesti, et näha kas POST request oli edukas.

See katab kogu praegust saiti töötamiseks vajalikke resurrse. Testid jooksevad peale git pushi tegemist ja kui midagi peaks valesti olema siis saada asserible sllest infot.