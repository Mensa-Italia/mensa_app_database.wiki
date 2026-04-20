# Schema del Database

## Introduzione

Mensa Online utilizza **PocketBase** con un database SQLite embedded. PocketBase fornisce un backend completamente auto-contenuto con gestione automatica della struttura dati tramite un sistema di migrazioni versionato.

Lo schema del database è completamente definito tramite migrazioni Go nella cartella `migrations/`. Quando si avvia l'applicazione con `go run`, il sistema automigrate carica automaticamente tutte le migrazioni registrate, creando e aggiornando le collezioni necessarie senza necessità di intervento manuale.

### Caratteristiche principali

- **SQLite Embedded**: Nessun server database esterno necessario
- **Schema Versionato**: Tutte le migrazioni sono registrate in `migrations/` con timestamp
- **Auto-migrate**: Esecuzione automatica al boot tramite `go run`
- **Configurazione JSON**: Schema definito in `baseline_schema.json` importato alla prima migrazione

## Diagramma Relazionale

```mermaid
erDiagram
    USERS ||--o{ USERS_METADATA: has
    USERS ||--o{ USERS_DEVICES: has
    USERS ||--o{ USERS_SECRETS: has
    USERS ||--o{ USERS_PAYMENT_METHOD: has
    USERS ||--o{ PAYMENTS: "creates"
    USERS ||--o{ EVENTS: "creates"
    USERS ||--o{ DEALS: "creates"
    USERS ||--o{ BOUTIQUE_ORDERS: "places"
    
    EVENTS ||--o{ EVENTS_SCHEDULE: has
    EVENTS_SCHEDULE ||--o{ EVENTS_SCHEDULE_SUBSCRIBERS: "has subscribers"
    
    EVENTS ||--o{ POSITIONS: "linked to"
    DEALS ||--o{ POSITIONS: "linked to"
    
    LOCAL_OFFICES ||--o{ LOCAL_OFFICES_ADMINS: "has admins"
    LOCAL_OFFICES_ADMINS ||--o{ USERS: "refers to"
    LOCAL_OFFICES ||--o{ LOCAL_OFFICES_WELCOMES_NEW_MEMBERS: has
    
    STAMP ||--o{ STAMP_USERS: "tracks"
    STAMP_SECRET ||--o{ STAMP: "secures"
    
    BOUTIQUE ||--o{ BOUTIQUE_ORDERS: "contains"
    BOUTIQUE_ORDERS ||--o{ PAYMENTS: "references"
    
    DOCUMENTS ||--o{ DOCUMENTS_ELABORATED: "has elaboration"
    
    EX_APPS ||--o{ EX_KEYS: has
    EX_KEYS ||--o{ EX_GRANTED_PERMISSIONS: "has permissions"
    
    USERS ||--o{ CALENDAR_LINK: has
```

## Categorie di Collezioni

### Utenti e Profilo

| Collezione | Descrizione |
|---|---|
| **users** | Collezione auth principale contenente credenziali, profilo base e autorizzazioni |
| **users_metadata** | Metadati aggiuntivi degli utenti (preferenze, impostazioni) |
| **users_devices** | Dispositivi registrati associati a ogni utente |
| **users_secrets** | Dati sensibili crittografati dell'utente |
| **users_payment_method** | Metodi di pagamento salvati dell'utente |
| **users_notifications_region** | Vista per calcolare la regione di notifica dell'utente |

#### Campi principali di **users**

| Campo | Tipo | Descrizione |
|---|---|---|
| id | text | ID autogenerato (15 caratteri) |
| email | email | Email unica dell'utente |
| username | text | Username unico |
| password | password | Password crittografata |
| name | text | Nome completo |
| avatar | file | Foto profilo (50x50 thumbnail) |
| verified | bool | Indirizzo email verificato |
| powers | select | Permessi: sigs, events, addons, testmakers, deals, super, events_helper, boutique |
| expire_membership | date | Data scadenza iscrizione |
| is_membership_active | bool | Stato iscrizione attiva |
| addons | relation | Addons sottoscritti |
| created | autodate | Timestamp creazione |
| updated | autodate | Timestamp ultimo aggiornamento |

---

### Organizzazione

| Collezione | Descrizione |
|---|---|
| **local_offices** | Sedi locali dell'organizzazione |
| **local_offices_admins** | Amministratori delle sedi locali |
| **local_offices_welcomes_new_members** | Messaggi di benvenuto personalizzati per nuovi iscritti |
| **positions** | Cariche e posizioni organizzative |

---

### Soci

| Collezione | Descrizione |
|---|---|
| **members_registry** | Registro centrale dei soci attivi |

#### Campi principali di **members_registry**

| Campo | Tipo | Descrizione |
|---|---|---|
| id | text | ID autogenerato |
| name | text | Nome socio |
| city | text | Città di residenza |
| state | text | Regione |
| area | text | Area geografica |
| is_active | bool | Socio attivo |
| birthdate | date | Data di nascita |
| full_data | json | Dati completi del profilo |
| full_profile_link | text | Link al profilo completo |
| alias_mail | text | Email alias |
| original_mail | text | Email originale |
| created | autodate | Timestamp creazione |
| updated | autodate | Timestamp aggiornamento |

---

### Eventi

| Collezione | Descrizione |
|---|---|
| **events** | Evento principale con informazioni base |
| **events_schedule** | Sessioni/orari specifici di ogni evento |
| **events_schedule_subscribers** | Sottoscrizioni ai singoli orari |

#### Campi principali di **events**

| Campo | Tipo | Descrizione |
|---|---|---|
| id | text | ID autogenerato |
| name | text | Nome evento |
| description | text | Descrizione completa |
| image | file | Immagine evento (50x50 thumbnail) |
| when_start | date | Data inizio evento |
| when_end | date | Data fine evento |
| info_link | url | Link informazioni |
| booking_link | url | Link prenotazione |
| contact | email | Email contatto |
| position | relation | Sede associata |
| owner | relation | Utente creatore |
| is_national | bool | Evento nazionale |
| is_spot | bool | Evento spotlight |
| created | autodate | Timestamp creazione |
| updated | autodate | Timestamp aggiornamento |

---

### Offerte Speciali

| Collezione | Descrizione |
|---|---|
| **deals** | Offerte speciali e convenzioni |
| **deals_contacts** | Contatti aziendali per ogni offerta |

---

### SIG (Special Interest Groups)

| Collezione | Descrizione |
|---|---|
| **sigs** | Gruppi di interesse speciale dell'organizzazione |

---

### Add-ons

| Collezione | Descrizione |
|---|---|
| **addons** | Estensioni e componenti aggiuntivi del sistema |
| **addons_private_keys** | Chiavi private crittografate per addons |

---

### Timbri (Stamp/Presenze)

| Collezione | Descrizione |
|---|---|
| **stamp** | Registro dei timbri/presenze |
| **stamp_users** | Tracciamento timbri per utente |
| **stamp_secret** | Dati sensibili per autenticazione timbri |

---

### Pagamenti

| Collezione | Descrizione |
|---|---|
| **payments** | Transazioni di pagamento |

#### Campi principali di **payments**

| Campo | Tipo | Descrizione |
|---|---|---|
| id | text | ID autogenerato |
| user | relation | Utente che effettua pagamento |
| description | text | Descrizione pagamento |
| stripe_code | text | Codice Stripe per tracciamento |
| status | select | Stato: pending, completed, failed |
| amount | number | Importo in centesimi |
| link | text | Link pagamento esterno |
| created | autodate | Timestamp creazione |
| updated | autodate | Timestamp aggiornamento |

---

### Boutique

| Collezione | Descrizione |
|---|---|
| **boutique** | Prodotti disponibili nel negozio online |
| **boutique_orders** | Ordini effettuati dai clienti |

---

### Documenti

| Collezione | Descrizione |
|---|---|
| **documents** | Documenti, verbali, delibere dell'organizzazione |
| **documents_elaborated** | Elaborazioni e sintesi dei documenti |

#### Campi principali di **documents**

| Campo | Tipo | Descrizione |
|---|---|---|
| id | text | ID autogenerato |
| uid | text | ID univoco unico |
| name | text | Nome documento |
| description | text | Descrizione |
| file | file | File allegato |
| uploaded_by | relation | Utente che carica |
| published | date | Data pubblicazione |
| category | select | Categoria: bilanci, elezioni, eventi_progetti, materiale_comunicazione, modulistica_contratti, news_pubblicazioni, normativa_interna, verbali_delibere, tesoreria_contabilita |
| elaborated | relation | Collegamento a elaborazione |
| hidden | bool | Documento nascosto |
| created | autodate | Timestamp creazione |
| updated | autodate | Timestamp aggiornamento |

---

### Contenuti e Configurazioni

| Collezione | Descrizione |
|---|---|
| **chart** | Dati per grafici e statistiche |
| **configs** | Configurazioni globali dell'applicazione |

---

### Applicazioni Esterne

| Collezione | Descrizione |
|---|---|
| **ex_apps** | Applicazioni esterne integrate |
| **ex_keys** | Chiavi API e credenziali per app esterne |
| **ex_granted_permissions** | Permessi concessi alle app esterne |

---

### Calendario

| Collezione | Descrizione |
|---|---|
| **calendar_link** | Link calendari personali crittografati |

---

### Notifiche

| Collezione | Descrizione |
|---|---|
| **user_notifications** | Notifiche per singolo utente |
| **tickets** | Sistema di supporto/ticket |

---

## Viste (Views)

Le viste sono query SQL pre-calcolate che aggregano o filtrano dati da collezioni base:

| Vista | Descrizione |
|---|---|
| **view_can_user_create_event** | Identifica quali utenti possono creare eventi (hanno permission "events") |
| **view_chart_daily_users** | Statistiche utenti giornaliere per grafici |
| **view_chart_weekly_users** | Statistiche utenti settimanali |
| **view_chart_monthly_users** | Statistiche utenti mensili |
| **view_chart_state_stats_total** | Statistiche totali per regione |
| **view_chart_state_stats_yearly** | Statistiche regionali annuali |
| **view_owner_of_event** | Identifica proprietari di eventi |
| **view_stats_events** | Statistiche aggregati eventi |
| **view_users_birthday** | Utenti con compleanni prossimi |
| **view_users_hash** | Hash utenti per verifiche rapide |
| **view_users_summary** | Riepilogo dati utenti principali |
| **users_notifications_region** | Calcola regione per spedire notifiche |
| **zitadel_extractor** | Estrazione dati da Zitadel (SSO) |

---

## Migrazioni

### Struttura delle Migrazioni

```
migrations/
├── init.go                           # Initializer package
├── baseline_schema.json              # Schema completo in JSON
└── 1735689600_baseline_schema.go     # Migration che importa baseline
```

### Come funzionano

1. **Registrazione**: Ogni file Go in `migrations/` registra una funzione con `m.Register()`
2. **Baseline**: La migrazione `1735689600_baseline_schema.go` importa `baseline_schema.json` tramite `app.ImportCollectionsByMarshaledJSON()`
3. **Auto-migrate**: All'avvio con `go run`, PocketBase:
   - Carica tutte le migrazioni registrate in ordine (per timestamp)
   - Esegue ogni migrazione che non è ancora stata applicata
   - Traccia lo stato nel database interno
   - Applica schema completo automaticamente

### Baseline Schema

Il file `baseline_schema.json` contiene la definizione completa di tutte le 35 collezioni e 13 viste in formato JSON strutturato. Include:

- **Definizioni collezioni**: Tipo (auth/base), fields, indexes, regole di accesso
- **Campi**: Nome, tipo, vincoli, valori enum
- **Indici**: Per performance e unicità
- **Regole di accesso**: listRule, viewRule, createRule, updateRule, deleteRule basate su permissions e relazioni

### Esecuzione

Per applicare le migrazioni:

```bash
go run main.go
```

Il sistema automigrate è built-in in PocketBase e non richiede comandi extra. Tutte le migrazioni pendenti verranno applicate automaticamente al boot.

---

## Tipi di Dati Supportati

- **text**: Stringhe di testo
- **email**: Email con validazione
- **password**: Password crittografata (solo in collezioni auth)
- **number**: Numeri interi o decimali
- **bool**: Valori booleani (true/false)
- **date**: Date (formato YYYY-MM-DD)
- **autodate**: Data autogenerata (created/updated)
- **file**: File upload con storage
- **json**: Dati JSON strutturati
- **url**: URL con validazione
- **relation**: Relazione a altre collezioni
- **select**: Valori enum predefiniti
