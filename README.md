# Open Skill Registry (OSR)

**Stato: concept / RFC 0.1 — 14 dicembre 2026.** Nome provvisorio; nessun servizio, certificazione o marketplace è ancora operativo.

OSR è una piattaforma pubblica di conoscenza procedurale, destinata a persone e agenti AI, non limitata all'informatica. Un contributo può essere un caso sperimentato, un metodo, una procedura o un pacchetto di Agent Skills. La community può proporre, migliorare e sottoporre a revisione procedure di ambiti diversi: tecnologia, casa, bricolage, formazione e altri domini.

## Principi

- Discovery pubblica, ricerca full-text e semantica, filtri per categoria, complessità, lingua, rischio, certificazione e prezzo.
- Registrazione per contributi e revisioni; accesso anonimo al catalogo e alle risorse free pubbliche compatibilmente con licenza e limiti di servizio.
- Versioni immutabili, fonti ed evidenze, workflow di approvazione configurabile per dominio e livello richiesto.
- Seniority della skill distinta dalla qualifica dell'autore, dal livello di certificazione e dal prezzo.
- Nessun certificato implicito: la certificazione di piattaforma riguarda una versione e uno scope verificati; non equivale a una qualifica professionale o a garanzia universale.
- Contenuti free e premium, senza vendere il badge: un pagamento non modifica l'esito della revisione.
- Interoperabilità: Agent Skills, Markdown, JSON, ZIP; API HTTP documentate con OpenAPI e server MCP per discovery e accesso autorizzato.
- Provenienza, sicurezza, licenze, accessibilità e trasparenza delle decisioni.

## Documentazione iniziale

| Documento | Contenuto |
|---|---|
| [Visione e requisiti](docs/01-product-requirements.md) | Attori, percorsi, UX e MVP |
| [Modello skill e tassonomia](docs/02-skill-model.md) | Entità, card, categorie, livelli, versioni |
| [Certificazione e governance](docs/03-certification-governance.md) | Stati, approvatori, controlli, revoca |
| [Architettura tecnica](docs/04-architecture.md) | Componenti, stack proposto, flussi, sicurezza |
| [Interoperabilità agentica](docs/05-agent-interoperability.md) | API, MCP, formati ed export |
| [Accesso e marketplace](docs/06-access-marketplace.md) | Free/premium e diritti |
| [Roadmap e test](docs/07-roadmap.md) | Milestone e acceptance criteria |
| [Caso pilota](examples/kitchen-drain-grease-removal.md) | Knowledge Card reale, non certificata |

## Stato e decisioni da confermare

La documentazione è una baseline di design, non un'implementazione. Le tecnologie e i livelli di certificazione descritti come proposte possono evolvere. In particolare: nome del progetto, licenze di codice/contenuto, modello commerciale, regole di accreditamento dei revisori, giurisdizione, hosting, dominio web e policy per domini ad alto rischio devono essere approvati dal titolare del progetto.

Un repository pubblico contiene documentazione, schemi, codice e contenuti con licenza aperta; non deve contenere segreti, dati personali non autorizzati o payload premium.
