🇬🇧 [English version](Management-Workbench-Products) · [Torna alla panoramica](App-di-gestione)

# Prodotti dei banchi di lavoro

Che cosa hanno creato i personaggi ai banchi di lavoro dell'app web, come il [Laboratorio di chimica medica](Web-Laboratorio-di-chimica-medica), il [Laboratorio biochimico](Web-Laboratorio-biochimico) e il [Banco tecnico](Web-Banco-tecnico). Qui si stampa il cartellino di ogni prodotto e lo si consegna al giocatore, che mostra un [codice di ritiro](Glossario#codice-di-ritiro).

Da preparare prima: le [Sostanze](Gestione-Sostanze) o gli [Oggetti](Gestione-Oggetti) con una ricetta, e un'abilità con l'[indicatore di gioco](Gestione-Attitudini-e-abilita#indicatori-di-gioco) giusto.

La schermata si apre con **Prodotti dei banchi di lavoro** nell'elenco di navigazione. I [lettori](Glossario#lettore) vedono l'elenco ma non possono cambiare nulla.

![La schermata Prodotti dei banchi di lavoro](images/it/workbench-products-1-waiting.png)

## I controlli

| Controllo | A cosa serve |
| --- | --- |
| **Codice di ritiro** e **Cerca per codice di ritiro** | Trova il prodotto in attesa o stampato con questo codice. Svuotare la casella e cercare di nuovo per tornare all'elenco. |
| **Mostra tutti i prodotti** | Mostra anche i prodotti stampati, consegnati o annullati. Senza la spunta, l'elenco mostra solo quelli in attesa. |
| Elenco dei prodotti | 50 prodotti per pagina, dal più recente. Fare clic su un prodotto per selezionarlo, e di nuovo per deselezionarlo. Se ne possono selezionare diversi. |
| **Precedente** / **Successiva** | Passa da una pagina all'altra. |
| **Ricarica** | Carica di nuovo l'elenco. |
| **Stampa cartellini** | Stampa i cartellini dei prodotti in attesa selezionati. |
| **Consegna** | Registra che il giocatore ha ritirato il cartellino. |
| **Ristampa** | Stampa di nuovo i cartellini dei prodotti stampati selezionati. |
| **Annulla prodotto** | Annulla il prodotto selezionato. |

Un nuovo prodotto compare da solo mentre la schermata è aperta.

## Gli stati

| Stato | Che cosa vuol dire | Che cosa si può fare |
| --- | --- | --- |
| **In attesa** | Il personaggio l'ha creato. Non ha ancora un cartellino. | Stamparlo o annullarlo |
| **Stampato** | Il suo cartellino è stampato. | Consegnarlo, ristamparlo o annullarlo |
| **Consegnato** | Il giocatore ha il cartellino. | Nient'altro |
| **Annullato** | È stato annullato. Il codice di ritiro e il cartellino non funzionano. | Nient'altro |

![Tutti i prodotti, con i loro stati](images/it/workbench-products-2-all.png)

## Stampare i cartellini

1. Fare clic sui prodotti in attesa da stampare.
2. Fare clic su **Stampa cartellini** e confermare. I prodotti diventano **Stampato**.

   ![Conferma della stampa](images/it/workbench-products-4-print.png)

3. I cartellini si aprono come PDF. Stamparli, tagliarli e piegarli [come gli altri cartellini](Gestione-Oggetti#stampare-i-cartellini-degli-oggetti).

Oggetti e sostanze hanno cartellini diversi, quindi non si stampano insieme: **Stampa cartellini** e **Ristampa** funzionano solo quando tutti i prodotti selezionati sono dello stesso genere.

Ogni prodotto riceve un cartellino nuovo, una [copia](Glossario#copia) come le altre. Se un cartellino si perde o si rovina prima del ritiro, spuntare **Mostra tutti i prodotti**, selezionare il prodotto e fare clic su **Ristampa**.

## Consegnare un prodotto

1. Chiedere al giocatore il codice di ritiro. Il giocatore lo trova in [I miei prodotti](Web-I-miei-prodotti).
2. Scrivere il codice nella casella **Codice di ritiro** e fare clic su **Cerca per codice di ritiro**. Maiuscole e minuscole non contano.
3. Selezionare il prodotto. Se è ancora **In attesa**, stampare prima il suo cartellino.
4. Fare clic su **Consegna**, scrivere il codice di ritiro del giocatore e fare clic su **Consegna**.

   ![Consegnare un prodotto](images/it/workbench-products-5-hand-over.png)

5. Dare il cartellino al giocatore.

Se il codice è di un altro prodotto, la finestra dice **Questo codice di ritiro non corrisponde.** e non cambia nulla.

## Annullare un prodotto

Serve per un prodotto che non deve arrivare al giocatore.

1. Selezionare un prodotto in attesa o stampato.
2. Fare clic su **Annulla prodotto** e confermare. **L'operazione non può essere annullata.**

   ![Conferma dell'annullamento](images/it/workbench-products-6-cancel.png)

Il codice di ritiro smette di funzionare, e così il cartellino se era stampato. I cartellini usati dal personaggio non tornano indietro.

## Quando qualcosa va storto

| Messaggio | Che cosa vuol dire |
| --- | --- |
| **Uno di questi prodotti è già stato stampato. Ricarica l'elenco.** | Un altro amministratore l'ha stampato nel frattempo. |
| **La stampa non è terminata. I cartellini potrebbero essere già stati creati…** | Non è arrivata una risposta chiara. Spuntare **Mostra tutti i prodotti**. Se i prodotti sono **Stampato**, selezionarli e fare clic su **Ristampa**. |
| **Stampa il cartellino prima di consegnarlo.** | Il prodotto è ancora in attesa. |
| **Questo prodotto è già stato consegnato.** | Un altro amministratore l'ha consegnato nel frattempo. |
| **Questo prodotto è stato annullato.** | Un altro amministratore l'ha annullato nel frattempo. |
| **Nessun prodotto in attesa o stampato ha questo codice di ritiro.** | Il codice è sbagliato, oppure il prodotto è già stato consegnato o annullato. |
| **1 prodotto selezionato è cambiato o non è più in questa pagina, quindi non è più selezionato.** | L'elenco è cambiato durante la selezione. Controllare la selezione prima di continuare. |
| **Gli aggiornamenti in tempo reale non sono disponibili…** | La connessione per gli aggiornamenti in tempo reale è interrotta. Fare clic su **Ricarica** per vedere i nuovi prodotti. |

## Da sapere

- I game master scelgono quanto dura la lavorazione, e se un tentativo fallito consuma i cartellini, in [Impostazioni di gioco](Gestione-Impostazioni-di-gioco).
- Un prodotto resta nell'elenco anche se la sua sostanza o il suo oggetto viene archiviato in seguito, e il suo cartellino si può ancora stampare.
