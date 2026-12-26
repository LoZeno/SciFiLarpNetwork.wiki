🇬🇧 [English version](Web-Device-Registration) · [Torna alla panoramica](App-web)

# Registrazione del dispositivo

![La registrazione di un dispositivo con un codice](images/it/device-registration-happy-path.webp)

I giocatori usano l'app web sui **dispositivi** preparati sul luogo dell'evento: computer, tablet e telefoni, in un browser. Prima che un browser possa mostrare l'app web, deve essere **registrato** come dispositivo con un **codice di registrazione**. Il codice decide quali [reti](Gestione-Reti) apre il dispositivo. Un dispositivo apre solo le reti del suo elenco, così il terminale di una fazione non può mostrare la rete di un'altra fazione.

Ogni pagina dell'app web controlla prima il dispositivo. Un browser non registrato va direttamente alla schermata **Registra questo dispositivo**.

## Registrare un dispositivo

1. Nell'app di gestione, un [amministratore](Glossario#amministratore) genera un codice di registrazione con le reti che il dispositivo deve aprire. Vedere [Dispositivi registrati](Gestione-Dispositivi-registrati#registrare-un-nuovo-dispositivo).
2. Aprire l'app web nel browser del dispositivo. Si apre la schermata **Registra questo dispositivo**.
3. Inserire il **Codice di registrazione**, per esempio `UWT4-SYJB`. Maiuscole o minuscole, spazi e trattini non contano.
4. Inserire il **Nome del dispositivo**: da 1 a 64 caratteri, per esempio `Chiosco dell'hangar`. Ogni dispositivo deve avere un nome diverso. Il nome non si può cambiare in seguito.

   ![Il codice di registrazione e il nome del dispositivo](images/it/device-registration-1-code.png)

5. Fare clic su **Registra**. **Registra** resta disattivato finché i due campi non sono compilati.
6. La schermata mostra **Fatto** e **Dispositivo registrato.** Fare clic su **Continua** per aprire la [selezione della rete](Web-Selezione-della-rete).

   ![Il dispositivo è registrato](images/it/device-registration-3-registered.png)

Sul dispositivo non si digita mai un account o una password di amministratore.

### Quando il codice viene rifiutato

La schermata mostra **Errore** e il motivo, sopra il modulo:

![Un codice non valido](images/it/device-registration-2-wrong-code.png)

| Messaggio | Cosa fare |
| --- | --- |
| **Questo codice di registrazione non è valido. Controllalo e riprova.** | Controllare che il codice non abbia errori di battitura. |
| **Questo codice di registrazione è già stato usato o annullato. Chiedine uno nuovo a un amministratore.** | Chiedere un nuovo codice. |
| **Questo codice di registrazione è scaduto. Chiedine uno nuovo a un amministratore.** | I codici durano 10 minuti. Chiedere un nuovo codice. |
| **Troppi tentativi di registrazione da questo dispositivo. Attendi un minuto e riprova.** | Attendere un minuto. Un dispositivo può provare 10 codici al minuto. |
| **Una rete selezionata non esiste più o è stata disattivata. Ricarica la schermata.** | Tutte le reti del codice sono state disattivate dopo che è stato generato. Chiedere un nuovo codice. |

## Vedere un dispositivo registrato

Aprire `/device-registration` nel browser di un dispositivo registrato, per esempio `http://il-tuo-server/device-registration`. La schermata mostra il nome del dispositivo e le sue reti. Fare clic su **Continua** per aprire la [selezione della rete](Web-Selezione-della-rete).

![Un dispositivo registrato](images/it/device-registration-4-registered-device.png)

Solo un amministratore può cambiare le reti di un dispositivo, nell'app di gestione: vedere [Cambiare le reti di un dispositivo](Gestione-Dispositivi-registrati#cambiare-le-reti-di-un-dispositivo).

Una rete [disattivata](Gestione-Reti#disattivare-o-attivare-una-rete) resta nell'elenco del dispositivo, ma il dispositivo non la apre e la schermata non la mostra. Quando la rete viene riattivata, il dispositivo la apre di nuovo.

## Da sapere

- La registrazione è salvata nel browser come cookie. Dura 400 giorni e si rinnova ogni volta che il dispositivo viene usato. Cancellare i cookie o i dati del browser, oppure usare una finestra privata o un altro browser, toglie la registrazione: registrare di nuovo il dispositivo con un nuovo codice, e rimuovere quello vecchio in [Dispositivi registrati](Gestione-Dispositivi-registrati#annullare-la-registrazione-di-un-dispositivo).
- Se la registrazione del dispositivo è stata rimossa nell'app di gestione, il dispositivo va registrato di nuovo con un nuovo codice.
- Usare l'elenco **Lingua** in alto a destra per cambiare la lingua della schermata.
