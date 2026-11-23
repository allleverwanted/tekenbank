# Tekenbank (VI) — testversie

Live testversie van de Tekenbank, voor GitHub Pages.

- `index.html` — de Tekenbank
- `kids.html` — de kinderversie (wordt door de Tekenbank geladen, of los te openen)
- `.nojekyll` — GitHub Pages serveert de bestanden zoals ze zijn

## Online zetten

1. Repository aanmaken (bv. `tekenbank`) en deze map pushen naar `main`.
2. Settings → Pages → Source: *Deploy from a branch*, branch `main`, map `/ (root)`.
3. Na een minuut: `https://<gebruiker>.github.io/tekenbank/`

## Verschillen met de versie op claude.ai

- De gedeelde generatieteller (iedereen samen) werkt alleen op claude.ai; hier telt elke browser voor zich.
- Een preset-link wijst naar het adres waar de pagina staat.
- three.js wordt geladen van unpkg.com (internet nodig).
