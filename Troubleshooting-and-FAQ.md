# Troubleshooting & FAQ

Guida pratica per risolvere i problemi comuni e rispondere alle domande frequenti sul progetto mensa_online.

---

## FAQ Generali

### Quale versione di Go devo usare?

**Risposta:** Il progetto richiede **Go 1.25.9** come versione minima. Verifica la versione corrente con:

```bash
go version
```

Per installare la versione corretta, consulta [golang.org](https://golang.org/dl/) e verifica il file `go.mod` nel repository.

### Dove vengono salvati i dati dell'applicazione?

**Risposta:** I dati sono archiviati in una **database SQLite** nella directory:

```
pb_data/
```

Questa cartella contiene:
- Archivi del database SQLite
- Backup e ripristini
- File temporanei di PocketBase

Assicurati di includere questa cartella nei backup e negli ignore file appropriati (`.gitignore`).

### Come accedo al pannello di amministrazione?

**Risposta:** Il pannello admin di PocketBase è disponibile all'indirizzo:

```
http://localhost:8080/_/
```

Accedi con le credenziali configurate al primo avvio dell'applicazione.

### Posso eseguire l'app senza tutte le variabili di ambiente?

**Risposta:** **Sì, in locale e in modalità sviluppo.** L'applicazione è progettata per funzionare anche con variabili di ambiente mancanti. Tuttavia:

- Le funzionalità di **IA (Gemini)** non funzioneranno senza `GEMINI_KEY`
- I **pagamenti (Stripe)** non funzioneranno senza configurazione Stripe
- Le integrazioni con **Firebase**, **Zitadel**, **Tolgee** e altri servizi esterni non saranno disponibili
- L'autenticazione ricadrà su meccanismi di fallback locali

In produzione, assicurati di fornire tutte le variabili di ambiente critiche.

### Perché l'app richiede ghostscript e tzdata?

**Risposta:** 

- **ghostscript**: Utilizzato per l'elaborazione dei file PDF tramite la libreria `pdfcpu`. È necessario per la conversione e manipolazione dei documenti PDF.
- **tzdata**: Contiene i dati dei fusi orari e viene utilizzato dai job cron schedulati per calcolare correttamente i tempi di esecuzione nei diversi fusi orari.

Su **Linux**, installa con:

```bash
# Debian/Ubuntu
apt-get install ghostscript tzdata

# Alpine
apk add ghostscript tzdata

# macOS
brew install ghostscript
```

---

## Problemi Comuni all'Avvio

### Errore: "Unable to connect to area32"

**Problema → Causa → Soluzione**

L'applicazione non riesce a connettersi al servizio Area32 per l'autenticazione.

**Causa:**
- Credenziali non valide (`AREA32_INTERNAL_EMAIL` o `AREA32_PASSWORD`)
- Servizio Area32 non raggiungibile
- Configurazione di rete errata

**Soluzione:**

1. Verifica che le variabili di ambiente siano correttamente impostate:
   ```bash
   echo $AREA32_INTERNAL_EMAIL
   echo $AREA32_PASSWORD
   echo $AREA32_HOST
   ```

2. Se le credenziali sono corrette, l'app ricadrà automaticamente su un meccanismo di **fallback della tabella users locale**. Verifica il log per confermare il fallback.

3. Assicurati che il servizio Area32 sia raggiungibile da dove esegui l'applicazione:
   ```bash
   curl -X POST https://<AREA32_HOST>/auth -u $AREA32_INTERNAL_EMAIL:$AREA32_PASSWORD
   ```

4. Se il fallback locale è attivo, puoi registrare utenti direttamente tramite il pannello admin.

### Le migrazioni non sono state applicate

**Problema → Causa → Soluzione**

Il database non è aggiornato con lo schema più recente.

**Causa:**
- L'auto-migrazione al boot non è abilitata
- Un comando migrate precedente è fallito
- File di migrazione corrotti

**Soluzione:**

**Opzione 1: Usa il comando standard con auto-migrate (consigliato)**

```bash
go run main/main.go
```

Questo esegue l'auto-migrazione al boot se abilitato nel codice.

**Opzione 2: Esegui manualmente le migrazioni in sospeso**

```bash
go run main/main.go migrate up
```

Per verificare lo stato delle migrazioni:

```bash
go run main/main.go migrate status
```

Se una migrazione è bloccata, puoi resettare il database (attenzione: cancella i dati):

```bash
rm -rf pb_data/
go run main/main.go
```

### La porta 8080 è già in uso

**Problema → Causa → Soluzione**

All'avvio, l'app non riesce a bindare la porta 8080.

**Causa:**
- Un'altra istanza di mensa_online è in esecuzione
- Un altro servizio occupa la porta 8080
- Permessi insufficienti per usare porte < 1024 (se non eseguito come root)

**Soluzione:**

Specifica una porta diversa tramite il flag `--http`:

```bash
go run main/main.go --http=0.0.0.0:3000
```

Oppure usa una variabile di ambiente (se supportata):

```bash
PORT=3000 go run main/main.go
```

Per identificare quale processo usa la porta 8080:

```bash
# macOS/Linux
lsof -i :8080

# Windows
netstat -ano | findstr :8080
```

### Errore: "Stripe webhook signature invalid"

**Problema → Causa → Soluzione**

I webhook di Stripe non vengono accettati e generano errore di firma non valida.

**Causa:**
- `STRIPE_WEBHOOK_SIGNATURE` non corrisponde al secret nel dashboard Stripe
- Secret scaduto o rigenerato in Stripe
- Differenza di formato (raw vs encoded)

**Soluzione:**

1. Accedi al [Stripe Dashboard](https://dashboard.stripe.com/)
2. Vai a **Developers → Webhooks**
3. Trova l'endpoint per mensa_online
4. Copia il **Signing secret** (inizia con `whsec_`)
5. Imposta la variabile di ambiente:
   ```bash
   export STRIPE_WEBHOOK_SIGNATURE="whsec_..."
   ```

6. Se hai rigenerato il secret, aggiorna l'endpoint in Stripe:
   - Verifica l'URL di ricezione sia `https://<tuo-dominio>/webhooks/stripe`
   - Seleziona i trigger di evento corretti

7. Riavvia l'applicazione

---

## Problemi Integrazioni

### Gemini: errore 401 o 403

**Problema → Causa → Soluzione**

Le richieste a Gemini API falliscono con errori di autenticazione o autorizzazione.

**Causa:**
- `GEMINI_KEY` non impostata o non valida
- Chiave associata a un progetto GCP senza quota
- Rate limiting superato
- API Gemini non abilitata nel progetto GCP

**Soluzione:**

1. Verifica che `GEMINI_KEY` sia impostata:
   ```bash
   echo $GEMINI_KEY
   ```

2. Crea una nuova chiave API (free tier) da [Google AI Studio](https://makersuite.google.com/app/apikey):
   - Seleziona "Create API Key"
   - Copia la chiave
   - Imposta: `export GEMINI_KEY="<chiave>"`

3. Controlla la quota nel [GCP Console](https://console.cloud.google.com/):
   - **APIs & Services → Quotas**
   - Verifica che "Generative Language API" abbia quota disponibile

4. Se usi il progetto GCP, assicurati che "Generative Language API" sia abilitato:
   - **APIs & Services → Library**
   - Cerca "Generative Language API"
   - Clicca **Enable**

5. Monitora il rate limit: Gemini ha limiti di token/minuto. Se continui a ricevere 403, attendi e ritenta.

### Firebase FCM: notifiche push non vengono inviate

**Problema → Causa → Soluzione**

Le notifiche push tramite Firebase Cloud Messaging non vengono inviate ai client.

**Causa:**
- `FIREBASE_AUTH_KEY` non impostata, non valida o in formato errato
- Service account non ha i permessi corretti
- Device token non valido
- Messaggio malformato

**Soluzione:**

1. Verifica che `FIREBASE_AUTH_KEY` sia impostata:
   ```bash
   echo $FIREBASE_AUTH_KEY
   ```

2. `FIREBASE_AUTH_KEY` deve essere un **file JSON di service account** di Firebase. Può essere:
   - **Raw JSON**: il contenuto completo del file JSON
   - **Base64 encoded**: il JSON codificato in base64

   Per generare una nuova chiave:
   - Vai a [Firebase Console](https://console.firebase.google.com/)
   - Seleziona il progetto
   - **Project Settings → Service Accounts**
   - Clicca **Generate New Private Key**
   - Scarica il file JSON

   Imposta la variabile:
   ```bash
   # Opzione 1: Raw JSON
   export FIREBASE_AUTH_KEY='{"type":"service_account", ...}'
   
   # Opzione 2: Base64
   export FIREBASE_AUTH_KEY=$(base64 -i /path/to/serviceAccount.json)
   ```

3. Verifica i permessi nel service account:
   - Deve avere ruolo **Editor** o almeno **Firebase Admin**

4. Controlla il log dell'applicazione per errori specifici di FCM:
   - Cerca messaggi con prefisso `[FCM]`

### Tolgee: non sincronizza le traduzioni

**Problema → Causa → Soluzione**

I cron job non sincronizzano le traduzioni da Tolgee.

**Causa:**
- `TOLGEE_KEY` non valida
- Progetto Tolgee non raggiungibile
- Cron non è schedulato all'orario corretto
- Credenziali Tolgee prive di permessi

**Soluzione:**

1. Verifica che `TOLGEE_KEY` sia impostata e corretta:
   ```bash
   echo $TOLGEE_KEY
   ```

2. Accedi a [Tolgee](https://tolgee.io/) e verifica:
   - Che il progetto esista e sia attivo
   - Che l'API key sia valida (**Settings → API Keys**)
   - Che i permessi includano "read translations"

3. Il cron di sincronizzazione Tolgee è schedulato per le **03:01 UTC**:
   - Verifica l'ora del server: `date -u`
   - Se il server non è in UTC, converti l'orario di esecuzione

4. Monitora i log dei cron. Se il debug è abilitato:
   ```bash
   DEBUG=true go run main/main.go
   ```
   Cerca messaggi con prefisso `[CRON]` per le traduzioni.

5. Se il cron continua a fallire, verifica la connettività:
   ```bash
   curl -H "Authorization: Bearer $TOLGEE_KEY" https://api.tolgee.io/v1/projects
   ```

### Zitadel sync: sincronizzazione utenti fallisce

**Problema → Causa → Soluzione**

La sincronizzazione degli utenti da Zitadel non funziona.

**Causa:**
- `ZITADEL_PAT` (Personal Access Token) non valido o scaduto
- Scope insufficienti nel token
- `ZITADEL_HOST` non raggiungibile o non corretta
- Permessi di lettura insufficienti

**Soluzione:**

1. Verifica che le variabili siano impostate:
   ```bash
   echo $ZITADEL_HOST
   echo $ZITADEL_PAT
   ```

2. Crea o rigenerare un Personal Access Token (PAT) in Zitadel:
   - Accedi a Zitadel Console
   - **Settings → Personal Access Tokens**
   - Crea un nuovo token con scope: `urn:zitadel:iam:user:read`
   - Copia il token e imposta: `export ZITADEL_PAT="<token>"`

3. Verifica che `ZITADEL_HOST` sia raggiungibile:
   ```bash
   curl https://$ZITADEL_HOST/oauth/v2/.well-known/openid-configuration
   ```

4. Assicurati che l'utente del token abbia i permessi di lettura per gli utenti:
   - In Zitadel, verifica i ruoli assegnati al service account

5. Monitora i log per errori specifici di Zitadel. Con debug abilitato:
   ```bash
   DEBUG=true go run main/main.go
   ```

### Zinc Search: non indicizza i documenti

**Problema → Causa → Soluzione**

L'indicizzazione dei documenti in Zinc Search non funziona correttamente.

**Causa:**
- Credenziali Zinc non valide
- Endpoint Zinc non raggiungibile
- Indice non creato
- Documenti non inviati correttamente

**Soluzione:**

1. Verifica la connessione a Zinc:
   ```bash
   curl -u $ZINC_USERNAME:$ZINC_PASSWORD https://$ZINC_HOST/api/healthcheck
   ```

2. Assicurati che le credenziali siano corrette:
   ```bash
   echo "ZINC_HOST: $ZINC_HOST"
   echo "ZINC_USERNAME: $ZINC_USERNAME"
   # ZINC_PASSWORD non stampare per sicurezza
   ```

3. Verifica che l'indice esista nel dashboard Zinc:
   - Accedi a `https://<ZINC_HOST>`
   - Vai a **Indexes**
   - Conferma che l'indice per mensa_online esista

4. Se l'indice non esiste, crealo manualmente:
   ```bash
   curl -X POST \
     -u $ZINC_USERNAME:$ZINC_PASSWORD \
     -H "Content-Type: application/json" \
     -d '{"name":"mensa_online"}' \
     https://$ZINC_HOST/api/index
   ```

5. Verifica che i documenti siano inviati all'indice corretto. Controlla i log con:
   ```bash
   DEBUG=true go run main/main.go
   ```
   Cerca messaggi con `[ZINC]` o `[Search]`.

---

## Problemi Database

### Errore: SQLite database is locked

**Problema → Causa → Soluzione**

L'accesso al database SQLite viene bloccato da processi concorrenti.

**Causa:**
- Più istanze di mensa_online sono in esecuzione contemporaneamente
- Il file `pb_data/` viene aperto da più processi
- Un lock non è stato rilasciato correttamente
- Backup o restore in corso

**Soluzione:**

1. Assicurati che solo una istanza sia in esecuzione:
   ```bash
   ps aux | grep "mensa_online\|go run"
   ```

2. Uccidi processi duplicati se necessario:
   ```bash
   pkill -f "go run main/main.go"
   ```

3. Non aprire il file del database direttamente da altri programmi. Usa l'**admin UI** di PocketBase per query:
   - Accedi a `http://localhost:8080/_/`
   - Usa la sezione "SQL" per eseguire query

4. Se il lock persiste, puoi resettare il database (perdendo i dati):
   ```bash
   rm -rf pb_data/
   go run main/main.go
   ```

5. In produzione, utilizza strumenti WAL (Write-Ahead Logging) di SQLite per migliorare la concorrenza. PocketBase lo supporta per default.

### Backup e restore del database

**Domanda:** Come faccio il backup e il restore del database?

**Risposta:**

PocketBase include funzionalità built-in di backup e restore:

1. **Via Admin UI** (consigliato):
   - Accedi a `http://localhost:8080/_/`
   - Vai a **Settings → Backups**
   - Clicca **Create new backup**
   - Il backup viene salvato in `pb_data/backups/`

2. **Restore da backup**:
   - In **Settings → Backups**
   - Seleziona il backup desiderato
   - Clicca **Restore**
   - L'app riavvia automaticamente

3. **Backup manuale** (file system):
   ```bash
   # Backup
   cp -r pb_data pb_data.backup

   # Restore
   rm -rf pb_data
   cp -r pb_data.backup pb_data
   ```

4. **Backup con cronologia**:
   ```bash
   tar -czf pb_data_$(date +%Y%m%d_%H%M%S).tar.gz pb_data/
   ```

### Schema drift: struttura database non sincronizzata

**Problema → Causa → Soluzione**

Lo schema del database non corrisponde alla versione attesa del codice.

**Causa:**
- Migrazioni non applicate
- Migrazioni applicate in ordine errato
- Merge con conflitti in migrazioni
- Database creato da una versione precedente

**Soluzione:**

1. Verifica lo schema corrente:
   - Accedi a Admin UI: `http://localhost:8080/_/`
   - Vai a **Collections** per visualizzare le tabelle attuali

2. Esegui le migrazioni in sospeso:
   ```bash
   go run main/main.go migrate status
   go run main/main.go migrate up
   ```

3. Se c'è un `baseline_schema.json`, confrontalo con lo schema attuale:
   ```bash
   # Nell'admin UI, esporta lo schema corrente e confrontalo
   ```

4. Se lo schema è significativamente diverso, resetta il database (perdendo i dati):
   ```bash
   rm -rf pb_data/
   go run main/main.go migrate up
   ```

5. In caso di dubbio, contatta il team di sviluppo con i dettagli del drift.

---

## Problemi Docker

### Container crasha al boot

**Problema → Causa → Soluzione**

Il container Docker si arresta immediatamente dopo l'avvio.

**Causa:**
- Variabili di ambiente critiche mancanti
- Port binding fallito
- Volume del database non montato
- Dipendenze esterne non raggiungibili

**Soluzione:**

1. Leggi i log del container per il messaggio di errore:
   ```bash
   docker logs <container_id>
   ```

2. Assicurati che tutte le variabili di ambiente critiche siano impostate nel file `.env` o nel comando docker run:
   ```bash
   docker run -d \
     -e AREA32_INTERNAL_EMAIL="..." \
     -e AREA32_PASSWORD="..." \
     -e STRIPE_API_KEY="..." \
     ... \
     mensa_online
   ```

3. Verifica che la porta sia disponibile:
   ```bash
   docker run -d -p 8080:8080 mensa_online
   ```

4. Assicurati che i volumi siano montati correttamente (vedi sezione successiva).

5. Verifica la connettività alle dipendenze esterne:
   ```bash
   docker exec <container_id> curl -I https://<area32_host>
   ```

### I file del database non sono persistenti

**Problema → Causa → Soluzione**

Dopo il riavvio del container, tutti i dati sono persi.

**Causa:**
- Volume del database non è montato correttamente
- Volume non è mappato a una directory host
- Docker usa overlay2 non configurato per persistenza

**Soluzione:**

Assicurati di montare il volume `/pb/main/pb_data/` nella tua configurazione Docker:

**Con docker run:**
```bash
docker run -d \
  -v mensa-data:/pb/main/pb_data \
  -p 8080:8080 \
  mensa_online
```

**Con docker-compose:**
```yaml
version: '3.8'
services:
  mensa:
    image: mensa_online
    ports:
      - "8080:8080"
    volumes:
      - mensa-data:/pb/main/pb_data
    environment:
      - AREA32_INTERNAL_EMAIL=${AREA32_INTERNAL_EMAIL}
      - AREA32_PASSWORD=${AREA32_PASSWORD}
      # ... altre env var

volumes:
  mensa-data:
```

Verifica che il volume sia correttamente creato:
```bash
docker volume ls | grep mensa
```

---

## Performance

### I cron job sono lenti

**Problema → Causa → Soluzione**

L'esecuzione dei job schedulati è più lenta del previsto.

**Causa:**
- Query database inefficienti
- Timeout di connessione alle dipendenze esterne
- Troppe operazioni nel job
- Concorrenza di altri cron

**Soluzione:**

1. Monitora i log dei cron con il debug abilitato:
   ```bash
   DEBUG=true go run main/main.go
   ```
   Cerca messaggi con prefisso `[CRON]` che mostrano il tempo di esecuzione.

2. Identifica quale job è lento dai log.

3. Ottimizza il job:
   - Aggiungi indici al database per le query utilizzate
   - Riduci il numero di record elaborati per batch
   - Aumenta i timeout per le dipendenze esterne lente

4. Controlla le metriche della dipendenza esterna (es. Tolgee, Zitadel):
   - Verifica se c'è ritardo nella risposta API
   - Controlla limiti di rate limit

5. Se il cron è schedulato in un orario affollato, considera di cambiarlo:
   - Modifica l'orario nei file di cron (se presente in env var o codice)

### Le notifiche push sono lente

**Problema → Causa → Soluzione**

L'invio di notifiche push FCM ha latenza alta.

**Causa:**
- Dimensione batch FCM troppo grande
- Latenza di rete verso Firebase
- Troppi device simultaneamente

**Soluzione:**

1. Riduci la dimensione del batch di notifiche:
   - Modifica `FCM_BATCH_SIZE` se disponibile
   - Default è solitamente 500 dispositivi per batch

2. Distribuisci l'invio nel tempo:
   ```bash
   # Invece di inviare tutto in una volta:
   # Dividi in piccoli batch con delay
   ```

3. Verifica la latenza di rete:
   ```bash
   ping -c 10 fcm.googleapis.com
   ```

4. Se il problema persiste, aumenta i timeout di Firebase:
   - Modifica `FIREBASE_TIMEOUT` (se disponibile)
   - Default: 30 secondi

---

## Debug Mode

Per abilitare il logging verbose e il caricamento automatico del file `.env`:

```bash
DEBUG=true go run main/main.go
```

Con debug abilitato:
- Tutti i componenti registrano messaggi dettagliati
- Il file `.env` viene caricato automaticamente
- Le query SQL vengono loggate (se supportato da PocketBase)
- Prefissi nei log: `[CRON]`, `[FCM]`, `[ZINC]`, `[TOLGEE]`, ecc.

Il debug **non deve essere usato in produzione** per motivi di performance e sicurezza.

---

## Segnalare un Bug

Se hai trovato un bug o un problema non coperto da questa guida:

1. **GitHub Issues**: Apri una issue nel [repository mensa_online](https://github.com/)
   - Descrivi il problema chiaramente
   - Includi i log rilevanti (con dati sensibili rimossi)
   - Specifica la versione di Go, OS e browser (se applicabile)
   - Fornisci step per riprodurre il problema

2. **Vulnerabilità di sicurezza**: NON aprire una issue pubblica
   - Usa **GitHub Security Advisories**
   - Vai a **Security → Report a vulnerability**
   - Descrivi il problema in dettaglio
   - Il team risponderà privatamente

3. **Discussioni**: Per domande o discussioni, usa la sezione **Discussions** del repository.

---

## Risorse Utili

- [PocketBase Documentation](https://pocketbase.io/docs/)
- [Go Documentation](https://golang.org/doc/)
- [Firebase Documentation](https://firebase.google.com/docs)
- [Stripe API Reference](https://stripe.com/docs/api)
- [Gemini API Documentation](https://ai.google.dev/docs)

