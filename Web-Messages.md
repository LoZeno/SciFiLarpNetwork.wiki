🇮🇹 [Versione italiana](Web-Messaggi) · [Back to the overview](Web-App)

# Messages

![Reading a message and sending a reply](images/en/messages-happy-path.webp)

The mailbox of a signed-in character: the messages that arrive in its [inbox](Glossary#inbox) on this network, and the ones it sends from there. Open it with the **Messages** button on the [character home](Web-Character-Home), which also shows how many messages are unread, or from [**Navigation**](Web-App#move-around). On every page, a [notice](Web-App#the-notice-of-new-messages-and-news) at the top tells when a message arrives.

Set up first: an open [inbox](Management-Players-and-Characters#inboxes) for the character on this network. Without one, the **Messages** button is missing. To choose recipients from a list, add them to [Contacts](Web-Contacts). To send files, put them in the [Storage](Web-Storage).

![The inbox of a character](images/en/messages-1-inbox.png)

## The controls

| Control | What it does |
| --- | --- |
| **Inbox** | Shows the messages that arrived, newest first. While some are unread, it says how many, for example **Inbox · 2 unread**. |
| **Sent** | Shows the messages sent from this inbox, newest first |
| The messages | The title, who sent it (**From:**) or whom it went to (**To:**), and the date and time. **Unread** marks a message that was not opened yet. A lock marks an encrypted one, with its [level](Glossary#encryption-level). Click a message to open it. |
| **Previous page** / **Next page** | Each page shows 20 messages. The buttons appear when there are more, with **Page 1 of 3** between them. |
| **Write message** | Opens a new message. When a message is waiting unsent, the button says **Continue your message** and opens it again. |

## Read a message

1. Click a message in the list. It opens in front of the list, which gets darker.
2. Read who sent it (**From:**), when (**Sent:**), the text and any **Attachments** below it.
3. Click **Close**, click beside the panel, or press Escape to go back to the list.

![A received message with an attachment](images/en/messages-2-message.png)

Opening a received message marks it read: the **Unread** mark goes away, and the counts on **Inbox** and on the Home button go down.

| Button | What it does |
| --- | --- |
| **Reply** | Writes an answer to the sender: see [Reply to a message](#reply-to-a-message). Only on received messages. |
| **Add to contacts** | Adds the sender to your contacts: see [Add the sender to your contacts](#add-the-sender-to-your-contacts). Only on received messages. |
| **Save to Storage** | Copies the message to your Storage: see [Save a message or a file to the Storage](#save-a-message-or-a-file-to-the-storage) |
| **Hide** | Takes the message out of this list: see [Hide a message](#hide-a-message) |
| **Close** | Goes back to the list |

A received message shows its sender only by the inbox address, never by the character's name. It never shows who else received it. Only your own sent messages list their recipients.

The **Sent** view shows each address as it was written when the message was sent. It does not change if that inbox is renamed later, and it never says whether the message arrived.

![The messages sent from an inbox](images/en/messages-4-sent.png)

Reloading the page keeps the view, the page and the open message.

## Hide a message

1. Open the message, in **Inbox** or in **Sent**.
2. Click **Hide**.
3. Click **Hide** again in the warning, or **Cancel** to keep it.

![The warning before a message is hidden](images/en/messages-7-hide.png)

The list says **The message was hidden.** A hidden message disappears from this list for good and no longer counts as unread. Nobody else's copy changes, and the organisers can still read it in the [Management app](Management-Messages).

## Write a message

1. Click **Write message**. A **New message** opens.
2. Add the **Recipients**:
   - Type an address in **Address 1**, as `#account@network`, for example `#rin@core-planets`.
   - Click **Add recipient** for one more address field.
   - Click **Choose contact** to pick someone from your contacts: see [Pick contacts as recipients](#pick-contacts-as-recipients).
   - Click **Remove recipient** next to a recipient you do not want.
3. Type the **Title**, up to 128 characters.
4. Write the **Text**, up to 10,000 characters. The buttons above it format the text, as in [Contacts](Web-Contacts#format-the-notes). Pictures and videos cannot be added.
5. If you like, [attach files](#attach-files) from your Storage.
6. Click **Send**, or **Encrypt and send** to [encrypt the message](#encrypt-a-message).

![A new message with a contact and an attachment](images/en/messages-3-compose.png)

The app says **Your message was sent.** and the message appears in **Sent**. After a reply, this shows inside the message you answered. A sent message cannot be changed or taken back.

A message can have up to 200 recipients. An inbox that you reach more than once, for example by a contact and by its typed address, gets the message only once.

The app never says whether an address exists or whether the message arrived. It answers the same for every address that is written correctly. This is on purpose: otherwise players could use it to find out which addresses exist.

## Pick contacts as recipients

1. In the message, click **Choose contact**.
2. Type in **Search contacts** to find one faster.
3. Click the contact. It appears among the **Recipients** with its name and address.

A contact added from a received message follows that sender's inbox: the message reaches it even after the inbox was renamed. A contact added by hand goes to its address as written. See [Contacts](Web-Contacts#contacts-that-follow-a-sender).

## Attach files

1. In the message, click **Attach file**. **Choose a file** shows your Storage.
2. Click a folder to open it, then click the file. A file that is already attached cannot be chosen again.
3. To take a file off again, click **Remove attachment** next to it.

A message can carry up to 5 files. Folders cannot be attached.

Until you click **Send**, the message only points to the file, so it goes as it is at that moment. The message then keeps its own copy: editing or removing the file in your Storage afterwards changes nothing in the message. Recipients can read each file and save it to their own Storage.

When a file is encrypted, or is in an encrypted folder, **Send** warns you: hackers could read it more easily in the message. Click **Send anyway**, or **Back to message** to change it.

![The warning about a protected file](images/en/messages-10-protected-file.png)

## Encrypt a message

An encrypted message is harder to hack. The people who get it read it as usual. A character skilled in cybersecurity must help you, on their own device, on the same network.

1. Write the message and click **Encrypt and send**.
2. Show the QR code to your helper, or tell them the **Request code**. They open it on their [Computer](Web-Computer) page. If you have a skill with **Access Cybersecurity**, click **Approve it myself** instead.
3. When they are done, the page says the level of the message, and names the attached files that are more protected than that.
4. Click **Encrypt and send**.

![The level of the message, before it is sent](images/en/messages-11-encrypt-and-send.png)

**Back to message** lets you change the message and keeps the help you got, for 5 minutes. **Close** gives it up. Either way the message stays as you wrote it, and nothing is sent.

You and the people who get the message see a lock with its level. It never changes.

![An encrypted message in the inbox](images/en/messages-12-encrypted.png)

## Reply to a message

1. Open a received message and click **Reply**. A **Reply to message** opens.
2. The sender is already the recipient, and the title is `Re:` followed by the title of the message. You can change both, and add more recipients.
3. Write the **Text** and click **Send**.

While you leave the filled-in recipient as it is, the reply reaches the sender's inbox even if that inbox was renamed meanwhile. If you change the address, the reply goes to the address you typed. There is no reply to all: add the other recipients yourself.

If you already have an unsent message with some text, the app asks **You have an unsent message. Discard it and write the reply?**

- **Discard message** throws the unsent message away and opens the reply.
- **Open my message** goes back to the unsent message instead.

## Keep or discard an unsent message

- **Close** closes the panel and keeps the message. The button in the list then says **Continue your message**. The message also stays while you visit other pages.
- **Discard message** throws the message away.

An unsent message stays only on this device, and only while the character is signed in. It is gone when the character signs out or the session ends, and when the browser page is reloaded. Before a reload, the browser asks first.

## Save a message or a file to the Storage

- **Save to Storage** at the bottom of a message saves its title and text as a new file.
- **Save to Storage** inside an attachment saves only that file.

The app says **A copy was saved at the top of your Storage.** The copy goes to the top of the [Storage](Web-Storage) of this network and keeps the pictures and videos of the original. If a file with the same name is already there, the copy gets a number, such as `Cargo manifest (2)`. Each click makes one more copy.

When the message is encrypted, the app warns you first: the copy is not encrypted. Click **Save anyway** to go on.

![The warning before a copy of an encrypted message](images/en/messages-13-copy-warning.png)

When the Storage is full, the app says **Your Storage is full. Remove something to make room.**

## Add the sender to your contacts

1. Open a received message and click **Add to contacts**.
2. The **Name** is filled in with the sender's inbox name, for example `shadow`, never the character's name. Change it if you like.
3. The **Address** is the sender's. It cannot be changed here.
4. Add **Notes** if you like.
5. Click **Save**.

![Adding the sender of a message to the contacts](images/en/messages-5-add-to-contacts.png)

The app says **The sender was added to your contacts.** The new contact follows the sender's inbox: if that inbox is renamed, the contact shows the new address, and your messages still reach it.

### When the address is already in your contacts

If you added a contact with the same address by hand, saving says **This address is already in your contacts. Link that contact to this sender instead?**

![The offer to link a contact to the sender](images/en/messages-6-link-contact.png)

- **Link to this sender** keeps that contact's name and notes, and makes it follow the sender's inbox. The app says **Your contact now follows this sender.**
- **Cancel** leaves the contact as it is.

## When a message is not sent

The message stays as you wrote it, and the app marks what is wrong. Fix it and click **Send** again.

| What the app says | What to do |
| --- | --- |
| **Write each address as #account@network, without spaces.** The address shows **Check this address.** | Correct the address, or remove it |
| **A chosen contact has changed or no longer exists. Remove it and choose again.** The contact shows **This contact has changed or no longer exists.** | Click **Remove recipient**, then **Choose contact** and pick it again |
| **An attached file no longer exists. Remove it and send again.** The file shows **This file no longer exists.** | Click **Remove attachment** |
| **Choose at least one recipient.** | Add a recipient |
| **Your message was already sent. Send this one too?** | See below |

![A message with an address written wrongly](images/en/messages-9-invalid-address.png)

If the connection drops while you send, click **Send** again. If the first message never arrived, the message goes now, once. If it did arrive, the app asks **Your message was already sent. Send this one too?**

- **Send this one too** sends the message again, as it is now.
- **Discard message** throws it away.

If you closed the panel before the answer came, the list says **Your message was not sent. Press Continue your message to see why.** When the app cannot tell whether the message went out, it says **Your message may not have been sent. Press Continue your message to check.** These notices stay until you open the message again or close them.

## New messages

New messages appear in the list without reloading the page, and the unread counts on **Inbox** and on the Home button follow. If the connection drops, the list loads again when it comes back. An unsent message is kept.

On a phone, the list takes the whole width:

![The inbox on a phone](images/en/messages-8-inbox-phone.png)

## Good to know

- The mailbox belongs to the character's inbox on this network. On another network the same character has another inbox, with other messages.
- If the organisers close the inbox while the character is signed in, the page says **This character has no inbox on this network.**
- The organisers can read every message, attachments included, in the Management app: see [Messages sent by players](Management-Messages#messages-sent-by-players).
