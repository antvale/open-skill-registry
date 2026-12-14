# 05 — Interoperabilità e discovery agentica

Stato: design API 0.1. I nomi di endpoint e tool sono del progetto, non standard MCP.

## Standard adottati

1. [Agent Skills](https://agentskills.io/specification): directory con SKILL.md avente frontmatter YAML name e description; scripts/references/assets opzionali. Il file canonico della piattaforma contiene metadati aggiuntivi; l'export usa solo campi ammessi dallo standard e un manifest separato. Nome skill e directory coincidono; metadata stringhe dove richiesto.
2. [Model Context Protocol](https://modelcontextprotocol.io/specification): protocollo JSON-RPC per connettere client LLM a dati e strumenti. Versione stabile di riferimento osservata 2026-07-28; pin e compatibilità vanno verificati in sviluppo. Esporre server remoto su HTTPS con Streamable HTTP, lifecycle/negoziazione, paginazione e autorizzazione secondo la revisione supportata. MCP non implica installazione universale o indicizzazione automatica.
3. [OpenAPI](https://spec.openapis.org/oas/): contratti HTTP/JSON (proposta OAS 3.1.x per compatibilità SDK; valutare 3.2 prima dell'implementazione). Pubblicare documento OpenAPI versionato, esempi e SDK generabili; JSON Schema per payload e card.
4. Metadati pubblici SEO: canonical URL, HTML accessibile indicizzabile, sitemap e JSON-LD con tipo Schema.org appropriato (es. TechArticle/HowTo solo quando applicabile). Non promettere indicizzazione da ogni AI. Manifest catalogo JSON e feed per aggiornamenti progettati come API OSR, non come standard universali.

## REST API proposta

Base path /api/v1; GET per lettura idempotente, POST/PATCH per azioni con autenticazione. Identificatori opachi; paginazione a cursore; versioni esplicite; errori machine-readable; ETag/If-Match per draft e Idempotency-Key per azioni mutanti.

| Metodo e percorso | Descrizione |
|---|---|
| GET /categories | Tassonomia e localizzazioni |
| GET /skills?q=&category=&seniority=&certification_status=&grade=&tier=&language=&cursor= | Ricerca ibrida; pubblico e filtri |
| GET /families/{id}/skills | Varianti della famiglia |
| GET /skills/{id} | Card corrente pubblica; link versioni |
| GET /skills/{id}/versions | Storico pubblicato |
| GET /skills/{id}/versions/{version} | Dettaglio autorizzato; metadata anche per premium |
| GET /skills/{id}/versions/{version}/exports | Link ai formati, digest, licenza, scope |
| GET /skills/{id}/versions/{version}/exports/{format} | Download, controllo entitlement e revoche |
| GET /certificates/{id} | Stato, grado, policy, scope, digest, validità, revoche |
| POST /skills | Crea skill e draft |
| PATCH /skills/{id}/drafts/{draftId} | Modifica bozza con concurrency |
| POST /skills/{id}/drafts/{draftId}/submit | Congela versione e invia a moderation |
| POST /review-requests | Richiesta certificazione versione esplicita |
| POST /review-requests/{id}/decisions | Decisione step autorizzata |
| POST /reports | Segnalazione |
| GET /me/entitlements | Diritti dell'utente corrente |

Status HTTP indicativi: 200/201, 400 (validazione), 401 (auth), 403 (scope/diritti), 404 (risorsa non visibile), 409/412 (concorrenza), 429. Per premium senza diritto, card pubblica espone requiresEntitlement e link alla pagina acquisto, senza payload. I prezzi e le licenze effettive sono definiti dall'offerta; nessuna richiesta GET innesca acquisti o installazioni.

## Server MCP

Tool di sola lettura proposti per MVP:

| Tool | Input principale | Output |
|---|---|---|
| search_skills | query, categoryIds, seniority, grade, certifiedOnly, accessTier, language, cursor | Card summary e score; versione e status attuali |
| get_skill | skillId, version (consigliata esplicita), language | Card, prerequisiti, contenuto autorizzato, provenance |
| list_skill_versions | skillId, cursor | Versioni, deprecazioni, certificazioni |
| get_certificate | certificateId | Stato, validità, digest, scope e issuer |
| get_skill_export | skillId, version, format | URL temporaneo se autorizzato, digest, expiry, MIME, licenza |

Risorse MCP opzionali: documenti con URI stabile osr://skills/{id}/versions/{version}; resources/list e resources/read secondo capabilities supportate. Un client deve poter usare tool di discovery senza conoscere l'ID. Il tool di download non installa né esegue nulla. Esporre metadata dei tool con schemi validati e annotazioni read-only se supportate; no trust basato sulle sole annotazioni.

Accesso pubblico metadata: anonimo/rate-limited tramite API e, se supportato, endpoint MCP pubblico senza contenuti riservati. Endpoint MCP protetto per contenuti con entitlement: OAuth conforme alla specifica MCP della versione scelta, token audience e scope validati; niente token pass-through, niente token in URL. Se client non supporta auth prevista usare REST o flusso interattivo autorizzato. Separare endpoint pubblico e protetto se necessario.

Gli agenti devono trattare i risultati come dati non attendibili fino a verifica, controllare stato e digest prima dell'uso, rispettare licenza/entitlement, chiedere conferma per azioni con effetti reali. Lo scope di un certificato non delega privilegi. MCP registry: candidare il server pubblico una volta operativo e conforme ai requisiti di registrazione, non registrare ora un endpoint inesistente.

## Export contract

| Formato | Scopo | Contenuto |
|---|---|---|
| Markdown .md | Umani, RAG, manuali | Card + istruzioni + fonti e disclaimer |
| Canonical .json | API, indicizzazione, integrazione | JSON Schema versionato, metadata, contenuto consentito |
| Plain prompt .txt | Incolla in agenti/chat | Istruzione contestuale delimitata con limiti, versione e provenienza |
| Agent Skills .zip | Client compatibili | directory slug/SKILL.md, references/assets consentiti, manifest OSR |
| PDF | Lettura/stampa (post-MVP) | Render del Markdown, certificazione/status con data |
| JSONL bulk | Ricerca/analisi (post-MVP) | Solo record licenziati ed autorizzati |

Export di un caso non equivale a skill pronta per esecuzione: l'opzione Agent Skills è abilitata soltanto se esiste un adattamento validato per quell'uso e coperto dalle evidenze/licenza. Niente script aggiunti automaticamente. Payload premium e allegati privati esclusi dai repository pubblici e dai feed.

Ogni export include origin_version, format, generated_at, export_digest, source_artifact_digest, license, certificate scope/status al tempo di generazione e link per verifica live. Header HTTP Content-Type/Content-Disposition corretti. Se una trasformazione cambia il significato o traduce una procedura oltre scope, non trasferire il badge automaticamente. Revoca blocca ulteriori download quando policy lo richiede; copie offline non sono revocabili tecnicamente: includere avviso e status endpoint.

## Esempio bundle (solo illustrativo)

```
skill-slug/
  SKILL.md
  references/
    limitations.md
  osr-manifest.json
```

```yaml
---
name: skill-slug
description: Guide a user through a documented, applicable workflow and explain limitations.
metadata:
  osr-version: "0.1.0"
  osr-certification: "C0"
---
```

Seguono istruzioni, prerequisiti, stop criteria, fonti e richiamo alla verifica dello stato; metadata non ha valore probatorio, serve il certificate endpoint con digest verificato.
