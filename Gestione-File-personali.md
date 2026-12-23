🇬🇧 [English version](Management-Personal-Files) · [Torna alla panoramica](App-di-gestione)

# File personali

La finestra **File personali** mostra l'[Archivio](Glossario#archivio) di un personaggio: le cartelle e i file che conserva su ogni rete, come il personaggio li vede nell'[app web](Web-Archivio). La finestra si limita a leggere. I personaggi cambiano i propri file nell'app web.

Possono aprirla sia gli amministratori sia i lettori.

Prima di iniziare servono:

- il personaggio, in [Giocatori e personaggi](Gestione-Giocatori-e-personaggi);
- le [Reti](Gestione-Reti) che il personaggio ha.

![I file personali di un personaggio, con un file selezionato](images/it/personal-files-1-file.png)

## I controlli

| Controllo | A cosa serve |
| --- | --- |
| **Archivio** | Sceglie quale Archivio mostrare. Ce n'è uno per ogni rete che il personaggio ha, in ordine di nome della rete. Un Archivio indicato con **(chiuso)** appartiene a una rete che il personaggio non ha più (vedi [Archivi chiusi](#archivi-chiusi)). Se il personaggio ha un solo Archivio, viene scelto subito. |
| **Ordine** | Ordina l'albero **Per nome**, dalla A alla Z, o **Per creazione**, dal più vecchio. Le cartelle vengono sempre prima dei file. |
| **Cartelle e file** | L'albero dell'Archivio scelto. Fare clic sulla freccia accanto a una cartella per aprirla o chiuderla. Fare clic su una cartella o su un file per vederlo a destra. |
| **Elemento selezionato** | Il nome della cartella o del file e il suo [livello di cifratura](Glossario#livello-di-cifratura). Per un file, il suo testo, con immagini e video. |
| **Ricarica** | Carica di nuovo l'Archivio, per vedere le ultime modifiche del personaggio. Le cartelle aperte restano aperte. |
| **Chiudi** | Chiude la finestra. |

## Vedere i file di un personaggio

1. In [Giocatori e personaggi](Gestione-Giocatori-e-personaggi), selezionare il giocatore, poi il personaggio. Selezionare un solo personaggio.
2. Fare clic su **File personali…**, accanto a **Mostra archiviati** sopra l'elenco dei personaggi.

   ![Il pulsante File personali… accanto a Mostra archiviati, sopra l'elenco dei personaggi](images/it/players-2-character-selected.png)

3. Scegliere un **Archivio**.
4. Aprire le cartelle e fare clic su un file per leggerlo.

Un Archivio che il personaggio non ha mai usato mostra **Questo Archivio non ha cartelle né file.** Un personaggio senza reti mostra **Questo personaggio non ha alcun Archivio.**

## Archivi chiusi

Quando un personaggio perde una rete, conserva il suo Archivio su quella rete, ma non può aprirlo nell'app web. La finestra lo elenca comunque, indicato con **(chiuso)**, così si può leggere ciò che contiene. L'Archivio si riapre, invariato, quando il personaggio riottiene la rete.

Una rete che il personaggio non ha più compare solo se il suo Archivio contiene qualcosa.

![Un Archivio chiuso](images/it/personal-files-2-closed-storage.png)

## Livelli di cifratura

La finestra mostra ogni cartella e ogni file, qualunque sia il suo livello. Una cartella o un file con un livello diverso da 0 lo mostra nell'albero, per esempio "Contatti (livello 2)". Un elemento che richiede un [hack a parte](Glossario#hack-a-parte) è indicato anche con **[hack a parte]**, e il riquadro **Elemento selezionato** spiega perché.

Per ora ogni cartella e ogni file di un Archivio è al livello 0, quindi non compaiono ancora livelli né hack a parte. I livelli negli Archivi arrivano con un aggiornamento successivo.

## Da sapere

- La finestra mostra l'Archivio com'era quando è stata aperta. Fare clic su **Ricarica** per vedere le modifiche successive.
- Se un file è stato rimosso dopo il caricamento dell'albero, facendo clic su di esso compare **Non è stato possibile trovare le informazioni richieste.** Fare clic su **Ricarica**.
