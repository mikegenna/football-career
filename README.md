# Football Career — app mobile

Questa è una Progressive Web App (PWA): può essere installata sulla schermata Home di iPhone e Android e include una cache di base per l'apertura offline.

## Come provarla
1. Pubblica il contenuto di questa cartella su un hosting statico con HTTPS (ad esempio GitHub Pages, Netlify o Vercel).
2. Apri l'indirizzo HTTPS in Safari su iPhone.
3. Tocca Condividi → Aggiungi alla schermata Home.
4. Avvia Football Career dalla nuova icona.

## File inclusi
- `index.html`: gioco.
- `manifest.webmanifest`: nome, icone e impostazioni installazione.
- `sw.js`: cache offline di base.
- `icons/`: icone app.

## Nota
Per l'installazione PWA serve un indirizzo HTTPS. Questo progetto non è un pacchetto IPA e non è ancora pubblicato su App Store. Per App Store occorre un wrapper/progetto iOS, test su Xcode e distribuzione tramite Apple Developer.
I progressi del gioco sono salvati nel localStorage del browser/dispositivo.
