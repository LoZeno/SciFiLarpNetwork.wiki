🇬🇧 [English version](Web-Biochemistry-Lab) · [Torna alla panoramica](App-web)

# Laboratorio biochimico

![La creazione di una tossina da due ingredienti](images/it/web-biochemistry-lab-happy-path.webp)

Crea tossine e droghe dai cartellini degli ingredienti. Scansiona i cartellini, avvia la lavorazione e aspetta. Se gli ingredienti corrispondono a una [ricetta](Glossario#ricetta), ricevi un [codice di ritiro](Glossario#codice-di-ritiro): mostralo a un game master per ritirare il cartellino di ciò che hai creato. Apri la pagina con il pulsante **Laboratorio biochimico** nella [home del personaggio](Web-Home-del-personaggio), oppure da [**Navigazione**](App-web#spostarsi-nellapp).

## Chi lo può usare

Il pulsante c'è solo per i personaggi con un'abilità che ha l'[indicatore di gioco](Gestione-Attitudini-e-abilita#indicatori-di-gioco) **Accesso al laboratorio biochimico**. Quando un game master ha aperto **Laboratorio biochimico** [a tutti](Gestione-Impostazioni-di-gioco#aperto-a-tutti), ogni personaggio lo può usare.

Alcune ricette richiedono anche un livello. Ogni abilità con **Migliora la biochimica** alza il tuo livello di uno.

![La pagina Laboratorio biochimico](images/it/web-biochemistry-lab-1-start.png)

## Mettere i cartellini sul banco

1. Fai clic su **Scansiona cartellino** e consenti l'uso della fotocamera.
2. Tieni il codice QR del cartellino di un ingrediente davanti alla fotocamera. Il cartellino compare sotto **Sul banco**.
3. Fai lo stesso per ogni cartellino che vuoi usare.

![Lo scanner](images/it/web-biochemistry-lab-2-scanner.png)

Ogni cartellino vale una unità. Se una ricetta richiede due volte lo stesso ingrediente, scansiona due cartellini.

Senza fotocamera ci sono altri tre modi:

- Fai clic su **Digita il codice del cartellino**, digita il **Codice** stampato sul retro del cartellino e fai clic su **Aggiungi cartellino**. Maiuscole, spazi e trattini non contano.
- Fai clic su **Scansiona cartellino**, poi scegli un'immagine del codice QR in **Decodifica un codice QR da un'immagine presente sul dispositivo**.
- Con un lettore portatile che funziona come una tastiera, fai clic su **Digita il codice del cartellino**, poi scansiona il codice QR del cartellino.

![Digitare il codice di un cartellino](images/it/web-biochemistry-lab-3-type-code.png)

Il banco mostra ogni ingrediente con il numero dei suoi cartellini. Usa il pulsante accanto a un ingrediente per togliere un cartellino, oppure **Svuota** per liberare il banco.

![I cartellini sul banco](images/it/web-biochemistry-lab-4-bench.png)

## Creare qualcosa

1. Fai clic su **Crea**.
2. Aspetta. La lavorazione dura 45 secondi, se i game master non hanno scelto un altro [tempo di attesa](Gestione-Impostazioni-di-gioco#tempi-di-attesa). Resta sulla pagina: se la lasci, la lavorazione si interrompe. Fai clic su **Interrompi** per rinunciare. Interrompere non consuma nulla.

![Lavorazione in corso](images/it/web-biochemistry-lab-5-running.png)

Finita l'attesa, la pagina mostra uno di questi risultati:

| Risultato | Che cosa vuol dire | I tuoi cartellini |
| --- | --- | --- |
| **Hai creato: …** | I cartellini corrispondono a una ricetta. La pagina mostra che cosa hai creato e il tuo **Codice di ritiro**. | Consumati |
| **Queste parti creano qualcosa al di là delle tue capacità.** | La ricetta esiste, ma il tuo livello è troppo basso. | Conservati |
| **Queste parti non creano nulla.** | Nessuna tossina o droga ha questa ricetta. | Conservati |
| **Queste parti non creano nulla. Sono state consumate.** | Lo stesso, in un gioco in cui i tentativi falliti consumano i cartellini. | Consumati |

![Un prodotto, con il suo codice di ritiro](images/it/web-biochemistry-lab-6-made.png)

Mostra il codice di ritiro a un game master per ritirare il cartellino. Ritrovi il codice in [I miei prodotti](Web-I-miei-prodotti). Fai clic su **Crea qualcos'altro** per continuare.

![Parti che creano qualcosa al di là delle tue capacità](images/it/web-biochemistry-lab-8-beyond-skill.png)

Su un telefono la pagina si presenta così:

![Il risultato su un telefono](images/it/web-biochemistry-lab-7-made-phone.png)

## Quando un fallimento consuma i cartellini

I game master possono scegliere che anche un tentativo fallito consumi i cartellini. In quel caso il banco ti avvisa prima di iniziare: **Se queste parti non creano nulla, i cartellini vengono consumati.** Le parti al di là delle tue capacità non vengono mai consumate.

![L'avviso sul banco](images/it/web-biochemistry-lab-11-warning.png)

## Quando qualcosa va storto

![Un cartellino esaurito altrove](images/it/web-biochemistry-lab-10-used-up.png)

| Messaggio | Che cosa vuol dire |
| --- | --- |
| **Questo cartellino è già sul banco.** | Hai scansionato due volte lo stesso cartellino. Ogni cartellino conta una volta. |
| **Questo cartellino è esaurito.** | Qualcuno ha già usato il cartellino, o un game master l'ha disattivato. |
| **Questo cartellino non può essere usato qui.** | Non è il cartellino di un ingrediente. Oggetti, medicinali, tossine e droghe non vanno su questo banco. |
| **Questo codice non è riconosciuto.** | Nessun cartellino ha questo codice. Controllalo e digitalo di nuovo. |
| **Un cartellino sul banco è stato esaurito altrove. Sostituiscilo e riprova.** | Il cartellino è segnato come **Esaurito** sul banco. Toglilo. Gli altri cartellini restano. |
| **Il rischio è cambiato. Non è stato consumato nulla. Leggi l'avviso, poi premi di nuovo Crea.** | Mentre il tuo banco era aperto, un game master ha fatto sì che i tentativi falliti consumino i cartellini. Ora il banco mostra l'avviso, e i tuoi cartellini restano. |
| **Questo tentativo è stato interrotto. Non è stato consumato nulla. Riprova.** | Il personaggio ha avviato un altro tentativo, per esempio su un secondo dispositivo. Un personaggio ha un solo tentativo alla volta. |
| **Troppi tentativi. Attendi un minuto e riprova.** | Un personaggio può avviare al massimo 10 tentativi al minuto. |
| Un messaggio con **Riprova** | Il risultato non è arrivato. **Riprova** chiede di nuovo il risultato; non avvia un nuovo tentativo. |

## Da sapere

- Il banco conserva i cartellini mentre guardi un'altra pagina, finché non esci o ricarichi la pagina.
- Un cartellino scaduto funziona ancora.
- I medicinali si creano nel [Laboratorio di chimica medica](Web-Laboratorio-di-chimica-medica), non qui: gli ingredienti di un medicinale danno **Queste parti non creano nulla.**
- Le ricette sono inventate per il gioco. Niente in questa pagina è vera chimica o un vero consiglio medico.
- Gli organizzatori scrivono le ricette e i loro livelli nell'app di gestione: vedi [Sostanze](Gestione-Sostanze#creare-una-sostanza).
