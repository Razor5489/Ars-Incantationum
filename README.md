# Incantesimi

Edizione del 7 dicembre 2026: trattato in sette anni, con quattro lezioni per annualità. Il Semestre 1 (Settimana 1) comprende le lezioni 1 e 2. Il Semestre 2 (Settimana 2) comprende le lezioni 3 e 4.

Il sito è contenuto interamente in `index.html`; immagini delle pagine, stili e lettore sono incorporati. Non richiede servizi esterni per leggere il volume.

- `manoscritto.md`: testo integrale ordinato per capitoli.
- `curriculum.json`: assegnazioni scolastiche e lezioni, con le note originali per il confronto editoriale.
- `book-source.json`: pagine e indice della nuova edizione.
- `build-book.py`: reinserisce il modello delle pagine nel lettore dopo una modifica a `book-source.json`.
- `revisione.json`: criteri di selezione e riscontro della revisione.

Le versioni precedenti rimangono nella cronologia Git. I dati e le pagine del vecchio programma sono stati sostituiti per evitare letture o ricostruzioni incoerenti.

## Edizione illustrata

Sette tavole a colori aprono le annualità; tre vignette accompagnano Confundo, Favilla e Fragmen. Il manoscritto teorico è identico alla versione precedente. Le immagini sono illustrazioni originali contemporanee in stile incisione colorata e acquerello ottocentesco, non fotografie storiche.

Le tavole sono incorporate nel lettore per permettere la lettura senza dipendenze esterne. I file JPEG ottimizzati e i prompt di creazione sono conservati in `illustrations/`. Il modello in `book-source.json` contiene anche i dati delle immagini.
