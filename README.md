# Hornet Consulting — static site

Versione statica pronta per GitHub Pages.

## Pubblicazione
1. Carica tutto il contenuto di questa cartella nella root del repository GitHub.
2. In **Settings → Pages**, scegli **Deploy from a branch**, branch `main`, cartella `/ (root)`.
3. Imposta il custom domain `www.hornetconsulting.com` e configura i DNS secondo le indicazioni di GitHub.
4. Il file `CNAME` è già predisposto per `www.hornetconsulting.com`. Se vuoi prima fare uno staging su `username.github.io/repository`, rimuovi temporaneamente `CNAME`.

## Struttura
- `index.html` — homepage
- `valore.html` — Da idee a valore
- `efficienza.html` — Più efficienza all’impresa
- `chi-siamo.html` — team e partner
- `contattaci.html` — form di contatto e mappa della sede
- `privacy.html`, `cookie.html` — pagine legali da validare prima del go-live
- `assets/` — CSS, JS, loghi e immagini

## Scelte di migrazione
- Nessun framework e nessuna build: GitHub Pages può servire direttamente i file.
- Nessun analytics o cookie non essenziale inserito di default.
- Il form usa FormSubmit e recapita i messaggi all'indirizzo aziendale senza mostrarlo nella pagina. Al primo invio FormSubmit richiederà l'attivazione del destinatario.
- Visual identity mantenuta: arancione, bianco, logo e contenuti del sito corrente, con layout più pulito e responsive.
