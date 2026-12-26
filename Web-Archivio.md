🇬🇧 [English version](Web-Storage) · [Torna alla panoramica](App-web)

# Archivio

![L'aggiunta di un file](images/it/storage-happy-path.webp)

I file personali di un personaggio che ha fatto l'accesso: note e copie tenute in cartelle. Aprilo con il pulsante **Archivio** nella [home del personaggio](Web-Home-del-personaggio), oppure da [**Navigazione**](App-web#spostarsi-nellapp).

Ogni personaggio ha un [Archivio](Glossario#archivio) su ciascuna rete che ha, senza preparare nulla. Un personaggio che ha fatto l'accesso a una rete vede solo l'Archivio di quella rete.

![L'Archivio di un personaggio](images/it/storage-1-tree.png)

## Che cosa mostra la pagina

| Parte | Che cos'è |
| --- | --- |
| **Per nome** / **Per creazione** / **Per ultima modifica** | Ordina l'albero per nome, dalla A alla Z, per data di creazione, dal più vecchio, o per ultima modifica, dal più recente. Le cartelle vengono sempre prima dei file. |
| Data su ogni riga | Quando la cartella o il file è stato creato, se l'albero è ordinato per creazione. Altrimenti, quando è stato modificato l'ultima volta. Aggiungere, modificare e rinominare sono modifiche. Spostare no. |
| L'albero | Le cartelle e i file. Fai clic su una cartella per aprirla o chiuderla. Fai clic su un file per leggerlo. |
| **⋯** accanto a una cartella | Apre quello che puoi fare con la cartella: rinominarla, spostarla, cifrarla o eliminarla. |
| Lucchetto con **Cifrato, livello 2** | La cartella o il file è cifrato, e a quale [livello](Glossario#livello-di-cifratura) |
| **Nuovo file** / **Nuova cartella** | Apre il modulo per un nuovo file o una nuova cartella. |

## Aggiungere un file o una cartella

1. Fai clic su **Nuovo file** o **Nuova cartella**.
2. Scegli la **Cartella** in cui va. **Archivio (inizio)** è la cima dell'albero.
3. Scrivi il **Titolo** del file, o il **Nome della cartella**, fino a 128 caratteri.
4. Per un file, scrivi il **Testo**, fino a 20.000 caratteri. I pulsanti sopra formattano il testo, come nei [Contatti](Web-Contatti#formattare-le-note).
5. Fai clic su **Salva**.

![Un nuovo file](images/it/storage-3-new-file.png)

Due elementi nella stessa cartella non possono avere lo stesso nome. I giocatori non possono aggiungere immagini e video.

## Leggere, modificare, spostare o eliminare un file

Fai clic su un file per leggerlo. Le immagini e i video che contiene vengono mostrati.

![Un file con un'immagine](images/it/storage-2-file.png)

- Per cambiarlo, fai clic su **Modifica file**, poi su **Salva**. Le immagini e i video già presenti in un file copiato possono restare o essere tolti, ma non se ne possono aggiungere di nuovi.
- Per metterlo in un'altra cartella, fai clic su **Sposta file**, scegli la **Cartella**, poi fai clic su **Sposta**.
- Per proteggerlo dagli hacker, fai clic su **Cifra**: vedi [Cifrare un file o una cartella](#cifrare-un-file-o-una-cartella).
- Per eliminarlo, fai clic su **Elimina file**, poi di nuovo su **Elimina file** nell'avviso.
- Per tornare all'albero, fai clic su **Chiudi**.

![Spostare un file](images/it/storage-5-move.png)

![L'avviso prima di eliminare un file](images/it/storage-6-remove.png)

## Rinominare, spostare o eliminare una cartella

Fai clic su **⋯** accanto alla cartella.

![Cosa si può fare con una cartella](images/it/storage-4-folder.png)

- **Rinomina cartella** ne cambia il nome.
- **Sposta cartella** la mette, con tutto quello che contiene, in un'altra cartella. Una cartella non può andare dentro sé stessa.
- **Cifra** la protegge, con tutto quello che contiene: vedi [Cifrare un file o una cartella](#cifrare-un-file-o-una-cartella).
- **Elimina cartella** la elimina. Si può eliminare solo una cartella vuota: prima sposta o elimina quello che contiene.

Su un telefono, l'albero occupa tutta la larghezza:

![L'Archivio su un telefono](images/it/storage-8-tree-phone.png)

## Cifrare un file o una cartella

Un file o una cartella cifrata è più difficile da hackerare. Tu puoi sempre leggerla. Ti deve aiutare un personaggio esperto di sicurezza informatica, sul suo dispositivo, sulla stessa rete.

1. Fai clic su **Cifra** nel file, o tra quello che puoi fare con la cartella.
2. Mostra il codice QR a chi ti aiuta, o digli il **Codice di richiesta**. Lo apre nella sua pagina [Computer](Web-Computer-it).
3. Aspetta. Quando ha finito, la pagina dice che cosa cambia con il nuovo livello.
4. Fai clic su **Conferma la cifratura**.

![Il codice da dare a chi ti aiuta](images/it/storage-9-encrypt.png)

![Che cosa cambia con il nuovo livello](images/it/storage-10-confirm.png)

Se hai un'abilità con **Accesso alla sicurezza informatica**, fai clic su **Approva da solo** invece di cercare aiuto.

Il livello dipende dalle abilità di chi ti aiuta, e sostituisce quello vecchio. La pagina confronta la protezione di adesso con quella nuova, contando le cartelle che contengono l'elemento. Se il livello scende o resta uguale, lo dice, e il pulsante diventa **Cifra comunque**.

Un codice dura 5 minuti. Quando scade, fai clic su **Nuovo codice**. Chiudere il riquadro annulla il codice.

![Elementi cifrati nell'albero](images/it/storage-11-locks.png)

Un file è protetto anche dalle cartelle in cui si trova. Se lo sposti dove è meno protetto, l'app prima ti avvisa. Fai clic su **Sposta comunque** per continuare.

![L'avviso prima che un file perda protezione](images/it/storage-12-move-warning.png)

Una cifratura non si può togliere. Solo una nuova cambia il livello.

## Copie dai messaggi e dai datapad

**Salva in Archivio** su un messaggio nei [Messaggi](Web-Messaggi#salvare-un-messaggio-o-un-file-nellarchivio) lo copia qui: il messaggio intero, o uno dei suoi allegati. **Salva in Archivio** su un file nei [Datapad](Web-Datapad#leggere-un-file-e-salvarne-una-copia) copia quel file.

- La copia va in cima all'albero, fuori da ogni cartella. Puoi spostarla come qualsiasi file.
- La copia non è cifrata, anche se il messaggio lo era. L'app ti avvisa prima di salvare una copia così.
- Conserva le immagini e i video dell'originale. Puoi toglierli quando modifichi la copia, ma non aggiungerne di nuovi.
- Se in cima c'è già un file con lo stesso nome, la copia prende un numero, per esempio `Cargo manifest (2)`.
- Ogni clic fa una copia in più.

I file dell'Archivio si possono anche [allegare a un messaggio](Web-Messaggi#allegare-file). Il messaggio conserva una sua copia, quindi le modifiche successive al file non lo raggiungono.

## Da sapere

- Un Archivio contiene al massimo 200 cartelle e file. Quando è pieno, l'app dice **Il tuo Archivio è pieno. Elimina qualcosa per fare spazio.**
- Se il personaggio ha fatto l'accesso su due dispositivi e da entrambi si cambia lo stesso file, il secondo vede **È stato modificato su un altro dispositivo. Copia il tuo testo, poi ricarica.** Copia il tuo testo, fai clic su **Ricarica** e rifai la modifica. Per uno spostamento o un'eliminazione, dice **È stato modificato su un altro dispositivo. Ricaricalo e riprova.**
- Se la connessione cade mentre salvi, fai di nuovo clic su **Salva**. Niente viene aggiunto due volte.
- Un personaggio che perde una rete conserva lì il suo Archivio: si riapre, uguale, quando il personaggio riottiene la rete.
- Quando i master cambiano la [rete predefinita](Glossario#rete-predefinita), un personaggio il cui Archivio lì contiene qualcosa mantiene quella rete come rete di gruppo.

![Una modifica fatta su un altro dispositivo](images/it/storage-7-changed.png)
