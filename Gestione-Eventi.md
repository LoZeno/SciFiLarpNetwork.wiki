🇬🇧 [English version](Management-Events) · [Torna alla panoramica](App-di-gestione)

# Eventi

Un **evento** è un raduno LARP, per esempio un fine settimana. Ogni evento ha dei **giorni**, e i personaggi vengono **iscritti** ai giorni in cui giocano. Alla fine dell'evento lo si **chiude** e i personaggi ricevono i loro **punti esperienza**.

Prima di creare gli eventi, creare i [giocatori e personaggi](Gestione-Giocatori-e-personaggi). La schermata si apre con **Eventi** nell'elenco di navigazione.

![La schermata Eventi](images/it/events-1-list.png)

## I controlli

La schermata ha tre colonne, con i pulsanti dei cartellini in una riga sotto.

### Eventi (a sinistra)

| Controllo | A cosa serve |
| --- | --- |
| **Mostra archiviati** | Mostra anche gli eventi archiviati. |
| Elenco degli eventi | 50 eventi per pagina, dal più recente, ognuno con numero, date e stato (**Aperto** o **Chiuso**). |
| **Precedente** / **Successiva** | Passa da una pagina all'altra. |
| **Nuovo** | Crea un evento. |
| **Modifica** | Modifica l'evento selezionato. |
| **Chiudi** / **Riapri** | Chiude l'evento e assegna l'esperienza, o lo riapre. |
| **Archivia** / **Ripristina** | Nasconde un evento chiuso, o lo rimette. |

### Giorni (al centro)

| Controllo | A cosa serve |
| --- | --- |
| Elenco dei giorni | Prima **Tutti i giorni**, poi ogni giorno con il numero di personaggi iscritti e i suoi punti esperienza. Fare clic su un giorno per vedere chi è iscritto. |
| **Aggiungi giorno** | Aggiunge un giorno all'evento. |
| **Modifica giorno** | Modifica il giorno selezionato. |
| **Rimuovi giorno** | Rimuove il giorno selezionato. Si può rimuovere solo un giorno senza iscritti. |

### Partecipanti (a destra)

| Controllo | A cosa serve |
| --- | --- |
| Elenco dei partecipanti | I personaggi iscritti al giorno selezionato (o a qualsiasi giorno, con **Tutti i giorni**), con giocatore, giorni di iscrizione ed esperienza assegnata in questo evento. |
| **Esperienza assegnata in questo evento** | Lo storico dell'esperienza data al personaggio selezionato in questo evento. |
| **Iscrivi personaggio** | Iscrive un personaggio a uno o più giorni. |
| **Annulla iscrizione** | Toglie il personaggio selezionato dal giorno selezionato, o da tutti i giorni quando è selezionato **Tutti i giorni**. |
| **Modifica esperienza** | Aggiunge o toglie punti esperienza al personaggio selezionato. |

### Pulsanti dei cartellini (in basso)

| Controllo | A cosa serve |
| --- | --- |
| **Anteprima cartellini** / **Esporta cartellini…** | Apre o salva i cartellini di tutti i personaggi dell'elenco dei partecipanti. Ogni cartellino mostra il primo e l'ultimo giorno a cui il personaggio è iscritto. |
| **Anteprima tessere di accesso** | Apre le [tessere di accesso alla rete](#stampare-le-tessere-di-accesso) di tutti i personaggi dell'elenco dei partecipanti, con il codice di esempio `XXXX-XXXX-XXXX`. Non cambia nulla. |
| **Stampa tessere di accesso…** | Solo per gli amministratori. Stampa le tessere di accesso alla rete con nuovi codici di accesso per i personaggi scelti. |

Quando un evento è **chiuso**, una nota in alto spiega che non può cambiare, e i pulsanti di modifica sono disattivati.

## Creare un evento

1. Fare clic su **Nuovo** sotto l'elenco degli eventi.
2. Scrivere il **Nome** e, se si vuole, una **Descrizione**.
3. **Punti esperienza base dell'evento** è facoltativo: i punti che ogni partecipante riceve alla chiusura dell'evento.

   ![La finestra Nuovo evento](images/it/events-2-new-event.png)

4. Fare clic su **Salva**.

Per modificare un evento, selezionarlo e fare clic su **Modifica**.

![La finestra Modifica evento](images/it/events-3-edit-event.png)

## Aggiungere i giorni

1. Selezionare l'evento.
2. Fare clic su **Aggiungi giorno**.
3. Scegliere la **Data**. **Punti esperienza per questo giorno** è facoltativo: i punti che un personaggio riceve per ogni giorno di presenza.

   ![La finestra Aggiungi giorno](images/it/events-4-add-day.png)

4. Fare clic su **Salva**. Ripetere per ogni giorno.

Per modificare un giorno, selezionarlo e fare clic su **Modifica giorno**.

![La finestra Modifica giorno](images/it/events-5-edit-day.png)

## Iscrivere i personaggi

1. Selezionare l'evento.
2. Fare clic su **Iscrivi personaggio**.
3. Scrivere parte del nome o del numero del personaggio e fare clic su **Cerca**. Fare clic sul personaggio nei risultati.
4. Spuntare i giorni in cui il personaggio giocherà. **Seleziona tutti i giorni** li spunta tutti. I giorni a cui il personaggio è già iscritto sono indicati e non si possono spuntare di nuovo.

   ![La finestra Iscrivi personaggio](images/it/events-6-register.png)

5. Fare clic su **Salva**.

## Modificare l'esperienza a mano

1. Selezionare il personaggio nell'elenco dei partecipanti.
2. Fare clic su **Modifica esperienza**.
3. Scrivere un numero intero: positivo per aggiungere punti, negativo per toglierli.

   ![La finestra Modifica esperienza](images/it/events-7-experience.png)

4. Fare clic su **Salva**. La variazione compare sotto **Esperienza assegnata in questo evento**.

Fare queste modifiche **prima** di chiudere l'evento.

## Chiudere l'evento

Alla fine dell'evento:

1. Selezionare l'evento e fare clic su **Chiudi**. Si apre la finestra Chiudi evento.

   ![La finestra Chiudi evento](images/it/events-8-close-event.png)

2. La griglia ha una riga per personaggio, una colonna **Base** e una colonna per ogni giorno. Ogni casella spuntata è esperienza che il personaggio riceverà. Le caselle partono spuntate, tranne che per i personaggi ritirati, morti o archiviati.
3. Togliere la spunta all'esperienza che un personaggio non deve ricevere, per esempio un giorno in cui era assente. I due pulsanti in alto spuntano o tolgono la spunta a un intero tipo di colonna.
4. Fare clic su **Chiudi** e confermare. **La scelta è definitiva**: l'esperienza non può essere cambiata dopo la chiusura.

Se in seguito si riapre l'evento, l'esperienza già data è indicata come **assegnati** e non viene data due volte.

## Stampare i cartellini dei partecipanti

1. Selezionare l'evento, poi **Tutti i giorni** o un giorno.
2. Fare clic su **Anteprima cartellini** o **Esporta cartellini…**.

Per stampare oggetti, sostanze e datapad per l'evento, usare [Stampe eventi](Gestione-Stampe-eventi).

## Stampare le tessere di accesso

Una **tessera di accesso alla rete** è un documento d'identità del gioco. Un personaggio la usa per accedere alle sue reti: il suo **codice di accesso** è stampato come codice QR e come testo. Ogni evento ha bisogno di nuove tessere: un codice funziona solo nei giorni del suo evento, quindi una tessera di un evento precedente non serve più.

![Una tessera di accesso alla rete](images/it/events-10-access-card.png)

Il fronte mostra il codice QR, l'evento, il numero, il titolo e il nome del personaggio, e il primo e l'ultimo giorno a cui il personaggio è iscritto. Il retro mostra il codice di accesso come testo, così nessuno può leggerlo mentre il giocatore tiene il codice QR davanti a una fotocamera. Un'anteprima mostra `XXXX-XXXX-XXXX` al posto di un codice vero.

Ogni pagina A4 contiene quattro tessere, con il fronte a sinistra e il retro a destra. Ritagliare ogni riga intera e piegarla a metà.

Per stamparle (solo amministratori):

1. Selezionare l'evento, poi **Tutti i giorni** o un giorno.
2. Fare clic su **Stampa tessere di accesso…**. La finestra elenca i personaggi dell'elenco dei partecipanti, tutti spuntati.

   ![La finestra Stampa tessere di accesso](images/it/events-9-access-cards.png)

3. Togliere la spunta ai personaggi che non hanno bisogno di una tessera. **Seleziona o deseleziona tutti i personaggi** li spunta o li deseleziona tutti.
4. Fare clic su **Stampa** e scegliere dove salvare il PDF. Poi l'app crea i nuovi codici e salva le tessere. La riga di stato dice **Tessere di accesso salvate.**

**La stampa crea nuovi codici.** Le tessere di accesso già stampate per quei personaggi a questo evento smettono subito di funzionare. È così che si sostituisce una tessera persa o rubata: si stampa una nuova tessera solo per quel personaggio. Se si annulla la finestra di salvataggio, non cambia nulla.

**Se la tessera è stata rubata, una nuova tessera non basta.** Il ladro può averla usata per creare un [nome utente e una password](Web-Credenziali-di-accesso#se-una-tessera-o-una-password-viene-rubata), che continuano a funzionare. Dopo aver stampato la nuova tessera, fare clic anche su [Rimuovi credenziali](Gestione-Giocatori-e-personaggi#rimuovere-le-credenziali-di-accesso) per il personaggio.

Nessuno può rileggere un codice di accesso dopo la stampa, nemmeno un amministratore. Conservare il PDF al sicuro finché le tessere non sono consegnate.

Le tessere di accesso si possono stampare per eventi aperti, chiusi e archiviati. Per cambiare l'aspetto delle tessere, vedere [Modelli dei cartellini](Gestione-Modelli-dei-cartellini).
