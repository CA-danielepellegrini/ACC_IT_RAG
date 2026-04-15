# Specifiche Operative e Funzionali del Portale CMDB (Configuration Management Database)

Il sistema CMDB (Configuration Management Database) costituisce l'anagrafica centrale degli asset IT aziendali. Questo documento ne descrive l'architettura logica, i processi di governance e le modalità di interazione, fornendo una base di conoscenza strutturata per l'integrazione in sistemi di recupero informazioni (RAG).

---

## 1. Definizione e Rilevanza Strategica del CMDB

In un'istituzione finanziaria, la gestione degli asset IT è un prerequisito fondamentale per la continuità operativa e la conformità normativa. Il CMDB funge da deposito centralizzato per i **Configuration Items (CI)**, ovvero le entità logiche e fisiche che compongono l'infrastruttura tecnologica. 

### 1.1 Funzione di "Single Source of Truth"
L'applicativo centralizza informazioni precedentemente frammentate, eliminando l'uso di repository non strutturati (come fogli di calcolo isolati). Questa centralizzazione permette di:
- Identificare univocamente ogni applicativo attraverso codici standardizzati.
- Mappare le relazioni di responsabilità tra i dipartimenti Business e IT.
- Fornire dati certi per la gestione degli incidenti e la pianificazione dei cambiamenti.

---

## 2. Obiettivi e Scopo del Sistema

L'applicativo è progettato per soddisfare tre pilastri fondamentali della governance IT aziendale:

### 2.1 Integrità dei Dati e Compliance Normativa
La precisione dei dati applicativi è soggetta a stringenti requisiti di audit. Il portale implementa controlli transazionali che garantiscono la tracciabilità completa di ogni variazione. Ogni modifica ai record applicativi è documentata, motivata e soggetta a un processo di approvazione formale, assicurando la produzione di un log storico immutabile per scopi di compliance.

### 2.2 Reattività Operativa (Incident & Discovery)
In presenza di criticità tecniche, il CMDB consente l'identificazione immediata del perimetro d'impatto. Attraverso l'associazione tra asset e referenti (Owner), il sistema riduce il tempo medio di risoluzione (MTTR) fornendo contatti certi e dettagli infrastrutturali (es. tipo di deployment) necessari per l'intervento tecnico.

### 2.3 Definizione delle Responsabilità (Owner Mapping)
Il sistema formalizza la distinzione tra l'utilizzo funzionale e la gestione tecnica dell'asset:
- **Business Owner**: Responsabile del processo abilitato dall'applicazione e delle scelte strategiche.
- **IT Owner**: Responsabile della manutenzione, disponibilità e integrità tecnica del software.

---

## 3. Classificazione e Attributi degli Asset (Configuration Items)

Ogni entità nel catalogo è definita da attributi tecnici e organizzativi che ne determinano il comportamento nel sistema.

### 3.1 Codificazione RGP (Registro Generale Prodotti)
Il codice RGP rappresenta la chiave primaria logica del catalogo applicativo.
- **Sistemi Mainframe**: Identificati da una lettera seguita da un numero (es. `A1`). Rappresentano il core transazionale del back-end bancario.
- **Sistemi Dipartimentali**: Identificati da una sequenza numerica di quattro cifre (es. `1001`). Comprendono portali web, app mobile e sistemi gestionali periferici.

### 3.2 Stati del Ciclo di Vita (Lifecycle Status)
Il portale traccia l'evoluzione temporale dell'asset attraverso stati determinanti:
- **ACTIVE**: Asset operativo in produzione, soggetto a manutenzione attiva.
- **RETIRED**: Asset in fase di dismissione; l'utilizzo è limitato e il decommissioning è programmato.
- **DECOMMISSIONED**: Asset rimosso definitivamente; i record rimangono presenti nel log storico ma non sono più operativi.

### 3.3 Parametri di Deployment e Sviluppo
Questi campi definiscono le modalità di erogazione e aggiornamento tecnologico:
- **Deployment**: Distinzione tra architetture a microservizi (**K8S/Kubernetes**) e infrastrutture tradizionali (**VM/Virtual Machine**).
- **Ciclo di Sviluppo**: Classificazione tra flussi di aggiornamento moderni (**DEVOPS**) e cicli di rilascio conservativi (**LEGACY**).

---

## 4. Processo di Change Management e Integrità Transazionale

Il portale implementa un modello di modifica non distruttivo. L'integrità del dato è garantita dall'impossibilità di sovrascrittura diretta da parte degli utenti standard.

### 4.1 Workflow delle Richieste di Modifica
Ogni variazione ai metadati di un CI segue un iter obbligatorio:
1.  **Inizializzazione**: L'utente accede al dettaglio dell'asset e genera una "Richiesta di Modifica" compilando i campi aggiornati.
2.  **Staging (Stato PENDING)**: Il sistema memorizza i dati proposti in un'area temporanea. Il record originale nel catalogo pubblico rimane invariato per garantire la continuità dell'informazione certificata.
3.  **Audit e Validazione**: Un Amministratore valuta la congruenza dei nuovi dati attraverso una vista comparativa che evidenzia puntualmente le discrepanze tra il valore attuale e quello proposto.
4.  **Esecuzione**: L'approvazione scatena un automatismo a livello di database (Trigger) che applica i cambiamenti in modo atomico, aggiornando contemporaneamente lo stato dell'asset e chiudendo la richiesta.

Questo processo assicura che il CMDB sia un sistema verificabile (*auditable*) in ogni fase del suo ciclo di vita.

---

## 5. Modello di Accesso e Gestione dei Ruoli (RBAC)

L'autorizzazione all'interno del portale è regolata da un modello RBAC (Role-Based Access Control) rigoroso.

### 5.1 Utente Standard (USER)
Profilo destinato a Business Owner e operatori. Consente la consultazione del catalogo e l'apertura di richieste di modifica limitate agli asset di propria competenza o di interesse dipartimentale.

### 5.2 Utenza Tecnica (TECHNICAL) e Delega (On-Behalf-Of)
Profilo specializzato per operatori di supporto o amministratori delegati. Include la funzionalità di **Delegation**:
- Consente l'inserimento di richieste per conto di terzi attraverso l'identificazione tramite matricola del delegante.
- Il sistema mantiene un doppio tracciamento: l'identità di chi ha materialmente eseguito l'operazione e l'identità del titolare effettivo della richiesta.

### 5.3 Amministratore di Sistema (ADMIN)
Profilo con permessi di scrittura e supervisione globali. È l'unico ruolo abilitato ad accedere alla sezione "Approvazioni" e a certificare l'aggiornamento dei dati nel catalogo principale.

---

## 6. Utilizzo Operativo e Scenari d'Uso

L'estrazione di valore dal sistema avviene attraverso workflow consolidati:

- **Identificazione Responsabilità**: Localizzazione immediata dell'IT Owner per l'attivazione di ticket di supporto.
- **Gestione Accessi**: Consultazione dei referenti per l'autorizzazione all'uso di sistemi specifici.
- **Reporting e Audit**: Utilizzo dei filtri granulari per la generazione di report sulla distribuzione tecnologica (es. conteggio asset Mainframe vs Dipartimentali).
- **Passaggio di Consegne**: Verifica degli asset associati a una determinata matricola per la riassegnazione degli Owner in fase di turnover del personale.

---

## 7. Architettura per Integrazione RAG e Agenti AI

Le informazioni contenute in questo documento sono strutturate per alimentare un sistema RAG (Retrieval-Augmented Generation). Gli agenti AI che consumano questa documentazione devono attenersi alle seguenti logiche interpretative:

- **Q&A sui Processi**: Rispondere alle domande sul workflow di approvazione citando sempre la fase di "Staging" e il "Trigger di Esecuzione".
- **Disambiguazione Termini**: Utilizzare la definizione di RGP per distinguere tra i diversi tipi di infrastruttura bancaria.
- **Guida ai Ruoli**: Indirizzare l'utente verso il ruolo corretto (nominale o tecnico) in base all'esigenza operativa manifestata.

La precisione delle risposte fornite dall'AI dipende direttamente dalla consistenza dei dati inseriti nel portale, rinforzando il concetto che il CMDB non è solo un software, ma un repository di conoscenza aziendale critica.

---

## 8. Glossario Tecnico-Funzionale

- **Configuration Item (CI)**: Entità minima tracciata nel catalogo (Applicazione).
- **RGP**: Chiave univoca dell'applicativo nel panorama bancario.
- **Delega (On-Behalf-Of)**: Procedura che permette a un utente tecnico di operare in nome di un utente nominale.
- **Trigger**: Script lato database che automatizza l'aggiornamento del catalogo all'approvazione.
- **Row Level Security (RLS)**: Meccanismo di sicurezza che limita la visibilità dei dati in base all'identità dell'utente collegato.

---

*Fine del documento tecnico.*
