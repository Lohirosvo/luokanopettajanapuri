# Luokanopettajan apuri

Luokanopettajan arjen apuri luokille 1–6: ideapankki, luokan työkalut, välitunnin sää, tilannekortit sekä työrauha ja laki. Toimii ilman verkkoa, ei käsittele oppilastietoja.

Verkko-osoite: https://lohirosvo.github.io/luokanopettajanapuri/

## Sisältö

- **Ideapankki:** 45 valmista tunnin osaa luokille 1–6 (kaikki oppiaineet), kulku minuutteineen, flow-säätö (kevennä/kiristä) ja laaja-alaisen osaamisen alueet L1–L7.
- **Luokan työkalut:** rengasajastin, luokkanäyttö (tykki tai iso näyttö), ryhmänjako ja arpakone numeroilla, äänivalo (mikrofoni vain laitteella), taukojumpat, hiljaisuus- ja siirtymämerkit, rutiinit.
- **Välitunti ja sää:** Ilmatieteen laitoksen ennuste valituille välitunneille, vaatetus-, liukkaus- ja tuulihuomiot, välituntileikit sään ja vuodenajan mukaan, sisävälitunti ja valvojan muistilista.
- **Oppilaan puolella:** 10 tilannekorttia (riita, kiusaaminen, levottomuus, itku, kieltäytyminen, puhelin …), oppimisen tuki 1.8.2025 ja ikätaso lyhyesti.
- **Työrauha ja laki:** perusopetuslain kasvatukselliset toimet, kurinpitokeinot ja turvaamistoimet portaittain, “Mitä saan tehdä?” -valitsin ja puhelinlaki 2025.
- **Oma flow:** flow-kanava tehtävän säätämiseen ja opettajan oma keskittyminen.

## Yksityisyys

- Yksi itsenäinen `index.html` (vanilla JS, inline CSS ja SVG, ei ulkoisia kirjastoja).
- Ei oppilastietoja, ei evästeitä, ei analytiikkaa. Ryhmät ja arvonnat tehdään numeroilla.
- Tallennus vain, jos käyttäjä kytkee “Muista valintani” päälle: `localStorage`-avaimeen `luokanopettajanapuri.v1.asetukset` tallentuvat vain asetukset.
- Verkkoyhteys vain sääennusteeseen (opendata.fmi.fi), kun käyttäjä on valinnut paikkakunnan. Pyynnössä on vain paikkakunnan koordinaatit. “Oma sijainti” pyöristetään noin 5 km:n tarkkuuteen eikä sitä tallenneta.
- `sw.js` tallentaa vain sovelluksen omat tiedostot ja poistaa vain `luokanopettajanapuri-`-alkuiset vanhat välimuistit (sama alkuperä kuin Hoitajanapurilla ja Perheenapurilla).

## Tiedostot

| Tiedosto | Tarkoitus |
|---|---|
| `index.html` | Sovellus. Toimii myös yksinään (file://). |
| `manifest.webmanifest` | Kotivalikkoon lisääminen. |
| `sw.js` | Offline-välimuisti. |
| `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | Kuvakkeet. |

Kun muutat mitä tahansa tiedostoa, nosta `sw.js`:n `CACHE`-versiota (esim. `luokanopettajanapuri-v1.0.0` → seuraava).

Sisältö tarkistettu 12/2026. Lähteet sovelluksen Lähteet-välilehdellä.
