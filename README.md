# Neumorphism-UI

Riferimenti visivi e codice per interfacce neumorfiche.

## Da dove partire

- [AGENTS.md](AGENTS.md): istruzioni e regole per gli agenti AI.
- [GUIDELINES.md](GUIDELINES.md): analisi degli screenshot e linee guida.
- [css/neu.css](css/neu.css): token e componenti, senza dipendenze.
- [examples/index.html](examples/index.html): tutti i componenti; si apre direttamente nel browser.

## Screenshot

| | |
| --- | --- |
| ![Kit chiaro con accento arancio](screenshots/01-kit-chiaro-arancio.png) | ![Kit scuro con accento verde](screenshots/02-kit-scuro-verde.png) |
| ![Manopole, slider e pulsanti play/pausa](screenshots/03-manopole-e-player.png) | ![App per il risparmio](screenshots/04-app-risparmio.png) |
| ![Card meteo colorate](screenshots/05-card-meteo.png) | ![Icone colorate](screenshots/06-icone-colorate.png) |
| ![Kit chiaro con accento viola](screenshots/07-kit-chiaro-viola.png) | |

Uno dei riferimenti di partenza: [Neumorphic UI Kit Components su Dribbble](https://dribbble.com/shots/10144213-Neumorphic-Ui-Kit-Components).

## Kit Themesberg (Bootstrap 4)

In `themesberg/` c'è una parte di [Neumorphism UI di Themesberg](https://github.com/themesberg/neumorphism-ui-bootstrap) (Bootstrap 4.3.1), dal commit [`d17658d`](https://github.com/themesberg/neumorphism-ui-bootstrap/commit/d17658d0fea92c140b508088f1fca8a50afdd7c4):

- `css/neumorphism.css`: CSS già compilato, include Bootstrap. Basta collegarlo alla pagina.
- `scss/`: sorgenti. Colori e ombre sono in `scss/neumorphism/_variables.scss`.
- `components/`: HTML di pulsanti, form, card, modali, ecc. `@@path` e `@@classes` sono segnaposto del kit originale: vanno sostituiti o tolti.

Non sono inclusi foto, loghi, pagine demo, JavaScript e la build Gulp. Le icone richiedono Font Awesome 5; modali, tab e altri componenti interattivi richiedono jQuery, Popper e il JavaScript di Bootstrap 4.

Per ricompilare il CSS:

```sh
npx sass@1.77.8 --quiet --no-source-map themesberg/scss/neumorphism.scss themesberg/css/neumorphism.css
```

Per generare altre ombre CSS: [neumorphism.io](https://neumorphism.io).

## Licenze

- `themesberg/`: MIT, © 2020 Themesberg ([licenza](themesberg/LICENSE)).
- `screenshots/`: i design appartengono ai rispettivi autori. Sono qui solo come riferimento e non sono coperti dalla licenza MIT.
