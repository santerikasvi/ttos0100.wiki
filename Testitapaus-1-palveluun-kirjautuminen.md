## Tunnus: TST001

* Suunnittelija: Santeri Kasvi
* Päivämäärä: 29/03/17

### Historia:

| Pvm | Tapahtuma | Hlö |
|-----|-----------|-----|
| 29/03/17 | Testitapaus luotiin | Santeri Kasvi |

## Kuvaus ja tavoite

* Tarkistetaan, että palveluun voidaan kirjautua oikeilla tunnuksilla
* Tarkistetaan, että palvelu ei salli vääriä tunnuksia

### Relevanttia

* Ominaisuudet: [Ominaisuus 1](Ominaisuus-1)
* Vaatimustunnukset: TV003, TTV001, SKV002
* Käyttötapaukset: [Käyttötapaus 1](Käyttötapaus-1)

## Testi
### Alkutilanne
* Palvelun kirjautumissivu on saatavilla
* Palvelussa on saatavilla testaustunnukset

### Testiaskeleet

Onnistunut kirjautuminen
| Askel | Odotettu tulos |
|-------|----------------|
| Kirjoita tunnuksen nimi annettuun kenttään | asd |
| Paina "Kirjaudu sisään"-nappulaa | Palvelu pyytää antamaan salasanan |
| Kirjoita salasana annettuun kenttään | |
| Paina "Kirjaudu sisään"-nappulaa | Palveluun kirjautuminen onnistuu. Palvelu avaa pääsivun |

Epäonnistunut kirjautuminen
| Askel | Odotettu tulos |
|-------|----------------|
| Kirjoita tunnuksen nimi annettuun kenttään | asd |
| Kirjoita väärä salasana annettuun kenttään | |
| Paina "Kirjaudu sisään"-nappulaa | Palvelu antaa virheilmoituksen väärästä salasanasta |

### Huomioitavaa

* Kirjautumisen ei tule kestää useampaa sekuntia

### Testin lopputilanne

* Palveluun on kirjauduttu testitunnuksen oikealla salasanalla

### Onnistumiskriteerit

* PASS: palveluun on kirjauduttu
* PASS: palvelu pyysi salasanaa silloin kun sitä ei oltu annettu
* PASS: palvelu ei sallinut kirjautumista väärällä salasanalla