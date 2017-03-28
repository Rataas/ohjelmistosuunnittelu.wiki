### Testitapaus ID  : 001

  * Testitapauksen suunnittelija: Aapo Ratas
  * Testitapauksen hyväksyjä: Aapo Ratas
  * Luontipvm : 26.03.2017

### Päivityshistoria

* versio 0.1 - 26.03.2017 - Aapo - testitapaus luotu

### Testitapauksen kuvaus

Pyritään kirjautumaan onnistuneesti Opinnäytetyön sivustolle JAMK:in tunnuksilla.

### Lähde testille

Minkä pohjalta testi on suunniteltu?

Testi on suunniteltu Käyttötapauksen 1 ja sen vaatimusten pohjalta:

[Käyttötapaus1](https://github.com/Rataas/ohjelmistosuunnittelu/wiki/K%C3%A4ytt%C3%B6tapaus1)

### Alkutilanne : 

* Käyttäjällä tulee olla voimassa olevat JAMK:in tunnukset.

### Testiaskeleet (Test Steps)


Askel ja odotettu tulos

| Askel | Toiminta | Odotettu lopputulos |  |
|:-:|:-:|:-:|:-:|
| 1 | Kirjaudutaan sivustolle JAMK:in tunnuksilla | Kirjautuminen onnistunut / ympäristö luotu|
| 2 | Kirjaudutaan sivustolle väärillä tunnuksilla | Kirjautuminen epäonnistunut |   
 
### Huomioitava testin aikana

Palvelun tulee saada tiedot JAMK:in tunnuksista ja rajoittaa kirjautuminen niille käyttäjille. Kirjainkoot tulee ottaa huomioon.

### Testin lopputilanne (End-State)


### Testin tulos (Pass/Fail Criteria):

* PASS: Kirjautuminen onnistuu vain JAMK:in tunnuksilla, lisäksi ympäristö luotu onnistuneesti
* FAIL: Kirjautuminen ei onnistu JAMK:in tunnuksilla, tai kirjautuminen onnistuu myös muilla kuin JAMK:in tunnuksilla.