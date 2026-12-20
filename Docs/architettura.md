# Architettura e punti di attenzione

Stato: **scheletro** creato il 6 dicembre 2026, ripreso da `../appunti-repertorio`: Sphinx 8.2.3, tema Shibuya 2026.1.9, Read the Docs su Ubuntu 24.04 con Python 3.12, formati PDF ed ePub. Non c'è pipeline musicale (LilyPond, audio, libreria `appunti-musica`): va aggiunta solo se il volume ne avrà bisogno.

## Albero

```
README.md                 identità, logo, sviluppo locale
.readthedocs.yaml         configurazione Sphinx, requirements, PDF/ePub, storia git completa
requirements.txt          sphinx, shibuya (versioni fissate come nei fratelli)
build.sh                  sphinx-build -b html -W --keep-going src/docs out
tests/
  test_note_di_rilascio.py  copia identica degli altri volumi
src/docs/
  conf.py                 lingua it, Shibuya, nav_links verso i quattro volumi (anche gli altri tre rimandano a Storia), LuaLaTeX
  versione_git.py         versione e data dalla storia git, copia identica degli altri volumi
  index.rst               homepage e toctree; la voce genindex è l'indice dei nomi (ADR 0002)
  1-introduzione.rst
  come-leggere.rst        Apertura (ADR 0001)
  NN-titolo.rst           capitoli 1–10 dell'ADR 0001, numero a due cifre, da 01-banjo-chitarra.rst a 10-scena-attuale.rst; contengono le direttive .. index:: dell'indice dei nomi
  chiusura.rst            sintesi per temi dell'ADR 0002: sei temi, ogni paragrafo con :ref: ai capitoli, nessun fatto nuovo
  linea-del-tempo.rst     apparato dell'ADR 0002: elenco per decennio, voci «anno — evento (capitolo)» ricavate solo dai capitoli
  guida-ascolto.rst       apparato dell'ADR 0002: 30 ascolti in ordine di registrazione, con :ref: agli ascolti dei capitoli
  glossario.rst           apparato dell'ADR 0002: lista di definizioni in ordine alfabetico fissato a mano (non la direttiva glossary)
  bibliografia.rst        apparato dell'ADR 0002: opere di riferimento, discografie e archivi, fonti principali per capitolo; solo fonti già citate nei capitoli
  note-di-rilascio.rst
  immagini/capitolo-NN/    immagini dei capitoli, ridotte a 800 px o meno (ADR 0001: autore e fonte in didascalia)
  _static/                logo.png, logo_128.png, logo_256.png (comuni), custom.css, menu-laterale.js,
                          link-youtube.js (copie da Repertorio)
```

## Punti aperti

- La homepage mostra il logo comune (`_static/logo.png`). Resta da definire il logo dedicato a Storia, come quelli di Teoria, Pratica e Repertorio.
- Colore del volume: `accent_color = "brown"` è provvisorio, da allineare al logo. Gli altri volumi usano indigo (Teoria), red (Pratica), amber (Repertorio).
- Le prefazioni degli altri volumi non citano ancora Storia fra i gemelli (dal 6 dicembre 2026 lo collegano solo i `nav_links`).
