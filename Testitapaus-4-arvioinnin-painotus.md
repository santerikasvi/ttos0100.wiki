## Tunnus: TST004

* Suunnittelija: Santeri Kasvi
* Päivämäärä: 29/03/17

### Historia:

| Pvm | Tapahtuma | Hlö |
|-----|-----------|-----|
| 29/03/17 | Testitapaus luotiin | Santeri Kasvi |

## Kuvaus ja tavoite

* Tarkistetaan, että annetut arvioinnit painotetaan oikein

### Relevanttia

* Ominaisuudet: [Ominaisuus 2](Ominaisuus-2)
* Vaatimustunnukset: TV003, TV008, TV009
* Käyttötapaukset: [Käyttötapaus 1](Käyttötapaus-1)

## Testi
### Alkutilanne
* Palveluun on kirjauduttu testiopiskelijatunnuksilla
* Palveluun on lähetetty opinnäytetyö
* Opinnäytetyön on arvioinut kaikki arvioijat

### Testiaskeleet

| Askel | Odotettu tulos |
|-------|----------------|
| Tarkista opinnäytetyön statussivu | Sivulta huomataan, että työn on arvioinut kaikki arvioijat |
| Tarkista painotettu arvosana | |

### Huomioitavaa

* Järjestelmän tulee laskea painotus oikein

### Testin lopputilanne

* Sivulla on työn lopullinen arvosana

### Onnistumiskriteerit

* PASS: järjestelmä näyttää lopullisen arvosanan
* PASS: järjestelmä laskee painotetun arvosanan oikein