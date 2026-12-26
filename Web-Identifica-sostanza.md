🇬🇧 [English version](Web-Identify-Substance) · [Torna alla panoramica](App-web)

# Identifica sostanza

![La scansione del cartellino di una sostanza](images/it/web-identify-substance-happy-path.webp)

Scopri che cos'è un [ingrediente](Glossario#ingrediente), un medicinale, una tossina o una droga scansionando il suo cartellino o digitando il codice che c'è sopra. Apri la pagina con il pulsante **Identifica sostanza** nella [home del personaggio](Web-Home-del-personaggio), oppure da [**Navigazione**](App-web#spostarsi-nellapp).

## Chi la può usare

Il pulsante c'è solo per i personaggi con un'abilità che ha uno di due [indicatori di gioco](Gestione-Attitudini-e-abilita#indicatori-di-gioco). L'indicatore decide anche quali sostanze il personaggio può identificare:

| Indicatore di gioco | Che cosa può identificare il personaggio |
| --- | --- |
| **Consente l'identificazione chimica** | Ingredienti e medicinali |
| **Consente l'identificazione delle tossine** | Ingredienti, tossine e droghe |

Un personaggio con entrambi gli indicatori può identificare ogni sostanza.

Quando un game master ha aperto **Identificazione delle sostanze** o **Identificazione delle tossine** [a tutti](Gestione-Impostazioni-di-gioco#aperto-a-tutti), è come se ogni personaggio avesse quell'indicatore.

## Scansionare il cartellino di una sostanza

![La pagina Identifica sostanza](images/it/web-identify-substance-1-start.png)

1. Fai clic su **Scansiona cartellino della sostanza**. La fotocamera si avvia subito.
2. Tieni davanti alla fotocamera il codice QR del cartellino. La sostanza compare appena il codice viene letto.

![Lo scanner del cartellino della sostanza](images/it/web-identify-substance-2-scanner.png)

Se la fotocamera non si avvia, chiudi le altre app che la usano e controlla che il browser abbia il permesso di usarla. Puoi anche scegliere una foto del cartellino con **Decodifica un codice QR da un'immagine presente sul dispositivo**. Nella foto il codice QR deve essere grande e nitido.

## Digitare il codice

Quando il codice QR non si può scansionare, per esempio con poca luce o senza fotocamera, digita il codice.

1. Fai clic su **Digita codice**.
2. Digita il **Codice** stampato sul retro del cartellino, per esempio `7MJR-UKTX-YC5E`. Maiuscole, spazi e trattini non contano.
3. Fai clic su **Identifica**.

![Digitare il codice del cartellino di una sostanza](images/it/web-identify-substance-7-type-code.png)

Qui puoi usare anche un lettore portatile che funziona come una tastiera: fai clic su **Digita codice**, poi scansiona il codice QR del cartellino.

## Che cosa mostra la pagina

La sostanza si apre in un pannello sopra la pagina. Fai clic su **Chiudi** per tornare indietro e identificare un altro cartellino.

![Una sostanza identificata](images/it/web-identify-substance-3-substance.png)

| Parte | Che cos'è |
| --- | --- |
| Titolo | Il nome della sostanza. |
| Immagine | L'immagine della sostanza, se ne ha una. |
| **Tipo** | Che genere di sostanza è. |
| **Ruolo** | **Ingrediente**, **Medicinale**, **Tossina** o **Droga**. |
| **Descrizione** | Com'è fatta o che cos'è la sostanza. |
| **Effetto** | Che cosa fa la sostanza nel gioco. |
| **Modo d'uso** | Come si assume la sostanza, per esempio **Iniezione**. |
| **Efficacia** | Quanto è forte la sostanza. |
| **Scade il** | Il giorno dopo il quale non funziona più. |
| **Chiudi** | Chiude il pannello, per poter identificare un altro cartellino. |

Una parte che la sostanza non ha non viene mostrata. La ricetta, il costo, la rarità e le copie stampate non vengono mai mostrati ai giocatori.

Una tossina o una droga mostra le stesse parti:

![Una tossina identificata](images/it/web-identify-substance-8-toxin.png)

Su un telefono la pagina si presenta così:

![Una sostanza identificata su un telefono](images/it/web-identify-substance-6-substance-phone.png)

## Un cartellino esaurito

Quando gli organizzatori hanno [disattivato il cartellino](Gestione-Sostanze#disattivare-una-copia), la pagina mostra comunque la sostanza, con l'avviso **Esaurita**.

![Una sostanza con il cartellino esaurito](images/it/web-identify-substance-4-used-up.png)

## Quando un cartellino viene rifiutato

![Una sostanza che il personaggio non può identificare](images/it/web-identify-substance-5-not-identifiable.png)

| Messaggio | Che cosa significa |
| --- | --- |
| **Non puoi identificare questa sostanza.** | Il personaggio non ha l'abilità per questo genere di sostanza, per esempio una tossina senza **Consente l'identificazione delle tossine**. Vedi [Chi la può usare](#chi-la-può-usare). |
| **Questa non è una sostanza.** | Il cartellino è di qualcos'altro, come un oggetto, un datapad o un personaggio. |
| **Questo codice non è riconosciuto.** | Nessun cartellino del gioco ha questo codice. Anche una [tessera di accesso alla rete](Glossario#tessera-di-accesso-alla-rete) dà questo messaggio. |

Fai clic su **Scansiona cartellino della sostanza** o su **Digita codice** per riprovare.

## Da sapere

- Identificare una sostanza non consuma niente: il cartellino si può ancora usare.
- I cartellini di una sostanza archiviata si possono ancora identificare.
- Le sostanze sono inventate per il gioco. Niente in questa pagina è un vero consiglio medico.
- Se l'immagine non si può caricare, la pagina mostra il resto della sostanza senza di essa.
- Gli organizzatori scrivono le sostanze nell'app di gestione: vedi [Sostanze](Gestione-Sostanze).
