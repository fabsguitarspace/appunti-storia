# KB ARCHITECT — Appunti di Storia

Aggiornamento: 7 dicembre 2026. Esiste lo **scheletro** del volume: configurazione Sphinx e Read the Docs, homepage, introduzione (prefazione e «Come nascono questi appunti», riprese da Repertorio), note di rilascio e il test delle note di rilascio. Argomento e titolo sono definiti; struttura in dieci capitoli, lettore, ascolti e immagini sono decisi con l'ADR 0001, accettato il 7 dicembre 2026. I capitoli non sono ancora stati scritti.

Versione: **0.1** (`VERSIONE` in `src/docs/conf.py`), MAJOR.MINOR.PATCH come negli altri volumi: la patch conta i commit successivi all'ultimo cambio di quella riga e la data è quella dell'ultimo commit (`src/docs/versione_git.py`, copia identica degli altri volumi).

## Modalità di lavoro

Prima di proporre interventi, leggere questa pagina e [architettura](architettura.md). In modalità ARCHITECT si producono analisi, alternative e ADR dentro `Docs`, senza modificare i sorgenti. Una proposta non equivale a una decisione approvata. Usare il [modello di analisi](analisi/TEMPLATE.md) e il [modello ADR](adr/TEMPLATE.md).

## Identità e perimetro

- Titolo: **Appunti di Storia della Chitarra Jazz**. Cartella e repository: `appunti-storia`.
- Repository: https://github.com/fabsguitarspace/appunti-storia (creato il 6 dicembre 2026).
- Read the Docs: https://appunti-di-storia-della-chitarra-jazz.readthedocs.io/it/latest/ (progetto creato il 6 dicembre 2026).
- Argomento: la storia della chitarra jazz. Perimetro e taglio da definire.

Progetti fratelli:

- `../appunti-teoria` spiega strutture e relazioni.
- `../appunti-pratica` le applica alla tastiera.
- `../appunti-repertorio` le porta dentro gli standard.

Layout e stile riprendono quelli di Repertorio.

## Mappa dei capitoli

- `src/docs/1-introduzione.rst`: prefazione, come nascono questi appunti.
- `src/docs/come-leggere.rst`: Apertura dell'ADR 0001, «Come leggere questa storia».
- `src/docs/03-swing-amplificazione.rst`: capitolo 3 dell'ADR 0001, pilota scritto e rivisto il 7 dicembre 2026, con verifica delle fonti e dei dati discografici. Il sottotitolo («Dai primi anni Trenta ai primi anni Quaranta») precisa le date orientative dell'ADR 0001 («anni 1930–1940»). Il 7 dicembre 2026, dopo una revisione sulla rubrica dell'analisi 001, *Seven Come Eleven* rimanda al trasferimento del 78 giri Columbia 35349 invece che alla raccolta *The Genius of the Electric Guitar*, di cui non si conosce la take. Lo stesso giorno, con l'approvazione dell'utente, l'immagine di quell'ascolto è diventata l'etichetta del 78 giri, presa dall'anteprima di un altro trasferimento dello stesso disco. Collegamenti YouTube dei sette ascolti scelti dall'assistente su richiesta dell'utente il 7 dicembre 2026, verificando nella descrizione di ogni video data ed etichetta della registrazione (per *Solo Flight* la prima take, quella pubblicata nel 1943); dodici immagini scaricate il 7 dicembre 2026 con l'approvazione dell'utente, in `src/docs/immagini/capitolo-03/`: sei da Wikimedia Commons (pubblico dominio o CC BY), sei anteprime dei video YouTube degli ascolti (etichette dei 78 giri e copertine di raccolte), ridotte a 800 px o meno, con autore e fonte in didascalia. L'utente indica anche Discogs come fonte per le copertine. Sempre il 7 dicembre 2026 l'utente ha fissato la lunghezza minima dei capitoli in 12 pagine piene nel PDF (ADR 0001): il capitolo è stato ampliato da circa 2 700 a circa 4 100 parole, con nuove parti su strumenti, Kansas City Five e Six, Christian, Al Casey, Hot Club ed etichetta Swing, il limite dei tre minuti del 78 giri e un glossario. Il conteggio delle pagine va verificato sul PDF di Read the Docs, perché in locale manca LaTeX. Le immagini di ogni capitolo stanno in `src/docs/immagini/capitolo-NN/`. I file dei capitoli si chiamano `NN-titolo.rst`, con il numero del capitolo nell'ADR.
- `src/docs/04-bebop-dopoguerra.rst`: capitolo 4 dell'ADR 0001, scritto l'8 dicembre 2026. Il sottotitolo («Dai primi anni Quaranta alla metà degli anni Cinquanta») precisa le date orientative dell'ADR («anni 1940–1950»). Circa 4 300 parole di testo, sette ascolti in ordine cronologico (Girl Stars, Shearing, Tristano, Norvo, Getz con Raney, Johnny Smith, Django), con i collegamenti YouTube scelti dall'assistente controllando nella descrizione di ogni video data, organico ed etichetta, e preferendo trasferimenti del 78 giri o canali ufficiali. Dati controversi segnalati in nota: la data di *Move* (13 ottobre 1950 secondo il sito di Mingus, 31 ottobre secondo il video) e quella di *Moonlight in Vermont* (approssimativa per la DAHR, 11 marzo 1952 per altre fonti). Tredici immagini scaricate l'8 dicembre 2026 con l'approvazione dell'utente, in `src/docs/immagini/capitolo-04/`, ridotte a 800 px o meno: otto da Wikimedia Commons (sei foto di Gottlieb di pubblico dominio, l'etichetta Discovery di un altro 78 giri del trio di Norvo, la ES-175 di Herb Ellis in CC BY-SA 4.0) e cinque anteprime dei video degli ascolti, ritagliate. Per *Parker 51* il collegamento è passato al video di Erlendur Svavarsson, che indica data e organico, invece della ristampa economica del canale Topic. Pagine della Discography of American Historical Recordings non consultabili direttamente dal browser dell'assistente (verifica anti-bot): i dati DAHR vengono dai risultati di ricerca. Conteggio delle pagine da verificare sul PDF di Read the Docs.
- `src/docs/note-di-rilascio.rst`: novità di ogni versione, dalla più recente.

## Decisioni registrate

- [ADR 0001 — Struttura cronologica con elementi ricorrenti](adr/0001-struttura-volume.md): Accettato, 2026-12-07, dopo le revisioni dello stesso giorno. Dieci capitoli per periodi e correnti, il decimo sulla scena attuale; ascolti tramite YouTube con dati del disco e immagine; rimandi fra i volumi consigliati ma non obbligatori; regole su citazioni e immagini. Il 7 dicembre 2026 l'utente ha ampliato le immagini ammesse: anche protette, a bassa risoluzione, con autore e fonte e rimozione su richiesta.

## Analisi disponibili

- [Struttura del volume sulla chitarra jazz](analisi/001-struttura-volume-chitarra-jazz.md) — proposta di dieci capitoli, accettata il 7 dicembre 2026; collegata all’[ADR 0001](adr/0001-struttura-volume.md).

## Gestione delle decisioni

Le nuove decisioni vanno in `adr/NNNN-titolo.md`, con numero progressivo e stato iniziale Proposto.

- Stati possibili: Proposto, Accettato, Respinto, Superato.
- Registrare decisore e data solo quando sono noti.
- Un ADR superato resta consultabile e rimanda al successore.
