## Tunnus: TST002

* Suunnittelija: Santeri Kasvi
* Päivämäärä: 29/03/17

### Historia:

| Pvm | Tapahtuma | Hlö |
|-----|-----------|-----|
| 29/03/17 | Testitapaus luotiin | Santeri Kasvi |

## Kuvaus ja tavoite

* Tarkistetaan, että palveluun voidaan lähettää opinnäytetyö
* Tarkistetaan, että palvelu hyväksyy opinnäytetyötiedoston

### Relevanttia

* Ominaisuudet: [Ominaisuus 1](Ominaisuus-1)
* Vaatimustunnukset: TV003, TV010
* Käyttötapaukset: [Käyttötapaus 2](Käyttötapaus-2)

## Testi
### Alkutilanne
* Palveluun on kirjauduttu opiskelijatunnuksilla
* Palvelu on valmis vastaanottamaan opinnäytetyön

### Testiaskeleet

| Askel | Odotettu tulos |
|-------|----------------|
| Lähetä tiedosto, jolla on väärä tiedostopäte järjestelmään | Järjestelmä ei hyväksy tiedostoa |
| Lähetä tiedosto, jolla on sopiva tiedostopääte järjestelmään | Järjestelmä hyväksyy tiedoston |

### Huomioitavaa

* Ei huomioitavaa

### Testin lopputilanne

* Tiedosto on lähetetty järjestelmään

### Onnistumiskriteerit

* PASS: tiedosto hyväksyttiin järjestelmään