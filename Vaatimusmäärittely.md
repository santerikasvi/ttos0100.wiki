## Sisällysluettelo

* [Johdatus](#johdatus)
* [Asiakastarina](#asiakastarina)
* [Sidosryhmät, asiakaspolku ja profiilikuvaukset](#sidosryhmät-asiakaspolku-ja-profiilikuvaukset)
* [Tarttumapintakaavio](#tarttumapintakaavio)
* [Yleiset käyttötapaukset](#yleiset-käyttötapaukset)
* [Palveluun liittyvät toiminnalliset vaatimukset](#palveluun-liittyvät-toiminnalliset-vaatimukset)
* [Palveluun liittyvät ei-toiminnalliset vaatimukset](#palveluun-liittyvät-ei-toiminnalliset-vaatimukset)
* [MockUp-prototyyppi](#mockup-prototyyppi)
* [Tärkeimmät tunnistetut ominaisuudet](#tärkeimmät-tunnistetut-ominaisuudet)
* [Tunnistetut testitapaukset](#tunnistetut-testitapaukset)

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

* [Sidosryhmä- ja asiakaspolkusivu](Sidosryhmät-ja-asiakaspolku)
* [Profiilikuvaussivu](Profiilikuvaukset)

## Tarttumapintakaavio

[Tarttumapintakaaviosivu](Tarttumapintakaavio)

## Yleiset käyttötapaukset

* [Käyttötapaus 1](Käyttötapaus-1)
* [Käyttötapaus 2](Käyttötapaus-2)

## Palveluun liittyvät toiminnalliset vaatimukset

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

## Palveluun liittyvät ei-toiminnalliset vaatimukset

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

### Luotettavuusvaatimukset

| Tunnus | Kuvaus | Prioriteetti |
|:-------|--------|--------------|
| LTV001 | Palvelinpuolen ajoittainen varmuuskopiointi ulkoiseen sijaintiin | Korkea |

## MockUp-prototyyppi

[FluidUI-projekti](https://www.fluidui.com/editor/live/livePreview/cF9vOUVHWnpXUWNGR0NjczNWYjNxWk9nRkVXN2RhY2JRbQ==)

## Tärkeimmät tunnistetut ominaisuudet

* [Ominaisuus 001 - kirjautuminen sekä opinnäyteytön lähetys](Ominaisuus-1)
* [Ominaisuus 002 - opinnäytetyön arviointi opiskelijan näkökulmasta](Ominaisuus-2)
* [Ominaisuus 003 - opinnäytetyön arviointi arvioijan näkökulmasta](Ominaisuus-3)

## Tunnistetut testitapaukset

* [TST001 - palveluun kirjautuminen](Testitapaus-1-palveluun-kirjautuminen)
* [TST002 - opinnäytetyön lähetys](Testitapaus-2-opinnäytetyön-lähetys)
* [TST003 - arvioinnin sekä palautteen tarkastelu](Testitapaus-3-arviointi-sekä-palaute)
* [TST004 - painotetun arvosanan tarkastelu](Testitapaus-4-arvioinnin-painotus)
* [TST005 - arvioinnin anto](Testitapaus-5-arvioinnin-anto)
