🇬🇧 [English version](Management-Event-Printing) · [Torna alla panoramica](App-di-gestione)

# Stampe eventi

Prima di un evento di solito si stampano molti cartellini insieme: armi, strumenti, sostanze, datapad. In questa schermata ogni [evento](Gestione-Eventi) ha una **lista di stampa**: cosa stampare e quante copie di ciascuno. Poi un solo clic stampa tutto, diviso in file PDF per gruppo.

Preparare prima gli [eventi](Gestione-Eventi), e gli [oggetti](Gestione-Oggetti), le [sostanze](Gestione-Sostanze) e i [datapad](Gestione-Datapad) da stampare. I cartellini dei personaggi si stampano dalla schermata [Eventi](Gestione-Eventi#stampare-i-cartellini-dei-partecipanti), non da qui. La schermata si apre con **Stampe eventi** nell'elenco di navigazione.

![La schermata Stampe eventi](images/it/eventprint-1-list.png)

## I controlli

| Controllo | A cosa serve |
| --- | --- |
| Elenco **Eventi** | 50 eventi per pagina, dal più recente, con date e stato. Fare clic su uno per vederne la lista di stampa. Gli eventi archiviati non sono mostrati. |
| **Precedente** / **Successiva** | Passa da una pagina all'altra. |
| **Aggiorna** | Ricarica gli eventi e la lista di stampa. |
| **Gruppi** | I quattro gruppi della lista: **Oggetti**, **Ingredienti**, **Sostanze** (medicinali, tossine e droghe) e **Datapad**, ognuno con quante voci, cartellini e file PDF produrrà. Fare clic su un gruppo per vederne le voci. |
| **Voci** | Le voci del gruppo selezionato, per nome, con tipo (codice di accesso per i datapad) e numero di copie. |
| **Aggiungi…** | Aggiunge un oggetto, una sostanza o un datapad alla lista. |
| **Cambia copie…** | Cambia il numero di copie della voce selezionata. |
| **Rimuovi** | Toglie dalla lista la voce selezionata. |
| **Anteprima** | Apre i PDF con un codice QR di esempio. Non viene salvato nulla. |
| **Stampa…** | Stampa l'intera lista (vedi sotto). |
| **Riprova i gruppi non riusciti** | Compare dopo una stampa in cui alcuni gruppi non sono riusciti: li riprova. |
| **Ultima stampa** | Il risultato dell'ultima stampa, gruppo per gruppo. |

Quando un evento è **chiuso**, una nota lo segnala: la sua lista di stampa non può più cambiare, ma si può ancora stampare.

![Il gruppo Ingredienti della lista di stampa](images/it/eventprint-2-ingredients.png)

## Preparare la lista di stampa

1. Selezionare l'evento.
2. Fare clic su **Aggiungi…**.
3. Scegliere il **Tipo** in alto: Oggetto, Sostanza o Datapad. Se si vuole, scegliere un tipo nella seconda casella per restringere l'elenco.
4. Scrivere parte del nome e fare clic su **Cerca**. Fare clic su quello voluto sotto **Elemento**.
5. Scegliere il numero di **Copie** (da 1 a 50).

   ![La finestra Aggiungi alla lista di stampa](images/it/eventprint-3-add.png)

6. Fare clic su **Salva**. La voce compare nel suo gruppo. Ripetere per tutto ciò che serve.

Se si aggiunge qualcosa che è già nella lista, il suo numero di copie viene sostituito. Oggetti, sostanze e datapad archiviati non si possono aggiungere; se uno viene archiviato dopo, la sua voce viene indicata e lasciata fuori dalla stampa.

Per cambiare le copie di una voce, selezionarla e fare clic su **Cambia copie…**.

![La finestra Cambia copie](images/it/eventprint-4-change-copies.png)

Per togliere una voce dalla lista, selezionarla, fare clic su **Rimuovi** e confermare.

![Conferma della rimozione](images/it/eventprint-5-remove-confirm.png)

## Stampare

1. Selezionare l'evento. Fare clic su **Anteprima** se si vogliono controllare prima i cartellini.
2. Fare clic su **Stampa…** e scegliere la cartella in cui salvare i file PDF.
3. L'app stampa i gruppi uno dopo l'altro. Sotto **Ultima stampa** ogni gruppo mostra i file salvati, "niente da stampare", o un errore.

Ogni gruppo non vuoto produce il proprio PDF, per esempio `Items-1-20261219-091500.pdf` (gruppo, numero dell'evento, data e ora). Un gruppo di più di 200 cartellini viene diviso in più file. Ogni cartellino è una nuova copia con il proprio codice QR, che si ritrova poi sotto **Stampe** nella schermata Oggetti, Sostanze o Datapad.

Stampare i file di oggetti, ingredienti e sostanze su entrambi i lati del foglio, capovolgendo sul lato lungo: vedi [Stampare i cartellini degli oggetti](Gestione-Oggetti#stampare-i-cartellini-degli-oggetti).

Se un gruppo non riesce, gli altri vengono stampati comunque. Fare clic su **Riprova i gruppi non riusciti** per riprovare nella stessa cartella. Un gruppo non cambiato dalla stampa non crea nuove copie; se è cambiato, vengono create nuove copie e il risultato indica quali vecchi file buttare e di quali disattivare le copie.
