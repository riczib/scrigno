# Scrigno — guida all'installazione

Scrigno è una web app (PWA) per archiviare documenti personali, carte e dati bancari.
Tutto viene cifrato **sul telefono** (AES-256-GCM) prima di arrivare su Nextcloud: sul server ci sono solo file illeggibili.

## 1. Prepara Nextcloud (una volta sola, da admin)

1. **App** → cerca **WebAppPassword** → Scarica e abilita.
2. **Impostazioni di amministrazione → WebAppPassword** → nel campo *Allowed origins* della sezione **WebDAV/CalDAV** scrivi:
   `https://riczib.github.io`
   (solo dominio, senza percorso e senza `/` finale).
3. **Impostazioni personali → Sicurezza → Crea nuova password per app** → chiamala "Scrigno" e copiala.
   Usa questa nell'app, mai la password principale: se perdi un telefono la revochi da qui.
4. Prendi l'indirizzo WebDAV: **File → Impostazioni file** (in basso a sinistra) → *WebDAV*.
   È tipo `https://tuo-server/remote.php/dav/files/NOMEUTENTE/`.

Se Nextcloud sta dietro un reverse proxy (nginx, Cloudflare…) che toglie o blocca gli header CORS, potresti dover consentire lì le richieste `OPTIONS`.

## 2. Pubblica l'app su GitHub Pages

1. Su GitHub crea un repository, ad esempio `scrigno` (può essere pubblico: contiene solo codice, nessun dato).
2. Carica questi file nella cartella principale:
   `index.html`, `sw.js`, `manifest.webmanifest`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`
3. **Settings → Pages** → *Deploy from a branch* → `main` / `(root)` → Save.
4. Dopo un minuto l'app è su `https://riczib.github.io/scrigno/`.

Attiva l'autenticazione a due fattori su GitHub: chi controlla il repository controlla il codice dell'app.

## 3. Installa sui dispositivi

- **iPhone:** apri il link in **Safari** → Condividi → **Aggiungi alla schermata Home**. Usa sempre l'icona, non la scheda di Safari (i dati della web app installata sono separati e non vengono cancellati da iOS).
- **Android:** apri il link in **Chrome** → menu ⋮ → **Installa app**.

Primo dispositivo: Scrigno non trova un archivio su Nextcloud, quindi ne crea uno e ti fa scegliere la **master password**.
Dispositivi successivi: stessi dati Nextcloud, trova l'archivio e chiede la stessa master password.
Ogni dispositivo ha poi il suo **PIN** a 6 cifre e, se supportato, Face ID o impronta.

## Come funziona

- **Sincronizzazione automatica:** dopo ogni modifica, all'apertura, ogni minuto e quando torna la rete.
- **Offline:** tutto (anche le foto) viene salvato cifrato sul dispositivo. Le modifiche fatte senza rete partono appena torna la connessione.
- **Su Nextcloud** trovi la cartella `Scrigno/` con `vault.json` (la chiave protetta dalla master password), `r/` (un file cifrato per ogni documento o cartella) e `b/` (foto e PDF cifrati).
- **Modifiche in contemporanea:** se modifichi lo stesso documento su due dispositivi prima che si sincronizzino, vince l'ultima modifica salvata. Documenti diversi non vanno mai in conflitto.
- **Foto:** ridimensionate a 2400 px (JPEG). I PDF fino a 25 MB.
- **Blocco:** automatico dopo 2 minuti di inattività o in background (si cambia nelle Impostazioni). Dopo 5 PIN sbagliati il PIN si disattiva e serve la master password.
- **Backup:** Impostazioni → Esporta backup cifrato. È un file unico che si apre solo con la master password; conservane uno fuori da Nextcloud.

## Limiti da conoscere

- **Master password persa = dati persi.** Non esiste recupero, ed è voluto.
- **Il PIN** protegge bene dall'uso casuale del telefono. Contro chi riesce a estrarre la memoria del dispositivo, la vera protezione è il blocco del telefono.
- **Face ID / impronta** usano le passkey (WebAuthn PRF): servono iOS 18+ o un Android recente con Chrome. Se il dispositivo non le supporta, l'opzione non compare o dà errore e resta il PIN.
- **Appunti:** i campi nascosti copiati vengono cancellati dopo 45 secondi, ma solo se l'app è ancora aperta.

## Aggiornare l'app

Modifica i file su GitHub e cambia il numero in `sw.js` (`const CACHE = 'scrigno-1.0.1'`).
I dispositivi prendono la nuova versione dopo una o due riaperture.
