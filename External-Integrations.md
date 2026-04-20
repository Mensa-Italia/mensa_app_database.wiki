# External Integrations

Questa pagina documenta tutte le integrazioni esterne utilizzate dal progetto **mensa_online**. Ogni integrazione è descritta con i dettagli tecnici necessari per la configurazione, il monitoraggio e la manutenzione.

---

## 1. Area32 (HTML Scraper)

**Nome e Scopo:** Source legacy per recupero dati di identità, adesioni, documenti e mailing list.

**Pacchetto Go locale:** `/area32/scraper.go`

**Variabili d'ambiente:**
- `AREA32_INTERNAL_EMAIL`: email di accesso al sistema Area32
- `AREA32_INTERNAL_PASSWORD`: password di accesso al sistema Area32
- `DOCS_UUID`: UUID per generare ID univoci dei documenti (default: `f55bb831-1cbc-4af0-a243-74c974c41c36`)

**Endpoint/chiamate principali:**
- `https://www.cloud32.it/Associazioni/utenti/login` - Login con form data
- `https://www.cloud32.it/Associazioni/utenti/home` - Recupero profilo utente
- `https://www.cloud32.it/Associazioni/utenti/documenti/docs?page={page}` - Documenti (paginati)
- `https://www.cloud32.it/Associazioni/utenti/regsocio` - Registro soci con ricerca
- `https://www.cloud32.it/Associazioni/utenti/regsocio?s_cognome=...&s_nome=...&page={page}` - Ricerca per nome/cognome

**Webhook in entrata:** No

**Punti di uso nel codice:**
- `tools/dbtools/remote_retrieve_documents_from_area32.go` - Recupero periodico documenti
- `tools/dbtools/remote_retrieve_members.go` - Recupero periodico anagrafiche
- `main/api/cs/auth_with_area_handler.go` - Login tramite Area32
- Cron: "Update documents data" (0 6-20 * * *)
- Cron: "Update registry data" (30 0,3,6,9,12,15,18,21 * * *)

**Librerie:** `goquery` (HTML parsing), `resty` (HTTP client)

---

## 2. Zitadel (OIDC Identity Provider)

**Nome e Scopo:** Modern identity provider per autenticazione OAuth, sincronizzazione utenti, gestione profili e metadata.

**Pacchetto Go locale:** `/tools/zauth/init.go`

**Variabili d'ambiente:**
- `ZITADEL_PAT`: Personal Access Token per API (autenticazione service-to-service)
- `ZITADEL_HOST`: URL del dominio Zitadel (es: `https://zitadel.example.com`)
- `ZITADEL_ORGANIZATION_ID`: ID organizzazione in cui creare/aggiornare utenti
- `MCP_CLIENT_ID`: Client ID per OAuth endpoint MCP

**Endpoint/chiamate principali:**
- `UserServiceV2().ListUsers()` - Ricerca utenti per username o metadata
- `UserServiceV2().CreateUser()` - Creazione nuovo utente con profilo e email
- `UserServiceV2().UpdateUser()` - Aggiornamento profilo utente
- `UserServiceV2().SetUserMetadata()` - Aggiornamento metadata (es: `membership_id`, `area32_password_set`)
- OAuth endpoint: `/.well-known/oauth-protected-resource`, `/.well-known/oauth-authorization-server`, `/authorize`

**Webhook in entrata:** No (PAT + sync periodico)

**Punti di uso nel codice:**
- `tools/dbtools/update_zitadel.go` - Sincronizzazione utenti e metadata
- `tools/zauth/` - Create/Update utenti, ricerca per membership_id
- Cron: "Force zitadel sync" (0 3 * * *)
- `main/main.go` - MCP OAuth endpoints per third-party integrations

**Librerie:** `github.com/zitadel/zitadel-go/v3`

**Note:** Metadata chiavi comuni: `membership_id`, `area32_password_set`. Genere rilevato automaticamente via `go-name-detector`.

---

## 3. Stripe (Pagamenti)

**Nome e Scopo:** Elaborazione pagamenti per donazioni e acquisti boutique, gestione metodi di pagamento, Intent e ricevute.

**Pacchetto Go locale:** `/tools/payment/client.go`, `/main/api/payment/`

**Variabili d'ambiente:**
- `STRIPE_SECRET`: Secret API key Stripe
- `STRIPE_WEBHOOK_SIGNATURE`: Signing secret per webhook

**Endpoint/chiamate principali:**
- `Customers.New()` - Creazione customer Stripe
- `Customers.Get()` - Recupero customer
- `Customers.List()` - Ricerca customer
- `PaymentIntents.New()` - Creazione payment intent
- Webhook: `POST /api/payment/webhook` - Ricezione notifiche `payment_intent.*`

**Webhook in entrata:**
- **Endpoint:** `POST /api/payment/webhook`
- **Tipo:** Stripe Events (payment_intent.succeeded, payment_intent.payment_failed, etc.)
- **Autenticazione:** Signature header `Stripe-Signature`
- **Azioni:** Aggiornamento status pagamento nel DB

**Punti di uso nel codice:**
- `main/api/payment/donate.go` - Handler donazioni
- `main/api/payment/create_boutique_payment.go` - Pagamenti boutique
- `main/api/payment/webhookStripe.go` - Webhook handler
- `tools/dbtools/check_user_stripe_account.go` - Cron per controllo account
- Cron: "CheckUserStripeAccount" (0 */6 * * *)

**Librerie:** `github.com/stripe/stripe-go/v81`

**Note:** Pagamenti in EUR, metadata include `user_id`, `created_by: "Mensa Online"`.

---

## 4. Printful (Print-on-Demand E-commerce)

**Nome e Scopo:** Catalogo prodotti, gestione ordini boutique, sincronizzazione con inventory.

**Pacchetto Go locale:** `/printful/` (init.go, webhook.go, handler.go, types.go, product.go)

**Variabili d'ambiente:**
- `PRINTFUL_KEY`: API key Printful
- `PRINTFUL_WEBHOOK_URL`: URL webhook per ricezione notifiche (set al bootstrap)

**Endpoint/chiamate principali:**
- `POST https://api.printful.com/webhooks` - Setup/configurazione webhook
- `DELETE https://api.printful.com/webhooks` - Reset webhook (prima di riconfigurare)

**Webhook in entrata:**
- **Endpoint:** `POST /api/cs/webhook/printful`
- **Tipi:** `product_synced`, `product_updated`, `product_deleted`
- **Azioni:** Sincronizzazione catalogo boutique nel DB

**Punti di uso nel codice:**
- `main/main.go` - Setup e configurazione webhook al bootstrap
- `main/api/cs/webhook/printful_webhook_handler.go` - Handler webhook
- `main/api/cs/load.go` - Route webhook
- Cron: Nessuno (webhook-driven)

**Librerie:** `github.com/go-resty/resty/v2`

**Note:** API base URL: `https://api.printful.com`, token-based auth (Bearer token).

---

## 5. Google Gemini (AI Generativa)

**Nome e Scopo:** Riassunti documenti (LLM con file upload), generazione immagini event card, generazione timbri con IA.

**Pacchetto Go locale:** `/tools/aitools/` (init.go, resume_docs.go, file_converter.go, stamp.go, docs_citation.go), `/tools/aipower/event_image.go`

**Variabili d'ambiente:**
- `GEMINI_KEY`: API key Google Generative AI (Gemini)
- `GEMINI_RESUME_PROMPT`: Prompt personalizzato per riassunto documenti (default: `"PARLI SOLO ITALIANO"`)

**Endpoint/chiamate principali:**
- `models.GenerateContent()` - Gemini 3 Flash Preview per riassunti (con thinking mode)
- `models.GenerateImages()` - Imagen 4.0 per generazione immagini event card e timbri
- File upload API - Upload file per context nei riassunti

**Webhook in entrata:** No

**Punti di uso nel codice:**
- **Riassunti:** `tools/dbtools/retry_missing_documents_resume.go`, `area32/scraper.go` (durante import)
- **Immagini event:** `main/api/cs/generate_event_card.go`
- **Timbri:** Hook su creazione timbri
- Cron: "Retry missing documents resume" (0 3 1 * *)

**Librerie:** `google.golang.org/genai`

**Modelli utilizzati:**
- `gemini-3-flash-preview` - Riassunti e elaborazione testo
- `gemini-2.0-flash` - Prompt generation per immagini
- `models/imagen-4.0-generate-001` - Generazione timbri
- `models/imagen-4.0-generate-preview-06-06` - Generazione background event

**Caratteristiche:**
- Thinking level: High (per riassunti complessi)
- Response format: JSON con schema validato
- File upload per citazioni documenti nei riassunti

---

## 6. Firebase (FCM Push Notifications)

**Nome e Scopo:** Push notification su Android/iOS, delivery notifiche in-app (FCM).

**Pacchetto Go locale:** `/tools/notification/init.go` (placeholder), `/tools/dbtools/push_notification.go`

**Variabili d'ambiente:**
- `FIREBASE_AUTH_KEY`: Service account JSON per Firebase Admin SDK (raw JSON o base64)

**Endpoint/chiamate principali:**
- Firebase Cloud Messaging API (via Admin SDK)
- Invio notifiche multilingua con Tolgee translations

**Webhook in entrata:** No (unidirezionale, push da server)

**Punti di uso nel codice:**
- `tools/dbtools/push_notification.go` - Invio notifiche push con i18n
- `main/api/cs/send_update_notify.go` - Trigger manuale notifiche
- Integrazioni: Usa `tolgee` per titles/bodies multilingua
- Cron: Nessuno (event-driven)

**Librerie:** `firebase.google.com/go/v4/messaging`

---

## 7. Tolgee (Internationalization i18n)

**Nome e Scopo:** Gestione stringhe multilingua, sincronizzazione traduzioni, localizzazione interfaccia.

**Pacchetto Go locale:** `/tolgee/init.go`

**Variabili d'ambiente:**
- `TOLGEE_KEY`: API key Tolgee (se necessario per sincronizzazione)

**Endpoint/chiamate principali:**
- Endpoint `i18n_flat_url` (da config DB) - Fetch traduzioni JSON per lingua (placeholder `{locale}`)
- Caching locale in memoria delle traduzioni

**Webhook in entrata:** No (pull-based, cron-driven)

**Punti di uso nel codice:**
- `main/main.go` - Load al bootstrap
- `tolgee.GetTranslation(key, language, namedArgs)` - Recupero stringhe con parametri named
- `tools/dbtools/push_notification.go` - Traduzioni notifiche push
- Cron: "Reload Tolgee Translations" (1 3 * * *)
- Config DB collection: `configs` chiavi: `languages`, `i18n_flat_url`, `base_language`

**Librerie:** `github.com/go-resty/resty/v2`

**Note:** Fallback a chiave stessa se traduzione non trovata. Supporta parametri con `{key}` replacement.

---

## 8. Zinc Search (Full-Text Search)

**Nome e Scopo:** Indicizzazione documenti, ricerca full-text, query elasticsearch-compatible.

**Pacchetto Go locale:** `/tools/zincsearch/init.go`

**Variabili d'ambiente:**
- `ZINC_USERNAME`: Username autenticazione HTTP Basic
- `ZINC_PASSWORD`: Password autenticazione HTTP Basic

**Endpoint/chiamate principali:**
- `PUT https://search.svc.mensa.it/api/documents/_doc/{id}` - Upload/update documento indicizzato

**Webhook in entrata:** No

**Punti di uso nel codice:**
- `tools/zincsearch/init.go` - Upload singoli file
- Cron: "Upload file to zinc" (0 0,3 * * *)
- Indicizzazione: `id`, `title`, `content` (resume IA se disponibile)

**Librerie:** HTTP client standard

**Documento schema:**
```json
{
  "id": "document_id",
  "title": "Document Title",
  "content": "Full text or IA resume"
}
```

---

## 9. AWS S3 (File Storage)

**Nome e Scopo:** Storage file in cloud, hosting documenti, presigned URL per download sicuro.

**Pacchetto Go locale:** `/tools/cdnfiles/s3FileProvider.go`, `/tools/cdnfiles/get_file.go`

**Variabili d'ambiente:** (Configurate via PocketBase Admin UI)
- `S3_BUCKET`: Nome bucket S3
- `S3_REGION`: AWS region (es: `eu-west-1`)
- `S3_ENDPOINT`: Endpoint S3 (AWS standard o custom per Minio/simili)
- `S3_ACCESS_KEY_ID`: Access key
- `S3_SECRET_ACCESS_KEY`: Secret key
- `S3_FORCE_PATH_STYLE`: `true` per Minio/compatibili, `false` per AWS S3

**Endpoint/chiamate principali:**
- `s3.PutObject()` - Upload file
- `s3.GetObject()` - Download file
- Presigned URLs via `s3.Presigner` - URL temporanei per accesso diretto

**Webhook in entrata:** No

**Punti di uso nel codice:**
- `tools/cdnfiles/get_file.go` - Generazione presigned URL
- `main/main.go` - OnFileDownloadRequest hook per redirect presigned URL
- File downloads redirect a S3 per ridurre carico server

**Librerie:** `github.com/aws/aws-sdk-go-v2/service/s3`

**Note:** Supporta endpoint custom (Minio, Wasabi, etc.). Configurazione via PocketBase settings, non env diretto.

---

## 10. Unsplash (Immagini Stock)

**Nome e Scopo:** API immagini per event card e contenuti (fallback/source immagini free).

**Pacchetto Go locale:** Non presente integrazione diretta nel codice (reserved per future use)

**Variabili d'ambiente:**
- `UNSPLASH_KEY`: API access key Unsplash

**Endpoint/chiamate principali:**
- `https://api.unsplash.com/` - Ricerca immagini, foto random

**Webhook in entrata:** No

**Punti di uso nel codice:**
- (Attualmente non integrato; variabile disponibile per futura implementazione)

---

## 11. Image Router (Proxy Immagini)

**Nome e Scopo:** Proxy/router per immagini, trasformazioni on-the-fly, caching.

**Pacchetto Go locale:** Non presente (HTTP router esterno)

**Variabili d'ambiente:**
- `IMAGE_ROUTER_KEY`: API key/token per autorizzazione IMAGE_ROUTER

**Endpoint/chiamate principali:**
- External image routing service (not implemented in current codebase)

**Webhook in entrata:** No

**Punti di uso nel codice:**
- (Attualmente non integrato; reserved per future use)

---

## 12. PDF Tooling (Compression & Manipulation)

**Nome e Scopo:** Compressione PDF, manipolazione documenti, ottimizzazione file.

**Pacchetto Go locale:** `/tools/aitools/common.go`, `/tools/aitools/file_converter.go`

**Variabili d'ambiente:** (Nessuna specifica - usa tool system)

**Strumenti utilizzati:**
- **Ghostscript** (binario del container) - Compressione PDF primaria (efficace)
- **pdfcpu** (libreria Go pure) - Fallback se Ghostscript non disponibile

**Punti di uso nel codice:**
- `tools/aitools/common.go` - Funzione `compressPDF()` con fallback Ghostscript → pdfcpu
- File converter - Processa documenti per upload a Gemini
- Document resume pipeline

**Librerie:** `github.com/pdfcpu/pdfcpu/pkg/api`

**Logica:**
```
1. Try compressPDF with Ghostscript
2. If fails: fallback to pdfcpu.Optimize()
3. If both fail: use original file
```

---

## 13. Mailing List (Remote Mail Management)

**Nome e Scopo:** Sincronizzazione account mail, forwarding configuration, gestione mailing list.

**Pacchetto Go locale:** `/importers/remote_mails.go`

**Variabili d'ambiente:**
- `EMAIL_PROVIDER_PASSWORD`: Password per accesso pannello Plesk/Enterprise Agent

**Endpoint/chiamate principali:**
- `https://michael.mensaitalia.it:8443/enterprise/control/agent.php` - Plesk Enterprise Agent API
- XML POST request con filtri site-id e forwarding info

**Webhook in entrata:** No (XML-based API pull)

**Punti di uso nel codice:**
- `importers/remote_mails.go` - Fetch mailing list e forwarding
- Cron: "Update states managers powers" (1 3 * * *)
- Cron: "Update registry data" (30 0,3,6,9,12,15,18,21 * * *)

**Autenticazione:** Custom headers `HTTP_AUTH_LOGIN`, `HTTP_AUTH_PASSWD`

**Cache:** JSON locale (`mails.json`) per ridurre chiamate HTTP

**Note:** API XML-based, supporta filtraggio per site-id (2 per Mensa Italia).

---

## Tabella Riepilogativa

| Integrazione | Tipo | Autenticazione | Async/Sync | Webhook |
|---|---|---|---|---|
| Area32 | HTML Scraper | Email + Password | Cron (sync) | No |
| Zitadel | OIDC/IAM | PAT | Cron (sync) | No |
| Stripe | Payment | API Secret | Webhook (async) | Yes `/api/payment/webhook` |
| Printful | E-commerce | API Key | Webhook (async) | Yes `/api/cs/webhook/printful` |
| Google Gemini | AI/LLM | API Key | Sync + Cron | No |
| Firebase FCM | Push Notifications | Service Account JSON | Async | No |
| Tolgee | i18n | Config DB | Cron (sync) | No |
| Zinc Search | Full-Text Search | HTTP Basic | Cron (sync) | No |
| AWS S3 | File Storage | Access Keys | Async | No |
| Unsplash | Image API | API Key | On-demand | No |
| Image Router | Proxy | Token | On-demand | No |
| PDF Tools | File Processing | System (Ghostscript) | Sync | No |
| Remote Mails | Mail Management | Custom Headers | Cron (sync) | No |

---

## Configurazione Ambiente

### Esempio `.env`

```bash
# Area32 (Legacy)
AREA32_INTERNAL_EMAIL=user@example.com
AREA32_INTERNAL_PASSWORD=password

# Zitadel (OIDC)
ZITADEL_PAT=your_pat_token
ZITADEL_HOST=https://zitadel.example.com
ZITADEL_ORGANIZATION_ID=org_id
MCP_CLIENT_ID=client_id

# Stripe (Payments)
STRIPE_SECRET=sk_live_...
STRIPE_WEBHOOK_SIGNATURE=whsec_...

# Printful (E-commerce)
PRINTFUL_KEY=api_key_here
PRINTFUL_WEBHOOK_URL=https://mensa.it/api/cs/webhook/printful

# Google Gemini (AI)
GEMINI_KEY=ai_key_here
GEMINI_RESUME_PROMPT="PARLI SOLO ITALIANO"

# Firebase (Push Notifications)
FIREBASE_AUTH_KEY={"type":"service_account",...}

# Tolgee (i18n)
TOLGEE_KEY=api_key_here

# Zinc Search (Full-text)
ZINC_USERNAME=admin
ZINC_PASSWORD=password

# Unsplash (Images)
UNSPLASH_KEY=access_key_here

# Image Router
IMAGE_ROUTER_KEY=router_key_here

# Email Provider
EMAIL_PROVIDER_PASSWORD=plesk_password

# AWS S3 (via PocketBase Admin UI, not .env)
# Configured in PocketBase dashboard
```

### PocketBase S3 Settings (Admin UI)

- **S3 Bucket:** bucket-name
- **S3 Region:** eu-west-1
- **S3 Endpoint:** s3.eu-west-1.amazonaws.com (o Minio custom)
- **S3 Access Key ID:** AKIAIOSFODNN7EXAMPLE
- **S3 Secret Access Key:** wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
- **S3 Force Path Style:** false (true per Minio)

---

## Monitoraggio e Troubleshooting

| Integrazione | Log Key | Status Check | Error Handling |
|---|---|---|---|
| Area32 | "remote_mails", "Fetching members" | DoLoginAndRetrieveMain() | ErrUnableToConnect, ErrInvalidCredentials |
| Zitadel | "api client" | UserExists() | slog.Error() |
| Stripe | "Stripe-Signature" | webhookStripe | webhook.ConstructEvent() validation |
| Printful | "HandleWebhook" | SetupWebhook() | Silent continue (no error propagation) |
| Gemini | "Error generating content" | GenerateContent() | Fallback to empty/original |
| Firebase | (integrate slog later) | Via Admin SDK | Async delivery |
| Tolgee | "Loaded Tolgee language" | Load() | Fallback to key name |
| Zinc Search | "PUT https://search.svc..." | UploadFileToZinc() | Silent (log only) |
| S3 | AWS SDK errors | NewS3() | Return error, fallback to local |
| PDF | "compressPDF: ghostscript fallito" | compressPDF() | pdfcpu fallback → original |

---

## Cron Tasks Schedule

| Cron | Frequenza | Integrazioni | Descrizione |
|---|---|---|---|
| Update remote addons | 1 3 * * * | Area32 | Sync addons mensili |
| Update states managers powers | 1 3 * * * | Area32, Mailing | Sync roles/permissions |
| Reload Tolgee Translations | 1 3 * * * | Tolgee | Aggiorna cache traduzioni |
| Update documents data | 0 6-20 * * * | Area32, Gemini | Fetch & resume documenti |
| Update registry data | 30 0,3,6,9,12,15,18,21 * * * | Area32, Mailing | Sync anagrafiche |
| Force zitadel sync | 0 3 * * * | Zitadel | Sync utenti e metadata |
| Upload file to zinc | 0 0,3 * * * | Zinc Search | Indicizza documenti |
| CheckUserStripeAccount | 0 */6 * * * | Stripe | Verifica account Stripe attivi |
| Retry missing documents resume | 0 3 1 * * | Gemini | Riprova riassunti falliti |
| Snapshot Members Registry | 0 0 * * * | Area32 | Backup periodico anagrafiche |

---

## Note Finali

- **Sicurezza:** Tutte le credential sono gestite via variabili d'ambiente. Non committare `.env` nel repo.
- **Fallback:** Gemini e PDF tools hanno meccanismi di fallback integrati.
- **Cache:** Tolgee e Remote Mails usano cache locale per ridurre latenza e carico.
- **Webhook Validation:** Stripe e Printful firmano payload; validare sempre la firma prima di processare.
- **Rate Limiting:** Considerare rate limits in Gemini, Stripe, Unsplash per production.
- **Monitoring:** Loggare errori di integrazione con slog per debugging post-mortem.
