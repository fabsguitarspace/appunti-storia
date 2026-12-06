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
  conf.py                 lingua it, Shibuya, nav_links verso i quattro volumi, LuaLaTeX
  versione_git.py         versione e data dalla storia git, copia identica degli altri volumi
  index.rst
  1-introduzione.rst
  note-di-rilascio.rst
  _static/                logo.png, logo_128.png, logo_256.png (comuni), custom.css, menu-laterale.js,
                          link-youtube.js (copie da Repertorio)
```

## Punti aperti

- Logo della homepage (`logo-storia.png`), come `logo-teoria.png`, `logo-pratica.png` e `logo-repertorio.png`: per ora la homepage non ha immagine.
- Colore del volume: `accent_color = "brown"` è provvisorio, da allineare al logo. Gli altri volumi usano indigo (Teoria), red (Pratica), amber (Repertorio).
- Progetto Read the Docs e suo indirizzo, da riportare in README, nella prefazione e nei `nav_links` degli altri volumi.
- Gli altri volumi non rimandano ancora a Storia (`nav_links`, prefazioni) e i commenti «identico nei tre volumi» in `versione_git.py`, `link-youtube.js`, `test_note_di_rilascio.py` e nei `conf.py` vanno portati a quattro.
