🇮🇹 [Versione italiana](Gestione-Modelli-dei-cartellini) · [Back to the overview](Management-App)

# Card templates

All printed cards use a **template** that decides how they look. The app comes with a default template for each kind of card, so **you only need this screen if you want to change the look of the cards**, for example to add your game's logo or change the colours.

A template is a text file in the **Typst** language (`.typ`), a language for designing printed pages. To change a template you need someone who can edit Typst files. You can always go back to the default.

Open the screen with **Card templates** in the navigation list.

![The Card templates screen](images/en/cardtemplates-1-screen.png)

## The controls

There is one row per kind of card:

| Row | Used for |
| --- | --- |
| **Character cards** | The cards of [characters](Management-Players-and-Characters#print-character-cards). |
| **Item cards** | The cards of [items](Management-Items#print-item-cards). |
| **Ingredient cards** | The cards of [substances](Management-Substances#print-substance-cards) with the ingredient role. |
| **Substance cards** | The cards of medicines, toxins and drugs. |
| **Datapad cards** | The cards of [datapads](Management-Datapads#print-datapad-cards). |
| **Access cards** | The [network access cards](Management-Events#print-network-access-cards) of an event. |

Next to the name, each row says **Default**, or **Uploaded by** an administrator with the date and time. Each row has these buttons:

| Button | What it does |
| --- | --- |
| **Download** | Saves the template in use on your computer. Download the default one to start from it. |
| **Preview file…** | Choose a `.typ` file: the app prints sample cards with it and opens the PDF. Nothing is saved. |
| **Upload…** | Choose a `.typ` file to use from now on. |
| **Reset to default** | Goes back to the default template, after a confirmation. Switched off while the default is in use. |

## Change the look of a kind of card

1. Click **Download** on the row of that kind of card and save the file.
2. Change the file with a text editor (or ask someone who knows Typst to do it).
3. Click **Preview file…** and choose your file. The app prints sample cards with made-up data and opens them. Check that everything fits, including very long names.
4. When you are happy, click **Upload…** and choose the file. The row now shows **Uploaded by** with your name.

From now on, every card of that kind is printed with the new template. Cards already printed do not change.

An uploaded template also stays in use after an update of the app. The cards of items and substances are now folded and have a code to type: if you uploaded your own template for them, download the default one and start again from it, or click **Reset to default**.

Rules:

- The file can be up to 256 KB.
- The template cannot load other files or Typst packages.
- Before saving, the app prints the sample cards with the new file. If that fails, nothing is saved and the error from Typst is shown in a box under the row's buttons.

A template that works with the sample cards can still fail with real data. If printing fails after an upload, click **Reset to default** and fix the file.

## Go back to the default template

1. Click **Reset to default** on the row.
2. Confirm. The uploaded template is removed and the row shows **Default** again.
