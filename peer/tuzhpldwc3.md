# Käytettävyystestaus: tuzhpldwc3

* Päivämäärä: 17.12.2026
* Laite ja selain: Tietokone, Chrome

## Ensivilkaisu (10 sekuntia)
* Aika: 10 s

Sivusto vuokraa työkoneita Kurikassa, mutta en saanut selville, mitä koneita. Etusivu tuntui tylsältä: siinä on vain yksi otsikkolause eikä mitään, mikä kertoisi tarkemmin palvelusta tai ohjaisi eteenpäin.

## Tehtävät

### Tehtävä 2: Käytännön tiedot (sijainti, aukioloajat, yhteystiedot)
* Tulos: Tehty
* Aika: ~2 min 00 s
* Tapahtumat: Aukioloajat ja osoite löytyivät heti alatunnisteesta, ja ne olivat hyvin esillä. Yhteyttä voi ottaa Ota yhteyttä -sivun lomakkeella.

### Tehtävä 3: Valinta listasta (tuote/palvelu, hinta tai saatavuus)
* Tulos: Tehty
* Aika: ~2 min 45 s
* Tapahtumat: Etusivulla ei ollut nappeja, joista pääsisi suoraan koneisiin, vaan ne löytyivät valikon tekstilinkistä Myytävät. Myytävät-osiossa tuotteilla oli hyvät kuvat ja vuokrahinnat. Osion nimi hämmensi, koska yritys kertoo vuokraavansa koneita, mutta valikossa lukee "Myytävät".

### Tehtävä 4: Lomake (yksi tahallinen virhe)
* Tulos: Tehty
* Aika: ~1 min 30 s
* Tapahtumat: Testasin Ota yhteyttä -lomaketta ja jätin sähköpostikentän tyhjäksi. Lomake näytti virheilmoituksen, eikä lähettänyt puutteellista viestiä.

## Löydökset (vakavin ensin, vähintään 3)

1. [Vakavuus 2/4] Etusivu ei kerro, mitä koneita vuokrataan
   * Heuristiikka: 8 Esteettinen ja minimalistinen suunnittelu
   * Todisteet: Ensivilkaisu, "Vuokraa työkoneita Kurikassa, mutta ei tiedä mitä." Etusivulla on vain yksi otsikkolause.
   * Korjausehdotus: Lisää etusivulle lyhyt esittely konetyypeistä (esim. kaivinkoneet, nostimet, puutarhakoneet) ja muutama nosto suosituimmista koneista.

2. [Vakavuus 2/4] Etusivulta ei ole selvää reittiä koneisiin
   * Heuristiikka: 6 Tunnistaminen ennen muistamista
   * Todisteet: Tehtävä 3, etusivulla ei ollut nappeja, joista pääsisi myytäviin, vaan ne löytyivät vain valikon tekstilinkistä.
   * Korjausehdotus: Lisää etusivulle selkeä painike, esim. "Katso vuokrattavat koneet", joka vie suoraan listaukseen.

3. [Vakavuus 1/4] Valikossa lukee "Myytävät", vaikka koneita vuokrataan
   * Heuristiikka: 2 Vastaavuus todelliseen maailmaan
   * Todisteet: Tehtävä 3, etusivun mukaan yritys vuokraa koneita ja listauksessa on vuokrahinnat, mutta valikkolinkin nimi on "Myytävät".
   * Korjausehdotus: Nimeä linkki esim. "Vuokrattavat koneet" tai "Konevuokraus".

## Mikä toimi hyvin
* Aukioloajat ja osoite ovat hyvin esillä alatunnisteessa.
* Listauksessa on hyvät kuvat ja selkeät vuokrahinnat.
* Lomake ilmoitti tyhjästä sähköpostikentästä virheellä.
