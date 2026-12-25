🇮🇹 [Versione italiana](App-di-gestione)

# Management app user guide

The Management app is the desktop program that organisers use to prepare and run a LARP. With it you set up the game networks, the players and their characters, the skills they can learn, the events, and everything that gets printed: character cards, item cards, substance cards and datapad cards.

The app does not keep any data itself. It talks to the **backend** (the server). Before you start, the backend must be running and someone must have created the first administrator account on it.

![The Management app after signing in](images/en/sign-in-4-connected.png)

## How the window is laid out

- **Left panel, top: Backend connection.** Where you sign in and choose the language. See [Signing in](Management-Sign-In).
- **Left panel, bottom: Navigation.** One entry per screen. It appears after you sign in and connect.
- **Right area: the workspace.** It shows the screen you chose in the navigation list.

Many screens open **dialogs** (small windows) to create or edit something. A dialog shows its errors inside itself and stays open, so you never lose what you typed. Most actions that change the state of something (archive, disable, make default…) ask you to confirm first.

## Screens

| Navigation entry | What it is for |
| --- | --- |
| [Administrator accounts](Management-Administrator-Accounts) | Who can sign in to the Management app, and what they can do |
| [Players and Characters](Management-Players-and-Characters) | The real people, their characters and character cards |
| [Talents and skills](Management-Talents-and-Skills) | The skills characters can learn, grouped into talents |
| [Species and character types](Management-Species-and-Character-Types) | The species of characters, with their baseline skills, and the character types, with their talent limits and baseline talents |
| [Character stats](Management-Character-Stats) | The stats every character has, to rename or archive them |
| [Networks](Management-Networks) | The in-game networks (for example, one per faction or government) |
| [Registered devices](Management-Registered-Devices) | The browsers players use at the venue, the networks each one opens, and the codes that register new ones |
| [Events](Management-Events) | Event days, registered characters and experience points |
| [Event printing](Management-Event-Printing) | Everything to print for one event, in one go |
| [Messages](Management-Messages) | Read and send in-game messages between characters |
| [Personal files](Management-Personal-Files) | Find a character and read the folders and files in their Storages |
| [News](Management-News) | News stories shown on each network |
| [Items](Management-Items) | Game objects, their components and their printed cards |
| [Substances](Management-Substances) | Ingredients, medicines, toxins and drugs, with recipes and cards |
| [Workbench products](Management-Workbench-Products) | What the characters made at the workbenches: print the cards and hand them over |
| [Datapads](Management-Datapads) | In-game datapads with folders, files and printed cards |
| [Conditions](Management-Conditions) | Diseases, implants and other conditions a character can have |
| [Card templates](Management-Card-Templates) | The look of every printed card |
| [Game settings](Management-Game-Settings) | Wait times, failed attempts and the features that need no skill |

The [Media library](Management-Media-Library) is not in the navigation list: you open it from the News, Messages and Datapads screens.

## Suggested order for a new game

Some data needs other data first. For example, a character can only buy a skill that exists, and a news story needs a network and an author. Follow this order the first time you set up a game:

1. [Sign in](Management-Sign-In) and connect.
2. Add the other organisers in [Administrator accounts](Management-Administrator-Accounts).
3. Create the [Networks](Management-Networks) and choose the default one. Characters always belong to the default network.
4. Register the devices players will use, with codes from [Registered devices](Management-Registered-Devices).
5. Create the talents and skills in [Talents and skills](Management-Talents-and-Skills).
6. Create the species, with their baseline skills, and the character types, with their talent limits and baseline talents, in [Species and character types](Management-Species-and-Character-Types). Then add the species and character type prerequisites to the talents that need them.
7. Create the players and their characters in [Players and Characters](Management-Players-and-Characters). Then give each character talents and skills.
8. Create the [Conditions](Management-Conditions) and give them to characters.
9. Create the [Events](Management-Events), add their days and register the characters.
10. Prepare the game content: [Messages](Management-Messages), [News](Management-News), [Items](Management-Items), [Substances](Management-Substances) and [Datapads](Management-Datapads). Pictures go in the [Media library](Management-Media-Library).
11. If you want your own card design, change it in [Card templates](Management-Card-Templates).
12. Check the wait times and the open features in [Game settings](Management-Game-Settings).
13. Before the event, print everything from [Event printing](Management-Event-Printing).
14. During the event, print and hand over what the characters make, in [Workbench products](Management-Workbench-Products).

## Administrators and readers

Every account has one of two roles:

- **Administrator**: can see and change everything.
- **Reader**: can only look. The buttons that change data are hidden or switched off. A reader can still preview and export cards.

## Printing

The app prints by making PDF files. **Preview** opens the PDF in your computer's PDF viewer. **Export** or **Print** asks where to save it. You then print the PDF with any program you like.
