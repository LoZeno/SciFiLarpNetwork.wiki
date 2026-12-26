🇮🇹 [Versione italiana](App-web)

# Web app user guide

![Moving between the pages with Navigation](images/en/web-overview-happy-path.webp)

The web app is what players use during the event. It runs in a browser, on the computers, tablets and phones that the organisers set up at the venue. A player chooses an in-game network and signs a character in with its access card, or with a username and password.

The web app is still being built. Device registration, network selection, network sign-in, sign-in credentials, the character home, the messages, the news, the contacts, the Storage, the datapads, the item identification, the medical chemistry lab, the biochemistry lab and the About page are ready. More features a character opens from its home are still being built.

Like the [Management app](Management-App), the web app talks to the **backend** (the server), so the backend must be running.

![The sign-in screen of a network](images/en/network-sign-in-1-screen.png)

## Screens

| Screen | Who uses it | What it is for |
| --- | --- | --- |
| [Device registration](Web-Device-Registration) | Organisers, once per device | Registers the browser with a code, which decides the networks it opens |
| [Network selection](Web-Network-Selection) | Players | Choose one of the device's networks |
| [Network sign-in](Web-Network-Sign-In) | Players | Sign a character in, by scanning its access card, typing its code, or with a username and password, and sign it out |
| [Sign-in credentials](Web-Sign-In-Credentials) | Players | Create or replace a character's username and password with its access card |
| [Character home](Web-Character-Home) | Players | See who is signed in, the character's inbox address and the features it can open |
| [Messages](Web-Messages) | Players | Read the messages of the character's inbox, write and answer them, and send files from the Storage |
| [News](Web-News) | Players | Read the news of the network |
| [Contacts](Web-Contacts) | Players | Keep the inbox addresses of other people, with a name and notes |
| [Storage](Web-Storage) | Players | Keep personal files in folders, on each network |
| [Datapads](Web-Datapads) | Players | Open a datapad by scanning its card or typing its access code, read its files and save copies |
| [Identify item](Web-Identify-Item) | Players | Scan the card of an item to see what it is |
| [Identify substance](Web-Identify-Substance) | Players | Scan the card of an ingredient, a medicine, a toxin or a drug to see what it is, with the right skill |
| [Medical analysis](Web-Medical-Analysis) | Players | Scan a character card or a sample, or type the code of a sample, to see its conditions, with the right skill |
| [Medical chemistry lab](Web-Medical-Chemistry-Lab) | Players | Make medicines from ingredient cards, with the right skill |
| [Biochemistry lab](Web-Biochemistry-Lab) | Players | Make toxins and drugs from ingredient cards, with the right skill |
| [Technical workbench](Web-Technical-Workbench) | Players | Build items from item cards, with the right skill |
| [Computer](Web-Computer) | Players | Encrypt files, folders and messages for others, with the right skill |
| [My products](Web-My-Products) | Players | See what the character made, with the codes to collect it |
| [About](Web-About) | Anyone | See the versions of the web app and the server, the copyright and the licence |

A device with only one network skips network selection.

## Before the event

The web app needs data from the Management app. Prepare it in this order:

1. Create the [networks](Management-Networks), with their themes and background pictures.
2. Create the [players and characters](Management-Players-and-Characters) and give each character its networks.
3. Create the [event](Management-Events), add its days and register the characters.
4. [Print the network access cards](Management-Events#print-network-access-cards) and hand them out.
5. Issue a registration code for each device in [Registered devices](Management-Registered-Devices#register-a-new-device), then [register the device](Web-Device-Registration#register-a-device).

## The look of the screens

Each network has its own colours and background, from its [theme](Management-Networks#the-themes). Screens that do not belong to one network, such as device registration and network selection, are blue.

When the player goes to another screen, the panels fold into a bright line and the next ones open from it. The line keeps pulsing while the next screen loads. On a device set to show less motion, the screens change at once.

## Move around

Every page of a signed-in character has the same bar at the top and a **Navigation** button at the bottom left.

![The open Navigation panel](images/en/web-navigation-1-open.png)

1. Point at **Navigation** with the mouse. On a touch screen, tap it. The list of areas rolls up.
2. Click an area: **Home**, or one of the character's [features](Web-Character-Home#features), such as **Messages**, **News**, **Contacts**, **Storage**, **Datapads** and **Identify item**. The list shows only the features this character can open, in the same order as on the home. The area you are in is highlighted.

To close the list without choosing, move the mouse away, tap outside it, or press Escape.

On a phone the list opens the same way:

![The open Navigation panel on a phone](images/en/web-navigation-2-phone.png)

The bar at the top shows:

| Part | What it is |
| --- | --- |
| The time | The time of the device. Phones do not show it. |
| **Connected** or **No connection** | Whether the server answers. It changes back by itself when the server is there again. |
| [**About**](Web-About) | The versions of the web app and the server |
| [**Sign out**](Web-Network-Sign-In#sign-out) | Signs the character out of the device |

If you leave a form with text that is not saved, the app asks **Save your changes before you leave?** Click **Save**, **Don't save**, or **Stay** to go on writing.

## The notice of new messages and news

When a message or a news story comes in, a notice opens in the bar at the top, whatever page the player is on:

![The notice in the bar at the top](images/en/web-notice-1-bar.png)

On a phone or a narrow screen it opens under the bar:

![The notice under the bar on a phone](images/en/web-notice-2-phone.png)

- The numbers count only what came in since the player signed in, reloaded the page or last closed the notice, and is still unread. All unread messages and stories are counted on the [character home](Web-Character-Home).
- The numbers go down as the player reads. When nothing new is left to read, the notice closes by itself.
- A story that was changed counts as new, because it is unread again. A story with a later start time counts when it starts.
- Click **×** to close the notice. The next message or story opens it again, counting from 1.
- To read what came in, open **Messages** or **News** from [**Navigation**](#move-around). The notice itself opens nothing.

A character without an open inbox is told only about news.

## Language

The web app is in English and Italian. The **Language** list is at the top right of device registration, network selection, network sign-in and sign-in credentials. Once a character is signed in, the language cannot be changed.
