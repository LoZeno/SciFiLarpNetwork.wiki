🇬🇧 [English version](Management-Species-and-Character-Types) · [Torna alla panoramica](App-di-gestione)

# Specie e tipi di personaggio

Ogni personaggio può avere una **specie** (per esempio "Vulcaniano") e un **tipo di personaggio** (per esempio "Pilota di astronave"). Qui si gestiscono entrambi gli elenchi. Ogni voce può indicare:

- un **limite di attitudini**: quante attitudini un personaggio può scegliere;
- un'**attitudine di base**: un'attitudine che ogni personaggio di quella specie o di quel tipo riceve gratis.

Per scegliere le attitudini di base, creare prima le [Attitudini e abilità](Gestione-Attitudini-e-abilita). Aprire la schermata con **Specie e tipi di personaggio** nell'elenco di navigazione.

![La schermata Specie e tipi di personaggio](images/it/species-1-lists.png)

## I controlli

La schermata ha due elenchi affiancati: **Specie** a sinistra, **Tipi di personaggio** a destra. Ogni voce mostra il suo limite di attitudini e la sua attitudine di base.

| Controllo | Cosa fa |
| --- | --- |
| **Mostra archiviate** / **Mostra archiviati** (sopra ogni elenco) | Mostra anche le voci archiviate, contrassegnate con **(Archiviata)** o **(Archiviato)**. |
| **Nuova** / **Nuovo** (sotto ogni elenco) | Crea una specie o un tipo di personaggio. |
| **Modifica** | Apre la voce selezionata per modificarla. |
| **Archivia** / **Ripristina** | Nasconde una voce dalle nuove scelte, o la rende di nuovo disponibile. Non si elimina mai nulla. |

I lettori vedono entrambi gli elenchi ma non hanno pulsanti.

## Creare una specie o un tipo di personaggio

1. Fare clic su **Nuova** o **Nuovo** sotto l'elenco.
2. Compilare i campi:

   | Campo | Significato |
   | --- | --- |
   | **Nome** | Da 1 a 64 caratteri. Due specie, o due tipi di personaggio, non possono avere lo stesso nome. |
   | **Limite di attitudini** | Lasciarlo vuoto per nessun limite, oppure inserire un numero intero da 0 a 99. |
   | **Attitudine di base** | **Nessuna**, oppure l'attitudine che i personaggi ricevono quando viene scelta per loro questa voce. Sono proposte solo le attitudini non archiviate. |

   ![La finestra Nuova specie](images/it/species-2-new.png)

3. Fare clic su **Salva**.

Si può creare una voce anche dalla finestra del personaggio: scrivere un nome nuovo in **Specie** o **Tipo di personaggio** e salvare il personaggio. La nuova voce non ha limite di attitudini né attitudine di base; modificarla qui per aggiungerli.

Per cambiare una voce, selezionarla e fare clic su **Modifica**. La finestra è la stessa, con i valori attuali.

![La finestra Modifica specie](images/it/species-3-edit.png)

Se l'attitudine di base è stata archiviata dopo averla scelta, la finestra lo segnala. Si può mantenerla, ma una volta cambiata non si può sceglierla di nuovo.

## Come funziona il limite di attitudini

- Conta prima il limite del **tipo di personaggio**. Se il tipo di personaggio non ha un limite, conta quello della **specie**. Se nessuno dei due ne ha uno, il personaggio non ha limite.
- Le attitudini di base non contano nel limite.
- Le abilità con l'indicatore di gioco **Concede attitudine extra** alzano il limite di uno per ogni acquisto (vedi [Indicatori di gioco](Gestione-Attitudini-e-abilita#indicatori-di-gioco)).
- Se si abbassa un limite, i personaggi mantengono le loro attitudini. La loro finestra **Attitudini e abilità** mostra un avviso, e non possono scegliere nuove attitudini finché non rientrano nel limite.

## Come funzionano le attitudini di base

- Quando si sceglie una specie o un tipo di personaggio per un personaggio, questo riceve l'attitudine di base che la voce ha in quel momento.
- Se in seguito si cambia qui l'attitudine di base, i personaggi che hanno già la voce **mantengono quella vecchia**. La loro finestra **Attitudini e abilità** mostra allora, per esempio, "La specie ora dà: Telepatia", con **Aggiorna attitudini di base** (vedi [Attitudini e abilità di un personaggio](Gestione-Giocatori-e-personaggi#attitudini-e-abilità-di-un-personaggio)).
- Cambiare la specie o il tipo di personaggio di un personaggio sostituisce l'attitudine di base che veniva dalla voce precedente.
- Il server rifiuta una modifica che toglierebbe un'attitudine di base mentre un'abilità è acquistata tramite essa, o mentre un'altra attitudine del personaggio ne ha bisogno. La finestra elenca le abilità o le attitudini che lo impediscono.

## Archiviare una specie o un tipo di personaggio

1. Selezionare la voce.
2. Fare clic su **Archivia** e confermare.

   ![La conferma dell'archiviazione di un tipo di personaggio](images/it/species-4-archive-confirm.png)

I personaggi mantengono una voce archiviata, ma non è più possibile sceglierla per un personaggio. Scriverne il nome nella finestra del personaggio mostra un errore. Spuntare **Mostra archiviate** o **Mostra archiviati** e fare clic su **Ripristina** per renderla di nuovo disponibile.
