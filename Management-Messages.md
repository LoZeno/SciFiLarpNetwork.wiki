🇮🇹 [Versione italiana](Gestione-Messaggi) · [Back to the overview](Management-App)

# Messages

Characters send each other **in-game messages**, from one of their [inboxes](Glossary#inbox) to the inboxes of others. On this screen the organisers can read every message, and send messages in the name of any character: for example a mysterious tip from a non-player character, or a mission order.

Messages need characters with inboxes as sender and recipients, so create the [players and characters](Management-Players-and-Characters) and their [inboxes](Management-Players-and-Characters#inboxes) first. Open the screen with **Messages** in the navigation list.

![The Messages screen](images/en/messages-1-list.png)

## How inboxes are shown

The app shows an inbox as the character's running number, name and [inbox address](Glossary#inbox-address), for example `2 - Vex Tarn [#vex-tarn@core-worlds]`. Archived characters are marked **(Archived)**.

## Who receives a message

Whether a message reaches a recipient is decided once, when it is sent. A recipient gets the message only when:

- its inbox is open;
- its character is not archived; and
- the sender's character and the recipient's character have at least one network in common. The default network counts, and so does a disabled network.

A recipient that is not reached is kept on the message, marked **Not delivered**. The other recipients still get the message. An inbox that is opened later never receives earlier messages.

## The controls

| Control | What it does |
| --- | --- |
| Search box and **Search** | Finds a character by name or number, to see only the messages they received. |
| Character box (after a search) | Choose the character whose incoming messages you want to see. |
| **Inbox** | For the chosen character: **All inboxes**, or one inbox to see only its incoming messages. Closed inboxes are marked **(closed)**. |
| **Only undelivered** | Shows only messages that did not reach every recipient. Works with or without a chosen character. |
| **All messages** | Shows the messages of every character again. |
| Message list | 50 messages per page, newest first, each with time, sender, title, number of recipients and, when some were not reached, how many. Click one to read it. |
| **Previous** / **Next** | Moves between pages. |
| **New** | Writes a new message. |
| **Reply** | Answers the selected message. |
| **Media library** | Opens the [Media library](Management-Media-Library), the pictures and videos that messages can show. |
| **Message** (right side) | The selected message: title, sender, time, the administrator who sent it (or **Sent by the player**), the recipients, the **Encryption level** when a player [encrypted it](Web-Messages#encrypt-a-message), the text and any **Attachments**. A recipient that was not reached shows its address followed by **Not delivered**. |
| **Open original** | Shown when the message is a reply: opens the message it answers. |

The list updates by itself when someone sends a new message. If the connection is lost, a note says so while the app reconnects.

## Read the messages of one character

1. Type part of the character's name or number in the search box and click **Search**.
2. Choose the character in the box that appears. The list now shows only the messages that character received.
3. To see one inbox only, choose it in **Inbox**. Choose **All inboxes** to see them all again.

   ![Only the messages received by one inbox of a character](images/en/messages-2-filtered.png)

4. Click **All messages** to go back to every message.

## Find messages that were not delivered

Tick **Only undelivered**. The list shows only messages with at least one recipient marked **Not delivered**. Use it to notice, for example, an inbox that should be opened, or characters who need a network in common.

![Only the messages that did not reach every recipient](images/en/messages-5-undelivered.png)

Untick it to see every message again.

## Send a new message

1. Click **New**. The New message dialog opens.

   ![The New message dialog](images/en/messages-3a-new-top.png)

2. Under **Find a character**, type part of a name or number and click **Search**.
3. Click a character in the results. When the character has more than one inbox, choose one in **Inbox**; with a single inbox it is chosen for you. A character without inboxes cannot send or receive messages.
4. Then click:
   - **Set as sender** to send from that inbox. The sender's inbox must be open; or
   - **Add recipient** to add that inbox to the recipients.
5. Repeat the search for every recipient. A message can have up to 200 recipients. To take one away, select it in **Recipients** and click **Remove recipient**.
6. Check the recipients. A recipient that the message would not reach shows why under its name: **Not delivered: archived character**, **closed inbox** or **no network in common**. You can still send: the other recipients get the message.
7. Type the **Title**.
8. Type the **Text**. You can format it with the buttons above the text box and add pictures (see [Writing formatted text](Management-News#writing-formatted-text)). The **Preview** on the right shows the message as players will see it.
9. Click **Save** to send the message.

If you started from a list filtered on one inbox, or on a character with a single inbox, that inbox is already a recipient.

If something is wrong, the dialog shows the error and stays open. Saving again never sends the same message twice.

## Reply to a message

1. Select the message in the list.
2. Click **Reply**. The dialog is already filled in:
   - the sender is the inbox you are viewing, or else an inbox that received the message (only if it is open);
   - the recipient is the inbox that sent the original;
   - the title starts with `Re: `.

   ![The Reply to message dialog](images/en/messages-4-reply.png)

3. Change anything you need, type the text and click **Save**.

## Messages sent by players

Players send messages too, from the **Messages** screen of the [web app](Web-Messages). They appear in the same list. Instead of an administrator, the details say **Sent by the player**.

A player can attach up to 5 files from their [Storage](Web-Storage). The message keeps a copy of each file as it was when the message was sent, so editing or removing the file later changes nothing. Under the text, **Attachments** shows each copy with its title and its text, pictures and videos included. Attachments are read-only: administrators cannot attach files.

A picture or video that a message or an attachment shows can never be removed from the [Media library](Management-Media-Library).

Messages cannot be edited or deleted after they are sent.
