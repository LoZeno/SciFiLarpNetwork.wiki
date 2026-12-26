🇬🇧 [English version](Web-About) · [Torna alla panoramica](App-web)

# Informazioni

![L'apertura della pagina Informazioni](images/it/about-happy-path.webp)

Mostra quale versione dell'app web è in uso, chi ha il copyright e la licenza. Gli organizzatori la usano per controllare che un dispositivo usi la stessa versione del server.

Da preparare prima: niente. Chiunque può aprirla, su qualsiasi dispositivo, con o senza accesso.

![La pagina Informazioni](images/it/about-1-page.png)

## Aprire la pagina

Fare clic su **Informazioni** nella barra in alto di qualsiasi schermata dei giocatori. Quando un personaggio ha fatto l'accesso, il collegamento è accanto a **Esci**.

![Il collegamento Informazioni accanto a Esci](images/it/about-4-link-in-bar.png)

## Che cosa mostra la pagina

| Parte | Che cos'è |
| --- | --- |
| **Prodotto** | Il nome del software |
| **Versione del client web** | La versione delle schermate in questo browser |
| **Versione del server** | La versione del backend (il server) |
| **Copyright** | Chi ha il copyright |
| **Licenza** | La licenza del software, GPL-3.0-or-later |
| **Collegamenti** | **Codice sorgente**, **Guida utente** (questa wiki) e **Testo della licenza**. Si aprono in una nuova scheda e richiedono internet. |
| **Indietro** | Torna alla schermata da cui si è arrivati, o alla [selezione della rete](Web-Selezione-della-rete) se la pagina è stata aperta direttamente |

Una versione ha la forma `0.1.0+cb68800`: il numero della versione, poi il codice della compilazione esatta.

## Quando le versioni sono diverse

Se il client web e il server vengono da versioni diverse, la pagina avvisa che alcune schermate potrebbero non funzionare. Installare la stessa versione su entrambi.

![L'avviso sulle versioni diverse](images/it/about-2-different-releases.png)

## Quando il server è precedente alla pagina Informazioni

Un server installato prima che esistesse la pagina Informazioni non può indicare la sua versione. La pagina mostra la **Versione del server** come **Sconosciuta**. Avvisa che il server viene da una versione precedente e che non tutte le funzionalità potrebbero funzionare come previsto. Installare la stessa versione su entrambi.

![L'avviso su un server precedente](images/it/about-5-older-server.png)

## Quando il server non risponde

La pagina mostra comunque la versione del client web. Dice **Non è stato possibile caricare le informazioni del server.** Fare clic su **Riprova** quando il server è di nuovo attivo.

![Non è stato possibile caricare le informazioni del server](images/it/about-3-server-unavailable.png)

## Da sapere

- Aperta da una pagina di un personaggio che ha fatto l'accesso, ha la stessa barra e la stessa [**Navigazione**](App-web#spostarsi-nellapp) delle altre. Aperta direttamente, o da una schermata prima dell'accesso, è blu e non le ha, così non mostra mai il personaggio che qualcun altro ha lasciato collegato.
- La pagina non ha l'elenco **Lingua**. Mantiene la lingua della schermata da cui si è arrivati.
- Il luogo dell'evento potrebbe non avere internet. In quel caso i collegamenti non si aprono, ma il resto della pagina funziona.
