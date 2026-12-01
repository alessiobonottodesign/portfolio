# Alessio Bonotto, portfolio

Sito statico: `index.html` contiene pagine, stili, font e script. Le immagini e i video sono in `projects/` e `about/`.

## Pubblicare su GitHub Pages

1. Su github.com crea un repository pubblico (New repository).
2. Carica **tutto il contenuto di questa cartella**, compresa `.nojekyll` (file nascosto) e le cartelle `projects/` e `about/`.
   Dal sito web: "Add file" > "Upload files", trascina i file e le cartelle, poi "Commit changes".
3. Settings > Pages > Source: "Deploy from a branch", branch `main`, cartella `/ (root)`, Save.
4. Dopo circa un minuto il sito è online su `https://<tuo-utente>.github.io/<nome-repository>/`.

## Aggiornare i contenuti

- Testi, progetti e contatti sono all'inizio dello `<script>` in `index.html` (cerca `const SITE`).
- Foto: massimo 2400 px sul lato lungo, JPG. Per ogni foto del sito esiste anche una copia più leggera `nome-1200.jpg` (larga 1200 px) usata su telefono. Se ne aggiungi di nuove senza la copia leggera il sito funziona lo stesso, ma su telefono carica la versione grande.
- Video: H.264 (.mp4), al massimo 1920 px di larghezza, senza audio.
- Copertine (pagina Projects) e anteprime (hover sulla home) sono casuali: ogni progetto pesca tra il suo video (se c'è), la foto di copertina e le foto elencate in `coverSlides`. Ordine e tempi cambiano a ogni visita. Funzionano meglio le foto orizzontali, perché le copertine sono 16:9. Il tempo medio tra un cambio e l'altro è `coverInterval` (millisecondi, 4500 = 4,5 secondi). Per avere una copertina fissa, togli `coverSlides` dal progetto.
