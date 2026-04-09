# sito-catania

Sito web statico **dimostrativo** del Comune di Catania, realizzato come
progetto di esempio. Non è un sito ufficiale.

## Tecnologia

- HTML5 / CSS3 / JavaScript vanilla
- Nessun framework, nessun build system, nessuna dipendenza esterna
- Tutto self-contained: nessuna CDN, icone SVG inline, immagini generate via
  CSS gradient/SVG

## Struttura

```
.
├── index.html          # Home
├── servizi.html        # Servizi al cittadino
├── contatti.html       # Contatti + modulo
└── assets/
    ├── css/style.css   # Foglio di stile condiviso
    └── js/main.js      # Menu mobile + anno corrente nel footer
```

## Avvio locale

Essendo un sito statico puro, basta aprire `index.html` nel browser:

```sh
xdg-open index.html     # Linux
open index.html         # macOS
```

In alternativa, per evitare eventuali restrizioni CORS e avere URL puliti,
si può servire la cartella con un server HTTP locale:

```sh
python3 -m http.server 8000
# poi visitare http://localhost:8000
```

## Deploy

Il sito è pronto per GitHub Pages: basta abilitare Pages sul branch
desiderato, nessun workflow CI necessario.

## Contenuti

Il sito include tre pagine:

- **Home**: presentazione della città, servizi in evidenza e avvisi.
- **Servizi**: sei categorie di servizi al cittadino (Anagrafe, Tributi,
  Certificati, Modulistica, SUAP, Polizia Locale).
- **Contatti**: indirizzo di Palazzo degli Elefanti, riferimenti telefonici e
  email, orari di apertura e modulo di contatto (non funzionante, solo UI).

## Disclaimer

Questo è un progetto dimostrativo e **non** è in alcun modo affiliato al
Comune di Catania. I recapiti e i contenuti sono esempi a scopo illustrativo.
