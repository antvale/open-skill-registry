# 03 — Governance e workflow di certificazione

Stato: policy di riferimento 0.1, da approvare per dominio.

## Due workflow distinti

Il controllo di pubblicabilità è obbligatorio per contenuti pubblici; la certificazione approfondita è facoltativa. Un contenuto C0 non è automaticamente insicuro, ma non ha verifica indipendente. La pubblicazione è distinta da approvazione certificativa e dalla concessione di diritti economici.

```mermaid
stateDiagram-v2
  [*] --> DRAFT
  DRAFT --> SUBMITTED: freeze snapshot
  SUBMITTED --> CHANGES_REQUESTED: triage
  SUBMITTED --> REJECTED: non ammissibile
  SUBMITTED --> PUBLISHED: moderation passed
  CHANGES_REQUESTED --> DRAFT: nuova versione candidata
  PUBLISHED --> SUSPENDED: segnalazione critica
  SUSPENDED --> PUBLISHED: review risolta
  PUBLISHED --> ARCHIVED: deprecazione
  SUSPENDED --> ARCHIVED
```

```mermaid
stateDiagram-v2
  [*] --> NOT_REQUESTED
  NOT_REQUESTED --> IN_REVIEW: freeze scope + evidence
  IN_REVIEW --> CHANGES_REQUESTED: gate KO
  IN_REVIEW --> DENIED: non conforme
  CHANGES_REQUESTED --> IN_REVIEW: nuovo snapshot con nuova review
  IN_REVIEW --> CERTIFIED: tutti i gate + approvatore finale
  CERTIFIED --> EXPIRED: validità conclusa
  CERTIFIED --> REVOKED: nuova evidenza o violazione
  EXPIRED --> IN_REVIEW: nuova richiesta
  REVOKED --> IN_REVIEW: nuova richiesta motivata
```

La policy per dominio può impedire il rilascio C0 in caso di alto rischio. Le transizioni di riesame operano su nuove richieste e certificati, mai cancellando lo storico. Se revocata, una versione può essere sospesa immediatamente; se scaduta non viene mostrata come attualmente certificata o venduta come tale.

## Livelli proposti e gate

| Livello | Revisione minima | Evidenza | Esito |
|---|---|---|---|
| C0 Community | Moderazione + controlli automatici | Fonte/autodichiarazione e limiti | Pubblicabile se policy lo consente; non certificata |
| C1 Technical reviewed | Revisore tecnico indipendente + certifier distinto | Coerenza, fonti, completezza, prerequisiti e limiti | Certificato interno di revisione documentale |
| C2 Validated | C1 + secondo reviewer indipendente con test/evidenze riproducibili + certifier | Test case, risultato osservato, condizioni di applicabilità | Certificato interno di validazione |
| C3 Expert assured | C2 + specialista accreditato per dominio, safety review obbligatoria e approvatore finale indipendente | Validazione rappresentativa del dichiarato scope e risk controls | Certificazione interna di livello avanzato |

Non si impone C1 come prerequisito sequenziale storico di C2: un singolo percorso C2 soddisfa tutti i gate di C1 e gli ulteriori gate richiesti. La policy configura quorum, ruoli, competenze/dominio, sequenza/parallelo, scadenze, evidenze ed escalation; due reviewer devono essere persone distinte. La certificazione è valida soltanto per contenuto, versione, traduzioni, condizioni e scope indicati. Conflitto di interessi => ricusazione e ri-assegnazione; l'autore non approva la propria skill.

## Step approvativi

1. Submit con snapshot immutabile e richiesta grado/scope; validazione campi, licenza, fonti, scansione file, segreti/dati personali, rischio.
2. Triage moderator: categoria, classificazione del rischio, eleggibilità e policy applicabile; può richiedere modifiche o negare.
3. Review tecnica: controlla correttezza, prerequisiti, riproducibilità, stop criteria, fonti, specificità dell'esperienza; proposta di seniority.
4. Review di validazione: se richiesta, strategia di test, evidenze indipendenti e limiti; documentare fallimenti. Nessun test pericoloso imposto a utenti.
5. Safety / compliance: obbligatoria per HIGH/RESTRICTED e C3; blocca se rischio non mitigabile, diritti incerti o contenuto illecito/pericoloso.
6. Decisione finale: verifica quorum e indipendenza, firma/approvazione, motivazione, digest, validità, policy applicata. Potere di veto safety non aggirabile da admin ordinario.
7. Monitoraggio: report, aggiornamento, riesame, scadenza, sospensione e revoca. Notificare gli utilizzatori registrati e pubblicare stato tramite API/MCP.

Ogni step registra actor, ruolo verificato, decisione APPROVE/REQUEST_CHANGES/REJECT, rationale, timestamp, scope e riferimenti alle evidenze, con audit append-only. Bozze/review private non sono nel catalogo; pubblicare solo motivazioni sintetiche redatte senza dati personali.

## Quality rubric

Controlli valutati PASS/FAIL/N/A motivato per: chiarezza, fonti, fatto vs ipotesi, completezza, prerequisiti, ripetibilità, risultati, limiti, sicurezza, compatibilità, licenze, privacy e packaging. Gate obbligatorio FAIL blocca emissione; nessuna media numerica può compensarlo. Un rating community non può modificare lo stato certificativo.

## Revisori e reclami

Accreditamento per domain e competenze documentate, revocabile, con validità e audit. Processo di ricorso con reviewer non coinvolto nella prima decisione. Conservare cronologia e motivazioni; gestione dati personali separata. Definire SLA e durata certificazioni per categoria (non fissati in questa RFC). C0 deve riportare visibilmente "non certificata"; C1–C3 non possono usare marchi o accreditamenti professionali non posseduti.
