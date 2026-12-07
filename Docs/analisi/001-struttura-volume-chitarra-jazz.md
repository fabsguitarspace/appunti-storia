# Analisi — Struttura del volume sulla chitarra jazz

- Data: 2026-12-07
- Stato: decisione accettata ([ADR 0001](../adr/0001-struttura-volume.md)) il 2026-12-07. Capitoli non ancora creati.
- Ambito e richiesta: proporre una panoramica di capitoli e sezioni che racconti l'evoluzione storica della chitarra jazz dalle origini del Novecento alla scena attuale. Questa proposta definisce l'architettura editoriale; non approva ancora la scaletta né modifica le pagine pubblicate.

## Problema e risultato atteso

Il repository contiene lo scheletro Sphinx del volume, ma non ha ancora un indice storico né capitoli. Serve un percorso abbastanza ampio da mostrare come siano cambiati ruolo, suono, strumenti, pratiche e circuiti della chitarra jazz, senza ridurre la storia a una successione di singoli virtuosi o a una linea unica che parte dagli Stati Uniti e termina nel presente.

Risultato atteso: una scaletta leggibile, con periodi orientativi, sezioni per ciascun capitolo, temi ricorrenti e apparati finali. Le date devono aiutare a orientarsi, lasciando visibili sovrapposizioni e sviluppi paralleli. I nomi proposti sono piste per la ricerca e l'ascolto, non una classifica né un canone già approvato.

## Evidenze

### Stato del progetto

- Prima di questa proposta, `Docs/README.md` indicava come da decidere perimetro, indice e impostazione didattica; ora registra la scaletta accettata con l'ADR 0001.
- `src/docs/index.rst` include al momento solo introduzione e note di rilascio; i capitoli storici non esistono.
- `Docs/architettura.md` descrive un volume Sphinx/Read the Docs senza pipeline musicale. La scaletta non richiede nuove dipendenze tecniche.
- Il flusso locale ARCHITECT richiede di documentare analisi e ADR in `Docs` e chiarisce che una proposta non equivale a una decisione accettata. Perciò questo lavoro non inserisce ancora pagine di capitolo nell'indice pubblicato.

### Evidenze storiche e fonti consultate

- La presentazione editoriale di *The Guitar in Jazz*, antologia di saggi curata da James Sallis, copre una traiettoria che va da Nick Lucas ed Eddie Lang a Jim Hall e Ralph Towner, con approfondimenti su Charlie Christian, Django Reinhardt, Joe Pass, swing e fingerstyle. È un riferimento per l'ampiezza possibile del campo, non una fonte sufficiente per verificare ogni fatto storico: [University of Nebraska Press, *The Guitar in Jazz*](https://www.nebraskapress.unl.edu/nebraska/9780803242500/the-guitar-in-jazz/).
- Il Lemelson Center dello Smithsonian collega le esigenze di volume delle orchestre e della registrazione alla ricerca sull'amplificazione; ricorda anche i ruoli pionieristici di Eddie Durham e Charlie Christian. Questo invita a raccontare insieme innovazione tecnica, contesto d'ensemble e lavoro musicale, evitando di attribuire a una sola persona un passaggio complesso: [Smithsonian Lemelson Center, *The Invention of the Electric Guitar*](https://invention.si.edu/invention-stories/invention-electric-guitar).
- La Library of Congress colloca nel 1934 la formazione del Quintette du Hot Club de France con Django Reinhardt e Stéphane Grappelli. La traiettoria europea può quindi apparire come filone coevo e con contesto proprio, non come appendice tardiva della storia statunitense: [Library of Congress, *Le Jazz Hot!*](https://blogs.loc.gov/nls-music-notes/2017/01/le-jazz-hot/).
- La biografia di Charlie Christian pubblicata da Blue Note descrive l'apprendistato con Eddie Durham, l'uso della chitarra amplificata dal 1937, l'ingresso nel sestetto di Benny Goodman nel 1939 e l'influenza sui musicisti bebop: [Blue Note, Charlie Christian](https://www.bluenote.com/artist/charlie-christian/). È una fonte discografica utile per una prima mappa, da affiancare a studi storici e fonti d'archivio nei capitoli.
- La Library of Congress attribuisce a Laurindo Almeida un ruolo nello sviluppo del jazz samba e documenta la sua attività fra chitarra classica e popolare: [Library of Congress, Laurindo Almeida Papers](https://findingaids.loc.gov/repositories/15/resources/1397). È un punto di partenza per approfondire i collegamenti brasiliani con fonti musicali e storiche specifiche.
- Le pagine di Blue Note su Jim Hall e Grant Green mostrano quanto fossero diverse le pratiche del dopoguerra, dalla formazione cameristica e l'interazione nei piccoli gruppi al blues, all'hard bop e alle formazioni con organo: [Jim Hall](https://www.bluenote.com/artist/jim-hall/), [Grant Green](https://www.bluenote.com/artist/grant-green/).
- La biografia e la discografia ufficiali di Mary Halvorson documentano una scena attuale in cui convivono attività da compositrice, bandleader, collaboratrice e progetti per ensemble diversi, con uscite recenti: [Mary Halvorson, biografia](https://www.maryhalvorson.com/about), [discografia](https://www.maryhalvorson.com/media). È un esempio per il metodo di aggiornamento, non una selezione definitiva dei protagonisti contemporanei.

### Volumi fratelli

- Pratica, «Percorsi d'autore» (`src/docs/10-percorsi-autore.rst` e `src/docs/autori/*.rst`), e Teoria, `src/docs/13-percorsi-autore.rst`, hanno un percorso per dieci chitarristi: Django Reinhardt, Charlie Christian, Wes Montgomery, Jim Hall, Pat Metheny, Joe Pass, George Benson, Pat Martino, John Scofield, John McLaughlin. Gli esempi dei percorsi sono composizioni originali, non trascrizioni.
- Repertorio, ADR 0002: nessuna melodia in alcuna forma; ascolti con collegamenti YouTube, anche caricamenti di terzi. Storia ha già `link-youtube.js`, identico negli altri volumi.

### Limiti delle fonti

Le fonti hanno peso diverso: Smithsonian e Library of Congress sono istituzionali; le pagine Blue Note sono biografie promozionali dell'etichetta; di *The Guitar in Jazz* è stata letta solo la presentazione dell'editore. Bastano per una scaletta, non per la stesura.

Fonti web consultate il 7 dicembre 2026. La scaletta è un'ipotesi editoriale basata su queste evidenze e su periodizzazioni orientative; la ricerca per ogni capitolo dovrà verificare date, attribuzioni, registrazioni e contesti con più fonti indipendenti.

## Dipendenze e impatto

- Sorgenti coinvolte: per ora solo questa analisi, il successivo ADR e l'indice documentale in `Docs/README.md`. Nessun file in `src/docs/` viene cambiato prima dell'accettazione.
- Struttura tecnica: non servono nuove dipendenze, LilyPond, audio incorporato o risorse musicali generate. Il normale toctree Sphinx basterà una volta approvati i capitoli.
- Rapporto con i volumi fratelli: Storia fornisce contesto e cronologia. Rimanda a Teoria per i concetti armonici e a Pratica per le applicazioni strumentali, senza duplicarne gli esercizi. Per i dieci chitarristi con un percorso d'autore, Storia racconta contesto e ruolo senza ripetere il percorso. I rimandi fra Storia e gli altri volumi, nei due sensi, sono consigliati ma non obbligatori (scelta dell'utente del 7 dicembre 2026). I collegamenti a Repertorio possono guidare l'ascolto degli standard.
- Ascolti e materiali: niente trascrizioni, melodie o audio tratto da registrazioni; ascolti tramite YouTube come in Repertorio, ciascuno con i dati del disco e un'immagine, di norma la copertina (scelta dell'utente del 7 dicembre 2026); citazioni brevi con fonte; immagini anche protette (copertine, foto stampa, foto storiche), a bassa risoluzione, con autore e fonte e rimozione su richiesta, per scelta dell'utente del 7 dicembre 2026 (dettagli nell'ADR 0001).
- Costo principale: ricerca documentaria e cura della selezione di ascolti; il capitolo contemporaneo richiederà aggiornamenti periodici.

## Alternative e criteri di confronto

1. **Mantenere lo stato attuale.** Nessun indice, nessun rischio di anticipare decisioni, ma il volume non ha ancora un percorso per scrivere o valutare i capitoli.
2. **Indice solo per temi.** Favorisce confronti su tecnica, strumenti e stili; rende però meno immediata la lettura delle trasformazioni nel tempo e dei passaggi fra contesti.
3. **Indice cronologico per figure e periodi senza temi ricorrenti.** È facile da seguire, ma rischia di presentare i musicisti come tappe isolate e di appiattire gli sviluppi paralleli.
4. **Cronologia per periodi e correnti, con elementi ricorrenti.** Offre un asse leggibile, ammette sovrapposizioni e geografie diverse e aiuta a collegare scelte sonore, tecnologia e contesto. Richiede più disciplina nel limitare ripetizioni.

Criteri: copertura dal primo Novecento a oggi; chiarezza della cronologia; attenzione a geografie e comunità diverse; distinzione fra storia, teoria e tecnica; verificabilità delle affermazioni; sostenibilità degli aggiornamenti.

## Raccomandazione

Adottare come proposta la quarta alternativa: dieci capitoli cronologici con date orientative e correnti sovrapposte, più quattro elementi ricorrenti: ascolto guidato, strumenti e suono, geografie e circuiti, passaggio al capitolo successivo. Il decimo capitolo è dedicato alla scena attuale, come quadro datato e aggiornabile, non come verdetto definitivo sul presente. Rispetto alla prima stesura del 7 dicembre 2026, la revisione dello stesso giorno ha separato free e improvvisazione libera (capitolo 7, ora dagli anni 1960) da post-bop e tradizioni acustiche (capitolo 8) e ha riunito nuove generazioni e scena attuale nel capitolo 9. Lo stesso giorno l'utente ha chiesto un capitolo a sé per la scena attuale: il capitolo 9 copre gli anni 1990–2010, il 10 il presente.

### Panoramica proposta

#### Apertura — Come leggere questa storia

- Perché la chitarra è entrata in formazioni jazz diverse e come cambiano le fonti disponibili nel tempo.
- Legenda per date, registrazioni, ristampe e riquadri d'ascolto.
- Nota di metodo: periodi sovrapposti, differenze regionali e cautele nell'uso di parole come “primo”, “inventore” o “capostipite”.

#### 1. Tra banjo e chitarra: le premesse (circa 1900–1920)

- Ragtime, blues, bande da ballo e primi ensemble: dove si collocano gli strumenti a corde.
- Banjo e chitarra nelle funzioni ritmiche e nelle tradizioni che precedono o accompagnano il jazz registrato.
- Registrazione, volume e limiti delle fonti sonore disponibili.
- Che cosa si può affermare sulla chitarra jazz delle origini e che cosa resta da documentare.

#### 2. La chitarra acquista una voce solista (anni 1920–metà anni 1930)

- Dalle funzioni d'accompagnamento alle linee melodiche registrate.
- Eddie Lang, Nick Lucas, Lonnie Johnson, Carl Kress e altri percorsi da verificare attraverso registrazioni e fonti.
- Strumenti, corde, tecniche di ripresa e ambienti professionali.
- Come distinguere le prime testimonianze conservate da una pretesa “nascita” unica.

#### 3. Swing, amplificazione e scene parallele (anni 1930–1940)

- Chitarra ritmica nelle big band e il ruolo di Freddie Green.
- Eddie Durham e altri esperimenti elettrici; Charlie Christian e la chitarra amplificata come voce solista nell'ensemble.
- Django Reinhardt, Stéphane Grappelli e il Quintette du Hot Club de France: scena europea, tradizioni manouche e contesto romani, con fonti appropriate.
- Archtop, pickup, amplificatori e cambiamento del rapporto fra accompagnamento e primo piano.

#### 4. Bebop e piccoli gruppi del dopoguerra (anni 1940–1950)

- Eredità di Christian, nuove formazioni e dialogo con gli strumenti a fiato.
- Fraseggio, articolazione, armonia e improvvisazione nel bebop, descritti storicamente e rinviati a Teoria per gli approfondimenti tecnici.
- Barney Kessel, Tal Farlow, Jimmy Raney, Herb Ellis e altri casi scelti sulla base di fonti e registrazioni.
- Club, radio, dischi e cambiamenti nel lavoro dei musicisti.
- Musiciste attive nel periodo, per esempio Mary Osborne, da verificare sulle fonti.

#### 5. Modernità plurali: cool, hard bop, soul jazz e incontri brasiliani (anni 1950–metà anni 1960)

- Piccoli gruppi, interazione e sonorità cameristiche: Jim Hall e le collaborazioni.
- Blues, hard bop e organ trio: Kenny Burrell, Grant Green, George Benson e linee affini.
- Il tocco, le ottave e la costruzione melodica di Wes Montgomery.
- Incontri fra jazz, samba e bossa nova, incluso il percorso di Laurindo Almeida; distinguere musicisti, repertori e contesti invece di trattarli come un unico stile.

#### 6. Elettricità espansa: jazz-rock, fusion e funk (metà anni 1960–anni 1980)

- Nuovi organici, volumi, amplificazione ed effetti.
- Jazz-rock e fusion come correnti diverse, con contesti discografici e dal vivo.
- Larry Coryell, John McLaughlin, Allan Holdsworth, Pat Metheny, John Scofield e altri esempi da selezionare criticamente.
- Il successo crossover di George Benson negli anni 1970, ripreso dal capitolo 5.
- Improvvisazione, composizione e rapporto con rock, funk e altre musiche.

#### 7. Fuori dalle forme: free jazz e improvvisazione libera (anni 1960–1990)

- La chitarra nel free jazz statunitense: Sonny Sharrock e altri casi da verificare.
- L'improvvisazione libera europea: Derek Bailey e i suoi circuiti.
- Timbro, rumore, tecniche estese e rapporto con le avanguardie.
- Che cosa passa di qui alle generazioni successive, fino ai capitoli 9 e 10.

#### 8. Post-bop, acustica e tradizioni rinnovate (fine anni 1960–2000)

- Continuità del bop e nuove forme del post-bop: Pat Martino, John Abercrombie.
- ECM, paesaggi sonori e piccoli gruppi.
- Chitarra acustica, fingerstyle, composizione e formati in solo o in duo: Ralph Towner, Joe Pass in solo.
- Riscoperta e trasformazione delle tradizioni manouche: Biréli Lagrène.
- Percorsi eclettici fra jazz e musiche americane: Bill Frisell.

#### 9. Nuove generazioni e nuove reti (anni 1990–2010)

- Scuole, conservatori, festival, etichette e circuiti internazionali; registrazione domestica, internet e nuovi modi di studiare e pubblicare.
- Nuove generazioni: Kurt Rosenwinkel, Nels Cline, Lage Lund e altri percorsi; influenze incrociate e pluralità stilistica.
- Scene statunitensi, europee, latinoamericane, africane e asiatiche: includere casi solo quando siano sostenuti da fonti specifiche, senza usarli come una generica categoria “world”.

#### 10. La scena attuale (dal 2010 a oggi; quadro aggiornato al 2026)

- Convivenza di correnti, non una nuova scuola unica: post-bop, improvvisazione sperimentale, tradizione acustica, musica composta e contaminazioni.
- Strumenti, effetti, registrazione e distribuzione digitale; ensemble e collaborazioni transnazionali.
- Ritratti brevi e comparabili di musicisti attivi, scelti per differenze di approccio e documentabilità; Mary Halvorson è una pista possibile, non una scelta vincolante.
- Data di verifica visibile e regola di revisione periodica di discografie, progetti e attività.

#### Chiusura e apparati

- Sintesi per temi: funzione nella band, suono e tecnologia, geografie, circuiti professionali e rapporto con il pubblico.
- Linea del tempo; guida d'ascolto/discografia essenziale con dati delle registrazioni; glossario; bibliografia e fonti d'archivio; indice di musicisti, ensemble e opere.

### Elementi ricorrenti, senza schema rigido

- **Ascolto guidato:** pochi brani per sezione, ciascuno con collegamento YouTube, dati del disco (interpreti, titolo, album, etichetta, anno), immagine (di norma la copertina), formazione, contesto della registrazione e che cosa ascoltare.
- **Strumenti e suono:** costruzione, amplificazione e tecnologie solo quando spiegano un cambiamento musicale documentato.
- **Geografie e circuiti:** luogo, istituzioni, comunità, migrazioni e condizioni di lavoro pertinenti al caso.
- **Passaggio di consegne:** una domanda o un confronto che collega la sezione successiva senza suggerire che una corrente cancelli la precedente.

Valgono in ogni capitolo due criteri: le scene fuori dagli Stati Uniti e le musiciste si trattano nel capitolo del loro periodo, non in sezioni separate.

Non ogni capitolo deve contenere tutti gli elementi: servono a mantenere coerenza e completezza, non a forzare contenuti ripetitivi.

### Rubrica editoriale iniziale

Per ogni capitolo, il revisore verifica presenza di: (1) periodo e contesto geografico; (2) cambiamenti nel ruolo o nel suono della chitarra; (3) almeno due registrazioni o fonti musicali ascoltabili, con dati discografici controllati quando disponibili; per il capitolo 1, dove le registrazioni con la chitarra sono rare, bastano le fonti disponibili con una nota che lo dica; (4) musicisti, ensemble e/o costruttori rappresentativi con ragione della selezione; (5) relazioni con tecnologia, circuiti e società quando pertinenti; (6) fonti verificabili per affermazioni storiche; (7) collegamento al capitolo successivo o a un filone contemporaneo; (8) per i musicisti con un percorso d'autore, nessuna ripetizione di Pratica e Teoria (il rimando è consigliato, non obbligatorio); (9) nessuna trascrizione o melodia; ogni immagine con autore e fonte in didascalia.

Un elemento non pertinente può essere omesso solo con una nota editoriale breve che spieghi il motivo. La rubrica valuta completezza e tracciabilità, non assegna punteggi soggettivi al valore artistico. La scelta del corpus rimane una decisione editoriale da motivare, non una conseguenza automatica del numero di nomi.

## Piano di verifica ed eventuale attuazione

1. ~~Confermare o rivedere perimetro e proposta dell'ADR 0001.~~ Fatto: accettato il 7 dicembre 2026.
2. Per ogni capitolo, redigere una bibliografia di base con fonti storiche, discografiche e d'archivio; verificare date e contesti prima della stesura.
3. Preparare una tabella di copertura periodo × geografia × ruolo × suono/tecnologia × fonti, segnalando vuoti come questioni aperte invece di riempirli con supposizioni.
4. Solo dopo l'accettazione, creare i file dei capitoli, aggiungerli al toctree e applicare la rubrica come lista di completezza.
5. Definire per il capitolo contemporaneo una data di aggiornamento e una frequenza di revisione compatibile con il tempo editoriale.

Criteri di accettazione: tutte le date richieste sono coperte; le sovrapposizioni sono dichiarate; i filoni extra-statunitensi non sono relegati a note marginali; la distinzione dai volumi Teoria, Pratica e Repertorio è chiara, anche senza rimandi obbligatori; gli esempi d'ascolto e i fatti hanno fonti; ogni omissione strutturale è motivata.

## Collegamenti

- ADR collegato: [ADR 0001 — Struttura cronologica con elementi ricorrenti](../adr/0001-struttura-volume.md).
- Stato corrente: [README di Docs](../README.md).
