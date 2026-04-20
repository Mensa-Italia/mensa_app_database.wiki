# Configuration

La configurazione di **mensa_online** si basa su variabili d'ambiente gestite tramite il package [`caarlos0/env/v11`](https://github.com/caarlos0/env), con valori di default integrati nel codice. Questo documento descrive tutti i parametri disponibili, come configurarli localmente, e come gestirli in ambienti di produzione.

---

## Panoramica

Il sistema carica automaticamente tutte le variabili d'ambiente all'avvio tramite il package `env`. Ogni variabile ha un valore di default definito in `tools/env/init.go`, che viene utilizzato se la variabile non è impostata.

**Comportamento DEBUG:**
- Quando `DEBUG=true`, il sistema carica le variabili dal file `.env` locale ed emette messaggi di log verbose
- In modalità production (DEBUG=false o non impostato), le variabili vengono caricate esclusivamente dall'ambiente del sistema

---

## File .env locale

Per lo sviluppo locale, creare un file `.env` nella radice del progetto con le variabili necessarie. Questo file **non deve essere committato** nel repository (è già in `.gitignore`).

**Esempio di `.env`:**

```env
# Sicurezza e crittografia
PASSWORD_UUID=474a6581-7b01-4752-ab42-4f6539efabfe
PASSWORD_SALT=PROVA
DOCS_UUID=f55bb831-1cbc-4af0-a243-74c974c41c36

# Email
EMAIL_PROVIDER_PASSWORD=your_smtp_password

# Area32 (Identity source)
AREA32_INTERNAL_EMAIL=your_area32_email
AREA32_INTERNAL_PASSWORD=your_area32_password

# AI e servizi generativi
GEMINI_KEY=your_gemini_api_key
GEMINI_RESUME_PROMPT=PARLI SOLO ITALIANO
FIREBASE_AUTH_KEY=your_firebase_service_account_json
UNSPLASH_KEY=your_unsplash_api_key

# Pagamenti
STRIPE_SECRET=sk_test_...
STRIPE_WEBHOOK_SIGNATURE=whsec_...

# E-commerce
PRINTFUL_KEY=your_printful_api_key
PRINTFUL_WEBHOOK_URL=https://yourdomain.com/api/cs/webhook/printful

# Zinc Search (indice full-text)
ZINC_USERNAME=your_zinc_username
ZINC_PASSWORD=your_zinc_password

# Zitadel (Identity provider)
ZITADEL_PAT=your_zitadel_personal_access_token
ZITADEL_HOST=your-zitadel-instance.com
ZITADEL_ORGANIZATION_ID=your_org_id
MCP_CLIENT_ID=your_mcp_client_id

# Localizzazione
TOLGEE_KEY=your_tolgee_api_key

# Runtime
DEBUG=true
```

**Caricamente variabili da riga di comando:**

```bash
# Esporta variabili prima di lanciare l'app
export GEMINI_KEY="sk-..."
export STRIPE_SECRET="sk_..."
export DEBUG=true

# Oppure inline
DEBUG=true GEMINI_KEY="sk-..." go run main/main.go serve
```

---

## Variabili d'ambiente per categoria

### Sicurezza e Crittografia

Variabili critiche per la derivazione delle password e la firma crittografica dei payload.

| Variabile | Default | Descrizione | Obbligatoria |
|---|---|---|---|
| `PASSWORD_UUID` | `474a6581-7b01-4752-ab42-4f6539efabfe` | Namespace UUID v5 per la derivazione delle password tramite PBKDF2 | No |
| `PASSWORD_SALT` | `PROVA` | Salt globale per l'hashing delle password. Cambiare in produzione | No |
| `DOCS_UUID` | `f55bb831-1cbc-4af0-a243-74c974c41c36` | Namespace UUID per l'identificazione univoca dei documenti | No |
| `IMAGE_ROUTER_KEY` | `` | API key per il proxy/router immagini (generazione card evento, timbri) | No |
| `ZINC_USERNAME` | `` | Username per autenticarsi su Zinc Search | No |
| `ZINC_PASSWORD` | `` | Password Zinc Search per l'indicizzazione full-text dei documenti | No |

**Nota sulla sicurezza:** In produzione, modificare `PASSWORD_SALT` con un valore casuale e univoco. Mantenere questi valori come secret in un secret manager (Vault, AWS Secrets Manager, ecc.).

### Email e SMTP

Configurazione per l'invio di email tramite PocketBase o client SMTP esterni.

| Variabile | Default | Descrizione | Obbligatoria |
|---|---|---|---|
| `EMAIL_PROVIDER_PASSWORD` | `` | Password del provider SMTP configurato in PocketBase admin UI | No |

**Nota:** I dettagli SMTP (host, porta, username) vengono configurati tramite l'interfaccia admin di PocketBase (`/_/`), non via variabili d'ambiente.

### Area32 (Identity source)

Credenziali per sincronizzare l'anagrafica soci e le autorizzazioni da Area32.

| Variabile | Default | Descrizione | Obbligatoria |
|---|---|---|---|
| `AREA32_INTERNAL_EMAIL` | `` | Email dell'account interno Area32 usato per le chiamate API | Sì (per sync dati) |
| `AREA32_INTERNAL_PASSWORD` | `` | Password dell'account interno Area32 | Sì (per sync dati) |

**Sync automatico:** I job pianificati sincronizzano i dati soci e i ruoli ogni 3 ore (UTC).

### AI e Servizi Generativi

Integrazioni con Google Gemini, Firebase e Unsplash per la generazione di riassunti, immagini e notifiche push.

| Variabile | Default | Descrizione | Obbligatoria |
|---|---|---|---|
| `GEMINI_KEY` | `` | API key Google Gemini per la generazione di riassunti documenti e immagini AI (card evento, timbri) | Sì (per AI features) |
| `GEMINI_RESUME_PROMPT` | `PARLI SOLO ITALIANO` | System prompt per la riepilogazione automatica dei documenti. Personalizzabile | No |
| `FIREBASE_AUTH_KEY` | `` | Service account Firebase Admin SDK (raw JSON o base64) per le notifiche push FCM | Sì (per notifiche push) |
| `UNSPLASH_KEY` | `` | API key Unsplash per recuperare immagini di sfondo degli eventi | No |

**Nota:** `FIREBASE_AUTH_KEY` può essere passato in due formati:
- JSON raw: `{"type": "service_account", ...}`
- Base64 encoded: base64-decode prima dell'uso

### Pagamenti (Stripe)

Configurazione per gestire i metodi di pagamento, le donazioni e la verifica dei webhook.

| Variabile | Default | Descrizione | Obbligatoria |
|---|---|---|---|
| `STRIPE_SECRET` | `` | Chiave API segreta Stripe (sk_...). Usare la chiave di test in sviluppo, di produzione in live | Sì (per pagamenti) |
| `STRIPE_WEBHOOK_SIGNATURE` | `` | Signing secret del webhook Stripe per verifica dell'integrità degli eventi | Sì (per webhook) |

**Endpoint webhook:** `POST /api/payment/webhook` riceve gli eventi Stripe (payment_intent.succeeded, charge.failed, ecc.)

### E-commerce (Printful)

Integrazione con Printful per la gestione della boutique e dei cicli ordine.

| Variabile | Default | Descrizione | Obbligatoria |
|---|---|---|---|
| `PRINTFUL_KEY` | `` | API key Printful per la gestione ordini e inventario | Sì (per boutique) |
| `PRINTFUL_WEBHOOK_URL` | `` | URL pubblico dove Printful invia notifiche di stato ordini (es. `https://api.example.com/api/cs/webhook/printful`) | Sì (per webhook) |

**Configurazione webhook:** Registrare l'URL in Printful Dashboard → Webhooks, selezionare gli eventi ordine.

### Identity Provider (Zitadel)

Configurazione OIDC per l'autenticazione degli utenti e la sincronizzazione delle identità.

| Variabile | Default | Descrizione | Obbligatoria |
|---|---|---|---|
| `ZITADEL_PAT` | `` | Personal Access Token Zitadel per le operazioni API (creazione utenti, gestione gruppi) | Sì (per Zitadel sync) |
| `ZITADEL_HOST` | `` | Hostname dell'istanza Zitadel (es. `zitadel.yourdomain.com`) | Sì (per Zitadel) |
| `ZITADEL_ORGANIZATION_ID` | `` | ID organizzazione Zitadel (UUID) | Sì (per Zitadel) |
| `MCP_CLIENT_ID` | `` | Client ID per l'autenticazione OAuth 2.0 (Multi-Channel Platform) | No |

**Sync automatico:** I job pianificati riconciliano gli utenti con Zitadel ogni 24 ore (UTC).

### Localizzazione

Configurazione per il sync delle stringhe di traduzione multilingue.

| Variabile | Default | Descrizione | Obbligatoria |
|---|---|---|---|
| `TOLGEE_KEY` | `` | API key Tolgee per l'esportazione delle stringhe di localizzazione | No |

**Reload automatico:** Il job pianificato aggiorna le traduzioni ogni 3 ore (UTC).

### Runtime e Debug

Variabili di controllo per il comportamento dell'applicazione.

| Variabile | Default | Descrizione | Obbligatoria |
|---|---|---|---|
| `DEBUG` | `false` | Impostare a `true` per abilitare il logging verbose e caricare variabili da `.env` | No |

---

## Configurazione PocketBase

PocketBase fornisce un'interfaccia admin UI su `http://localhost:8080/_/` per configurare:

### SMTP (Email)

Accesso: **Settings → Email** → Configurare host, porta, username e password del provider SMTP.

L'app utilizza la variabile `EMAIL_PROVIDER_PASSWORD` per autenticarsi al provider. Gli altri dettagli (host, porta, from address) si configurano tramite l'admin UI.

### S3 (Cloud Storage)

Accesso: **Settings → Files** → Abilitare S3 storage e configurare:
- **Bucket:** Nome del bucket S3 (es. `mensa-online-files`)
- **Region:** AWS region (es. `eu-west-1`)
- **Access Key ID:** Credenziali AWS
- **Secret Access Key:** Credenziali AWS

I file caricati vengono salvati su S3 e recuperati tramite presigned URL. Vedi `main.go` → `OnFileDownloadRequest` per i dettagli.

### Logging

Accesso: **Settings → Logs** → Configurare la retention dei log (default: 7 giorni).

Con `DEBUG=true`, i log vengono stampati anche su stdout per facilità di debug locale.

### Backup

Accesso: **Settings → Backup** → Configurare backup automatici e scarico manuale.

I backup includono il database SQLite e i metadata delle collezioni. Salvare regolarmente in un ubicazione sicura (cloud storage, server esterno).

---

## Docker e Docker Compose

### Immagine Docker

L'immagine multi-stage pre-compilata è disponibile su GitHub Container Registry:

```bash
docker run -p 8080:8080 \
  -v pb_data:/pb/main/pb_data \
  -e PASSWORD_UUID=474a6581-7b01-4752-ab42-4f6539efabfe \
  -e PASSWORD_SALT=MyCustomSalt \
  -e GEMINI_KEY=sk-... \
  -e STRIPE_SECRET=sk_test_... \
  ghcr.io/mensa-italia/mensa_app_database:main
```

### Docker Compose

Il file `compose.yaml` incluso nel repository contiene una configurazione completa con:

**Servizio:** `mensa_app_server`
- Immagine: `ghcr.io/mensa-italia/mensa_app_database:main`
- Volume: `mensa_app_server_storage:/pb/main/pb_data` (persistence del database)
- Variabili d'ambiente: `PASSWORD_UUID`, `PASSWORD_SALT` (configurate via `.env`)

**Networking:** La configurazione utilizza una rete Docker esterna `traefik` per il reverse proxy e l'SSL automatico.

**Label Traefik:**

```yaml
labels:
  - "traefik.enable=true"
  - "traefik.docker.network=traefik"
  - "traefik.http.routers.${HOSTNAME}-front.rule=Host(`${DOMAIN}`)"
  - "traefik.http.routers.${HOSTNAME}-front.entrypoints=websecure"
  - "traefik.http.routers.${HOSTNAME}-front.tls.certresolver=secure"
  - "traefik.http.services.${HOSTNAME}-front-svc.loadbalancer.server.port=8080"
```

Le variabili `${HOSTNAME}`, `${DOMAIN}` devono essere definite nel `.env` del compose.

**Avvio:**

```bash
# Creare il file .env con le variabili
cp .env.example .env
nano .env  # Compilare i valori

# Creare la rete Traefik (se non esiste)
docker network create traefik

# Avviare i servizi
docker compose up -d
```

---

## Secrets Management

### Sviluppo Locale

1. **Non committare il `.env`:** Aggiungere `.env` a `.gitignore` (già configurato)
2. **Usare valori di test:** Per lo sviluppo, usare chiavi API di test (es. `sk_test_` per Stripe, chiavi di staging per Area32)
3. **Credenziali git-secret (opzionale):** Cifrare il `.env` con git-secret per la documentazione di team

### Produzione

1. **Secret Manager:** Utilizzare un servizio di gestione secret:
   - **AWS:** AWS Secrets Manager o Parameter Store
   - **Azure:** Azure Key Vault
   - **On-premise:** HashiCorp Vault
   - **Container orchestration:** Docker Swarm Secrets o Kubernetes Secrets

2. **Variables di ambiente dal secret manager:**
   ```bash
   # Esempio con AWS Secrets Manager
   export STRIPE_SECRET=$(aws secretsmanager get-secret-value --secret-id prod/stripe-secret --query SecretString --output text)
   export GEMINI_KEY=$(aws secretsmanager get-secret-value --secret-id prod/gemini-key --query SecretString --output text)
   
   # Avviare l'app
   docker run -e STRIPE_SECRET -e GEMINI_KEY ... ghcr.io/mensa-italia/mensa_app_database:main
   ```

3. **Rotate regolarmente:** Ruotare le credenziali ogni 90 giorni o in caso di compromissione sospetta

4. **Audit logging:** Registrare tutti gli accessi ai secret in un sistema di audit

### Zitadel per OIDC

Per l'autenticazione degli utenti app esterne, utilizzare Zitadel OIDC:

- **Authorization Code Flow:** Per app web/mobile standard
- **Client Credentials Flow:** Per app server-to-server e integrazioni di sistema
- **PKCE Protection:** Abilitare per app mobili e SPA

Le credenziali Zitadel (`ZITADEL_PAT`, `ZITADEL_HOST`, `ZITADEL_ORGANIZATION_ID`) controllano la sincronizzazione automatica e il provisioning degli utenti.

---

## Verifica della configurazione

### Diagnostica locale

```bash
# 1. Verificare che il .env sia caricato
DEBUG=true go run main/main.go serve

# 2. Controllare che tutte le variabili critiche siano definite
# (Gli errori compariranno in stdout)

# 3. Accedere all'admin UI
# Browser: http://localhost:8080/_/
# Admin di default: admin@pb.local (usare credentials del PocketBase)

# 4. Testare le integrazioni
# - Stripe: /api/payment/webhook
# - Printful: /api/cs/webhook/printful
# - Area32: Cron job "Update registry data"
# - Zitadel: Cron job "Force Zitadel sync"
```

### Health check in produzione

```bash
# Verificare che il servizio sia in esecuzione
curl -s http://localhost:8080/healthz

# (Se implementato) Controllare lo stato di sincronizzazione
curl -s http://localhost:8080/api/cs/health

# Logs del container
docker logs -f mensa_app_server
```

---

## Migrazione di configurazioni tra ambienti

### Da sviluppo a staging

```bash
# 1. Exportare le variabili di sviluppo
env | grep -E "STRIPE|GEMINI|AREA32" > dev_vars.txt

# 2. Creare nuove credenziali di staging (chiavi separate)
# - Stripe: Creare API key di staging su stripe.com
# - Gemini: Usare lo stesso progetto GCP ma limitare quota
# - Area32: Usare account di test

# 3. Configurare il .env di staging con le nuove credenziali
# 4. Testare localmente con DEBUG=true
# 5. Deploy su staging container
```

### Da staging a produzione

```bash
# 1. Backup database e file S3
docker exec mensa_app_server tar czf /pb/main/backup-prod.tar.gz /pb/main/pb_data

# 2. Verificare tutte le credenziali di produzione:
# - STRIPE_SECRET deve essere sk_live_... (non sk_test_...)
# - GEMINI_KEY deve puntare al progetto di produzione
# - DATABASE URL deve essere configurato per persistent storage
# - S3 bucket deve essere il bucket di produzione

# 3. Deploy con secret manager
# 4. Monitorare i log per errori di autenticazione
# 5. Verificare i webhook (Stripe, Printful)
```

---

## Troubleshooting

### "Variable X is not set"

Se l'app si avvia ma una variabile risulta vuota:

1. Verificare che la variabile sia definita: `echo $GEMINI_KEY`
2. Se con `DEBUG=true`, verificare che il file `.env` esista e contenga la variabile
3. Controllare che non ci siano errori di parsing nel `.env` (niente spazi attorno a `=`)

### Webhook Stripe non ricevuti

1. Verificare `STRIPE_WEBHOOK_SIGNATURE` in Settings → Webhook Secret
2. Controllare che il endpoint `POST /api/payment/webhook` sia raggiungibile
3. Ritrasmettere un evento di test da Stripe Dashboard → Webhook Endpoints → Send test event

### Sync Area32 non funziona

1. Verificare `AREA32_INTERNAL_EMAIL` e `AREA32_INTERNAL_PASSWORD`
2. Controllare che l'account Area32 abbia accesso alla API (richiedere permessi)
3. Verificare i log del cron job: Admin UI → Jobs → "Update registry data"

### Immagini AI non generate

1. Verificare `GEMINI_KEY` e che sia valida: `curl -X GET "https://generativelanguage.googleapis.com/v1beta/models?key=${GEMINI_KEY}"`
2. Controllare quota API su Google Cloud Console
3. Verificare permessi del service account Firebase per Gemini

---

## Riferimenti

- [caarlos0/env Documentation](https://github.com/caarlos0/env)
- [PocketBase Admin UI](https://pocketbase.io/docs/admin-ui/)
- [Stripe Webhook Guide](https://stripe.com/docs/webhooks)
- [Zitadel OIDC Documentation](https://zitadel.com/docs/)
- [Docker Compose Reference](https://docs.docker.com/compose/)
