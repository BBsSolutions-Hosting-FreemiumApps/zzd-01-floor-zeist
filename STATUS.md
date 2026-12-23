# STATUS – zzd-01-floor-zeist

- Bron: https://zzd.bbss.pro/ (CloudPanel, site-user `bbss-zzd`), opgehaald op 22 december 2026.
- Inhoud: `index.html` (één bestand, HTML + CSS, geen JavaScript), `content/*.md`, `llms.txt`, `llms-full.txt`, `README.md` en 12 foto's in `images/` + `images/2-12/`.
- De Cloudflare e-mailbescherming in de live HTML is teruggezet naar gewone `mailto:`-links, zodat de repo-versie gelijk is aan het bronbestand op de server (54.341 bytes).
- Niet meegenomen: de losse experimentbestanden op de server (`index (1).html`, `index (2).html`, `new.html`, `menselijk.html`, `2metjava.html`, `3volledig.html`, `gtpsol.html`, `sol16k.html`, map `uitpak93/`). Alleen de live site staat in deze repo.
- Preview live sinds 22 december 2026 op https://zzd01.bbss.pro (Cloudflare Pages-project zzd-01-floor-zeist, ook https://zzd-01-floor-zeist.pages.dev), met noindex via `_headers`; canonical blijft naar zzd.bbss.pro wijzen. Deploy is een directe zip-upload via het dashboard, niet Git-gekoppeld: repo-wijzigingen deployen dus niet automatisch mee. Het origineel zzd.bbss.pro is ongemoeid gelaten.

## Open punten (audit 22 dec 2026, alleen rapport)

1. `images/2-12/photo-005.jpg` en `photo-011.jpeg` zijn exact hetzelfde bestand (zelfde md5). Foto 11 staat bij "Voor de gemeente" met bijschrift over bloemrijke bermen, maar toont dezelfde bij in haar nest als foto 5.
2. `photo-004.jpg` is maar 330×159 px en wordt groot getoond; dat wordt onscherp.
3. Foto's samen zijn circa 3,0 MB; enkele zijn ~500 kB. Verkleinen/WebP kan de pagina sneller maken.
4. Geen favicon en geen eigen contactgegevens/formulier; "Doe mee" verwijst alleen naar dewildebij.nl.
5. Canonical, Open Graph en deel-links wijzen vast naar https://zzd.bbss.pro/; bij een ander domein moeten die mee.
6. De oorspronkelijke README beschreef nog plaatshouder-foto's en Unsplash; dat is in deze repo bijgewerkt naar de echte bestandsnamen.
