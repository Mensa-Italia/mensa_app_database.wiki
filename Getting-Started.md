# Getting Started

Benvenuto nel progetto **mensa_online**! Questa pagina ti guiderà attraverso i step iniziali per configurare l'ambiente di sviluppo locale e avviare il servizio.

## Prerequisiti

Prima di iniziare, assicurati di avere installato:

- **Go 1.25+** ([download](https://go.dev/dl/))
- **Git** per il controllo versione
- **Docker e Docker Compose** (opzionale, necessari per eseguire via container)

Per i test completi e lo sviluppo con tutte le features, dovrai avere accesso a:
- Account Firebase (per notifiche push)
- API key Stripe (per pagamenti)
- Credenziali Zitadel OIDC (per autenticazione)
- API key Gemini (per generazione immagini e riassunti AI)
- Accesso Area32 (per sync anagrafica)
- Credenziali Zinc Search (per ricerca full-text)

Se stai iniziando, puoi procedere anche senza questi servizi; il sistema usa variabili d'ambiente con default sensati per lo sviluppo locale.

## Clone del Repository

Clona il repository dal progetto GitHub:

```bash
git clone https://github.com/Mensa-Italia/mensa_online.git
cd mensa_online
```

## Setup Variabili d'Ambiente

### Creazione del file .env

Crea un file `.env` nella root del progetto:

```bash
touch .env
```

### Variabili Minime per Avvio Locale

Per avviare il servizio in sviluppo sono necessarie solamente queste variabili. La tabella seguente mostra quelle di cui hai **bisogno assoluto** per far partire il server:

| Variabile | Descrizione | Valore di Default (dev) |
|-----------|-------------|------------------------|
| `PASSWORD_UUID` | UUID per la collection password | `474a6581-7b01-4752-ab42-4f6539efabfe` |
| `PASSWORD_SALT` | Salt per hashing password | `PROVA` |
| `DEBUG` | Abilita modalità debug | (non necessaria) |

Se non specifichi queste variabili nel file `.env`, il sistema userà i valori di default e il server si avvierà comunque.

### Configurazione Completa

Per utilizzare tutte le features del progetto (notifiche push, pagamenti, generazione immagini, ecc.) leggi la pagina **[Configuration](./Configuration.md)** dove troverai l'elenco completo di tutte le variabili d'ambiente disponibili.

## Avvio Locale in Sviluppo

### Build e Run

Il comando principale per avviare il servizio in modalità sviluppo è:

```bash
go run ./main/main.go serve
```

Questo comando:
- Scarica le dipendenze (se necessario)
- Compila e avvia il server sulla porta `:8080`
- **Abilita le migrazioni automatiche** quando eseguito via `go run`
- Carica le variabili d'ambiente dal file `.env` (se presente)

### Accesso all'Admin UI

Una volta che il server è avviato, puoi accedere all'admin UI di PocketBase all'indirizzo:

```
http://localhost:8080/_/
```

Qui puoi:
- Gestire gli utenti amministratori
- Visualizzare e modificare le collezioni del database
- Accedere ai log
- Gestire le impostazioni globali

## Primo Avvio: Migrazioni Automatiche

Quando avvii il progetto via `go run ./main/main.go serve`, il sistema rileva automaticamente se stai usando il comando direttamente (non il binario compilato) e **abilita le migrazioni automatiche** dal directory `./migrations/`.

Questo significa che:
- Lo schema del database viene aggiornato automaticamente
- Le migrazioni vengono applicate in ordine
- Non è necessario eseguire alcun comando manuale di migrazione

Se in futuro creerai migrazioni nuove, verranno applicate automaticamente al prossimo avvio con `go run`.

## Avvio via Docker

### Build Locale

Se preferisci eseguire il servizio in un container Docker, puoi buildare l'immagine localmente:

```bash
docker build -t mensa_app:local .
docker run -p 8080:8080 \
  -e PASSWORD_UUID=474a6581-7b01-4752-ab42-4f6539efabfe \
  -e PASSWORD_SALT=PROVA \
  -v mensa_data:/pb/main/pb_data/ \
  mensa_app:local
```

Il volume `mensa_data` persiste il database SQLite e i file uploadati in `/pb/main/pb_data/`.

### Uso dell'Immagine Pre-compilata

Mensa Italia fornisce un'immagine Docker pre-compilata su GitHub Container Registry. Per usarla:

```bash
docker pull ghcr.io/mensa-italia/mensa_app_database:main
docker run -p 8080:8080 \
  -e PASSWORD_UUID=474a6581-7b01-4752-ab42-4f6539efabfe \
  -e PASSWORD_SALT=PROVA \
  -v mensa_data:/pb/main/pb_data/ \
  ghcr.io/mensa-italia/mensa_app_database:main
```

### Docker Compose

Se usi Docker Compose con Traefik (come in produzione), puoi usare il file `compose.yaml` fornito. Assicurati di impostare le variabili d'ambiente richieste:

```yaml
services:
  mensa_app_server:
    image: ghcr.io/mensa-italia/mensa_app_database:main
    environment:
      - PASSWORD_UUID=${PASSWORD_UUID}
      - PASSWORD_SALT=${PASSWORD_SALT}
    volumes:
      - mensa_data:/pb/main/pb_data/
```

Avvia con:

```bash
docker-compose up -d
```

## Struttura del Repository

Una panoramica rapida della struttura del progetto:

```
mensa_online/
├── main/                          # Punto di ingresso e bootstrap PocketBase
│   ├── main.go                   # Inizializzazione server e route
│   ├── api/                      # Custom API endpoints
│   ├── crons/                    # Task pianificati in background
│   ├── hooks/                    # Hook sugli eventi dei record
│   ├── links/                    # Deep-link handler
│   └── utilities/                # Endpoint .well-known
│
├── tools/                         # Librerie e utility condivise
│   ├── env/                      # Caricamento variabili d'ambiente
│   ├── aipower/                  # Generazione immagini AI
│   ├── aitools/                  # Riassunti AI
│   ├── cdnfiles/                 # Gestione file S3
│   ├── notification/             # Notifiche push Firebase
│   ├── zauth/                    # Autenticazione Zitadel
│   └── ...                       # Altre utility
│
├── migrations/                    # Migrazioni database (applicate automaticamente)
├── pb_public/                     # File statici serviti da /_/
└── Dockerfile                     # Multi-stage build Go → Alpine
```

Per una panoramica dettagliata dell'architettura, consulta la pagina **[Architecture Overview](./Architecture-Overview.md)**.

## Esecuzione di Lint e Build

### Lint

Il progetto usa `golangci-lint` per verificare la qualità del codice. Per eseguire il linter:

```bash
golangci-lint run ./...
```

Se non hai golangci-lint installato, puoi scaricarlo seguendo le istruzioni su [golangci-lint.run](https://golangci-lint.run/usage/install/).

### Build

Per compilare il binario standalone:

```bash
go build -o mensa_app ./main
./mensa_app serve
```

Per un build ottimizzato per produzione:

```bash
CGO_ENABLED=1 GOOS=linux GOARCH=amd64 go build -o mensa_app ./main
```

## Troubleshooting del Primo Avvio

Se riscontri problemi durante l'avvio locale, consulta la pagina **[Troubleshooting & FAQ](./Troubleshooting-and-FAQ.md)** per:

- Errori comuni e soluzioni
- Come resetare il database locale
- Problemi di porta già in uso
- Errori di dipendenze Go
- Configurazione delle variabili d'ambiente

## Prossimi Step

Una volta che il server è in esecuzione:

1. Accedi all'admin UI su `http://localhost:8080/_/`
2. Leggi la documentazione delle **[API](./API-Reference.md)**
3. Consulta la pagina **[Configuration](./Configuration.md)** per configurare servizi esterni
4. Esplora la **[Architecture Overview](./Architecture-Overview.md)** per comprendere il design del progetto

---

**Hai problemi?** Apri una issue su GitHub o consulta la pagina [Troubleshooting & FAQ](./Troubleshooting-and-FAQ.md).
