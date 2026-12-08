🇮🇹 [Versione italiana](Gestione-Specie-e-tipi-di-personaggio) · [Back to the overview](Management-App)

# Species and character types

Every character can have a **species** (for example "Vulcan") and a **character type** (for example "Starship pilot"). You keep both lists here. Each entry can set:

- a **talent limit**: how many talents a character can pick;
- a **baseline talent**: a talent every character of that species or type gets for free.

Create the [Talents and skills](Management-Talents-and-Skills) first if you want to choose baseline talents. Open the screen with **Species and character types** in the navigation list.

![The Species and character types screen](images/en/species-1-lists.png)

## The controls

The screen has two lists side by side: **Species** on the left, **Character types** on the right. Each entry shows its talent limit and its baseline talent.

| Control | What it does |
| --- | --- |
| **Show archived** (above each list) | Also shows archived entries. They are marked **(Archived)**. |
| **New** (under each list) | Creates a species or a character type. |
| **Edit** | Opens the selected entry for changes. |
| **Archive** / **Unarchive** | Hides an entry from new choices, or brings it back. Nothing is ever deleted. |

Readers see both lists but have no buttons.

## Create a species or character type

1. Click **New** under the list.
2. Fill in the fields:

   | Field | What it means |
   | --- | --- |
   | **Name** | 1 to 64 characters. Two species, or two character types, cannot have the same name. |
   | **Talent limit** | Leave it empty for no limit, or type a whole number from 0 to 99. |
   | **Baseline talent** | **None**, or the talent characters get when this entry is picked for them. Only talents that are not archived are offered. |

   ![The New species dialog](images/en/species-2-new.png)

3. Click **Save**.

You can also create an entry from the character dialog: type a new name in **Species** or **Character type** and save the character. The new entry has no talent limit and no baseline talent; edit it here to add them.

To change an entry, select it and click **Edit**. The dialog is the same, filled with the current values.

![The Edit species dialog](images/en/species-3-edit.png)

If the baseline talent was archived after you chose it, the dialog warns you. You can keep it, but you cannot choose it again once you change it.

## How the talent limit works

- The **character type**'s limit counts first. If the character type has no limit, the **species**' limit counts. If neither has one, the character has no limit.
- Baseline talents do not count against the limit.
- Skills with the game flag **Gives Extra Talent** raise the limit by one for each purchase (see [Game flags](Management-Talents-and-Skills#game-flags)).
- If you lower a limit, characters keep their talents. Their **Talents and skills** window shows a warning, and they cannot pick new talents until they are back within the limit.

## How baseline talents work

- When a species or character type is picked for a character, the character gets that entry's baseline talent at that moment.
- If you change the baseline talent here later, characters that already have the entry **keep their old one**. Their **Talents and skills** window then shows, for example, "Species now gives: Telepathy", with **Update baseline talents** (see [Talents and skills of a character](Management-Players-and-Characters#talents-and-skills-of-a-character)).
- Changing a character's species or character type replaces the baseline talent that came from the old entry.
- The server refuses a change that would take away a baseline talent while a skill is bought through it, or while another talent of the character needs it. The dialog lists the skills or talents in the way.

## Archive a species or character type

1. Select the entry.
2. Click **Archive** and confirm.

   ![Confirming the archive of a character type](images/en/species-4-archive-confirm.png)

Characters keep an archived entry, but it can no longer be picked for a character. Typing its name in the character dialog shows an error. Tick **Show archived** and click **Unarchive** to bring one back.
