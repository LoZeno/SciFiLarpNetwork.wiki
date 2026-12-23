🇮🇹 [Versione italiana](Gestione-File-personali) · [Back to the overview](Management-App)

# Personal files

The **Personal files** window shows the [Storage](Glossary#storage) of a character: the folders and files it keeps on each network, as the character sees them in the [web app](Web-Storage). The window only reads. Characters change their own files in the web app.

Administrators and readers can both open it.

Before you start, you need:

- the character, in [Players and Characters](Management-Players-and-Characters);
- the [Networks](Management-Networks) the character has.

![The personal files of a character, with a file selected](images/en/personal-files-1-file.png)

## The controls

| Control | What it does |
| --- | --- |
| **Storage** | Chooses which Storage to show. There is one for each network the character has, sorted by network name. A Storage marked **(closed)** belongs to a network the character no longer has (see [Closed Storages](#closed-storages)). When the character has only one Storage, it is chosen at once. |
| **Order** | Sorts the tree **By name**, A to Z, or **By creation**, oldest first. Folders always come before files. |
| **Folders and files** | The tree of the chosen Storage. Click the arrow next to a folder to open or close it. Click a folder or a file to see it on the right. |
| **Selected item** | The name of the folder or file and its [encryption level](Glossary#encryption-level). For a file, its text, with its pictures and videos. |
| **Reload** | Loads the Storage again, to see the latest changes of the character. Open folders stay open. |
| **Close** | Closes the window. |

## See the files of a character

1. In [Players and Characters](Management-Players-and-Characters), select the player, then the character. Select only one character.
2. Click **Personal files…**, next to **Show archived** above the character list.

   ![The Personal files… button next to Show archived, above the character list](images/en/players-2-character-selected.png)

3. Choose a **Storage**.
4. Open the folders and click a file to read it.

A Storage the character never used shows **This Storage has no folders or files.** A character with no networks shows **This character has no Storage.**

## Closed Storages

When a character loses a network, it keeps its Storage there, but cannot open it in the web app. The window still lists it, marked **(closed)**, so you can read what it holds. The Storage opens again, unchanged, when the character gets the network back.

A network the character no longer has is listed only if its Storage holds something.

![A closed Storage](images/en/personal-files-2-closed-storage.png)

## Encryption levels

The window shows every folder and file, whatever its level. A folder or file with a level other than 0 shows it in the tree, for example "Contacts (level 2)". A [gate](Glossary#gate) is also marked **[own hack]**, and the **Selected item** pane says why it needs its own hack.

For now, every folder and file in a Storage is at level 0, so no level and no gate appear yet. Levels in a Storage come with a later update.

## Good to know

- The window shows the Storage as it was when you opened it. Click **Reload** to see later changes.
- If a file was removed after the tree loaded, clicking it shows **The requested information could not be found.** Click **Reload**.
