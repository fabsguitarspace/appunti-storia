# Analisi — Chiusura e apparati del volume

- Data: 2026-12-20
- Stato: decisione accettata ([ADR 0002](../adr/0002-chiusura-apparati.md)) il 2026-12-20, con tutte le raccomandazioni. Lo stesso giorno D2 è stata precisata: lista di definizioni semplice invece della direttiva `glossary`, che aggiunge i termini all'indice generale. Glossario, linea del tempo, guida d'ascolto, indice dei nomi, bibliografia e sintesi per temi scritti il 2026-12-20: la chiusura è completa.
- Ambito e richiesta: progettare la chiusura prevista dall'[ADR 0001](../adr/0001-struttura-volume.md) («sintesi per temi, linea del tempo, guida d'ascolto, glossario, bibliografia, indice di musicisti ed ensemble») ora che i dieci capitoli sono scritti. L'analisi propone forma, fonti e ordine di lavoro; non scrive gli apparati e risponde, in forma di proposta, alla questione aperta della bibliografia di base.

## Problema e risultato atteso

I capitoli contengono già gran parte della materia degli apparati, ma sparsa: ogni capitolo ha «Ascolti guidati», «Parole del capitolo», «Fonti» e una nota editoriale. Gli apparati devono rendere il volume consultabile nel suo insieme (cercare un nome, un termine, una data, un ascolto) senza riscrivere i capitoli né duplicarne il contenuto in modo da doverlo mantenere due volte.

Risultato atteso: una decisione, per ciascuno dei sei elementi, su forma, fonte dei contenuti e regole di manutenzione, più un ordine di attuazione a passi approvabili uno per volta.

## Evidenze

### Il materiale esistente (misurato il 2026-12-20 su `src/docs/`)

| Capitolo | Parole | Ascolti | Voci in «Parole del capitolo» | Note a piè di pagina | Elenco puntato in «Fonti» |
|---|---|---|---|---|---|
| 1 | 5.519 | 5 | 9 | 19 | sì (4) |
| 2 | 6.071 | 9 | 8 | 24 | sì (4) |
| 3 | 4.356 | 7 | 8 | 11 | sì (6) |
| 4 | 5.673 | 8 | 10 | 19 | sì (6) |
| 5 | 6.481 | 9 | 11 | 28 | sì (5) |
| 6 | 7.138 | 13 | 11 | 33 | sì (4) |
| 7 | 4.982 | 10 | 8 | 20 | no |
| 8 | 8.927 | 12 | 10 | 45 | no |
| 9 | 10.791 | 14 | 12 | 58 | no |
| 10 | 11.641 | 23 | 9 | 75 | no |
| **Totale** | **71.579** | **110** | **96** | **332** | |

Fatti osservati:

- **Ascolti.** 110 ascolti, ognuno con dati del disco, collegamento YouTube, immagine e un'etichetta `.. _ascolto-…:` già usata dal testo con `:ref:`. Gli interpreti in grassetto distinti sono circa 150. Una guida d'ascolto può quindi rimandare agli ascolti senza ripeterne i dati.
- **Glossario.** 96 voci, con cinque termini presenti in due capitoli (*Banjo tenore*, *Banjo-chitarra*, *Pompe*, *Western swing*, *Improvvisazione libera*). Le definizioni doppie non sono identiche: *Pompe* nel capitolo 3 è riferita al Quintette, nel capitolo 8 al jazz manouche in generale. Le voci sono scritte come liste di definizioni reST, non con la direttiva `glossary`.
- **Fonti.** 332 note a piè di pagina e circa 960 collegamenti. I domini più citati: YouTube (119, gli ascolti), Wikipedia (98), Wikimedia Commons (91, le immagini), jazzdisco.org (48), DAHR (28), ECM (25), NPR (19), All About Jazz (16), Blue Note (15). Le opere a stampa citate sono poche (Rust, *Jazz and Ragtime Records*; Vernon su Reinhardt; Schmidt Horning; Cogswell). La forma delle fonti non è uniforme: i capitoli 1–6 aprono con un elenco puntato di fonti generali seguito dalle note; i capitoli 7–10 hanno solo note.
- **Nomi.** Nessuna voce d'indice (`.. index::`) nel volume. Il volume ha almeno un caso di pseudonimo che un indice deve risolvere (capitolo 2, «Due chitarre, un nome falso»).
- **Promessa al lettore.** Il capitolo 10 chiude con «Verso la chiusura», che annuncia «una sintesi per temi, una linea del tempo e una guida d'ascolto». Glossario, bibliografia e indice non sono annunciati.
- **Elementi ricorrenti dell'ADR 0001** già presenti come sezioni nei capitoli: strumenti e suono (in tutti), supporti e industria («Tre minuti per lato», «Dal 78 giri al disco a lunga durata», «Registrare in casa, vendere in rete», «Video e reti sociali»), musiciste («Le musiciste», «Musiciste a New York», più ritratti nei capitoli 8–10), geografie (sezioni su Parigi, Londra, Tokyo, Brasile, Europa).

### Precedenti nei volumi fratelli

- Teoria ha `src/docs/glossario.rst` con `.. glossary::` e `:sorted:`, 55 voci, ognuna con il rimando al capitolo tramite `:doc:`. I capitoli di Teoria non usano `:term:`. È l'unico glossario dei quattro volumi e il modello naturale.
- Nessun volume usa l'indice generale di Sphinx (`genindex`) o la direttiva `index`.

### Strumenti tecnici

- Sphinx 8.2.3: `glossary` e `index` sono direttive di base, senza dipendenze nuove. Da Sphinx 5.2 `genindex` si può inserire nel toctree come voce.
- Nel PDF (LuaLaTeX su Read the Docs) Sphinx stampa l'indice analitico in fondo al volume e ignora la voce `genindex` del toctree; con LuaLaTeX usa `xindy` per ordinare le voci (`latex_use_xindy` è vero per XeLaTeX e LuaLaTeX). Nell'ePub l'indice è incluso per impostazione predefinita.
- In locale non sono installati `lualatex`, `xindy` né il virtualenv del progetto: l'indice nel PDF si può verificare solo con una build su Read the Docs (o installando TeX in locale).

### Informazioni mancanti

- Il numero di pagine del PDF per capitolo (criterio 8 dell'ADR 0001) non è stato misurato in questa analisi, per la mancanza di TeX in locale. Conta per l'alternativa che toglie le «Parole del capitolo» dai capitoli.
- Non esiste ancora un elenco di opere generali sulla storia della chitarra jazz lette e verificate. *The Guitar in Jazz* (Sallis) è stato consultato solo nella presentazione dell'editore (analisi 001).

## Dipendenze e impatto

- **Sorgenti.** Nuove pagine in `src/docs/` e voci nel toctree di `index.rst`, fra `10-scena-attuale` e `note-di-rilascio`. L'indice dei nomi aggiunge marcatori `.. index::` nei dieci capitoli: markup invisibile nell'HTML, senza modifiche al testo.
- **Capitoli già pubblicati.** Restano invariati, salvo i marcatori d'indice e quanto stabilito per le «Parole del capitolo» (decisione D2) e per la forma delle fonti (D4). La frase «Verso la chiusura» del capitolo 10 va aggiornata se la chiusura comprende più di quanto annuncia.
- **Build.** Nessuna dipendenza nuova. `build.sh` usa `-W`: termini doppi in un `glossary` e riferimenti rotti fermano la build, il che fa da controllo gratuito.
- **Test.** `tests/` contiene solo il test delle note di rilascio. Un test di coerenza fra «Parole del capitolo» e glossario è facoltativo (D2).
- **Note di rilascio.** Ogni pagina pubblicata va nelle note di rilascio, sotto la data del push.
- **Volumi fratelli.** Nessun impatto. Il glossario di Storia è indipendente da quello di Teoria; dove un termine coincide (per esempio *Post-bop*) un rimando è facoltativo.
- **Criterio 8 dell'ADR 0001** (12 pagine piene) vale per i capitoli, non per gli apparati.

## Alternative e criteri di confronto

Criteri: utilità per chi consulta; nessuna duplicazione da mantenere; costo di ricerca nuova; resa in HTML, PDF ed ePub; coerenza con Teoria e con le regole dell'ADR 0001 (fonti, niente melodie).

### D1 — Pagine

1. **Una sola pagina «Chiusura» con sei sezioni.** Rispecchia alla lettera l'ADR; nell'HTML diventa una pagina lunghissima (glossario e indice da soli superano i capitoli più brevi), e il `genindex` non può stare dentro una pagina.
2. **Sei pagine sotto una voce «Apparati».** Navigazione chiara, ma la sintesi per temi, che è un testo di lettura, si confonde con gli strumenti di consultazione.
3. **Una pagina di chiusura narrativa più cinque apparati.** `chiusura.rst` contiene la sintesi per temi e chiude il racconto, come «Come leggere questa storia» lo apre; seguono `linea-del-tempo.rst`, `guida-ascolto.rst`, `glossario.rst`, `bibliografia.rst` e la voce `genindex` per l'indice dei nomi.

### D2 — Glossario e «Parole del capitolo»

1. **Glossario completo e «Parole del capitolo» invariate.** Il glossario riunisce le 96 voci in `.. glossary:: :sorted:`, come Teoria, con il rimando ai capitoli; i capitoli non cambiano. Costo: le definizioni esistono due volte e possono divergere. Si attenua con una regola: il glossario dà la definizione generale, il capitolo quella contestuale (come già succede per *Pompe*); un test opzionale verifica solo che ogni termine dei capitoli compaia nel glossario.
2. **Glossario unico e capitoli con soli rimandi.** Le definizioni si spostano nel glossario e la sezione del capitolo diventa un elenco di `:term:`. Una sola fonte, ma tocca dieci capitoli già rivisti, obbliga a leggere il glossario in un'altra pagina e può far scendere sotto le 12 pagine i capitoli più corti (3 e 7), da verificare.
3. **Glossario come solo elenco di termini con rimando al capitolo, senza definizioni.** Nessuna duplicazione, ma è un indice dei termini più che un glossario, e i cinque termini definiti in due capitoli restano senza una definizione unica.

### D3 — Guida d'ascolto

1. **Elenco completo dei 110 ascolti.** Una tabella per capitolo con interprete, titolo, anno e `:ref:` all'ascolto. Nessuna ricerca, ma ripete l'ordine dei capitoli e non aggiunge una guida.
2. **Un percorso scelto, in ordine cronologico.** Due o tre ascolti per capitolo (25–30 in tutto), ciascuno con una riga su che cosa ascoltare nel contesto dell'intero arco e il `:ref:` all'ascolto nel capitolo, dove restano dati, immagine e collegamento. Copre il secolo in poche ore d'ascolto.
3. **Itinerari per tema** (la chitarra nella sezione ritmica, il suono amplificato, la chitarra sola, le corde in più, fuori dalle forme…). Utili e originali, ma sovrapposti alla sintesi per temi.

### D4 — Bibliografia (e questione aperta «bibliografia di base per ogni capitolo»)

1. **Raccolta di tutte le fonti.** Circa 330 note e un centinaio di pagine Wikipedia: inutilizzabile come bibliografia.
2. **Bibliografia di base nella chiusura, organizzata per tipo e per periodo.** Opere generali e di riferimento; discografie e archivi (Rust, DAHR, jazzdisco.org, Library of Congress, Smithsonian, cataloghi delle etichette); una breve sezione per capitolo con le due o tre fonti principali già usate. Le note restano nei capitoli per i fatti specifici. Wikipedia non entra in bibliografia. Le opere a stampa entrano solo se consultate, o con la dicitura della pagina dell'editore.
3. **Bibliografia di base in testa alle «Fonti» di ogni capitolo.** Risponde alla questione aperta capitolo per capitolo e uniforma 7–10 a 1–6, ma lascia la chiusura senza bibliografia generale e tocca quattro capitoli.

### D5 — Indice di musicisti ed ensemble

1. **Indice scritto a mano** in una pagina reST con i rimandi ai capitoli. Controllo totale, ma si rompe a ogni revisione e non dà il numero di pagina nel PDF.
2. **Indice generato da uno script** che legge i nomi in grassetto degli ascolti e i titoli di sezione. Prende solo una parte dei nomi ed è fragile.
3. **Direttive `.. index::` di Sphinx.** Una voce alla prima trattazione significativa di un nome in ogni capitolo, non a ogni citazione; forma «Cognome, Nome» per le persone e nome per esteso per gli ensemble; voci `see:` per pseudonimi e varianti. HTML, PDF (con numeri di pagina) ed ePub senza lavoro in più. Costo: un passaggio su tutti i capitoli, stimato in 200–300 voci.

### D6 — Linea del tempo

1. **Tabella** (`list-table`) anno, evento, capitolo. Leggibile in HTML; nel PDF una tabella lunga richiede `:class: longtable` e va a capo male sui testi lunghi.
2. **Elenco per decennio.** Una sezione per decennio, voci «anno — evento (:doc:`capitolo`)». Stessa informazione, resa più robusta in PDF ed ePub.

In entrambi i casi, regola dei contenuti: solo date e fatti già nei capitoli, con le stesse cautele («una delle prime registrazioni conservate»); dove un capitolo segnala una divergenza, la linea del tempo lo indica e rimanda alla nota. Nessuna ricerca nuova.

### Sintesi per temi

Non ha alternative di forma rilevanti: è l'unica parte da scrivere ex novo. Temi proposti, tutti già presenti come elementi ricorrenti nei capitoli: il ruolo nel gruppo (dalla sezione ritmica al solista, al compositore e al bandleader); strumenti e suono; supporti e industria (dal 78 giri allo *streaming*); geografie e circuiti; scuole, club e rete; le musiciste. Regola: nessun fatto nuovo, ogni affermazione rimanda al capitolo che la documenta; le fonti restano nei capitoli.

## Raccomandazione

- **D1:** alternativa 3, una pagina di chiusura narrativa e cinque apparati.
- **D2:** alternativa 1, glossario completo con definizioni generali e capitoli invariati. È coerente con Teoria, non tocca testi già rivisti e non mette a rischio il criterio delle 12 pagine. Le cinque voci doppie ricevono nel glossario una definizione unica e generale.
- **D3:** alternativa 2, percorso cronologico di 25–30 ascolti con rimandi. Gli itinerari per tema confluiscono nella sintesi per temi, che può citare gli ascolti con `:ref:`.
- **D4:** alternativa 2. Risponde così alla questione aperta: la bibliografia di base sta nella chiusura, con una sezione per capitolo; le «Fonti» dei capitoli restano come sono, compresa la differenza di forma fra 1–6 e 7–10 (da uniformare solo se lo chiedi).
- **D5:** alternativa 3, direttive `index` di Sphinx, con la voce `genindex` nel toctree.
- **D6:** alternativa 2, elenco per decennio.

Limiti: la bibliografia di base rischia di essere sbilanciata verso fonti in rete e discografiche, perché poche opere generali a stampa sono state lette; va dichiarato in una nota. L'indice nel PDF dipende da `xindy` su Read the Docs, da verificare alla prima build.

Decisioni da prendere: D1–D6. Accettate le scelte, si registrano in un ADR 0002 («Chiusura e apparati»), che chiude anche la questione aperta sulla bibliografia dell'ADR 0001. La frequenza di revisione del capitolo 10 resta fuori da questa analisi.

## Piano di verifica ed eventuale attuazione

Ordine proposto, un passo per volta, ciascuno con proposta, branch, approvazione, poi commit e push su tua richiesta:

1. **ADR 0002** con le decisioni prese.
2. **Glossario** (`glossario.rst`): è il passo più meccanico e fissa la struttura del toctree. Accettazione: 96 voci ridotte a 91 termini unici, ordinate, ognuna con il rimando al capitolo; build `-W` pulita.
3. **Linea del tempo**: solo date presenti nei capitoli, ognuna con il capitolo di riferimento.
4. **Guida d'ascolto**: 25–30 rimandi `:ref:` validi, almeno due ascolti per capitolo, nessun dato discografico ripetuto.
5. **Indice dei nomi**: marcatori nei dieci capitoli, voce `genindex` nel toctree; controllo nell'HTML e nel PDF di Read the Docs (ordinamento, lettere accentate, voci `see:`).
6. **Bibliografia**: opere di riferimento, discografie e archivi, una sezione per capitolo; nessuna voce Wikipedia; nota sui limiti.
7. **Sintesi per temi** (`chiusura.rst`), per ultima perché rilegge tutto il volume; aggiornamento di «Verso la chiusura» nel capitolo 10.

Ogni passo aggiorna `Docs/README.md`, `Docs/architettura.md` e le note di rilascio.

Rischi: duplicazione delle definizioni (mitigata dalla regola generale/contestuale); voci d'indice incoerenti fra capitoli (mitigata da una convenzione scritta nell'ADR); sintesi che introduce fatti nuovi senza fonte (mitigata dalla regola del rimando al capitolo).

## Collegamenti

- [ADR 0001 — Struttura cronologica con elementi ricorrenti](../adr/0001-struttura-volume.md)
- [Analisi 001 — Struttura del volume](001-struttura-volume-chitarra-jazz.md)
- Teoria, `../appunti-teoria/src/docs/glossario.rst` (precedente per il glossario)
