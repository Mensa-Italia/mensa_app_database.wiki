# API Reference

Questo documento fornisce un riferimento completo delle API pubbliche del progetto **mensa_online**.

## Autenticazione

### Schema di Autenticazione

Il progetto utilizza due schemi principali di autenticazione:

1. **Bearer Token PocketBase**: Token generati da PocketBase per accesso agli endpoint `/api/**`. Vengono forniti durante l'autenticazione utente e devono essere inclusi nell'header `Authorization: Bearer <token>`.

2. **Zitadel OIDC**: Utilizzato per l'endpoint `/mcp` (Model Context Protocol). L'autorizzazione avviene tramite OAuth 2.0 / OpenID Connect con il provider Zitadel.

3. **API Keys Personalizzate**: Alcuni endpoint consentono l'uso di chiavi API personalizzate (ad es. `authKey`) per operazioni specifiche come il recupero di dati hashed di membri.

### Endpoint Well-Known (OAuth 2.0 / OIDC)

Per il flusso OAuth/OIDC, sono disponibili i seguenti endpoint di configurazione:

| Metodo | Endpoint | Descrizione |
|--------|----------|-------------|
| GET | `/.well-known/oauth-protected-resource` | RFC 9728 - Restituisce informazioni sulla risorsa protetta e l'autorizzazione server |
| GET | `/.well-known/oauth-authorization-server` | RFC 8414 - Configurazione OpenID Connect completa |
| GET | `/authorize` | Redirect verso l'endpoint di autorizzazione di Zitadel con parametri query preservati |

**Risposta OAuth Protected Resource:**
```json
{
  "resource": "https://svc.mensa.it/mcp",
  "authorization_servers": ["https://auth.mensa.it"],
  "bearer_methods_supported": ["header"]
}
```

**Risposta OAuth Authorization Server:**
```json
{
  "issuer": "https://auth.mensa.it",
  "authorization_endpoint": "https://auth.mensa.it/oauth/v2/authorize",
  "token_endpoint": "https://auth.mensa.it/oauth/v2/token",
  "jwks_uri": "...",
  "scopes_supported": ["openid", "profile", "email", "offline_access"],
  "response_types_supported": ["code"],
  "code_challenge_methods_supported": ["S256"],
  "token_endpoint_auth_methods_supported": ["none", "client_secret_post", "client_secret_basic"]
}
```

---

## Endpoint Well-Known (App Integration)

| Metodo | Endpoint | Descrizione | Auth |
|--------|----------|-------------|------|
| GET | `/.well-known/apple-app-site-association` | Configurazione per Apple App Site Association | No |
| GET | `/.well-known/assetlinks.json` | Digital Asset Links per Android Deep Linking | No |

---

## Route Speciali Top-Level

### Calendario Utente (iCal)

| Metodo | Endpoint | Descrizione | Parametri | Auth |
|--------|----------|-------------|-----------|------|
| GET | `/ical/{hash}` | Scarica il calendario utente in formato iCalendar | `hash`: hash univoco del calendario dell'utente | No |

**Descrizione**: Genera un file `.ics` contenente gli eventi associati all'utente specifico. L'hash viene generato al momento della creazione dell'account.

### Link Condivisione Eventi

| Metodo | Endpoint | Descrizione | Parametri | Auth |
|--------|----------|-------------|-----------|------|
| GET | `/links/event/{id}` | Pagina di preview social per evento | `id`: ID dell'evento | No |

**Descrizione**: Genera una pagina HTML ottimizzata per social media (Open Graph, Twitter Card) con il titolo, descrizione e immagine dell'evento. Contiene pulsanti per App Store e Google Play. Se visualizzata da desktop, reindirizza al sito web.

### Link Condivisione Timbri

| Metodo | Endpoint | Descrizione | Parametri | Auth |
|--------|----------|-------------|-----------|------|
| GET | `/links/stamp/{id}` | Pagina di preview social per timbro | `id`: ID timbro + codice (formato: `{id}:::{code}`) | No |
| GET | `/links/stamp/{id}?qrcode` | Genera QR Code per il timbro | `id`: ID timbro + codice | No |

**Descrizione**: Simile a `/links/event/{id}`, fornisce una pagina ottimizzata per social media per i timbri. Non ha fallback web. Se il parametro `qrcode` è presente, restituisce un'immagine JPEG con il QR Code.

### Generazione Forzata Timbri

| Metodo | Endpoint | Descrizione | Parametri | Auth |
|--------|----------|-------------|-----------|------|
| GET | `/force-stamp-gen/{id}` | Forza rigenerazione di un timbro | `id`: ID dello stamp | Sì (admin) |

**Nota**: Attualmente disabilitato (restituisce errore 400).

### Static Files

| Metodo | Endpoint | Descrizione | Parametri | Auth |
|--------|----------|-------------|-----------|------|
| GET | `/static/{path...}` | Serve file statici pubblici | `path`: percorso del file | No |

---

## MCP Endpoint

| Metodo | Endpoint | Descrizione | Auth |
|--------|----------|-------------|------|
| Any | `/mcp` | Model Context Protocol - Endpoint universale | Sì (Zitadel OIDC Bearer Token) |

**Descrizione**: Endpoint che implementa il protocollo MCP (Model Context Protocol). Accetta qualsiasi metodo HTTP e richiede autenticazione tramite token Bearer Zitadel.

---

## API - Pagamenti (Stripe)

Tutti gli endpoint sotto `/api/payment` richiedono autenticazione PocketBase Bearer Token eccetto i webhook.

### Gestione Metodi di Pagamento

| Metodo | Endpoint | Descrizione | Parametri | Auth |
|--------|----------|-------------|-----------|------|
| POST | `/api/payment/method` | Crea Setup Intent Stripe per nuovo metodo | (nessuno) | Sì |
| GET | `/api/payment/method` | Recupera i metodi di pagamento dell'utente | (nessuno) | Sì |
| POST | `/api/payment/default` | Imposta il metodo di pagamento predefinito | `payment_method_id` (form) | Sì |
| GET | `/api/payment/customer` | Recupera i dati del cliente Stripe | (nessuno) | Sì |

### Operazioni di Pagamento

| Metodo | Endpoint | Descrizione | Parametri | Auth |
|--------|----------|-------------|-----------|------|
| POST | `/api/payment/donate` | Crea un payment intent per donazione | `amount` (form): importo in centesimi di euro | Sì |
| GET | `/api/payment/{id}` | Recupera details di un payment intent | `id` (path): ID del payment | Sì |
| POST | `/api/payment/boutique` | Crea ordine e payment intent per boutique | `products` (form): JSON array di ID prodotti | Sì |

**Risposta Donate/Boutique**: Oggetto `PaymentIntent` di Stripe contenente lo stato della transazione.

### Ricevute

| Metodo | Endpoint | Descrizione | Parametri | Auth |
|--------|----------|-------------|-----------|------|
| GET | `/api/payment/receipt/{id}` | Ottiene URL ricevuta Stripe | `id` (path): ID del payment | Sì |

**Risposta**:
```json
{
  "url": "https://receipt.stripe.com/..."
}
```

### Webhook Stripe

| Metodo | Endpoint | Descrizione | Parametri | Auth |
|--------|----------|-------------|-----------|------|
| POST | `/api/payment/webhook` | Webhook per eventi Stripe | Stripe-Signature header | No |

**Descrizione**: Riceve notifiche Stripe per gli eventi di pagamento (`payment_intent.*`). Aggiorna lo stato dei pagamenti salvati nel database.

---

## API - Core Services (CS)

Tutti gli endpoint sotto `/api/cs` richiedono autenticazione salvo dove diversamente indicato.

### Autenticazione Area32

| Metodo | Endpoint | Descrizione | Parametri | Auth |
|--------|----------|-------------|-----------|------|
| POST | `/api/cs/auth-with-area` | Autenticazione con credenziali Area32 | `email` (form), `password` (form) | No |

**Descrizione**: Autentica un utente tramite le credenziali del sistema Area32 (piattaforma interna Mensa). Se l'utente non esiste, lo crea automaticamente. Se Area32 non è raggiungibile, fallback su credenziali locali.

### Notifiche Push

| Metodo | Endpoint | Descrizione | Parametri | Auth |
|--------|----------|-------------|-----------|------|
| POST | `/api/cs/send-update-notify` | Invia notifica di aggiornamento app | `email` (form), `password` (form) | No |
| GET | `/api/cs/force-notification` | Forza notifica a utente specifico | (nessuno) | No |

**Nota**: Endpoint per testing/admin. Richiedono accesso locale o autenticazione Area32.

### Aggiornamenti Force

| Metodo | Endpoint | Descrizione | Parametri | Auth |
|--------|----------|-------------|-----------|------|
| GET | `/api/cs/force-update-addons` | Forza aggiornamento degli addon | (nessuno) | Sì |
| GET | `/api/cs/force-update-docs` | Forza recupero documenti da Area32 | (nessuno) | Sì |
| GET | `/api/cs/force-update-state-managers` | Forza aggiornamento permessi state managers | (nessuno) | Sì |

**Descrizione**: Endpoint admin per attivare aggiornamenti asincroni. Eseguono operazioni in background.

### Generazione Card Evento

| Metodo | Endpoint | Descrizione | Parametri | Auth |
|--------|----------|-------------|-----------|------|
| GET | `/api/cs/generate-event-card` | Genera immagine card evento | `title`, `line0`, `line1`, `line2`, `line3`, `line4` (query) | Sì |

**Risposta**: Immagine PNG della card (tipo: `image/png`)

### Dati Membri

| Metodo | Endpoint | Descrizione | Parametri | Auth |
|--------|----------|-------------|-----------|------|
| GET | `/api/cs/members-hashed` | Recupera elenco membri con valori hashed MD5 | `Authorization` header o `authKey` query | API Key (capability: GET_MEMBERS_HASH) |
| GET | `/api/cs/members-snapshots` | Elenca snapshot storici disponibili | `Authorization` header o `authKey` query | API Key (capability: GET_MEMBERS_HASH) |
| GET | `/api/cs/members-snapshots/{key}` | Recupera snapshot specifico con filtri | `key` (path), `hideNotActive`, `hideNowNotActive`, `area` (query) | API Key (capability: GET_MEMBERS_HASH) |

**Descrizione**: 
- `members-hashed`: Restituisce JSON array di oggetti membro con tutti i valori convertiti in hash MD5. Include un campo `salt` per record.
- `members-snapshots`: Restituisce lista di snapshot con timestamp, URL e metadati.
- `members-snapshots/{key}`: Decomprime e filtra uno snapshot specifico. Parametri:
  - `hideNotActive`: Nasconde membri non attivi
  - `hideNowNotActive`: Nasconde membri che non sono attivi nel presente
  - `area`: Filtra per aree (valori comma-separated)

### Firma e Verifica Payload (Addon)

| Metodo | Endpoint | Descrizione | Parametri | Auth |
|--------|----------|-------------|-----------|------|
| GET | `/api/cs/keys/{addon}` | Recupera chiave pubblica di un addon | `addon` (path): ID dell'addon | No |
| GET | `/api/cs/sign-payload/{addon}` | Firma payload utente per addon | `addon` (path): ID dell'addon | Sì (Bearer Token) |
| POST | `/api/cs/verify-signature/{addon}` | Verifica firma payload | `addon` (path), `signature` (form), `payload` (form) | No |

**Risposta sign-payload**:
```json
{
  "payload": "base64-encoded-json",
  "signature": "signature-string"
}
```

**Payload JSON (dopo decoding)**:
```json
{
  "id": "user-id",
  "email": "user@example.com",
  "name": "User Name",
  "avatar": "https://...",
  "powers": ["array", "of", "permissions"],
  "expire_membership": "2024-12-31T23:59:59Z",
  "addon_id": "addon-id",
  "signed_at": "2024-01-01T12:00:00Z",
  "expires_at": "2024-01-01T12:05:00Z"
}
```

**Verifica**: Restituisce "OK" (200) se la firma è valida e il payload non è scaduto.

### App Esterne (ExApp)

| Metodo | Endpoint | Descrizione | Parametri | Auth |
|--------|----------|-------------|-----------|------|
| POST | `/api/cs/exapp/request` | Richiesta di accesso per app esterna | `member_id` (form), `email` (form), `callme_url` (form) | API Key (capability: CHECK_USER_EXISTENCE) |
| POST | `/api/cs/exapp/valid` | Valida accesso utente da app esterna | `member_id` (form) | API Key (capability: CHECK_USER_EXISTENCE) |
| POST | `/api/cs/exapp/store-user-ticket` | Registra acquisto/ticket utente | `attendee_user_id`, `attendee_user_email`, `attendee_user_fullname`, `unique_id`, `name`, `link`, `qr`, `description`, `start_date`, `end_date` (form) | API Key (capability: PUSH_PAYMENTS_DATA) |
| POST | `/api/cs/exapp/delete-user-ticket` | Rimuove un ticket registrato | `unique_id` (form) | API Key (capability: PUSH_PAYMENTS_DATA) |

**Risposta valid**:
```json
{
  "username": "user-username",
  "name": "User Name",
  "is_membership_active": true
}
```

Restituisce "NOK" (400) se l'utente non ha accesso o la membership è scaduta.

### Webhook Printful

| Metodo | Endpoint | Descrizione | Parametri | Auth |
|--------|----------|-------------|-----------|------|
| POST | `/api/cs/webhook/printful` | Webhook per eventi Printful (boutique) | Request body (webhook Printful) | No |

**Descrizione**: Riceve notifiche da Printful per aggiornamenti/sincronizzazioni prodotti boutique.

---

## API - Position

| Metodo | Endpoint | Descrizione | Parametri | Auth |
|--------|----------|-------------|-----------|------|
| GET | `/api/position/state` | Recupera stato/provincia dalla geolocalizzazione | `lat` (query): latitudine, `lon` (query): longitudine | No |

**Risposta**:
```json
{
  "state": "Piemonte"
}
```

**Descrizione**: Dato un punto geografico (latitudine/longitudine), identifica la regione/stato italiano in cui si trova.

---

## Database REST API (PocketBase)

Il progetto utilizza PocketBase come database, che espone automaticamente endpoint REST standard per tutte le collezioni. Questi endpoint non sono documentati qui in dettaglio, ma seguono il pattern:

| Metodo | Endpoint | Descrizione |
|--------|----------|-------------|
| GET | `/api/collections/{collectionName}/records` | Elenca record della collezione |
| GET | `/api/collections/{collectionName}/records/{recordId}` | Recupera un record specifico |
| POST | `/api/collections/{collectionName}/records` | Crea nuovo record |
| PATCH | `/api/collections/{collectionName}/records/{recordId}` | Aggiorna record |
| DELETE | `/api/collections/{collectionName}/records/{recordId}` | Cancella record |

**Nota**: Per ulteriori dettagli consultare la [documentazione ufficiale PocketBase](https://pocketbase.io/docs/api-records/).

Le principali collezioni del progetto includono:
- `users`: Profili utenti
- `events`: Eventi
- `tickets`: Biglietti/Timbri
- `payments`: Pagamenti
- `boutique`: Prodotti boutique
- `boutique_orders`: Ordini boutique
- `members_registry`: Registro membri completo
- `addons`: Applicazioni addon
- `calendar_link`: Link condivisione calendario

---

## Note Comuni

### Errori HTTP

| Codice | Significato |
|--------|-------------|
| 200 | Successo |
| 400 | Richiesta invalida (parametri mancanti/non validi) |
| 401 | Non autorizzato (autenticazione richiesta o token non valido) |
| 404 | Risorsa non trovata |
| 500 | Errore del server |

### Formati Dati

- **Data/Ora**: RFC 3339 (es. `2024-01-01T12:00:00Z`)
- **Importi**: In centesimi di euro (es. 1000 = 10,00 EUR)
- **Coordinate**: Stringhe numeriche in formato decimale (es. `"45.6445"`)

### Limiti Richieste

- **Max body size**: 65 KB per webhook Stripe
- **Timeout**: Standard timeout HTTP di PocketBase
- **Rate limiting**: Non esplicitamente documentato; dipende dalla configurazione PocketBase

---

## Changelog

**Ultima modifica**: Aprile 2026

Questo documento fornisce un riferimento delle API pubbliche e stabili. Le API interne possono essere soggette a modifiche senza preavviso.
