# Mensa Online — Wiki

Benvenuto nella documentazione tecnica di **mensa_online**, il backend Go basato su [PocketBase](https://pocketbase.io/) che alimenta l'infrastruttura digitale di Mensa Italia: anagrafica soci, eventi, SIG, pagamenti, documenti con riassunti AI, notifiche push, timbri, e-commerce e molto altro.

Questa wiki è il punto di ingresso per sviluppatori, manutentori e integratori.

---

## Indice

### Per iniziare

- **[Getting Started](Getting-Started)** — Prerequisiti, clone, variabili d'ambiente minime, avvio locale e via Docker.
- **[Architecture Overview](Architecture-Overview)** — Architettura generale, diagrammi, componenti principali e flusso richieste.
- **[Configuration](Configuration)** — Elenco completo delle variabili d'ambiente, configurazione PocketBase, secrets management.

### Riferimento tecnico

- **[API Reference](API-Reference)** — Tutti gli endpoint HTTP: `/api/payment`, `/api/cs`, `/api/position`, route speciali, well-known OAuth, MCP.
- **[Database Schema](Database-Schema)** — 35 collezioni, viste, relazioni, diagramma ER, migrazioni.
- **[Authentication & Authorization](Authentication-and-Authorization)** — PocketBase auth, Zitadel OIDC, flow MCP OAuth, app esterne, firma payload.
- **[Background Jobs & Hooks](Background-Jobs-and-Hooks)** — Cron scheduler, hook sui record, goroutine di bootstrap.
- **[External Integrations](External-Integrations)** — Stripe, Printful, Gemini, Firebase, Zitadel, Area32, Tolgee, Zinc, S3, Unsplash.

### Operations

- **[Deployment](Deployment)** — Immagine Docker, pipeline CI/CD, Traefik, persistenza, rollback.
- **[Troubleshooting & FAQ](Troubleshooting-and-FAQ)** — Problemi comuni, errori integrazioni, debug mode, FAQ.

### Contribuire

- **[Contributing Guidelines](Contributing-Guidelines)** — Workflow Git, convenzioni di codice, aggiunta di route/hook/migrazioni, segnalazione vulnerabilità.

---

## Stack tecnologico

| Componente | Tecnologia |
|---|---|
| Linguaggio | Go 1.25.9 |
| Framework | PocketBase 0.35 (SQLite embedded) |
| Container | Docker (Alpine multi-stage) |
| Registry | `ghcr.io/mensa-italia/mensa_app_database` |
| Reverse proxy | Traefik (HTTPS auto) |
| Identity | Zitadel OIDC · Area32 legacy |
| Pagamenti | Stripe |
| E-commerce | Printful |
| AI | Google Gemini (testo + immagini) |
| Notifiche | Firebase Cloud Messaging |
| Ricerca | Zinc Search |
| i18n | Tolgee |
| Storage | S3-compatible (presigned URL) |

---

## Link utili

- Repository principale: [github.com/Mensa-Italia/mensa_online](https://github.com/Mensa-Italia/mensa_online)
- Issues: [github.com/Mensa-Italia/mensa_online/issues](https://github.com/Mensa-Italia/mensa_online/issues)
- Container image: `ghcr.io/mensa-italia/mensa_app_database:main`
- PocketBase docs: [pocketbase.io/docs](https://pocketbase.io/docs/)
