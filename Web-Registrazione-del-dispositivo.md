🇬🇧 [English version](Web-Device-Registration) · [Home](Home)

# Registrazione del dispositivo

I giocatori usano l'app web sui **dispositivi** preparati sul luogo dell'evento: computer, tablet e telefoni, in un browser. Prima che un browser possa mostrare l'app web, un amministratore deve **registrarlo** come dispositivo e scegliere quali [reti](Gestione-Reti) apre. Un dispositivo apre solo le reti del suo elenco, così il terminale di una fazione non può mostrare la rete di un'altra fazione.

Ogni pagina dell'app web controlla prima il dispositivo. Un browser non registrato va direttamente alla schermata **Registra questo dispositivo**.

## Registrare un dispositivo

1. Aprire l'app web nel browser del dispositivo. Si apre la schermata **Registra questo dispositivo**.
2. Un amministratore inserisce **Account amministratore** e **Password** e fa clic su **Accedi**. Solo gli [amministratori](Glossario#amministratore) possono registrare i dispositivi: un [lettore](Glossario#lettore) viene rifiutato e disconnesso subito.

   ![L'amministratore accede](images/it/device-registration-1-sign-in.png)

3. Inserire il **Nome del dispositivo**: da 1 a 64 caratteri, per esempio `Terminale della stiva`. Ogni dispositivo deve avere un nome diverso. Il nome non si può cambiare in seguito.
4. Fare clic sulle reti che il dispositivo apre. Una rete selezionata ha un segno di spunta e un bordo bianco spesso; le altre sono attenuate. Per un nuovo dispositivo la [rete predefinita](Glossario#rete-predefinita) è già selezionata. Ogni pulsante ha i colori del tema della sua rete.

   ![Il nome del dispositivo e due reti selezionate](images/it/device-registration-2-form.png)

5. Fare clic su **Registra**. **Registra** resta disattivato finché il dispositivo non ha un nome e almeno una rete.
6. La schermata mostra **Dispositivo registrato.** e disconnette l'amministratore. Fare clic su **Continua** per aprire l'app web.

   ![Il dispositivo è registrato](images/it/device-registration-3-registered.png)

**Annulla** disconnette l'amministratore e torna all'accesso.

### Quali reti scegliere

Sotto le reti la schermata dà questo consiglio:

- Tutti i **terminali pubblici** devono avere la rete predefinita.
- I **dispositivi interni** di un gruppo devono avere solo la rete del gruppo.
- I **dispositivi pubblici** di un gruppo devono avere la rete predefinita e quella del gruppo.

Se non è impostata una rete predefinita, la schermata mostra **Non è impostata una rete predefinita.** Se nessuna rete è attiva, la schermata lo dice e non si può registrare il dispositivo: prima attivare una rete nell'app di gestione.

## Cambiare le reti di un dispositivo

1. Aprire `/device-registration` nel browser di un dispositivo registrato, per esempio `http://il-tuo-server/device-registration`.
2. Un amministratore accede. La schermata ora si chiama **Cambia le reti di questo dispositivo** e mostra il nome del dispositivo, che qui non si può cambiare.
3. Fare clic sulle reti per selezionarle o deselezionarle, poi fare clic su **Salva**. La schermata mostra **Reti salvate.**

![Le reti di un dispositivo registrato](images/it/device-registration-4-registered-device.png)

**Annulla** disconnette l'amministratore e apre l'app web.

Una rete [disattivata](Gestione-Reti#disattivare-o-attivare-una-rete) resta nell'elenco del dispositivo, ma il dispositivo non la apre e la schermata non la mostra. Quando la rete viene riattivata, il dispositivo la apre di nuovo.

## Da sapere

- **Non lasciare mai che il browser salvi la password dell'amministratore su un dispositivo.** I giocatori usano questi browser. Se il browser propone di salvarla, rifiutare. Sui terminali dell'evento, disattivare il salvataggio delle password nelle impostazioni del browser.
- La registrazione è salvata nel browser come cookie. Dura 400 giorni e si rinnova ogni volta che il dispositivo viene usato. Cancellare i cookie o i dati del browser, oppure usare una finestra privata o un altro browser, toglie la registrazione: registrare di nuovo il dispositivo, con un nuovo nome.
- Se qualcun altro cambia lo stesso dispositivo nello stesso momento, la schermata lo dice, mantiene la scelta e ricarica: fare di nuovo clic su **Salva**.
- Se la registrazione del dispositivo è stata rimossa, la schermata mostra **La registrazione di questo dispositivo è stata rimossa. Registralo di nuovo.**
- L'amministratore viene disconnesso dopo la registrazione, dopo **Annulla** e quando si lascia la schermata, così il dispositivo non resta mai con un amministratore connesso.
- Usare l'elenco **Lingua** in alto a destra per cambiare la lingua della schermata.
