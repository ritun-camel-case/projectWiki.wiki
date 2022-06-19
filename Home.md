# 1. Uvod

## 1.1 Namen dokumentacije
Namen dokumentacije je povzeti in opisati projektne specifikacije z:
* Opredelitvijo namena študentskega projekta, vključno s skupinami uporabnikov in njihovimi potrebam
* Opisom rešitve z opredelitvijo načina na katerega projekt naslavlja izpostavljene potrebe
* Predstavitvijo funkcionalih in sistemskih zahtev projekta

## 1.2 Predvideno občinstvo dokumentacije
Dokumentacija je namenjena članom ekipe camel-case za boljšo organiziranost projekta, ter mentorjem in profesorjem na FERI. Vsi omenjeni smo hkrati razvijalci, vodje in snovalci projekta.

## 1.3 Namen uporabe dokumentacije
Dokementacija članom omogoča preprost pregled nad zahtevami projekta, impelentiranimi funkcionalnostmi in ostalimi podrobnostmi projektnega dela.

## 1.4 Obseg dokumentiranega produkta
Z produktom želimo izdelati digitalni dvojček mesta Maribor in v prihodnosti tudi večjega območja Slovenije, ter na njem prikazati in delati s podatki povezanimi z onesnaženostjo zraka. 
Zadane zahteve produkta so tako:
* Implementacija API-ja za pridobivanje podatkov
* Implementacija aplikacije za branje in vrednotenje podatkov s spleta, ter aplikacija za generiranje lastnih podatkov
* Spletno stran za prikaz zbranih podatkov in njihovo analizo
* Lastni jezik za prikaz elementov mesta in merilnikov
* Spletno gostovanje vseh implementiranih programov

## 1.5 Definicije in akronimi
Zaradi obsežnosti in spreminjajočega se okolja, povezanega z izdelavo projekta, ima implementacija tudi nekaj možnih tveganj, ki se jih je potrebno med implementacijo zaveda in kar se da najbolje obvladati.
* Prvo tveganje: Za pridobivanje podatkov smo neposredno vezani na spletne strani in njigove prosto dostopne podatke. V koliko se njihove zahateve za dostop do podatkov spremenijo, ali pa upravljalci strani spremenijo obliko svojih podatkov lahko to negativno vpliva na naše programe. To lahko na koncu privede do nedelovanja in potrebe po ročnih popravkih.
* Drugo tveganje: Za gostovanje zaradi omejenih sredstev uporabljamo brezplačno gostovanje, ki pa ima le omejeno mesečno uporabo. V nasprotnem primeru storitev namreč ne moremo več zagotavljati uporabniku.
* Tretje tveganje: Za gostovanje podatkovne baze zaradi omejenih sredstev uporabljamo brezplačno gostovanje, ki ima le omejene funkcionalnosti. V primeru  večjih potreb ali prometa storitve ne bi mogli več kakovostno zagotavljati, zaradi omejitev sistema.


# 2. Opis projekta

# 2.1 Namen projekta
Namen projekta ekipe camel_case je na čim boljši način pridobiti, analizirati in prikazati podatke o onesnaženosti zraka v Mariboru in njegovi širši okolici. Pridobljene podatke želimo povezati tudi z ostalimi javno dostopnimi podatki o vremenu, prometu, ter splošni onesnaženosti, ter prikazati njihove povezave in medsebojne učinke. Vse podatke želimo tudi jasno prikazati na uporabniku prijazni in uporabni spletni strani, ter jim tako izboljšati življenski standard.

## 2.2 Uporabniki in potrebe
Uporabnike naših storitev lahko glede na njihovo vpletenost v projekt in njihove potrebe razdelimo v 3 skupine:
* Razvijalce
  * Razvijajo programe in implementirajo funkcionalnosti
  * Skrbijo in vzdržujejo delovanje celotnega sistema, ter odrpavljajo napake
  * Dostopajo do vseh funkcionalnosti vseh programov

* Administratorje
  * Vodijo informacije, ki se prikazujejo uporabnikom
  * Dostopajo do naprednih funkcionalnosti kot so delo z generatorji podatkov in nastavitvami spletne strani

* Zunanje uporabnike
  * Uporabljajo spletne strani in storitve za osebne potrebe
  * Dostopajo do vseh javno odprith predelov programov

## 2.3 Predpostavke in odvisnosti
Implementirani deli projekta so, kot opisano v točki 1.5, v veliki meri odvisni od zunajih dejavnikov, spletnih strani in možnosti gostovanja. Pri implementaciji in delovanju programov tako pričakujemo odvisnost od določenih funkcionalnosti.
* Prva odvisnost od spletnih virov s katerih bomo črpali podatke
* Druga odvisnot od orodja MongoDB Atlas, ki nam zatotavlja implementacijo podatkovne baze
* Tretja odvisnost od orodja Heroku, ki nam zagotavlja gostovanje spletne strani

# 3. System Features and Requirements

## 3.1 Functional Requirements

## 3.2 External Interface Requirements

## 3.3 System Features

## 3.4 Nonfunctional Requirements
