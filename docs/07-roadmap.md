# 07 — Roadmap, test e decisioni

Stato: backlog di prodotto iniziale; stime e date non impegnate.

## Fasi con criteri di uscita

| Fase | Delivery | Exit criteria |
|---|---|---|
| 0 — Baseline | Repo, RFC Markdown, primo caso, decision log | Scope, nome, policy, licenze e stack discussi |
| 1 — Catalogo | Web, auth OIDC, DB, categorie, skill card, versioni, editor draft, moderazione, ricerca full-text | Visitatore trova skill; contributor crea e propone nuova versione; rilascio immutabile |
| 2 — Trust | Workflow multigateway, ruoli e accreditamento, evidenze, audit, badge e sospensioni | C0 visibile, C1–C3 solo dopo gate corretti; revoca efficace |
| 3 — Agent access | Ricerca ibrida, export Markdown/JSON/ZIP, REST OpenAPI e MCP read-only | Due client indipendenti scoprono/recuperano versione autorizzata, filtri e digest verificabili |
| 4 — Marketplace | Offerte free/premium, checkout sandbox, entitlement, commerce governance | Nessuna fruizione premium senza diritto; no vendita come certificato dopo revoca; revisione legale e security prima di live |
| 5 — Scale | Localizzazioni, feedback, monitoraggio, firme, feed, integrazioni, dominio aggiuntivo | Benchmark, backup restore, audit e rischio per dominio, rollout verificato |

MVP funzionale = fasi 1–3. Fase 4 necessaria per prodotto commerciale, non per il primo prototipo. Evitare microservizi prematuri.

## Acceptance test essenziali

- Ricerca: query italiana e inglese sullo stesso intento; filtro famiglia/categoria/seniority/certificazione/tier combina correttamente; status stale non espone revocata. Valutare top-5 relevance su set giudicato manualmente e confrontare solo FTS vs hybrid.
- Contributor: non autenticato non crea draft; due editor con stale ETag ricevono conflitto; proposta di terzi non sovrascrive una release. Nuova versione non eredita certificato.
- Workflow: autore non può self-approve; due gate non contano la stessa persona quando policy richiede indipendenza; approvazione senza quorum o dopo modifica digest fallisce; reviewer senza accreditamento idoneo non approva.
- Status: certificato scaduto non è CERTIFIED vigente; revoca immediata nega download secondo policy e aggiorna card/API/MCP; audit storico leggibile da ruoli autorizzati.
- Export: Markdown/JSON/ZIP rappresentano stessa versione; digest verificato; frontmatter Agent Skills valido; bundle non include file privati; archivi malformati e prompt con istruzioni sospette non sono eseguiti. 
- Premium: metadata libero, body protetto; GET non compra; token di altro utente non ottiene artefatto; webhook duplicato non duplica entitlement; dati protetti assenti da vettori pubblici, sitemap, snippet e cache.
- Sicurezza: test XSS, SSRF, traversal, upload malware, IDOR, rate limit, rollback e backup restore. Threat model aggiornato per agenti e marketplace.
- Accessibilità: tastiera, contrasto, screen reader, mobile, focus, form errors; i18n testo/UI e separazione lingua contenuto.
- Tracciabilità: test rieseguibili, review del codice, migrazioni DB testate, nessun segreto in Git.

## Decisioni proposte (ADR backlog)

ADR-001: modular monolith + PostgreSQL prima di architettura distribuita.
ADR-002: separare publication_status, certification_status, grade, seniority, access_tier.
ADR-003: versioni e certificazioni content-addressed; nuova release non eredita certificazione.
ADR-004: REST + MCP e formato Agent Skills; i custom fields OSR restano nel manifest.
ADR-005: zero automatic execution of user packages; payload untrusted.
ADR-006: C2/C3 eleggibili a premium, free sempre possibile; nessun pagamento per approvazione positiva.
ADR-007: repository pubblico per codice/documentazione/dati aperti, private storage per premium/evidenza sensibile.

## Prossimo incremento consigliato

Progettare UX del catalogo e dettaglio card, definire JSON Schema + ER diagram fisico, implementare mock UI con dati seed (informatica e casa), scegliere identity provider e policy di moderazione, aprire issues per i gate. Validare il caso pilota e raccogliere un secondo caso informatico non aziendale. Nessun rilascio pubblico di una skill fino a licenza, controlli e policy configurati. 
