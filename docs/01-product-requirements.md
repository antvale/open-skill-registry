# 01 — Product requirements

Stato: proposta iniziale 0.1 | Owner: da nominare

## Problema e obiettivo

Rendere il sapere operativo di persone ed esperti rintracciabile in linguaggio naturale, strutturato, versionato e riusabile dai sistemi agentici. Superare il modello di forum cronologico: la skill è l'unità centrale, non la discussione. La piattaforma documenta anche quando una procedura non è applicabile e quali tentativi hanno fallito.

## Attori e permessi funzionali

| Attore | Capacità |
|---|---|
| Visitatore anonimo | Catalogo pubblico, ricerca, anteprime, download free pubblico |
| Utente registrato | Preferiti, feedback, segnalazioni, acquisti e storico proprie attività |
| Contributor | Crea bozze, allega evidenze, propone una nuova versione anche di una skill altrui; nessuna modifica diretta a release |
| Maintainer | Cura una famiglia di skill, gestisce proposte di modifica e manutenzione |
| Reviewer tecnico | Esamina accuratezza, riproducibilità, prerequisiti e test nel proprio dominio |
| Reviewer safety / compliance | Verifica limiti, sicurezza, trattamento dati e licenze quando richiesto |
| Certifier / approvatore finale | Decide la certificazione dopo i controlli prescritti; indipendente dall'autore |
| Moderator | Gestisce abusi, segnalazioni e sospensioni cautelari |
| Admin piattaforma | Configura tassonomia, policy e ruoli; audit di ogni cambio |
| Agente AI | Cerca, legge metadata/provenienza, recupera versioni e download consentiti mediante MCP/API |

Ruoli cumulabili solo se non violano segregazione dei compiti. I revisori sono accreditati per dominio e possono avere una fascia di competenza; non è lo stesso livello della skill. Login tramite OIDC e MFA obbligatoria per ruoli di approvazione (proposta).

## Funzioni

- Catalogo esplorabile per tassonomia gerarchica, tag e lingue. Le famiglie di skill permettono la navigazione fra varianti Junior, Intermediate, Senior ed Expert.
- Ricerca per parole chiave e intenti, anche cross-language, con filtri per status, livello, grado di certificazione, data verifica, costo, tipo e compatibilità dell'agente.
- Card sintetica con versione, seniority, stato di pubblicazione, stato/livello di certificazione, autore/organizzazione, fonti, evidenza, rischio, licenza, lingua, costo e formati. Vista dettaglio con passi, prerequisiti, condizioni di arresto, limitazioni, test e storico delle versioni.
- Wizard di pubblicazione: categoria → dati e procedura → evidenza → rischio → livello richiesto → licenza e disponibilità. Autosalvataggio draft. Contenuto umano o AI-assisted dichiarato; non è prove di correttezza.
- Modifica collaborativa tramite proposta/versione, diff, assegnazione revisori, commenti, richiesta modifiche, submit e notifiche.
- Pubblicazione community dopo controlli minimi: visibile con etichetta non certificata. Certificazione opzionale separata. Feedback pubblico moderato; recensioni non sostituiscono valutazioni indipendenti.
- Segnalazione errori, sicurezza, plagio e conflitti. Possibilità di sospensione e revoca; nessuna cancellazione silenziosa della cronologia di certificazione.
- Download Markdown, JSON, ZIP standard Agent Skills, prompt testuale e, se previsto, PDF leggibile. Un solo contenuto canonico evita divergenze.
- Dashboard contributor, coda reviewer, pannello admin/policy e audit; marketplace in fase successiva.
- Accesso AI tramite REST e MCP con filtri, version pinning, certificazioni verificabili e controllo entitlement.

## Ricerca: comportamento UX

Input naturale, es. "scarico cucina grassi induriti, prodotti chimici inefficaci". Mostrare risultati indicizzati e semantici con distinzione fra casi reali, procedure generali e pacchetti agentici. Mai classificare automaticamente come certificato un risultato altamente pertinente. Consentire ordinamento per rilevanza, qualità verificata, popolarità e aggiornamento; sponsorship dichiarata e separata. Nessun dato premium o non pubblicato negli snippet.

## Ambiti iniziali

- Informatica / software / data engineering / AI
- Casa / idraulica / manutenzione / bricolage
- Altri domini dopo definizione di policy e copertura reviewer

Disciplina e skill family possono essere multidominio; una categoria non definisce da sola la seniority. Domini regolati o con rischi sostanziali devono essere valutati singolarmente prima dell'apertura.

## MVP e non obiettivi

Obiettivo MVP: ricerca e consultazione, registrazione, contributi/versioni, moderazione, certificazione interna multistep, esportazione Markdown/JSON/ZIP e un server MCP di consultazione in sola lettura. Non sono obiettivi MVP: esecuzione remota del codice utente, garanzia di esito, marketplace con pagamenti live, certificazione legale/professionale, addestramento automatico di LLM. La monetizzazione resta un requisito di roadmap, da implementare dopo policy e controlli.
