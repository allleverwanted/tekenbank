# Tekenbank (VII) — testversie

Live testversie van de Tekenbank (VII), voor GitHub Pages.

- `index.html` — de Tekenbank
- `kids.html` — de kinderversie (wordt door de Tekenbank geladen, of los te openen)
- `manifest.webmanifest` — vanaf het beginscherm opent de Tekenbank schermvullend, ook achter het eiland van de iPhone
- `.nojekyll` — GitHub Pages serveert de bestanden zoals ze zijn

## Online zetten

1. Repository aanmaken (bv. `tekenbank`) en deze map pushen naar `main`.
2. Settings → Pages → Source: *Deploy from a branch*, branch `main`, map `/ (root)`.
3. Na een minuut: `https://<gebruiker>.github.io/tekenbank/`

## Verschillen met de versie op claude.ai

- De gedeelde generatieteller (iedereen samen) werkt alleen op claude.ai; hier telt elke browser voor zich.
- Een preset-link wijst naar het adres waar de pagina staat.
- three.js wordt geladen van unpkg.com (internet nodig).

## Op iPhone en iPad

- In Safari kleurt de strook bovenaan mee met de lucht van de scène.
- Schermvullend, tot achter het eiland: Delen → Zet op beginscherm, en open de Tekenbank vanaf daar.
