# Zeist Zoemt Duurzaam – statische site

Eén HTML-bestand met alle opmaak erin. Geen JavaScript, geen frameworks, geen build-stap, geen los stylesheet dat een browser kan blijven onthouden.

## Mappenstructuur

```
zeist-zoemt/
├── index.html          De volledige pagina: HTML + CSS in één bestand
├── llms.txt            Inhoudsopgave voor AI/LLM's (verwijst naar content/)
├── llms-full.txt       Alle Markdown-inhoud achter elkaar in één bestand
├── README.md           Dit bestand
├── content/            Schone Markdown-versie van alle tekst
│   ├── index.md
│   ├── voor-burgers.md
│   ├── seizoenen.md        (Niet winterklaar. Wel bijenklaar.)
│   ├── voor-bedrijven.md
│   ├── voor-de-gemeente.md
│   └── doe-mee.md
└── images/             Twaalf foto's van de live site
    ├── photo-001.jpg       hero (hommel op witte klaver)
    └── 2-12/               photo-002.jpg t/m photo-012.jpg
                            (photo-011 is een .jpeg)
```

Alle foto's staan lokaal in `images/`; de site is niet afhankelijk van Unsplash of andere externe beelden. Alleen de lettertypes (Fraunces en DM Sans) laden via Google Fonts.

## Lokaal bekijken

1. Pak de zip uit in een **nieuwe, lege map** (niet over een oude versie heen).
2. Dubbelklik op `index.html`.
3. Zie je toch oude opmaak? Druk op Ctrl+F5 (Mac: Cmd+Shift+R) om de browsercache te omzeilen.

Wil je `llms.txt` en de `.md`-bestanden via een URL testen: open een terminal in de map en typ `python3 -m http.server 8000`, dan naar http://localhost:8000.

## Online zetten

Upload de hele map naar de webroot van je hosting. Dan staat `llms.txt` automatisch op `https://jouwdomein.nl/llms.txt`.

## Lay-out

De lay-out volgt het Claude Design-canvas: per onderwerp een rij met tekst en foto naast elkaar (om-en-om), foto's die even hoog zijn als de tekst ernaast, gecentreerde koppen bij bedrijven en gemeente. Op smalle schermen komt per rij eerst de tekst en dan de foto. Alle CSS staat in de `<style>` in de `<head>` van `index.html`; de lettertypes Fraunces en DM Sans laden via Google Fonts, met Georgia en de systeemfont als terugval.

## Repo

Deze repo (`zzd-01-floor-zeist`) is op 22 december 2026 gemaakt van de live site https://zzd.bbss.pro/. Zie `STATUS.md` voor de stand van zaken en open auditpunten en `CHANGELOG.md` voor wijzigingen.
