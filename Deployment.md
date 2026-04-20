# Deployment

## Panoramica

Il progetto mensa_online è un'applicazione Go compilata in un singolo binario eseguibile. La distribuzione e il deployment avvengono principalmente tramite immagini Docker pubblicate su GitHub Container Registry (ghcr.io), garantendo coerenza tra ambienti di sviluppo, test e produzione.

L'architettura di deployment segue un approccio containerizzato con orchestrazione tramite Docker Compose e routing HTTP/HTTPS gestito automaticamente da Traefik.

## Immagine Docker

### Build Multi-Stage

Il `Dockerfile` utilizza un approccio multi-stage per ottimizzare le dimensioni dell'immagine finale:

| Fase | Descrizione | Immagine Base |
|------|-------------|---------------|
| **Builder** | Compila il binario Go; installa dipendenze di build (`build-base`) | `golang:alpine` |
| **Deploy** | Runtime minimalista; include solo il binario e dipendenze runtime | `alpine:latest` |

**Dipendenze runtime aggiunte nella fase deploy:**
- `tzdata`: supporto timezone per il server
- `ghostscript`: elaborazione PDF

### Configurazione Build

Il build Go è configurato con i seguenti parametri:
- **CGO_ENABLED=1**: abilita CGO per supportare librerie C
- **GOOS=linux**: target Linux
- **GOARCH=amd64**: architettura x86_64
- **CGO_CFLAGS="-D_LARGEFILE64_SOURCE"**: supporto file > 2GB

Il binario compilato viene copiato in `/pb/main/main` e i file pubblici in `/pb_public/`.

### Strategia di Tag

I tag dell'immagine sono gestiti automaticamente dal workflow Build tramite l'azione `docker/metadata-action@v5`:
- **main**: tag per il branch principale
- **latest**: tag semver e latest (quando disponibile)
- **SHA**: tag basato sul commit SHA per tracciabilità completa

Esempio di immagine:
```
ghcr.io/mensa-italia/mensa_app_database:main
ghcr.io/mensa-italia/mensa_app_database:sha-abc1234
```

## Pipeline CI/CD

### Flusso Generale

```mermaid
graph LR
    A["Push/PR"] --> B["Lint<br/>golangci-lint + go build + go vet"]
    A --> C["Gitleaks<br/>Secret scanning"]
    B --> D["Security<br/>govulncheck + Trivy"]
    C --> D
    D -->|Success| E["Build<br/>Compila immagine Docker"]
    E --> F["Push a ghcr.io"]
    F --> G["Webhook<br/>Deploy notification"]
    D -->|Failure| H["Stop"]
    E -->|Failure| H
```

### Trigger e Condizioni

| Workflow | Trigger | Branch | Condizioni |
|----------|---------|--------|-----------|
| **Lint** | Push, Pull Request | Tutti | Sempre eseguito |
| **Gitleaks** | Push, PR, Schedule (lunedì 06:00) | Tutti | Sempre eseguito |
| **Security** | Lint success, PR, Schedule (lunedì 06:00) | main | Eseguito solo se Lint passa |
| **Build** | Security success | main | Eseguito solo se Security passa |
| **Notify** | Build success | main | Invia webhook al deployment |

## Dettagli Workflow

### Lint

Eseguito su ogni push e pull request. Previene l'ingresso di codice con problemi di qualità.

**Job: golangci-lint**
- Esegue golangci-lint v2.11.4
- Timeout: 5 minuti
- Controlla style, errori comuni, sicurezza del codice

**Job: go build + go vet**
- `go build ./...`: verifica compilazione di tutti i pacchetti
- `go vet ./...`: analizza il codice per errori comuni

### Security

Eseguito automaticamente dopo il successo di Lint su main. Include due job paralleli di scansione.

**Job: Go vulnerability check**
- Installa `govulncheck` (latest)
- Esegue `govulncheck ./...` per identificare dipendenze con vulnerabilità note
- Consulta il database di vulnerabilità Go ufficiale

**Job: Container scan (Trivy)**
- Scansione del filesystem tramite Trivy v0.35.0
- Ricerca: vulnerabilità CRITICAL e HIGH
- Exit code 1 se vulnerabilità critiche rilevate
- Ignora vulnerabilità non ancora patchate (`ignore-unfixed: true`)

### Gitleaks

Eseguito su push, pull request e settimanalmente (lunedì 06:00). Previene l'accidental commit di segreti.

**Job: Secret scanning**
- Esegue gitleaks-action v2
- Scansione profonda della storia git (`fetch-depth: 0`)
- Richiede `GITLEAKS_LICENSE` secret per full detection
- Blocca il push se segreti rilevati

### Build

Eseguito solo se il workflow Security su main termina con successo. Costruisce l'immagine Docker e la pubblica.

**Operazioni:**
1. Checkout del repository
2. Setup Go (versione da go.mod)
3. Login a GitHub Container Registry tramite GITHUB_TOKEN
4. Estrazione metadata (tags, labels) via docker/metadata-action
5. Build e push immagine Docker

```yaml
docker build-push-action@v6
  - context: ./
  - push: true (pubblica su ghcr.io)
  - tags: versione da metadata-action
```

**Autenticazione:**
- Registry: `ghcr.io`
- Username: `github.actor` (utente che ha triggerato il workflow)
- Password: `GITHUB_TOKEN` (secret automatico di GitHub)

**Permission:**
- `packages: write` per push a ghcr.io

### Update

Workflow di automazione per aggiornamenti dipendenze. Scopo: mantenere Go modules e dipendenze aggiornate.

Specifiche non pubblicate nel file workflow visualizzato, ma contribuisce a mantenere la sicurezza del progetto.

## Deploy in Produzione

### Docker Compose

Il file `compose.yaml` definisce il servizio in produzione:

```yaml
services:
  mensa_app_server:
    image: ghcr.io/mensa-italia/mensa_app_database:main
    networks:
      - traefik
    volumes:
      - mensa_app_server_storage:/pb/main/pb_data/
    environment:
      - PASSWORD_UUID=${PASSWORD_UUID}
      - PASSWORD_SALT=${PASSWORD_SALT}
    deploy:
      replicas: 1
      labels:
        # Traefik routing configuration
```

### Traefik Integration

Traefik fornisce routing HTTP/HTTPS automatico e gestione certificati SSL/TLS.

**Labels Traefik configurati:**

| Label | Valore | Scopo |
|-------|--------|-------|
| `traefik.enable` | `true` | Abilita routing Traefik per il servizio |
| `traefik.docker.network` | `traefik` | Network Docker per comunicazione Traefik-servizio |
| `traefik.http.routers.{HOSTNAME}-front.rule` | `Host(\`${DOMAIN}\`)` | Routing basato su hostname (da env var) |
| `traefik.http.routers.{HOSTNAME}-front.entrypoints` | `websecure` | Solo HTTPS |
| `traefik.http.routers.{HOSTNAME}-front.service` | `{HOSTNAME}-front-svc` | Servizio backend |
| `traefik.http.routers.{HOSTNAME}-front.tls.certresolver` | `secure` | Resolver certificati (Let's Encrypt) |
| `traefik.http.services.{HOSTNAME}-front-svc.loadbalancer.server.port` | `8080` | Porta interna applicazione |

**Flusso HTTPS:**
1. Cliente fa richiesta a `${DOMAIN}` su porta 443
2. Traefik intercetta e consulta il resolver `secure` (Let's Encrypt)
3. Se certificato inesistente, genera nuovo certificato tramite ACME
4. Certifica istanza con TLS e forwarda richiesta al servizio su porta 8080
5. Certificato rinnovato automaticamente prima della scadenza

**Variabili d'ambiente obbligatorie:**
- `${DOMAIN}`: dominio HTTPS (es: api.mensa.it)
- `${HOSTNAME}`: identificativo hostname per router Traefik (es: mensa-prod)
- `${PASSWORD_UUID}`: UUID di amministrazione (vedi Configuration)
- `${PASSWORD_SALT}`: salt per hashing password (vedi Configuration)

### Network e Volumi

**Network:** `traefik` (esterno)
- Condiviso con container Traefik
- Permette a Traefik di rilevare servizi tramite Docker socket

**Volume:** `mensa_app_server_storage`
- Mount point: `/pb/main/pb_data/`
- Persiste dati tra restart container
- Contiene database SQLite e upload utenti

## Configurazione Ambiente

Le variabili d'ambiente per il deployment in produzione sono documentate nella pagina [Configuration](Configuration.md). Le principali includono:
- `PASSWORD_UUID`: credenziali amministrazione
- `PASSWORD_SALT`: parametri di sicurezza
- Variabili specifiche PocketBase (base path, API token, ecc.)

Per dettagli completi su variabili e configurazione, consultare la documentazione dedicata.

## Persistenza Dati

### Storage SQLite

Il database SQLite è memorizzato in `/pb/main/pb_data/` montato come volume Docker. Questo assicura persistenza dei dati anche se il container viene riavviato o aggiornato.

**Struttura volume:**
```
/pb/main/pb_data/
  ├── pb_data/
  │   └── data.db          # Database SQLite principale
  └── pb_public/           # Asset serviti pubblicamente
```

### Backup

PocketBase (framework sottostante) fornisce interfaccia admin UI per backup:
1. Accedere a `https://${DOMAIN}/admin/`
2. Utilizzo strumenti backup integrate in PocketBase
3. Export database in formato SQL/JSON

Per backup automatizzati ricorrenti, considerare:
- Snapshots del volume Docker
- Export periodico tramite admin UI
- Integrazione con sistemi di backup infrastrutturali

### Asset e Presigned URL

File multimediali (immagini, documenti) sono serviti tramite presigned URL S3-style:
- PocketBase gestisce la generazione URL con firma temporale
- I file non sono serviti direttamente dal container ma tramite storage esterno
- Le presigned URL scadono dopo un tempo configurabile

Questo approccio riduce il carico sul container e permette storage distribuito.

## Health Check

PocketBase espone un endpoint health check:
```
GET /api/health
```

**Risposta:**
```json
{
  "code": 200,
  "message": "OK"
}
```

Traefik può essere configurato per health check periodici su questo endpoint. Nel `compose.yaml` attuale, la configurazione è semplice (replicas: 1). Se scalato, aggiungere:

```yaml
healthcheck:
  test: ["CMD", "wget", "--quiet", "--tries=1", "--spider", "http://localhost:8080/api/health"]
  interval: 30s
  timeout: 5s
  retries: 3
  start_period: 10s
```

## Scaling Considerations

### Limitazioni Architetturali

**SQLite è single-writer:**
- Una sola istanza può scrivere nel database contemporaneamente
- Più repliche richiedono WAL mode (Write-Ahead Logging) e coordinamento
- Nel `compose.yaml` è impostato `replicas: 1` per questa ragione

### Replica Singola

La configurazione attuale supporta una sola replica:
```yaml
deploy:
  replicas: 1
```

Vantaggi:
- Nessun coordinamento stato richiesto
- Configurazione semplice
- Persistenza garantita tramite volume

### Scaling Orizzontale Futuro

Se necessario scalare oltre replica singola:
1. Migrare database a PostgreSQL o MySQL
2. Configurare PocketBase con connessione a database esterno
3. Aumentare `replicas: N` in compose.yaml
4. Traefik distribuirà automaticamente traffico con load balancing round-robin

## Rollback

In caso di versione non funzionante, è possibile effettuare rollback alle versioni precedenti tramite retag della immagine Docker.

### Procedura Rollback

1. **Identificare ultima versione stabile:**
   ```
   ghcr.io/mensa-italia/mensa_app_database:main
   ```
   (consultare tag disponibili su GitHub Container Registry)

2. **Retag immagine precedente come main:**
   ```bash
   docker pull ghcr.io/mensa-italia/mensa_app_database:sha-<previousCommitSHA>
   docker tag ghcr.io/mensa-italia/mensa_app_database:sha-<previousCommitSHA> \
              ghcr.io/mensa-italia/mensa_app_database:main
   docker push ghcr.io/mensa-italia/mensa_app_database:main
   ```

3. **Riavviare servizio:**
   ```bash
   docker-compose pull
   docker-compose up -d
   ```

4. **Verifica:**
   ```bash
   curl https://${DOMAIN}/api/health
   ```

Nota: Il tag `main` è immutabile nel workflow; il rollback manuale è l'unico metodo attualmente disponibile.

## Monitoring e Log

### Container Logs

Accedere ai log del container tramite Docker:

```bash
# Log in tempo reale
docker-compose logs -f mensa_app_server

# Ultimi N righe
docker-compose logs --tail 100 mensa_app_server

# Con timestamp
docker-compose logs --timestamps mensa_app_server
```

### Debug

Abilitare log di debug impostando variabile d'ambiente:

```yaml
environment:
  - DEBUG=1
  - PASSWORD_UUID=${PASSWORD_UUID}
  - PASSWORD_SALT=${PASSWORD_SALT}
```

Con DEBUG abilitato, l'applicazione (PocketBase) produce log dettagliati di:
- Richieste HTTP
- Operazioni database
- Autenticazione e autorizzazione
- Errori stack trace completi

### Stdout/Stderr

Il container mensa_app_server scrive log su stdout/stderr:
- Output catturato da Docker daemon
- Accessibile via `docker logs` e aggregatori log (ELK, DataDog, CloudWatch)
- Importante per monitoring centralizzato in produzione

### Webhook Deploy Notification

Dopo build e push riusciti, il workflow Notify invia una POST request a webhook:

```yaml
env:
  WEBHOOK_URL: ${{ secrets.REDEPLOY_URL }}
run: |
  curl -X POST -s -o /dev/null -w "%{http_code}" "$WEBHOOK_URL" --insecure
```

Il webhook `REDEPLOY_URL` deve essere configurato in GitHub Secrets e puntare a un endpoint che:
1. Notifica il sistema di deployment
2. Triggera pull/restart automatico del container
3. Invia notifica team

Questo consente deployment quasi-immediato (< 1 minuto) dopo merge su main.

## Summary

La pipeline deployment mensa_online implementa best practice moderni:
- **Immutabilità:** binario compilato una sola volta, promosso tramite immagine Docker
- **Sicurezza:** scansione vulnerabilità, secret scanning, verifiche build parallele
- **Automazione:** CI/CD end-to-end, dal commit al deployment in produzione
- **Affidabilità:** single replica SQLite, volume persistente, health check, rollback immediato
- **Observabilità:** log container centralizzati, debug abilitabile, webhook notifiche

Per domande su deployment specifici, consulta i file di configurazione:
- `/Dockerfile`: build immagine
- `/compose.yaml`: orchestrazione runtime
- `/.github/workflows/`: automazione CI/CD
