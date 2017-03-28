### Testitapaus ID  : 004

  * Testitapauksen suunnittelija: Aapo
  * Testitapauksen hyväksyjä: Aapo
  * Luontipvm : 26.03.2017

### Päivityshistoria

* versio 0.1 - 26.03.2017 - Aapo - testitapaus luotu

### Testitapauksen kuvaus

Opiskelija on jättänyt version opinnäytetyöstään. Ohjaaja haluaa jättää kommenttia sivustolle.

### Lähde testille
Testi suoritetaan osittain seuraavien ominaisuuksien ja vaatimusten mukaan:

[Ominaisuuskuvaus2](https://github.com/Rataas/ohjelmistosuunnittelu/wiki/Ominaisuuskuvaus2)

* REQ005 Keskeneräisen Opinnäytetyön tulee nähdä opiskelija itse, sekä ohjaajat
* REQ006 ohjaajien tulee pystyä jättää kommenttinsa versiosta sivustolle
* REQ007 Sovelluksen tulee ilmoittaa sähköpostilla kun opiskelija tai ohjaaja tekee muutoksia/jättää kommentteja

### Alkutilanne (Pre-state): 

* Opiskelija on jättänyt työnsä sivustolle. Ohjaaja on saanut tästä ilmoituksen ja jättää kommentin työstä.

### Testiaskeleet (Test Steps)


Askel ja odotettu tulos

| Askel | Toiminta | Odotettu lopputulos |  |
|:-:|:-:|:-:|:-:|
| 1 | Opiskelija jättää tiedoston sivustolle | Ohjaaja saa ilmoituksen |
| 2 | Ohjaaja kirjoittaa mielipiteensä kommenttina | Kommentin jättäminen onnistuu | 
| 3 | Kommentti jätettiin onnistuneesti | Opiskelija sai viestin kommentista |

 
### Huomioitava testin aikana

* Tulee käyttää, sekä opiskelijan että ohjaajan tunnuksia, jotta voidaan varmistua jokaisen vaiheen toimivuudesta. Myös reaaliaikaisuus on tärkeää testin jokaisessa vaiheessa.

### Testin lopputilanne (End-State)

Ohjaaja on jättänyt kommenttinsa onnistuneeti, ja opiskelija on saanut tästä ilmoituksen.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: Kommentti jätetty onnistuneesti. Edellämainitut askeleet toteutuneet.
* FAIL: Jokin edellämainituista askeleista tai vaatimuksista ei toteudu.