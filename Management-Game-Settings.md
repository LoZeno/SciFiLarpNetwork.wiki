🇮🇹 [Versione italiana](Gestione-Impostazioni-di-gioco) · [Back to the overview](Management-App)

# Game settings

The rules of the game that you can change while an event is running: how long players wait for a result, whether a failed attempt uses up the scanned cards, and which features need no skill.

The technical workbench is still being built. You can already set its values: they start to count when it is ready.

Open the screen with **Game settings** in the navigation list. [Readers](Glossary#reader) see every value but cannot change anything.

![The Game settings screen](images/en/gamesettings-1-screen.png)

## The controls

The screen has three sections. Next to each setting you see its **Default**, the value it has on a new installation. Each section has its own buttons, and they only act on that section:

| Button | What it does |
| --- | --- |
| **Save** | Saves the changes of the section, after a confirmation. |
| **Discard changes** | Puts back the saved values. Nothing is saved. |
| **Restore defaults** | Saves the default values of the section, after a confirmation. Switched off when the section already has them. |

### Wait times

How long players wait for the result, in whole seconds from 0 to 600.

| Setting | Default |
| --- | --- |
| **Medical analysis (seconds)** | 30 |
| **Medical chemistry lab (seconds)** | 45 |
| **Biochemistry lab (seconds)** | 45 |
| **Technical workbench (seconds)** | 45 |

A change applies only to attempts started afterwards. Players already waiting keep the time they started with.

### Failure uses up the inputs

One switch for each workbench: **Medical chemistry lab**, **Biochemistry lab** and **Technical workbench**. All are off by default.

- **Off:** players keep the scanned cards after a failed attempt.
- **On:** a failed attempt uses up every scanned card, as a success does. An attempt that fails only because the character's level is too low uses up nothing.

A change applies only to attempts started afterwards.

### Open to everyone

One switch for each feature below. All are off by default. When a switch is on, every signed-in character can use the feature without a skill that has its [game flag](Management-Talents-and-Skills#game-flags):

| Feature | Game flag no longer needed |
| --- | --- |
| **Substance identification** (see [Identify substance](Web-Identify-Substance)) | Gives Chemical Identification |
| **Toxin identification** (see [Identify substance](Web-Identify-Substance)) | Gives Toxin Identification |
| **Medical analysis** (see [Medical analysis](Web-Medical-Analysis)) | Gives Medical Analysis |
| **Medical chemistry lab** (see [Medical chemistry lab](Web-Medical-Chemistry-Lab)) | Access Medical Chemistry Lab |
| **Biochemistry lab** (see [Biochemistry lab](Web-Biochemistry-Lab)) | Access Biochemistry Lab |
| **Technical workbench** | Access Technical Workbench |

A skill with the matching **Improves** flag still raises the character's level. A change applies at once.

## Change a setting

1. Type the new time, or tick or untick the switch.
2. Click **Save** in the same section.
3. Confirm with **Save**.

![The confirmation before saving](images/en/gamesettings-3-save.png)

A wait time that is not a whole number from 0 to 600 shows an error under its box, and **Save** stays switched off until you correct it.

![A wait time that is too long](images/en/gamesettings-2-invalid.png)

Changes you have not saved stay on the screen while you visit other screens. They are lost when you sign out, connect again or close the app.

## Go back to the defaults

1. Click **Restore defaults** in the section.
2. Confirm with **Restore defaults**. The other sections do not change.

![The confirmation before restoring the defaults](images/en/gamesettings-4-restore.png)

## If someone else changed the same section

Your change is not saved, and the screen shows the values the other administrator saved. Make your change again if it is still needed. Two administrators can change different sections at the same time.
