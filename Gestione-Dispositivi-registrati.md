🇬🇧 [English version](Management-Registered-Devices) · [Torna alla panoramica](App-di-gestione)

# Dispositivi registrati

I giocatori usano l'app web sui [dispositivi](Glossario#dispositivo) preparati sul luogo dell'evento: computer, tablet e telefoni, in un browser. Un dispositivo apre solo le [reti](Gestione-Reti) del suo elenco. In questa schermata si generano i **codici di registrazione** che registrano i nuovi dispositivi, e si vedono, cambiano e rimuovono i dispositivi già registrati.

Prima creare le [reti](Gestione-Reti) e scegliere quella predefinita. Aprire la schermata con **Dispositivi registrati** nell'elenco di navigazione.

![La schermata Dispositivi registrati](images/it/devices-1-list.png)

## I controlli

| Controllo | Cosa fa |
| --- | --- |
| Elenco dei dispositivi | Tutti i dispositivi registrati, in ordine di nome: **Nome**, **Reti** nei colori del loro tema, quando è stato registrato (**Registrato il**) e da chi (**Registrato da**). Una rete disattivata è attenuata e indicata con **(Disattivata)**. |
| **Modifica reti** | Cambia le reti che il dispositivo apre. |
| **Annulla registrazione** | Rimuove il dispositivo. |
| **Genera codice di registrazione** | Crea un codice che registra un nuovo dispositivo. |
| Codici di registrazione non usati | I codici non ancora usati e non scaduti, con le loro **Reti**, chi li ha generati (**Generato da**) e quando scadono (**Scade**). Il codice stesso non viene più mostrato. |
| **Annulla codice** | Fa smettere di funzionare il codice. |

I [lettori](Glossario#lettore) vedono i due elenchi ma nessun pulsante.

## Registrare un nuovo dispositivo

1. Fare clic su **Genera codice di registrazione**.
2. Fare clic sulle reti che il dispositivo deve aprire. Una rete selezionata appare in una versione più chiara del suo colore, con un segno di spunta. All'inizio è selezionata la [rete predefinita](Glossario#rete-predefinita). Deve restare selezionata almeno una rete. Il consiglio sotto i pulsanti aiuta a scegliere:
   - Tutti i **terminali pubblici** devono avere la rete predefinita.
   - I **dispositivi interni** di un gruppo devono avere solo la rete del gruppo.
   - I **dispositivi pubblici** di un gruppo devono avere la rete predefinita e quella del gruppo.

   ![La scelta delle reti di un nuovo codice](images/it/devices-2-issue-code.png)

3. Fare clic su **Genera codice**. Appare il codice, per esempio `Q3X5-TVFE`, con l'ora in cui scade e le sue reti.

   ![Il codice di registrazione](images/it/devices-3-issued-code.png)

4. Digitare il codice sul dispositivo, oppure fare clic su **Copia** e mandarlo a chi si trova al dispositivo. **Il codice viene mostrato solo ora**: dopo **Chiudi** non si può più vedere.
5. Sul dispositivo, aprire l'app web e registrarlo con il codice e un nome. Vedere [Registrazione del dispositivo](Web-Registrazione-del-dispositivo).

Il dispositivo appare poi nell'elenco, registrato a nome dell'amministratore che ha generato il codice. Il suo codice esce dall'elenco dei codici non usati.

Un codice funziona **una sola volta** e dura **10 minuti**. Serve solo a registrare un dispositivo: non dà nessun altro accesso. Se scade, generarne uno nuovo.

## Annullare un codice

Fare clic su **Annulla codice** accanto al codice. A un dispositivo che prova il codice viene detto che è già stato usato o annullato. Farlo quando un codice è stato dato alla persona sbagliata, o non serve più.

## Cambiare le reti di un dispositivo

1. Fare clic su **Modifica reti** nella riga del dispositivo.
2. Fare clic sulle reti per selezionarle o deselezionarle. Deve restarne selezionata almeno una.

   ![Il cambio delle reti di un dispositivo](images/it/devices-4-edit-networks.png)

3. Fare clic su **Salva**.

La schermata del dispositivo mostra le nuove reti la prossima volta che si apre. Una rete [disattivata](Gestione-Reti#disattivare-o-attivare-una-rete) non compare nella finestra, ma resta nell'elenco del dispositivo: il dispositivo la apre di nuovo quando la rete viene riattivata.

## Annullare la registrazione di un dispositivo

1. Fare clic su **Annulla registrazione** nella riga del dispositivo.
2. Confermare.

   ![La conferma dell'annullamento della registrazione](images/it/devices-5-unregister.png)

Il dispositivo non può più aprire nessuna rete, e il suo nome torna libero. **Non si può tornare indietro**: per usare di nuovo il dispositivo, registrarlo con un nuovo codice.

Annullare la registrazione di un dispositivo quando viene perso o rubato, quando esce dal gioco, o quando qualcuno potrebbe aver copiato la sua registrazione in un altro browser.

## Da sapere

- Se qualcun altro ha rimosso il dispositivo o il codice nello stesso momento, la schermata si ricarica e lo dice. Non si perde nulla.
- Se qualcun altro ha cambiato lo stesso dispositivo nello stesso momento, la finestra lo dice e mantiene la scelta fatta: fare di nuovo clic su **Salva** per tenerla, oppure su **Annulla** per vedere l'altra modifica.
- Se una rete è stata disattivata mentre si sceglieva, la schermata lo dice e si ricarica.
