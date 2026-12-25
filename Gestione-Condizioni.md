🇬🇧 [English version](Management-Conditions) · [Torna alla panoramica](App-di-gestione)

# Condizioni

Le **condizioni** sono gli stati di gioco che un personaggio può avere: malattie, infezioni, impianti, ferite e così via. Prima si descrive ogni condizione nel **catalogo delle condizioni**, poi si **assegnano** le condizioni ai personaggi.

Servono dei [personaggi](Gestione-Giocatori-e-personaggi) a cui assegnare le condizioni. La schermata si apre con **Condizioni** nell'elenco di navigazione.

![La schermata Condizioni](images/it/conditions-1-list.png)

## I controlli

| Controllo | A cosa serve |
| --- | --- |
| Casella di ricerca e **Cerca** | Trova i personaggi per nome o numero. |
| **Mostra archiviati** | Mostra anche i personaggi archiviati. |
| **Mostra tutti i personaggi** | Esce dalla ricerca e mostra di nuovo tutti i personaggi. |
| Elenco **Personaggi** | 50 personaggi per pagina, ognuno con numero e giocatore. Fare clic su uno per vederne le condizioni. |
| **Precedente** / **Successiva** | Passa da una pagina all'altra. |
| Elenco **Condizioni** | Le condizioni del personaggio selezionato, con la data in cui sono state assegnate. Le condizioni archiviate sono indicate. |
| **Descrizione** | La descrizione della condizione selezionata. |
| **Assegna…** | Dà una condizione al personaggio selezionato. |
| **Rimuovi** | Toglie al personaggio la condizione selezionata. |
| **Catalogo delle condizioni…** | Apre l'elenco di tutte le condizioni, per crearle e modificarle. |

## Creare le condizioni

1. Fare clic su **Catalogo delle condizioni…**. Si apre la finestra Catalogo delle condizioni.

   ![La finestra Catalogo delle condizioni](images/it/conditions-5-catalog.png)

2. Fare clic su **Nuova condizione**.
3. Scrivere il **Nome** (fino a 64 caratteri, unico) e la **Descrizione** (fino a 2.000 caratteri), per esempio i sintomi e cosa la cura. Si possono anche aggiungere dei [codici campione](#dare-dei-codici-campione-a-una-condizione).

   ![La finestra Nuova condizione](images/it/conditions-6-new.png)

4. Fare clic su **Salva**.

Per modificare una condizione, selezionarla e fare clic su **Modifica**.

![La finestra Modifica condizione](images/it/conditions-7-edit.png)

Per nascondere una condizione non più usata, selezionarla, fare clic su **Archivia** e confermare. I personaggi che la hanno la mantengono, ma non si può più assegnare. Spuntare **Mostra archiviate** e fare clic su **Ripristina** per rimetterla. Le condizioni non vengono mai eliminate.

Fare clic su **Chiudi** alla fine.

## Dare dei codici campione a una condizione

Un **codice campione** è un codice breve da scrivere su un oggetto di scena, come `XK42` su una fiala. Un giocatore che lo digita o lo scansiona nella pagina [Analisi medica](Web-Analisi-medica) dell'app web scopre il nome e la descrizione della condizione.

1. Nella finestra **Catalogo delle condizioni**, fare clic su **Nuova condizione**, oppure selezionare una condizione e fare clic su **Modifica**.
2. Sotto **Codici campione**, scrivere un codice da 3 a 16 lettere e cifre e fare clic su **Aggiungi codice**. Maiuscole e minuscole non contano: i codici sono sempre mostrati in maiuscolo.
3. Per togliere un codice, fare clic su **Rimuovi** accanto a esso.
4. Fare clic su **Salva**. Niente cambia finché non si salva.

Una condizione può avere più codici, o nessuno. Due condizioni non possono avere lo stesso codice: la finestra indica allora il codice e la condizione che lo ha già, comprese quelle archiviate. I codici di una condizione archiviata funzionano ancora.

Il catalogo mostra i **Codici campione** della condizione selezionata.

## Assegnare una condizione a un personaggio

1. Selezionare il personaggio nell'elenco **Personaggi**. Usare la casella di ricerca per trovarlo.
2. Fare clic su **Assegna…**. La finestra elenca le condizioni che il personaggio non ha ancora.
3. Fare clic su una condizione per leggerne la descrizione.

   ![La finestra Assegna una condizione](images/it/conditions-2-assign.png)

4. Fare clic su **Assegna** e confermare.

   ![Conferma dell'assegnazione](images/it/conditions-3-assign-confirm.png)

Un personaggio può avere ogni condizione una sola volta.

## Rimuovere una condizione da un personaggio

1. Selezionare il personaggio, poi la condizione nell'elenco **Condizioni**.
2. Fare clic su **Rimuovi** e confermare.

   ![Conferma della rimozione](images/it/conditions-4-remove-confirm.png)

La condizione resta nel catalogo e si può assegnare di nuovo in seguito.
