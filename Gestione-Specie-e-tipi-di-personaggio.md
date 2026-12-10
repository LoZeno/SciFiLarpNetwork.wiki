🇬🇧 [English version](Management-Species-and-Character-Types) · [Torna alla panoramica](App-di-gestione)

# Specie e tipi di personaggio

Ogni personaggio può avere una **specie** (per esempio "Vulcaniano") e un **tipo di personaggio** (per esempio "Pilota di astronave" o "Contrabbandiere", o categorie più ampie come "Biologico" e "Droide"). Qui si gestiscono entrambi gli elenchi.

- Una **specie** può dare **abilità di base**: abilità che ogni personaggio di quella specie riceve gratis, per esempio "Pensiero logico".
- Un **tipo di personaggio** può indicare un **limite di attitudini** (quante attitudini un personaggio può scegliere) e un'**attitudine di base** (un'attitudine che ogni personaggio di quel tipo riceve gratis).

Creare prima le [Attitudini e abilità](Gestione-Attitudini-e-abilita). Aprire la schermata con **Specie e tipi di personaggio** nell'elenco di navigazione.

![La schermata Specie e tipi di personaggio](images/it/species-1-lists.png)

## I controlli

La schermata ha due elenchi affiancati: **Specie** a sinistra, **Tipi di personaggio** a destra. Ogni specie mostra le sue abilità di base; ogni tipo di personaggio mostra il suo limite di attitudini e la sua attitudine di base.

| Controllo | Cosa fa |
| --- | --- |
| **Mostra archiviate** / **Mostra archiviati** (sopra ogni elenco) | Mostra anche le voci archiviate, contrassegnate con **(Archiviata)** o **(Archiviato)**. |
| **Nuova** / **Nuovo** (sotto ogni elenco) | Crea una specie o un tipo di personaggio. |
| **Modifica** | Apre la voce selezionata per modificarla. |
| **Archivia** / **Ripristina** | Nasconde una voce dalle nuove scelte, o la rende di nuovo disponibile. Non si elimina mai nulla. |

I lettori vedono entrambi gli elenchi ma non hanno pulsanti.

## Creare una specie

1. Fare clic su **Nuova** sotto **Specie**.
2. Scrivere il **Nome**: da 1 a 64 caratteri. Due specie non possono avere lo stesso nome.
3. Aggiungere le eventuali abilità di base: scegliere un'abilità nell'elenco in basso e fare clic su **Aggiungi abilità**. Sono proposte solo le abilità non archiviate.
   - Il numero accanto a un'abilità indica quante volte la specie la dà. Solo un'abilità acquistabile più volte può essere data più volte (da 1 a 99); per le altre resta 1.
   - **Rimuovi** toglie un'abilità dall'elenco.
   - Un elenco lungo scorre, e la finestra si può ridimensionare. **Salva** e **Annulla** restano sempre in basso.

   ![La finestra Nuova specie](images/it/species-2-new.png)

4. Fare clic su **Salva**.

Per cambiare una specie, selezionarla e fare clic su **Modifica**. La finestra è la stessa, con i valori attuali.

![La finestra Modifica specie](images/it/species-3-edit.png)

Un'abilità archiviata dopo averla aggiunta resta nell'elenco, ma una volta rimossa non si può aggiungerla di nuovo.

Allo stesso modo, se un'abilità non è più ad acquisto multiplo dopo che le è stato dato un numero maggiore di 1, si può mantenere quel numero o abbassarlo, ma non aumentarlo.

## Creare un tipo di personaggio

1. Fare clic su **Nuovo** sotto **Tipi di personaggio**.
2. Compilare i campi:

   | Campo | Significato |
   | --- | --- |
   | **Nome** | Da 1 a 64 caratteri. Due tipi di personaggio non possono avere lo stesso nome. |
   | **Limite di attitudini** | Lasciarlo vuoto per nessun limite, oppure inserire un numero intero da 0 a 99. |
   | **Attitudine di base** | **Nessuna**, oppure l'attitudine che i personaggi ricevono quando viene scelto per loro questo tipo di personaggio. Sono proposte solo le attitudini non archiviate. |

3. Fare clic su **Salva**.

![La finestra Modifica tipo di personaggio](images/it/species-5-edit-type.png)

Se l'attitudine di base è stata archiviata dopo averla scelta, la finestra lo segnala. Si può mantenerla, ma una volta cambiata non si può sceglierla di nuovo.

Si può creare una voce anche dalla finestra del personaggio: scrivere un nome nuovo in **Specie** o **Tipo di personaggio** e salvare il personaggio. La nuova voce non dà nulla; modificarla qui per aggiungere abilità di base, un limite di attitudini o un'attitudine di base.

## Come funziona il limite di attitudini

- Il limite viene dal **tipo di personaggio**. Un personaggio senza tipo di personaggio, o il cui tipo non ha un limite, non ha limite.
- L'attitudine di base non conta nel limite.
- Le abilità con l'indicatore di gioco **Concede attitudine extra** alzano il limite di uno per ogni acquisto, e le abilità di base con quell'indicatore di uno per ogni volta che la specie le dà (vedi [Indicatori di gioco](Gestione-Attitudini-e-abilita#indicatori-di-gioco)).
- Se si abbassa un limite, i personaggi mantengono le loro attitudini. Lo stesso vale quando un'attitudine scelta smette di essere l'attitudine di base e inizia a contare. La loro finestra **Attitudini e abilità** mostra un avviso, e non possono scegliere nuove attitudini finché non rientrano nel limite.

## Come funzionano le abilità di base

- Le abilità di base sono gratuite: non costano punti e non richiedono un'attitudine.
- Il personaggio non deve soddisfarne i prerequisiti, ma contano come possedute per i prerequisiti di altre abilità.
- Un'abilità di base acquistabile più volte si può anche acquistare in aggiunta a quanto dà la specie. Le altre abilità di base non si possono acquistare.
- Sul cartellino del personaggio, le abilità di base sono elencate per prime, sotto un'attitudine con il nome della specie.

## Come si mantengono le voci di base

- Quando si sceglie una specie o un tipo di personaggio per un personaggio, questo riceve le abilità di base o l'attitudine di base che la voce ha in quel momento.
- Se in seguito le si cambia qui, i personaggi che hanno già la voce **mantengono quelle vecchie**. La loro finestra **Attitudini e abilità** mostra allora, per esempio, "La specie ora dà: Pensiero logico, Forza ×2", con **Aggiorna attitudini e abilità di base** (vedi [Attitudini e abilità di un personaggio](Gestione-Giocatori-e-personaggi#attitudini-e-abilità-di-un-personaggio)).
- Cambiare la specie o il tipo di personaggio di un personaggio sostituisce le voci di base che venivano dalla voce precedente.
- Il server rifiuta una modifica che renderebbe il personaggio non valido, per esempio togliere un'attitudine di base mentre un'abilità è acquistata tramite essa, o un'abilità di base di cui un'altra abilità ha bisogno. La finestra elenca le abilità o le attitudini che lo impediscono.

## Archiviare una specie o un tipo di personaggio

1. Selezionare la voce.
2. Fare clic su **Archivia** e confermare.

   ![La conferma dell'archiviazione di un tipo di personaggio](images/it/species-4-archive-confirm.png)

I personaggi mantengono una voce archiviata, ma non è più possibile sceglierla per un personaggio. Scriverne il nome nella finestra del personaggio mostra un errore. Spuntare **Mostra archiviate** o **Mostra archiviati** e fare clic su **Ripristina** per renderla di nuovo disponibile.
