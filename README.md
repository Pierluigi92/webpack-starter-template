# Webpack 5 Modern Starter Template

Template di partenza leggero e ottimizzato per progetti JavaScript moderni, basato su Webpack 5 nativo (senza Babel) con separazione degli ambienti di sviluppo e produzione, formattazione automatica con Prettier, analisi del codice con ESLint e deploy automatico su GitHub Pages.

## Struttura del progetto

```text
├── dist/                  # File compilati per la produzione (ignorati da Git)
├── src/                   # Codice sorgente
│   ├── assets/            # Immagini, icone e font
│   ├── js/                # Moduli JavaScript aggiuntivi
│   ├── styles/            # Fogli di stile CSS
│   ├── index.html         # Template HTML principale
│   └── index.js           # Entry point JavaScript
├── .gitignore
├── .prettierignore        # File e cartelle esclusi dalla formattazione
├── .prettierrc            # Regole di stile per Prettier
├── eslint.config.js       # Configurazione e regole per ESLint
├── package.json
├── webpack.common.js      # Configurazione condivisa, html-loader e cache su disco
├── webpack.dev.js         # Server di sviluppo con Hot Reload
└── webpack.prod.js        # Build ottimizzata (minificazione, code splitting, CSS estratto)
```

## Come iniziare un nuovo progetto

1. Clicca su **Use this template** su GitHub per creare un nuovo repository.
2. Clona il nuovo repository sul tuo computer:
   ```bash
   git clone https://github.com
   cd NOME-NUOVO-PROGETTO
   ```
3. Installa le dipendenze:
   ```bash
   npm install
   ```

## Comandi disponibili

- **`npm run dev`**: avvia il server di sviluppo locale su `http://localhost:8080` con Hot Reload attivo.

- **`npm run build`**: compila, ottimizza e minifica il progetto nella cartella `dist/` per la pubblicazione online.

- **`npm run preview`**: avvia un server locale sulla cartella `dist/` per testare la build di produzione prima di pubblicarla.

- **`npm run deploy`**: compila il progetto in produzione e pubblica automaticamente il contenuto di `dist/` sul branch `gh-pages`.

- **`npm run lint`**: analizza i file JavaScript con ESLint per individuare eventuali errori o cattive pratiche.

- **`npm run format`**: formatta automaticamente tutti i file del progetto usando Prettier.

- **`npm run format:check`**: verifica che tutti i file rispettino le regole di formattazione senza modificarli.

## Pubblicazione su GitHub Pages

1. Esegui `npm run deploy` dal terminale per generare e caricare la build sul branch `gh-pages`.
2. Vai nelle impostazioni del repository su GitHub (**Settings** -> **Pages**).
3. Sotto la sezione **Branch**, seleziona **`gh-pages`** (cartella `/ (root)`) e clicca su **Save**.

## Ottimizzazioni incluse

- **ES Modules nativi:** supporto completo a `import` / `export`.

- **Filesystem Cache:** build incrementali ultra-rapide salvate in `node_modules/.cache`.

- **Code Quality & Formatting:** controllo errori con ESLint e formattazione coerente tramite Prettier locale (integrati automaticamente con le estensioni VS Code).

- **HTML & Asset Modules:** gestione automatica di immagini e font sia in HTML (`html-loader`) che in JS/CSS (incorporamento in base64 sotto gli 8 KB).

- **Estrazione e minificazione CSS:** tramite `MiniCssExtractPlugin` e `CssMinimizerPlugin`, con risoluzione relativa dei percorsi compatibile con GitHub Pages.

- **Ottimizzazione JS:** rimozione automatica dei `console.log`, Tree Shaking e separazione dei pacchetti `vendors` per massimizzare la cache del browser.
