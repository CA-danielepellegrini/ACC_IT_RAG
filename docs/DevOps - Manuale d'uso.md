# Manuale d'Uso: Portale Azure DevOps

## 1. Benvenuti nel Portale Accessi
Il portale **Azure DevOps** è il punto di accesso aziendale self-service che ti permette di richiedere, gestire e approvare i permessi (come l'accesso in Lettura o in Scrittura) sui progetti e sui repository di codice della nostra azienda. 

Questo manuale è pensato per aiutarti a navigare la piattaforma e comprendere i flussi di approvazione.

## 2. Navigazione e Identità
Una volta effettuato l'accesso, il portale ti riconoscerà automaticamente. In alto a destra troverai sempre il tuo **Nome e Cognome**, oltre alla tua matricola aziendale. Qualsiasi azione compirai all'interno della piattaforma sarà associata a te e il sistema mostrerà sempre in chiaro le identità dei tuoi colleghi con cui interagirai.

## 3. Come Richiedere l'Accesso a un Progetto
Se hai bisogno di accedere a un nuovo progetto, la procedura è semplice e completamente digitale:
1. **Cerca il Progetto**: Vai nella sezione dedicata ("Richiedi Accesso") e usa la barra di ricerca. Puoi cercare il progetto per nome, per codice identificativo dell'applicazione o inserendo direttamente il link del repository.
2. **Scegli il Livello di Accesso**: Una volta trovato il progetto, seleziona se ti serve un permesso di sola lettura (`Read-only`) o se devi poter modificare il codice (`Contributor`).
3. **Richiesta per te o per un collega**: Puoi richiedere l'accesso per te stesso, oppure compilare la richiesta "per conto di" un tuo collega (inserendo la sua matricola).
4. **Attesa di Approvazione**: Ogni progetto ha un **Referente IT** (l'Approvatore) assegnato. La tua richiesta verrà inviata direttamente a lui.

## 4. Gestire le proprie Richieste ("I miei Work Items")
Dal menu laterale puoi accedere alla schermata **I miei Work Items**. Qui troverai lo storico di tutte le tue richieste.
Per ogni richiesta (identificata da un comodo codice come `#A000000`) potrai vedere:
- Il nome del progetto e il tipo di permesso richiesto.
- Lo **stato attuale** (es. "Aperto", "Approvato", "Rifiutato").
- L'**Approvatore** a cui è in carico la richiesta. Se hai fatto la richiesta per conto di un collega, vedrai anche per chi l'hai inserita.

## 5. Area Approvatori (Per i Referenti IT)
Se sei il **Referente IT** (Owner) di un'applicazione, riceverai le richieste di accesso direttamente nella sezione **Approvazioni**.
- **Notifiche immediate**: Appena un collega richiede l'accesso a un tuo progetto, vedrai comparire un "bollino rosso" sulla campanella delle notifiche in alto a destra. Non serve aggiornare la pagina!
- **Dettagli Chiari**: Nella tua scrivania di approvazione vedrai esattamente chi ha inserito la richiesta ("Inserita da") e per chi è destinato l'accesso ("Per Conto Di"), con nomi e cognomi in chiaro.
- **Automazione**: Appena approvi la richiesta cliccando l'apposito pulsante, il sistema aggiungerà in automatico l'utente tra i membri autorizzati di quel progetto, senza che tu debba fare nient'altro.

## 6. Regole di Sicurezza e Risoluzione dei Problemi
- **Posso auto-approvarmi una richiesta?**
  No, per ragioni di sicurezza aziendale (Segregation of Duties) il sistema blocca qualsiasi tentativo in cui il richiedente (o il beneficiario) sia anche l'Approvatore del progetto. Riceverai un messaggio di errore se provi a fare una richiesta per un progetto che gestisci tu stesso.
- **Ho inserito la matricola di un collega ma ricevo l'errore "Utente Inesistente"**
  Assicurati di aver digitato correttamente la matricola aziendale esatta. Il sistema accetta solo matricole di colleghi ufficialmente censiti e registrati in anagrafica. Se la matricola è errata, la richiesta non può proseguire.
- **Perché vedo "N/A" al posto del nome di un collega?**
  Se il profilo del collega non è ancora stato aggiornato con nome e cognome, vedrai solamente la sua matricola o il suo indirizzo email temporaneamente.
