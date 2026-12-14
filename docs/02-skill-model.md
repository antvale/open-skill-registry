# 02 — Dati, tassonomia e Knowledge Card

Stato: schema concettuale 0.1; implementazione JSON Schema prevista.

## Concetti ortogonali

| Dimensione | Valori proposti | Significato |
|---|---|---|
| Seniority skill | JUNIOR, INTERMEDIATE, SENIOR, EXPERT | Competenze, complessità, autonomia richieste a chi applica la procedura |
| Stato pubblicazione | DRAFT, SUBMITTED, CHANGES_REQUESTED, PUBLISHED, SUSPENDED, ARCHIVED, REJECTED | Visibilità e ciclo di vita della versione |
| Stato certificazione | NOT_REQUESTED, IN_REVIEW, CHANGES_REQUESTED, CERTIFIED, DENIED, EXPIRED, REVOKED | Esito del flusso di verifica |
| Grado certificazione | C0 (non certificata), C1 (technical review), C2 (validated), C3 (expert assured) | Profondità della verifica; C1–C3 soltanto con stato CERTIFIED vigente |
| Tipo accesso | FREE, PREMIUM | Diritti economici |
| Rischio | LOW, MEDIUM, HIGH, RESTRICTED | Rischio potenziale dell'applicazione; policy di pubblicazione |
| Tipo contenuto | CASE_STUDY, PROCEDURE, AGENT_SKILL, CHECKLIST, PROMPT | Forma di conoscenza; esportabilità variabile |

I codici C1–C3 sono convenzioni interne del progetto, non standard esterni; non indicano una certificazione accreditata. La seniority non è una misura di verità. Junior può essere C3; Senior può essere C0. Un'autodichiarazione dell'autore è evidenza, non certificato.

## Tassonomia

Category: id stabile, parent_id, slug, label localizzate, descrizione, policy_id, active.
Esempio: home → plumbing → drainage; technology → data-engineering → orchestration.
SkillFamily: id, slug, category_id, intent, related_family_ids; raggruppa approcci e varianti dello stesso obiettivo.
Skill: id, slug, family_id, owner_id, created_at, variant_label; contiene una o più SkillVersion. Una famiglia può includere skill a livelli di complessità e con approcci diversi.

## Entità logiche

- User / Organization / RoleAssignment / ReviewerAccreditation (domain, qualification, valid_until).
- SkillFamily / Skill / SkillVersion (version semver, parent, author, published_at, metadata, artifact_digest, policy_version).
- Evidence (id, version_id, kind, public_summary, private_ref, source_url, consent, collected_at, visibility).
- ReviewRequest / ReviewStep / ReviewDecision (reviewer, scope, decision, rationale, timestamp, evidence_ids, conflict_declared).
- Certificate (version_id, artifact_digest, grade, scope, issued_at, valid_until, policy_version, issuer, revoked_at, status, signature_ref).
- Offer / Entitlement / Order / PaymentEvent (separati dai contenuti).
- Report / ModerationAction / AuditEvent / DownloadEvent.
- ExportArtifact (version_id, format, digest, object_key, export_version).
- SearchDocument (public fields, embedding_model_version, updated_at) derivato e ricostruibile.

Relazioni: Category 1:N SkillFamily; SkillFamily 1:N Skill; Skill 1:N SkillVersion; SkillVersion 1:N Evidence e ReviewRequest; ReviewRequest 1:N ReviewStep e ReviewDecision; SkillVersion 1:N Certificate storico (solo uno vigente per scope e grado). Identificatori pubblici opachi, ID interni non esposti. Certificato e download legati al digest esatto della versione.

## Campi della card canonica

Esempio illustrativo JSON (non schema definitivo):

```json
{
  "schemaVersion": "0.1",
  "skillId": "home-plumbing-solidified-grease",
  "familyId": "home-plumbing-drainage",
  "slug": "solidified-grease-removal",
  "version": "0.1.0",
  "title": {"it": "Scarico cucina: rimozione di grassi solidificati", "en": "Kitchen drain: solidified grease removal"},
  "category": ["home", "plumbing", "drainage"],
  "tags": ["clog", "grease", "pressure-washer", "drain-snake"],
  "type": "CASE_STUDY",
  "seniority": "SENIOR",
  "seniorityAssessment": "PROPOSED",
  "publicationStatus": "DRAFT",
  "certification": {"status": "NOT_REQUESTED", "grade": "C0", "validUntil": null, "certificateId": null},
  "access": {"tier": "FREE", "price": null, "currency": null},
  "license": null,
  "risk": "HIGH",
  "riskAssessment": "PROPOSED",
  "languages": ["it", "en"],
  "provenance": {"evidenceType": "SELF_REPORTED", "independentValidation": false},
  "prerequisites": ["Accesso allo scarico", "Compatibilità di materiali e strumenti verificata"],
  "limitations": ["Geometria esatta e pressione utilizzata sconosciute", "Non generalizzare il risultato"],
  "formats": ["markdown", "json"],
  "compatibility": {"agentSkillsExport": false},
  "updatedAt": "2026-12-14"
}
```

Per ogni versione sono inoltre richiesti: problema/obiettivo, contesto, input, attrezzatura, procedura, tentativi falliti, risultato osservato o atteso distinti, criteri di verifica, condizioni di stop, rischio residuo, fonti, licenza e attribution. Formati disponibili sono dichiarati solo se effettivamente generati. Per skill premium, l'anteprima non include il corpo protetto.

## Versionamento e invarianti

- SemVer (proposta): patch per correzioni non sostanziali, minor per estensioni compatibili, major per comportamento/requisiti incompatibili. Il server assegna/valida il numero.
- Bozza modificabile; submit congela lo snapshot e il digest. Modifiche dopo submit creano una nuova versione candidata. Le release non sono sovrascritte.
- Una nuova versione non eredita automaticamente il certificato della precedente; anche una patch richiede decisione documentata o policy di riesame proporzionata.
- Una precedente versione certificata può rimanere scaricabile e vigente finché non scaduta, sospesa, revocata o resa inapplicabile.
- Stato pubblico, grado e date derivano dalle decisioni, mai dal valore dichiarato dall'autore. Entitlement e certificazione sono controllati lato server.
- Lingue tradotte sono versione/artefatto con review coerente; non dichiarare certificata una traduzione non coperta dal certificato.
