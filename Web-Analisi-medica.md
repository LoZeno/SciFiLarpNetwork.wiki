🇬🇧 [English version](Web-Medical-Analysis) · [Torna alla panoramica](App-web)

# Analisi medica

![L'analisi del campione di sangue di un personaggio](images/it/web-medical-analysis-happy-path.webp)

Scopri quali [condizioni](Glossario#condizione) ha un personaggio scansionando il suo cartellino, che vale come campione di sangue. Oppure scansiona o digita il [codice campione](Glossario#codice-campione) su un oggetto di scena, per vedere quale condizione mostra. Apri la pagina con il pulsante **Analisi medica** nella [home del personaggio](Web-Home-del-personaggio), oppure da [**Navigazione**](App-web#spostarsi-nellapp).

## Chi la può usare

Il pulsante c'è solo per i personaggi con un'abilità che ha l'[indicatore di gioco](Gestione-Attitudini-e-abilita#indicatori-di-gioco) **Consente analisi medica**. Quando un game master ha aperto **Analisi medica** [a tutti](Gestione-Impostazioni-di-gioco#aperto-a-tutti), ogni personaggio la può usare.

![La pagina Analisi medica](images/it/web-medical-analysis-1-start.png)

## Scansionare il cartellino di un personaggio o un campione

1. Fai clic su **Scansiona campione** e consenti l'uso della fotocamera.
2. Tieni il codice QR del cartellino del personaggio davanti alla fotocamera. Funziona anche un codice campione stampato come codice QR.

Il personaggio può essere chiunque, anche uno ritirato o morto. Chiedi al giocatore il cartellino del personaggio, non la tessera di accesso alla rete.

![Lo scanner](images/it/web-medical-analysis-8-scanner.png)

Senza fotocamera ci sono altri due modi:

- Scegli un'immagine del codice QR in **Decodifica un codice QR da un'immagine presente sul dispositivo**.
- Con un lettore che funziona come una tastiera, fai clic sul campo **Codice dal lettore**, scansiona il cartellino e fai clic su **Usa il codice**.

Il cartellino di un personaggio non ha un codice da digitare.

## Digitare un codice campione

1. Fai clic su **Digita codice campione**.
2. Digita il **Codice campione** scritto sull'oggetto di scena, per esempio `XK42` su una fiala. Un codice ha da 3 a 16 lettere e cifre. Maiuscole e minuscole non contano.
3. Fai clic su **Analizza**.

![Digitare un codice campione](images/it/web-medical-analysis-2-type-code.png)

## Aspettare il risultato

L'analisi richiede del tempo: 30 secondi, se i game master non hanno scelto un altro [tempo di attesa](Gestione-Impostazioni-di-gioco). Resta sulla pagina: se la lasci, l'analisi si interrompe. Fai clic su **Interrompi analisi** per rinunciare.

![Un'analisi in corso](images/it/web-medical-analysis-3-running.png)

## Il risultato

Finita l'attesa, la pagina mostra il **Nome** e la **Descrizione** della condizione. Fai clic su **Chiudi** per analizzare un altro campione.

![La condizione mostrata da un campione](images/it/web-medical-analysis-4-condition.png)

Per il cartellino di un personaggio, mostra tutte le condizioni che il personaggio aveva all'inizio dell'analisi. Non mostra mai di chi è il cartellino.

![Le condizioni di un personaggio](images/it/web-medical-analysis-9-character.png)

Un personaggio senza condizioni dà **Il soggetto è sano.**

![Un personaggio sano](images/it/web-medical-analysis-10-healthy.png)

Qualsiasi altro codice QR dà **Questo non è un campione di sangue.**, per esempio quello del cartellino di un oggetto, o quello di un cartellino di personaggio sostituito.

![Un codice che non è un campione di sangue](images/it/web-medical-analysis-11-not-blood-sample.png)

Quando nessuna condizione ha quel codice campione, il risultato è **Campione non riconosciuto.**

![Un campione non riconosciuto](images/it/web-medical-analysis-5-not-recognized.png)

Su un telefono la pagina si presenta così:

![Il risultato su un telefono](images/it/web-medical-analysis-6-condition-phone.png)

## Quando qualcosa va storto

![Un'analisi interrotta](images/it/web-medical-analysis-7-stopped.png)

| Messaggio | Che cosa vuol dire |
| --- | --- |
| **Questa analisi è stata interrotta. Avviala di nuovo.** | Il personaggio ha avviato un'altra analisi, per esempio su un secondo dispositivo. Un personaggio ha una sola analisi alla volta. |
| **Usa da 3 a 16 lettere e cifre per il codice campione.** | Il codice è troppo corto o contiene altri caratteri. Controllalo e digitalo di nuovo. |
| **Troppe analisi. Attendi un minuto e riprova.** | Un personaggio può avviare al massimo 10 analisi al minuto. |
| Un messaggio con **Riprova** | Il risultato non è arrivato. **Riprova** chiede di nuovo il risultato; non avvia una nuova analisi. |

## Da sapere

- Un'analisi non consuma niente: lo stesso campione si può analizzare di nuovo.
- Le condizioni sono inventate per il gioco. Niente in questa pagina è un vero consiglio medico.
- Gli organizzatori scrivono le condizioni e i loro codici campione nell'app di gestione: vedi [Condizioni](Gestione-Condizioni#dare-dei-codici-campione-a-una-condizione).
