🇬🇧 [English version](Web-Sign-In-Credentials) · [Torna alla panoramica](App-web)

# Credenziali di accesso

![La creazione di un nome utente e di una password](images/it/sign-in-credentials-happy-path.webp)

Come un giocatore crea un nome utente e una password per un personaggio, per accedere senza scansionare la [tessera di accesso alla rete](Gestione-Eventi#stampare-le-tessere-di-accesso). È utile quando la fotocamera non funziona, quando c'è poca luce o quando il giocatore preferisce digitare.

Da preparare prima: al personaggio serve una tessera di accesso valida per oggi, come per l'[accesso alla rete](Web-Accesso-alla-rete). La tessera dimostra chi è il personaggio; dopo bastano il nome utente e la password.

## Creare un nome utente e una password

1. Aprire la schermata di accesso di una rete che il personaggio ha, e fare clic su **Crea credenziali di accesso**.

   ![Creare le credenziali di accesso](images/it/sign-in-credentials-1-form.png)

2. Dare il codice di accesso: fare clic su **Scansiona tessera di accesso** e tenere davanti alla fotocamera il codice QR sul fronte della tessera, oppure digitare il codice sul retro della tessera in **Codice di accesso**. Il codice QR del cartellino del *personaggio* qui non funziona.
3. Scrivere un **Nome utente** da 3 a 32 caratteri. Spazi, accenti e apostrofi sono permessi, per esempio `K'tar Vos`. Due personaggi non possono avere lo stesso nome utente.
4. Scrivere una **Password** da 8 a 128 caratteri, e ripeterla in **Conferma password**. I campi nascondono quello che si digita.
5. Fare clic su **Crea credenziali di accesso**. Il personaggio accede e si apre la sua home.

Da questo momento il personaggio può [accedere con il nome utente e la password](Web-Accesso-alla-rete#usare-nome-utente-e-password) a tutte le reti che ha.

## Cambiare il nome utente o una password dimenticata

Creare di nuovo le credenziali, nello stesso modo. Il nuovo nome utente e la nuova password sostituiscono quelli vecchi, che smettono subito di funzionare. Si può tenere lo stesso nome utente.

Chi è collegato con il vecchio nome utente e la vecchia password viene scollegato. Chi è collegato con la tessera di accesso resta collegato.

## Messaggi di errore

![Un nome utente già usato](images/it/sign-in-credentials-2-name-used.png)

Dopo un errore si svuota solo il campo sbagliato, quindi non serve riscrivere tutto.

| Messaggio | Cosa fare |
| --- | --- |
| **Questo codice di accesso non è riconosciuto.** | Il codice è scritto male, è di un altro evento, oppure è stata stampata una tessera più recente per il personaggio. Controllare il codice, o chiedere una nuova tessera a un organizzatore. |
| **Inserisci un nome utente da 3 a 32 caratteri visibili.** | Scegliere un nome utente più lungo o più corto. |
| **Questo nome utente è già usato. Scegline un altro.** | Lo ha un altro personaggio. Maiuscole e minuscole valgono come lo stesso nome. |
| **Inserisci una password da 8 a 128 caratteri.** | Scegliere una password più lunga o più corta. |
| **Le password non coincidono. Inseriscile di nuovo.** | Scrivere la stessa password nei due campi. |
| **Troppi tentativi di accesso da questo dispositivo. Attendi un minuto e riprova.** | Attendere un minuto. Gli accessi e le nuove credenziali si contano insieme. |
| **Non è stato possibile salvare le credenziali. Riprova più tardi.** | Il server ha avuto un problema e non è cambiato nulla. Riprovare. |

## Credenziali salvate, ma accesso rifiutato

![Credenziali salvate, accesso rifiutato](images/it/sign-in-credentials-3-saved.png)

**Fatto** con **Le tue credenziali di accesso sono state salvate.** e poi **CREDENZIALI: NON VALIDE** significa che il nome utente e la password sono pronti, ma ora il personaggio non può accedere a questa rete. Il motivo è scritto sotto; [Accesso alla rete](Web-Accesso-alla-rete#quando-laccesso-viene-rifiutato) spiega cosa fare. Fare clic su **Torna all'accesso** per tornare indietro.

## Se una tessera o una password viene rubata

Chi ha in mano una tessera di accesso valida può usarla per creare un nome utente e una password. **Stampare una nuova tessera non basta**: blocca la vecchia tessera, ma non un nome utente e una password già creati con essa. Un amministratore deve fare tutte e due le cose:

1. [Stampare una nuova tessera di accesso](Gestione-Eventi#stampare-le-tessere-di-accesso) per il personaggio.
2. Poi fare clic su [Rimuovi credenziali](Gestione-Giocatori-e-personaggi#rimuovere-le-credenziali-di-accesso) nell'app di gestione.

Seguire questo ordine, così il ladro non può creare nuove credenziali nel frattempo.

## Da sapere

- Nessuno può leggere una password, nemmeno un amministratore. Amministratori e lettori possono vedere il nome utente.
- Il nome utente e la password funzionano anche agli eventi successivi, senza una nuova tessera, purché il personaggio sia [iscritto](Gestione-Eventi#iscrivere-i-personaggi) alla giornata.
- Il dispositivo è condiviso, quindi il browser non propone di salvare la password.
