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
  index.rst
  1-introduzione.rst
  come-leggere.rst        Apertura (ADR 0001)
  NN-titolo.rst           capitoli 1–10 dell'ADR 0001, numero a due cifre; per ora 03-swing-amplificazione.rst, 04-bebop-dopoguerra.rst, 05-modernita-plurali.rst, 06-elettricita-espansa.rst, 07-fuori-dalle-forme.rst, 08-post-bop-acustica.rst e 09-nuove-generazioni.rst
  note-di-rilascio.rst
  immagini/capitolo-NN/    immagini dei capitoli, ridotte a 800 px o meno (ADR 0001: autore e fonte in didascalia)
  _static/                logo.png, logo_128.png, logo_256.png (comuni), custom.css, menu-laterale.js,
                          link-youtube.js (copie da Repertorio)
```

## Punti aperti

- La homepage mostra il logo comune (`_static/logo.png`). Resta da definire il logo dedicato a Storia, come quelli di Teoria, Pratica e Repertorio.
- Colore del volume: `accent_color = "brown"` è provvisorio, da allineare al logo. Gli altri volumi usano indigo (Teoria), red (Pratica), amber (Repertorio).
- Le prefazioni degli altri volumi non citano ancora Storia fra i gemelli (dal 6 dicembre 2026 lo collegano solo i `nav_links`).
