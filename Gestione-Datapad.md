🇬🇧 [English version](Management-Datapads) · [Torna alla panoramica](App-di-gestione)

# Datapad

Un **datapad** è un tablet o un terminale di gioco che contiene dei **file**, organizzati in **cartelle**. I giocatori lo aprono scansionando il codice QR del suo cartellino, o digitando il suo **codice di accesso**. Cartelle e file si possono proteggere, così che i giocatori debbano **hackerarli**.

Come per gli [oggetti](Gestione-Oggetti), ogni datapad si stampa come **cartellini**, e ogni cartellino è una **copia** con il proprio codice QR. Questa pagina spiega le differenze; per stampare, ristampare e disattivare le copie, vedi la pagina degli Oggetti.

La schermata si apre con **Datapad** nell'elenco di navigazione.

![La schermata Datapad](images/it/datapads-1-list.png)

## I controlli

### Datapad (a sinistra)

| Controllo | A cosa serve |
| --- | --- |
| **Libreria multimediale** | Apre la [Libreria multimediale](Gestione-Libreria-multimediale), le immagini e i video che i file possono mostrare. |
| Casella di ricerca e **Cerca** | Trova i datapad per testo nel nome, nella descrizione, nei nomi delle cartelle e nei titoli e testi dei file. |
| **Mostra archiviati** | Mostra anche i datapad archiviati. |
| Elenco dei datapad | 50 datapad per pagina, per nome, ognuno con il suo codice di accesso. Tenere premuto **Ctrl** o **Maiusc** per selezionarne diversi da stampare. |
| **Precedente** / **Successiva** | Passa da una pagina all'altra. |
| **Nuovo datapad** / **Modifica** | Crea un datapad o modifica quello selezionato. |
| **Archivia** / **Ripristina** | Nasconde un datapad non più usato, o lo rimette. Un datapad archiviato non si può stampare. |
| **Copie di ogni datapad**, **Anteprima cartellini**, **Stampa cartellini** | Stampano i cartellini dei datapad selezionati, come per gli [oggetti](Gestione-Oggetti#stampare-i-cartellini-degli-oggetti). |

### Dettagli (a destra)

| Controllo | A cosa serve |
| --- | --- |
| Nome, **Codice di accesso**, **Difficoltà di hacking**, **Descrizione** | Il datapad selezionato. |
| **Cartelle e file** | Il contenuto del datapad ad albero. Fare clic sulla freccia accanto a una cartella per aprirla o chiuderla. |
| **Ordine** | Ordina l'albero **Per nome** o **Per creazione**. Le cartelle vengono sempre prima dei file. |
| **Aggiungi cartella** / **Aggiungi file** | Aggiunge una cartella o un file. Va nella cartella selezionata, o nella cartella del file selezionato. |
| **Modifica o sposta** | Modifica la cartella o il file selezionato, o lo sposta in un'altra cartella. |
| **Rimuovi** | Rimuove la cartella o il file selezionato. |
| **Elemento selezionato** | La cartella o il file selezionato: il suo livello di cifratura e, per un file, il testo come lo vedranno i giocatori. |
| **Stampe** e **Copie** | Le copie stampate, come per gli [oggetti](Gestione-Oggetti#disattivare-una-copia). |

![Un file selezionato nell'albero](images/it/datapads-2-file-selected.png)

## Creare un datapad

1. Fare clic su **Nuovo datapad**.
2. Scrivere il **Nome** (fino a 64 caratteri, unico) e, se si vuole, una **Descrizione**. La descrizione è stampata sul retro del cartellino.
3. **Codice di accesso**: il codice che i giocatori digitano per aprire il datapad senza scansionarlo, da 6 a 16 lettere e numeri. Lasciarlo vuoto per averne uno casuale.
4. **Difficoltà di hacking**: 0 se il datapad non è protetto; altrimenti quanto è difficile hackerarlo.

   ![La finestra Nuovo datapad](images/it/datapads-3-new.png)

5. Fare clic su **Salva**.

Per modificare un datapad, selezionarlo e fare clic su **Modifica**. Se si cambia il codice di accesso, i cartellini già stampati mostrano il vecchio codice finché non vengono ristampati.

![La finestra Modifica datapad](images/it/datapads-4-edit.png)

## Aggiungere cartelle e file

1. Selezionare il datapad. Per aggiungere dentro una cartella, selezionare quella cartella nell'albero.
2. Fare clic su **Aggiungi cartella**, scrivere il **Nome della cartella**, controllare la **Cartella** in cui va (o **(Inizio del datapad)**) e scegliere il **Livello di cifratura**. Fare clic su **Salva**.

   ![La finestra Aggiungi cartella](images/it/datapads-5-add-folder.png)

3. Fare clic su **Aggiungi file**. Scrivere il **Titolo**, controllare la **Cartella**, scegliere il **Livello di cifratura** e scrivere il **Testo**. L'editor di testo è lo stesso delle notizie: vedi [Scrivere testo formattato](Gestione-Notizie#scrivere-testo-formattato). L'**Anteprima** mostra il file come lo vedranno i giocatori.

   ![La finestra Aggiungi file](images/it/datapads-6-add-file.png)

4. Fare clic su **Salva**.

Regole:

- Nella stessa cartella, due cartelle o file non possono avere lo stesso nome.
- Un datapad può contenere fino a 200 cartelle e file in tutto.
- Il testo di un file può avere fino a 20.000 caratteri, con fino a 10 immagini e video.

## Livelli di cifratura e hacking

La **Difficoltà di hacking** del datapad e il **Livello di cifratura** di ogni cartella e file decidono cosa i giocatori devono hackerare:

- Il datapad stesso è protetto dalla sua difficoltà di hacking (0 = non protetto).
- Una cartella o un file richiede **un hack a parte** solo quando il suo livello è **più alto** di quello di ciò che lo contiene. L'albero lo indica con **[hack a parte]**.
- Una cartella o un file con livello uguale o più basso si apre insieme a ciò che lo contiene.

Per esempio, in un datapad con difficoltà di hacking 3, una cartella con livello 5 richiede un hack a parte, mentre un file con livello 2 si apre con il datapad. Spostare una cartella o un file può cambiare questo, e l'albero mostra subito il risultato.

## Modificare, spostare o rimuovere

1. Selezionare la cartella o il file nell'albero e fare clic su **Modifica o sposta**.

   ![La finestra Modifica file](images/it/datapads-7-edit-file.png)

2. Cambiare ciò che serve. Per spostarlo, scegliere un'altra **Cartella**. Una cartella non può essere spostata dentro se stessa o dentro una sua sottocartella.
3. Fare clic su **Salva**.

Per rimuovere una cartella o un file, selezionarlo, fare clic su **Rimuovi** e confermare. Una cartella si può rimuovere solo quando è vuota.

![Conferma della rimozione di un file](images/it/datapads-8-remove-confirm.png)

## Stampare i cartellini dei datapad

La stampa funziona come per gli [oggetti](Gestione-Oggetti#stampare-i-cartellini-degli-oggetti). Il fronte del cartellino mostra "Datapad", il nome, il codice QR e il codice di accesso; il retro mostra la descrizione. Cartelle, file e livelli non vengono stampati.

![Un esempio di cartellino datapad](images/it/datapads-9-card-sample.png)

Le copie stampate mostrano sempre i file attuali del datapad, quindi si possono cambiare i file dopo la stampa. Per stampare tutto per un evento in una volta, usare [Stampe eventi](Gestione-Stampe-eventi).

## Togliere un datapad dal gioco

Disattivare un cartellino blocca solo il codice QR di quel cartellino, e chiude il datapad ai giocatori che lo hanno aperto scansionandolo. Il datapad si apre ancora nell'app web con il suo [codice di accesso](Web-Datapad#digitare-il-codice-di-accesso), stampato su ogni cartellino, e con il codice QR di ogni altro cartellino attivo. La conferma lo ricorda.

Per bloccare del tutto un datapad:

1. Fare clic su **Modifica** e cambiare il **Codice di accesso**. I giocatori che hanno aperto il datapad con il vecchio codice non possono più aprirne i file.
2. [Disattivare](Gestione-Oggetti#disattivare-una-copia) tutte le sue copie.

Archiviare un datapad non lo blocca: impedisce solo di stampare nuovi cartellini. Le copie che i giocatori hanno salvato nel loro Archivio restano loro.
