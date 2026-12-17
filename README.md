# ha-sauna

Saunan seuranta Home Assistantiin yhdellä lämpötila- ja kosteusanturilla
(esim. RuuviTag saunan seinällä). Sopii sähkö- ja puukiukaalle.

- **Saunan tila:** Pois / Lämpenee / Valmis / Jäähtyy, ja arvio milloin sauna on valmis
- **Sauna valmis -ilmoitus** puhelimeen
- **Löylyn tunnistus** kosteuden noususta (laskee löylykierrokset)
- **Kiuas sammunut / tuli hiipuu -ilmoitus:** lämpötila kääntyy laskuun ennen kuin kukaan on heittänyt löylyä
- **Sauna odottaa -muistutus:** sauna on ollut valmis säädetyn ajan, eikä löylyä ole heitetty
- Kojelaudalle tilakortti ja asetuskortti

Löylyn jälkeen "kiuas sammunut"- ja "odottaa"-ilmoituksia ei enää tule, eli
saunomisen jälkeinen jäähtyminen ei hälytä.

## Vaatimukset

- Home Assistant 2025.6 tai uudempi
- Saunassa lämpötila- ja kosteusanturi, joka kestää saunan lämmön. RuuviTag
  kannattaa asentaa matalalle seinälle (ei kestä 80+ °C).
- Home Assistant -sovellus puhelimessa (ilmoituksia varten)

## Asennus

1. **Ota paketit käyttöön**, jos ne eivät jo ole. Lisää `configuration.yaml`:iin:

   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```

2. **Kopioi** `packages/sauna.yaml` Home Assistantin `config/packages/`-kansioon
   (esim. File editor- tai Studio Code Server -sovelluksella, tai Samballa).

3. **Muokkaa tiedoston kolme `MUOKKAA`-kohtaa:**
   1. lämpötila-anturi, esim. `sensor.ruuvitag_1a2b_temperature` (kahdessa kohdassa)
   2. kosteusanturi, esim. `sensor.ruuvitag_1a2b_humidity` (kahdessa kohdassa)
   3. puhelimen notify-palvelu, esim. `notify.mobile_app_pekan_iphone`

   Oikeat nimet löydät: Asetukset → Laitteet ja palvelut → Entiteetit, sekä
   Kehittäjätyökalut → Toiminnot → hae `notify.mobile_app_`.

4. **Tarkista ja käynnistä uudelleen:** Kehittäjätyökalut → YAML →
   *Tarkista asetukset* → *Käynnistä uudelleen*.

5. **Aseta oletukset:** aja skripti *Sauna: palauta oletusasetukset* kerran
   (tai paina asetuskortin *Oletukset*-nappia). Valitse kiuastyyppi
   (`Sähkö`/`Puu`).

6. **Lisää kortit:** kojelauta → Muokkaa → Lisää kortti → *Manuaalinen*, ja
   liitä `cards/sauna-kortti.yaml` (tilakortti) ja
   `cards/sauna-asetukset.yaml` (asetukset, esim. toiselle sivulle).

## Säätäminen

| Asetus | Oletus | Mitä tekee |
|---|---|---|
| Valmis-raja | 56 °C | Anturin lukema, jolloin sauna on valmis. Matalalla seinällä oleva RuuviTag näyttää ~56 °C, kun yläpenkin mittari näyttää ~80 °C. **Säädä omaan saunaan:** vertaa kerran saunan omaan mittariin. |
| Odottaa-muistutus | 60 min | Kuinka kauan sauna saa olla valmis ilman löylyä ennen muistutusta. |
| Kiuas sammunut -raja | −0,1 °C/min | Kuinka paljon lämpötilan pitää laskea ennen ilmoitusta. Lähempänä nollaa = nopeampi mutta herkempi vääriin hälytyksiin (huipun lähellä nopeus heiluu nollan molemmin puolin). |
| Kiuas | Sähkö | Ilmoitusten sanamuoto: "käynnistä kiuas uudelleen" vai "lisää puita". |

## Miten löylyn tunnistus toimii

Suhteellinen kosteus muutetaan absoluuttiseksi kosteudeksi (g/m³), koska
suhteellinen kosteus laskee itsestään saunan lämmetessä. Löyly näkyy
absoluuttisen kosteuden nopeana nousuna: kolmessa mitatussa saunakerrassa
löylyn jälkeen nousu oli 5,5–9 g/m³ minuutissa, kaikki muu (lämpeneminen,
jäähtyminen) korkeintaan 1,2. Raja on 3 g/m³/min. Saman kierroksen heitot
5 minuutin sisällä lasketaan yhdeksi.

## Rajoitukset

- Jos löylyä ei heitetä lainkaan, saunomisen jälkeen tulee yksi "kiuas
  sammunut" -ilmoitus jäähtymisestä.
- Saunassa istuvat ihmiset voivat vaimentaa anturin Bluetooth-signaalia.
  Lyhyt yksittäinen löyly voi jäädä katkon väliin, jolloin laskuri jää
  nollaan ja jäähtymisestä tulee ilmoitus.
- `for:`-ajastin (odottaa-muistutus) alkaa alusta, jos Home Assistant
  käynnistyy uudelleen tai lämpötila käy välillä alle valmis-rajan.
- Paketin entiteetit ovat YAML:ssa, joten niitä ei voi muokata
  käyttöliittymästä. Muuta tiedostoa ja lataa uudelleen.

## Lisenssi

MIT
