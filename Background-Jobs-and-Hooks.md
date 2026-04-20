# Background Jobs & Hooks

Questo documento illustra i tre principali meccanismi utilizzati nel progetto mensa_online per gestire operazioni in background e reagire agli eventi del database.

## Architettura dei Job in Background

Il sistema si basa su tre pilastri:

1. **Hooks PocketBase** - Trigger sincronizzati o asincroni che reagiscono a eventi su record specifici
2. **Cron Scheduler** - Attività pianificate che vengono eseguite periodicamente secondo una schedule definita
3. **Bootstrap Goroutines** - Goroutine avviate al boot dell'applicazione che gestiscono operazioni continuative

---

## Cron Jobs

I cron job sono attività periodiche gestite dal scheduler integrato di PocketBase. Vengono configurati in `/main/crons/crontasks.go` e registrati all'avvio dell'applicazione.

### Tabella dei Cron Job

| Nome Job | Schedule (UTC) | Espressione Cron | Descrizione | Sorgente |
|----------|-------|------|------------|---------|
| Update remote addons | 03:01 | `1 3 * * *` | Sincronizza gli addon remoti dal sistema esterno | `dbtools.RemoteUpdateAddons()` |
| Update states managers powers | 03:01 | `1 3 * * *` | Aggiorna i permessi dei segretari sulla base della lista mail di Area32 | `dbtools.RefreshUserStatesManagersPowers()` |
| Reload Tolgee Translations | 03:01 | `1 3 * * *` | Ricarica le traduzioni dal servizio Tolgee | `tolgee.Load()` |
| Update documents data | 06:00-20:00 ogni ora | `0 6-20 * * *` | Sincronizza i documenti dalla piattaforma Area32 | `dbtools.RemoteRetrieveDocumentsFromArea32()` |
| Update registry data | Ogni 3 ore (00, 03, 06, 09, 12, 15, 18, 21) | `30 0,3,6,9,12,15,18,21 * * *` | Recupera l'elenco dei membri dall'Area32 e aggiorna la lista mail | `dbtools.RemoteRetrieveMembersFromArea32()` |
| Force zitadel sync | 03:00 | `0 3 * * *` | Sincronizza gli utenti con il provider di identità Zitadel | `dbtools.UpdateZitadel()` |
| Upload file to zinc | 00:00 e 03:00 | `0 0,3 * * *` | Carica i file nel motore di ricerca Zinc | `zincsearch.UploadAllFiles()` |
| CheckUserStripeAccount | Ogni 6 ore | `0 */6 * * *` | Verifica lo stato degli account Stripe degli utenti | `dbtools.CheckUserStripeAccount()` |
| Retry missing documents resume | 03:00 del 1° giorno del mese | `0 3 1 * *` | Ritenta il download dei documenti mancanti dal curriculum | `dbtools.RetryMissingDocumentsResume()` |
| Snapshot Members Registry | 00:00 | `0 0 * * *` | Crea uno snapshot giornaliero del registro dei membri da Area32 | `dbtools.SnapshotArea32Members()` |
| Give all stamps to Sipio | 00:00 | `0 0 * * *` | Assegna tutti i timbri all'utente con ID 5366 | Logica inline in `crontasks.go` |

### Configurazione e Esecuzione

Tutti i cron job sono registrati mediante il metodo `app.Cron().MustAdd(name, schedule, function)`. Se si verifica un errore nella registrazione di uno schedule, l'applicazione termina con un panic.

Ogni job viene eseguito in un goroutine separato, garantendo che operazioni lunghe non blocchino l'esecuzione di altri job.

---

## Hooks

Gli hook sono trigger configurati su eventi specifici di PocketBase. Vengono registrati dal file `/main/hooks/init.go` attraverso il metodo `Load(app)`, invocato nel bootstrap dell'applicazione.

### events_notify_users

**Tipo**: OnRecordAfterCreateSuccess, OnRecordAfterUpdateSuccess  
**Collezione**: `events`

Quando un evento viene creato o aggiornato, questo hook notifica gli utenti tramite push notification:

- **Evento nazionale** (is_national=true): invia notifica a tutti gli utenti
- **Evento online** (position=""): invia notifica a tutti gli utenti con tag specifico
- **Evento locale**: filtra gli utenti in base allo stato geografico della posizione e invia notifiche individuali

Al momento della creazione di un evento, se non è uno spot event, il sistema:
1. Genera un'immagine del timbro tramite IA (usando il nome e la descrizione dell'evento)
2. Salva il record del timbro nel database
3. Genera un QR code associato al timbro
4. Invia un'email all'organizzatore con il timbro e la copertina allegati

**Chiave di configurazione**: `notify_events_new`, `notify_events_update`  
**File sorgente**: `/main/hooks/events_notify_users.go`

### deals_notify_users

**Tipo**: OnRecordAfterCreateSuccess, OnRecordAfterUpdateSuccess  
**Collezione**: `deals`

Quando una promozione/offerta viene creata o aggiornata, questo hook invia una push notification a tutti gli utenti con i parametri di traduzione dinamici.

- **On create**: usa il tag `push_notification.new_deal`
- **On update**: usa il tag `push_notification.update_deal`

**Chiave di configurazione**: `notify_deals_new`, `notify_deals_update`  
**File sorgente**: `/main/hooks/deals_notify_users.go`

### calendar_link_set_hash

**Tipo**: OnRecordAfterCreateSuccess  
**Collezione**: `calendar_link`

Quando viene creato un link al calendario, questo hook genera automaticamente un hash univoco utilizzato per la condivisione iCal. L'hash viene salvato nel record subito dopo la creazione.

**File sorgente**: `/main/hooks/calendar_link_set_hash.go`

### chart_manager

**Tipo**: OnRecordAfterUpdateSuccess  
**Collezione**: `users`

Quando un utente accede all'applicazione (record aggiornato), questo hook registra dei grafici di analytics:

1. Crea un entry giornaliero con formato: `{user_id}_{YYYY-MM-DD}`
2. Crea un entry settimanale con formato: `{user_id}_{YYYY}-{week}-week`
3. Crea un entry mensile con formato: `{user_id}_{YYYY}-{MM}-month`

I dati vengono salvati nella collezione `chart` e utilizza goroutine asincrone per non bloccare la risposta.

**File sorgente**: `/main/hooks/chart_manager.go`

### force_stamp

**Tipo**: Endpoint HTTP GET  
**Percorso**: `/force-stamp-gen/{id}`

Endpoint disabilitato che restituisce un errore HTTP 400. Era precedentemente utilizzato per forzare la generazione di un timbro, ma è stato depubblicato.

**File sorgente**: `/main/hooks/force_stamp.go`

### position_set_state

**Tipo**: OnRecordCreate  
**Collezione**: `positions`

Quando viene creata una nuova posizione/evento locale, questo hook determina automaticamente lo stato (regione/provincia) sulla base delle coordinate geografiche (latitudine e longitudine) utilizzando il servizio di spatial lookup.

Il valore calcolato viene salvato nel campo `state` del record.

**File sorgente**: `/main/hooks/position_set_state.go`

### check_key

**Tipo**: OnRecordCreate  
**Collezione**: `ex_keys`

Quando viene creata una nuova chiave API esterna, questo hook genera una chiave univoca con il formato `sk_{SHA256_HASH}` basata su un UUID casuale. Questa chiave viene utilizzata per l'autenticazione delle richieste da sistemi esterni.

La chiave è irreversibile (hash) e viene salvata nel record appena creato.

**Helper**: La funzione `CheckKey(app, key, requiredPerm)` verifica se una data chiave possiede i permessi richiesti. La funzione `GetKeyAppId(app, key)` recupera l'app_id associato a una chiave.

**File sorgente**: `/main/hooks/check_key.go`

### generate_public_private_keys

**Tipo**: OnRecordAfterCreateSuccess  
**Collezione**: `addons`

Quando viene creato un nuovo addon, questo hook:

1. Genera una coppia di chiavi RSA (pubblica e privata)
2. Salva la chiave pubblica direttamente nel record dell'addon
3. Salva la chiave privata in un record separato nella collezione `addons_private_keys` associato all'addon

Questo consente agli addon di firmare digitalmente le loro comunicazioni e al sistema di verificarle.

**File sorgente**: `/main/hooks/generate_public_private_keys.go`

---

## Bootstrap Goroutines

Al momento del bootstrap dell'applicazione (OnBootstrap), il sistema avvia operazioni continuative in goroutine separate:

### GetFullMailList

**Trigger**: OnBootstrap event  
**Funzione**: `importers.GetFullMailList()`

Questa operazione:

1. Effettua una richiesta XML-RPC al pannello di controllo dell'Area32 (`michael.mensaitalia.it:8443`)
2. Recupera l'elenco completo dei mailname (account di posta) configurati
3. Estrae le informazioni di inoltro (forwarding) per ogni account
4. Converte i dati da XML a JSON e li salva in cache locale come file

Questa lista viene utilizzata da altri processi per sincronizzare i permessi degli utenti (segretari) sulla base della loro presenza negli account di posta di Area32.

La richiesta include filtri specifici (site-id=2) e utilizza autenticazione custom tramite header HTTP.

**File sorgente**: `/importers/remote_mails.go`

---

## Osservabilità e Logging

### Log dei Cron Job

Tutti i cron job che eseguono operazioni importanti loggano i loro risultati tramite il logger di PocketBase con il prefisso `[CRON]` per facilitare il debugging e il monitoraggio.

Esempio:
```
[CRON] Updated the powers of all the users based on the segretari list
[CRON] Timbro creato e email inviata con successo per l'evento: ...
```

### Gestione degli Errori

Gli errori durante l'esecuzione dei job vengono loggati ma non interrompono l'esecuzione complessiva della cron task. Questo assicura che un errore in un'operazione non impedisca l'esecuzione di altri task.

Per gli hook, gli errori vengono propagati tramite il meccanismo standard di PocketBase, che decide se terminare il flusso con `e.Next()` o interrompere con un errore.

### Debug

Per abilitare debug dettagliati durante lo sviluppo:

1. Attivare le variabili di ambiente appropriate (es: `DEBUG=true`)
2. Consultare i log dell'applicazione PocketBase
3. Verificare la collezione `chart` per i dati di analytics
4. Controllare i file di cache locale per l'output di `GetFullMailList()`

---

## Configurazione Dinamica

Molti degli hook sono controllati da chiavi di configurazione interna memorizzate nel database:

- `notify_events_new`: abilita le notifiche per nuovi eventi
- `notify_events_update`: abilita le notifiche per aggiornamenti di eventi
- `notify_deals_new`: abilita le notifiche per nuove offerte
- `notify_deals_update`: abilita le notifiche per aggiornamenti di offerte

Queste chiavi possono essere modificate dinamicamente senza riavviare l'applicazione, consentendo di disabilitare temporaneamente le notifiche se necessario.

---

## Riferimenti ai File Sorgente

- **Cron Jobs**: `/main/crons/crontasks.go`
- **Hook Initialization**: `/main/hooks/init.go`
- **Bootstrap**: `/main/main.go` (funzione main, OnBootstrap event)
- **Importers**: `/importers/remote_mails.go`
- **DB Tools**: `/tools/dbtools/*.go` (task functions invocate dai cron)
