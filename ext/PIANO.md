# Piano di lavoro del fork

Obiettivo: un BIM open source che un utente **Archicad** possa usare senza riimparare tutto, per progetti residenziali e
piccoli interventi in Italia, con un ottimo IFC e quantità pronte per il computo. Base tecnica unica: IPedrax/BIMCraft
(Rust). Il nome definitivo si decide più avanti.

Ogni fase si chiude solo con i tre controlli verdi (`cargo fmt --check`, `cargo clippy ... -D warnings`,
`cargo test --workspace`) e con Paolo che prova la funzione nell'app.

## Fase 0 — Avvio sul Mac (una sessione)

- Installare Claude Code, clonare il fork, aggiungere il remote `upstream`, creare `it/main` ([GUIDA-MAC.md](GUIDA-MAC.md)).
- Prima compilazione e test completi **senza modifiche**: annotare tempi e test eventualmente rossi su macOS.
- Avviare l'app (`cargo run -p bimcraft --release`) e controllare la traduzione italiana.
- Rileggere la PR #194 (tavolozza strumenti + Info Box) e la PR #242 (traduzione): capire cosa è già stato accettato.

## Fase 1 — Profilo Archicad e Navigatore ([profilo](specifiche/00-profilo-archicad.md), [navigatore](specifiche/01-navigatore.md))

Prima la issue a IPedrax e il terzo profilo d'interfaccia (accanto a BIMCraft e Rev, che già esistono), poi il Navigatore.

Mappa progetto, Mappa viste, Book impaginazione, Set di pubblicazione, al posto del Project Browser quando il profilo
d'interfaccia è "Archicad". Soprattutto interfaccia: il motore ha già viste, template, tavole e pubblicazione.

## Fase 2 — Lucidi ([specifica](specifiche/02-lucidi.md))

Lucidi nativi (visibile/nascosto, bloccato), combinazioni di lucidi salvate nelle viste, lucido predefinito per strumento,
export IFC come `IfcPresentationLayerAssignment`. Poi wireframe per lucido e gruppi di intersezione.

## Fase 3 — Opzioni di progettazione ([specifica](specifiche/03-opzioni-progettazione.md))

Il motore le ha già (`phasing.rs`): serve il gestore in stile Archicad e la combinazione di opzioni scelta per vista.

## Fase 4 — Strutture composte e priorità dei materiali ([specifica](specifiche/04-strutture-composte.md))

Materiali da costruzione con priorità di intersezione e dati fisici; intersezione degli strati per priorità tra muri,
poi tra muri e solai. È la fase più delicata (geometria del core): si apre prima una issue a IPedrax.

## Fase 5 — Metodologie italiane

- Fasi nominate come in Italia (stato di fatto, demolizioni, nuove costruzioni) e rappresentazione giallo/rosso come
  stile di vista, non come regola fissa nel codice.
- Classificazione UNI 11337 come tabella caricabile (il Classification Manager esiste già; nessuna tabella distribuita).
- Riferimenti normativi (DPR 380/2001, D.Lgs. 36/2023, CAM) come dati in `data/codes/` con la fonte, mai nel codice.
- **Requisiti dei locali a più livelli** (decisione di Paolo, 22/11/2026): i **nazionali** (DM 5/7/1975: altezze, superfici
  minime, rapporto aeroilluminante 1/8) come normativa di base, e sopra i **regionali** (per esempio le leggi e i
  regolamenti del Friuli Venezia Giulia) e, se servono, i **comunali** (regolamenti edilizi) come *integrazioni*, il
  meccanismo che BIMCraft ha già (`codes.rs`: una normativa più le integrazioni applicate sopra, nell'ordine scelto, la più
  in basso che vince). La verifica "Locali e abitabilità" esiste già e legge i tipi di locale dal nome: servono i dati,
  ognuno con la sua fonte, non codice nuovo.
- Unità e convenzioni grafiche italiane (quote, retini, penne) come standard tecnico selezionabile (`standards.rs`).

## Fase 6 — Quantità e prezzari

Aree nette dei muri (tolte le aperture), quantità per strato e per materiale, quantità per fase.

**Prezzari** (decisione di Paolo, 22/11/2026): non un prezzario solo, ma **qualunque prezzario si voglia caricare**:
regionali (FVG, Veneto, Lombardia…), DEI, listini aziendali o di studio. Un formato interno unico (codice, descrizione,
unità di misura, prezzo, eventuali voci di analisi) e lettori per i formati in cui i prezzari si pubblicano (Excel/CSV,
XML, le esportazioni dei programmi di computo), più il collegamento delle voci alle quantità del modello per il computo.
Il prezzario lo carica l'utente: nel repository nessun prezzario distribuito, salvo quelli pubblicati con una licenza che
lo permette (da verificare caso per caso). Vive nel fork (`ext/crates/`), perché è italiano; il collegamento alle
quantità, se generale, si propone a IPedrax.

## Fase 7 — Ponte con Quadra (per ultimo)

Contratto JSON versionato `bimcraft-quadra` e importatore in Quadra. I due progetti restano indipendenti fino a qui:
nessuno dei due importa il codice dell'altro, il contratto è l'unico punto di contatto. Una prima bozza non compilata
del lato BIMCraft è in [bozze/quadra](bozze/quadra/).

## Stato

| Fase | Stato | Note |
|---|---|---|
| 0 | fatta il 22/11/2026 | macOS, Rust 1.99.1. `main` = `upstream/main` (81ebe7f2), remote `upstream` aggiunto, branch `it/main`. Controlli senza modifiche: fmt 6 s, clippy 1 min 19 s, test 24 min 52 s: 5423 passati, 0 falliti, 24 ignorati. PR #242 (italiano) accettata; la PR #194 è stata ripresa da upstream nel profilo BIMCraft (tavolozza strumenti, Inspector e Navigator: 1a605a6d, 29673574). `translations/ui/it.po`: 2226 voci su circa 4700 senza traduzione; "Project Browser" è tradotto "Navigatore di progetto", da rivedere quando nasce il Navigatore stile Archicad. |
| 1 | proposta a IPedrax ([#586](https://github.com/IPedrax/BIMCraft/discussions/586)), si aspetta la risposta; Paolo preferisce modifiche al profilo BIMCraft invece di un terzo profilo; sue note nella [05](specifiche/05-flusso-e-selezione.md) e portare i progetti da Archicad nella [06](specifiche/06-da-archicad.md) | Prima prova di Paolo nell'app: l'Inspector deve stare in alto (Info Box); Cmd-T deve aprire le impostazioni dello strumento; i lucidi mancano (Fase 2). Le palette oggi si agganciano solo a sinistra, a destra e in basso (`dock.rs`). Flusso di lavoro e selezione Archicad a confronto con BIMCraft: [05](specifiche/05-flusso-e-selezione.md); la selezione di Archicad (Shift+clic, Shift con uno strumento attivo) cambia il comportamento del mouse, non solo l'aspetto: va chiesta a IPedrax come schema di selezione. Issue per IPedrax non ancora pubblicata. |
| Traduzioni | proposte a IPedrax il 22/11/2026: [#584](https://github.com/IPedrax/BIMCraft/pull/584) (traduzione) e [#585](https://github.com/IPedrax/BIMCraft/pull/585) (94 nomi di comandi e strumenti resi traducibili, sopra la #584) | Glossario approvato ([glossario](specifiche/glossario.md)). Su `up/traduzione-it` (nato da `main`, unito in `it/main`): interfaccia 4708/4708, disegni e abachi 240/243 (restano bath, bwc, wc: parole chiave dei nomi delle zone, non testi). Nei disegni stampati il layout è la "Tavola"; *amendment* è "integrazione". 5423 test verdi. Le parole proprie di Archicad (Info Box, Navigatore) vanno in voci del profilo Arc, non nelle traduzioni comuni ai profili. **Prossimo:** rimettersi in pari con upstream (`cargo i18n update`, tradurre le voci nuove), push e PR verso IPedrax come seguito della #242; poi la issue del profilo Arc. Installare `gh` (manca anche Homebrew: pacchetto da cli.github.com). |
| Fase 5, primo passo | fatto il 22/11/2026 | Modello di progetto italiano in [modelli/](modelli/README.md): lingua, metri, piani, stato di fatto e di progetto, gialli e rossi, tre piante; verificato esportando le piante. Nomi italiani delle stanze per `load_points` proposti a IPedrax ([#588](https://github.com/IPedrax/BIMCraft/pull/588)), uniti in `it/main`. |
| Interfaccia: lista | 22/11/2026 | Fatto: clic sull'ultimo punto che termina la catena ([#590](https://github.com/IPedrax/BIMCraft/pull/590), unito). Backspace cancella la selezione sul Mac ([#591](https://github.com/IPedrax/BIMCraft/pull/591), unito). Proposti nella [#586](https://github.com/IPedrax/BIMCraft/discussions/586): palette Ristrutturazione ([07](specifiche/07-ristrutturazione.md)), Ispettore e comandi di modifica in alto, Cmd+T, Navigatore per scopo. Da proporre: preleva e trasferisci parametri ([05](specifiche/05-flusso-e-selezione.md), punto 6), schema di selezione Archicad, stato di ristrutturazione per strato. |
| CI delle PR | verde il 22/11/2026 | #588, #590 e #591 fallivano su Linux al passo "Translation catalogs" (`cargo i18n check`): corrette con `cargo i18n update` e ripubblicate; ricontrollate la sera: **tutti i controlli verdi** su #584, #585, #588, #590, #591 (Linux, Windows, macOS, IFC). Regola in [CLAUDE.md](CLAUDE.md): `cargo i18n check` prima di ogni push. Ancora nessuna risposta di IPedrax alle PR e alla #586; upstream fermo a 81ebe7f2. Se IPedrax unisce una delle PR, le altre avranno un conflitto nei `.pot`/`.po`: si risolve con `cargo i18n update`. |
| Demolito nello stato di fatto | chiuso il 22/11/2026 | Paolo ha capito che è il funzionamento del programma (le fasi come in Revit), non un errore. Per lavorare come in Archicad serve la **palette Ristrutturazione** ([07](specifiche/07-ristrutturazione.md)): è il prossimo lavoro dell'interfaccia. **Piano approvato il 22/11/2026** in [07](specifiche/07-ristrutturazione.md#piano-di-lavoro-approvato-da-paolo-il-22112026): si parte dal Passo 1 (motore: comando `renovation`), su `up/palette-ristrutturazione` da `main`. |
| Normativa italiana | proposta a IPedrax il 22/11/2026 ([#597](https://github.com/IPedrax/BIMCraft/pull/597), su `up/normativa-italiana`, unita in `it/main`) | `it-dm-1975` (DM 5/7/1975 per i locali, DM 236/1989 per scale, rampe e porte) e l'integrazione `it-fvg` (L.R. 44/1985 artt. 2, 6, 7 per edifici sotto i 400 m in zona sismica: 2,50 m, camere 8 e 12 m², soggiorno 12 m², finestre 1/10; L.R. 19/2009 art. 39 per i sottotetti: altezza media 1,90 m, finestre 1/20). Valori letti sui testi coordinati della Regione (44/1985 vigente dal 14/05/2024, 19/2009 dal 30/10/2026) e sul DM 236/1989; il seminterrato a 2,20 m non è nel testo vigente ed è stato tolto. Due preset: "Italia (Nazionale)" e "Italia (Friuli Venezia Giulia)". 5424 test verdi. **Da fare:** sopra i 400 m (2,40 m e 1/12) oggi si cambiano le regole a mano; altre regioni e i regolamenti comunali si aggiungono come integrazioni, un file JSON ciascuno. |
| Note per la Fase 5 | | `loads.rs` (`kind_of`) riconosce il tipo di zona (bagno, cucina, servizio…) solo da nomi portoghesi e inglesi: "Bagno" o "Cucina" non sono riconosciuti. Da rendere dati della normativa, con i nomi italiani. |
| Palette Ristrutturazione | Passi 1 e 2 fatti il 24/11/2026 | Passo 1 (comando `renovation`, [#612](https://github.com/IPedrax/BIMCraft/pull/612)) accettato da IPedrax (e741ed4b); `main` portato a 035aead0 e unito in `it/main`. Passo 2 (la palette nell'app) su `up/palette-ristrutturazione-app` (537a2017), unito in `it/main`, PR non ancora aperta: Disegna come (Segue la vista / esistente / da demolire / nuovo), Rendi … alla selezione, i filtri della vista come pulsanti, più la scelta **Comparativo** chiesta da Paolo (anche nel menu Ristrutturazione della vista; crea il filtro se manca). 6509 test verdi. Paolo ha notato che nella casa di esempio i colori sono quelli di Revit (demolito rosso tratteggiato, nuovo nero): i gialli e rossi sono nel [modello italiano](modelli/README.md). **Da fare:** Passo 3 (le tre piante esportate), Passo 4 (prova di Paolo col modello italiano), poi la PR. |
| Rune al posto di egui | 07/12/2026 | IPedrax ha unito 65 PR (736 commit) e il 4/12/2026 ha **tolto l'interfaccia egui**: l'app è ora `crates/ui-rune` (Rune), un workspace a sé con Rust 1.99.1 (`cd crates/ui-rune && cargo build --release`, il programma è `crates/ui-rune/target/release/bimcraft`). Unito in `it/main` (009ddb53). Con egui spariscono la palette Ristrutturazione e il Comparativo dell'interfaccia: la [#633](https://github.com/IPedrax/BIMCraft/pull/633) è ancora aperta ma scritta per egui; il codice resta su `up/palette-ristrutturazione-app` e nella cronologia. Del #633 restano nel motore `phasing::drawn_in` e `phasing::COMPARATIVE_FILTER`. In Rune il comando `renovation` si usa da Trova (Cmd+K) come modulo generico; Rune non ha ancora palette agganciabili, schede né il menu Ristrutturazione della vista. **Da decidere con Paolo:** chiedere a IPedrax (commento sulla #633) se rifà lui la palette in Rune o se la riscriviamo noi. |
| 2–7 | da fare | |
