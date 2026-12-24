🇮🇹 [Versione italiana](Gestione-Datapad) · [Back to the overview](Management-App)

# Datapads

A **datapad** is an in-game tablet or terminal that holds **files**, organised in **folders**. Players open it by scanning the QR code of its card, or by typing its **access code**. Folders and files can be protected so that players must **hack** them.

Like [items](Management-Items), each datapad is printed as **cards**, and each card is a **copy** with its own QR code. This page explains what is different; see the Items page for printing, reprinting and deactivating copies.

Open the screen with **Datapads** in the navigation list.

![The Datapads screen](images/en/datapads-1-list.png)

## The controls

### Datapads (left)

| Control | What it does |
| --- | --- |
| **Media library** | Opens the [Media library](Management-Media-Library), the pictures and videos that files can show. |
| Search box and **Search** | Finds datapads by text in their name, description, folder names, and file titles and texts. |
| **Show archived** | Also shows archived datapads. |
| Datapad list | 50 datapads per page, by name, each with its access code. Hold **Ctrl** or **Shift** to select several for printing. |
| **Previous** / **Next** | Moves between pages. |
| **New datapad** / **Edit** | Creates a datapad or changes the selected one. |
| **Archive** / **Unarchive** | Hides a datapad that is no longer used, or brings it back. An archived datapad cannot be printed. |
| **Copies of each datapad**, **Preview cards**, **Print cards** | Print the cards of the selected datapads, as for [items](Management-Items#print-item-cards). |

### Details (right)

| Control | What it does |
| --- | --- |
| Name, **Access code**, **Hacking difficulty**, **Description** | The selected datapad. |
| **Folders and files** | The content of the datapad as a tree. Click the arrow next to a folder to open or close it. |
| **Order** | Sorts the tree **By name** or **By creation**. Folders always come before files. |
| **Add folder** / **Add file** | Adds a folder or a file. It goes into the selected folder, or into the folder of the selected file. |
| **Edit or move** | Changes the selected folder or file, or moves it to another folder. |
| **Remove** | Removes the selected folder or file. |
| **Selected item** | The selected folder or file: its encryption level and, for a file, its text as players will see it. |
| **Prints** and **Copies** | The printed copies, as for [items](Management-Items#deactivate-a-copy). |

![A file selected in the tree](images/en/datapads-2-file-selected.png)

## Create a datapad

1. Click **New datapad**.
2. Type the **Name** (up to 64 characters, unique) and, if you want, a **Description**. The description is printed on the back of the card.
3. **Access code**: the code players type to open the datapad without scanning it, 6 to 16 letters and numbers. Leave it empty to get a random one.
4. **Hacking difficulty**: 0 if the datapad is not protected; otherwise how hard it is to hack.

   ![The New datapad dialog](images/en/datapads-3-new.png)

5. Click **Save**.

To change a datapad, select it and click **Edit**. If you change the access code, cards already printed show the old code until you reprint them.

![The Edit datapad dialog](images/en/datapads-4-edit.png)

## Add folders and files

1. Select the datapad. To add inside a folder, select that folder in the tree.
2. Click **Add folder**, type the **Folder name**, check the **Folder** it goes into (or **(Top of the datapad)**), and choose the **Encryption level**. Click **Save**.

   ![The Add folder dialog](images/en/datapads-5-add-folder.png)

3. Click **Add file**. Type the **Title**, check the **Folder**, choose the **Encryption level**, and type the **Text**. The text editor is the same as for news: see [Writing formatted text](Management-News#writing-formatted-text). The **Preview** shows the file as players will see it.

   ![The Add file dialog](images/en/datapads-6-add-file.png)

4. Click **Save**.

Rules:

- In the same folder, two folders or files cannot have the same name.
- A datapad can hold up to 200 folders and files in total.
- A file text can be up to 20,000 characters, with up to 10 pictures and videos.

## Encryption levels and hacking

The datapad's **Hacking difficulty** and the **Encryption level** of each folder and file decide what players must hack:

- The datapad itself is protected by its hacking difficulty (0 = not protected).
- A folder or file needs **its own hack** only when its level is **higher** than the level of what contains it. The tree marks it with **[own hack]**.
- A folder or file with the same or a lower level opens together with what contains it.

For example, in a datapad with hacking difficulty 3, a folder with level 5 needs its own hack, while a file with level 2 opens with the datapad. Moving a folder or file can change this, and the tree shows the result at once.

## Change, move or remove

1. Select the folder or file in the tree and click **Edit or move**.

   ![The Edit file dialog](images/en/datapads-7-edit-file.png)

2. Change what you need. To move it, choose another **Folder**. A folder cannot be moved into itself or into a folder inside it.
3. Click **Save**.

To remove a folder or file, select it, click **Remove** and confirm. A folder can only be removed when it is empty.

![Confirming the removal of a file](images/en/datapads-8-remove-confirm.png)

## Print datapad cards

Printing works as for [items](Management-Items#print-item-cards). The front of the card shows "Datapad", the name, the QR code and the access code; the back shows the description. Folders, files and levels are not printed.

![A sample datapad card](images/en/datapads-9-card-sample.png)

Printed copies always show the datapad's current files, so you can change the files after printing. To print everything for an event at once, use [Event printing](Management-Event-Printing).

## Take a datapad out of play

Deactivating a card stops only that card's QR code, and closes the datapad for players who opened it by scanning that card. The datapad still opens in the web app with its [access code](Web-Datapads#type-the-access-code), which is printed on every card, and with the QR code of every other active card. The confirmation says so.

To stop a datapad completely:

1. Click **Edit** and change the **Access code**. Players who opened the datapad with the old code cannot open its files any more.
2. [Deactivate](Management-Items#deactivate-a-copy) all its copies.

Archiving a datapad does not stop it: it only stops printing new cards. Copies that players saved in their Storage stay theirs.
