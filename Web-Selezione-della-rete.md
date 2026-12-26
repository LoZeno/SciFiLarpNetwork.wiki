🇬🇧 [English version](Web-Network-Selection) · [Torna alla panoramica](App-web)

# Selezione della rete

![La scelta di una rete](images/it/network-selection-happy-path.webp)

La prima schermata che i giocatori vedono su un [dispositivo registrato](Web-Registrazione-del-dispositivo). Mostra le [reti](Gestione-Reti) che questo dispositivo apre, così il giocatore può sceglierne una.

Da preparare prima: [Reti](Gestione-Reti) e [Registrazione del dispositivo](Web-Registrazione-del-dispositivo).

## Scegliere una rete

1. Aprire l'app web nel browser del dispositivo, per esempio `http://il-tuo-server/`. Si apre la schermata **Scegli una rete**.

   ![Le reti di un dispositivo](images/it/network-selection-1-networks.png)

2. Fare clic su una rete.
3. Si apre la schermata di accesso della rete, con il suo nome su una barra del suo colore, sopra la sua immagine di sfondo.

   ![La schermata di accesso di una rete](images/it/network-selection-2-sign-in.png)

   Lì si fa accedere un personaggio: vedi [Accesso alla rete](Web-Accesso-alla-rete). Fare clic su **Scegli un'altra rete** per tornare all'elenco.

## Cosa mostra la schermata

| Elemento | Perché |
| --- | --- |
| Un riquadro per rete | Solo le reti [attive](Gestione-Reti#disattivare-o-attivare-una-rete) del dispositivo. Una rete disattivata resta nascosta finché non viene riattivata. |
| L'ordine | Prima la [rete predefinita](Glossario#rete-predefinita), poi le altre per nome. |
| L'immagine di un riquadro | L'immagine di sfondo caricata per la rete. Una rete senza immagine mostra quella del suo tema. |
| Il colore della barra del nome | Il colore del tema della rete. |

Un dispositivo con **una sola** rete salta questa schermata e apre subito quella rete. La sua schermata non ha il link **Scegli un'altra rete**.

## Quando qualcosa non va

![Un dispositivo senza reti aperte](images/it/network-selection-3-no-networks.png)

Un problema mostra **Avviso** quando non c'è niente da aprire, oppure **Errore** quando qualcosa non ha funzionato, poi il messaggio:

| Messaggio | Cosa fare |
| --- | --- |
| **Questo dispositivo non ha reti aperte. Chiedi a un organizzatore.** | Tutte le reti del dispositivo sono disattivate. Attivarne una in [Reti](Gestione-Reti#disattivare-o-attivare-una-rete), oppure cambiare le reti del dispositivo in [Dispositivi registrati](Gestione-Dispositivi-registrati#cambiare-le-reti-di-un-dispositivo). **Apri la schermata di registrazione** mostra il nome del dispositivo. |
| **Rete non trovata** | L'indirizzo indica una rete che non è nell'elenco del dispositivo, o che è stata disattivata. Fare clic su **Scegli un'altra rete**. Vedi [Accesso alla rete](Web-Accesso-alla-rete#rete-non-trovata). |
| Un errore con **Riprova** | Il server non è raggiungibile. Fare clic su **Riprova**. |

Un browser non registrato va invece alla schermata **Registra questo dispositivo**.

## Da sapere

- Ogni rete ha un suo indirizzo, `/networks/<codice della rete>/sign-in`. Si può salvarlo nei preferiti di un dispositivo, ma il dispositivo apre comunque solo le reti del suo elenco.
- Usare l'elenco **Lingua** in alto a destra per cambiare la lingua della schermata.
