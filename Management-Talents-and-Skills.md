🇮🇹 [Versione italiana](Gestione-Attitudini-e-abilita) · [Back to the overview](Management-App)

# Talents and skills

**Skills** are what characters can learn: hacking, first aid, lockpicking and so on. **Talents** are groups of skills, like a profession or a school. A character first picks talents, then buys skills through them (see [Players and Characters](Management-Players-and-Characters#talents-and-skills-of-a-character)).

Create talents and skills **before** you give them to characters. Open the screen with **Talents and skills** in the navigation list.

![The Talents and skills screen](images/en/talents-1-list.png)

## The controls

The screen has two lists side by side.

| Control | What it does |
| --- | --- |
| **Talents** list (left) | Every talent. Click one to see its skills on the right. |
| **Skills** list (right) | The skills of the selected talent. |
| **Show archived** (above each list) | Also shows archived talents or skills. They are marked **(Archived)**. |
| **New** (under each list) | Creates a talent or a skill. |
| **Edit** | Opens the selected talent or skill for changes. |
| **Archive** / **Unarchive** | Hides a talent or skill from new choices, or brings it back. Nothing is ever deleted. |

![A skill selected](images/en/talents-2-skill-selected.png)

## Create a talent

1. Click **New** under the **Talents** list.
2. Type the **Name** (1 to 64 characters, not already used) and, if you want, a **Description**.

   ![The New talent dialog](images/en/talents-3-new-talent.png)

3. If only some characters may pick the talent, set its prerequisites (see below).
4. Click **Save**.

To change a talent, select it and click **Edit**. The dialog is the same.

![The Edit talent dialog](images/en/talents-4-edit-talent.png)

### Talent prerequisites

A character can pick a talent only when it meets every prerequisite that is set:

| Field | What it means |
| --- | --- |
| **Required species** | Tick the species that may pick the talent. Tick nothing to accept any species. |
| **Required character types** | Tick the character types that may pick the talent. Tick nothing to accept any character type. |
| **Required talents** | Groups of talents, edited like the [skill prerequisites](#prerequisites): click **Add group**, then **Add talent**. The character needs every group, and any one talent from each group. Baseline talents count. |

A character with no species does not meet a species requirement; the same goes for character types. Only species and character types that are not archived are offered; one already ticked stays after it is archived, and the dialog warns you. Create them first in [Species and character types](Management-Species-and-Character-Types).

A baseline talent needs no prerequisites: a character always gets the baseline talent of its character type. The same goes for the baseline skills of its species.

## Create a skill

1. Click **New** under the **Skills** list. The New skill dialog opens.

   ![The New skill dialog](images/en/talents-5-new-skill.png)

2. Fill in the fields (see the table below).
3. Click **Save**.

To change a skill, select it and click **Edit**. The dialog is the same, filled with the current values.

![The Edit skill dialog, top](images/en/talents-6-edit-skill.png)

![The Edit skill dialog, bottom](images/en/talents-7-edit-skill-bottom.png)

| Field | What it means |
| --- | --- |
| **Name** | 1 to 64 characters. Two skills cannot have the same name. |
| **Description** | Optional. What the skill does in the game. |
| **Cost** | Points the character spends to buy it, from 0 to 999. |
| **Can be bought more than once** | The character can buy it several times. Each purchase counts. |
| **Advanced** | Marks the skill as advanced. It is printed in a different style on the character card. |
| **Talents** | Tick every talent this skill belongs to. A skill can be in several talents. |
| **Game flags** | Fixed flags that unlock features of the game for the character (see below). |
| **Card flags** | Your own values that are only printed on the character card, for example "Toughness". Tick the ones this skill gives. |
| **New card flags** | Type new card flag names here, one per line. They are created when you save, and become available for every skill. |
| **Prerequisites** | The skills a character must already have before buying this one (see below). |

### Game flags

Game flags tell the game what a skill unlocks. They come in pairs:

- An **Access** flag (or a **Gives** flag) lets the character use that feature at all, for example **Access Hacking** or **Gives Medical Analysis**. Some features can be opened to every character, without a skill: see [Open to everyone](Management-Game-Settings#open-to-everyone).
- An **Improves** flag raises the character's level in that feature, for example **Improves Hacking**. Each skill with the flag adds 1, and each extra purchase adds 1 more. It only counts if the character also has a skill with the matching **Access** flag, or if the feature is open to everyone.
- **Gives Extra Talent** raises the character's talent limit by one, and each extra purchase by one more. It needs no access flag (see [How the talent limit works](Management-Species-and-Character-Types#how-the-talent-limit-works)).

### Card flags

Card flags have no effect in the game. The character card prints, for each card flag, how many of the character's skills have it. Use them for things like "Toughness" or "Mental Strength".

### Prerequisites

Prerequisites are made of **groups**. A character needs **every** group, and **any one** skill from each group.

1. Click **Add group**. A new empty group appears.
2. Choose a skill in the box at the bottom of the group, then click **Add skill**. Repeat to add more choices to the same group.
3. **Remove** takes a skill out of the group. **Remove group** deletes the whole group.

Example: "needs Hacking, and either Lockpicking or Field Repair" is two groups: group 1 = Hacking; group 2 = Lockpicking, Field Repair.

A skill cannot require itself, not even through other skills. If a prerequisite is archived, the dialog warns you, but you can still save.

## Archive a talent or skill

1. Select the talent or skill.
2. Click **Archive** and confirm.

   ![Confirming the archive of a skill](images/en/talents-8-archive-confirm.png)

An archived talent cannot be given to new characters, and an archived skill cannot be bought. Characters who already have them keep them. Tick **Show archived** and click **Unarchive** to bring one back.
