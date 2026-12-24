🇬🇧 [English version](Management-News) · [Torna alla panoramica](App-di-gestione)

# Notizie

Ogni [rete](Gestione-Reti) ha il suo **notiziario**. I giocatori leggono le notizie nell'[app web](Web-Notizie) mentre sono attive, tra l'ora di inizio e quella di fine. In questa schermata gli organizzatori scrivono e programmano le notizie.

Una notizia ha bisogno di una rete e di un personaggio come autore, quindi creare prima le [reti](Gestione-Reti) e i [giocatori e personaggi](Gestione-Giocatori-e-personaggi). La schermata si apre con **Notizie** nell'elenco di navigazione.

![La schermata Notizie](images/it/news-1-list.png)

## I controlli

### Notizie (a sinistra)

| Controllo | A cosa serve |
| --- | --- |
| **Rete** | Scegliere la rete di cui vedere le notizie. Anche le reti disattivate sono elencate e indicate, così le loro notizie si possono ancora leggere. |
| **Attive il** | Mostra solo le notizie attive alla data e ora scelte sotto (adesso, all'inizio). Fare clic su **Mostra** dopo aver cambiato data o ora. |
| **Tutte le notizie** | Mostra tutte le notizie della rete. |
| Nota sul fuso orario | Tutti gli orari sono mostrati e inseriti nel fuso orario del computer, indicato qui. |
| Elenco delle notizie | 50 notizie per pagina, dalla più recente, ognuna con inizio, fine, titolo, autore e stato: **Programmata** (non ancora iniziata), **Attiva** o **Scaduta**. Fare clic su una per leggerla. |
| **Precedente** / **Successiva** | Passa da una pagina all'altra. |
| **Nuova** | Scrive una nuova notizia. |
| **Modifica** | Modifica la notizia selezionata. |
| **Libreria multimediale** | Apre la [Libreria multimediale](Gestione-Libreria-multimediale), le immagini e i video che le notizie possono mostrare. |

### Notizia (a destra)

La notizia selezionata: titolo, autore, rete, inizio e fine, stato, difficoltà di hacking, chi l'ha salvata per ultimo, e il testo come lo vedranno i giocatori. I video sono mostrati come un simbolo di riproduzione con nome e impostazioni; l'app non li riproduce.

## Scrivere una nuova notizia

1. Scegliere la rete in **Rete** (facoltativo: si può sceglierla anche nella finestra).
2. Fare clic su **Nuova**. Si apre la finestra Nuova notizia.

   ![La finestra Nuova notizia](images/it/news-2-new.png)

3. Scegliere la **Rete**. Si possono scegliere solo le reti attive.
4. Sotto **Autore**, scrivere parte del nome o del numero di un personaggio e fare clic su **Cerca**. Fare clic sul personaggio nei risultati, poi su **Imposta come autore**.
5. Scrivere il **Titolo** (fino a 128 caratteri).
6. Scegliere data e ora di **Inizio** e **Fine**. La notizia è visibile dall'inizio fino alla fine. La fine deve essere dopo l'inizio.
7. **Difficoltà di hacking** è un numero intero da 1 in su: quanto è difficile per i personaggi hackerare la notizia nel gioco. Lasciare 1 se non la si usa.
8. Scorrere in basso e scrivere il **Testo** (vedi [Scrivere testo formattato](#scrivere-testo-formattato)).

   ![Il testo della notizia e la sua anteprima](images/it/news-3-new-bottom.png)

9. Controllare l'**Anteprima** a destra, poi fare clic su **Salva**.

Se qualcosa non va, la finestra mostra l'errore e resta aperta. Salvare di nuovo non crea mai due volte la stessa notizia.

## Modificare una notizia

1. Selezionare la notizia nell'elenco.
2. Fare clic su **Modifica**.

   ![La finestra Modifica notizia](images/it/news-4-edit.png)

3. Cambiare ciò che serve e fare clic su **Salva**.

Una notizia modificata torna [da leggere](Web-Notizie#notizie-lette-e-da-leggere) per tutti i giocatori, anche dopo una piccola correzione.

Una notizia mantiene la sua rete e il suo autore anche se in seguito sono stati disattivati o archiviati. Se qualcun altro ha salvato la stessa notizia mentre la si modificava, la finestra lo segnala e mantiene ciò che si è scritto: facendo di nuovo clic su **Salva** si sostituisce la sua modifica.

## Scrivere testo formattato

Il testo di notizie, [messaggi](Gestione-Messaggi) e file dei [datapad](Gestione-Datapad) usa lo stesso editor. Sopra la casella di testo ci sono questi pulsanti:

| Pulsante | A cosa serve |
| --- | --- |
| **Grassetto** | Rende il testo **grassetto**. Nel testo compare come `**testo**`. |
| **Corsivo** | Rende il testo *corsivo*: `*testo*`. |
| **Titolo** | Trasforma la riga in un titolo: `## Titolo`. |
| **Elenco puntato** | Inizia un elenco con i punti: `- voce`. |
| **Elenco numerato** | Inizia un elenco numerato: `1. voce`. |
| **Inserisci immagine o video** | Apre la [Libreria multimediale](Gestione-Libreria-multimediale#inserire-unimmagine-o-un-video) per aggiungere un'immagine o un video al testo. |

Selezionare prima del testo per formattarlo, oppure fare clic su un pulsante e scrivere. Facendo di nuovo clic sullo stesso pulsante si toglie la formattazione. Grassetto e corsivo possono stare insieme: mettendo in grassetto una parte di una frase in corsivo, resta anche in corsivo. Si possono anche scrivere i simboli a mano; questo tipo di testo si chiama *Markdown*. L'**Anteprima** mostra il risultato mentre si scrive.

Alcune regole:

- Il testo può avere fino a 10.000 caratteri.
- Può mostrare fino a 10 immagini e video, tutti dalla Libreria multimediale. Il contatore sotto la casella di testo indica quanti ne sono usati.
- I link web e il codice HTML sono mostrati come testo normale: non si aprono mai.
