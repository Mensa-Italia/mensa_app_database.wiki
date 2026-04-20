# Panoramica dell'Architettura

## Introduzione

Mensa Online è un backend Go monolitico costruito su **PocketBase 0.35** con database SQLite embedded. Il servizio espone una singola applicazione HTTP sulla porta `8080` che alimenta l'app mobile di Mensa Italia. L'architettura integra molteplici servizi esterni (Stripe, Printful, Zitadel, Firebase, Gemini, Zinc, Tolgee, S3) attraverso hook, cron scheduler e rotte API personalizzate. Il progetto è containerizzato con Docker multi-stage ed deployato tramite Traefik su ambienti orchestrati.

---

## Diagramma Architetturale

```mermaid
graph TD
    A["HTTP Client"] -->|:8080| B["PocketBase Core"]
    B --> C["SQLite Embedded DB"]
    B --> D["HTTP Router"]
    D --> E["Custom Routes /api/*"]
    D --> F["PocketBase Collections API /api/collections/*"]
    D --> G["Links /links/*"]
    D --> H["Well-Known Endpoints"]
    D --> I["MCP Server /.well-known/oauth-*"]
    
    E --> J["cs/auth<br/>cs/webhook<br/>payment/stripe<br/>position/state"]
    
    B --> K["Hook System"]
    K --> K1["Events Notify"]
    K --> K2["Deals Notify"]
    K --> K3["Stamp Generation"]
    K --> K4["Key Management"]
    
    B --> L["Cron Scheduler"]
    L --> L1["Area32 Sync<br/>3h Registry"]
    L --> L2["Documents Fetch<br/>6-20h Daily"]
    L --> L3["Zitadel Sync"]
    L --> L4["Zinc Indexing"]
    L --> L5["Stripe Check<br/>6h"]
    L --> L6["Tolgee Reload<br/>3h"]
    
    E --> M["External Services"]
    M --> M1["Area32<br/>Scraper"]
    M --> M2["Zitadel OIDC<br/>Identity"]
    M --> M3["Stripe<br/>Payments"]
    M --> M4["Printful<br/>E-commerce"]
    M --> M5["Firebase FCM<br/>Push Notifications"]
    M --> M6["Gemini<br/>Image/Text AI"]
    M --> M7["Zinc<br/>Full-Text Search"]
    M --> M8["Tolgee<br/>Translations"]
    M --> M9["AWS S3<br/>CDN Files"]
    M --> M10["Unsplash API<br/>Images"]
    
    B --> N["MCP Server"]
    N --> N1["Document Tools"]
    N --> N2["Group Tools"]
    N --> N3["Auth Middleware"]
```

---

## Scomposizione dei Package e Moduli

### Struttura Principale

| Directory | Responsabilità | File Chiave |
|-----------|-----------------|------------|
| **main/** | Bootstrap e setup applicativo | `main/main.go` |
| **main/api/** | Rotte custom e handler HTTP | `api/load.go`, `cs/`, `payment/`, `position/` |
| **main/crons/** | Task schedulati | `crons/crontasks.go` |
| **main/hooks/** | Event listener su record PocketBase | `hooks/init.go`, `events_notify_users.go` |
| **main/links/** | Deep link e redirect | `links/` |
| **main/utilities/** | Endpoint well-known | `utilities/` |
| **tools/** | Librerie condivise (13 subpackage) | `tools/*/` |
| **mcp/** | Server MCP per integrazione | `mcp/init.go`, `auth.go` |
| **area32/** | Scraper Area32 | `scraper.go` |
| **importers/** | Importazione dati | `importers/` |
| **printful/** | Integrazione Printful API | `printful/` |
| **tolgee/** | Servizio localizzazione | `tolgee/` |
| **migrations/** | Schema database versionate | `migrations/` |

### Package Tools (13 Subpackage)

| Modulo | Percorso | Scopo |
|--------|----------|-------|
| **aipower** | `tools/aipower/` | Generazione immagini AI (card evento, timbri) via Gemini |
| **aitools** | `tools/aitools/` | Estrazione testo e riassunto documenti |
| **cdnfiles** | `tools/cdnfiles/` | Gestione presigned URL S3 e compressione gzip |
| **dbtools** | `tools/dbtools/` | Sync Area32, update Zitadel, check Stripe, notifiche push |
| **env** | `tools/env/` | Parser tipizzato variabili d'ambiente |
| **notification** | `tools/notification/` | Invio notifiche via Firebase FCM |
| **qrtools** | `tools/qrtools/` | Generazione QR code |
| **signatures** | `tools/signatures/` | Firma e verifica crittografica payload |
| **spatial** | `tools/spatial/` | Utilità geospaziali e calcoli |
| **zauth** | `tools/zauth/` | Client OIDC Zitadel |
| **zincsearch** | `tools/zincsearch/` | Indicizzazione full-text per documenti |
| **payment** | `tools/payment/` | Client Stripe per fatturazione |
| **generic** | `tools/generic/` | Utilità hash, payload signer, generiche |
| **nameorder** | `tools/nameorder/` | Parsing e ordinamento nomi |

### API Routes Personalizzate

```
/api/
├── /cs/                          # Core Services
│   ├── /auth/area32              # Autenticazione Area32
│   ├── /members/hashed           # Membri con hash password
│   ├── /members/snapshots        # Snapshot storici anagrafe
│   ├── /keys/*                   # Gestione chiavi pubbliche
│   ├── /webhook/*                # Webhook Printful e verifiche
│   └── /sign_payload             # Firma payload
├── /payment/
│   ├── /stripe/*                 # Rotte Stripe (webhook, checkout)
│   └── /checkout                 # Creazione checkout session
└── /position/
    ├── /state/*                  # Stato posizioni
    └── /info                      # Info posizioni
```

---

## Flusso delle Richieste

### 1. Rotte Custom (/api/*)

Le rotte personalizzate sono registrate nel package `main/api` al bootstrap:

```go
// main/main.go, OnServe hook
api.Load(e.Router.Group("/api"))
```

Questo carica tre sottogruppi:
- **cs** (Core Services): autenticazione, firma, webhook
- **payment**: integrazione Stripe
- **position**: gestione stato posizioni

Ogni sottogruppo espone endpoint specifici con handler custom che interagiscono con PocketBase via `core.App`.

### 2. Collezioni PocketBase Built-in

PocketBase espone automaticamente sulle rotte `/api/collections/{collection}/*` i CRUD standard per ogni collezione nel database. Queste includono:

- `users` - Utenti del sistema
- `members` - Anagrafica soci Area32
- `events` - Eventi Mensa
- `sigs` - Special Interest Group
- `deals` - Offerte
- `payment_methods` - Metodi di pagamento
- `orders` - Ordini e-commerce
- `documents` - Documenti con AI summary
- `stamp`, `stamp_users` - Timbri e badge
- `collections` - SIG e altre collezioni dinamiche

### 3. Hook System

Al bootstrap, vengono registrati hook su eventi PocketBase:

```go
// main/main.go, OnServe hook
hooks.Load(app)
```

Gli hook intercettano create/update/delete sui record:

| Hook | Trigger | Azione |
|------|---------|--------|
| `events_notify_users` | Event create/update | Invio notifiche push |
| `deals_notify_users` | Deal create | Notifica agli utenti |
| `chart_manager` | Position update | Aggiornamento stato |
| `calendar_link_set_hash` | Calendar create | Generazione hash univoco |
| `position_set_state` | Position save | Calcolo stato posizione |
| `events_notify_users` | Order update (Printful) | Sincronizzazione ordini |
| `generate_public_private_keys` | User create | Generazione keypair |

### 4. Cron Scheduler

Il service attiva 9 task pianificati al bootstrap:

```go
// main/main.go, main()
crons.CronTasks(app)
```

| Task | Schedule | Funzione |
|------|----------|----------|
| Update registry data | 30 0,3,6,9,12,15,18,21 | Sync Area32 ogni 3h |
| Update documents data | 0 6-20 | Fetch documenti ogni h (diurno) |
| Update states managers powers | 1 3 | Sync poteri utenti |
| Update remote addons | 1 3 | Sincronizzazione addon |
| Force zitadel sync | 0 3 | Sincronizzazione identità |
| Upload file to zinc | 0 0,3 | Indicizzazione documenti |
| CheckUserStripeAccount | 0 */6 | Verifica account Stripe |
| Snapshot Members Registry | 0 0 | Backup snapshot anagrafe |
| Retry missing documents resume | 0 3 1 | Retry riassunti mancanti |
| Reload Tolgee Translations | 1 3 | Aggiornamento traduzioni |

---

## Livello Dati: Database e Storage

### PocketBase SQLite

- **Database embed**: SQLite incluso nel binario PocketBase
- **Location**: `./pb/pb_data/data.db` (volume Docker: `/pb/main/pb_data/`)
- **Auto-migration**: Le migrazioni in `migrations/` vengono applicate automaticamente su startup
- **Admin UI**: Disponibile su `/_/` con autenticazione locale

### Migrazioni Versionste

```
migrations/
├── init.go                           # Bootstrap migrazioni
└── 1735689600_baseline_schema.go     # Schema baseline con tutte le collezioni
    └── baseline_schema.json          # Definizione completa schema
```

Le migrazioni sono versionste tramite timestamp e applicate in ordine alfabetico. Il file `baseline_schema.json` contiene la definizione completa di:
- Campi (type, validazione, opzioni)
- Indici
- Regole di accesso (read, create, update, delete)

### Cloud Storage S3

File e allegati vengono salvati su S3-compatible (AWS/MinIO):

- **Configurazione**: Tramite settings PocketBase (`app.Settings().S3`)
- **Presigned URL**: Generati da `tools/cdnfiles` per accesso client
- **CDN**: File redirect via `OnFileDownloadRequest` hook
- **Compressione**: GZIP automatico per file testuali

---

## Integrazione Servizi Esterni

### 1. Area32

**Tipo**: Scraper web + API REST  
**Responsabile**: `area32/scraper.go`, `tools/dbtools/remote_retrieve_members_*`

Sincronizzazione dati anagrafica e documenti da Area32:
- Fetch elenco soci ogni 3 ore
- Fetch documenti ogni h (range 6-20)
- Snapshot backup anagrafe giornaliero

### 2. Zitadel

**Tipo**: OIDC Identity Provider  
**Responsabile**: `tools/zauth/`, `main/api/cs/auth_with_area_handler.go`

Autenticazione OAuth2/OIDC per app esterne:
- Tokens scambiati con Area32 credentials
- Sincronizzazione user Zitadel tramite cron
- Endpoint well-known per OAuth resource server

### 3. Stripe

**Tipo**: Payment Processing  
**Responsabile**: `tools/payment/`, `main/api/payment/`

Gestione pagamenti:
- Creazione checkout session (`payment.CreateCheckoutSession`)
- Webhook per event update (order confirmation)
- Check account status ogni 6 ore

### 4. Printful

**Tipo**: E-commerce Print-on-Demand  
**Responsabile**: `printful/`, `main/api/cs/webhook/`

Ciclo di vita ordini:
- Setup API al bootstrap
- Webhook per update order status
- Sincronizzazione con database locale

### 5. Firebase FCM

**Tipo**: Push Notifications  
**Responsabile**: `tools/notification/`

Invio notifiche push:
- Registrazione topic per utenti
- Notifiche evento create/update
- Notifiche offerta/deal create

### 6. Google Gemini

**Tipo**: Generative AI  
**Responsabile**: `tools/aipower/`, `tools/aitools/`

Due use case:
- Generazione immagini (card evento, timbri)
- Estrazione testo e riassunto documenti

### 7. Zinc Search

**Tipo**: Full-Text Search Engine  
**Responsabile**: `tools/zincsearch/`

Indicizzazione full-text documenti:
- Upload batch file ogni 3 ore
- Query via MCP tool `/mcp` endpoint

### 8. Tolgee

**Tipo**: Translation Management  
**Responsabile**: `tolgee/`

Stringhe localizzate:
- Caricamento traduzioni al bootstrap
- Reload cron ogni 3 ore
- Supporto multilingua app mobile

### 9. AWS S3 / Cloud Storage

**Tipo**: Object Storage  
**Responsabile**: `tools/cdnfiles/`

CDN file:
- Upload via PocketBase API
- Presigned URL per download client
- Compressione GZIP

### 10. Unsplash API

**Tipo**: Image Service  
**Responsabile**: Integration nelle route image

Recupero immagini supplementari e asset.

---

## Shape di Deployment

### Build Multi-stage Docker

```dockerfile
FROM golang:alpine AS builder
  # Build Go binary
  RUN go build -o /main ./main

FROM alpine:latest AS deploy
  # Runtime minimalista Alpine
  COPY --from=builder /main ./pb/main/main
  EXPOSE 8080
  CMD ["/pb/main/main", "serve", "--http=0.0.0.0:8080"]
```

**Versioni**:
- Go: 1.25.9
- PocketBase: 0.35
- Alpine: latest

**Immagine finale**: `ghcr.io/mensa-italia/mensa_app_database:main`

### Docker Compose Orchestration

```yaml
services:
  mensa_app_server:
    image: ghcr.io/mensa-italia/mensa_app_database:main
    ports: [8080]
    volumes: [pb_data:/pb/main/pb_data/]
    environment:
      - PASSWORD_UUID=${PASSWORD_UUID}
      - PASSWORD_SALT=${PASSWORD_SALT}
    labels:
      traefik.enable: true
      traefik.http.routers.*.rule: "Host(`${DOMAIN}`)"
      traefik.http.services.*.loadbalancer.server.port: 8080
```

**Configurazione Traefik**:
- Reverse proxy HTTP/HTTPS
- TLS certificate resolver (Let's Encrypt)
- Network isolation (traefik bridge network)

### Variabili d'Ambiente Critiche

```bash
# PocketBase
PASSWORD_UUID          # UUID admin PocketBase
PASSWORD_SALT          # Salt hash password

# Cloud Services
AWS_ACCESS_KEY_ID      # S3 credentials
AWS_SECRET_ACCESS_KEY
AWS_REGION
AWS_S3_BUCKET

# Integrazioni
GEMINI_KEY             # Google Gemini API key
AREA32_USERNAME        # Area32 scraper credentials
AREA32_PASSWORD
ZITADEL_DOMAIN         # Zitadel OIDC
ZITADEL_CLIENT_ID
ZITADEL_CLIENT_SECRET
STRIPE_KEY             # Stripe API key
STRIPE_WEBHOOK_SECRET
PRINTFUL_KEY           # Printful API key
FIREBASE_KEY           # Firebase service account JSON
ZINC_HOST              # Zinc Search endpoint
TOLGEE_KEY             # Tolgee API key
UNSPLASH_KEY           # Unsplash API key (opzionale)
```

---

## MCP Server (Model Context Protocol)

Il service espone un endpoint MCP per integrazione con external tools:

| Endpoint | Metodo | Scopo |
|----------|--------|-------|
| `/.well-known/oauth-protected-resource` | GET | OAuth resource metadata |
| `/.well-known/oauth-authorization-server` | GET | OAuth authorization metadata |
| `/authorize` | GET | OAuth authorization redirect |
| `/mcp` | ANY | MCP server streaming endpoint |

**Tool disponibili via MCP**:
- `documents` - Query e fetch documenti indexati
- `groups` - Gestione SIG e group metadata
- `ping` - Health check endpoint

**Autenticazione**: Bearer token OAuth via Zitadel

---

## Request Lifecycle di Esempio

### Scenario: Creazione di un Evento

```
1. Client POST /api/collections/events
   ├─ PocketBase CRUD handler
   ├─ Validation + Insert in SQLite
   ├─ Trigger hook: events_notify_users
   │  ├─ Fetch destinatari
   │  ├─ Chiama tools/notification.SendPush() via Firebase
   │  ├─ Log result
   │  └─ Return per PocketBase
   ├─ Hook completo, PocketBase return 201 + record
   └─ Client riceve nuovo event con ID

2. Simultaneamente:
   ├─ MCP `/mcp` stream riceve notifica evento (se subscribed)
   └─ Firebase FCM invia notifiche ai topic utenti

3. Daily routine (Cron 0 0):
   └─ Snapshot Members Registry cron executes
      ├─ Fetch all members
      ├─ Generate versioned backup
      └─ Store in archive
```

---

## Summary Tecnologie

| Categoria | Tecnologia | Ruolo |
|-----------|-----------|-------|
| **Backend Runtime** | Go 1.25.9 | Compilazione single binary |
| **Database** | PocketBase 0.35 + SQLite | Backend database e API REST |
| **HTTP Router** | PocketBase Router + custom handlers | Routing e middleware |
| **Authentication** | Zitadel OIDC | Identity + OAuth2 |
| **Payments** | Stripe | Transazioni e fatturazione |
| **E-commerce** | Printful API | POD e fulfillment |
| **Push Notifications** | Firebase FCM | Notifiche real-time |
| **Generative AI** | Google Gemini | Immagini e riassunti |
| **Full-Text Search** | Zinc | Indicizzazione documenti |
| **Object Storage** | AWS S3 | CDN file e media |
| **Translations** | Tolgee | Localizzazione multilingua |
| **Container** | Docker Alpine | Deployment |
| **Orchestration** | Docker Compose + Traefik | Infra produttiva |

---

## File Chiave da Consultare

| File | Scopo |
|------|-------|
| `/main/main.go` | Bootstrap + registrazione hook/cron/route |
| `/main/api/load.go` | Caricamento sottogruppi route |
| `/main/crons/crontasks.go` | Definizione task schedulati |
| `/main/hooks/init.go` | Registrazione event listener |
| `/tools/dbtools/` | Sync e DB operation |
| `/tools/notification/` | Push notification sending |
| `/migrations/baseline_schema.json` | Schema database completo |
| `/mcp/init.go` | Setup server MCP |
| `Dockerfile` | Build multi-stage |
| `compose.yaml` | Orchestrazione Docker |

---

## Note Sviluppo

- Il servizio è **single-threaded** per quanto riguarda PocketBase, ma Go scheduler gestisce concorrenza tramite goroutine
- I **cron task** sono non-blocking: ogni task executa in goroutine separata
- I **hook** sono sincronizzati col ciclo di vita PocketBase: se falliscono, l'operazione record fallisce
- L'**MCP server** è un endpoint HTTP standard con auth middleware OAuth
- **PocketBase realtime** è disponibile via WebSocket su `/api/realtime`
- Database **migrations** sono applicate automaticamente in dev-mode (`go run`)
