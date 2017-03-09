# Vaatimusmäärittely

## Sisällysluettelo

* [Asiakastarina](https://github.com/K1542/K1542/wiki/Vaatimusm%C3%A4%C3%A4rittely#asiakastarina)
* [Sidosryhmät ja profiilikuvaukset](https://github.com/K1542/K1542/wiki/Vaatimusm%C3%A4%C3%A4rittely#asiakastarina)
* [Sidosryhmäkuva](https://github.com/K1542/K1542/wiki/Vaatimusm%C3%A4%C3%A4rittely#sidosryhm%C3%A4kuva-stakeholder-map)
* [Asiakaspolku](https://github.com/K1542/K1542/wiki/Vaatimusm%C3%A4%C3%A4rittely#asiakaspolku-customer-journey)
* [Yleinen käyttötapaus](https://github.com/K1542/K1542/wiki/Vaatimusm%C3%A4%C3%A4rittely#yleiset-k%C3%A4ytt%C3%B6tapaukset-general-use-cases)
* [Yleiset toiminnalliset vaatimukset](https://github.com/K1542/K1542/wiki/Vaatimusm%C3%A4%C3%A4rittely#palveluun-liittyv%C3%A4t-toiminnalliset-vaatimukset-functional-requirements)
* [Yleiset ei-toiminnalliset vaatimukset](https://github.com/K1542/K1542/wiki/Vaatimusm%C3%A4%C3%A4rittely#palveluun-liittyv%C3%A4t-ei-toiminnalliset-vaatimukset-non-functional-requirements)
* [Palvelu MockUp](https://github.com/K1542/K1542/wiki/Vaatimusm%C3%A4%C3%A4rittely#palvelu-mockup-prototyyppi)
* [Tärkeimmät ominaisuudet](https://github.com/K1542/K1542/wiki/Vaatimusm%C3%A4%C3%A4rittely#t%C3%A4rkeimm%C3%A4t-tunnistetut-ominaisuudet-features)
* [Julkaisun suunnitelma](https://github.com/K1542/K1542/wiki/Vaatimusm%C3%A4%C3%A4rittely#julkaisun-suunnitelma)
* [Palvelun/ohjelmiston arkkitehtuuri](https://github.com/K1542/K1542/wiki/Vaatimusm%C3%A4%C3%A4rittely#palvelunohjelmiston-arkkitehtuuri)
* [Testaus ja laadunvarmistus](https://github.com/K1542/K1542/wiki/Vaatimusm%C3%A4%C3%A4rittely#testauksen-vaatimukset-testing-requirements)
* [Lähteet](https://github.com/K1542/K1542/wiki/Vaatimusm%C3%A4%C3%A4rittely#dokumentit-standardit-ja-l%C3%A4hteet)

## Johdatus

---------------------

### Palvelukuvaus

Parannetaan opinnäytetyön arviointijärjestelmää.

### Vaatimusmäärittelytyön tilaaja

Koulutusvastaava Karo Saharinen.

### Vaatimusmäärittelyn toimittaja

Opiskelija Jani Järvinen.
  
## Asiakastarina

Opiskelija aloittaa opinnäytetyön suunnittelun. Hän hyväksyttää opinnäytetyön aiheen koulutusvastaavalla, josta asia lähtee rullaamaan eteenpäin tai takaisin suunnittelupöydälle.

## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)


[Opiskelija](https://github.com/K1542/K1542/wiki/Olli-Opiskelija)  
####Opiskelija, pääasiallinen asiakas. On alkamassa tekemään opinnäytetyötä.

[Koulutusvastaava](https://github.com/K1542/K1542/wiki/Ville-Hermanni)  
####Koulutusvastaava, palvelun käyttäjä, odottaa innolla uutta järjestelmää.

[Opettaja](https://github.com/K1542/K1542/wiki/Onni-Opettaja)  
####Opettaja, asiakas jonka työ helpottuu uuden järjestelmän myötä.

[Yrittäjä](https://github.com/K1542/K1542/wiki/Peter-Vesterbacka)  
####Yrittäjä, ei malta odottaa että pääsee lukemaan opiskelijoiden opinnäytetöitä ja nauramaan niille.

[Opettaja](https://github.com/K1542/K1542/wiki/Heli-Pouttu)  
####Opettaja, toimii toisena ohjaajana opinnäytetöille.

## Sidosryhmäkuva (Stakeholder map)

----------------------------

![](https://github.com/K1542/K1542/blob/master/sidosryhmakartta.png)

## Asiakaspolku (Customer Journey)

![](https://github.com/K1542/K1542/blob/master/Untitled%20Diagram.png)

## Tuotteen yleisiä vaatimuksia ja rajoituksia (General Requirements and restrictions)

Palvelun on oltava helppokäyttöinen ja näkörajoitteisille toimiva.

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| GENREQ001 | Yksityisyys | Sisäänkirjautuminen | JAMK | 
| GENREQ002 | Sähköposti ilmoitukset | Ilmoitukset | JAMK | 
| GENREQ003 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| GENREQ004 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| GENREQ005 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 

## Yleiset käyttötapaukset (General Use Cases)

Opiskelija tekee opinnäytetyötä, uploadaa päivitettyä versiota nettiin josta ohjaava opettaja käy antamassa väliarvioita.

![](https://github.com/K1542/K1542/blob/master/Use%20case%201.png)

Opettaja saa ilmoituksen palvelusta, että opiskelija on päivittänyt opinnäytetyötä. Opettaja kirjautuu palveluun, näkee uudet tiedostot joita ei ole arvioinut, aukaisee tiedoston ja arvioi sen.
## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)

-------------------------

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ001 | Sähköposti-ilmoitukset | Mikä osa-alue | Kuka vastaa | 
| REQ002 | Opettajalle sisäänkirjauduttua päivitetyt tiedostot | Mikä osa-alue | Kuka vastaa | 
| REQ003 | Tiedoston poisto | Mikä osa-alue | Kuka vastaa | 
| REQ004 | Tiedostoa poistettaessa varmistus | Mikä osa-alue | Kuka vastaa | 
| REQ005 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 

## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)

---------------------------------------

### Suorituskyky? (Performance)

------------------

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Latausajat alle 2 sekuntia | Suorituskyky | Kuka vastaa | 
| REQ00x | Vaatimus? | Suorituskyky | Kuka vastaa | 
| REQ00x | Vaatimus? | Suorituskyky | Kuka vastaa | 

### Luotettavuus?

--------------------------------

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Varmuuskopiot upatuista tiedostoista | Luotettavuus | Kuka vastaa | 
| REQ00x | UPS-suojat palvelimessa | Luotettavuus | Kuka vastaa | 

### Tietoturva?

Palveluun kirjaudutaan opiskelija/opettaja-tunnuksilla. Työmaailman edustajille voidaan luoda omat tunnukset.

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ001 | Sisäänkirjautuminen | Tietoturva | Kuka vastaa | 
| REQ002 | HTTPS-yhteys | Tietoturva | Kuka vastaa | 

### Käytettävyys

--------------------------------

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Värimaailma värisokeille | Käytettävyys | Web-designer | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 

## Palvelu MockUp-prototyyppi

##[Prototyyppi](https://www.fluidui.com/editor/live/preview/p_8XUpTo4SGkIsA3J2wLQv1dppueau9mlr.1487861557233)



## Tärkeimmät tunnistetut ominaisuudet (Features)

-------------------------------------

| Ominaisuus | Prioriteetti | Muuta |
| :-: | :-: | :-: |
| [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 5](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 6](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 7](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |

## Julkaisun suunnitelma

| Aika + Ominaisuuus | Kuvaus | Vastuu | Prioriteetti |
|:-:|:-:|:-:|:-:|
| 1.1.201x [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 1.4.201x [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 15.4.201x [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 5.5.201x [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |

# Palvelun/ohjelmiston arkkitehtuuri 

### Yleinen sijoittelunäkymä (Deployment diagram )



# Arkkitehtuuriin/teknologiaan liityvät vaatimukset

### Ylläpito (Maintenance)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Yllläpito | Kuka vastaa | 
| REQ00x | Vaatimus? | Tekninen | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 

### Yleinen tietokantakuvaus (Database ER-diagram)

ER-kaavio



# Testauksen vaatimukset (Testing requirements)

### Testattavuus

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 

# Tunnistetut riskit ja testikohteet

  * Riski -> Testaustarve
  * Vaatimus -> Testaustarve

### Dokumentit, standardit ja lähteet

---------------------------------

*Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely
- | 
| - | -  | - | 
| - | -  | - | 
| - | -  | - | 