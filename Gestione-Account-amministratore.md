🇬🇧 [English version](Management-Administrator-Accounts) · [Torna alla panoramica](App-di-gestione)

# Account amministratore

Questa schermata elenca le persone che possono accedere all'app di gestione e permette di aggiungerne di nuove. Si apre con **Account amministratore** nell'elenco di navigazione.

![La schermata Account amministratore](images/it/accounts-1-list.png)

## I controlli

| Controllo | A cosa serve |
| --- | --- |
| Elenco degli account | Tutti gli account, con **Nome utente**, **Ruolo** e la data e l'ora in cui sono stati creati (**Creato**). Fare clic su una riga per selezionarla. |
| **Nuovo account** | Apre la finestra per creare un account. |
| **Rendi amministratore** / **Rendi lettore** | Cambia il ruolo dell'account selezionato. L'etichetta indica il ruolo che l'account riceverebbe. |

I ruoli sono due:

- **Amministratore**: può vedere e modificare tutti i dati e tutti gli account.
- **Lettore**: può solo consultare i dati. Utile per gli aiutanti che durante l'evento devono controllare qualcosa senza modificarlo.

Anche un lettore vede questa schermata, ma senza i pulsanti.

## Aggiungere un account

1. Fare clic su **Nuovo account**. Si apre la finestra.

   ![La finestra Nuovo account amministratore](images/it/accounts-3-new-empty.png)

2. Scrivere il **Nome utente**: da 3 a 64 caratteri. Deve iniziare con una lettera o una cifra e può contenere solo lettere, cifre, spazi e `. _ @ + -`.
3. Scrivere la **Password**: da 12 a 128 caratteri.
4. Scrivere di nuovo la stessa password in **Conferma password**.
5. Scegliere il **Ruolo**. Un nuovo account è **Lettore** se non lo si cambia.

   ![La finestra compilata](images/it/accounts-4-new-filled.png)

6. Fare clic su **Salva**. Il nuovo account compare nell'elenco. **Annulla** chiude la finestra senza salvare.

Se qualcosa non va, la finestra mostra l'errore e resta aperta. Per sicurezza, le due caselle della password vengono sempre svuotate dopo il clic su Salva: riscrivere la password prima di salvare di nuovo.

Comunicare alla nuova persona il nome utente e la password. Accederà come spiegato in [Accesso](Gestione-Accesso).

## Cambiare un ruolo

1. Fare clic sull'account nell'elenco.

   ![Un account selezionato](images/it/accounts-2-selected.png)

2. Fare clic su **Rendi amministratore** (o **Rendi lettore**).
3. Confermare. La conferma spiega cosa potrà fare l'account.

   ![La conferma](images/it/accounts-5-confirm.png)

Deve sempre esserci almeno un amministratore. Se si seleziona l'unico amministratore, **Rendi lettore** è disattivato e una nota spiega il motivo.

![L'unico amministratore non può diventare lettore](images/it/accounts-6-last-admin.png)

Se si toglie il ruolo di amministratore al proprio account, la schermata avvisa che non si possono più modificare gli account.

## Cosa non si può fare qui

Non si può eliminare un account né cambiare una password. Solo chi gestisce il backend può reimpostare una password.
