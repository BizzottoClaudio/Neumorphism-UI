# Istruzioni per agenti: componenti neumorfici

Parti da `css/neu.css` e copia il markup da `examples/index.html`. Non ricreare da zero ciò che esiste già.

| Ti serve | Apri |
| --- | --- |
| Token e classi | `css/neu.css` |
| Markup funzionante di ogni componente | `examples/index.html` (`?theme=dark&accent=mint&contrast=more`) |
| Motivazioni, misure e analisi delle immagini | `GUIDELINES.md` |
| Riferimento visivo | `screenshots/`: solo da guardare, non da ridistribuire o copiare 1:1 |
| Progetto già in Bootstrap 4 | `themesberg/` (vedi `README.md`); non mescolarlo con `neu.css` |

## Uso

```html
<html data-theme="light" data-accent="orange">
<link rel="stylesheet" href="css/neu.css">
<body class="neu">
  <button class="neu-btn neu-btn--accent" type="button">Salva</button>
</body>
```

- Temi: `light`, `dark`. Accenti: `orange`, `green`, `mint`, `violet`.
- Il tema non segue da solo quello del sistema: imposta `data-theme`.
- Una sezione con un altro tema richiede `class="neu"` e `data-theme` sullo stesso elemento.
- In React, Vue, Tailwind o altro: conserva i token `--neu-*` e traduci solo la struttura.

## Componenti

| Componente | Classe | Stato |
| --- | --- | --- |
| Superficie | `neu-raised`, `neu-well`, `neu-card` | |
| Card colorata | `neu-card neu-tint` + `data-tint="teal\|violet\|amber"` | |
| Pulsante | `neu-btn` + `--accent`, `--pill`, `--icon` | `aria-pressed`, `aria-current`, `disabled` |
| Campo | `neu-field` > `neu-input`, `neu-select` | `aria-invalid`, `disabled` |
| Scelta | `neu-choice` > `neu-check`, `neu-radio`, `neu-switch` | `checked`, `disabled` |
| Segmenti | `neu-segmented` > `label` > `input[type=radio]` + `span` | `checked` |
| Slider | `neu-slider` | `--value`, da aggiornare con JS |
| Avanzamento | `neu-progress`, `neu-ring`, `neu-spinner` | `--value` e `aria-valuenow` |
| Grafico a barre | `neu-bars` > `li` > `neu-bar`, `neu-bar--accent` | `--value` |
| Elenco di azioni | `neu-menu` > `li` > `button` | `aria-current` |

`--value` è sempre una percentuale da 0 a 100.

## Regole

1. **Stesso colore per pagina e superfici.** Il volume nasce dalle ombre, non dal contrasto di sfondo. Fanno eccezione accenti e card colorate.
2. **Una sola luce, in alto a sinistra.** Luce a sinistra e sopra, ombra a destra e sotto. Negli incavi si inverte. Vale sempre: `screenshots/06-icone-colorate.png` ha le ombre al contrario, quindi non copiarle.
3. **La forma indica la funzione.** In rilievo = si può premere o contiene. Incavato = si compila, è un binario oppure è attivo.
4. **Usa i token delle ombre**, mai valori scritti a mano: livello 1 per i controlli piccoli, 2 per i pulsanti, 3 per i pannelli.
5. **Lascia spazio alle ombre:** almeno 20px tra elementi di livello 2 e 32px tra quelli di livello 3. Evita `overflow: hidden` sui contenitori.
6. **Massimo due livelli annidati** (card > campo). Dentro una card usa ombre più piccole di quella della card.
7. **Un solo accento per schermata**, per l'azione principale, il valore attuale o lo stato attivo. Il testo sopra usa `--neu-on-accent`.
8. **L'accento non è un colore per testo o icone** su sfondo chiaro: arancio, verde e menta non si leggono. Usa `--neu-ink`.
9. **Mai affidare uno stato alla sola ombra o al solo colore.** Aggiungi un segno, un'etichetta, il peso del testo o la posizione.
10. **Usa HTML nativo**, con etichette e focus visibile. Area di tocco di almeno 44px.

## Nuovi componenti

1. Decidi se ogni parte è in rilievo o incavata (regola 3).
2. Combina i token già presenti in `neu.css`; aggiungi un token solo se serve a più componenti.
3. Usa `border: 1px solid var(--neu-edge)`, così il contorno compare con il contrasto aumentato.
4. Aggiungi il markup a `examples/index.html` e la riga nella tabella sopra.

## Controllo finale

- [ ] Guardato in chiaro e in scuro, e a 375px di larghezza.
- [ ] Testo con contrasto di almeno 4.5:1.
- [ ] Percorso completo da tastiera, con focus sempre visibile.
- [ ] Stati comprensibili in scala di grigi.
- [ ] Per un prodotto pubblico: `data-contrast="more"` attivo, almeno sui controlli (vedi `GUIDELINES.md`).
