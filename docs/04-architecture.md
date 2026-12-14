# 04 — Architettura tecnica

Stato: proposta architetturale, non infrastruttura provisionata.

## Target logico

```mermaid
flowchart LR
  H[Human users] --> WEB[Web application]
  A[Agent clients] --> MCP[MCP server]
  A --> API[REST API]
  WEB --> API
  MCP --> API
  API --> AUTH[OIDC identity and policy]
  API --> DB[(PostgreSQL)]
  API --> SEARCH[Hybrid search]
  SEARCH --> DB
  API --> STORE[(Versioned object storage)]
  API --> JOB[Worker and outbox]
  JOB --> SCAN[Validation and scanning]
  JOB --> SEARCH
  JOB --> NOTIFY[Notifications]
  JOB --> EXPORT[Export and signing]
  EXPORT --> STORE
  API --> CERT[Workflow and certification]
  CERT --> DB
  API --> PAY[Commerce adapter - later]
  PAY --> DB
```

## Technology choices (proposte)

- Web: Next.js + TypeScript, SSR per catalogo pubblico/SEO, responsive, i18n italiano/inglese, WCAG 2.2 AA come target, CSP.
- API: Python FastAPI, Pydantic e OpenAPI. Dominio modulare (catalog, taxonomy, contributor, review, certificate, search, entitlement); modular monolith per MVP.
- DB PostgreSQL con tabelle relazionali, migrazioni Alembic, full-text IT/EN e pgvector per embedding. Non introdurre motore esterno prima di benchmark che lo giustifichi.
- Search: query ibrida lexical + vector, filtri SQL policy-safe prima del ranking, reciprocal rank fusion come proposta, deduplica versioni, ranking controllabile e benchmark multilingue. Indice separato per campi pubblici; niente payload premium/private in embedding/snippet pubblici.
- Object storage S3-compatible: staging privato, scansione/quarantine, artefatti immutabili con SHA-256, URL temporanei per utenti autorizzati, manifest export. DB è source of truth di visibilità/entitlement.
- Worker: outbox transaction + coda gestita, job idempotenti per scansione, export, embedding, notifiche e revocation events.
- Server MCP sottile sopra stesse API/policy; no bypass con credenziali di servizio.
- Identity OIDC, scopes e RBAC/ABAC, MFA approvatori. Nessuna password nel DB applicativo se identity provider esterno.
- CI/CD GitHub Actions, docker per sviluppo, IaC dopo decisione cloud. Ambienti dev/staging/prod separati; test e migrazioni prima del rollout.

## Flusso di pubblicazione

Contributor crea draft → upload in staging → validazione schema/file e scansioni → submit con digest → moderazione → pubblicazione autorizzata → evento outbox → generazione export e indicizzazione metadati pubblici. Per certificazione, il workflow registra gate e decisione finale sullo stesso digest; indice e badge aggiornati tramite evento. La visibilità e la validità si ricontrollano online prima di consegnare dettagli e artefatti (l'indice può essere temporaneamente stale).

## Sicurezza e integrità

- Contenuto di skill e prompt sempre untrusted. Non caricare automaticamente istruzioni nel contesto privilegiato né eseguire script; distinguere istruzioni della piattaforma e contenuto recuperato. Richiedere revisione/scoping al client, isolamento e least privilege per eventuale esecuzione futura.
- Package allowlist, limite dimensioni e profondità, protezione ZIP-slip e zip bomb, scanner malware/segreti, codice static analysis, quarantena allegati. Sanitizzazione Markdown/HTML per evitare XSS e SSRF in fetch esterni; egress controllato.
- Version pinning, digest su bundle e singolo export; certificazione legata a digest; firma verificabile proposta in fase successiva con chiavi custodite e revoca. Non chiamare "firmato" un oggetto che contiene solo hash.
- Autorizzazione per oggetto e azione (IDOR), tenant se introdotti, accesso reviewer limitato al dominio/task, impedire author self-approval. Log audit tamper-evident a regime (MVP append-only con permessi DB separati).
- Rate limits, anti-spam, moderazione e report; limiti spesa embedding, rate limit differenziati per machine clients.
- Webhook pagamenti futuri: verifica autenticità, idempotency key e riconciliazione; niente carte salvate direttamente.
- Privacy by design: minimizzazione, retention definita, cookie non necessari previa gestione consenso, cancellazione e anonimizzazione secondo policy, allegati privati mai esportati per default. Review legale necessaria prima di produzione; non rivendicare conformità senza verifica.

## Osservabilità e obiettivi non vincolanti

Log strutturati con trace ID (senza contenuto premium/PII), metriche errori/ranking/certification lead time/downloads, alert su mismatch digest e revoca, dashboard e runbook. Obiettivi MVP da validare sotto carico: p95 query catalogo < 1s per dataset pilota; disponibilità target 99.5% mensile; propagazione indice < 60s; accesso revocato negato immediatamente dal source of truth. Backup automatici e restore test; RPO/RTO da concordare. Nessun SLO contrattuale finché non misurato.

## Decisioni aperte

Hosting e region, identity provider, modello embedding (privacy e licenza), storage, firma, billing, costi, policy reviewer, separazione dati per organizzazioni. Scegliere sulla base di prototipo e threat model, non vincolare il progetto a un vendor ora.
