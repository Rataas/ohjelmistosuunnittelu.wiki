### Testitapaus ID  : 005

  * Testitapauksen suunnittelija: Aapo
  * Testitapauksen hyväksyjä: Aapo
  * Luontipvm : 26.03.2017

### Päivityshistoria

* versio 0.1 - 26.03.2017 - Aapo - testitapaus luotu

### Testitapauksen kuvaus

Testataan Sovelluksen toimivuutta keskiarvon laskemiseen sekä kaikkien arvioiden jättämiseen jokaisen käyttäjän osalta.

### Lähde testille

Testi on suunniteltu seuraavien ominaisuuden ja sen vaatimusten pohjalta:

* [Ominaisuuskuvaus3](https://github.com/Rataas/ohjelmistosuunnittelu/wiki/ominaisuuskuvaus3)

* REQ008 Valmiiksi merkattun opinnäytetyön tulee nähdä opiskelija sekä kaikki arvioijat
* REQ009 arvioijat saavat sähköpostivahvistuksen onnistuneesta arvioinnista


### Alkutilanne (Pre-state): 

* Opiskelija on jättänyt opinnäytetyönsä ja merkannut sen valmiiksi. Kaikki käyttäjät ovat saaneet tästä ilmoituksen ja ovat valmiita arvioimaan työn.

### Testiaskeleet (Test Steps)

Tämä toimenpide suoritetaan kaikille käyttäjille jotka ovat oikeutettuja arviointiin( Opiskelija, Ohjaaja1, Ohjaaja2, Työnantaja, vertaisarvioija)

Askel ja odotettu tulos

| Askel | Toiminta | Odotettu lopputulos |  |
|:-:|:-:|:-:|:-:|
| 1 | Kirjaudutaan käyttäjänä sisään | Nähdään arviointia vaille oleva työ |
| 2 | Arvioidaan työ | Ohjelma pyytää tarkastamaan arvioinnin | 
| 3 | Lähetetään arviointi | Sovellus hyväksyy arvioinnin ja ilmoittaa sen onnistuneen |
| 4 | Ohjelma laskee arviointien keskiarvon | ohjelma ilmoittaa kaikille työn keskiarvon |

 
### Huomioitava testin aikana

* Kaikkien arvioijien tulee jättää oma arviointinsa. Sovelluksen tulee pystyä laskemaan Keskiarvo, sekä painottaa Ohjaajien arviointia sille määritetyllä tavalla.
### Testin lopputilanne (End-State)

Kaikki ovat jättäneet arvionsa, ja keskiarvo on laskettu onnistuneesti. Opiskelija on saanut ilmoituksen Työnsä arviosta.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: Arviot on jätetty, ja keskiarvo on laskettu onnistuneesti. Lisäksi opiskelija näkee keskiarvon
* FAIL: Joku käyttäjä ei voinut jättää arviota/sovellus ei laskenut keskiarvoa onnistuneesti.