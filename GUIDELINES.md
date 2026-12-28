# Linee guida neumorfiche

Ricavate dalle sette immagini in `screenshots/`. I colori sono campionati dai pixel, quindi risentono della compressione. Ombre, raggi e spazi sono stime a occhio, normalizzate in una scala unica. Le regole operative sono in [AGENTS.md](AGENTS.md).

## Cosa mostrano le immagini

| Immagine | Sfondo | Accento | Da riprendere | Da evitare |
| --- | --- | --- | --- | --- |
| [01 Kit arancio](screenshots/01-kit-chiaro-arancio.png) | `#f6f8fa` → `#e5e7eb` | `#f1a76d` → `#e78231` | Tre livelli di rilievo e tre di incavo; segmento attivo premuto; una sola barra accentata | Testi grigi troppo chiari |
| [02 Kit scuro](screenshots/02-kit-scuro-verde.png) | `#31363a` → `#26282c` | `#54b195` → `#76f2c7` | Luce appena più chiara dello sfondo, mai bianca; testo scuro sull'accento | Icone in solo rilievo, quasi invisibili |
| [03 Manopole](screenshots/03-manopole-e-player.png) | `#f3f8fc` | `#93f0b1` → `#7ae08c` | Anelli concentrici: rilievo, incavo, rilievo; coppia normale/premuto | Verde usato per testo e icone |
| [04 App risparmio](screenshots/04-app-risparmio.png) | `#f2f6fe` → `#e5edf5` | `#99fcdf` | Schermata completa: gerarchia affidata a corpo e peso del testo; accento solo sui dati | Menta su quasi bianco senza un valore scritto |
| [05 Card meteo](screenshots/05-card-meteo.png) | `#dce0e6` | tre gradienti | Superficie colorata con ombre neutre, non tinte | Testo bianco su turchese e ambra |
| [06 Icone](screenshots/06-icone-colorate.png) | `#e8eaef` | quattro gradienti | Gradiente da scuro (in alto a sinistra) a chiaro (in basso a destra), come le altre superfici; icona chiara e piena | Ombre invertite: usa `--neu-raised-2`, con luce in alto a sinistra |
| [07 Kit viola](screenshots/07-kit-chiaro-viola.png) | `#ecebef` → `#f4f5f8` | `#443ac1` | Stati attivo, pieno e disabilitato affiancati; accento scuro ben leggibile | Testo del pulsante disabilitato quasi assente |

## Scelte fatte dove le immagini divergono

- **Luce:** sempre in alto a sinistra, senza eccezioni. Dell'immagine 06 si riprendono forme, colori e icone, non le ombre.
- **Gradiente delle superfici:** più scuro in alto a sinistra e più chiaro in basso a destra, come in 01, 02 e 07. Lo scarto è minimo.
- **Segmenti:** voce attiva premuta (01, 02) invece che sollevata (04). Così "attivo" ha sempre lo stesso aspetto.
- **Sfondo:** tinta unita. Con un gradiente di pagina le superfici non coinciderebbero più con ciò che hanno dietro.
- **Viola:** schiarito nel tema scuro, dove l'originale ha un contrasto di appena 1.7:1.
- **Card colorate:** testo scuro su turchese e ambra; viola leggermente scurito per reggere il testo bianco.

## Ombre

Ogni rilievo usa due ombre opposte, con sfocatura doppia rispetto allo spostamento.

| Livello | Spostamento / sfocatura | Uso |
| --- | --- | --- |
| `--neu-raised-1` | 3 / 6px | Caselle attive, hover |
| `--neu-raised-2` | 6 / 12px | Pulsanti, select, segmenti |
| `--neu-raised-3` | 12 / 24px | Card, elenchi |
| `--neu-inset-1` | 2 / 4px | Binari, caselle, voce attiva |
| `--neu-inset-2` | 4 / 8px | Campi, aree, pulsante premuto |

Passaggio di stato di un pulsante: `raised-2` → hover `raised-1` → premuto `inset-2`. L'elemento si abbassa, senza spostarsi.

Per un nuovo sfondo cambia insieme `--neu-bg`, `--neu-lo`, `--neu-hi`, `--neu-shade` e `--neu-light`. Lo sfondo chiaro non può essere bianco puro: non resterebbe margine per la luce.

## Forma, spazio e testo

- Raggi: 8px caselle, 14px controlli, 24px card, pillola per binari e azioni principali.
- Tra elementi vicini: 20px al livello 2, 32px al livello 3. Con meno spazio le ombre si sovrappongono.
- Pochi pesi: normale per il testo, 600 per le etichette, 700 per valori e voci attive.
- `neu.css` indica Josefin Sans e Jost, simili al carattere dei kit 01 e 02, ma non li scarica. Se mancano usa il font di sistema.

## Accessibilità: il limite dello stile

L'ombra chiara ha un contrasto di circa 1.4:1 con lo sfondo. Da sola non raggiunge il 3:1 che WCAG 1.4.11 chiede per ciò che serve a riconoscere un controllo.

- `data-contrast="more"` aggiunge contorni leggibili. È la scelta consigliata per moduli e prodotti pubblici.
- Con `prefers-contrast: more` i contorni compaiono da soli.
- Sul tema chiaro solo il viola supera 3:1 come riempimento (6.9:1). Arancio (2.4), verde (1.4) e menta (1.2) richiedono sempre un valore o un segno accanto.
- Sul tema scuro tutti e quattro gli accenti superano 3:1.

Testo normale e secondario superano 4.5:1 in entrambi i temi, così come il testo su accenti e card colorate. Fa eccezione il testo disabilitato.
