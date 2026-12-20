# ADR 0002 — Chiusura e apparati

- Stato: Accettato il 2026-12-20; attuato per intero il 2026-12-20 (ultimo passo, la sintesi per temi)
- Data: 2026-12-20
- Decisore: utente responsabile dei progetti
- Ambito: questo progetto
- Analisi collegata: [Chiusura e apparati del volume](../analisi/002-chiusura-apparati.md)

## Contesto ed evidenze

L'[ADR 0001](0001-struttura-volume.md) prevede, dopo i dieci capitoli, una chiusura con «sintesi per temi, linea del tempo, guida d'ascolto, glossario, bibliografia, indice di musicisti ed ensemble». Al 20 dicembre 2026 i dieci capitoli sono scritti. L'ADR 0001 lascia aperta la questione della bibliografia di base per ogni capitolo.

Osservazioni (analisi 002, misure sui sorgenti del 20 dicembre 2026):

- I capitoli contengono già quasi tutto il materiale degli apparati: 110 ascolti, ciascuno con un'etichetta `ascolto-…` richiamabile con `:ref:`; 96 voci nelle «Parole del capitolo», di cui cinque termini definiti in due capitoli con definizioni non identiche; 332 note a piè di pagina e circa 960 collegamenti, con molte pagine Wikipedia e poche opere a stampa.
- Le «Fonti» non hanno forma uniforme: i capitoli 1–6 aprono con un elenco di fonti generali, i capitoli 7–10 hanno solo note.
- Il volume non ha voci d'indice. Teoria ha un glossario con la direttiva `glossary` (`:sorted:`) e il rimando al capitolo con `:doc:`.
- Il capitolo 10 chiude con «Verso la chiusura», che annuncia sintesi per temi, linea del tempo e guida d'ascolto.

Limiti: in locale mancano TeX e `xindy`, quindi la resa dell'indice nel PDF si verifica sulla build di Read the Docs. Le opere generali a stampa lette e verificate sono poche.

## Opzioni considerate

Le alternative complete, con costi e rischi, sono nell'analisi 002. In sintesi:

- **D1, pagine:** una pagina unica; sei pagine di apparati; una pagina di chiusura narrativa più cinque apparati.
- **D2, glossario:** glossario completo con «Parole del capitolo» invariate; glossario unico con i capitoli ridotti a rimandi `:term:`; elenco di termini senza definizioni.
- **D3, guida d'ascolto:** elenco completo dei 110 ascolti; percorso cronologico scelto; itinerari per tema.
- **D4, bibliografia:** raccolta di tutte le fonti; bibliografia di base nella chiusura; bibliografia di base in testa alle «Fonti» di ogni capitolo.
- **D5, indice dei nomi:** scritto a mano; generato da uno script; direttive `index` di Sphinx.
- **D6, linea del tempo:** tabella; elenco per decennio.

Mantenere lo stato attuale lascerebbe il volume senza strumenti di consultazione e senza la chiusura annunciata dal capitolo 10.

## Decisione

Accettata dall'utente il 20 dicembre 2026, con le raccomandazioni dell'analisi 002.

**D1 — Pagine.** Una pagina di chiusura narrativa e cinque apparati, nel toctree di `index.rst` fra `10-scena-attuale` e `note-di-rilascio`, in quest'ordine:

1. `chiusura.rst` — sintesi per temi;
2. `linea-del-tempo.rst`;
3. `guida-ascolto.rst`;
4. `glossario.rst`;
5. `bibliografia.rst`;
6. `genindex` — indice di musicisti ed ensemble.

Le pagine possono essere pubblicate una per volta, nell'ordine di attuazione indicato sotto; ciascuna entra nel toctree quando è pronta.

**D2 — Glossario.** `glossario.rst` riunisce tutte le voci delle «Parole del capitolo» in una lista di definizioni reST, nella stessa forma delle «Parole del capitolo», in ordine alfabetico italiano fissato a mano (lettera per lettera, senza tener conto di spazi, trattini, accenti e corsivi; i numeri prima). Non si usa la direttiva `glossary`, come invece fa Teoria: provandola il 20 dicembre 2026 è emerso che Sphinx aggiunge sempre ogni termine all'indice generale, contro D5, e che `:sorted:` manda «Đàn bầu» dopo la Z (correzione scelta dall'utente lo stesso giorno). Ogni voce ha una definizione generale e il rimando, con `:doc:`, al capitolo o ai capitoli che usano il termine. I termini definiti in più capitoli hanno una sola voce. Le «Parole del capitolo» restano invariate: il capitolo dà la definizione nel suo contesto, il glossario quella generale. Una voce nuova in un capitolo va aggiunta anche al glossario.

**D3 — Guida d'ascolto.** `guida-ascolto.rst` propone un percorso cronologico di 25–30 ascolti, almeno due per capitolo. Ogni voce ha interprete e titolo, una o due frasi su che cosa ascoltare nell'arco dell'intero volume e il rimando `:ref:` all'ascolto del capitolo. Dati del disco, immagini e collegamenti YouTube restano solo nei capitoli. Gli itinerari per tema non diventano una sezione a parte: la sintesi per temi può citare gli ascolti con `:ref:`.

**D4 — Bibliografia.** `bibliografia.rst` è la bibliografia di base del volume, organizzata così:

- opere generali e di riferimento;
- discografie, archivi e cataloghi (per esempio Rust, DAHR, Jazz Discography Project, Library of Congress, Smithsonian, cataloghi delle etichette);
- una sezione per capitolo con le principali fonti già usate nel capitolo.

Wikipedia non entra in bibliografia. Un'opera a stampa entra solo se è stata consultata; se se ne conosce solo la presentazione dell'editore, la voce lo dice. Una nota dichiara il peso delle fonti in rete e discografiche. Le note dei capitoli restano la fonte dei fatti specifici, e le «Fonti» dei capitoli restano come sono, compresa la differenza di forma fra 1–6 e 7–10.

Questa decisione chiude la questione aperta dell'ADR 0001 sulla bibliografia di base per ogni capitolo: la bibliografia di base sta nella chiusura, con una sezione per capitolo.

**D5 — Indice di musicisti ed ensemble.** Direttive `.. index::` di Sphinx nei capitoli e voce `genindex` nel toctree. Convenzioni:

- una voce alla prima trattazione significativa di un nome in ogni capitolo, non a ogni citazione;
- persone nella forma `single: Cognome, Nome` (`single: Reinhardt, Django`; `single: Johnson, Lonnie`), anche per i nomi d'arte; un nome d'arte di una sola parola resta com'è;
- ensemble con il nome per esteso, senza articolo iniziale (`single: Quintette du Hot Club de France`);
- pseudonimi e varianti con voci `see:` verso la forma principale (per esempio `see: Dunn, Blind Willie; Lang, Eddie`, lo pseudonimo del capitolo 2);
- la direttiva sta subito prima del paragrafo o della sezione a cui si riferisce, senza cambiare il testo.

Non si indicizzano luoghi, etichette, strumenti o termini: questi stanno nel glossario o nella linea del tempo.

Precisazione approvata dall'utente il 20 dicembre 2026, all'attuazione. In un capitolo un musicista o un ensemble ha una voce se il testo lo presenta in grassetto, se compare nel titolo di una sezione, se è l'interprete (il nome in grassetto) di un ascolto guidato o se è nominato almeno due volte nel testo, con il nome completo o con il solo cognome; contano il testo prima di «Ascolti guidati», didascalie comprese, e i nomi in grassetto degli ascolti, non «Parole del capitolo», «Fonti» e i dati dei dischi. La voce sta davanti al paragrafo del grassetto, altrimenti della prima citazione, altrimenti subito dopo l'intestazione dell'ascolto; davanti alla lista intera se il paragrafo è in una lista, davanti all'etichetta `.. _…:` se ce n'è una. Restano fuori chi non è musicista (produttori, tecnici del suono, liutai, critici, fotografi), chi è citato una sola volta di passaggio, chi compare solo nei dati di un disco e i gruppi che portano il nome del capofila («Count Basie and His Orchestra»), indicizzati sotto il capofila; restano ensemble i gruppi che il testo chiama con un nome proprio (*Tony Williams Lifetime*, *Pat Metheny Group*). Particelle: davanti nei cognomi americani e italoamericani (*Van Eps, Fred*; *Di Meola, Al*; *St. Cyr, Johnny*), in fondo in quelli olandesi, spagnoli e portoghesi (*Ruller, Jesse van*; *Lucía, Paco de*); *Lê, Nguyên*; *Pedersen, Niels-Henning Ørsted*, perché la forma danese crea una lettera «Ø» a parte. Chi aggiunge un musicista in grassetto aggiunge anche la sua voce.

**D6 — Linea del tempo.** `linea-del-tempo.rst` è un elenco diviso per decennio, con voci «anno — evento (:doc:`capitolo`)». Entrano solo date e fatti già presenti nei capitoli, con le stesse cautele di formulazione («una delle prime registrazioni conservate»). Se un capitolo segnala in nota una divergenza di date, la voce lo dice e rimanda al capitolo.

**Sintesi per temi.** `chiusura.rst` è l'unica parte scritta ex novo. Temi: il ruolo della chitarra nel gruppo; strumenti e suono; supporti e industria, dal 78 giri allo *streaming*; geografie e circuiti; scuole, club e rete; le musiciste. Nessun fatto nuovo: ogni affermazione rimanda al capitolo che la documenta, e le fonti restano nei capitoli. Si scrive per ultima, perché rilegge tutto il volume.

**Ordine di attuazione.** Glossario; linea del tempo; guida d'ascolto; indice dei nomi; bibliografia; sintesi per temi. Ogni passo è proposto, applicato su un branch e approvato separatamente; commit, push e unione a `main` solo su richiesta dell'utente.

## Conseguenze

- **Editoriali.** I capitoli non cambiano nel testo. Cambiano solo per i marcatori `index` (invisibili nell'HTML) e, con la sintesi per temi, per l'ultimo paragrafo di «Verso la chiusura» del capitolo 10, da allineare agli apparati effettivi.
- **Manutenzione.** Le definizioni dei termini esistono due volte, una nel capitolo e una nel glossario. Chi modifica le «Parole del capitolo» controlla la voce del glossario e il suo posto nell'ordine alfabetico. Una revisione dei capitoli che sposta o rinomina un ascolto controlla i rimandi della guida; la build con `-W` segnala i riferimenti rotti. Una revisione del capitolo 10 controlla la linea del tempo e la sezione del capitolo 10 in bibliografia.
- **Tecniche.** Nessuna dipendenza nuova: il glossario è una lista reST, `index` e `genindex` sono di Sphinx. Nel PDF l'indice analitico viene stampato in fondo al volume, con i numeri di pagina, e la voce `genindex` del toctree viene ignorata; nell'ePub l'indice è incluso.
- **Media.** Nessuna immagine o collegamento YouTube nuovo: gli apparati rimandano ai capitoli.
- **Progetti fratelli.** Nessun impatto. Il glossario di Storia è indipendente da quello di Teoria; i rimandi fra i due sono facoltativi, come stabilito dall'ADR 0001.
- **Note di rilascio.** Ogni pagina pubblicata va nelle note di rilascio, sotto la data del push.
- **Reversibilità.** Le pagine degli apparati sono separate e si possono rivedere o togliere senza toccare i capitoli; i marcatori d'indice si tolgono senza effetti sul testo.

## Verifica

Per ogni apparato, prima della pubblicazione:

1. build HTML con `-W` senza avvisi;
2. glossario: tutti i termini delle «Parole del capitolo» presenti, una voce per termine, ognuna con il rimando al capitolo, in ordine alfabetico;
3. linea del tempo: ogni data presente nel capitolo indicato, divergenze segnalate;
4. guida d'ascolto: 25–30 rimandi `:ref:` validi, almeno due per capitolo, nessun dato discografico ripetuto;
5. indice: voci nella forma stabilita, pseudonimi risolti; controllo dell'ordinamento e delle lettere accentate nell'HTML e nel PDF di Read the Docs;
6. bibliografia: nessuna voce Wikipedia, opere a stampa solo se consultate o dichiarate come tali, nota sui limiti delle fonti;
7. sintesi per temi: nessuna affermazione senza rimando a un capitolo;
8. aggiornati `Docs/README.md`, `Docs/architettura.md` e le note di rilascio.

Il criterio delle 12 pagine dell'ADR 0001 vale per i capitoli, non per gli apparati.

Questione aperta, fuori da questo ADR: frequenza di revisione del capitolo 10 (ADR 0001).

## Collegamenti

- Analisi collegata: [Chiusura e apparati del volume](../analisi/002-chiusura-apparati.md).
- Precisa e completa l'[ADR 0001](0001-struttura-volume.md) per la chiusura; ne chiude la questione aperta sulla bibliografia di base.
- Precedente per il glossario: Teoria, `../appunti-teoria/src/docs/glossario.rst` (con la direttiva `glossary`, qui non adottata: vedi D2).
- Indice documentale: [Docs README](../README.md).
