🇬🇧 [English version](Web-App)

# Guida all'app web

![Il passaggio da una pagina all'altra con Navigazione](images/it/web-overview-happy-path.webp)

L'app web è quella che i giocatori usano durante l'evento. Funziona in un browser, sui computer, tablet e telefoni che gli organizzatori preparano sul luogo dell'evento. Un giocatore sceglie una rete di gioco e fa accedere un personaggio con la sua tessera di accesso, oppure con un nome utente e una password.

L'app web è ancora in costruzione. La registrazione del dispositivo, la selezione della rete, l'accesso alla rete, le credenziali di accesso, la home del personaggio, i messaggi, le notizie, i contatti, l'Archivio, i datapad, l'identificazione degli oggetti, il laboratorio di chimica medica, il laboratorio biochimico e la pagina Informazioni sono pronti. Altre funzioni che un personaggio apre dalla sua home sono ancora in costruzione.

Come l'[app di gestione](App-di-gestione), l'app web comunica con il **backend** (il server), quindi il backend deve essere in funzione.

![La schermata di accesso di una rete](images/it/network-sign-in-1-screen.png)

## Schermate

| Schermata | Chi la usa | A cosa serve |
| --- | --- | --- |
| [Registrazione del dispositivo](Web-Registrazione-del-dispositivo) | Gli organizzatori, una volta per dispositivo | Registra il browser con un codice, che decide quali reti apre |
| [Selezione della rete](Web-Selezione-della-rete) | I giocatori | Scegliere una delle reti del dispositivo |
| [Accesso alla rete](Web-Accesso-alla-rete) | I giocatori | Far accedere un personaggio, scansionando la sua tessera di accesso, digitando il codice, oppure con nome utente e password, e farlo uscire |
| [Credenziali di accesso](Web-Credenziali-di-accesso) | I giocatori | Creare o sostituire il nome utente e la password di un personaggio con la sua tessera di accesso |
| [Home del personaggio](Web-Home-del-personaggio) | I giocatori | Vedere chi è collegato, l'indirizzo della casella del personaggio e le funzioni che può aprire |
| [Messaggi](Web-Messaggi) | I giocatori | Leggere i messaggi della casella del personaggio, scriverli e rispondere, e inviare file dell'Archivio |
| [Notizie](Web-Notizie) | I giocatori | Leggere le notizie della rete |
| [Contatti](Web-Contatti) | I giocatori | Tenere gli indirizzi delle caselle di altre persone, con un nome e delle note |
| [Archivio](Web-Archivio) | I giocatori | Tenere file personali in cartelle, su ogni rete |
| [Datapad](Web-Datapad) | I giocatori | Aprire un datapad scansionando il suo cartellino o digitando il suo codice di accesso, leggerne i file e salvarne copie |
| [Identifica oggetto](Web-Identifica-oggetto) | I giocatori | Scansionare il cartellino di un oggetto per vedere che cos'è |
| [Identifica sostanza](Web-Identifica-sostanza) | I giocatori | Scansionare il cartellino di un ingrediente, di un medicinale, di una tossina o di una droga per vedere che cos'è, con l'abilità giusta |
| [Analisi medica](Web-Analisi-medica) | I giocatori | Scansionare il cartellino di un personaggio o un campione, o digitare il codice di un campione, per vedere le condizioni, con l'abilità giusta |
| [Laboratorio di chimica medica](Web-Laboratorio-di-chimica-medica) | I giocatori | Creare medicinali dai cartellini degli ingredienti, con l'abilità giusta |
| [Laboratorio biochimico](Web-Laboratorio-biochimico) | I giocatori | Creare tossine e droghe dai cartellini degli ingredienti, con l'abilità giusta |
| [Banco tecnico](Web-Banco-tecnico) | I giocatori | Costruire oggetti dai cartellini di altri oggetti, con l'abilità giusta |
| [Computer](Web-Computer-it) | I giocatori | Cifrare file, cartelle e messaggi per altri, con l'abilità giusta |
| [I miei prodotti](Web-I-miei-prodotti) | I giocatori | Vedere che cosa ha creato il personaggio, con i codici per ritirarlo |
| [Informazioni](Web-Informazioni) | Chiunque | Vedere le versioni dell'app web e del server, il copyright e la licenza |

Un dispositivo con una sola rete salta la selezione della rete.

## Prima dell'evento

L'app web ha bisogno dei dati dell'app di gestione. Prepararli in questo ordine:

1. Creare le [reti](Gestione-Reti), con i loro temi e le immagini di sfondo.
2. Creare i [giocatori e i personaggi](Gestione-Giocatori-e-personaggi) e dare a ogni personaggio le sue reti.
3. Creare l'[evento](Gestione-Eventi), aggiungere i giorni e iscrivere i personaggi.
4. [Stampare le tessere di accesso](Gestione-Eventi#stampare-le-tessere-di-accesso) e consegnarle.
5. Generare un codice di registrazione per ogni dispositivo in [Dispositivi registrati](Gestione-Dispositivi-registrati#registrare-un-nuovo-dispositivo), poi [registrare il dispositivo](Web-Registrazione-del-dispositivo#registrare-un-dispositivo).

## L'aspetto delle schermate

Ogni rete ha i suoi colori e il suo sfondo, presi dal suo [tema](Gestione-Reti#i-temi). Le schermate che non appartengono a una sola rete, come la registrazione del dispositivo e la selezione della rete, sono blu.

Quando il giocatore passa a un'altra schermata, i riquadri si chiudono in una linea luminosa e da lì si aprono quelli nuovi. La linea pulsa finché la nuova schermata non è pronta. Su un dispositivo impostato per ridurre il movimento, le schermate cambiano subito.

## Spostarsi nell'app

Ogni pagina di un personaggio che ha fatto l'accesso ha la stessa barra in alto e un pulsante **Navigazione** in basso a sinistra.

![Il riquadro Navigazione aperto](images/it/web-navigation-1-open.png)

1. Portare il mouse su **Navigazione**. Su uno schermo touch, toccarlo. Si apre l'elenco delle aree.
2. Fare clic su un'area: **Home**, o una delle [funzioni](Web-Home-del-personaggio#funzioni) del personaggio, come **Messaggi**, **Notizie**, **Contatti**, **Archivio**, **Datapad** e **Identifica oggetto**. L'elenco mostra solo le funzioni che questo personaggio può aprire, nello stesso ordine della home. L'area in cui ci si trova è evidenziata.

Per chiudere l'elenco senza scegliere, allontanare il mouse, toccare fuori dall'elenco o premere Esc.

Su un telefono l'elenco si apre allo stesso modo:

![Il riquadro Navigazione aperto su un telefono](images/it/web-navigation-2-phone.png)

La barra in alto mostra:

| Parte | Che cos'è |
| --- | --- |
| L'ora | L'ora del dispositivo. Sui telefoni non compare. |
| **Connesso** o **Nessuna connessione** | Se il server risponde. Torna com'era da solo quando il server risponde di nuovo. |
| [**Informazioni**](Web-Informazioni) | Le versioni dell'app web e del server |
| [**Esci**](Web-Accesso-alla-rete#uscire) | Fa uscire il personaggio dal dispositivo |

Se si lascia un modulo con del testo non salvato, l'app chiede **Vuoi salvare le modifiche prima di uscire?** Fare clic su **Salva**, **Non salvare**, oppure **Resta** per continuare a scrivere.

## L'avviso di nuovi messaggi e notizie

Quando arriva un messaggio o una notizia, si apre un avviso nella barra in alto, in qualunque pagina si trovi il giocatore:

![L'avviso nella barra in alto](images/it/web-notice-1-bar.png)

Su un telefono o uno schermo stretto si apre sotto la barra:

![L'avviso sotto la barra su un telefono](images/it/web-notice-2-phone.png)

- I numeri contano solo ciò che è arrivato da quando il giocatore ha fatto l'accesso, ha ricaricato la pagina o ha chiuso l'avviso l'ultima volta, e che è ancora da leggere. Tutti i messaggi e le notizie da leggere sono contati nella [home del personaggio](Web-Home-del-personaggio).
- I numeri scendono man mano che il giocatore legge. Quando non resta niente di nuovo da leggere, l'avviso si chiude da solo.
- Una notizia modificata conta come nuova, perché torna da leggere. Una notizia con un'ora di inizio futura conta quando inizia.
- Fare clic su **×** per chiudere l'avviso. Il messaggio o la notizia successiva lo riapre, contando da 1.
- Per leggere ciò che è arrivato, aprire **Messaggi** o **Notizie** da [**Navigazione**](#spostarsi-nellapp). L'avviso non apre niente.

Un personaggio senza una casella aperta riceve solo l'avviso delle notizie.

## Lingua

L'app web è in inglese e in italiano. L'elenco **Lingua** è in alto a destra nella registrazione del dispositivo, nella selezione della rete, nell'accesso alla rete e nelle credenziali di accesso. Dopo l'accesso di un personaggio la lingua non si può più cambiare.
