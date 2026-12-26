🇬🇧 [English version](Management-Game-Settings) · [Torna alla panoramica](App-di-gestione)

# Impostazioni di gioco

Le regole del gioco che si possono cambiare durante un evento: quanto aspettano i giocatori per un risultato, se un tentativo fallito consuma i cartellini scansionati e quali funzioni non richiedono un'abilità.

Il banco tecnico è ancora in costruzione. I suoi valori si possono già impostare: iniziano a contare quando è pronto.

La schermata si apre con **Impostazioni di gioco** nell'elenco di navigazione. I [lettori](Glossario#lettore) vedono tutti i valori ma non possono cambiare nulla.

![La schermata Impostazioni di gioco](images/it/gamesettings-1-screen.png)

## I controlli

La schermata ha tre sezioni. Accanto a ogni impostazione si vede il valore **Predefinito**, quello di una nuova installazione. Ogni sezione ha i propri pulsanti, che agiscono solo su quella sezione:

| Pulsante | Cosa fa |
| --- | --- |
| **Salva** | Salva le modifiche della sezione, dopo una conferma. |
| **Annulla le modifiche** | Rimette i valori salvati. Non viene salvato nulla. |
| **Ripristina i predefiniti** | Salva i valori predefiniti della sezione, dopo una conferma. Disattivato quando la sezione li ha già. |

### Tempi di attesa

Quanto aspettano i giocatori per il risultato, in secondi interi da 0 a 600.

| Impostazione | Predefinito |
| --- | --- |
| **Analisi medica (secondi)** | 30 |
| **Laboratorio di chimica medica (secondi)** | 45 |
| **Laboratorio biochimico (secondi)** | 45 |
| **Banco tecnico (secondi)** | 45 |

Una modifica vale solo per i tentativi iniziati dopo. Chi sta già aspettando mantiene il tempo con cui ha iniziato.

### Il fallimento consuma i componenti

Un interruttore per ogni banco di lavoro: **Laboratorio di chimica medica**, **Laboratorio biochimico** e **Banco tecnico**. Sono tutti disattivi all'inizio.

- **Disattivo:** dopo un tentativo fallito i giocatori conservano i cartellini scansionati.
- **Attivo:** un tentativo fallito consuma tutti i cartellini scansionati, come un successo. Un tentativo che fallisce solo perché il livello del personaggio è troppo basso non consuma nulla.

Una modifica vale solo per i tentativi iniziati dopo.

### Aperto a tutti

Un interruttore per ognuna delle funzioni qui sotto. Sono tutti disattivi all'inizio. Quando un interruttore è attivo, ogni personaggio che ha effettuato l'accesso può usare la funzione senza un'abilità con il suo [indicatore di gioco](Gestione-Attitudini-e-abilita#indicatori-di-gioco):

| Funzione | Indicatore di gioco non più richiesto |
| --- | --- |
| **Identificazione delle sostanze** (vedi [Identifica sostanza](Web-Identifica-sostanza)) | Consente l'identificazione chimica |
| **Identificazione delle tossine** (vedi [Identifica sostanza](Web-Identifica-sostanza)) | Consente l'identificazione delle tossine |
| **Analisi medica** (vedi [Analisi medica](Web-Analisi-medica)) | Consente analisi medica |
| **Laboratorio di chimica medica** (vedi [Laboratorio di chimica medica](Web-Laboratorio-di-chimica-medica)) | Accesso al laboratorio di chimica medica |
| **Laboratorio biochimico** (vedi [Laboratorio biochimico](Web-Laboratorio-biochimico)) | Accesso al laboratorio biochimico |
| **Banco tecnico** | Accesso al banco tecnico |

Un'abilità con l'indicatore **Migliora…** corrispondente alza comunque il livello del personaggio. Una modifica vale subito.

## Cambiare un'impostazione

1. Scrivere il nuovo tempo, oppure attivare o disattivare l'interruttore.
2. Fare clic su **Salva** nella stessa sezione.
3. Confermare con **Salva**.

![La conferma prima di salvare](images/it/gamesettings-3-save.png)

Un tempo di attesa che non è un numero intero da 0 a 600 mostra un errore sotto la casella, e **Salva** resta disattivato finché non viene corretto.

![Un tempo di attesa troppo lungo](images/it/gamesettings-2-invalid.png)

Le modifiche non salvate restano sulla schermata mentre si visitano le altre schermate. Si perdono quando si esce, ci si riconnette o si chiude l'app.

## Tornare ai valori predefiniti

1. Fare clic su **Ripristina i predefiniti** nella sezione.
2. Confermare con **Ripristina i predefiniti**. Le altre sezioni non cambiano.

![La conferma prima di ripristinare i valori predefiniti](images/it/gamesettings-4-restore.png)

## Se qualcun altro ha cambiato la stessa sezione

La modifica non viene salvata e la schermata mostra i valori salvati dall'altro amministratore. Ripetere la modifica se serve ancora. Due amministratori possono cambiare sezioni diverse nello stesso momento.
