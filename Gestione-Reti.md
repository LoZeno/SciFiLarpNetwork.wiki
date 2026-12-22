🇬🇧 [English version](Management-Networks) · [Torna alla panoramica](App-di-gestione)

# Reti

Le **reti** sono le reti informatiche di gioco della propria ambientazione: per esempio una per ogni governo, fazione o pianeta. I personaggi appartengono alle reti, le notizie vengono pubblicate su una rete, e i giocatori scelgono una rete quando usano l'app web.

Una rete è la **rete predefinita**. Ogni PG la ha sempre, e così ogni PNG da cui non è stata tolta. I personaggi possono avere anche altre reti, dette **reti di gruppo** (vedi [Reti e caselle di un personaggio](Gestione-Giocatori-e-personaggi#reti-e-caselle-di-un-personaggio)). Creare le reti e scegliere quella predefinita **prima** di creare i personaggi. La schermata si apre con **Reti** nell'elenco di navigazione.

![La schermata Reti](images/it/networks-1-list.png)

## I controlli

| Controllo | A cosa serve |
| --- | --- |
| **Cerca** | Filtra l'elenco per nome o codice mentre si scrive. |
| **Mostra disattivate** | Mostra anche le reti disattivate. Sono indicate con **(Disattivata)**. |
| Elenco delle reti | Tutte le reti, con il codice tra parentesi quadre. La rete predefinita è indicata con **(Predefinita)**. |
| **Nuova** | Crea una rete. |
| **Modifica** | Apre la rete selezionata per modificarla. |
| **Imposta come predefinita** | Rende predefinita la rete selezionata. La vecchia rete predefinita smette di esserlo, ma i personaggi con una casella aperta in essa, o con qualcosa nel loro [Archivio](Web-Archivio) lì, la mantengono come rete di gruppo. |
| **Disattiva** / **Attiva** | Disattiva la rete selezionata, o la riattiva. |

Se nessuna rete è predefinita, un avviso sopra l'elenco chiede di sceglierne una.

![Una rete selezionata](images/it/networks-2-selected.png)

## Creare una rete

1. Fare clic su **Nuova**. Si apre la finestra Nuova rete.
2. Scrivere il **Codice**: da 1 a 32 caratteri tra lettere minuscole, cifre e trattini, per esempio `core-worlds`. **Il codice non potrà essere modificato.**
3. Scrivere il **Nome** e, se si vuole, una **Descrizione** (fino a 2.000 caratteri).
4. Scegliere un **Tema**: Blu, Rosso, Verde, Giallo, Ambra, Grigio o Viola (vedere [I temi](#i-temi)). Un quadratino accanto a ogni nome mostra i colori del tema. Il tema stabilisce i colori e lo sfondo che i giocatori vedono su questa rete, e la finestra mostra quello sfondo sotto **Immagine di sfondo**.
5. Per usare un'immagine di sfondo propria, fare clic su **Scegli immagine…** e scegliere un file PNG, JPEG o WebP (fino a 2 MB e 4096 × 4096 pixel). Sostituisce lo sfondo del tema, e la finestra mostra la propria immagine al suo posto. **Rimuovi immagine** torna allo sfondo del tema.

   ![La finestra Nuova rete](images/it/networks-3-new.png)

6. Fare clic su **Salva**.

## Modificare una rete

1. Selezionare la rete nell'elenco.
2. Fare clic su **Modifica**. Si può cambiare tutto tranne il codice, che è visibile ma non modificabile. La finestra mostra l'immagine di sfondo propria della rete, o lo sfondo del tema se non ne ha una.

   ![La finestra Modifica rete](images/it/networks-4-edit.png)

3. Fare clic su **Salva**.

## I temi

Ogni tema ha un'immagine di sfondo: una piastra di metallo, una griglia colorata e un disco con un emblema. Una rete senza un'immagine di sfondo propria mostra l'immagine del suo tema, così una rete nuova appare finita fin dall'inizio.

| Tema | Emblema sul disco |
| --- | --- |
| Blu | Una stella a quattro punte |
| Rosso | Una fenice ad ali spiegate |
| Verde | Una ruota dentata massiccia |
| Giallo | Tre ottagoni uno dentro l'altro |
| Ambra, Grigio, Viola | Una stella a quattro punte, come il Blu, nei propri colori |

## Scegliere la rete predefinita

1. Selezionare la rete.
2. Fare clic su **Imposta come predefinita** e confermare.

   ![Conferma della nuova rete predefinita](images/it/networks-5-make-default.png)

La rete predefinita deve essere attiva.

Ogni PG, e ogni PNG che ha la rete predefinita, ora ha la nuova rete predefinita. Cambiare la rete predefinita non chiude mai una casella né un Archivio: un personaggio con una casella aperta nella vecchia rete predefinita, o con cartelle o file nel suo [Archivio](Web-Archivio) lì, mantiene quella rete come rete di gruppo, con la sua casella, i suoi messaggi e i suoi file. Un personaggio da cui un amministratore aveva già tolto la rete non la riottiene. La conferma indica quanti personaggi la mantengono, contando ciascuno una volta, per esempio *3 personaggi mantengono l'attuale rete predefinita come rete di gruppo, così le loro caselle e i loro Archivi restano aperti.* Se non ce ne sono, non li nomina.

## Disattivare o attivare una rete

1. Selezionare la rete.
2. Fare clic su **Disattiva** e confermare.

   ![Conferma della disattivazione di una rete](images/it/networks-6-disable.png)

Una rete disattivata conserva i suoi personaggi, le notizie e lo storico, ma non può più essere scelta per nuovi personaggi o nuove notizie. La rete predefinita non può essere disattivata: prima rendere predefinita un'altra rete. Per riattivare una rete, spuntare **Mostra disattivate**, selezionarla e fare clic su **Attiva**.

Le reti non vengono mai eliminate.
