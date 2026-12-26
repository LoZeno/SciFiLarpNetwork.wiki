🇬🇧 [English version](Web-Messages) · [Torna alla panoramica](App-web)

# Messaggi

![La lettura di un messaggio e l'invio di una risposta](images/it/messages-happy-path.webp)

La posta di un personaggio che ha fatto l'accesso: i messaggi che arrivano nella sua [casella](Glossario#casella) su questa rete e quelli che invia da lì. Si apre con il pulsante **Messaggi** nella [home del personaggio](Web-Home-del-personaggio), che mostra anche quanti messaggi sono da leggere, o da [**Navigazione**](App-web#spostarsi-nellapp). In ogni pagina, un [avviso](App-web#lavviso-di-nuovi-messaggi-e-notizie) in alto dice quando arriva un messaggio.

Da preparare prima: una [casella](Gestione-Giocatori-e-personaggi#caselle) aperta per il personaggio su questa rete. Senza, il pulsante **Messaggi** non compare. Per scegliere i destinatari da un elenco, aggiungerli ai [Contatti](Web-Contatti). Per inviare dei file, metterli nell'[Archivio](Web-Archivio).

![La casella di un personaggio](images/it/messages-1-inbox.png)

## I controlli

| Controllo | Che cosa fa |
| --- | --- |
| **In arrivo** | Mostra i messaggi arrivati, dal più recente. Se ce ne sono da leggere, dice quanti, per esempio **In arrivo · 2 da leggere**. |
| **Inviati** | Mostra i messaggi inviati da questa casella, dal più recente |
| I messaggi | Il titolo, chi l'ha inviato (**Da:**) o a chi è andato (**A:**), e la data e l'ora. **Da leggere** segna un messaggio non ancora aperto. Un lucchetto segna un messaggio cifrato, con il suo [livello](Glossario#livello-di-cifratura). Fare clic su un messaggio per aprirlo. |
| **Pagina precedente** / **Pagina successiva** | Ogni pagina mostra 20 messaggi. I pulsanti compaiono quando ce ne sono di più, con **Pagina 1 di 3** in mezzo. |
| **Scrivi messaggio** | Apre un nuovo messaggio. Se c'è un messaggio non inviato, il pulsante dice **Continua il messaggio** e lo riapre. |

## Leggere un messaggio

1. Fare clic su un messaggio nell'elenco. Si apre davanti all'elenco, che diventa più scuro.
2. Leggere chi l'ha inviato (**Da:**), quando (**Inviato:**), il testo e gli eventuali **Allegati** sotto.
3. Fare clic su **Chiudi**, oppure accanto al riquadro, o premere Esc per tornare all'elenco.

![Un messaggio ricevuto con un allegato](images/it/messages-2-message.png)

Aprire un messaggio ricevuto lo segna come letto: il segno **Da leggere** sparisce, e i numeri su **In arrivo** e sul pulsante della home scendono.

| Pulsante | Che cosa fa |
| --- | --- |
| **Rispondi** | Scrive una risposta al mittente: vedi [Rispondere a un messaggio](#rispondere-a-un-messaggio). Solo sui messaggi ricevuti. |
| **Aggiungi ai contatti** | Aggiunge il mittente ai contatti: vedi [Aggiungere il mittente ai contatti](#aggiungere-il-mittente-ai-contatti). Solo sui messaggi ricevuti. |
| **Salva in Archivio** | Copia il messaggio nell'Archivio: vedi [Salvare un messaggio o un file nell'Archivio](#salvare-un-messaggio-o-un-file-nellarchivio) |
| **Nascondi** | Toglie il messaggio da questo elenco: vedi [Nascondere un messaggio](#nascondere-un-messaggio) |
| **Chiudi** | Torna all'elenco |

Un messaggio ricevuto mostra il mittente solo con l'indirizzo della casella, mai con il nome del personaggio. Non mostra mai chi altro l'ha ricevuto. Solo i propri messaggi inviati elencano i destinatari.

La vista **Inviati** mostra ogni indirizzo com'era scritto quando il messaggio è stato inviato. Non cambia se quella casella viene rinominata in seguito, e non dice mai se il messaggio è arrivato.

![I messaggi inviati da una casella](images/it/messages-4-sent.png)

Ricaricando la pagina restano la vista, la pagina e il messaggio aperto.

## Nascondere un messaggio

1. Aprire il messaggio, in **In arrivo** o in **Inviati**.
2. Fare clic su **Nascondi**.
3. Fare di nuovo clic su **Nascondi** nell'avviso, oppure su **Annulla** per tenerlo.

![L'avviso prima di nascondere un messaggio](images/it/messages-7-hide.png)

L'elenco dice **Il messaggio è stato nascosto.** Un messaggio nascosto sparisce da questo elenco per sempre e non conta più tra quelli da leggere. Le copie degli altri non cambiano, e gli organizzatori possono ancora leggerlo nell'[app di gestione](Gestione-Messaggi).

## Scrivere un messaggio

1. Fare clic su **Scrivi messaggio**. Si apre un **Nuovo messaggio**.
2. Aggiungere i **Destinatari**:
   - Scrivere un indirizzo in **Indirizzo 1**, nella forma `#account@rete`, per esempio `#rin@core-planets`.
   - Fare clic su **Aggiungi destinatario** per un altro campo indirizzo.
   - Fare clic su **Scegli contatto** per scegliere qualcuno dai contatti: vedi [Scegliere i contatti come destinatari](#scegliere-i-contatti-come-destinatari).
   - Fare clic su **Rimuovi destinatario** accanto a un destinatario che non si vuole.
3. Scrivere il **Titolo**, fino a 128 caratteri.
4. Scrivere il **Testo**, fino a 10.000 caratteri. I pulsanti sopra formattano il testo, come nei [Contatti](Web-Contatti#formattare-le-note). Non si possono aggiungere immagini e video.
5. Se serve, [allegare dei file](#allegare-file) dell'Archivio.
6. Fare clic su **Invia**, o su **Cifra e invia** per [cifrare il messaggio](#cifrare-un-messaggio).

![Un nuovo messaggio con un contatto e un allegato](images/it/messages-3-compose.png)

L'app dice **Il tuo messaggio è stato inviato.** e il messaggio compare in **Inviati**. Dopo una risposta, lo dice dentro il messaggio a cui si è risposto. Un messaggio inviato non si può modificare né ritirare.

Un messaggio può avere fino a 200 destinatari. Una casella raggiunta più di una volta, per esempio con un contatto e con il suo indirizzo scritto a mano, riceve il messaggio una volta sola.

L'app non dice mai se un indirizzo esiste o se il messaggio è arrivato. Risponde allo stesso modo per ogni indirizzo scritto correttamente. È voluto: altrimenti i giocatori potrebbero usarla per scoprire quali indirizzi esistono.

## Scegliere i contatti come destinatari

1. Nel messaggio, fare clic su **Scegli contatto**.
2. Scrivere in **Cerca nei contatti** per trovarlo prima.
3. Fare clic sul contatto. Compare tra i **Destinatari** con il suo nome e il suo indirizzo.

Un contatto aggiunto da un messaggio ricevuto segue la casella di quel mittente: il messaggio la raggiunge anche dopo che è stata rinominata. Un contatto aggiunto a mano va al suo indirizzo così com'è scritto. Vedi [Contatti](Web-Contatti#contatti-che-seguono-un-mittente).

## Allegare file

1. Nel messaggio, fare clic su **Allega file**. **Scegli un file** mostra l'Archivio.
2. Fare clic su una cartella per aprirla, poi sul file. Un file già allegato non si può scegliere di nuovo.
3. Per togliere un file, fare clic su **Rimuovi allegato** accanto al file.

Un messaggio può portare fino a 5 file. Le cartelle non si possono allegare.

Finché non si fa clic su **Invia**, il messaggio indica solo il file, che quindi parte com'è in quel momento. Poi il messaggio conserva una sua copia: modificare o eliminare il file nell'Archivio in seguito non cambia niente nel messaggio. I destinatari possono leggere ogni file e salvarlo nel proprio Archivio.

Quando un file è cifrato, o si trova in una cartella cifrata, **Invia** avvisa: nel messaggio gli hacker potrebbero leggerlo più facilmente. Fare clic su **Invia comunque**, o su **Torna al messaggio** per cambiarlo.

![L'avviso su un file protetto](images/it/messages-10-protected-file.png)

## Cifrare un messaggio

Un messaggio cifrato è più difficile da hackerare. Chi lo riceve lo legge come sempre. Serve l'aiuto di un personaggio esperto di sicurezza informatica, sul suo dispositivo, sulla stessa rete.

1. Scrivere il messaggio e fare clic su **Cifra e invia**.
2. Mostrare il codice QR a chi aiuta, o dirgli il **Codice di richiesta**. Lo apre nella sua pagina [Computer](Web-Computer-it). Chi ha un'abilità con **Accesso alla sicurezza informatica** fa invece clic su **Approva da solo**.
3. Quando ha finito, la pagina dice il livello del messaggio, e nomina i file allegati più protetti di così.
4. Fare clic su **Cifra e invia**.

![Il livello del messaggio, prima dell'invio](images/it/messages-11-encrypt-and-send.png)

**Torna al messaggio** permette di cambiare il messaggio e conserva l'aiuto ricevuto, per 5 minuti. **Chiudi** vi rinuncia. In entrambi i casi il messaggio resta com'era scritto, e non parte niente.

Chi invia e chi riceve il messaggio vede un lucchetto con il suo livello. Non cambia mai.

![Un messaggio cifrato in arrivo](images/it/messages-12-encrypted.png)

## Rispondere a un messaggio

1. Aprire un messaggio ricevuto e fare clic su **Rispondi**. Si apre **Rispondi al messaggio**.
2. Il mittente è già il destinatario, e il titolo è `Re:` seguito dal titolo del messaggio. Si possono cambiare entrambi e aggiungere altri destinatari.
3. Scrivere il **Testo** e fare clic su **Invia**.

Finché il destinatario resta quello già scritto, la risposta raggiunge la casella del mittente anche se nel frattempo è stata rinominata. Se si cambia l'indirizzo, la risposta va all'indirizzo scritto. Non c'è la risposta a tutti: aggiungere da soli gli altri destinatari.

Se c'è già un messaggio non inviato con del testo, l'app chiede **Hai un messaggio non inviato. Vuoi scartarlo e scrivere la risposta?**

- **Scarta il messaggio** butta via il messaggio non inviato e apre la risposta.
- **Apri il mio messaggio** torna invece al messaggio non inviato.

## Tenere o scartare un messaggio non inviato

- **Chiudi** chiude il riquadro e tiene il messaggio. Il pulsante nell'elenco dice allora **Continua il messaggio**. Il messaggio resta anche passando ad altre pagine.
- **Scarta il messaggio** butta via il messaggio.

Un messaggio non inviato resta solo su questo dispositivo, e solo finché il personaggio è collegato. Sparisce quando il personaggio esce o la sessione termina, e quando si ricarica la pagina del browser. Prima di ricaricare, il browser chiede conferma.

## Salvare un messaggio o un file nell'Archivio

- **Salva in Archivio** in fondo a un messaggio salva il suo titolo e il suo testo come un nuovo file.
- **Salva in Archivio** dentro un allegato salva solo quel file.

L'app dice **Una copia è stata salvata all'inizio del tuo Archivio.** La copia va all'inizio dell'[Archivio](Web-Archivio) di questa rete e conserva le immagini e i video dell'originale. Se c'è già un file con lo stesso nome, la copia prende un numero, per esempio `Cargo manifest (2)`. Ogni clic fa una copia in più.

Quando il messaggio è cifrato, l'app prima avvisa: la copia non è cifrata. Fare clic su **Salva comunque** per continuare.

![L'avviso prima di copiare un messaggio cifrato](images/it/messages-13-copy-warning.png)

Quando l'Archivio è pieno, l'app dice **Il tuo Archivio è pieno. Elimina qualcosa per fare spazio.**

## Aggiungere il mittente ai contatti

1. Aprire un messaggio ricevuto e fare clic su **Aggiungi ai contatti**.
2. Il **Nome** è già scritto con il nome della casella del mittente, per esempio `shadow`, mai con il nome del personaggio. Cambiarlo se si vuole.
3. L'**Indirizzo** è quello del mittente. Qui non si può cambiare.
4. Se serve, aggiungere delle **Note**.
5. Fare clic su **Salva**.

![Aggiungere ai contatti il mittente di un messaggio](images/it/messages-5-add-to-contacts.png)

L'app dice **Il mittente è stato aggiunto ai tuoi contatti.** Il nuovo contatto segue la casella del mittente: se quella casella viene rinominata, il contatto mostra il nuovo indirizzo, e i messaggi la raggiungono ancora.

### Quando l'indirizzo è già tra i contatti

Se un contatto con lo stesso indirizzo è stato aggiunto a mano, il salvataggio dice **Questo indirizzo è già tra i tuoi contatti. Vuoi invece collegare quel contatto a questo mittente?**

![La proposta di collegare un contatto al mittente](images/it/messages-6-link-contact.png)

- **Collega a questo mittente** tiene il nome e le note di quel contatto, e gli fa seguire la casella del mittente. L'app dice **Il tuo contatto ora segue questo mittente.**
- **Annulla** lascia il contatto com'è.

## Quando un messaggio non parte

Il messaggio resta com'è stato scritto, e l'app segna che cosa non va. Correggere e fare di nuovo clic su **Invia**.

| Che cosa dice l'app | Che cosa fare |
| --- | --- |
| **Scrivi ogni indirizzo come #account@rete, senza spazi.** L'indirizzo mostra **Controlla questo indirizzo.** | Correggere l'indirizzo, o rimuoverlo |
| **Un contatto scelto è cambiato o non esiste più. Rimuovilo e scegli di nuovo.** Il contatto mostra **Questo contatto è cambiato o non esiste più.** | Fare clic su **Rimuovi destinatario**, poi su **Scegli contatto** e sceglierlo di nuovo |
| **Un file allegato non esiste più. Rimuovilo e invia di nuovo.** Il file mostra **Questo file non esiste più.** | Fare clic su **Rimuovi allegato** |
| **Scegli almeno un destinatario.** | Aggiungere un destinatario |
| **Il tuo messaggio è già stato inviato. Vuoi inviare anche questo?** | Vedi sotto |

![Un messaggio con un indirizzo scritto male](images/it/messages-9-invalid-address.png)

Se la connessione cade durante l'invio, fare di nuovo clic su **Invia**. Se il primo messaggio non era arrivato, il messaggio parte adesso, una volta sola. Se era arrivato, l'app chiede **Il tuo messaggio è già stato inviato. Vuoi inviare anche questo?**

- **Invia anche questo** invia di nuovo il messaggio, com'è adesso.
- **Scarta il messaggio** lo butta via.

Se il pannello è stato chiuso prima della risposta, l'elenco dice **Il tuo messaggio non è stato inviato. Premi Continua il messaggio per vedere perché.** Quando l'app non sa se il messaggio è partito, dice **Il tuo messaggio potrebbe non essere stato inviato. Premi Continua il messaggio per controllare.** Questi avvisi restano finché non si riapre il messaggio o non si chiudono.

## Nuovi messaggi

I nuovi messaggi compaiono nell'elenco senza ricaricare la pagina, e i numeri da leggere su **In arrivo** e sul pulsante della home si aggiornano. Se la connessione cade, l'elenco si ricarica quando torna. Un messaggio non inviato resta.

Su un telefono, l'elenco occupa tutta la larghezza:

![La casella su un telefono](images/it/messages-8-inbox-phone.png)

## Da sapere

- La posta appartiene alla casella del personaggio su questa rete. Su un'altra rete lo stesso personaggio ha un'altra casella, con altri messaggi.
- Se gli organizzatori chiudono la casella mentre il personaggio è collegato, la pagina dice **Questo personaggio non ha una casella in questa rete.**
- Gli organizzatori possono leggere tutti i messaggi, allegati compresi, nell'app di gestione: vedi [Messaggi inviati dai giocatori](Gestione-Messaggi#messaggi-inviati-dai-giocatori).
