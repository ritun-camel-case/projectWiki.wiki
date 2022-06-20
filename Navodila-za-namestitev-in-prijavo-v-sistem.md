Spodaj so opisana navodila za uporabo storitev in namestitev sistema. Navodila so razdeljena po skupinah uporabnikov za lažje iskanje in organiziranost.

# 1. Zunanji uporabniki
Vsi zunanji uporabniki lahko dostopajo le do javnih vsebin na spletni strani.

## 1.1 Spletna storitev (javni dostop)
Uporabniki v kateremkoli brskalniku odprejo spletno stran in dostopajo do vseh strani. Prijava je za njih onemogočena, saj ni možnosti za ustvarjanje uporabniškega računa.
```
Spletna stran: https://rit-un-camelcase.herokuapp.com/
```

# 2. Administratorji
Administratorji lahko dostopajo tako do javnih in zaklenjenih vsebin na spletni strani in do programa za pridobivanje in generacijo podatkov.

## 2.1 Spletna storitev (admin dostop)
Administratorji v kateremkoli brskalniku odprejo spletno stran in dostopajo do vseh javnih strani.
```
Spletna stran --> https://rit-un-camelcase.herokuapp.com/
```
Ob kliku na gumb `Login` (prijava) se z uporabniškim imenom in geslom prijavijo v svoj račun. Slednje jim, na strani `Admin panel`, omogoči dostop do administracijskih nastavitev za spletno stran, ki vključujejo različne grafične in vsebinske možnosti.
```
Prijava v portal        --> https://rit-un-camelcase.herokuapp.com/login.html
Administracijski portal --> https://rit-un-camelcase.herokuapp.com/adminpanel.html
```

## 2.2 Program za pridobivanje in generacijo podatkov (admin dostop)
Program je v ozadju napisan v programskem jeziku Python, grafični vmesnik pa je ustvarjen v programskem jeziku Kotlin.

Zahtevane predhodne inštalacije:
* Programski jezik [Python](https://www.python.org/downloads/)
* Programski jezik Java, orodje [JDK 15](https://www.oracle.com/java/technologies/javase/jdk15-archive-downloads.html)
* Razvojno/izvajalno okolje [IntelliJ IDEA](https://www.jetbrains.com/idea/download/)

Kloniramo projekt in se prestavimo v pravo mapo.
```
$ git clone https://github.com/ritun-camel-case/project
$ cd []
```
Odpremo projekt s pomočjo IntelliJ. Pri tem smo pozorni, da uporabljamo `Java JDK version 15.x`. Ko IntelliJ naloži vse potrebne elemente zaženemo program, ki se nahaja v `./src/main/kotlin/Main.kt`, s pomočjo zelene puščice (run) desno zgoraj, ali v programu zraven `main()` funkcije.

Oba programa se zaganjata s pomočjo grafičnega vmesnika, ki v ozadju opravi celoten postopek.


# 3. Razvijalci/Programerji
Razvijalci lahko dostopajo do vseh elementov projekta in njegove programske kode.

## 3.1 Spletna storitev
Razvijalci lahko poleg popolnega dostopa do spletne strani (administratorski dostop), dostopajo tudi do programske kode in urejajo implementacijo.

Zahtevane predhodne inštalacije:
* Programski jezik [NodeJS](https://nodejs.org/en/download/) (Preverjeno z verzijo `v14.17.6`)
* _Samo za testiranje: [MongoDB Compass](https://www.mongodb.com/try/download/compass)_
* Spletno orodje za podatkovne baze [MongoDB Atlas](https://account.mongodb.com/account/login)
* Razvojno/izvajalno okolje, priporočeno [Visual Studio Code](https://code.visualstudio.com/Download)

Kloniramo projekt in se prestavimo v pravo mapo. Nato odpremo projekt s pomočjo orodja Visual Studio code.
```
$ git clone https://github.com/ritun-camel-case/project
$ cd []
```
Po uspešnem odprtju inštaliramo projekt z ukazom.
```
$ npm install
```
Projektu moramo dodati še `.env` datoteko in mapo `private`, ki zaradi varnosti na portalu GitHub nista objavljeni
```
### .env file ###
DATABASE_URL=[link]
GOECODER_PROVIDER=mapquest
GEOCODE_API_KEY=[key]
```
```
### private repository ###
adminprefs
    colors.txt --> contains color codes
    location.txt --> contains map location information
private.key --> contains private encoding key
```
Program zaženemo z ukazom `run`. Program uporablja tudi orodje `nodemon`, ki nam omogoča vnovični zagon ob spremembi kode.
```
$ npm run devStart
```

## 3.2 Program za pridobivanje in generacijo podatkov
Program je v ozadju napisan v programskem jeziku Python, grafični vmesnik pa je ustvarjen v programskem jeziku Kotlin.

Zahtevane predhodne inštalacije:
* Programski jezik [Python](https://www.python.org/downloads/)
* Programski jezik Java, orodje [JDK 15](https://www.oracle.com/java/technologies/javase/jdk15-archive-downloads.html)
* Razvojno/izvajalno okolje [IntelliJ IDEA](https://www.jetbrains.com/idea/download/)

Kloniramo projekt in se prestavimo v pravo mapo.
```
$ git clone https://github.com/ritun-camel-case/project
$ cd []
```
Odpremo projekt s pomočjo IntelliJ. Pri tem smo pozorni, da uporabljamo `Java JDK version 15.x`. Ko IntelliJ naloži vse potrebne elemente lahko delamo na in zaženemo program, ki se nahaja v `./src/main/kotlin/Main.kt`, s pomočjo zelene puščice (run) desno zgoraj, ali v programu zraven `main()` funkcije.

V orodju lahko prav tako urejamo in popravljamo programa za pridobivanje in generacijo podatkov. Program za generacijo podatkov se imenuje `AirPollutionRandomGenerator.py`, program za pridobivanje podatkov pa `AirPollutionXMLScrapper.py`. Oba se nahajata v osnovni mapi `./`.

## 3.3 Instalacija programa na Heroku
Spletno storitev moramo za dostop vseh uporabnikov vzpostaviti na spletni storitvi Heroku.

Zahtevane predhodne inštalacije:
* Orodje [Docker](https://www.docker.com/products/docker-desktop/)
* Orodje [Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli#install-the-heroku-cli)
* Dostop do portala [Heroku](https://id.heroku.com/login)

Odpremo osnovni repozitorij spletnega vmesnika in sledimo navodilom spodaj. V kolikor repozitorija še nimamo, sledimo navodilom pod točko 3.1.

Preverimo, da se v repozitoriju nahajata datoteki `Dockerfile` in `.dockerignore`. V kolikor jih nimamo, jih dodamo z spodnjo vsebino
```
### Dockerfile ###
# syntax=docker/dockerfile:1
FROM node:12.18.1
WORKDIR /app
COPY ["package.json", "package-lock.json*", "./"]
RUN npm install
COPY . .
CMD [ "node", "server.js" ]
```
```
### .dockerignore ###
node_modules
```
Izdelamo nov repozitorij slike. Z ukazom lahko naknadno tudi posodobimo že zgrajen image, pri čemer docker znova naloži le 
posodobitve v projektu.
```
docker build -t rit-un-camelcase-developer .
```
Preverimo pravilno vzpostavitev in testno zaženemo program.
```
docker images
docker run -it -p 7001:3000 rit-un-camelcase
```

Nadaljujemo z dodajanjem ustvarjene slike na Heroku. 

Najprej se prijavimo v heroku račun in v željen container.
```
heroku:login
heroku container:login
```
Nato zgradimo sliko in jo naložimo v register, ter jo sprostimo na Heroku.
```
heroku container:push web --app rit-un-camelcase
heroku container:release web --app rit-un-camelcase
```

Aplikacijo smo tako uspešno naložili na Heroku. Zaženemo jo lahko v brskalniku, ali z ukazom `heroku open`.
```
heroku open -a rit-un-camelcase
```

## 3.4 Zagon lastnega jezika
Program je v napisan v programskem jeziku Kotlin, ter uporablja konzolo za svoje delovanje.

Zahtevane predhodne inštalacije:
* Programski jezik Java, orodje [JDK 15](https://www.oracle.com/java/technologies/javase/jdk15-archive-downloads.html)
* Razvojno/izvajalno okolje [IntelliJ IDEA](https://www.jetbrains.com/idea/download/)
* Orodje [GeoJSON.io](https://geojson.io/#map=2/20.0/0.0) oz. [GeoJSON.org](https://geojson.org/)

Kloniramo projekt in se prestavimo v pravo mapo.
```
$ git clone https://github.com/ritun-camel-case/project
$ cd []
```
Odpremo projekt s pomočjo IntelliJ. Pri tem smo pozorni, da uporabljamo `Java JDK version 15.x`. Ko IntelliJ naloži vse potrebne elemente zaženemo program, ki se nahaja v `./src/main/kotlin/Main.kt`, s pomočjo zelene puščice (run) desno zgoraj, ali v programu zraven `main()` funkcije.

Rezultat programa se prikaže v konzoli. Dodatno testiranje nad podatki je možno z orodjem [GeoJSON.io](https://geojson.io/#map=2/20.0/0.0), ki vrnjene podatke prikaže na svetovnem zemljevidu.