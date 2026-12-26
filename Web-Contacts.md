🇮🇹 [Versione italiana](Web-Contatti) · [Back to the overview](Web-App)

# Contacts

![Adding a contact](images/en/contacts-happy-path.webp)

The address book of a signed-in character: the [inbox addresses](Glossary#inbox-address) of other people, each with a name and notes. Open it with the **Contacts** button on the [character home](Web-Character-Home), or from [**Navigation**](Web-App#move-around).

Set up first: an open [inbox](Management-Players-and-Characters#inboxes) for the character on this network. Without one, the **Contacts** button is missing.

![The contacts of a character](images/en/contacts-1-list.png)

## What the page shows

| Part | What it is |
| --- | --- |
| **Search contacts** | Shows only the contacts with the typed text in their name, address or notes |
| The contacts | The name, the address and the first line of the notes of each contact. Click one to open it. A long list scrolls. |
| **Add contact** | Opens the form for a new contact. It is always in view, below the list. |

## Add a contact

1. Click **Add contact**.
2. Type a **Name**. It can be any name, such as an alias, up to 64 characters.
3. Type the **Address** as `#account@network`, for example `#rin@core-planets`.
4. Add **Notes** if you like, up to 2,000 characters.
5. Click **Save**.

![Adding a contact with notes](images/en/contacts-2-form.png)

The app does not check that the address belongs to somebody. This is on purpose: otherwise players could use it to find out which addresses exist. Check the spelling yourself.

## Format the notes

Select some text, then click a button above the **Notes**, or click a button and type. Click the same button again to take the formatting away. Bold and italic can go together: making part of an italic phrase bold keeps it italic too.

| Button | What it does |
| --- | --- |
| **Bold** | Makes the text **bold**: `**text**` |
| **Italic** | Makes the text *italic*: `*text*` |
| **Heading** | Turns the line into a heading: `## Heading` |
| **Bulleted list** | Starts a list with dots: `- item` |
| **Numbered list** | Starts a numbered list: `1. item` |

The **Preview** shows the result as you type. On a phone, use the **Write** and **Preview** tabs to go from one to the other.

![The form on a phone, with its tabs](images/en/contacts-7-form-phone.png)

Pictures and videos cannot be added to the notes.

## Open, change or remove a contact

Click a contact in the list to see its address and all its notes. It opens in front of the list, which gets darker.

![The details of a contact](images/en/contacts-3-details.png)

- To change it, click **Edit contact**, then **Save**. The panel grows into the form.
- To remove it, click **Remove contact**, then **Remove contact** again in the warning. A removed contact cannot be brought back.
- To go back to the list, click **Close**, or click beside the panel, or press Escape.

![The warning before a contact is removed](images/en/contacts-4-remove.png)

On a phone, a contact takes the whole width:

![The details of a contact on a phone](images/en/contacts-6-details-phone.png)

## Leave without losing your text

If you leave the form before saving, the app asks **Save your changes before you leave?**

![The question about text that is not saved](images/en/contacts-5-unsaved.png)

- **Save** saves the contact, then goes on.
- **Don't save** throws the text away and goes on.
- **Stay** goes back to the form, with your text.

The form's own **Cancel** button does not ask.

## Contacts that follow a sender

You can also add the sender of a received message with **Add to contacts** in [Messages](Web-Messages#add-the-sender-to-your-contacts). The address is filled in, and the name is the sender's inbox name, which you can change.

A contact added this way follows the sender's inbox. If that inbox is renamed, the contact shows the new address, and your messages still reach it. Changing the contact's name or notes keeps this. Changing its **Address** stops it: the contact then becomes one added by hand, and goes to the address as written.

If you already added the sender's address by hand, **Add to contacts** offers **Link to this sender** instead. That contact keeps its name and notes, and follows the inbox from then on.

## Write to a contact

In a new message in [Messages](Web-Messages#pick-contacts-as-recipients), click **Choose contact** and click a contact to make it a recipient. A contact that follows a sender reaches that inbox under its current name. A contact added by hand goes to its address as written.

If a chosen contact that follows a sender is removed, or its address is changed, before the message is sent, the message is not sent: remove the contact from the recipients and choose it again.

## Good to know

- The contacts belong to the character's inbox on this network. On another network the same character has other contacts.
- Each inbox can have up to 200 contacts, and the same address only once.
- If the character is signed in on two devices and both change the same contact, the second one sees **This was changed on another device.** Copy your text, click **Reload**, and make the change again.
- If the connection drops while you save, click **Save** again. The contact is not added twice.
