# 06 — Accesso, modello economico e licenze

Stato: proposta, nessun prezzo o contratto approvato.

## Regola fondamentale

Il sito è aperto per consultazione del catalogo, discovery agentica e contributi previa registrazione. Il registro non è necessariamente tutto open source: apertura della piattaforma, licenza dei contenuti e costo sono dimensioni separate. L'offerta pubblica non espone materiale proprietario. La possibilità di monetizzare dipende dalla policy e dal livello di verifica, non dal semplice status o dalla seniority.

## Matrice proposta (da approvare)

| Grado effettivo | Free | Premium |
|---|---|---|
| C0 non certificata | Sì se superata moderazione | No nel modello iniziale |
| C1 certificata | Sì | No inizialmente, rivalutabile |
| C2 certificata | Sì | Sì, se eleggibile e licenza compatibile |
| C3 certificata | Sì | Sì, se eleggibile e licenza compatibile |

C2/C3 possono essere gratuite. Nessun costo richiesto per ottenere un verdetto positivo; eventuali costi di esame/servizi devono essere trasparenti e indipendenti dall'esito. Domini con restrizioni possono escludere vendita e download anche se certificati. In caso di scadenza/revoca, offerta sospesa e stato pubblico aggiornato; gestione degli acquirenti esistenti, aggiornamenti e rimborsi da definire prima di attivare pagamenti.

## Flusso commerce (post-MVP)

Offerta legata a skill/versione e licenza di utilizzo. Card mostra prezzo, valuta, eventuali limiti di aggiornamento e condizioni prima della scelta. Utente autenticato sceglie acquisto esplicito, PSP elabora pagamento, webhook verificato e idempotente crea entitlement, download verifica entitlement ed eleggibilità. Non gestire direttamente numeri di carta. Per gli agenti, la mancanza di diritto produce metadata e rinvio al checkout umano; nessun tool MCP acquista automaticamente.

Proposta iniziale: licenza per singolo utente, diritto a versioni/aggiornamenti chiaramente dichiarati. In futuro piani team, subscription o bundle con condizioni distinte. No tariffa, ripartizione ricavi, IVA o commissione definite. Registrare importi in minor units e currency ISO 4217; tenere storico offerta, ordine, transazione, rimborso ed entitlement.

## Licenze, IP e fiducia

- Ogni contributo deve avere dichiarazione di titolarità/autorizzazione, provenienza e licenza esplicita prima di pubblicare. Il progetto non sceglie unilateralmente licenze dell'autore.
- Possibili opzioni da validare: codice Apache-2.0 o MIT; contenuti aperti CC BY 4.0 o altra licenza compatibile; payload premium con licenza commerciale. Le licenze specifiche non sono ancora applicate ai file di questa RFC, in attesa di decisione del titolare.
- Un contenuto già distribuito con licenza aperta non viene reso esclusivo retroattivamente; la piattaforma può offrire servizi a pagamento senza restringere diritti già concessi.
- Non caricare codice o materiali aziendali/coperti da NDA, documenti di terzi o dati personali senza diritto/consenso appropriato. Allegati delle review privati, soltanto sintesi pubblica redatta.
- Attribution, processo dispute/takedown, moderazione, policy di contenuti, condizioni d'uso e gestione delle contestazioni da definire con consulenza competente. Nessun claim di conformità o accreditamento giuridico implicito.
- Separare revenue/marketing da workflow tecnico, pubblicare criteri e audit. Certificazione, rating, prezzo e sponsorizzazione non sono intercambiabili.
