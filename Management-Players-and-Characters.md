🇮🇹 [Versione italiana](Gestione-Giocatori-e-personaggi) · [Back to the overview](Management-App)

# Players and Characters

**Players** are the real people who take part in your game. **Characters** are the fictional people they play. One player can have many characters.

Before you create characters, prepare:

- the [Networks](Management-Networks), with a default network;
- the [Talents and skills](Management-Talents-and-Skills), if you want to give characters skills.

Open the screen with **Players and Characters** in the navigation list.

![The Players and Characters screen](images/en/players-1-list.png)

## The controls

### Players (left side)

| Control | What it does |
| --- | --- |
| Search box and **Search** | Finds players by name or by number. Press Enter or click Search. |
| **Show archived** | Also shows archived players. |
| Player list | 50 players per page, each with their running number (#1, #2…). Click a player to see their characters on the right. |
| **Previous** / **Next** | Moves between pages. The text in between shows the page and the total. |
| **New** | Creates a player. |
| **Edit** | Changes the selected player. |
| **Make inactive** / **Make active** | Marks a player who no longer plays, or brings them back. |
| **Archive** / **Unarchive** | Hides an inactive player from the list. |
| **Character stats…** | Opens the list of stats that every character has (see [Character stats](#character-stats)). |
| **Personal files…** | Shows the folders and files of the selected character, on each of its networks (see [Personal files](Management-Personal-Files)). On when one character is selected. Readers can use it too. |

### Characters (right side)

| Control | What it does |
| --- | --- |
| Search box and **Search** | Finds characters of **every** player by name or by number. |
| **QR identifier** box and **Find by QR** | Finds the character whose card has this QR code. |
| **Show archived** | Also shows archived characters. |
| **Back to the player's characters** | Leaves the search and shows the selected player's characters again. |
| Character list | The characters of the selected player (or the search results), each with number and status. A character with a [username and password](Web-Sign-In-Credentials) for the web app also shows its **Sign-in username**. |
| **Previous** / **Next** | Moves between pages. |
| **New** | Creates a character for the selected player. |
| **Edit** | Changes the selected character. This is also where you give talents and skills. |
| **Archive** / **Unarchive** | Hides a retired or dead character. |
| **New QR identifier** | Gives the character a new QR code (see below). |
| **Remove credentials** | Deletes the character's username and password for the web app ([see below](#remove-sign-in-credentials)). On when one character is selected. |
| **Preview cards** | Opens the character cards of the selected characters as a PDF. |
| **Export cards…** | Saves the character cards of the selected characters as a PDF file. |

![A character selected](images/en/players-2-character-selected.png)

## Add a player

1. Click **New** under the player list.
2. Type the **Name**. Choose the **Player type**: Player, Non-player, Game master or Senior.
3. If you want, add **Email**, **Phone** and **Notes**.

   ![The New player dialog](images/en/players-3-new-player.png)

4. Click **Save**.

To change a player, select them and click **Edit**.

![The Edit player dialog](images/en/players-4-edit-player.png)

## Add a character

1. Select the player in the list.
2. Click **New** under the character list.
3. Type the **Name**. The other fields are optional: **Title**, **Species**, **Gender**, **Character type** and **Experience points**. **Species** and **Character type** suggest the existing entries while you type; a new name creates the entry when you save (see [Species and character types](Management-Species-and-Character-Types)).
4. Check **PC or NPC**. A character of a **Player** starts as **PC**; a character of any other type of player (**Non-player**, **Game master** or **Senior**) starts as **NPC**.
5. Under **Networks** you see the default network with its inbox. Add other networks if the character needs them (see [Networks and inboxes of a character](#networks-and-inboxes-of-a-character)).
6. Under **Stats**, type the character's value for each stat.

   ![The New character dialog](images/en/players-7-new-character-bottom.png)

7. Click **Save**.

A new character is always **Active**. Its talents and skills are given afterwards, by editing it.

## Change a character

1. Select the character and click **Edit**.

   ![The Edit character dialog](images/en/players-8-edit-character.png)

2. Change what you need. An existing character also has:
   - **Status**: Active, Retired or Dead. A dead character also needs the **Date of death**.
   - **QR identifier**: the code printed on the card. You can only read it here.
   - **Sign-in username**: shown only when the character has a [username and password](Web-Sign-In-Credentials) for the web app. You can only read it here.
   - **Talents and skills…**: opens the talents and skills of the character (see below).
3. Click **Save**.

If the server refuses the change of species or character type, the dialog lists, under the error, the skills or talents in the way, each with the prerequisites it misses.

### Add a new stat

Stats are your own values for every character, for example "Health" or "Rank". To add one:

1. In the character dialog, scroll down to **New stats** and click **Add stat**.

   ![The New stats part of the dialog](images/en/players-9-edit-character-bottom.png)

2. Type the stat name, choose its type (**Number** or **Text**) and type a value.
3. Click **Save**.

The new stat is added to **every** character, and the value you typed becomes the starting value for all of them. Then change it on each character as needed.

## Networks and inboxes of a character

A character uses the networks it has: it can sign in to the web app only on those networks. On each network it can also have an **inbox**, the address where it receives messages on that network. You set both in the character dialog, under **Networks**.

![The networks and inboxes of a character](images/en/players-15-character-networks.png)

### PC or NPC

- A **PC** (player character) always has the default network. Its default network row has no **Remove** button.
- An **NPC** (non-player character) can be without the default network: click **Remove** on its row. It can get it back with **Add network**.
- Changing an NPC without the default network to PC gives it the default network again.
- An NPC with no networks at all shows the note *No networks: this character has no inbox and cannot sign in.*

### Networks

- Each row shows the network, the **Inbox** checkbox, the **Inbox name** and **Remove**.
- To add a network, choose it in the box at the bottom of the list and click **Add network**. Disabled networks cannot be added.
- **Remove** takes the network away from the character and closes its inbox there.
- A network other than the default one is a **group network**. Most settings need only the default network and, at most, one group network for each character. With more than one group network, an amber warning reminds you: *Use more than one group network only if your setting really plays on it.* It does not stop you from saving.

### Inboxes

- Tick **Inbox** to give the character an inbox on that network. A new character starts with an inbox on the default network. When you add its first group network, the inbox moves there: the group network's inbox is ticked and the default one is unticked, unless you changed the default inbox yourself. Later group networks start without an inbox.
- With more than one inbox, an amber warning reminds you: *Use more than one inbox only if your setting really plays on it.* It does not stop you from saving.
- The **Inbox name** is 3 to 32 characters: lower-case letters a to z, digits, `-`, `.` and `_`, with no spaces. The dialog suggests a name made from the character name, for example `vex-tarn` for "Vex Tarn", until you type your own. Two inboxes in the same network cannot have the same name.
- You can type the name while **Inbox** is ticked, or when the inbox already exists. To rename an inbox, type the new name and click **Save**.
- Untick **Inbox** to close an inbox. A closed inbox keeps its messages and its name, so nobody else in that network can take the name. Tick it again to reopen it.

## Talents and skills of a character

1. Select the character and click **Edit**.
2. Click **Talents and skills…**. A new window opens.

   ![The Talents and skills window of a character](images/en/players-10-character-skills.png)

3. At the top you see the character's **Experience points** and **Free points** (experience points minus the cost of the skills bought).
4. **Talents**: the list starts with the **baseline talent** the character gets from its character type, marked **(Baseline)**. It has no **Remove** button and does not count against the limit.
   - Above the list, "Talents: 2 of 4" tells you how many talents the character picked and how many it can have. The limit comes from the character type (see [How the talent limit works](Management-Species-and-Character-Types#how-the-talent-limit-works)). With no limit it reads "Talents: 2 (no limit)". Skills with **Gives Extra Talent**, bought or baseline, raise the limit, and a line such as "Includes 1 extra talent from skills" says by how much.
   - To add one, choose a talent in the box under the list and click **Add talent**. The box offers every talent that is not archived. Talents whose prerequisites the character does not meet are written **in red**; you can still add them (see [Names in red](#names-in-red)).
   - **Remove** takes a talent away, but only if no skill was bought through it and no other talent of the character needs it.
   - If the character has more talents than its limit (for example after its limit was lowered), a warning says so, and no new talent can be picked until you remove some.
   - If the character type now gives a different baseline talent, or the species different baseline skills, a line such as "Character type now gives: Pilot" or "Species now gives: Logical thinking, Strength ×2" appears at the top. Click **Update baseline talents and skills** to take the new ones, then **Save** to store them.
5. **Baseline skills**: under **Skills**, "Baseline skills from Vulcan" lists the skills the character gets for free from its species, marked **(Baseline)** and with how many times it gets them. They have no **Remove** button. They count as owned for the prerequisites of other skills (see [How baseline skills work](Management-Species-and-Character-Types#how-baseline-skills-work)).
6. **Buy skills**: the box under the bought skills lists the skills you can buy, with the talent and the cost. Choose one and click **Buy skill**. Skills whose prerequisites the character does not meet are written **in red**; you can still buy them (see [Names in red](#names-in-red)). A baseline skill is offered only if it can be bought more than once.
7. For each skill you can change:
   - **Bought through**: the talent the skill was bought through.
   - **Purchases**: how many times it was bought, only for skills that can be bought more than once.
   - **Specifics**: a short note, for example which language for a "Language" skill.
   - **Remove**: takes the skill away.
8. Click **Save** in this window. **Retry** reloads the saved values. **Close** closes the window.

The window checks the rules for you: there must be enough free points, the prerequisites must be met, and a skill needed by another skill cannot be removed. If the cost of a skill goes up later, the free points can drop below zero; the window then shows a warning and no more skills can be bought until you fix it.

### Names in red

In the two boxes that add a talent or buy a skill, a name in red, followed by **(requirements not met)**, means that the character does not meet its prerequisites yet.

![The skills on offer, with Hacking II and Hacking III in red](images/en/players-16-skills-in-red.png)

You can still choose a name in red and add it. The prerequisites must be met only when you click **Save**, so you can add talents and skills in any order:

- **If you add what is missing before saving**, the red and the text **(requirements not met)** go away at once. For example, "Hacking II" needs "Hacking I": as soon as you buy "Hacking I", "Hacking II" goes back to normal, even before you save. You can then save both together.
- **If something is still missing when you click Save**, nothing is saved. The window puts a red border around the talents or skills in the way, and lists under the error what each of them still needs. Add what is missing, or remove them, and click **Save** again.

![A refused save: Hacking II has a red border, and the message says it needs Hacking I](images/en/players-17-requirements-not-met.png)

## Character stats

Click **Character stats…** under the player list to see every stat.

![The Character stats window](images/en/players-11-stats.png)

- Select a stat, type a **New name** and click **Rename**. Every character keeps its value.
- **Archive** hides a stat from the character dialog and from the cards. Characters keep their values. Tick **Show archived** and click **Unarchive** to bring it back.
- New stats are added from the character dialog, as explained above.

## Personal files

Select a character and click **Personal files…** under the player list to read the folders and files it keeps in its [Storage](Glossary#storage) on each network. See [Personal files](Management-Personal-Files).

## Make a player inactive

When a player leaves the game:

1. Select the player and click **Make inactive**.
2. Confirm.

   ![Confirming that a player becomes inactive](images/en/players-5-deactivate-confirm.png)

Their active characters become **Retired**. Only an inactive player can be archived, and only a retired or dead character can be archived.

## Find characters

- Type part of a name or a number in the character search box and click **Search**. The list shows the characters of every player, with the player's name.

  ![Search results](images/en/players-13-character-search.png)

- Or type (or scan) a QR identifier and click **Find by QR**.
- Click **Back to the player's characters** to leave the search.

## New QR identifier

If a character card is lost or copied, give the character a new QR code:

1. Select the character and click **New QR identifier**.
2. Confirm.

   ![Confirming a new QR identifier](images/en/players-12-new-qr-confirm.png)

The old code stops working at once, so print the card again.

## Remove sign-in credentials

A player can create a [username and password](Web-Sign-In-Credentials) for a character, to sign in to the web app without a card. Remove them when they were stolen, or when the character must not use them any more. Only administrators can do this; readers see the username.

1. If the access card was stolen too, first [print a new access card](Management-Events#print-network-access-cards): whoever holds a valid card can create a username and password with it.
2. Select the character and click **Remove credentials**. For an archived character, tick **Show archived** first.
3. Confirm.

   ![Confirming the removal of the credentials](images/en/players-18-remove-credentials-confirm.png)

The username and password stop working at once, and anyone signed in with them is signed out. The player can create new ones with a valid access card.

If the list shows no username, click **Remove credentials** anyway: the player may have created one after the list was loaded. **This character has no sign-in credentials.** means there is nothing to remove.

## Print character cards

1. Select one or more characters in the list. Hold **Ctrl** to pick several, or **Shift** to pick a range.
2. Click **Preview cards** to open the PDF, or **Export cards…** to save it.

Each A4 page holds four cards. The front has the names, the QR code, gender, species and character type. The back has experience and free points, card flags, stats and skills grouped by talent; the species' baseline skills come first, under the species name.

![Sample character cards](images/en/players-14-card-sample.png)

To change how the cards look, see [Card templates](Management-Card-Templates). To print the cards of everyone registered for an event, use the [Events](Management-Events) screen.
