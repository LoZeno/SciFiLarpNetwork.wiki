🇮🇹 [Versione italiana](Gestione-File-personali) · [Back to the overview](Management-App)

# Personal files

The **Personal files** screen shows the [Storages](Glossary#storage) of a character: the folders and files they keep on each network, as the character sees them in the [web app](Web-Storage). The screen only reads. Characters change their own files in the web app.

Administrators and readers can both open it. It is in the navigation list, after **Messages**.

Before you start, you need:

- the character, in [Players and Characters](Management-Players-and-Characters);
- the [Networks](Management-Networks) the character has.

![The personal files of a character, with a file selected](images/en/personal-files-1-file.png)

## The controls

| Control | What it does |
| --- | --- |
| **Search by name, number or Storage label** | Finds characters by name, by character number, or by a Storage label such as `#3f2c…@crew`. Click **Search** or press Enter. |
| **Show archived** | Also finds archived characters, marked **(Archived)**. Their files can still be read. Ticking or clearing it repeats the last search. |
| **Character** | Chooses one of the characters found. When the search finds only one, it is chosen at once. |
| **Storage** | Chooses which Storage to show. There is one for each network the character has, sorted by network name, each with its label (see [Storage labels](#storage-labels)). A Storage marked **(closed)** belongs to a network the character no longer has (see [Closed Storages](#closed-storages)). When the character has only one Storage, it is chosen at once and the list is switched off. |
| **Order** | Sorts the tree **By name**, A to Z, or **By creation**, oldest first. Folders always come before files. |
| **Folders and files** | The tree of the chosen Storage. Click the arrow next to a folder to open or close it. Click a folder or a file to see it on the right. |
| **Selected item** | The name of the folder or file, when it was created, when it last changed, and its [encryption level](Glossary#encryption-level). When it was encrypted, its **Encryption history**. For a file, its text, with its pictures and videos. |
| **Reload** | Loads the Storages again, to see the latest changes of the character. The chosen Storage, the open folders and the selected item stay. |

## See the files of a character

1. Click **Personal files** in the navigation list.
2. Type the character's name, number or Storage label, and click **Search**. For an archived character, tick **Show archived** too.
3. If more than one character is found, choose one in **Character**.
4. Choose a **Storage**.
5. Open the folders and click a file to read it.

If nothing matches, the screen shows **No results found.** If more than 50 characters match, only the first 50 are listed, and the screen says to type more of the name, or the number. A Storage the character never used shows **This Storage has no folders or files.** A character with no networks shows **This character has no Storage.**

A file or folder shows **Last changed** when it was added, edited or renamed. Moving it to another folder does not change it.

## Storage labels

Each Storage the character has used shows its label, for example `Crew · #3f2c9a10-…@crew`: the Storage's identifier, then `@` and the network code. It is the same label a hacker sees for an account with no open inbox, so you can tell whose Storage a player means.

To find the character from a label, type it in the search. The search also accepts the identifier alone, with or without `#`, and ignores upper and lower case in the network code. A label with the code of another network finds nothing.

A Storage nobody has used yet has no identifier, so it shows **Not used yet** instead. Opening it here does not give it one.

The character search in [Players and Characters](Management-Players-and-Characters) finds characters by label too.

## Closed Storages

When a character loses a network, they keep their Storage there, but cannot open it in the web app. The screen still lists it, marked **(closed)**, so you can read what it holds. The Storage opens again, unchanged, when the character gets the network back.

A network the character no longer has is listed only if its Storage holds something.

![The Storage list, with a closed Storage and one not used yet](images/en/personal-files-2-closed-storage.png)

## Encryption levels

The screen shows every folder and file, whatever its level. A folder or file with a level other than 0 shows it in the tree, for example "Contacts (level 2)". A [gate](Glossary#gate) is also marked **[own hack]**, and the **Selected item** pane says why it needs its own hack.

Players encrypt their files with the help of a character skilled in cybersecurity: see [Storage](Web-Storage#encrypt-a-file-or-a-folder). The **Encryption history** lists every encryption of the selected item, newest first: the level, who helped, and when. You cannot change a level here.

## Good to know

- The screen shows the Storage as it was when it loaded. Click **Reload** to see later changes.
- If a file was removed after the tree loaded, clicking it shows **The requested information could not be found.** Click **Reload**.
- If the network fails while loading, an error appears. Click **Reload** to try again.
- Times are shown in your computer's time zone.
