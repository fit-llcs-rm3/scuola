# Found in translation · Sezione scuola

Sito statico (GitHub Pages + Jekyll), con testi modificabili tramite [Pages CMS](https://pagescms.org).

## Dove sono i contenuti

| Cosa | File |
|---|---|
| Titolo, progetto, iniziative, richiesta, piè di pagina | `_data/home.yml` |
| Le attività del catalogo (una per file) | `_attivita/*.md` |
| Immagini caricate | `assets/img/` |
| Modello grafico (non serve toccarlo per i testi) | `index.html` |
| Moduli di Pages CMS | `.pages.yml` |

## Pubblicazione (una volta sola)

1. Carica tutti i file nella radice del repository, compresa la cartella nascosta `.pages.yml`.
2. *Settings → Pages → Build and deployment*: Source **Deploy from a branch**, branch `main`, cartella `/ (root)`.
3. Dopo un paio di minuti il sito è su `https://<utente>.github.io/<repository>/`.

## Modificare i testi con Pages CMS

1. Vai su <https://app.pagescms.org> ed entra con l'account GitHub.
2. Autorizza l'accesso al repository e aprilo.
3. A sinistra trovi **Testi della pagina** e **Attività del catalogo**.
4. Modifica e salva: Pages CMS scrive le modifiche nel repository e GitHub Pages ripubblica il sito in un paio di minuti.

Per aggiungere un'attività: *Attività del catalogo → Add an entry*, compila i campi, indica la posizione nel catalogo.

## Convenzioni

- **Corsivo** nei titoli e nelle etichette: `*Commedia*`.
- **Scritta della tessera**: due righe brevi, una per riga.
- **Testo a fronte**: un verso o un paragrafo per riga. Per una corrispondenza evidenziata scrivi `{a|parole}` in una colonna e `{a|parole corrispondenti}` nell'altra, con la stessa lettera. Lettere diverse (`b`, `c`, …) per coppie diverse.
- **Immagine nel testo a fronte**: caricala nel campo *Colonna destra – immagine*; se presente, sostituisce il testo della colonna destra.
