# Matteo Marino – sito personale

Sito statico di [matteomarino.eu](https://matteomarino.eu): portfolio, servizi e app.

## Struttura

- `index.html`, `gestify.html`, `finger-roulette.html`, `icard.html`, `cookies.html` – pagine
- `assets/css/` – stile
- `assets/js/` – script del sito e bundle del logo animato
- `assets/img/` – foto dei siti (`siti/`), screenshot delle app (`app/`), loghi sponsor (`sponsor/`)
- `assets/video/` – anteprime video dei progetti
- `src/` – sorgenti del logo animato

## Build

```bash
npm install
npm run build:logo
```

Rigenera `assets/js/electric-logo.bundle.js` da `src/`. Va lanciato a mano quando modifichi il logo, poi si fa il commit del bundle: Vercel non esegue build e pubblica la cartella così com'è.
