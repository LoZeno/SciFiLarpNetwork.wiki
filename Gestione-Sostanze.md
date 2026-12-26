🇬🇧 [English version](Management-Substances) · [Torna alla panoramica](App-di-gestione)

# Sostanze

Le **sostanze** sono i materiali chimici del gioco: gli ingredienti, e i medicinali, le tossine e le droghe che se ne ricavano. Come per gli [oggetti](Gestione-Oggetti), ogni sostanza si stampa come **cartellini**, e ogni cartellino è una **copia** con il proprio codice QR e il proprio codice da digitare. I giocatori identificano le sostanze e ne creano di nuove ai banchi di lavoro del gioco, come il [Laboratorio di chimica medica](Web-Laboratorio-di-chimica-medica) e il [Laboratorio biochimico](Web-Laboratorio-biochimico).

La schermata funziona come quella degli [Oggetti](Gestione-Oggetti). Questa pagina spiega le differenze; per stampare, ristampare e disattivare le copie, vedi la pagina degli Oggetti.

Prima di creare le sostanze, creare almeno un **tipo di sostanza** (vedi sotto) e una **rarità**. Le rarità sono condivise con gli oggetti e si gestiscono nella schermata [Oggetti](Gestione-Oggetti#tipi-di-oggetto-e-rarità). La schermata si apre con **Sostanze** nell'elenco di navigazione.

![La schermata Sostanze](images/it/substances-1-list.png)

## Ruoli

Ogni sostanza ha uno di quattro **ruoli**, dato dal suo tipo. Il ruolo decide cosa accettano e cosa producono i banchi di lavoro del gioco.

| Ruolo | Cos'è | Ricetta |
| --- | --- | --- |
| **Ingrediente** | Un elemento di base usato per creare gli altri tre. | Nessuna |
| **Medicinale** | Qualcosa di benefico, per esempio ripristina la salute o cura una condizione. | Ingredienti |
| **Tossina** | Qualcosa di dannoso, come un veleno. | Ingredienti |
| **Droga** | Un potenziamento temporaneo che ha un costo quando svanisce. | Ingredienti |

Effetti e durate si scrivono come testo nel campo **Effetto**: l'app non avvia timer né cambia i valori dei personaggi.

## I controlli

| Controllo | A cosa serve |
| --- | --- |
| **Tipi di sostanza** | Apre l'elenco dei tipi di sostanza. |
| Casella del tipo | Mostra solo le sostanze di un tipo, oppure **Tutti i tipi**. |
| Casella di ricerca e **Cerca** | Trova le sostanze per testo nel nome, nella descrizione o nell'effetto. |
| **Mostra archiviate** | Mostra anche le sostanze archiviate. |
| Elenco delle sostanze | 50 sostanze per pagina, per nome, ognuna con il suo tipo. Tenere premuto **Ctrl** o **Maiusc** per selezionarne diverse da stampare. |
| **Nuova sostanza** / **Modifica** / **Clona** / **Archivia** | Come per gli [oggetti](Gestione-Oggetti#i-controlli). |
| **Copie di ogni sostanza**, **Anteprima cartellini**, **Stampa cartellini** | Stampano i cartellini delle sostanze selezionate (vedi [Stampare i cartellini delle sostanze](#stampare-i-cartellini-delle-sostanze)). |
| **Dettagli** (a destra) | La sostanza selezionata: tipo, ruolo, rarità, modo d'uso, efficacia, costo, scadenza, descrizione, effetto e immagine. |
| **Ricetta** | Il [livello ricetta](#livello-ricetta), gli ingredienti necessari con la loro quantità, e i pulsanti **Aggiungi ingrediente**, **Cambia quantità** e **Rimuovi ingrediente**. Solo per medicinali, tossine e droghe. |
| **Stampe** e **Copie** | Le copie stampate, come per gli [oggetti](Gestione-Oggetti#disattivare-una-copia). |

![Ricetta, stampe e copie di una sostanza](images/it/substances-2-details-bottom.png)

## Tipi di sostanza

1. Fare clic su **Tipi di sostanza**. L'elenco mostra ogni tipo con il suo ruolo.

   ![La finestra Tipi di sostanza](images/it/substances-3-types.png)

2. Fare clic su **Nuovo tipo di sostanza**.
3. Scrivere il **Nome** e scegliere il **Ruolo**. **Il ruolo non si potrà cambiare in seguito**: per spostare delle sostanze in un altro ruolo, creare un nuovo tipo. Il nome è stampato all'interno del cartellino.

   ![La finestra Nuovo tipo di sostanza](images/it/substances-4-new-type.png)

4. Fare clic su **Salva**.

**Rinomina**, **Archivia** e **Ripristina** funzionano come per i [tipi di oggetto](Gestione-Oggetti#tipi-di-oggetto-e-rarità).

## Creare una sostanza

1. Fare clic su **Nuova sostanza**.
2. Scrivere il **Nome** (fino a 64 caratteri, unico).
3. Scegliere il **Tipo** (il suo ruolo è indicato tra parentesi) e la **Rarità**.
4. Scegliere il **Modo d'uso**: Inerte, Contatto, Ingestione, Inalazione o Iniezione.
5. Scrivere l'**Efficacia** (un numero intero da 0 a 999) e il **Costo** (0 per nessun prezzo).
6. Gli altri campi sono facoltativi: **Scade il**, **Descrizione**, **Effetto** e **Immagine** (non stampata sul cartellino). La descrizione dice **che aspetto ha** la sostanza, non che cosa fa. È pubblica: è stampata sul retro del cartellino, e ogni giocatore la vede quando prende in mano il cartellino. Che cosa fa la sostanza va scritto nell'effetto, che è stampato all'interno.

   ![La finestra Nuova sostanza](images/it/substances-5-new.png)

7. Per un medicinale, una tossina o una droga, scorrere fino a **Ricetta** e aggiungere gli ingredienti:
   1. Fare clic su **Aggiungi ingrediente**.
   2. Cercare l'ingrediente, fare clic su di esso e scrivere la **Quantità** (da 1 a 99).

      ![La finestra Aggiungi ingrediente](images/it/substances-7-add-ingredient.png)

   3. Fare clic su **Salva**. Ripetere per ogni ingrediente.
   4. Scrivere il **Livello ricetta**, sopra la descrizione, se il gioco usa i livelli (vedi [Livello ricetta](#livello-ricetta)).

   ![La ricetta di una nuova sostanza](images/it/substances-6-new-bottom.png)

8. Fare clic su **Salva**.

Regole per le ricette:

- In una ricetta possono esserci solo ingredienti, fino a 20 diversi.
- Se un ingrediente è già nella ricetta, cambiarne la quantità invece di aggiungerlo di nuovo.
- Due sostanze non possono avere esattamente la stessa ricetta. Le ricette vuote sono ammesse.

## Livello ricetta

Un medicinale, una tossina o una droga con una ricetta ha un **Livello ricetta**, un numero intero da 0 a 99. È il livello che serve a un personaggio per crearlo al banco di lavoro. Il livello del personaggio è il numero delle sue abilità con l'[indicatore di gioco](Gestione-Attitudini-e-abilita#indicatori-di-gioco) giusto, **Migliora la chimica medica** per i medicinali e **Migliora la biochimica** per tossine e droghe. Lasciare il livello a 0 se il gioco non usa i livelli: così ogni personaggio che può usare il banco di lavoro può crearlo.

Fare clic su **Modifica** per cambiare il livello. La casella c'è solo quando c'è una ricetta, e una ricetta senza ingredienti torna al livello 0. **Clona** copia il livello.

## Modificare una sostanza

Selezionare la sostanza e fare clic su **Modifica**. Il tipo si può cambiare solo con un altro tipo dello stesso ruolo.

![La finestra Modifica sostanza](images/it/substances-8-edit.png)

Per cambiare la ricetta di una sostanza già salvata, usare **Aggiungi ingrediente**, **Cambia quantità** e **Rimuovi ingrediente** sotto **Ricetta** nella schermata principale.

**Clona** funziona come per gli [oggetti](Gestione-Oggetti#clonare-un-oggetto): cambiare il nome, e cambiare la ricetta se ne ha una.

## Stampare i cartellini delle sostanze

La stampa funziona come per gli [oggetti](Gestione-Oggetti#stampare-i-cartellini-degli-oggetti): selezionare le sostanze, scrivere le **Copie di ogni sostanza**, fare clic su **Stampa cartellini** e confermare.

![Conferma della stampa](images/it/substances-9-print-confirm.png)

I cartellini si stampano su entrambi i lati, si tagliano, si piegano e si chiudono [come quelli degli oggetti](Gestione-Oggetti#stampare-i-cartellini-degli-oggetti). Tutte le sostanze hanno lo stesso formato:

| Parte del cartellino | Che cosa c'è stampato |
| --- | --- |
| Fronte | "Ingrediente" o "Sostanza", il codice QR e il modo d'uso. |
| Retro | Il codice da digitare e la descrizione. |
| Interno | Il nome e il ruolo a sinistra; il tipo, l'effetto, l'efficacia e la data di scadenza a destra. |

Medicinali, tossine e droghe hanno tutti la scritta "Sostanza" sul fronte, quindi l'esterno non dice ai giocatori quale hanno in mano. Il **ruolo** e il tipo sono all'interno.

![Un esempio di cartellino sostanza, esterno e interno](images/it/substances-11-substance-card.png)

Ci sono due tipi di cartellino, ognuno con il proprio [modello](Gestione-Modelli-dei-cartellini), e **una stampa può contenerne un solo tipo**: i **cartellini ingrediente**, e i **cartellini sostanza** per medicinali, tossine e droghe. Quindi stampare separatamente gli ingredienti e le altre sostanze. Per stampare tutto per un evento in una volta, usare [Stampe eventi](Gestione-Stampe-eventi).

![Un esempio di cartellino ingrediente, esterno e interno](images/it/substances-10-ingredient-card.png)

## Disattivare una copia

Funziona come per gli [oggetti](Gestione-Oggetti#disattivare-una-copia): selezionare la sostanza, la stampa e la copia, fare clic su **Disattiva** e confermare. **Riattiva** la fa funzionare di nuovo.

Un giocatore che scansiona il cartellino di un ingrediente o di un medicinale disattivato in [Identifica sostanza](Web-Identifica-sostanza) vede ancora la sostanza, con l'avviso **Esaurita**.
