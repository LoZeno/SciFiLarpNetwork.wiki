🇮🇹 [Versione italiana](Gestione-Specie-e-tipi-di-personaggio) · [Back to the overview](Management-App)

# Species and character types

Every character can have a **species** (for example "Vulcan") and a **character type** (for example "Starship pilot" or "Smuggler", or broader categories like "Biologic" and "Droid"). You keep both lists here.

- A **species** can give **baseline skills**: skills every character of that species gets for free, for example "Logical thinking".
- A **character type** can set a **talent limit** (how many talents a character can pick) and a **baseline talent** (a talent every character of that type gets for free).

Create the [Talents and skills](Management-Talents-and-Skills) first. Open the screen with **Species and character types** in the navigation list.

![The Species and character types screen](images/en/species-1-lists.png)

## The controls

The screen has two lists side by side: **Species** on the left, **Character types** on the right. Each species shows its baseline skills; each character type shows its talent limit and its baseline talent.

| Control | What it does |
| --- | --- |
| **Show archived** (above each list) | Also shows archived entries. They are marked **(Archived)**. |
| **New** (under each list) | Creates a species or a character type. |
| **Edit** | Opens the selected entry for changes. |
| **Archive** / **Unarchive** | Hides an entry from new choices, or brings it back. Nothing is ever deleted. |

Readers see both lists but have no buttons.

## Create a species

1. Click **New** under **Species**.
2. Type the **Name**: 1 to 64 characters. Two species cannot have the same name.
3. Add the baseline skills, if any: choose a skill in the list at the bottom and click **Add skill**. Only skills that are not archived are offered.
   - The number next to a skill is how many times the species gives it. Only a skill that can be bought more than once can be given more than once (1 to 99); for the others it stays at 1.
   - **Remove** takes a skill off the list.
   - A long list scrolls, and you can resize the dialog. **Save** and **Cancel** always stay at the bottom.

   ![The New species dialog](images/en/species-2-new.png)

4. Click **Save**.

To change a species, select it and click **Edit**. The dialog is the same, filled with the current values.

![The Edit species dialog](images/en/species-3-edit.png)

A skill that was archived after you added it stays on the list, but once you remove it you cannot add it again.

Likewise, if a skill stopped being multi-purchase after you gave it a count above 1, you can keep that count or lower it, but not raise it.

## Create a character type

1. Click **New** under **Character types**.
2. Fill in the fields:

   | Field | What it means |
   | --- | --- |
   | **Name** | 1 to 64 characters. Two character types cannot have the same name. |
   | **Talent limit** | Leave it empty for no limit, or type a whole number from 0 to 99. |
   | **Baseline talent** | **None**, or the talent characters get when this character type is picked for them. Only talents that are not archived are offered. |

3. Click **Save**.

![The Edit character type dialog](images/en/species-5-edit-type.png)

If the baseline talent was archived after you chose it, the dialog warns you. You can keep it, but you cannot choose it again once you change it.

You can also create an entry from the character dialog: type a new name in **Species** or **Character type** and save the character. The new entry gives nothing; edit it here to add baseline skills, a talent limit or a baseline talent.

## How the talent limit works

- The limit comes from the **character type**. A character with no character type, or whose type has no limit, has no limit.
- The baseline talent does not count against the limit.
- Skills with the game flag **Gives Extra Talent** raise the limit by one for each purchase, and baseline skills with that flag by one for each time the species gives them (see [Game flags](Management-Talents-and-Skills#game-flags)).
- If you lower a limit, characters keep their talents. The same goes when a picked talent stops being the baseline talent and starts to count. Their **Talents and skills** window shows a warning, and they cannot pick new talents until they are back within the limit.

## How baseline skills work

- Baseline skills are free: they cost no points and need no talent.
- The character does not need their prerequisites, but they count as owned for the prerequisites of other skills.
- A baseline skill that can be bought more than once can also be bought on top of what the species gives. Any other baseline skill cannot be bought.
- On the character card, the baseline skills are listed first, under a talent named after the species.

## How baselines are kept

- When a species or character type is picked for a character, the character gets that entry's baseline skills or baseline talent at that moment.
- If you change them here later, characters that already have the entry **keep the old ones**. Their **Talents and skills** window then shows, for example, "Species now gives: Logical thinking, Strength ×2", with **Update baseline talents and skills** (see [Talents and skills of a character](Management-Players-and-Characters#talents-and-skills-of-a-character)).
- Changing a character's species or character type replaces the baselines that came from the old entry.
- The server refuses a change that would break the character, for example taking away a baseline talent while a skill is bought through it, or a baseline skill that another skill needs. The dialog lists the skills or talents in the way.

## Archive a species or character type

1. Select the entry.
2. Click **Archive** and confirm.

   ![Confirming the archive of a character type](images/en/species-4-archive-confirm.png)

Characters keep an archived entry, but it can no longer be picked for a character. Typing its name in the character dialog shows an error. Tick **Show archived** and click **Unarchive** to bring one back.
