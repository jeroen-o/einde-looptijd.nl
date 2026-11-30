# einde-looptijd.nl

Statische website (HTML/CSS, geen build-step) voor **Einde looptijd** in de huisstijl van Blinqx Verzekering & Hypotheek.

## Pagina's
| Bestand | Pagina |
|---|---|
| `index.html` | Homepage |
| `consument.html` | Consument |
| `rekentool.html` | Rekentool (iframe Hypotheekbond-tool *maxmortgage*) |
| `hypotheekadviseur.html` | Hypotheekadviseur |
| `geldverstrekker.html` | Geldverstrekker |
| `disclaimer.html` | Disclaimer |
| `404.html` | Niet gevonden |

## Structuur
- `css/style.css` – huisstijl (Blinqx-geel `#FFCD00`, navy `#1D2632`, lichtblauw `#E4EAF1`, lettertype Metropolis)
- `assets/fonts/` – Metropolis (lokaal, geen externe fontdienst)
- `assets/icons/` – Blinqx-iconenset
- `assets/img/` – logo, favicon, beeldmateriaal

## Let op
De rekentool-iframe staat via `frame-ancestors` alleen embedding toe op o.a. `eindelooptijd.nl` en `einde-looptijd.nl`. Op een ander domein (bv. GitHub Pages-preview) blijft de iframe leeg; er staat een fallback-link onder.

## Publiceren
Lokaal openen: `index.html` in de browser. Hosting: elke statische host (GitHub Pages, Netlify, eigen server).
