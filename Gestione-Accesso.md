🇬🇧 [English version](Management-Sign-In) · [Torna alla panoramica](App-di-gestione)

# Accesso

All'avvio dell'app si può usare solo il pannello **Connessione al backend** a sinistra. Bisogna accedere e connettersi prima che compaia qualsiasi schermata.

![L'app prima dell'accesso](images/it/sign-in-1-empty.png)

## I controlli

| Controllo | A cosa serve |
| --- | --- |
| **Indirizzo API** | L'indirizzo del backend. Il valore abituale è `http://localhost:5000/api`. Cambiarlo solo se il backend gira su un altro computer o su un'altra porta. Un backend su un altro computer deve usare `https://`. |
| **Account amministratore** | Il proprio nome utente. |
| **Password** | La propria password. I caratteri sono nascosti. |
| **Accedi** | Verifica nome utente e password con il backend. |
| **Lingua** (la casella accanto ad Accedi) | Cambia la lingua di tutta l'app tra **English** e **Italiano**. Si può cambiare in qualsiasi momento, anche dopo l'accesso. |
| Riga di stato (sotto i pulsanti) | Dice cosa sta succedendo, per esempio "Accedi per continuare." oppure un errore. |
| **Navigazione** | L'elenco delle schermate. Resta vuoto finché non ci si connette. |

L'app ricorda l'indirizzo API e la lingua per la volta successiva.

## Come accedere

1. Controllare l'**Indirizzo API**.
2. Scrivere il proprio nome utente in **Account amministratore**.
3. Scrivere la propria password in **Password**.

   ![Nome utente e password inseriti](images/it/sign-in-2-filled.png)

4. Fare clic su **Accedi**. Le caselle di nome utente e password si richiudono e compare in verde **Amministratore: *il proprio nome***. **Accedi** diventa **Esci** e compare il pulsante **Connetti**.

   ![Accesso eseguito, prima della connessione](images/it/sign-in-3-signed-in.png)

5. Fare clic su **Connetti**. L'elenco di navigazione si apre con una voce per ogni schermata utilizzabile, e il pulsante diventa **Riconnetti**.

   ![Connesso: l'elenco di navigazione è aperto](images/it/sign-in-4-connected.png)

6. Fare clic su una voce dell'elenco **Navigazione** per aprire quella schermata.

## Altri pulsanti

- **Riconnetti** ricarica l'elenco di navigazione dal backend. Usarlo dopo un riavvio del backend, o se una schermata dice che la connessione si è interrotta.
- **Esci** termina la sessione. L'elenco di navigazione si richiude e tutte le schermate si chiudono. La sessione termina anche da sola dopo un po' di tempo; in quel caso, accedere di nuovo.

## Se qualcosa va storto

- **"Accedi per continuare."** dopo aver fatto clic su Accedi: il nome utente o la password sono sbagliati. Scriverli di nuovo.
- **"Il servizio di rete non è disponibile"**: il backend non è in funzione, oppure l'indirizzo API è sbagliato.
- **Password dimenticata**: gli altri amministratori non possono vederla. Chi gestisce il backend può reimpostarla.
