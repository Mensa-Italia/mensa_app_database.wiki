# Authentication e Authorization

## Introduzione

Il sistema di autenticazione e autorizzazione di mensa_online implementa un stack multi-livello e diversificato per supportare diverse modalità di accesso:

1. **PocketBase Built-in Authentication**: autenticazione nativa per utenti finali con bearer token
2. **Zitadel OIDC**: provider di identità esterno per client MCP (Model Context Protocol)
3. **API Keys per App Esterne**: chiavi API dedicate per integrazioni di terze parti
4. **Firma Crittografica di Payload**: RSA-based signing per verificare l'integrità dei dati scambiati con addon e app esterne

Questo approccio consente sia l'autenticazione diretta degli utenti che l'integrazione sicura con servizi esterni.

---

## 1. Autenticazione Primaria Utente

### Flusso di Login: `/api/cs/auth-with-area`

L'endpoint `/api/cs/auth-with-area` gestisce l'autenticazione primaria attraverso Area32 (sistema di membership) con fallback su password locale.

#### Processo di Autenticazione

```mermaid
sequenceDiagram
    participant User
    participant Client
    participant API as /api/cs/auth-with-area
    participant Area32
    participant PocketBase
    participant Zitadel

    User->>Client: Immette email e password
    Client->>API: POST email, password
    API->>Area32: DoLoginAndRetrieveMain(email, password)
    
    alt Area32 disponibile
        Area32-->>API: UserData + ID
        API->>PocketBase: Cerca utente per ID Area32
        alt Utente esiste
            API->>PocketBase: Aggiorna dati (name, membership, powers)
            PocketBase-->>API: Utente aggiornato
        else Utente nuovo
            API->>PocketBase: Crea nuovo utente
            PocketBase-->>API: Utente creato + bearer token
        end
        API->>Zitadel: SetUserPassword() async
        API-->>Client: RecordAuthResponse (bearer token)
    else Area32 non disponibile
        API->>PocketBase: Fallback - Valida password locale
        alt Password corretta
            PocketBase-->>API: Utente trovato
            API-->>Client: RecordAuthResponse (bearer token)
        else Password errata
            API-->>Client: 503 Service Unavailable
        end
    end
```

#### Dettagli Implementazione

**File**: `/main/api/cs/auth_with_area_handler.go`

1. **Credenziali Area32**: L'API Area32 autentica l'utente e recupera i dati principali
2. **Gestione Utente Nuovo**: Se non esiste un record utente:
   - Crea nuovo record nella collezione `users` con ID Area32
   - Popola email, nome, stato membership, data scadenza
   - Scarica avatar da Area32 (se disponibile)
   - Genera username unico automaticamente

3. **Gestione Utente Esistente**: Se il record esiste:
   - Aggiorna email, nome, dati membership
   - Sincronizza permessi basati su ruoli Area32 (`testmakers`, `events`)
   - Conserva password locale per fallback

4. **Permessi e Powers**: Gestiti tramite il campo `powers` dell'utente:
   - `testmakers`: per utenti che creano test
   - `events`: per gestori di eventi (da lista segretari)

5. **Fallback Locale**: Se Area32 non è raggiungibile:
   - Valida le credenziali contro il database locale
   - Permette agli utenti di accedere con password salvate in PocketBase

#### Collezione `users`

| Campo | Tipo | Descrizione |
|-------|------|-------------|
| `id` | string (PK) | ID univoco da Area32 |
| `email` | string (unique) | Email utente |
| `username` | string (unique) | Username generato automaticamente |
| `password` | string | Password hashata (PocketBase default) |
| `name` | string | Nome completo da Area32 |
| `avatar` | file | Avatar utente |
| `verified` | boolean | Email verificata |
| `powers` | array[string] | Lista di permessi (`testmakers`, `events`, etc.) |
| `expire_membership` | datetime | Data scadenza membership |
| `is_membership_active` | boolean | Stato attivo della membership |
| `addons` | array[string] | Lista di addon a cui l'utente ha accesso |

#### Bearer Token

Al login riuscito, l'API restituisce un **Bearer token PocketBase** che contiene:
- Subject (sub): ID utente
- Issued at (iat): timestamp di emissione
- Expiration (exp): TTL configurabile

Questo token viene utilizzato per autenticare le richieste successive alle API protette.

---

## 2. Zitadel OIDC

### Quando è Usato

Zitadel è il provider di identità OpenID Connect utilizzato per:
- **MCP Server**: autenticazione di client MCP (come Claude Web)
- **Sync Periodico**: sincronizzazione degli utenti e metadata tra sistemi
- **Gestione Identità Centralizzata**: profili utente, metadati, password

### Configurazione Ambiente

| Variabile | Descrizione |
|-----------|-------------|
| `ZITADEL_HOST` | URL del server Zitadel (es. `https://auth.mensa.it`) |
| `ZITADEL_PAT` | Personal Access Token per API Zitadel |
| `ZITADEL_ORGANIZATION_ID` | ID dell'organizzazione in Zitadel |
| `MCP_CLIENT_ID` | Client ID per validazione token MCP (opzionale) |

### Inicializzazione Client

**File**: `/tools/zauth/init.go`

```go
var apiClient *client.Client
var ctx = client.BearerTokenCtx(context.Background(), env.GetZitadelPAT())

func init() {
    domain := env.GetZitadelHost()
    authOption := client.PAT(env.GetZitadelPAT())
    apiClient, err = client.New(ctx, zitadel.New(domain), client.WithAuth(authOption))
}
```

Il client viene inizializzato una sola volta al startup con autenticazione PAT (Personal Access Token).

### Operazioni Principali

#### UserExists(aliasMail string)
Verifica se un utente esiste cercando per username (email alias).

#### FindUserByMembershipID(membershipID string)
Recupera un utente dal metadata della membership ID, utilizzato per collegare utenti PocketBase a Zitadel.

#### CreateUser(name, aliasMail, originalMail, rawMetadata)
Crea un nuovo utente in Zitadel:
- Analizza il nome completo per estrarre nome/cognome
- Rileva il genere dal nome
- Imposta locale come `it` (italiano)
- Salva metadata personalizzati

#### UpdateUser(userID, name, aliasMail, originalMail, rawMetadata)
Aggiorna profilo e metadata di un utente esistente.

#### SetUserPassword(membershipID, password)
Imposta la password in Zitadel per un utente identificato dal membership ID.

---

## 3. MCP OAuth Flow

### Scope di Applicazione

Il flusso OAuth su Zitadel serve a:
- Autenticare client MCP (es. Claude Web, altri client Model Context Protocol)
- Validare bearer token JWT emessi da Zitadel
- Consentire al server MCP di verificare l'identità dei richiedenti

### Well-Known Endpoints

**File**: `/mcp/wellknown.go`

#### `GET /.well-known/oauth-protected-resource` (RFC 9728)

Restituisce metadati sulla risorsa protetta e indirizza i client verso l'authorization server:

```json
{
  "resource": "https://svc.mensa.it/mcp",
  "authorization_servers": ["https://auth.mensa.it"],
  "bearer_methods_supported": ["header"]
}
```

Questo endpoint è interrogato dai client MCP (es. Claude Web) per scoprire dove autenticarsi.

#### `GET /.well-known/oauth-authorization-server` (RFC 8414)

Restituisce i dettagli dell'OIDC authorization server (Zitadel):

```json
{
  "issuer": "https://auth.mensa.it",
  "authorization_endpoint": "https://auth.mensa.it/oauth/v2/authorize",
  "token_endpoint": "https://auth.mensa.it/oauth/v2/token",
  "jwks_uri": "https://auth.mensa.it/oauth/v2/keys",
  "scopes_supported": ["openid", "profile", "email", "offline_access"],
  "response_types_supported": ["code"],
  "code_challenge_methods_supported": ["S256"],
  "token_endpoint_auth_methods_supported": ["none", "client_secret_post", "client_secret_basic"]
}
```

#### `GET /authorize`

Fallback redirect verso Zitadel per client che non scoprono `/.well-known/oauth-authorization-server`:

```mermaid
sequenceDiagram
    participant Client as Client MCP
    participant API as /authorize
    participant Zitadel

    Client->>API: GET /authorize?client_id=...&scope=...&redirect_uri=...
    API->>Zitadel: 302 redirect con stessi parametri
    Zitadel-->>Client: Login page
    Client->>Zitadel: Credenziali
    Zitadel-->>Client: Authorization code
    Client->>Zitadel: Code exchange per token
    Zitadel-->>Client: Bearer token JWT
```

### Validazione Token MCP

**File**: `/mcp/auth.go`

#### newAuthMiddleware(next http.Handler)

Middleware che valida i bearer token JWT:

1. **Estrazione Token**: Legge l'header `Authorization: Bearer <token>`
2. **JWKS Refresh**: Scarica le chiavi pubbliche da `https://auth.mensa.it/oauth/v2/keys`
   - Refresh proattivo ogni ora
   - Refresh on-demand se viene visto un `kid` sconosciuto (throttled a 5 min)
3. **Validazione JWT**:
   - Verifica firma RSA
   - Valida issuer (`https://auth.mensa.it`)
   - Valida scadenza
   - Controlla algoritmi: `RS256, RS384, RS512, ES256, ES384, ES512, EdDSA`
4. **Client ID Check**: Se `MCP_CLIENT_ID` è configurato, verifica che il token abbia:
   - Il client ID nell'array `aud`, oppure
   - Il client ID nel claim `azp` (authorized party)

#### Claims Estratti

```go
type Claims struct {
    jwt.RegisteredClaims
    AuthorizedParty string `json:"azp"` // client ID che ha richiesto il token
}
```

#### Errore di Autenticazione

Se la validazione fallisce, l'API risponde con:

```
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer resource_metadata="https://host/.well-known/oauth-protected-resource"
```

L'header `WWW-Authenticate` punta al well-known endpoint, permettendo ai client di auto-scoprire l'authorization server.

---

## 4. Applicazioni Esterne

### Architettura

Le app esterne (addon, integrazioni di terze parti) accedono a mensa_online tramite un sistema di:
- **API Keys**: token di accesso dedicati
- **Permessi Granulari**: controllati per utente e per app
- **Conferma Utente**: flow per richiedere autorizzazioni

### Collezioni Database

#### `ex_apps`
Registrazione delle applicazioni esterne autorizzate.

| Campo | Tipo | Descrizione |
|-------|------|-------------|
| `id` | string (PK) | ID univoco dell'app |
| `name` | string | Nome dell'app |
| `description` | string | Descrizione |
| `webhook_url` | string | URL per notifiche |

#### `ex_keys`
Chiavi API generate per le app esterne.

| Campo | Tipo | Descrizione |
|-------|------|-------------|
| `id` | string (PK) | ID univoco della chiave |
| `key` | string (unique) | Chiave API hashata con SHA256 |
| `ex_app` | string (FK) | Riferimento a `ex_apps` |
| `permissions` | array[string] | Permessi associati alla chiave |

**Formato chiave**: `sk_<sha256(uuid)>`

#### `ex_granted_permissions`
Permessi concessi per utente e app.

| Campo | Tipo | Descrizione |
|-------|------|-------------|
| `id` | string (PK) | ID univoco |
| `user` | string (FK) | Riferimento a `users` |
| `ex_app` | string (FK) | Riferimento a `ex_apps` |
| `permissions` | array[string] | Permessi concessi |

### Flusso Autorizzazione App Esterna

```mermaid
sequenceDiagram
    participant ExtApp as App Esterna
    participant API as API mensa_online
    participant PB as PocketBase
    participant User as Utente

    ExtApp->>API: POST /api/cs/exapp/request<br/>(member_id, email, callme_url)
    API->>API: Valida API key
    API->>PB: Trova utente per ID
    API->>User: Push notification<br/>"App richiede accesso"
    User-->>API: Approva richiesta
    API->>PB: Crea record in ex_granted_permissions
    ExtApp->>API: POST /api/cs/exapp/valid<br/>(member_id)
    API->>API: Valida API key + permessi
    API->>PB: Verifica se user ha permessi per ex_app
    API->>PB: Verifica membership attiva e non scaduta
    API-->>ExtApp: 200 OK con dati utente
```

### Endpoints

#### `POST /api/cs/exapp/request`
**File**: `/main/api/cs/exapp/require_access.go`

App esterna richiede conferma da un utente.

**Parametri**:
- `member_id`: ID utente
- `email`: Email utente (validazione)
- `callme_url`: URL di callback

**Validazione**:
- API key nell'header `Authorization` (permesso `CHECK_USER_EXISTENCE`)
- Email deve corrispondere al record utente

**Risultato**: Push notification all'utente per confermare.

#### `POST /api/cs/exapp/valid`
**File**: `/main/api/cs/exapp/check_validity.go`

App esterna verifica se un utente ha permessi validi.

**Parametri**:
- `member_id`: ID utente

**Validazione**:
- API key nell'header `Authorization` (permesso `CHECK_USER_EXISTENCE`)
- Record in `ex_granted_permissions` esiste
- Utente ha permesso `CHECK_USER_EXISTENCE`
- Membership attiva
- Membership non scaduta

**Risposta** (se valido):
```json
{
  "username": "utente_mensa",
  "name": "Nome Cognome",
  "is_membership_active": true
}
```

#### `POST /api/cs/exapp/store-user-ticket`
**File**: `/main/api/cs/exapp/store_user_purchase.go`

App esterna registra biglietti/acquisti associati a un utente.

**Parametri**:
- `attendee_user_id`, `attendee_user_email`, `attendee_user_fullname`: Dati attendee
- `unique_id`: ID univoco del biglietto
- `name`: Nome evento/biglietto
- `link`: Link al biglietto
- `qr`: Codice QR
- `description`: Descrizione
- `start_date`, `end_date`: Date evento
- `event_id`: Riferimento evento (opzionale)

**Validazione**:
- API key (permesso `PUSH_PAYMENTS_DATA`)
- User reconciliation (abbinamento utente per ID, email, nome)

**Azione**:
- Crea/aggiorna record nella collezione `tickets`
- Invia push notification all'utente

#### `POST /api/cs/exapp/delete-user-ticket`
**File**: `/main/api/cs/exapp/store_user_purchase.go`

Elimina un biglietto registrato.

**Parametri**:
- `unique_id`: ID del biglietto

**Validazione**:
- API key (permesso `PUSH_PAYMENTS_DATA`)

### Validazione API Key

**File**: `/main/hooks/check_key.go`

```go
func CheckKey(app core.App, key, requiredPerm string) bool
```

Valida una API key e verifica se ha un permesso specifico:

1. Rimuove prefisso `Bearer ` se presente
2. Cerca in `ex_keys` per chiave esatta
3. Verifica che il record contenga il permesso richiesto

### Generazione Chiave API

**Hook**: `OnKeyCreated`

```go
func OnKeyCreated(e *core.RecordEvent) error {
    uuidUnique := uuid.New().String()
    e.Record.Set("key", "sk_" + Sha256Hash(uuidUnique))
    return e.Next()
}
```

Quando un nuovo record viene inserito in `ex_keys`:
1. Genera un UUID casuale
2. Calcola SHA256 dell'UUID
3. Salva come `sk_<hash>` nel database

La chiave originale non è mai memorizzata, solo il suo hash.

---

## 5. Firma Crittografica di Payload

### Caso d'Uso

La firma crittografica protegge l'integrità dei dati scambiati tra mensa_online e addon/app esterne. Utilizza RSA-2048 per:
- Firmare payload JWT-like contenenti dati utente
- Verificare che il payload non sia stato modificato in transito
- Validare che il payload provenga effettivamente da mensa_online

### Flusso di Firma

```mermaid
sequenceDiagram
    participant Client as App/Addon Esterna
    participant API as GET /api/cs/sign-payload/{addon}
    participant PB as PocketBase
    participant Addon as Addon

    Client->>API: GET /api/cs/sign-payload/{addon_id}<br/>con bearer token utente
    API->>API: Valida autenticazione
    API->>PB: Recupera dati utente
    API->>API: Costruisci payload JSON
    API->>API: Encode payload in Base64
    API->>PB: Recupera private_key da addons_private_keys
    API->>API: Firma Base64 con RSA (PKCS#1 v1.5)
    API-->>Client: { payload, signature }
    Client->>Addon: Invia payload e signature
    Addon->>API: POST /api/cs/verify-signature/{addon}
    API->>API: Decode Base64 payload
    API->>API: Valida firma con public_key
    API->>API: Verifica expires_at
    API->>API: Verifica addon_id nel payload
    API-->>Addon: 200 OK oppure errore
```

### Endpoint: Sign Payload

**File**: `/main/api/cs/sign_payload/addon.go`

`GET /api/cs/sign-payload/{addon}`

**Autenticazione**: Bearer token utente

**Payload costruito**:
```json
{
  "id": "user_id",
  "email": "user@example.com",
  "name": "User Name",
  "avatar": "https://svc.mensa.it/api/files/_pb_users_auth_/...",
  "powers": ["testmakers"],
  "expire_membership": "2024-12-31T23:59:59Z",
  "addon_id": "addon_uuid",
  "signed_at": "2024-01-01T12:00:00Z",
  "expires_at": "2024-01-01T12:05:00Z"
}
```

**Encoding**:
1. Serializza in JSON
2. Encode in Base64 (senza padding, URL-safe: RFC 4648)
3. Firma il Base64 con RSA PKCS#1 v1.5
4. Signature in Base64 (URL-safe)

**Risposta**:
```json
{
  "payload": "eyJpZCI6IjEyMzQ1Ni...",
  "signature": "dGhpcyBpcyBhIHNpZ25lZCBtZXNzYWdl..."
}
```

**TTL**: 5 minuti (da `signed_at` a `expires_at`)

### Endpoint: Verify Signature

**File**: `/main/api/cs/verify_signature/addon.go`

`POST /api/cs/verify-signature/{addon}`

**Parametri POST**:
- `payload`: Base64-encoded JSON
- `signature`: Base64-encoded signature

**Procedura di Validazione**:
1. Recupera public_key dal record addon
2. Decodifica signature da Base64
3. Verifica firma RSA PKCS#1 v1.5
4. Decodifica payload da Base64 a JSON
5. Valida JSON
6. Valida che `expires_at` > now
7. Valida che `addon_id` nel payload corrisponde all'addon richiesto

**Risposta**:
- `200 OK`: Firma valida
- `400 Bad Request`: Firma non valida, payload non valido, scaduto

### Collezioni Database

#### `addons`
Registrazione degli addon.

| Campo | Tipo | Descrizione |
|-------|------|-------------|
| `id` | string (PK) | ID univoco addon |
| `name` | string | Nome addon |
| `public_key` | string | Chiave pubblica RSA |

#### `addons_private_keys`
Chiavi private per firmare payload (segregate).

| Campo | Tipo | Descrizione |
|-------|------|-------------|
| `id` | string (PK) | ID univoco |
| `addon` | string (FK) | Riferimento a `addons` |
| `private_key` | string | Chiave privata RSA (4096 bit) |

### Generazione Chiavi RSA

**File**: `/tools/signatures/init.go`

Hook `GeneratePublicPrivateKeys`:

```go
func GeneratePublicPrivateKeys(e *core.RecordEvent) error {
    keyPub, keyPriv := signatures.GenerateKeyPairs()
    e.Record.Set("public_key", keyPub)
    e.App.Save(e.Record)
    
    // Salva private_key in collezione segregata
    record := core.NewRecord(collection)
    record.Set("private_key", keyPriv)
    record.Set("addon", e.Record.Id)
    e.App.Save(record)
}
```

Quando un nuovo addon viene creato:
1. Genera coppia RSA-4096
2. Salva public_key nel record addon
3. Salva private_key in `addons_private_keys` (segregata per sicurezza)

### Funzioni di Firma

**File**: `/tools/signatures/init.go`

```go
func SignData(data []byte, privateKey string) (string, error)
```
Firma dati con chiave privata RSA, ritorna signature in Base64 (URL-safe).

```go
func ValidateSignature(payload, signature, publicKey string) bool
```
Valida che signature corrisponda al payload usando la public key.

---

## 6. Ruoli e Autorizzazioni

### Powers (Permessi Utente)

Il campo `powers` nella collezione `users` è un array di stringhe che definisce i ruoli utente:

| Power | Descrizione |
|-------|-------------|
| `testmakers` | Utente può creare e modificare test |
| `events` | Utente può gestire eventi |

### Sincronizzazione da Area32

I powers vengono sincronizzati da Area32 in due modi:

#### 1. Al Login (`auth-with-area`)
Durante l'autenticazione, i powers vengono aggiornati:
- Se Area32 dice che è un testmaker, aggiungi `testmakers`
- Se non è più un testmaker, rimuovi `testmakers`
- Verifica lista segretari per aggiungere/rimuovere `events`

#### 2. Via Cron Job (Periodico)
Un job periodico sincronizza tutti gli utenti da Area32 per mantenere i powers attuali.

#### 3. Force Endpoint (On-Demand)
Un endpoint admin forza la risincronizzazione immediata per un utente specifico.

### Admin UI

PocketBase fornisce un'admin UI su `/_/` dove:
- Admin può visualizzare/editare collezioni
- Può modificare manualmente il campo `powers`
- Può gestire permessi per addon/app esterne

---

## 7. Hashing Password

### PocketBase Default

PocketBase utilizza il suo algoritmo di hashing nativo per le password nel campo `password` della collezione `users`. Le password sono:
- Hashate con algoritmo sicuro (bcrypt-equivalente)
- Mai memorizzate in chiaro
- Validate tramite `record.ValidatePassword(password)`

### Zitadel Password Hash

Quando un utente esegue il login tramite Area32, la password viene anche sincronizzata in Zitadel tramite `zauth.SetUserPassword()`:

```go
func SetUserPassword(membershipID string, password string)
```

Zitadel memorizza la password nel suo sistema con il proprio hashing interno.

### Password Derivation per Addon

Per addon che necessitano di derivazione password:

```
namespace: "PASSWORD_UUID + PASSWORD_SALT"
version: v5
```

Viene utilizzato PBKDF2 v5 per derivare chiavi criptografiche da password con namespace specifico.

---

## 8. Considerazioni di Sicurezza

### Webhook Signatures (Stripe, Printful)

Quando mensa_online riceve webhook da servizi esterni (Stripe per pagamenti, Printful per fulfillment):

1. **Validazione Signature**: Verifica che la richiesta provenga davvero dal servizio
2. **Timestamp**: Controlla che il webhook non sia un replay attack
3. **Replay Protection**: Ignora webhook con timestamp troppo vecchio

Implementare sempre la validazione della firma webhook come indicato dalla documentazione del provider.

### gitleaks CI Check

La CI pipeline esegue `gitleaks` per prevenire che secrets (API keys, token, password) vengano committati:

- Token Stripe
- API key Zitadel
- Private keys RSA
- Bearer token

Configurare `.gitleaksignore` se necessario per false positive.

### HTTPS Enforcement

Tutte le operazioni di autenticazione e firma devono usare HTTPS:
- Bearer token in chiaro su HTTP sono un rischio
- URL di redirect OAuth devono matchare HTTPS
- Webhook in entrata devono essere HTTPS

### Rate Limiting

Implementare rate limiting su:
- `/api/cs/auth-with-area`: Previene brute force
- `/api/cs/exapp/valid`: Valida limiti per app esterna
- `/.well-known/*`: Limita enumerazione endpoint

### Token Expiration

- **Bearer Token PocketBase**: Configurare TTL appropriato (default: 15 minuti)
- **JWT Zitadel**: Validare `exp` claim
- **Signed Payload**: TTL fisso di 5 minuti

### Segregazione Chiavi Private

- Private key addon salve in collezione segregata `addons_private_keys`
- Accesso limitato via hook di sicurezza
- Non esporre mai private key negli API response

### Audit Logging

Implementare logging per:
- Login falliti (troppe tentativi = potenziale attacco)
- Cambio di permessi
- Accesso da app esterna
- Signature verification fallimenti

---

## 9. Flussi Completi

### Login Utente Standard

```
1. POST /api/cs/auth-with-area (email, password)
2. API valida credenziali Area32
3. Se Area32 OK: crea/aggiorna utente PocketBase
4. Sincronizza powers da Area32
5. Risposta: Bearer token PocketBase
6. Client: Usa Bearer token per API subsequent
```

### Integrazione App Esterna

```
1. Admin: Crea record in ex_apps
2. Admin: Crea chiave in ex_keys con permessi
3. App esterna: POST /api/cs/exapp/request con API key
4. User: Riceve push notification, approva
5. Admin/Sistema: Crea record in ex_granted_permissions
6. App esterna: POST /api/cs/exapp/valid per validare user
7. API: Verifica API key + user permissions
8. App esterna: Usa dati (username, name) per accesso
```

### MCP Client Authorization

```
1. Client: GET /.well-known/oauth-protected-resource
2. API: Ritorna authorization_servers=[Zitadel]
3. Client: Scopre authorization_endpoint da Zitadel
4. Client: Inizia OAuth flow (authorization code)
5. Client: Ottiene Bearer token JWT da Zitadel
6. Client: POST /mcp con Bearer token
7. Middleware: Valida JWT (firma, issuer, exp)
8. API: Estrae claims, serve risorsa protetta
```

### Firma Payload Ad Addon

```
1. Addon client: GET /api/cs/sign-payload/{addon_id}
   (with user bearer token)
2. API: Valida autenticazione utente
3. API: Costruisci payload con dati utente
4. API: Firma payload con private_key addon
5. API: Ritorna (payload, signature) in Base64
6. Addon client: Invia al proprio backend
7. Backend addon: POST /api/cs/verify-signature/{addon_id}
8. API: Valida firma + scadenza + addon_id
9. API: Ritorna OK se valido
```

---

## 10. Troubleshooting

### Errori Comuni

| Errore | Causa | Soluzione |
|--------|-------|----------|
| `503 Service Unavailable` su login | Area32 non raggiungibile | Verifica connettività Area32, usa fallback password |
| `401 Unauthorized` su /mcp | Token non valido | Verifica token non scaduto, issuer corretto |
| `400 NOK` su /exapp/valid | User non ha permessi | Verifica record in `ex_granted_permissions` |
| `400 Bad Request` su verify-signature | Firma non valida | Verifica che signature sia quella corretta, payload non modificato |

### Debug MCP Auth

Aggiungere logging per:
- Token estratto da Authorization header
- Claims estratti dal JWT
- Issuer validato
- Client ID check
- Algoritmo firma

### Debug Firma Payload

Aggiungere logging per:
- Base64 encoding payload
- RSA signature process
- Public key retrieved
- Signature verification step
- TTL validation

---

## Riferimenti

- **PocketBase**: https://pocketbase.io/docs/
- **Zitadel OIDC**: https://zitadel.com/docs/
- **RFC 9728** (OAuth Protected Resource): https://datatracker.ietf.org/doc/html/rfc9728
- **RFC 8414** (OAuth Authorization Server Metadata): https://datatracker.ietf.org/doc/html/rfc8414
- **JWT**: https://tools.ietf.org/html/rfc7519
- **RSA PKCS#1**: https://datatracker.ietf.org/doc/html/rfc8017
