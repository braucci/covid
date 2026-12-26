# COVID-19 Italia: andamento e spline

Webapp in un solo file (`index.html`) per studiare l'evoluzione del COVID-19 in Italia, a livello
nazionale e regionale, su un periodo a scelta, e per determinare la spline cubica che meglio
rappresenta i dati. Interfaccia in stile desktop monocromatico anni '80, per computer, tablet e telefono.

Dati e font sono incorporati: la pagina funziona anche senza rete.

## Dati

Fonte: [pcm-dpc/COVID-19](https://github.com/pcm-dpc/COVID-19), Dipartimento della Protezione Civile,
dati forniti dal Ministero della Salute, licenza CC-BY-4.0. File usati:

- `dati-andamento-nazionale/dpc-covid19-ita-andamento-nazionale.csv`
- `dati-regioni/dpc-covid19-ita-regioni.csv`

La serie incorporata va dal 24 febbraio 2020 all'8 gennaio 2025 (1781 giorni, 22 territori, 12 campi),
compressa senza perdite.

### Se i dati cambiano

All'apertura, al più una volta al giorno, la pagina legge il file nazionale dal repository; se differisce da
quello in uso rilegge anche il file regionale. I dati nuovi restano memorizzati nel browser.
Lo stesso si ottiene a comando con *Archivio, Aggiorna i dati*.

### Se cambia l'indirizzo del repository dei dati

*Archivio, Origine dei dati…*: si indicano il nuovo indirizzo (pagina GitHub, anche con ramo e cartella, oppure
una cartella web in https che consenta l'accesso da altri siti) e i percorsi dei due file. I CSV devono
conservare i nomi dei campi attuali. In alternativa, *Archivio, Apri CSV dal dispositivo…*.

### Per aggiornare la pagina pubblicata

Le modifiche precedenti valgono solo nel browser in cui sono fatte. *Archivio, Salva pagina aggiornata…*
produce un nuovo `index.html` con i dati e l'indirizzo correnti incorporati: basta caricarlo nel repository
al posto del precedente.

## Funzioni

- Italia, Regioni e Province autonome: fino a quattro territori a confronto.
- 15 grandezze: flussi giornalieri, grandezze di stato, cumulate; media mobile centrata su 7 giorni.
- Periodo: finestra trascinabile sulla serie completa, date, anni.
- Spline cubica naturale: ottima, interpolante (λ = 0) o a rigidezza manuale.
- Derivata prima in forma analitica, indicatori, tabella dei valori.
- Ordinate lineari o logaritmiche; bianco e nero o a colori, sempre con tratti e marcatori diversi.
- Riproduzione dell'andamento nel tempo e video MP4 (H.264, 1920 × 1080, 30 fotogrammi al secondo).
- Figure in PDF vettoriale e in PNG a 300 dpi, larghezza 180 mm; valori in CSV.

Scorciatoie: `P` riproduci, `1` `2` `3` tipo di spline, `+` `-` rigidezza, `M` media mobile,
`L` logaritmica, `C` colore, `G` griglia, `D` derivata, `T` tabella, `E` esporta, `V` video, `A` tutto il periodo.

## Metodo

Si minimizza `J(f) = Σ (yᵢ − f(tᵢ))² + λ ∫ f″(t)² dt`; il minimo è una spline cubica naturale con nodi nei
dati (Reinsch). Il sistema pentadiagonale `(R + λ QᵀQ) γ = Qᵀy` è risolto con fattorizzazione LDLᵀ in O(n);
i gradi di libertà `ν = tr A(λ)` si ottengono dalle bande centrali dell'inversa (Hutchinson e de Hoog).

Scelta di λ:

- **Convalida a blocchi** (predefinita): una settimana su cinque è esclusa a turno e usata per misurare
  l'errore di previsione. Non è influenzata dalla ciclicità settimanale delle notifiche.
- **GCV**: `GCV(λ) = (RSS/n) / (1 − ν/n)²`, adatta a errori incorrelati. Usata sempre sotto le 8 settimane.

Dove una cumulata (deceduti, tamponi) decresce per un ricalcolo, il tratto è sostituito da
un'interpolazione lineare prima di calcolare gli incrementi giornalieri; il totale è conservato.

## Verifica

- Nucleo numerico confrontato con un calcolo matriciale denso e con SciPy su 11 casi:
  scarto relativo massimo 1·10⁻¹¹.
- Dati incorporati confrontati con i CSV originali: 470 184 valori, nessuna differenza.

## Requisiti

Safari e iPadOS/iOS 16.4, Chrome 94, Edge 94, Firefox 130 o versioni successive.

## Pubblicazione su GitHub Pages

1. Caricare nel repository i file di questa cartella.
2. Settings, Pages, Source: *Deploy from a branch*, ramo `main`, cartella `/ (root)`.
3. La pagina risponde all'indirizzo `https://<utente>.github.io/<repository>/`; quella dell'autore è <https://braucci.github.io/covid/>.

La pagina non contiene riferimenti al proprio indirizzo: può essere spostata in un altro repository o sito
senza modifiche.

## Licenze

Codice: MIT, © B. Raucci. Dati: CC-BY-4.0, Dipartimento della Protezione Civile.
Font Pixelify Sans e VT323: SIL Open Font License 1.1 (`LICENSE-FONTS.txt`).
