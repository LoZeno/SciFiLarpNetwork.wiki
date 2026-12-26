🇬🇧 [English version](Management-Messages) · [Torna alla panoramica](App-di-gestione)

# Messaggi

I personaggi si scambiano **messaggi di gioco**, da una delle loro [caselle](Glossario#casella) alle caselle degli altri. In questa schermata gli organizzatori possono leggere tutti i messaggi e inviarne a nome di qualsiasi personaggio: per esempio una soffiata misteriosa da un personaggio non giocante, o un ordine di missione.

I messaggi hanno bisogno di personaggi con caselle come mittente e destinatari, quindi creare prima i [giocatori e personaggi](Gestione-Giocatori-e-personaggi) e le loro [caselle](Gestione-Giocatori-e-personaggi#caselle). La schermata si apre con **Messaggi** nell'elenco di navigazione.

![La schermata Messaggi](images/it/messages-1-list.png)

## Come sono mostrate le caselle

L'app mostra una casella con il numero progressivo e il nome del personaggio e l'[indirizzo della casella](Glossario#indirizzo-della-casella), per esempio `2 - Vex Tarn [#vex-tarn@core-worlds]`. I personaggi archiviati sono segnati con **(Archiviato)**.

## Chi riceve un messaggio

Se un messaggio raggiunge un destinatario si decide una volta sola, al momento dell'invio. Un destinatario riceve il messaggio solo se:

- la sua casella è aperta;
- il suo personaggio non è archiviato; e
- il personaggio del mittente e quello del destinatario hanno almeno una rete in comune. Conta anche la rete predefinita, e anche una rete disattivata.

Un destinatario non raggiunto resta sul messaggio, segnato **Non recapitato**. Gli altri destinatari ricevono comunque il messaggio. Una casella aperta più tardi non riceve mai i messaggi precedenti.

## I controlli

| Controllo | A cosa serve |
| --- | --- |
| Casella di ricerca e **Cerca** | Trova un personaggio per nome o numero, per vedere solo i messaggi che ha ricevuto. |
| Casella del personaggio (dopo una ricerca) | Scegliere il personaggio di cui vedere i messaggi ricevuti. |
| **Casella** | Per il personaggio scelto: **Tutte le caselle**, oppure una casella per vedere solo i messaggi che ha ricevuto. Le caselle chiuse sono segnate **(chiusa)**. |
| **Solo non recapitati** | Mostra solo i messaggi che non hanno raggiunto tutti i destinatari. Funziona con o senza un personaggio scelto. |
| **Tutti i messaggi** | Mostra di nuovo i messaggi di tutti i personaggi. |
| Elenco dei messaggi | 50 messaggi per pagina, dal più recente, ognuno con ora, mittente, titolo, numero di destinatari e, se alcuni non sono stati raggiunti, quanti. Fare clic su uno per leggerlo. |
| **Precedente** / **Successiva** | Passa da una pagina all'altra. |
| **Nuovo** | Scrive un nuovo messaggio. |
| **Rispondi** | Risponde al messaggio selezionato. |
| **Libreria multimediale** | Apre la [Libreria multimediale](Gestione-Libreria-multimediale), le immagini e i video che i messaggi possono mostrare. |
| **Messaggio** (lato destro) | Il messaggio selezionato: titolo, mittente, ora, l'amministratore che l'ha inviato (oppure **Inviato dal giocatore**), i destinatari, il **Livello di cifratura** se un giocatore [l'ha cifrato](Web-Messaggi#cifrare-un-messaggio), il testo e gli eventuali **Allegati**. Un destinatario non raggiunto mostra il suo indirizzo seguito da **Non recapitato**. |
| **Apri l'originale** | Compare quando il messaggio è una risposta: apre il messaggio a cui risponde. |

L'elenco si aggiorna da solo quando qualcuno invia un nuovo messaggio. Se la connessione si interrompe, una nota lo segnala mentre l'app si ricollega.

## Leggere i messaggi di un personaggio

1. Scrivere parte del nome o del numero del personaggio nella casella di ricerca e fare clic su **Cerca**.
2. Scegliere il personaggio nella casella che compare. L'elenco ora mostra solo i messaggi ricevuti da quel personaggio.
3. Per vedere una sola casella, sceglierla in **Casella**. Scegliere **Tutte le caselle** per vederle di nuovo tutte.

   ![Solo i messaggi ricevuti da una casella di un personaggio](images/it/messages-2-filtered.png)

4. Fare clic su **Tutti i messaggi** per tornare a tutti i messaggi.

## Trovare i messaggi non recapitati

Spuntare **Solo non recapitati**. L'elenco mostra solo i messaggi con almeno un destinatario segnato **Non recapitato**. Serve per notare, per esempio, una casella da aprire, o personaggi che hanno bisogno di una rete in comune.

![Solo i messaggi che non hanno raggiunto tutti i destinatari](images/it/messages-5-undelivered.png)

Togliere la spunta per vedere di nuovo tutti i messaggi.

## Inviare un nuovo messaggio

1. Fare clic su **Nuovo**. Si apre la finestra Nuovo messaggio.

   ![La finestra Nuovo messaggio](images/it/messages-3a-new-top.png)

2. Sotto **Trova un personaggio**, scrivere parte di un nome o di un numero e fare clic su **Cerca**.
3. Fare clic su un personaggio nei risultati. Se il personaggio ha più di una casella, sceglierne una in **Casella**; se ne ha una sola, viene scelta da sé. Un personaggio senza caselle non può inviare né ricevere messaggi.
4. Poi fare clic su:
   - **Imposta come mittente** per inviare da quella casella. La casella del mittente deve essere aperta; oppure
   - **Aggiungi destinatario** per aggiungere quella casella ai destinatari.
5. Ripetere la ricerca per ogni destinatario. Un messaggio può avere fino a 200 destinatari. Per toglierne uno, selezionarlo in **Destinatari** e fare clic su **Rimuovi destinatario**.
6. Controllare i destinatari. Un destinatario che il messaggio non raggiungerebbe mostra il motivo sotto il nome: **Non recapitato: personaggio archiviato**, **casella chiusa** o **nessuna rete in comune**. Si può inviare lo stesso: gli altri destinatari ricevono il messaggio.
7. Scrivere il **Titolo**.
8. Scrivere il **Testo**. Si può formattare con i pulsanti sopra la casella di testo e aggiungere immagini (vedi [Scrivere testo formattato](Gestione-Notizie#scrivere-testo-formattato)). L'**Anteprima** a destra mostra il messaggio come lo vedranno i giocatori.
9. Fare clic su **Salva** per inviare il messaggio.

Se si è partiti da un elenco filtrato su una casella, o su un personaggio con una sola casella, quella casella è già tra i destinatari.

Se qualcosa non va, la finestra mostra l'errore e resta aperta. Salvare di nuovo non invia mai lo stesso messaggio due volte.

## Rispondere a un messaggio

1. Selezionare il messaggio nell'elenco.
2. Fare clic su **Rispondi**. La finestra è già compilata:
   - il mittente è la casella che si sta guardando, oppure una casella che ha ricevuto il messaggio (solo se è aperta);
   - il destinatario è la casella che ha inviato l'originale;
   - il titolo inizia con `Re: `.

   ![La finestra Rispondi al messaggio](images/it/messages-4-reply.png)

3. Cambiare ciò che serve, scrivere il testo e fare clic su **Salva**.

## Messaggi inviati dai giocatori

Anche i giocatori inviano messaggi, dalla schermata **Messaggi** dell'[app web](Web-Messaggi). Compaiono nello stesso elenco. Al posto di un amministratore, i dettagli riportano **Inviato dal giocatore**.

Un giocatore può allegare fino a 5 file del suo [Archivio](Web-Archivio). Il messaggio conserva una copia di ogni file com'era al momento dell'invio, quindi modificare o rimuovere il file in seguito non cambia nulla. Sotto il testo, **Allegati** mostra ogni copia con il suo titolo e il suo testo, immagini e video compresi. Gli allegati si possono solo leggere: gli amministratori non possono allegare file.

Un'immagine o un video mostrato da un messaggio o da un allegato non può mai essere rimosso dalla [Libreria multimediale](Gestione-Libreria-multimediale).

I messaggi non possono essere modificati né eliminati dopo l'invio.
