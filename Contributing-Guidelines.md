# Linee Guida per Contribuire

Benvenuto! Grazie per il tuo interesse nel contribuire a **mensa_online**. Questa guida spiega come collaborare al progetto nel modo più efficiente e coerente possibile.

## Indice

1. [Come Contribuire](#come-contribuire)
2. [Setup Sviluppo](#setup-sviluppo)
3. [Modello di Branching](#modello-di-branching)
4. [Stile dei Commit](#stile-dei-commit)
5. [Convenzioni Go](#convenzioni-go)
6. [Aggiunta di Nuove Route](#aggiunta-di-nuove-route)
7. [Aggiunta di Nuovi Hook](#aggiunta-di-nuovi-hook)
8. [Aggiunta di Migrazioni](#aggiunta-di-migrazioni)
9. [Variabili d'Ambiente](#variabili-dambiente)
10. [Test](#test)
11. [Lint e Validazione](#lint-e-validazione)
12. [Code Review Checklist](#code-review-checklist)
13. [Segnalazione Vulnerabilità di Sicurezza](#segnalazione-vulnerabilità-di-sicurezza)

---

## Come Contribuire

Il flusso di lavoro standard per contribuire a questo progetto è:

1. **Effettua il fork** del repository su GitHub
2. **Clona il tuo fork** in locale
3. **Crea un branch** dalla branch `dev` (vedi [Modello di Branching](#modello-di-branching))
4. **Implementa le tue modifiche** seguendo le convenzioni di questo progetto
5. **Esegui i test localmente** e assicurati che il linter passi
6. **Commit e push** verso il tuo fork
7. **Crea una Pull Request** verso il branch `dev` del repository principale
8. **Rispondi ai feedback** durante la review e apporta le correzioni necessarie

---

## Setup Sviluppo

Per iniziare a sviluppare localmente, consulta la pagina [Getting Started](Getting-Started) per i dettagli su:

- Prerequisiti (Go, Docker, ecc.)
- Clonazione e configurazione del repository
- Esecuzione dell'applicazione localmente
- Configurazione delle variabili d'ambiente necessarie

---

## Modello di Branching

Questo progetto segue un modello di branching strutturato:

### Branch Protette

- **`main`**: Branch di produzione. Contiene il codice stabile pronto per il deploy. È protetta e non consente push diretto. Le modifiche arrivano a `main` solo tramite pull request approvate da `dev`.

- **`dev`**: Branch di integrazione. È il punto di partenza per tutte le feature branch e riceve il codice testato e revisionato prima che vada in produzione.

### Feature Branch

Quando sviluppi una nuova feature o correggere un bug:

1. Crea un branch dalla branch `dev`:
   ```bash
   git checkout dev
   git pull origin dev
   git checkout -b feature/nome-della-feature
   ```

2. Il nome del branch deve essere descrittivo, utilizzando la convenzione `feature/` o `fix/`:
   - `feature/aggiunta-endpoint-utenti`
   - `fix/correzione-validazione-email`

3. Completa lo sviluppo nel tuo branch

4. Fai il push verso il tuo fork:
   ```bash
   git push origin feature/nome-della-feature
   ```

5. Apri una Pull Request verso `dev` nel repository principale

---

## Stile dei Commit

Consulta il git log recente del progetto per verificare lo stile utilizzato:

```bash
git log --oneline -20
```

Questo progetto utilizza **commit messages in italiano con stile imperativo**:

- **Formato**: `[tipo]: descrizione in italiano`
- **Tipi comuni**: `feat`, `fix`, `docs`, `refactor`, `perf`, `test`, `ci`
- **Imperativo**: usa l'imperativo ("aggiungi", "correggi", "refactorizza") non il passato

### Esempi Validi

```
feat: aggiungi endpoint per il riassunto documenti
fix: correggi validazione email utenti
refactor: semplifica logica di notifica hook
docs: aggiorna documentazione API
perf: ottimizza query count utenti
test: aggiungi test validazione payload
ci: aggiorna golangci-lint a v2.11.4
```

### Commit Message Multilinge

Sebbene gli header dei commit siano in inglese (feat:, fix:, ecc.), la descrizione è in **italiano**. I commenti nel codice sono prevalentemente in italiano, quindi mantieni coerenza.

---

## Convenzioni Go

Questo è un progetto Go. Aderisci rigorosamente a queste convenzioni:

### Formattazione

- Esegui sempre `go fmt` prima di fare il commit:
  ```bash
  go fmt ./...
  ```

- Usa `go vet` per rilevare errori comuni:
  ```bash
  go vet ./...
  ```

### Naming

- **Package**: nomi brevi, in minuscolo, senza underscore (`aitools`, `dbtools`, non `ai_tools`)
- **Esportate**: CamelCase (`GetPasswordUUID`, `StampUpdateImageAsync`)
- **Private**: camelCase (`cfg`, `fileImage`, `descriptionToUse`)
- **Costanti**: UPPER_CASE (`PASSWORD_UUID`, `GEMINI_KEY`)

### Commenti

- Commenta le funzioni esportate con un commento che inizi col nome della funzione
- I commenti nel codice possono essere in italiano
- Usa commenti brevi e diretti

### Errori

- Gestisci sempre gli errori esplicitamente (non ignorare con `_`)
- Loga errori con contesto: `log.Printf("Errore nella generazione dello stamp: %v", err)`
- Restituisci errori significativi ai caller

### Struttura dei File

- Un package per logica correlata (es. `main/api/payment/`, `tools/aitools/`)
- File singoli se la logica è minima (es. hook singoli in `main/hooks/`)
- Usa `init.go` per l'esportazione e la registrazione di funzionalità

---

## Aggiunta di Nuove Route

Le route API sono organizzate per gruppi logici sotto `main/api/<gruppo>/`.

### Come Aggiungere una Route

1. **Scegli il gruppo appropriato** o creane uno nuovo:
   - `main/api/cs/` – Core services (auth, chiavi, firma)
   - `main/api/payment/` – Pagamenti Stripe
   - `main/api/position/` – Posizioni utenti

2. **Crea un file** nella cartella del gruppo (es. `main/api/cs/new_endpoint.go`)

3. **Implementa il handler**:
   ```go
   package cs

   import "github.com/pocketbase/pocketbase/core"

   func HandleNewEndpoint(e *core.RequestEvent) error {
       // Logica dell'endpoint
       return e.JSON(200, map[string]string{"status": "ok"})
   }
   ```

4. **Registra la route** in `main/api/<gruppo>/load.go`:
   ```go
   func Load(e *router.RouterGroup[*core.RequestEvent]) {
       e.POST("/new-endpoint", HandleNewEndpoint)
       // altre route...
   }
   ```

5. **Registra il gruppo** in `main/api/load.go` (se nuovo):
   ```go
   func Load(e *router.RouterGroup[*core.RequestEvent]) {
       // ...
       mygroup.Load(e.Group("/mygroup"))
   }
   ```

---

## Aggiunta di Nuovi Hook

Gli hook di PocketBase consentono di eseguire logica personalizzata su eventi di record (creazione, aggiornamento, eliminazione).

### Come Aggiungere un Hook

1. **Crea un file** in `main/hooks/<nome_hook>.go`:
   ```go
   package hooks

   import "github.com/pocketbase/pocketbase/core"

   func MyHookHandler(e *core.RecordEvent) error {
       record := e.Record
       // Logica hook
       return e.Next()
   }
   ```

2. **Registra l'hook** in `main/hooks/init.go`:
   ```go
   func Load(app core.App) {
       // ...
       app.OnRecordAfterCreateSuccess("my_collection").BindFunc(MyHookHandler)
   }
   ```

3. **Scegli il tipo di hook appropriato**:
   - `OnRecordCreate` – Prima della creazione (valida before)
   - `OnRecordAfterCreateSuccess` – Dopo la creazione riuscita
   - `OnRecordUpdate` – Prima dell'aggiornamento
   - `OnRecordAfterUpdateSuccess` – Dopo l'aggiornamento riuscito
   - E altri per delete, list, view, ecc.

4. **Chiama sempre** `e.Next()` alla fine per continuare il flusso, oppure restituisci un errore per interromperlo

### Async Hook

Se l'operazione è pesante (es. generazione immagini, notifiche), usa una goroutine:

```go
func MyAsyncHook(e *core.RecordEvent) error {
    go func(e *core.RecordEvent) {
        // Operazioni pesanti senza bloccare
    }(e)
    return e.Next()
}
```

---

## Aggiunta di Migrazioni

Le migrazioni gestiscono i cambiamenti dello schema del database in modo ordinato e reversibile.

### Come Aggiungere una Migrazione

1. **Crea un file** in `migrations/` con il formato `<timestamp>_<nome>.go`:
   ```bash
   migrations/1735689600_aggiungi_campo_nuovo.go
   ```
   Il timestamp è il numero di secondi Unix (usa `date +%s` per generarlo).

2. **Implementa la migrazione**:
   ```go
   package migrations

   import (
       "github.com/pocketbase/dbx"
       m "github.com/pocketbase/pocketbase/migrations"
   )

   func init() {
       m.Register(func(db *dbx.DB) error {
           // UP: applica i cambiamenti
           return db.NewQuery(`
               ALTER TABLE users ADD COLUMN new_field TEXT DEFAULT '';
           `).Execute()
       }, func(db *dbx.DB) error {
           // DOWN: ripristina lo stato precedente
           return db.NewQuery(`
               ALTER TABLE users DROP COLUMN new_field;
           `).Execute()
       })
   }
   ```

3. **Aggiorna lo snapshot dello schema** se il database è significativamente cambiato:
   - Esegui l'applicazione localmente con le nuove migrazioni
   - Esporta il nuovo schema: questo avviene automaticamente durante il boot
   - Commit il file aggiornato `migrations/baseline_schema.json`

4. **Assicurati che la migrazione sia idempotente**:
   - Usa `IF NOT EXISTS` prima di creare tabelle/colonne
   - Usa `IF EXISTS` prima di eliminare
   - Questa pratica evita errori nei deploy ripetuti

---

## Variabili d'Ambiente

Le variabili d'ambiente vengono caricate e tipizzate tramite `tools/env/init.go`.

### Come Aggiungere una Nuova Variabile

1. **Aggiungi un campo** alla struct `config` in `tools/env/init.go`:
   ```go
   type config struct {
       // ...
       MyNewVariable string `env:"MY_NEW_VARIABLE" envDefault:"default_value"`
   }
   ```

2. **Crea un getter** pubblico per la variabile:
   ```go
   func GetMyNewVariable() string {
       return cfg.MyNewVariable
   }
   ```

3. **Documenta la variabile** nella pagina wiki [Configuration](Configuration):
   - Descrizione: cosa fa
   - Valore di default (se applicabile)
   - Quando è richiesta (es. solo in produzione)
   - Esempio di valore

4. **Usala nel codice** tramite il getter:
   ```go
   import "mensadb/tools/env"

   myVar := env.GetMyNewVariable()
   ```

### Variabili Sensibili

Per le chiavi API, password e altri dati sensibili:
- Non mettere mai valori reali nei default (usa stringhe vuote `""`)
- Non commitare `.env` o file con secrets
- Documenta quali variabili sono obbligatorie in produzione
- Usa gitleaks in CI per rilevare secrets accidentali (vedi [Lint e Validazione](#lint-e-validazione))

---

## Test

Attualmente il progetto ha una suite di test minima. La copertura dei test è limitata.

### Se Aggiungi Test

Se scrivi test per una feature, crea file `*_test.go` nella cartella corrispondente:

```go
// main/api/cs/new_endpoint_test.go
package cs

import "testing"

func TestHandleNewEndpoint(t *testing.T) {
    // test logic
}
```

Esegui i test localmente:
```bash
go test ./...
```

### Quando Scrivere Test

Considera di scrivere test per:
- Logica di validazione complessa
- Logica di business critica
- Convertitori di dati
- Utilità riutilizzabili

Punta alla copertura significativa piuttosto che alla copertura al 100%.

---

## Lint e Validazione

Il progetto utilizza **golangci-lint v2.11.4** in CI. La pipeline esegue automaticamente:

1. **`golangci-lint run`** – Lint statico su tutto il codice
2. **`go build`** – Build verificato
3. **`go vet`** – Analisi statica standard Go
4. **`gitleaks`** – Rilevamento di secrets nei commit

### Come Passare Localmente

Prima di fare il push, verifica che il tuo codice passi localmente:

```bash
# Installa golangci-lint (una volta)
go install github.com/golangci/golangci-lint/cmd/golangci-lint@v2.11.4

# Esegui il lint
golangci-lint run ./...

# Verifica il build
go build

# Verifica vet
go vet ./...
```

### Regole Lint Comuni

Il progetto usa le seguenti regole (vedi `.golangci.yml` se esiste):

- **errcheck**: errori non gestiti
- **govet**: errori comuni di Go
- **ineffassign**: variabili non usate
- **goimports**: import non ordinati
- **gofmt**: formattazione di codice
- **shadowing**: variabili nascoste
- **staticcheck**: controlli statici avanzati

Se una regola lint fa scattare un falso positivo, documenta il motivo nel commento:

```go
// nolint:errcheck – L'errore di Close viene ignorato perché il file è temporaneo
_ = tempFile.Close()
```

---

## Code Review Checklist

Quando crei una Pull Request, assicurati che il tuo codice rispetti:

### Security

- [ ] **Nessun secret hardcodato** (password, token, chiavi API)
- [ ] **gitleaks** passa senza falsi positivi
- [ ] **Validazione input** per tutti gli endpoint
- [ ] **Nessun DEBUG=true** in produzione (vedi env)
- [ ] **SQL injection**: usa sempre parameterized query con PocketBase/dbx
- [ ] **Secrets sensibili**: usa variabili d'ambiente

### Qualità del Codice

- [ ] **`go fmt`** applicato (nessun formatting offensivo)
- [ ] **`go vet`** passa
- [ ] **`golangci-lint`** passa senza avvertimenti
- [ ] **Nessuna variabile inutilizzata o importazione non usata**
- [ ] **Nomi significativi** per funzioni e variabili
- [ ] **Gestione degli errori**: nessun errore ignorato silenziosamente

### Migrazioni (se applicabile)

- [ ] **Migrazione idempotente**: usa `IF EXISTS/IF NOT EXISTS`
- [ ] **UP e DOWN implementati**: la migrazione è reversibile
- [ ] **Schema snapshot aggiornato**: `migrations/baseline_schema.json` è stato committato se lo schema è cambiato significativamente

### Test

- [ ] **Test aggiunto/aggiornato** (se applicabile)
- [ ] **Test locale passa**: `go test ./...`

### Documentazione

- [ ] **Funzioni esportate commentate**: commento che inizia col nome della funzione
- [ ] **Logica complessa spiegata**: commenti inline dove appropriato
- [ ] **Wiki aggiornato**: se aggiungi feature, documenta in [Configuration](Configuration) o pagine pertinenti
- [ ] **Variabili d'ambiente documentate**: se aggiungi una nuova var, aggiorna [Configuration](Configuration)

### Commit

- [ ] **Commit message in italiano** con imperativo
- [ ] **Uno o pochi commit** logicamente raggruppati (non uno per riga di codice)
- [ ] **Branch aggiornato da `dev`**: `git rebase dev` prima del push se dev è avanzato

---

## Segnalazione Vulnerabilità di Sicurezza

Se scopri una vulnerabilità di sicurezza nel progetto:

1. **Non creare un issue pubblico** nel repository
2. **Non postare dettagli** nei commit o nelle PR
3. **Usa le GitHub Security Advisories**:
   - Vai alla sezione "Security" del repository
   - Clicca su "Report a vulnerability"
   - Descrivi la vulnerabilità in dettaglio
4. **Spiega l'impatto** e i passi per riprodurre se possibile
5. **Fornisci eventuali POC** in allegato, cifrati se necessario

Il team del progetto valuterà la segnalazione e lavorer su una correzione prima di qualunque divulgazione pubblica.

---

## Domande?

Se hai domande su come contribuire:

1. Consulta la pagina [Getting Started](Getting-Started)
2. Consulta la pagina [Configuration](Configuration) per variabili d'ambiente
3. Apri una discussione (Discussion) nel repository
4. Contatta un maintainer tramite le GitHub Issues se necessario

Grazie per il tuo contributo a mensa_online!
