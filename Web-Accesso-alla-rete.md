🇬🇧 [English version](Web-Network-Sign-In) · [Torna alla panoramica](App-web)

# Accesso alla rete

![L'accesso con la scansione di una tessera](images/it/network-sign-in-happy-path.webp)

Come un giocatore fa accedere un personaggio a una [rete](Gestione-Reti) su un [dispositivo registrato](Web-Registrazione-del-dispositivo), con il codice di accesso della [tessera di accesso alla rete](Gestione-Eventi#stampare-le-tessere-di-accesso) del personaggio, oppure con il [nome utente e la password](Web-Credenziali-di-accesso) creati dal personaggio.

Da preparare prima: [Selezione della rete](Web-Selezione-della-rete) e, per ogni personaggio, un [evento](Gestione-Eventi) con il [giorno](Gestione-Eventi#aggiungere-i-giorni) di oggi, il personaggio [iscritto](Gestione-Eventi#iscrivere-i-personaggi) a quel giorno e una [tessera di accesso stampata](Gestione-Eventi#stampare-le-tessere-di-accesso).

## Accedere

1. Aprire una rete da [Selezione della rete](Web-Selezione-della-rete). Si apre la sua schermata di accesso.

   ![La schermata di accesso di una rete](images/it/network-sign-in-1-screen.png)

2. Fare clic su **Scansiona tessera di accesso**. La fotocamera si avvia subito.

   ![Lo scanner della tessera di accesso](images/it/network-sign-in-3-scanner.png)

3. Tenere davanti alla fotocamera il codice QR sul fronte della tessera. Il personaggio accede appena il codice viene letto; non c'è nessun pulsante da premere.
4. Si apre la [home del personaggio](Web-Home-del-personaggio), nei colori della rete, con il titolo e il nome del personaggio.

   ![Un personaggio che ha fatto l'accesso](images/it/network-sign-in-4-home.png)

Se la fotocamera non si avvia, chiudere le altre app che la usano e controllare che il browser abbia il permesso di usarla. Si può anche scegliere una foto della tessera con **Decodifica un codice QR da un'immagine presente sul dispositivo**, oppure digitare il codice.

Si può aprire un solo modo di accedere alla volta. Aprendone un altro, quello di prima si chiude e la fotocamera si ferma.

## Digitare il codice di accesso

Da usare quando non si può scansionare la tessera.

1. Fare clic su **Digita codice di accesso**. Si apre il campo **Codice di accesso**.

   ![Il campo del codice di accesso](images/it/network-sign-in-7-type-code.png)

2. Digitare il codice sul retro della tessera, per esempio `K7QM-3XRP-W9TD`. Maiuscole, minuscole, spazi e trattini non contano. Il campo nasconde quello che si digita.
3. Fare clic su **Accedi**. Si apre la home del personaggio.

## Usare nome utente e password

Da usare quando il personaggio ha già [creato le sue credenziali di accesso](Web-Credenziali-di-accesso). Non serve la tessera.

1. Fare clic su **Usa nome utente e password**. Si aprono i campi **Nome utente** e **Password**.

   ![Accedere con nome utente e password](images/it/network-sign-in-8-password.png)

2. Compilarli tutti e due. Maiuscole e minuscole non contano nel nome utente, ma contano nella password.
3. Fare clic su **Accedi**. Si apre la home del personaggio.

Un personaggio senza nome utente e password li crea con **Crea credenziali di accesso**, in basso: vedi [Credenziali di accesso](Web-Credenziali-di-accesso).

## Quando l'accesso viene rifiutato

![Un accesso rifiutato](images/it/network-sign-in-2-refused.png)

Un accesso rifiutato mostra **CREDENZIALI: NON VALIDE** e il motivo:

| Motivo | Cosa fare |
| --- | --- |
| **Questo codice di accesso non è riconosciuto.** | Il codice è scritto male, è di un altro evento, oppure è stata stampata una tessera più recente per il personaggio (la nuova tessera sostituisce il vecchio codice). Controllare il codice, o [stampare una nuova tessera](Gestione-Eventi#stampare-le-tessere-di-accesso). |
| **Nome utente o password non riconosciuti.** | Uno dei due è scritto male, oppure sono stati sostituiti o rimossi. Se la password è stata dimenticata, [creare nuove credenziali](Web-Credenziali-di-accesso#cambiare-il-nome-utente-o-una-password-dimenticata) con la tessera di accesso. |
| **Questo personaggio o il suo giocatore non è attivo.** | Il personaggio è Ritirato, Morto o archiviato, oppure il suo giocatore è inattivo. Vedi [Giocatori e personaggi](Gestione-Giocatori-e-personaggi). |
| **Questo personaggio non è registrato per la giornata di gioco di oggi.** | L'evento non ha un giorno per oggi, oppure il personaggio non è [iscritto](Gestione-Eventi#iscrivere-i-personaggi) a quel giorno. |
| **Questo personaggio non può usare questa rete.** | Il personaggio non ha questa rete. Cambiare le sue [reti](Gestione-Giocatori-e-personaggi#reti-e-caselle-di-un-personaggio), oppure aprire un'altra rete. |

**Errore** con **Troppi tentativi di accesso da questo dispositivo. Attendi un minuto e riprova.** significa troppi tentativi in poco tempo. Attendere un minuto.

Dopo ogni tentativo fallito il codice di accesso e la password vengono cancellati, perché il dispositivo è condiviso. Il nome utente resta.

## Uscire

Uscire prima di lasciare il dispositivo, perché il prossimo giocatore userà lo stesso.

1. Fare clic su **Esci**, a destra nella barra con il nome della rete. Non viene chiesta conferma. La pagina del personaggio si chiude subito.
2. Si apre la schermata di accesso della rete, che dice **Hai effettuato la disconnessione.**

   ![Dopo l'uscita](images/it/network-sign-in-9-signed-out.png)

Il pulsante Indietro del browser non riapre la pagina del personaggio.

Se il server non è raggiungibile, la pagina dice **Disconnessione non riuscita. L'accesso è ancora attivo.** Il personaggio resta nascosto, ma è ancora collegato su questo dispositivo. Fare clic su **Riprova** finché si apre la schermata di accesso.

![Un'uscita non riuscita](images/it/network-sign-in-10-sign-out-failed.png)

## Quando la sessione termina

![La sessione è terminata](images/it/network-sign-in-5-session-ended.png)

Un personaggio resta collegato finché succede una di queste cose:

- il giocatore [esce](#uscire);
- finisce la [giornata di gioco](Glossario#giornata-di-gioco) (alle 06:00, se non cambiata);
- sullo stesso dispositivo si apre la schermata di accesso di una rete qualsiasi, per esempio con il pulsante Indietro del browser: un dispositivo ha un solo personaggio collegato alla volta;
- la rete viene disattivata o tolta dall'elenco del dispositivo;
- il personaggio perde la rete, diventa Ritirato, Morto o archiviato, il suo giocatore diventa inattivo, oppure viene tolto dalla giornata di gioco;
- per il personaggio viene stampata una nuova [tessera di accesso](Gestione-Eventi#stampare-le-tessere-di-accesso): così viene scollegato anche chi usa la vecchia tessera, ma non chi ha fatto l'accesso con nome utente e password;
- il [nome utente e la password](Web-Credenziali-di-accesso) del personaggio vengono sostituiti o rimossi: così viene scollegato chi li ha usati per accedere.

Tranne dopo l'uscita, la pagina del personaggio torna allora alla schermata di accesso, al più tardi quando la pagina viene riaperta o la sua scheda torna visibile. La schermata mostra **Avviso** e **La sessione è terminata. Accedi di nuovo.**

Se il personaggio accede a un'altra rete in una seconda scheda, la prima scheda apre la home di quella rete quando torna visibile.

Accedere o uscire su un dispositivo non scollega il personaggio da un altro dispositivo.

## Rete non trovata

![Una rete che non è sul dispositivo](images/it/network-sign-in-6-not-found.png)

**Errore** con **Rete non trovata** significa che l'indirizzo indica una rete che non è nell'elenco di questo dispositivo, o che è stata disattivata. Fare clic su **Scegli un'altra rete**.

## Da sapere

- La giornata di gioco va dalle 06:00 alle 06:00, quindi un accesso alle 02:00 di domenica appartiene ancora alla giornata di sabato. L'amministratore del server può cambiare l'ora con l'impostazione `Events:GameDayEndsAt` (per esempio `05:00`). Decidono l'orologio e il fuso orario del server.
- Un codice di accesso funziona solo nei giorni del suo evento. Un personaggio senza tessera per l'evento di oggi può accedere solo con [nome utente e password](Web-Credenziali-di-accesso), e deve comunque essere iscritto alla giornata.
- Usare l'elenco **Lingua** in alto a destra per cambiare la lingua prima di accedere. Dopo l'accesso di un personaggio la lingua non si può più cambiare.
