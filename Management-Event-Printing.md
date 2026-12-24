🇮🇹 [Versione italiana](Gestione-Stampe-eventi) · [Back to the overview](Management-App)

# Event printing

Before an event you usually print many cards at once: weapons, tools, substances, datapads. On this screen each [event](Management-Events) has a **print list**: what to print and how many copies of each. Then one click prints everything, divided into PDF files by group.

Prepare first the [events](Management-Events), and the [items](Management-Items), [substances](Management-Substances) and [datapads](Management-Datapads) to print. Character cards are printed from the [Events](Management-Events#print-the-participant-cards) screen, not here. Open the screen with **Event printing** in the navigation list.

![The Event printing screen](images/en/eventprint-1-list.png)

## The controls

| Control | What it does |
| --- | --- |
| **Events** list | 50 events per page, newest first, with dates and status. Click one to see its print list. Archived events are not shown. |
| **Previous** / **Next** | Moves between pages. |
| **Refresh** | Loads the events and the print list again. |
| **Groups** | The four groups of the list: **Items**, **Ingredients**, **Substances** (medicines, toxins and drugs) and **Datapads**, each with how many entries, cards and PDF files it will make. Click a group to see its entries. |
| **Entries** | The entries of the selected group, by name, with type (access code for datapads) and number of copies. |
| **Add…** | Adds an item, substance or datapad to the list. |
| **Change copies…** | Changes the number of copies of the selected entry. |
| **Remove** | Takes the selected entry off the list. |
| **Preview** | Opens the PDFs with a sample QR code. Nothing is saved. |
| **Print…** | Prints the whole list (see below). |
| **Retry failed groups** | Shown after a print where some groups failed: tries them again. |
| **Last print** | The result of the last print, group by group. |

When an event is **closed**, a note says so: its print list can no longer change, but it can still be printed.

![The Ingredients group of the print list](images/en/eventprint-2-ingredients.png)

## Build the print list

1. Select the event.
2. Click **Add…**.
3. Choose the **Kind**: Item, Substance or Datapad. If you want, choose a **Type** to narrow the list.
4. Type part of the name and click **Search**. Click the one you want under **Subject**.
5. Choose the number of **Copies** (1 to 50).

   ![The Add to the print list dialog](images/en/eventprint-3-add.png)

6. Click **Save**. The entry appears in its group. Repeat for everything you need.

If you add something that is already on the list, its number of copies is replaced. Archived items, substances and datapads cannot be added; if one is archived later, its entry is marked and left out of the print.

To change the copies of an entry, select it and click **Change copies…**.

![The Change copies dialog](images/en/eventprint-4-change-copies.png)

To take an entry off the list, select it, click **Remove** and confirm.

![Confirming the removal](images/en/eventprint-5-remove-confirm.png)

## Print

1. Select the event. Click **Preview** if you want to check the cards first.
2. Click **Print…** and choose the folder where the PDF files will be saved.
3. The app prints the groups one after the other. Under **Last print** each group shows the files it saved, "nothing to print", or an error.

Each group that is not empty makes its own PDF, for example `Items-1-20261219-091500.pdf` (group, event number, date and time). A group of more than 200 cards is split into several files. Every card is a new copy with its own QR code, which you can find later under **Prints** on the Items, Substances or Datapads screen.

Print the files of items, ingredients and substances on both sides of the paper, flipping on the long edge: see [Print item cards](Management-Items#print-item-cards).

If a group fails, the others are still printed. Click **Retry failed groups** to try again into the same folder. A group that has not changed since the print makes no new copies; if it changed, new copies are made and the result tells you which old files to throw away and whose copies to deactivate.
