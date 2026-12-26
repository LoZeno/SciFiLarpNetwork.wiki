🇮🇹 [Versione italiana](Web-Archivio) · [Back to the overview](Web-App)

# Storage

![Adding a file](images/en/storage-happy-path.webp)

The personal files of a signed-in character: notes and copies kept in folders. Open it with the **Storage** button on the [character home](Web-Character-Home), or from [**Navigation**](Web-App#move-around).

Every character has a [Storage](Glossary#storage) on each network it has, with no setup. A character signed in to a network sees only that network's Storage.

![The Storage of a character](images/en/storage-1-tree.png)

## What the page shows

| Part | What it is |
| --- | --- |
| **By name** / **By creation** / **By last change** | Sorts the tree by name, A to Z, by creation date, oldest first, or by last change, newest first. Folders always come before files. |
| Date on each row | When the folder or file was created, while the tree is sorted by creation. Otherwise, when it last changed. Adding, editing and renaming are changes. Moving is not. |
| The tree | The folders and files. Click a folder to open or close it. Click a file to read it. |
| **⋯** next to a folder | Opens what you can do with the folder: rename, move, encrypt or remove it. |
| Lock with **Encrypted, level 2** | The folder or file is encrypted, and at which [level](Glossary#encryption-level) |
| **New file** / **New folder** | Opens the form for a new file or folder. |

## Add a file or a folder

1. Click **New file** or **New folder**.
2. Choose the **Folder** it goes into. **Storage (top)** is the top of the tree.
3. Type the **Title** of the file, or the **Folder name**, up to 128 characters.
4. For a file, write the **Text**, up to 20,000 characters. The buttons above it format the text, as in [Contacts](Web-Contacts#format-the-notes).
5. Click **Save**.

![A new file](images/en/storage-3-new-file.png)

Two items in the same folder cannot have the same name. Pictures and videos cannot be added by players.

## Read, change, move or remove a file

Click a file to read it. Pictures and videos in it are shown.

![A file with a picture](images/en/storage-2-file.png)

- To change it, click **Edit file**, then **Save**. Pictures and videos already in a copied file can stay or go, but no new ones can be added.
- To put it in another folder, click **Move file**, choose the **Folder**, then click **Move**.
- To protect it from hackers, click **Encrypt**: see [Encrypt a file or a folder](#encrypt-a-file-or-a-folder).
- To remove it, click **Remove file**, then **Remove file** again in the warning.
- To go back to the tree, click **Close**.

![Moving a file](images/en/storage-5-move.png)

![The warning before a file is removed](images/en/storage-6-remove.png)

## Rename, move or remove a folder

Click **⋯** next to the folder.

![What can be done with a folder](images/en/storage-4-folder.png)

- **Rename folder** changes its name.
- **Move folder** puts it, with everything in it, in another folder. A folder cannot go inside itself.
- **Encrypt** protects it, with everything in it: see [Encrypt a file or a folder](#encrypt-a-file-or-a-folder).
- **Remove folder** removes it. Only an empty folder can be removed: move or remove what it holds first.

On a phone, the tree takes the whole width:

![The Storage on a phone](images/en/storage-8-tree-phone.png)

## Encrypt a file or a folder

An encrypted file or folder is harder to hack. You can always read it yourself. A character skilled in cybersecurity must help you, on their own device, on the same network.

1. Click **Encrypt** on the file, or in what you can do with the folder.
2. Show the QR code to your helper, or tell them the **Request code**. They open it on their [Computer](Web-Computer) page.
3. Wait. When they are done, the page says what the new level does.
4. Click **Confirm encryption**.

![The code to give to a helper](images/en/storage-9-encrypt.png)

![What the new level does](images/en/storage-10-confirm.png)

If you have a skill with **Access Cybersecurity**, click **Approve it myself** instead of looking for a helper.

The level comes from the skills of your helper, and replaces the old one. The page compares what protects the item now with what will protect it, counting the folders above it. When the level would go down or stay the same, it says so, and the button says **Encrypt anyway**.

A code lasts 5 minutes. When it runs out, click **New code**. Closing the panel cancels the code.

![Encrypted items in the tree](images/en/storage-11-locks.png)

A file is also protected by the folders it is in. If you move it to a place that protects it less, the app warns you first. Click **Move anyway** to go on.

![The warning before a file loses protection](images/en/storage-12-move-warning.png)

An encryption cannot be taken off. Only a new one changes the level.

## Copies from messages and datapads

**Save to Storage** on a message in [Messages](Web-Messages#save-a-message-or-a-file-to-the-storage) copies it here: the whole message, or one of its attachments. **Save to Storage** on a file in [Datapads](Web-Datapads#read-a-file-and-save-a-copy) copies that file.

- The copy goes to the top of the tree, outside every folder. You can move it like any file.
- The copy is not encrypted, even when the message was. The app warns you before it saves such a copy.
- It keeps the pictures and videos of the original. You can remove them when you edit the copy, but not add new ones.
- If a file with the same name is already at the top, the copy gets a number, such as `Cargo manifest (2)`.
- Each click makes one more copy.

Files from your Storage can also be [attached to a message](Web-Messages#attach-files). The message keeps its own copy, so later changes to the file do not reach it.

## Good to know

- A Storage holds up to 200 folders and files. When it is full, the app says **Your Storage is full. Remove something to make room.**
- If the character is signed in on two devices and both change the same file, the second one sees **This was changed on another device. Copy your text, then reload.** Copy your text, click **Reload**, and make the change again. For a move or a removal, it says **This was changed on another device. Reload it and try again.**
- If the connection drops while you save, click **Save** again. Nothing is added twice.
- A character that loses a network keeps its Storage there: it opens again, unchanged, when the character gets the network back.
- When game masters change the [default network](Glossary#default-network), a character whose Storage there holds something keeps that network as a group network.

![A change made on another device](images/en/storage-7-changed.png)
