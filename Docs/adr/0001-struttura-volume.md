# ADR 0001 — Struttura cronologica con elementi ricorrenti

- Stato: Accettato il 2026-12-07
- Data: 2026-12-07
- Decisore: utente responsabile dei progetti
- Ambito: questo progetto; rapporto con Teoria, Pratica e Repertorio
- Analisi collegata: [Struttura del volume sulla chitarra jazz](../analisi/001-struttura-volume-chitarra-jazz.md)

## Contesto ed evidenze

Il volume ha configurazione Sphinx, introduzione e note di rilascio, ma nessun capitolo né indice dei contenuti. L'argomento, fissato dal titolo, è l'evoluzione della chitarra jazz dai primi del Novecento alla scena attuale.

Osservazioni dalla ricognizione preliminare (analisi 001): i percorsi sono molti e si sovrappongono nel tempo. Ci sono le prime funzioni d'accompagnamento e le registrazioni, la chitarra ritmica nello swing, l'amplificazione con Eddie Durham e Charlie Christian, la scena del Quintette du Hot Club de France in Europa, le molte pratiche del dopoguerra e la pluralità della scena attuale.

Limiti delle evidenze: le fonti consultate sono poche e di peso diverso. Smithsonian e Library of Congress sono fonti istituzionali; le pagine Blue Note sono biografie promozionali dell'etichetta; di *The Guitar in Jazz* (a cura di James Sallis) è stata letta solo la presentazione dell'editore. Bastano per una scaletta, non per scrivere i capitoli. La copertura di luoghi, comunità e musiciste è disomogenea.

I volumi fratelli trattano già molti dei musicisti della scaletta:

- Pratica, «Percorsi d'autore» (`src/docs/autori/*.rst`), e Teoria, `13-percorsi-autore.rst`, hanno un percorso per dieci chitarristi: Django Reinhardt, Charlie Christian, Wes Montgomery, Jim Hall, Pat Metheny, Joe Pass, George Benson, Pat Martino, John Scofield, John McLaughlin.
- Repertorio (ADR 0002) non pubblica melodie e indica gli ascolti con collegamenti YouTube; Pratica non pubblica trascrizioni. Storia ha già `link-youtube.js`, identico negli altri volumi.

## Opzioni considerate

1. **Mantenere lo stato attuale.** Non anticipa decisioni, ma lascia il volume senza una struttura per la scrittura.
2. **Organizzare il volume solo per temi** (tecnica, strumenti, stili). Facilita i confronti, ma indebolisce la vista d'insieme sull'evoluzione storica.
3. **Cronologia di biografie.** È intuitiva, ma riduce la storia a un canone di grandi nomi e isola tecnologia, geografie e condizioni sociali.
4. **Cronologia per periodi e correnti, con elementi ricorrenti.** Tiene insieme l'arco storico e i confronti, dichiara le sovrapposizioni e permette di aggiornare la scena attuale. Richiede fonti solide e attenzione alle ripetizioni.

## Decisione

Si adotta l'opzione 4, accettata dall'utente il 7 dicembre 2026 con le modifiche dello stesso giorno (immagini, capitolo 10, ascolti, rimandi facoltativi).

**Lettore e uso.** Il volume si rivolge, come gli altri, a chi studia la chitarra jazz. Si legge, con compiti d'ascolto guidato; non contiene esercizi sulla tastiera, che restano in Pratica. Ogni capitolo occupa almeno 12 pagine piene nel PDF (scelta dell'utente del 7 dicembre 2026, dopo il capitolo pilota). Come riferimento, il capitolo 3 arriva a circa 4 000 parole di testo, oltre a figure, ascolti e fonti.

**Struttura.** Un'apertura, dieci capitoli e una chiusura con apparati. Ogni capitolo segue un periodo e le sue correnti; le date sono orientative e i periodi possono sovrapporsi.

- Apertura — Come leggere questa storia.
1. Tra banjo e chitarra: le premesse (circa 1900–1920).
2. La chitarra acquista una voce solista (anni 1920–metà anni 1930).
3. Swing, amplificazione e scene parallele (anni 1930–1940).
4. Bebop e piccoli gruppi del dopoguerra (anni 1940–1950).
5. Modernità plurali: cool, hard bop, soul jazz e incontri brasiliani (anni 1950–metà anni 1960).
6. Elettricità espansa: jazz-rock, fusion e funk (metà anni 1960–anni 1980).
7. Fuori dalle forme: free jazz e improvvisazione libera (anni 1960–1990).
8. Post-bop, acustica e tradizioni rinnovate (fine anni 1960–2000).
9. Nuove generazioni e nuove reti (anni 1990–2010).
10. La scena attuale (dal 2010 a oggi; quadro aggiornato al 2026). Capitolo a sé per scelta dell'utente del 7 dicembre 2026.
- Chiusura — sintesi per temi, linea del tempo, guida d'ascolto, glossario, bibliografia, indice di musicisti ed ensemble.

**Elementi ricorrenti**, usati quando sono pertinenti: ascolto guidato; strumenti e suono; geografie e circuiti; passaggio al capitolo successivo. Due criteri valgono in ogni capitolo: le scene fuori dagli Stati Uniti e le musiciste si trattano nel capitolo del loro periodo, non in sezioni separate.

**Rimandi fra i volumi.** I rimandi da Storia agli altri volumi, e dagli altri volumi a Storia, sono consigliati ma non obbligatori (scelta dell'utente del 7 dicembre 2026).

**Musicisti con un percorso d'autore.** Storia ne racconta contesto, ruolo e cambiamenti del suono, senza ripetere analisi ed esercizi dei percorsi; dove è utile rimanda al percorso di Pratica (e di Teoria) per lo studio del linguaggio. Collocazione: Reinhardt e Christian nel cap. 3; Hall, Montgomery e Benson nel cap. 5 (Benson anche nel 6); Metheny, Scofield e McLaughlin nel cap. 6; Martino e Pass nel cap. 8.

**Ascolti e materiali.**

- Niente trascrizioni di assoli o temi, niente audio tratto da registrazioni, niente melodie in alcuna forma, come negli altri volumi.
- Gli ascolti si danno tramite YouTube (scelta dell'utente del 7 dicembre 2026). Ogni ascolto ha il collegamento YouTube, con le regole dell'ADR 0002 di Repertorio; i dati del disco (interpreti, titolo, album o versione, etichetta, anno); un'immagine, di norma la copertina del disco, alle condizioni del punto sulle immagini. Se un ascolto non è su YouTube restano dati e immagine, con una nota.
- Le citazioni da libri, interviste e articoli sono brevi e con la fonte.
- Immagini (scelta dell'utente del 7 dicembre 2026, più ampia della prima proposta): ammesse copertine dei dischi, foto stampa ufficiali, foto storiche e ogni altra immagine utile al testo. Condizioni:
  - autore (o fotografo), fonte e, se c'è, licenza in didascalia;
  - bassa risoluzione per le immagini protette, senza scopo di lucro e solo dove servono alla spiegazione o all'ascolto, nello spirito dell'art. 70 della legge sul diritto d'autore (citazione per critica e insegnamento; comma 1-bis per le immagini a bassa risoluzione a uso didattico);
  - rimozione su richiesta di chi ne ha i diritti, con una nota nelle note di rilascio.

  Si preferiscono, quando esistono, immagini proprie, di pubblico dominio o con licenza libera. È una valutazione generale, non un parere legale.

La scaletta dettagliata è nell'analisi collegata. I nomi citati sono esempi da verificare, non un canone già scelto.

## Conseguenze

- L'indice pubblicato e i capitoli restano invariati finché la proposta non viene accettata.
- Se accettata, si realizza con pagine reStructuredText e toctree Sphinx; nessuna nuova dipendenza e nessuna pipeline musicale.
- Quando i capitoli esistono, le pagine dei percorsi d'autore di Pratica e Teoria possono ricevere un rimando al capitolo di Storia corrispondente; non è obbligatorio. Ogni rimando aggiunto va nelle note di rilascio di quel volume.
- Il capitolo 10 richiede manutenzione periodica: mostra la data dell'ultima verifica.
- Ogni capitolo richiede una ricerca mirata, anche su scene, archivi e musiciste poco presenti nelle fonti generali. Non si presume una copertura geografica completa.
- La scelta dei musicisti e degli ascolti è motivata dalla loro funzione storica e dalle fonti, non da classifiche.

## Verifica

Prima di pubblicare ogni capitolo, controllare che:

1. l'arco dai primi del Novecento al presente sia coperto;
2. sovrapposizioni e geografie siano dichiarate;
3. ogni capitolo abbia contesto, cambiamenti del ruolo o del suono, ascolti con dati discografici e fonti. Per il capitolo 1, dove le registrazioni con la chitarra sono rare, bastano le fonti disponibili, con una nota che lo dica;
4. le pagine sui musicisti con un percorso d'autore non ripetano il contenuto di Pratica e Teoria (il rimando è facoltativo);
5. nessuna pagina contenga trascrizioni o melodie, e ogni immagine abbia autore e fonte in didascalia (bassa risoluzione se protetta);
6. il capitolo 10 riporti la data di aggiornamento;
7. le omissioni siano motivate in una nota editoriale.

8. il capitolo occupi almeno 12 pagine piene nel PDF.

Questioni aperte: frequenza di revisione del capitolo 10; bibliografia di base per ogni capitolo (chiusa il 2026-12-20 dall'[ADR 0002](0002-chiusura-apparati.md): la bibliografia di base sta nella chiusura, con una sezione per capitolo).

## Collegamenti

- Analisi collegata: [Struttura del volume sulla chitarra jazz](../analisi/001-struttura-volume-chitarra-jazz.md).
- Regole sugli ascolti: ADR 0002 di Repertorio, *Nessuna melodia degli standard; ascolti tramite YouTube* (`../appunti-repertorio/Docs/adr/0002-nessuna-melodia-ascolti-youtube.md`).
- Forma della chiusura e degli apparati: [ADR 0002](0002-chiusura-apparati.md).
- Indice documentale: [Docs README](../README.md).
