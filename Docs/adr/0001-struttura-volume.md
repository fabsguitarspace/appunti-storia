# ADR 0001 — Struttura cronologica e filoni trasversali

- Stato: Proposto
- Data: 2026-12-07
- Decisore: da definire
- Ambito: questo progetto
- Analisi collegata: [Struttura del volume sulla chitarra jazz](../analisi/001-struttura-volume-chitarra-jazz.md)

## Contesto ed evidenze

Il repository ha configurazione Sphinx e introduzione, ma nessun capitolo storico né indice dei contenuti. La richiesta è coprire l'evoluzione della chitarra jazz dai primi del Novecento alla scena attuale. La documentazione locale prescrive di registrare prima la proposta in `Docs`; una proposta non costituisce approvazione e non autorizza da sola modifiche alle pagine sorgenti.

La ricognizione preliminare consultata nell'analisi mostra percorsi diversi: le prime funzioni di accompagnamento e le registrazioni, la chitarra ritmica nello swing, gli sviluppi elettrici legati a Eddie Durham e Charlie Christian, la scena del Quintette du Hot Club de France in Europa, le molte pratiche del dopoguerra e la pluralità della scena attuale. Le date si sovrappongono e le fonti disponibili non hanno copertura uniforme per ogni luogo e comunità. L'analisi elenca le fonti usate e i limiti della proposta.

## Opzioni considerate

1. **Mantenere lo stato attuale.** Non anticipa decisioni; lascia però il volume senza una struttura per la scrittura.
2. **Organizzare il volume soltanto per temi tecnici o stilistici.** Facilita confronti, ma indebolisce la vista d'insieme richiesta sull'evoluzione storica.
3. **Usare una cronologia lineare di biografie.** È intuitiva, ma rischia di trasformare la storia in un canone di grandi nomi, isolando tecnologia, geografie e condizioni sociali.
4. **Usare una cronologia in nove capitoli con filoni paralleli e moduli ricorrenti.** Tiene insieme arco storico e confronto, esplicita sovrapposizioni e consente di aggiornare la scena odierna. Richiede fonti solide e attenzione alle ripetizioni.

## Decisione proposta

Adottare l'opzione 4 come struttura editoriale proposta, subordinata all'accettazione del decisore:

1. Tra banjo e chitarra: le premesse (circa 1900–1920).
2. La chitarra acquista una voce solista (anni 1920–metà anni 1930).
3. Swing, amplificazione e scene parallele (anni 1930–1940).
4. Bebop e piccoli gruppi del dopoguerra (anni 1940–1950).
5. Modernità plurali: cool, hard bop, soul jazz e incontri brasiliani (anni 1950–metà anni 1960).
6. Elettricità espansa: jazz-rock, fusion e funk (metà anni 1960–anni 1980).
7. Più strade contemporanee: post-bop, acustica, free ed eredità manouche (anni 1970–2000).
8. Nuove reti, nuove generazioni (anni 1990–2010).
9. La scena attuale: convivenza di linguaggi (2010–oggi; quadro aggiornato al 2026).

Ogni capitolo avrà sezioni storiche proprie; brevi moduli di ascolto, strumenti/registrazione e contesto sociale ricorreranno quando pertinenti. La scaletta dettagliata è nell'analisi collegata. I nomi citati sono esempi da verificare, non un canone già scelto. Le date sono orientative; filoni diversi possono convivere nello stesso periodo.

## Conseguenze

- L'indice pubblicato e i file dei capitoli restano invariati finché la proposta non viene accettata.
- Se accettato, l'impianto si realizza con semplici pagine reStructuredText e toctree Sphinx; non introduce dipendenze tecniche o una pipeline musicale.
- La storia resta distinta dagli scopi dei volumi Teoria, Pratica e Repertorio, con rinvii quando utili.
- La sezione contemporanea richiede manutenzione periodica; ogni quadro del presente mostrerà la data di verifica.
- Una cronologia più inclusiva richiede ricerche mirate su scene, archivi e musicisti non coperti dalle prime fonti generali. Non si presume copertura geografica completa.
- La scelta dei musicisti e degli ascolti sarà motivata dalle fonti e dalla funzione storica; non si dedurrà il valore artistico da classifiche o punteggi editoriali.

## Verifica

Dopo l'accettazione, verificare che: (1) l'arco dai primi del Novecento al presente sia coperto; (2) le sovrapposizioni e le geografie siano esplicite; (3) ogni capitolo includa contesto, trasformazione del ruolo/suono, ascolti documentati e fonti; (4) i rinvii ai volumi fratelli non duplicano il loro contenuto; (5) la scena attuale riporti una data di aggiornamento; (6) le omissioni motivate siano registrate. Nessun criterio assegna punteggi alla qualità artistica.

## Collegamenti

- Analisi collegata: [Struttura del volume sulla chitarra jazz](../analisi/001-struttura-volume-chitarra-jazz.md).
- Indice documentale: [Docs README](../README.md).
