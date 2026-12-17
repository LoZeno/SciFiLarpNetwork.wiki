🇮🇹 [Versione italiana](Gestione-Eventi) · [Back to the overview](Management-App)

# Events

An **event** is one LARP gathering, for example a weekend. Each event has **days**, and characters are **registered** for the days they play. At the end of the event you **close** it and the characters get their **experience points**.

Before you create events, create the [players and characters](Management-Players-and-Characters). Open the screen with **Events** in the navigation list.

![The Events screen](images/en/events-1-list.png)

## The controls

The screen has three columns, with the card buttons in a row underneath.

### Events (left)

| Control | What it does |
| --- | --- |
| **Show archived** | Also shows archived events. |
| Event list | 50 events per page, newest first, each with number, dates and status (**Open** or **Closed**). |
| **Previous** / **Next** | Moves between pages. |
| **New** | Creates an event. |
| **Edit** | Changes the selected event. |
| **Close** / **Reopen** | Closes the event and gives experience, or opens it again. |
| **Archive** / **Unarchive** | Hides a closed event, or brings it back. |

### Days (middle)

| Control | What it does |
| --- | --- |
| Day list | **All days** first, then each day with how many characters are registered and its experience points. Click a day to see who is registered for it. |
| **Add day** | Adds a day to the event. |
| **Edit day** | Changes the selected day. |
| **Remove day** | Removes the selected day. Only a day with nobody registered can be removed. |

### Participants (right)

| Control | What it does |
| --- | --- |
| Participant list | The characters registered for the selected day (or for any day, with **All days**), with player, registered days and experience given at this event. |
| **Experience given at this event** | The history of experience given to the selected character at this event. |
| **Register character** | Registers a character for one or more days. |
| **Unregister character** | Removes the selected character from the selected day, or from every day when **All days** is selected. |
| **Change experience** | Adds or removes experience points for the selected character. |

### Card buttons (bottom)

| Control | What it does |
| --- | --- |
| **Preview cards** / **Export cards…** | Opens or saves the character cards of everyone in the participant list. Each card shows the first and last day the character is registered for. |
| **Preview access cards** | Opens the [network access cards](#print-network-access-cards) of everyone in the participant list, with the sample code `XXXX-XXXX-XXXX`. Nothing changes. |
| **Print access cards…** | Administrators only. Prints network access cards with new access codes for the characters you choose. |

When an event is **closed**, a note at the top explains that it cannot change, and the change buttons are switched off.

## Create an event

1. Click **New** under the event list.
2. Type the **Name** and, if you want, a **Description**.
3. **Base event experience points** is optional: the points every participant gets when the event closes.

   ![The New event dialog](images/en/events-2-new-event.png)

4. Click **Save**.

To change an event, select it and click **Edit**.

![The Edit event dialog](images/en/events-3-edit-event.png)

## Add the days

1. Select the event.
2. Click **Add day**.
3. Choose the **Date**. **Experience points for this day** is optional: the points a character gets for each day they attended.

   ![The Add day dialog](images/en/events-4-add-day.png)

4. Click **Save**. Repeat for each day.

To change a day, select it and click **Edit day**.

![The Edit day dialog](images/en/events-5-edit-day.png)

## Register characters

1. Select the event.
2. Click **Register character**.
3. Type part of the character's name or number and click **Search**. Click the character in the results.
4. Tick the days the character will play. **Select all days** ticks them all. Days the character is already registered for are listed and cannot be ticked again.

   ![The Register character dialog](images/en/events-6-register.png)

5. Click **Save**.

## Change experience by hand

1. Select the character in the participant list.
2. Click **Change experience**.
3. Type a whole number: positive to add points, negative to remove them.

   ![The Change experience dialog](images/en/events-7-experience.png)

4. Click **Save**. The change appears under **Experience given at this event**.

Make these changes **before** closing the event.

## Close the event

At the end of the event:

1. Select the event and click **Close**. The Close event window opens.

   ![The Close event window](images/en/events-8-close-event.png)

2. The grid has one row per character, a **Base** column and one column per day. Each ticked box is experience the character will get. Boxes start ticked, except for retired, dead or archived characters.
3. Untick the experience a character should not get, for example a day they missed. The two buttons at the top tick or clear a whole column type at once.
4. Click **Close** and confirm. **The choice is final**: experience cannot be changed after closing.

If you reopen the event later, experience already given is marked **given** and is not given twice.

## Print the participant cards

1. Select the event, then **All days** or one day.
2. Click **Preview cards** or **Export cards…**.

To print items, substances and datapads for the event, use [Event printing](Management-Event-Printing).

## Print network access cards

A **network access card** is an in-game identity card. A character uses it to sign in to its networks: its **access code** is printed as a QR code and as text. Each event needs new cards: a code works only on the days of its event, so a card from an earlier event is useless.

![A network access card](images/en/events-10-access-card.png)

The front shows the QR code, the event, the character's number, title and name, and the first and last day the character is registered for. The back shows the access code as text, so nobody can read it while the player holds the QR code up to a camera. A preview shows `XXXX-XXXX-XXXX` instead of a real code.

Each A4 page holds four cards, with the front on the left and the back on the right. Cut each row out whole and fold it in the middle.

To print them (administrators only):

1. Select the event, then **All days** or one day.
2. Click **Print access cards…**. The window lists the characters of the participant list, all ticked.

   ![The Print access cards window](images/en/events-9-access-cards.png)

3. Untick the characters who do not need a card. **Select or clear all characters** ticks or clears them all.
4. Click **Print** and choose where to save the PDF. Then the app makes the new codes and saves the cards. The status line says **Access cards saved.**

**Printing makes new codes.** The access cards already printed for those characters at this event stop working at once. That is how you replace a lost or stolen card: print a new card for that character only. If you cancel the save window, nothing changes.

**If a card was stolen, a new card is not enough.** The thief may have used it to create a [username and password](Web-Sign-In-Credentials#if-a-card-or-a-password-is-stolen), and those keep working. After printing the new card, also click [Remove credentials](Management-Players-and-Characters#remove-sign-in-credentials) for the character.

Nobody can read an access code again after it is printed, not even an administrator. Keep the PDF safe until the cards are handed out.

Access cards can be printed for open, closed and archived events. To change how the cards look, see [Card templates](Management-Card-Templates).
