🇬🇧 [English version](Management-Card-Templates) · [Torna alla panoramica](App-di-gestione)

# Modelli dei cartellini

Tutti i cartellini stampati usano un **modello** che ne decide l'aspetto. L'app ha un modello predefinito per ogni tipo di cartellino, quindi **questa schermata serve solo se si vuole cambiare l'aspetto dei cartellini**, per esempio per aggiungere il logo del proprio gioco o cambiare i colori.

Un modello è un file di testo nel linguaggio **Typst** (`.typ`), un linguaggio per impaginare pagine da stampare. Per cambiare un modello serve qualcuno che sappia modificare i file Typst. Si può sempre tornare al predefinito.

La schermata si apre con **Modelli dei cartellini** nell'elenco di navigazione.

![La schermata Modelli dei cartellini](images/it/cardtemplates-1-screen.png)

## I controlli

C'è una riga per ogni tipo di cartellino:

| Riga | Usata per |
| --- | --- |
| **Cartellini dei personaggi** | I cartellini dei [personaggi](Gestione-Giocatori-e-personaggi#stampare-i-cartellini-dei-personaggi). |
| **Cartellini degli oggetti** | I cartellini degli [oggetti](Gestione-Oggetti#stampare-i-cartellini-degli-oggetti). |
| **Cartellini degli ingredienti** | I cartellini delle [sostanze](Gestione-Sostanze#stampare-i-cartellini-delle-sostanze) con il ruolo di ingrediente. |
| **Cartellini delle sostanze** | I cartellini di medicinali, tossine e droghe. |
| **Cartellini dei datapad** | I cartellini dei [datapad](Gestione-Datapad#stampare-i-cartellini-dei-datapad). |
| **Tessere di accesso** | Le [tessere di accesso alla rete](Gestione-Eventi#stampare-le-tessere-di-accesso) di un evento. |

Accanto al nome, ogni riga indica **Predefinito**, oppure **Caricato da** un amministratore con data e ora. Ogni riga ha questi pulsanti:

| Pulsante | A cosa serve |
| --- | --- |
| **Scarica** | Salva sul computer il modello in uso. Scaricare quello predefinito per partire da lì. |
| **Anteprima file…** | Scegliere un file `.typ`: l'app stampa dei cartellini di esempio con quel file e apre il PDF. Non viene salvato nulla. |
| **Carica…** | Scegliere un file `.typ` da usare d'ora in poi. |
| **Ripristina il predefinito** | Torna al modello predefinito, dopo una conferma. Disattivato mentre si usa il predefinito. |

## Cambiare l'aspetto di un tipo di cartellino

1. Fare clic su **Scarica** nella riga di quel tipo di cartellino e salvare il file.
2. Modificare il file con un editor di testo (o chiedere a qualcuno che conosce Typst di farlo).
3. Fare clic su **Anteprima file…** e scegliere il proprio file. L'app stampa dei cartellini di esempio con dati inventati e li apre. Controllare che tutto ci stia, anche i nomi molto lunghi.
4. Quando va bene, fare clic su **Carica…** e scegliere il file. La riga ora mostra **Caricato da** con il proprio nome.

D'ora in poi, ogni cartellino di quel tipo viene stampato con il nuovo modello. I cartellini già stampati non cambiano.

Un modello caricato resta in uso anche dopo un aggiornamento dell'app. I cartellini di oggetti e sostanze ora si piegano e hanno un codice da digitare: chi ha caricato un proprio modello per questi cartellini scarichi quello predefinito e riparta da lì, oppure faccia clic su **Ripristina il predefinito**.

Regole:

- Il file può essere grande fino a 256 KB.
- Il modello non può caricare altri file né pacchetti Typst.
- Prima di salvare, l'app stampa i cartellini di esempio con il nuovo file. Se non riesce, non viene salvato nulla e l'errore di Typst compare in un riquadro sotto i pulsanti della riga.

Un modello che funziona con i cartellini di esempio può comunque non funzionare con i dati reali. Se la stampa non riesce dopo un caricamento, fare clic su **Ripristina il predefinito** e correggere il file.

## Tornare al modello predefinito

1. Fare clic su **Ripristina il predefinito** nella riga.
2. Confermare. Il modello caricato viene rimosso e la riga mostra di nuovo **Predefinito**.
