🇬🇧 [English version](Web-Contacts) · [Torna alla panoramica](App-web)

# Contatti

![L'aggiunta di un contatto](images/it/contacts-happy-path.webp)

La rubrica di un personaggio che ha fatto l'accesso: gli [indirizzi delle caselle](Glossario#indirizzo-della-casella) di altre persone, ognuno con un nome e delle note. Si apre con il pulsante **Contatti** nella [home del personaggio](Web-Home-del-personaggio), o da [**Navigazione**](App-web#spostarsi-nellapp).

Da preparare prima: una [casella](Gestione-Giocatori-e-personaggi#caselle) aperta per il personaggio su questa rete. Senza, il pulsante **Contatti** non compare.

![I contatti di un personaggio](images/it/contacts-1-list.png)

## Che cosa mostra la pagina

| Parte | Che cos'è |
| --- | --- |
| **Cerca nei contatti** | Mostra solo i contatti che hanno il testo scritto nel nome, nell'indirizzo o nelle note |
| I contatti | Il nome, l'indirizzo e la prima riga delle note di ogni contatto. Fare clic su un contatto per aprirlo. Un elenco lungo si può scorrere. |
| **Aggiungi contatto** | Apre il modulo per un nuovo contatto. È sempre visibile, sotto l'elenco. |

## Aggiungere un contatto

1. Fare clic su **Aggiungi contatto**.
2. Scrivere un **Nome**. Può essere un nome qualsiasi, per esempio un soprannome, fino a 64 caratteri.
3. Scrivere l'**Indirizzo** nella forma `#account@rete`, per esempio `#rin@core-planets`.
4. Se serve, aggiungere delle **Note**, fino a 2.000 caratteri.
5. Fare clic su **Salva**.

![Aggiungere un contatto con delle note](images/it/contacts-2-form.png)

L'app non controlla che l'indirizzo appartenga a qualcuno. È voluto: altrimenti i giocatori potrebbero usarla per scoprire quali indirizzi esistono. Controllare da soli che sia scritto bene.

## Formattare le note

Selezionare del testo e fare clic su un pulsante sopra le **Note**, oppure fare clic su un pulsante e scrivere. Facendo di nuovo clic sullo stesso pulsante si toglie la formattazione. Grassetto e corsivo possono stare insieme: mettendo in grassetto una parte di una frase in corsivo, resta anche in corsivo.

| Pulsante | Che cosa fa |
| --- | --- |
| **Grassetto** | Mette il testo in **grassetto**: `**testo**` |
| **Corsivo** | Mette il testo in *corsivo*: `*testo*` |
| **Titolo** | Trasforma la riga in un titolo: `## Titolo` |
| **Elenco puntato** | Inizia un elenco con i punti: `- voce` |
| **Elenco numerato** | Inizia un elenco numerato: `1. voce` |

L'**Anteprima** mostra il risultato mentre si scrive. Su un telefono, usare le schede **Scrivi** e **Anteprima** per passare dall'una all'altra.

![Il modulo su un telefono, con le sue schede](images/it/contacts-7-form-phone.png)

Nelle note non si possono aggiungere immagini e video.

## Aprire, modificare o eliminare un contatto

Fare clic su un contatto nell'elenco per vedere il suo indirizzo e tutte le sue note. Si apre davanti all'elenco, che diventa più scuro.

![I dettagli di un contatto](images/it/contacts-3-details.png)

- Per modificarlo, fare clic su **Modifica contatto**, poi su **Salva**. Il riquadro si allarga e diventa il modulo.
- Per eliminarlo, fare clic su **Elimina contatto**, poi di nuovo su **Elimina contatto** nell'avviso. Un contatto eliminato non si può recuperare.
- Per tornare all'elenco, fare clic su **Chiudi**, oppure accanto al riquadro, o premere Esc.

![L'avviso prima di eliminare un contatto](images/it/contacts-4-remove.png)

Su un telefono, un contatto occupa tutta la larghezza:

![I dettagli di un contatto su un telefono](images/it/contacts-6-details-phone.png)

## Uscire senza perdere il testo

Se si lascia il modulo prima di salvare, l'app chiede **Vuoi salvare le modifiche prima di uscire?**

![La domanda sul testo non salvato](images/it/contacts-5-unsaved.png)

- **Salva** salva il contatto e poi prosegue.
- **Non salvare** butta via il testo e prosegue.
- **Resta** torna al modulo, con il testo scritto.

Il pulsante **Annulla** del modulo non chiede niente.

## Contatti che seguono un mittente

Si può aggiungere anche il mittente di un messaggio ricevuto, con **Aggiungi ai contatti** nei [Messaggi](Web-Messaggi#aggiungere-il-mittente-ai-contatti). L'indirizzo è già scritto, e il nome è il nome della casella del mittente, che si può cambiare.

Un contatto aggiunto così segue la casella del mittente. Se quella casella viene rinominata, il contatto mostra il nuovo indirizzo, e i messaggi la raggiungono ancora. Cambiare il nome o le note del contatto non cambia questo. Cambiare il suo **Indirizzo** sì: il contatto diventa allora uno aggiunto a mano, e va all'indirizzo così com'è scritto.

Se l'indirizzo del mittente era già stato aggiunto a mano, **Aggiungi ai contatti** propone invece **Collega a questo mittente**. Quel contatto tiene il nome e le note, e da quel momento segue la casella.

## Scrivere a un contatto

In un nuovo messaggio nei [Messaggi](Web-Messaggi#scegliere-i-contatti-come-destinatari), fare clic su **Scegli contatto** e poi su un contatto per farlo diventare un destinatario. Un contatto che segue un mittente raggiunge quella casella con il suo nome attuale. Un contatto aggiunto a mano va al suo indirizzo così com'è scritto.

Se un contatto scelto che segue un mittente viene eliminato, o ne viene cambiato l'indirizzo, prima dell'invio, il messaggio non parte: togliere il contatto dai destinatari e sceglierlo di nuovo.

## Da sapere

- I contatti appartengono alla casella del personaggio su questa rete. Su un'altra rete lo stesso personaggio ha altri contatti.
- Ogni casella può avere fino a 200 contatti, e lo stesso indirizzo una volta sola.
- Se il personaggio è collegato su due dispositivi ed entrambi modificano lo stesso contatto, il secondo vede **È stato modificato su un altro dispositivo.** Copiare il proprio testo, fare clic su **Ricarica** e rifare la modifica.
- Se la connessione cade durante il salvataggio, fare di nuovo clic su **Salva**. Il contatto non viene aggiunto due volte.
