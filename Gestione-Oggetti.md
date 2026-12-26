🇬🇧 [English version](Management-Items) · [Torna alla panoramica](App-di-gestione)

# Oggetti

Gli **oggetti** sono gli oggetti del gioco: armi, strumenti, componenti e così via. In questa schermata si descrive ogni tipo di oggetto e se ne stampano i **cartellini**. Ogni cartellino stampato è una **copia** dell'oggetto con il proprio codice QR e il proprio codice da digitare, così i giocatori possono identificarlo nel gioco.

Un oggetto può essere fatto di altri oggetti, i suoi **componenti**: per esempio una pistola fatta di una cella di energia e due bobine di focalizzazione.

Prima di creare gli oggetti, creare almeno un **tipo di oggetto** e una **rarità** (vedi sotto). La schermata si apre con **Oggetti** nell'elenco di navigazione.

![La schermata Oggetti](images/it/items-1-list.png)

## I controlli

### Oggetti (a sinistra)

| Controllo | A cosa serve |
| --- | --- |
| **Tipi di oggetto** | Apre l'elenco dei tipi di oggetto (vedi [Tipi di oggetto e rarità](#tipi-di-oggetto-e-rarità)). |
| **Rarità** | Apre l'elenco delle rarità. |
| Casella del tipo | Mostra solo gli oggetti di un tipo, oppure **Tutti i tipi**. |
| Casella di ricerca e **Cerca** | Trova gli oggetti per testo nel nome, nella descrizione o nell'effetto. |
| **Mostra archiviati** | Mostra anche gli oggetti archiviati. |
| Elenco degli oggetti | 50 oggetti per pagina, per nome, ognuno con il suo tipo. Fare clic su uno per vederne i dettagli. Tenere premuto **Ctrl** o **Maiusc** per selezionarne diversi da stampare. |
| **Precedente** / **Successiva** | Passa da una pagina all'altra. |
| **Nuovo oggetto** | Crea un oggetto. |
| **Modifica** | Modifica l'oggetto selezionato. |
| **Clona** | Crea un nuovo oggetto partendo da una copia di quello selezionato. |
| **Archivia** / **Ripristina** | Nasconde un oggetto non più usato, o lo rimette. Un oggetto archiviato non si può stampare né usare come componente; le sue copie stampate restano valide. |
| **Copie di ogni oggetto** | Quanti cartellini stampare per ogni oggetto selezionato (da 1 a 50). |
| **Anteprima cartellini** | Apre i cartellini degli oggetti selezionati con un codice QR di esempio. Non viene salvato nulla. |
| **Stampa cartellini** | Crea le copie e ne apre i cartellini da stampare. |

### Dettagli (a destra)

L'oggetto selezionato: nome, tipo, rarità, costo, cariche, scadenza, descrizione, effetto e immagine. Sotto:

![Componenti, stampe e copie di un oggetto](images/it/items-1b-details-bottom.png)

| Controllo | A cosa serve |
| --- | --- |
| **Componenti** | Gli oggetti di cui è fatto questo oggetto, con la loro quantità, e il [livello ricetta](#livello-ricetta). |
| **Aggiungi componente** / **Cambia quantità** / **Rimuovi componente** | Modificano i componenti (vedi [Componenti](#componenti)). |
| **Stampe** | Ogni volta che l'oggetto è stato stampato: quando, da chi, quante copie e quante sono ancora attive. |
| **Ristampa tutta la stampa** | Stampa di nuovo tutte le copie della stampa selezionata, con gli stessi codici QR e codici da digitare. |
| **Copie** | Le copie della stampa selezionata, ognuna con il suo codice QR e **(Attiva)** o **(Disattivata)**. |
| **Ristampa** | Stampa di nuovo la copia selezionata, con lo stesso codice QR e lo stesso codice da digitare. |
| **Disattiva** / **Riattiva** | Impedisce a una copia di funzionare nel gioco (per esempio quando è esaurita), o la fa funzionare di nuovo. |

## Tipi di oggetto e rarità

Ogni oggetto ha un **tipo** (per esempio Arma, Strumento, Componente) e una **rarità** (per esempio Comune, Non comune, Rara). Ogni gioco sceglie i propri.

1. Fare clic su **Tipi di oggetto**. Si apre la finestra Tipi di oggetto.

   ![La finestra Tipi di oggetto](images/it/items-2-types.png)

2. Fare clic su **Nuovo tipo di oggetto**, scrivere il **Nome** e fare clic su **Salva**. I nomi devono essere unici.

   ![La finestra Nuovo tipo di oggetto](images/it/items-3-new-type.png)

3. Per cambiare un nome, selezionarlo e fare clic su **Rinomina**. Per nascondere un tipo non più usato, fare clic su **Archivia**: gli oggetti che lo hanno già lo mantengono, ma i nuovi oggetti non possono usarlo. Spuntare **Mostra archiviati** e fare clic su **Ripristina** per rimetterlo.
4. Fare clic su **Chiudi**.

Le **rarità** funzionano allo stesso modo, con **Nuova rarità**. Hanno anche un ordine: selezionare una rarità e fare clic su **Sposta su** o **Sposta giù**. Gli elenchi mostrano le rarità in quest'ordine.

![La finestra Rarità](images/it/items-4-rarities.png)

## Creare un oggetto

1. Fare clic su **Nuovo oggetto**.
2. Scrivere il **Nome** (fino a 64 caratteri, unico).
3. Scegliere il **Tipo** e la **Rarità**.
4. Scrivere il **Costo** (un numero intero, 0 per gli oggetti senza prezzo). Gli altri campi sono facoltativi:
   - **Cariche**: quante volte si può usare, da 1 a 999.
   - **Scade il**: la data di scadenza.
   - **Descrizione**: **che aspetto ha** l'oggetto, non che cosa fa. È pubblica: è stampata sul retro del cartellino, e ogni giocatore la vede quando prende in mano il cartellino.
   - **Effetto**: che cosa fa l'oggetto. È stampato all'interno del cartellino.
   - **Immagine**: fare clic su **Scegli immagine…** per aggiungere un'immagine PNG, JPEG o WebP fino a 2 MB. **Rimuovi immagine** la toglie. L'immagine non viene stampata sul cartellino.

   ![La finestra Nuovo oggetto](images/it/items-5-new-item.png)

5. Fare clic su **Salva**.

Per aggiungere componenti, selezionare il nuovo oggetto e usare **Aggiungi componente** (vedi sotto).

## Modificare un oggetto

Selezionare l'oggetto e fare clic su **Modifica**. Cambiare ciò che serve e fare clic su **Salva**.

![La finestra Modifica oggetto](images/it/items-7-edit-item.png)

Le copie stampate mostrano sempre i dettagli attuali dell'oggetto, quindi non serve ristamparle dopo una modifica, a meno di aver cambiato ciò che è stampato sul cartellino.

## Clonare un oggetto

Clonare è il modo più rapido per creare un oggetto simile, per esempio una versione più potente di un'arma.

1. Selezionare l'oggetto e fare clic su **Clona**. La finestra si apre con tutti i campi, l'immagine e i componenti dell'originale.

   ![La finestra Clona oggetto](images/it/items-8-clone.png)

2. Cambiare il **Nome**: due oggetti non possono avere lo stesso nome.
3. Se l'oggetto ha componenti, cambiarli in fondo alla finestra: due oggetti non possono avere gli stessi componenti con le stesse quantità.

   ![I componenti del clone](images/it/items-8b-clone-bottom.png)

4. Fare clic su **Salva**. Le copie non vengono mai clonate.

## Componenti

1. Selezionare l'oggetto e fare clic su **Aggiungi componente**.
2. Scrivere parte del nome del componente e fare clic su **Cerca**. Fare clic sul componente nei risultati.
3. Scrivere la **Quantità** (da 1 a 99).

   ![La finestra Aggiungi componente](images/it/items-9-add-component.png)

4. Fare clic su **Salva**.

Per cambiare quanti ne servono, selezionare il componente e fare clic su **Cambia quantità**. Per toglierlo, fare clic su **Rimuovi componente** e confermare.

Regole:

- Un oggetto può avere fino a 20 componenti diversi.
- Un oggetto non può contenere se stesso, neanche attraverso i suoi componenti.
- Se un componente è già nell'elenco, cambiarne la quantità invece di aggiungerlo di nuovo.
- Due oggetti non possono avere esattamente gli stessi componenti e quantità.

## Livello ricetta

Un oggetto con dei componenti ha un **Livello ricetta**, un numero intero da 0 a 99. È il livello che serve a un personaggio per crearlo al [Banco tecnico](Web-Banco-tecnico). Il livello del personaggio è il numero delle sue abilità con l'[indicatore di gioco](Gestione-Attitudini-e-abilita#indicatori-di-gioco) **Migliora la creazione di oggetti**. Lasciare il livello a 0 se il gioco non usa i livelli: così ogni personaggio che può usare il banco di lavoro può crearlo.

Fare clic su **Modifica** per cambiare il livello. La casella c'è solo quando l'oggetto ha dei componenti, e un oggetto senza componenti torna al livello 0. **Clona** copia il livello.

## Stampare i cartellini degli oggetti

1. Selezionare uno o più oggetti nell'elenco.
2. Scrivere quante **Copie di ogni oggetto** servono.
3. Fare clic su **Anteprima cartellini** per controllarli, poi su **Stampa cartellini**.
4. Confermare. Ogni cartellino è una nuova copia con il proprio codice QR e il proprio codice da digitare.

   ![Conferma della stampa](images/it/items-10-print-confirm.png)

5. I cartellini si aprono come PDF. Stamparlo **su entrambi i lati del foglio**, scegliendo **capovolgi sul lato lungo** nella finestra di stampa.
6. Tagliare lungo le linee continue, piegare ogni cartellino a libro lungo la linea tratteggiata, con il codice QR sul davanti, e chiuderlo con un punto di cucitrice.

Una stampa può creare fino a 200 cartellini. Ogni foglio A4 ha quattro cartellini.

| Parte del cartellino | Che cosa c'è stampato |
| --- | --- |
| Fronte | Il tipo e il codice QR. |
| Retro | Il codice da digitare, la descrizione e le cariche. |
| Interno | Il nome a sinistra; l'effetto e la data di scadenza a destra. |

![Un esempio di cartellino di un oggetto, esterno e interno](images/it/items-12-card-sample.png)

Un cartellino chiuso non mostra come si chiama l'oggetto né che cosa fa. I giocatori lo scoprono [identificandolo](Web-Identifica-oggetto), oppure aprendo il punto quando lo usano. Con una carta più spessa l'interno non si vede in trasparenza. Stampare prima un solo foglio, per controllare che la stampante allinei i due lati.

Il **codice da digitare** serve quando il codice QR non si può scansionare. Non cambia mai, e smette e riprende di funzionare insieme al codice QR. I cartellini stampati prima di questo formato ricevono il loro codice quando si ristampano.

Se il PDF non si apre, le copie vengono create comunque: selezionare la loro stampa sotto **Stampe** e fare clic su **Ristampa tutta la stampa**.

Per stampare gli oggetti di un intero evento insieme a sostanze e datapad, usare [Stampe eventi](Gestione-Stampe-eventi). Per cambiare l'aspetto dei cartellini, vedi [Modelli dei cartellini](Gestione-Modelli-dei-cartellini).

## Disattivare una copia

Quando un cartellino fisico è esaurito, perso o deve smettere di funzionare:

1. Selezionare l'oggetto, poi la stampa sotto **Stampe**, poi la copia sotto **Copie**.
2. Fare clic su **Disattiva** e confermare.

   ![Conferma della disattivazione](images/it/items-11-deactivate-confirm.png)

La copia non può più essere usata nel gioco. Un giocatore che scansiona il cartellino in [Identifica oggetto](Web-Identifica-oggetto) vede ancora l'oggetto, con l'avviso **Esaurito**. **Riattiva** la fa funzionare di nuovo. Le copie non vengono mai eliminate.
