# TriFuel – installazione

## 1. Pubblicare l'app (GitHub Pages)
1. Crea un repository (es. `trifuel`) e carica tutti i file di questa cartella **tranne** `garmin-worker/`.
2. Settings → Pages → Deploy from branch → `main` / root.
3. Apri `https://<tuo-utente>.github.io/trifuel/` dal telefono con Chrome → menu ⋮ → **Installa app**.

I dati restano nel telefono (memoria del browser). Usa ogni tanto **Profilo → Scarica backup**.

## 2. Chiave Garmin (Personal API ufficiale)
1. Dal **sito** Garmin Connect (non dall'app): Impostazioni → Account → **Personal API Token**
   (link diretto: https://connect.garmin.com/app/settings/personalApiToken).
2. **Create Key**, accetta i termini, scegli la scadenza (consiglio 1 anno), copia la chiave:
   viene mostrata una sola volta. Garmin avvisa via email una settimana prima della scadenza.

## 3. Proxy su Cloudflare (gratuito, ~10 minuti)
La chiave non deve stare nell'app: la custodisce un piccolo "worker".
1. Crea un account su https://dash.cloudflare.com → **Workers & Pages** → Create → Worker "Hello World".
   Nome: `trifuel-garmin` → Deploy.
2. **Edit code**: incolla il contenuto di `garmin-worker/worker.js` → Deploy.
3. Settings → **Variables and Secrets** → aggiungi:
   - `GARMIN_API_KEY` (tipo Secret) = la chiave Garmin
   - `APP_PIN` (tipo Secret) = un codice a tua scelta
   - `ALLOWED_ORIGIN` (tipo Text) = `https://<tuo-utente>.github.io`
4. Copia l'indirizzo del worker (es. `https://trifuel-garmin.<account>.workers.dev`).

## 4. Collegare l'app
Profilo → Collegamento Garmin → incolla URL del worker e PIN → **Prova collegamento**.
Se vedi `activeKilocalories` e `bmrKilocalories` con dei numeri, premi **Sincronizza 14 giorni**.
L'app risincronizza da sola all'apertura se sono passate più di 3 ore.

Se la prova fallisce, mandami il messaggio d'errore mostrato dall'app e lo sistemiamo
(401 = PIN diverso; "token 4xx" = chiave Garmin errata o scaduta; "Failed to fetch" = URL o ALLOWED_ORIGIN).

## Come ragiona l'app
- **Metabolismo basale**: Katch-McArdle se inserisci la massa grassa, altrimenti Mifflin-St Jeor.
- **Dispendio stimato** = basale × attività quotidiana + allenamenti (MET netti × peso × durata).
- **Deficit settimanale** = kg/settimana × 7.700 kcal, ripartito più sui giorni leggeri e meno su quelli pesanti,
  massimo 25% del dispendio del giorno e mai sotto 1,2 × basale.
- **Garmin**: per i giorni passati usa kcal a riposo + kcal attive (× fattore di correzione). La differenza
  rispetto alla stima ricalcola gli obiettivi dei giorni restanti della settimana.
- **Macro**: proteine e grassi in g/kg, carboidrati per differenza con un minimo legato al carico del giorno;
  rifornimento durante le sessioni di endurance oltre 75 minuti.
- **Peso**: con almeno 5 pesate su 7+ giorni calcola la tendenza e propone di correggere il fattore Garmin.
