🇬🇧 [English version](Management-Talents-and-Skills) · [Torna alla panoramica](App-di-gestione)

# Attitudini e abilità

Le **abilità** sono ciò che i personaggi possono apprendere: hacking, pronto soccorso, scasso e così via. Le **attitudini** sono gruppi di abilità, come una professione o una scuola. Un personaggio sceglie prima le attitudini, poi acquista le abilità attraverso di esse (vedi [Giocatori e personaggi](Gestione-Giocatori-e-personaggi#attitudini-e-abilità-di-un-personaggio)).

Creare attitudini e abilità **prima** di assegnarle ai personaggi. La schermata si apre con **Attitudini e abilità** nell'elenco di navigazione.

![La schermata Attitudini e abilità](images/it/talents-1-list.png)

## I controlli

La schermata ha due elenchi affiancati.

| Controllo | A cosa serve |
| --- | --- |
| Elenco **Attitudini** (a sinistra) | Tutte le attitudini. Fare clic su una per vederne le abilità a destra. |
| Elenco **Abilità** (a destra) | Le abilità dell'attitudine selezionata. |
| **Mostra archiviate** (sopra ogni elenco) | Mostra anche le attitudini o abilità archiviate. Sono indicate con **(Archiviata)**. |
| **Nuova** (sotto ogni elenco) | Crea un'attitudine o un'abilità. |
| **Modifica** | Apre l'attitudine o l'abilità selezionata per modificarla. |
| **Archivia** / **Ripristina** | Esclude un'attitudine o un'abilità dalle nuove scelte, o la rimette. Non si elimina mai nulla. |

![Un'abilità selezionata](images/it/talents-2-skill-selected.png)

## Creare un'attitudine

1. Fare clic su **Nuova** sotto l'elenco **Attitudini**.
2. Scrivere il **Nome** (da 1 a 64 caratteri, non già usato) e, se si vuole, una **Descrizione**.

   ![La finestra Nuova attitudine](images/it/talents-3-new-talent.png)

3. Se solo alcuni personaggi possono scegliere l'attitudine, impostarne i prerequisiti (vedi sotto).
4. Fare clic su **Salva**.

Per modificare un'attitudine, selezionarla e fare clic su **Modifica**. La finestra è la stessa.

![La finestra Modifica attitudine](images/it/talents-4-edit-talent.png)

### Prerequisiti delle attitudini

Un personaggio può scegliere un'attitudine solo se soddisfa ogni prerequisito impostato:

| Campo | Significato |
| --- | --- |
| **Specie richieste** | Spuntare le specie che possono scegliere l'attitudine. Non spuntare nulla per accettare qualsiasi specie. |
| **Tipi di personaggio richiesti** | Spuntare i tipi di personaggio che possono scegliere l'attitudine. Non spuntare nulla per accettare qualsiasi tipo di personaggio. |
| **Attitudini richieste** | Gruppi di attitudini, modificati come i [prerequisiti delle abilità](#prerequisiti): fare clic su **Aggiungi gruppo**, poi su **Aggiungi attitudine**. Il personaggio deve soddisfare ogni gruppo, con una qualsiasi attitudine di ciascun gruppo. Le attitudini di base contano. |

Un personaggio senza specie non soddisfa un requisito di specie; lo stesso vale per i tipi di personaggio. Sono proposti solo le specie e i tipi di personaggio non archiviati; uno già spuntato resta anche dopo l'archiviazione, e la finestra lo segnala. Crearli prima in [Specie e tipi di personaggio](Gestione-Specie-e-tipi-di-personaggio).

Un'attitudine di base non ha bisogno di prerequisiti: un personaggio riceve sempre l'attitudine di base del suo tipo di personaggio. Lo stesso vale per le abilità di base della sua specie.

## Creare un'abilità

1. Fare clic su **Nuova** sotto l'elenco **Abilità**. Si apre la finestra Nuova abilità.

   ![La finestra Nuova abilità](images/it/talents-5-new-skill.png)

2. Compilare i campi (vedi la tabella sotto).
3. Fare clic su **Salva**.

Per modificare un'abilità, selezionarla e fare clic su **Modifica**. La finestra è la stessa, con i valori attuali.

![La finestra Modifica abilità, parte alta](images/it/talents-6-edit-skill.png)

![La finestra Modifica abilità, parte bassa](images/it/talents-7-edit-skill-bottom.png)

| Campo | Significato |
| --- | --- |
| **Nome** | Da 1 a 64 caratteri. Due abilità non possono avere lo stesso nome. |
| **Descrizione** | Facoltativa. Cosa fa l'abilità nel gioco. |
| **Costo** | Punti che il personaggio spende per acquistarla, da 0 a 999. |
| **Acquistabile più volte** | Il personaggio può acquistarla più volte. Ogni acquisto conta. |
| **Avanzata** | Indica che l'abilità è avanzata. Viene stampata con uno stile diverso sul cartellino del personaggio. |
| **Attitudini** | Spuntare tutte le attitudini a cui appartiene l'abilità. Un'abilità può stare in più attitudini. |
| **Indicatori di gioco** | Indicatori fissi che sbloccano funzioni del gioco per il personaggio (vedi sotto). |
| **Indicatori della scheda** | Valori propri che vengono solo stampati sul cartellino del personaggio, per esempio "Robustezza". Spuntare quelli che l'abilità conferisce. |
| **Nuovi indicatori della scheda** | Scrivere qui i nomi dei nuovi indicatori, uno per riga. Vengono creati al salvataggio e diventano disponibili per tutte le abilità. |
| **Prerequisiti** | Le abilità che un personaggio deve già avere prima di acquistare questa (vedi sotto). |

### Indicatori di gioco

Gli indicatori di gioco dicono al gioco cosa sblocca un'abilità. Vanno a coppie:

- Un indicatore di **accesso** (o un indicatore **Consente…**) permette al personaggio di usare quella funzione, per esempio **Accesso all'hacking** o **Consente l'analisi medica**. Alcune funzioni si possono aprire a tutti i personaggi, senza un'abilità: vedi [Aperto a tutti](Gestione-Impostazioni-di-gioco#aperto-a-tutti).
- Un indicatore **Migliora…** alza il livello del personaggio in quella funzione, per esempio **Migliora l'hacking**. Ogni abilità con l'indicatore aggiunge 1, e ogni acquisto in più aggiunge 1. Conta solo se il personaggio ha anche un'abilità con l'indicatore di **accesso** corrispondente, oppure se la funzione è aperta a tutti.
- **Concede attitudine extra** alza di uno il limite di attitudini del personaggio, e ogni acquisto in più di un altro. Non richiede un indicatore di accesso (vedi [Come funziona il limite di attitudini](Gestione-Specie-e-tipi-di-personaggio#come-funziona-il-limite-di-attitudini)).

### Indicatori della scheda

Gli indicatori della scheda non hanno effetti nel gioco. Il cartellino del personaggio stampa, per ogni indicatore, quante abilità del personaggio lo hanno. Usarli per cose come "Robustezza" o "Forza mentale".

### Prerequisiti

I prerequisiti sono fatti di **gruppi**. Un personaggio deve soddisfare **ogni** gruppo, con **una qualsiasi** abilità di ciascun gruppo.

1. Fare clic su **Aggiungi gruppo**. Compare un nuovo gruppo vuoto.
2. Scegliere un'abilità nella casella in fondo al gruppo, poi fare clic su **Aggiungi abilità**. Ripetere per aggiungere altre scelte allo stesso gruppo.
3. **Rimuovi** toglie un'abilità dal gruppo. **Rimuovi gruppo** elimina l'intero gruppo.

Esempio: "richiede Hacking, e Scasso oppure Riparazione sul campo" sono due gruppi: gruppo 1 = Hacking; gruppo 2 = Scasso, Riparazione sul campo.

Un'abilità non può richiedere sé stessa, nemmeno attraverso altre abilità. Se un prerequisito è archiviato, la finestra lo segnala, ma si può comunque salvare.

## Archiviare un'attitudine o un'abilità

1. Selezionare l'attitudine o l'abilità.
2. Fare clic su **Archivia** e confermare.

   ![Conferma dell'archiviazione di un'abilità](images/it/talents-8-archive-confirm.png)

Un'attitudine archiviata non può essere data a nuovi personaggi, e un'abilità archiviata non può essere acquistata. I personaggi che le hanno già le conservano. Spuntare **Mostra archiviate** e fare clic su **Ripristina** per rimetterne una.
