## Sisällysluettelo

* [Asiakastarina](#asiakastarina)
* [Sidosryhmät, asiakaspolku ja profiilikuvaukset](#sidosryhmät-asiakaspolku-ja-profiilikuvaukset)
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

Tämä dokumentti kuvaa opinnäytetyöarviointijärjestelmäpalvelua. Dokumentin tarkoitus on kuvata palvelua tarpeeksi hyvin, jotta siitä voidaan luoda oikea implementti.

### Palvelukuvaus

Palvelun tarkoitus on sallia opinnäytetöiden elektroninen arviointi sekä siihen littyvien vaatimuksien saavuttaminen ja helpottaminen.

Palvelun käyttö tapahtuu verkossa. Palvelu on eniten käytössä vasta silloin, kun opiskelijan kirjoittama opinnäytetyö on arviointivaiheessa.

Palvelun käyttö alkaa silloin, kun opiskelijalle määrätään arvioijat. Palveluun merkataan opiskelijaa vastaavat arvioijat sekä muut mahdolliset työhön liittyvät henkilöt. Kun opiskelija lähettää työnsä palveluun, se annetaan saataville jokaiselle arvioijalle. Tässä vaiheessa opiskelijan tarvitsee vain odottaa lopullista arvosanaa.

Palvelun suurin hyöty on sen nykyaikaisuus. Se sijaitsee kokonaan verkossa, eikä vaadi prosessin aikana yhtään paperityötä.

### Vaatimusmäärittelytyön tilaaja

Karo Saharinen.

### Vaatimusmäärittelyn toimittaja

Santeri Kasvi.

## Asiakastarina

Opiskelija Pentti on saanut opinnäytetyönsä miltei valmiiksi (esim. versio 0.99), joten hän haluaa saada sen arvioitua. Pentti kirjautuu opinnäytetyöarviointijärjestelmään, ja lähettää työnsä. Työstä lähetetään kopiot jokaiselle työn arvioijalle, jotka käyvät työn läpi ja antavat oman arvosanansa. Antamat arvosanat painotetaan ja niistä otetaan keskiarvo.

## Sidosryhmät, asiakaspolku ja profiilikuvaukset

[Sidosryhmä- ja asiakaspolkusivu.](Sidosryhmät-ja-asiakaspolku)

[Profiilikuvaussivu.](Profiilikuvaukset)

## Yleinen käyttötapaus

![](https://github.com/santerikasvi/ttos0100/blob/master/img/Use_Case_Diagram.png?raw=true)

## Tuotteen yleisiä vaatimuksia ja rajoituksia (General Requirements and restrictions)

## Yleiset käyttötapaukset (General Use Cases)

## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)

| Tunnus | Kuvaus | Tyyppi |  Prioriteetti |
|:-------|--------|--------|--------------:|
| TV001 | Järjestelmään täytyy pystyä kirjautumaan koulun/koululta saaduilla tunnuksilla | Tekninen | Suuri |
| TV002 | Eri tunnuksilla on eri käyttörajoitukset | Tekninen | Suuri |
| TV003 | Itselleen asetettuja töitä voidaan tarkastella | Toteutus | Suuri |
| TV004 | Arvoijiat voivat tarkastella heille asetettuja töitä | Toteutus | Suuri |
| TV005 | Arvoijat voivat antaa oman arvosanansa töistä | Toteutus | Suuri |
| TV006 | Arvoijien arvosanat painotetaan heidän "tärkeytensä" mukaan | Toteutus | Suuri |
| TV007 | Arvosanoista luodaan lopullinen keskiarvo | Toteutus | Suuri |
| TV008 | Jokainen työhön liittyvä voi tarkastella sen hetkistä arvosanatilannetta | Toteutus | Suuri |
| TV009 | Työstä voidaan antaa palautetta | Toteutus | Suuri |
| TV010 | Työ voidaan julkaista useammassa sallitussa tiedostomuodosa | Tekninen | Keskisuuri |

## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)

| Tunnus | Kuvaus | Prioriteetti |
|:-------|--------|-------------:|
| ETV001 | Palvelun tulee toimia kaikissa moderneissa selaimissa | Suuri |
| ETV002 | Palvelun front-endin tulee olla kevyt | Keskisuuri |
| ETV003 | Palvelun ylläpidon sekä hostauksen tulisi sijaita Suomessa | Keskisuuri |
| ETV004 | Palvelun front-end toimii kaikenlaisilla näyttöresoluutioilla | Keskisuuri |
| ETV005 | Palvelussa on saatavilla järjestelmänvalvojatunnuksia | Suuri |

### Tietoturvavaatimukset

| Tunnus | Kuvaus | Prioriteetti |
|:-------|--------|-------------:|
| TTV001 | Käyttäjätiedot ovat varmistetusti turvattuja | Korkea |
| TTV002 | Käyttäjien lähettämät tiedostot skannataan haittaohjelmien varalta | Keskisuuri |

### Suorituskykyvaatimukset

| Tunnus | Kuvaus | Prioriteetti |
|:-------|--------|-------------:|
| SKV001 | Palvelun tulee käyttää mahdollisimman vähän "client-side" renderöintiä | Keskisuuri |
| SKV002 | Tietokannan käytön tulee olla nopeaa | Keskisuuri |

## Palvelu MockUp-prototyyppi

## Tärkeimmät tunnistetut ominaisuudet (Features)

* [Ominaisuus 001 - opinnäyteytön lähetys](/Ominaisuus001)
* [Ominaisuus 002 - opinnäytetyön arviointi](/Ominaisuus002)
* [Ominaisuus 003 - palautteen anto](/Ominaisuus003)

## Julkaisun suunnitelma

# Palvelun/ohjelmiston arkkitehtuuri 

### Yleinen sijoittelunäkymä (Deployment diagram )

# Arkkitehtuuriin/teknologiaan liityvät vaatimukset

### Ylläpito (Maintenance)

### Yleinen tietokantakuvaus (Database ER-diagram)

# Testauksen vaatimukset (Testing requirements)

### Testattavuus

# Tunnistetut riskit ja testikohteet

  * Riski -> Testaustarve
  * Vaatimus -> Testaustarve

### Dokumentit, standardit ja lähteet

