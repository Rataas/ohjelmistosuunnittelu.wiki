# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina]()
* [Sidosryhmät ja profiilikuvaukset]()
* [Sidosryhmäkuva]()
* [Asiakaspolku]()
* [Yleinen käyttötapaus]()
* [Yleiset toiminnalliset vaatimukset]()
* [Yleiset ei-toiminnalliset vaatimukset]()
* [Palvelu MockUp]()
* [Tärkeimmät ominaisuudet]()
* [Julkaisun suunnitelma]()
* [Palvelun/ohjelmiston arkkitehtuuri]()
* [Testaus ja laadunvarmistus]()
* [Lähteet]()

## Johdatus

Kyseessä on vaatimusmäärittely Jyväskylän Ammattikorkeakoululle tehtävästä sovelluksesta minkä on tarkoitus helpottaa, sekä nopeuttaa opinnäytetyön valmistelua ja arviointia opinnäytetyön tekijän sekä arvioijien välillä. Vaatimusmäärittelyn tulee tuoda esille etenkin eri sidosryhmät, käyttötapaukset ja muut toiminnalliset vaatimukset.

### Palvelukuvaus

Tarkoituksena on suunnitella Jyväskylän ammattikorkeakoululle sovellus joka yksinkertaistaa opinnäytetyöhön liittyvää prosessia. Sovelluksen tulisi helpottaa opinnäytetyön laatimista, sekä sen seuraamista ja arviointia arvioijien näkökulmasta.

Sovelluksen tulisi:
* Kerätä henkilötietoja opinnäytetyöhön osallistuvilta henkilöiltä ( opiskelija, toimeksiantaja, opinnäytetyön ohjaajat sekä vertaisarvioija).
* Helpottaa opinnäytetyön seuraamista ohjaajien kannalta. (keskeneräisen työn voi ladata palveluun, mistä ohjaajat voivat sitä tarkastella ja antaa väliarvioita).
* Palvelun tulee pystyä jakamaan opinnäytetyö vaiheittain kaikille, jotka ovat sen tekemiseen osallisina, ja vain heille. 
* Palvelun tulee myöskin helpottaa lopullisen opinnäytetyön arviointia


### Vaatimusmäärittelytyön tilaaja

Karo Saharinen

### Vaatimusmäärittelyn toimittaja

Aapo Ratas

## Asiakastarina
[Kari Koli(Koulutusvastaava)](https://github.com/Rataas/ohjelmistosuunnittelu/wiki/Kari-Koli)

[Karo Saharinen(Toimeksiantaja)](https://github.com/Rataas/ohjelmistosuunnittelu/wiki/Sahka)

[Täti Kukkahattu(ohjaaja)](https://github.com/Rataas/ohjelmistosuunnittelu/wiki/T%C3%A4ti-Kukkahattu)

[Olli Opettaja(ohjaaja)](https://github.com/Rataas/ohjelmistosuunnittelu/wiki/Olli-Opettaja)

[Harri Soikkeli(opiskelija)](https://github.com/Rataas/ohjelmistosuunnittelu/wiki/Harri-Soikkeli)

[Johtaja Turhamuro(Opiskelija)](https://github.com/Rataas/ohjelmistosuunnittelu/wiki/Johtaja-Turhamuro)

## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)

Opinnäytetyöhön tehtyä sovellusta käyttävät pääsääntöisesti:

* Opiskelijat ( opinnäytetyön tekija, sekä vertaisarvioija)

* Opettajat/arvioijat ( ohjaaja 1, joka auttaa työn tekemisessä 18h. Ohjaaja 2, joka opinnäytetyön loppupäässä auttaa vielä 2 tuntia ja kertoo viimeiset parannus ehdotukset.)

* toimeksiantaja

* Koulutusvastaava ( Tarkistaa ja hyväksyy opiskelijan ehdotuksen opinnäytetyön aiheesta)

## Sidosryhmäkuva (Stakeholder map)

![](https://i.imgur.com/jtur9Es.png)

## Asiakaspolku (Customer Journey)



![](https://puu.sh/uGX41/b6c88c0414.png)


## Tuotteen yleisiä vaatimuksia ja rajoituksia (General Requirements and restrictions)




| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| GENREQ001 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| GENREQ002 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| GENREQ003 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| GENREQ004 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| GENREQ005 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 



## Yleiset käyttötapaukset (General Use Cases)



![](https://openclipart.org/image/800px/svg_to_png/28058/cfry-Use-Case.png&disposition=attachment)


## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ001 | Kirjautuminen vain JAMK:in tunnuksilla |  
| REQ002 | Ensimmäisen kirjautumisen yhteydessä luoda uusi ympäristö opinnäytetyölle |
| REQ003 | Liialliset epäonnistuneet kirjautumisyritykset ilmoitetaan ylläpidolle | 
| REQ004 | Valmis/Keskeneräinen opinnäytetyö tulee voida ladata sovellukseen tietokoneelta | 
| REQ005 | Keskeneräisen Opinnäytetyön tulee nähdä opiskelija itse, sekä ohjaajat | 
| REQ006 | ohjaajien tulee pystyä jättää kommenttinsa versiosta sivustolle | 
| REQ007 | Sovelluksen tulee ilmoittaa sähköpostilla kun opiskelija tai ohjaaja tekee muutoksia/jättää kommentteja |
| REQ008 | Valmiiksi merkattun opinnäytetyön tulee nähdä opiskelija sekä kaikki arvioijat | 
| REQ009 | arvioijat saavat sähköpostivahvistuksen onnistuneesta arvioinnista |


## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| NREQ001 | Selainten yhteensopivuus / skaalattavuus | 
| NREQ002 | Kielivaihtoehdot ( suomi,ruotsi,englanti) |  
| NREQ003 | Serverit eivät kuormitu useasta samanaikaisesta käyttäjästä |
| NREQ004 | Jonkinlainen rollback mahdollisuus tai varmuuskopiointi tasa-ajoin |
| NREQ005 | Sovelluksen korjaukset/päivitykset ajoittuvat hiljaisille käyttöajoille (yöt) |


### Suorituskyky? (Performance)


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ001 | Kestää vähintään 100 käyttäjää kerralla (ylittyessä ei kaadu, vaan enintään hidastelee hieman)| 
| REQ002 | Uuden ympäristön luominen tulee tapahtua 10 sekunnissa | 
| REQ003 | Sivustolle lataaminen(työ/kommentit) tulee olla ripeää |  


### Tietoturvavaatimukset



| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ001 | Yhteyden tulee olla salattu | 
| REQ002 | Vain asianomaisilla on oikeus nähdä työ | 
| REQ003 | Varmuuskopiointi päivittäin toiselle serverille | 
| REQ004 | Istunto keskeytyy kun käyttäjä ei ole tehnyt mitään 30 minuuttiin | 
| REQ005 | Kirjautumisen yhteydessä ensimmäisellä kerralla valittu Turvakysymys, johon vain henkilö itse osaa vastata| 

### Käytettävyys

qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora 
incidunt ut labore et dolore magnam aliquam quaerat voluptatem. Ut enim ad minima veniam, 
quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur?

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 


## Palvelu MockUp-prototyyppi



[![](http://i.imgur.com/DXAWohI.png)](https://ninjamock.com/s/TWFMK)


## Tärkeimmät tunnistetut ominaisuudet (Features)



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

![](https://openclipart.org/image/800px/svg_to_png/17266/berteh-flow-diagram-symbols.png&disposition=attachment)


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

![](https://openclipart.org/image/800px/svg_to_png/17266/berteh-flow-diagram-symbols.png&disposition=attachment)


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




*Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely
- | 
| - | -  | - | 
| - | -  | - | 
| - | -  | - | 


