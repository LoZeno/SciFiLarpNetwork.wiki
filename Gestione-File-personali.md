🇬🇧 [English version](Management-Personal-Files) · [Torna alla panoramica](App-di-gestione)

# File personali

La schermata **File personali** mostra gli [Archivi](Glossario#archivio) di un personaggio: le cartelle e i file che conserva su ogni rete, come il personaggio li vede nell'[app web](Web-Archivio). La schermata si limita a leggere. I personaggi cambiano i propri file nell'app web.

Possono aprirla sia gli amministratori sia i lettori. Si trova nell'elenco di navigazione, dopo **Messaggi**.

Prima di iniziare servono:

- il personaggio, in [Giocatori e personaggi](Gestione-Giocatori-e-personaggi);
- le [Reti](Gestione-Reti) che il personaggio ha.

![I file personali di un personaggio, con un file selezionato](images/it/personal-files-1-file.png)

## I controlli

| Controllo | A cosa serve |
| --- | --- |
| **Cerca per nome, numero o etichetta dell'Archivio** | Trova i personaggi per nome, per numero del personaggio o per etichetta di un Archivio, come `#3f2c…@crew`. Fare clic su **Cerca** o premere Invio. |
| **Mostra archiviati** | Trova anche i personaggi archiviati, segnati **(Archiviato)**. I loro file si possono ancora leggere. Selezionarla o deselezionarla ripete l'ultima ricerca. |
| **Personaggio** | Sceglie uno dei personaggi trovati. Se la ricerca ne trova uno solo, viene scelto subito. |
| **Archivio** | Sceglie quale Archivio mostrare. Ce n'è uno per ogni rete che il personaggio ha, in ordine di nome della rete, ognuno con la sua etichetta (vedi [Etichette degli Archivi](#etichette-degli-archivi)). Un Archivio indicato con **(chiuso)** appartiene a una rete che il personaggio non ha più (vedi [Archivi chiusi](#archivi-chiusi)). Se il personaggio ha un solo Archivio, viene scelto subito e l'elenco è disattivato. |
| **Ordine** | Ordina l'albero **Per nome**, dalla A alla Z, o **Per creazione**, dal più vecchio. Le cartelle vengono sempre prima dei file. |
| **Cartelle e file** | L'albero dell'Archivio scelto. Fare clic sulla freccia accanto a una cartella per aprirla o chiuderla. Fare clic su una cartella o su un file per vederlo a destra. |
| **Elemento selezionato** | Il nome della cartella o del file, quando è stato creato, quando è stato modificato l'ultima volta e il suo [livello di cifratura](Glossario#livello-di-cifratura). Se è stato cifrato, la **Cronologia delle cifrature**. Per un file, il suo testo, con immagini e video. |
| **Ricarica** | Carica di nuovo gli Archivi, per vedere le ultime modifiche del personaggio. L'Archivio scelto, le cartelle aperte e l'elemento selezionato restano. |

## Vedere i file di un personaggio

1. Fare clic su **File personali** nell'elenco di navigazione.
2. Scrivere il nome, il numero o l'etichetta dell'Archivio del personaggio e fare clic su **Cerca**. Per un personaggio archiviato, selezionare anche **Mostra archiviati**.
3. Se vengono trovati più personaggi, sceglierne uno in **Personaggio**.
4. Scegliere un **Archivio**.
5. Aprire le cartelle e fare clic su un file per leggerlo.

Se nulla corrisponde, la schermata mostra **Nessun risultato trovato.** Se corrispondono più di 50 personaggi, sono elencati solo i primi 50 e la schermata chiede di scrivere una parte più lunga del nome, o il numero. Un Archivio che il personaggio non ha mai usato mostra **Questo Archivio non ha cartelle né file.** Un personaggio senza reti mostra **Questo personaggio non ha alcun Archivio.**

Un file o una cartella mostra come **Ultima modifica** il momento in cui è stato aggiunto, modificato o rinominato. Spostarlo in un'altra cartella non la cambia.

## Etichette degli Archivi

Ogni Archivio che il personaggio ha usato mostra la sua etichetta, per esempio `Crew · #3f2c9a10-…@crew`: l'identificativo dell'Archivio, poi `@` e il codice della rete. È la stessa etichetta che un hacker vede per un account senza una casella di posta aperta, così si capisce di quale Archivio parla un giocatore.

Per trovare il personaggio da un'etichetta, scriverla nella ricerca. La ricerca accetta anche il solo identificativo, con o senza `#`, e non distingue maiuscole e minuscole nel codice della rete. Un'etichetta con il codice di un'altra rete non trova nulla.

Un Archivio che nessuno ha ancora usato non ha un identificativo, quindi mostra **Non ancora usato**. Aprirlo qui non gliene assegna uno.

Anche la ricerca dei personaggi in [Giocatori e personaggi](Gestione-Giocatori-e-personaggi) trova i personaggi per etichetta.

## Archivi chiusi

Quando un personaggio perde una rete, conserva il suo Archivio su quella rete, ma non può aprirlo nell'app web. La schermata lo elenca comunque, indicato con **(chiuso)**, così si può leggere ciò che contiene. L'Archivio si riapre, invariato, quando il personaggio riottiene la rete.

Una rete che il personaggio non ha più compare solo se il suo Archivio contiene qualcosa.

![L'elenco degli Archivi, con un Archivio chiuso e uno non ancora usato](images/it/personal-files-2-closed-storage.png)

## Livelli di cifratura

La schermata mostra ogni cartella e ogni file, qualunque sia il suo livello. Una cartella o un file con un livello diverso da 0 lo mostra nell'albero, per esempio "Contatti (livello 2)". Un elemento che richiede un [hack a parte](Glossario#hack-a-parte) è indicato anche con **[hack a parte]**, e il riquadro **Elemento selezionato** spiega perché.

I giocatori cifrano i loro file con l'aiuto di un personaggio esperto di sicurezza informatica: vedi [Archivio](Web-Archivio#cifrare-un-file-o-una-cartella). La **Cronologia delle cifrature** elenca ogni cifratura dell'elemento selezionato, dalla più recente: il livello, chi ha aiutato e quando. Qui i livelli non si possono cambiare.

## Da sapere

- La schermata mostra l'Archivio com'era quando è stato caricato. Fare clic su **Ricarica** per vedere le modifiche successive.
- Se un file è stato rimosso dopo il caricamento dell'albero, facendo clic su di esso compare **Non è stato possibile trovare le informazioni richieste.** Fare clic su **Ricarica**.
- Se la rete non risponde durante il caricamento, compare un errore. Fare clic su **Ricarica** per riprovare.
- Gli orari sono mostrati nel fuso orario del computer.
