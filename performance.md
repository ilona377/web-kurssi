# Suorituskyky: ennen ja jälkeen

Mittasin ennen kuin muutin mitään (E4-versio) ja uudelleen E5-muutosten jälkeen.

**Olosuhteet:** mitattu Chromium-selaimella Playwrightin avulla. Välimuisti pois, mobiilinäkymä (412 × 823), hidas 4G (1,6 Mbit/s, 150 ms viive) ja 4× hidastettu suoritin. Jokainen luku on kolmen latauksen mediaani. Ottelut tulivat kurssin rajapinnan samalla datalla molemmissa mittauksissa.

## Etusivu (index.html)

| | Ennen | Jälkeen |
|---|---|---|
| Siirretty | 34,6 kt | 36,5 kt |
| Pyynnöt | 4 | 4 |
| FCP | 0,55 s | 0,54 s |
| LCP | 0,55 s | 0,54 s |

## Otteluohjelma (listing.html)

| | Ennen | Jälkeen |
|---|---|---|
| Siirretty | 35,2 kt | 38,5 kt |
| Pyynnöt | 5 | 5 |
| LCP | 0,53 s | 0,55 s |

## Mitä muutin

- Otsikko, kuvaus ja Open Graph -tagit jokaiselle sivulle, jakokuva `images/share.jpg` (1200 × 630, 31 kt JPEG)
- Favicon-setti: `favicon.svg` (tumma tila mukana), `favicon.ico` ja `apple-touch-icon.png`
- `robots.txt`, `sitemap.xml` ja `404.html`, joka toimii missä tahansa osoitteessa
- Varasisältö ilman JavaScriptiä: harjoitusajat ovat HTML:ssä, tilarivi kertoo, mistä ottelut löytyvät, ja lomakkeen tilalla on neuvo tulla suoraan harjoituksiin
- `prefers-reduced-motion`: animaatiot, siirtymät ja pehmeä vieritys pois, jos käyttäjä on niin valinnut

## Selitä

Sivusto oli jo valmiiksi kevyt: ei kuvia sivuilla, ei verkkofontteja (järjestelmäfontti `system-ui`), yksi CSS- ja yksi JS-tiedosto ja ottelut yhdellä rajapintapyynnöllä. Etusivu jää selvästi alle 1 Mt:n rajan, joten nopeutettavaa ei juuri ollut.

Siirretty määrä kasvoi muutamalla kilotavulla, koska HTML:ään tuli metatageja ja harjoitusajat varasisällöksi. Se on tietoinen vaihtokauppa: sivu toimii ilman JavaScriptiä ja hakukoneet näkevät sisällön heti HTML:ssä. Latausaikaan muutoksella ei ollut huomattavaa vaikutusta.

Sivuilla ei ole kuvia, joten `width`, `height` ja `loading="lazy"` eivät koske niitä. Jakokuva näkyy vain linkin esikatselussa, ei sivulla.
