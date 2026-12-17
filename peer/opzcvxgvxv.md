# Käytettävyystestaus: opzcvxgvxv

* Päivämäärä: 17.12.2026
* Laite ja selain: Tietokone + puhelin, Chrome

## Ensivilkaisu (10 sekuntia)
* Aika: 10 s

Etusivu on aika pelkistetty, mutta siitä ymmärtää heti, että kyseessä on autokoulu.

## Tehtävät

### Tehtävä 2: Käytännön tiedot (sijainti, aukioloajat, yhteystiedot)
* Tulos: Vaikeuksin
* Aika: ~3 min 15 s
* Tapahtumat: Etusivulla ei kerrottu, missä autokoulu sijaitsee. Osoite löytyi lopulta Ilmoittaudu-linkin takaa, ja samalta sivulta löytyivät myös aukioloajat ja yhteyshenkilö. "Oli jännä, että osoite löytyi Ilmoittaudu-linkin takaa eikä etusivulta."

### Tehtävä 3: Valinta listasta (tuote/palvelu, hinta tai saatavuus)
* Tulos: Tehty
* Aika: ~2 min 45 s
* Tapahtumat: Avasin Kurssit-osion, ja sieltä löytyi eri vaihtoehtoja selkeästi esitettyinä. Hinnat hämmensivät, koska ne ovat aivan epärealistiset.

### Tehtävä 4: Lomake (yksi tahallinen virhe)
* Tulos: Tehty
* Aika: ~2 min 35 s
* Tapahtumat: Laitoin ilmoittautumislomakkeeseen syntymävuodeksi 2030, ja lomake hyväksyi sen ilman virheilmoitusta.

### Tehtävä 5: Mobiilinäkymä (Tehtävä 2 puhelimella)
* Tulos: Tehty
* Aika: ~1 min 00 s
* Tapahtumat: Sivusto näkyy puhelimella hyvin, ja ilmoittautumislomake mahtuu näytölle.

## Löydökset (vakavin ensin, vähintään 3)

1. [Vakavuus 3/4] Lomake hyväksyy syntymävuoden tulevaisuudesta
   * Heuristiikka: 5 Virheiden ehkäisy
   * Todisteet: Tehtävä 4, syötin syntymävuodeksi 2030, ja lomake meni läpi ilman virheilmoitusta.
   * Korjausehdotus: Tarkista syntymävuosi ennen lähettämistä (esim. ei tulevia vuosia, ja ikärajan mukainen alaraja) ja kerro virheestä selkeästi kentän kohdalla.

2. [Vakavuus 2/4] Osoite, aukioloajat ja yhteyshenkilö ovat vain Ilmoittaudu-sivulla
   * Heuristiikka: 10 Ohjeet ja dokumentaatio
   * Todisteet: Tehtävä 2, osoite löytyi vasta Ilmoittaudu-linkin takaa, ja aukioloajat ja yhteyshenkilö olivat samassa paikassa, joten ne olivat vähän vaikea löytää.
   * Korjausehdotus: Lisää osoite, aukioloajat ja yhteystiedot alatunnisteeseen, jotta ne näkyvät jokaisella sivulla, ja kerro etusivulla selvästi, missä autokoulu sijaitsee.

3. [Vakavuus 2/4] Etusivulta puuttuvat selkeät napit tärkeimpiin tietoihin
   * Heuristiikka: 6 Tunnistaminen ennen muistamista
   * Todisteet: Ensivilkaisu ja tehtävä 2, etusivu on pelkistetty, eikä siinä ole nappeja, joista pääsisi suoraan kursseihin tai yhteystietoihin.
   * Korjausehdotus: Lisää etusivulle muutama selkeä painike, esim. "Katso kurssit" ja "Yhteystiedot ja sijainti".

4. [Vakavuus 1/4] Kurssien hinnat ovat epärealistiset
   * Heuristiikka: 2 Vastaavuus todelliseen maailmaan
   * Todisteet: Tehtävä 3, hinnat hämäsivät, koska ne ovat aivan epärealistiset.
   * Korjausehdotus: Päivitä hinnat todellisia ajokoulutuksen hintoja vastaaviksi.

## Mikä toimi hyvin
* Etusivulta ymmärtää heti, että kyseessä on autokoulu.
* Kurssit-osiossa vaihtoehdot ovat selkeästi esillä.
* Sivusto toimii hyvin puhelimella, ja ilmoittautumislomake mahtuu näytölle.
