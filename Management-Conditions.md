🇮🇹 [Versione italiana](Gestione-Condizioni) · [Back to the overview](Management-App)

# Conditions

**Conditions** are the in-game states a character can have: diseases, infections, implants, injuries and so on. First you describe each condition in the **condition catalog**, then you **assign** conditions to characters.

You need [characters](Management-Players-and-Characters) to assign conditions to. Open the screen with **Conditions** in the navigation list.

![The Conditions screen](images/en/conditions-1-list.png)

## The controls

| Control | What it does |
| --- | --- |
| Search box and **Search** | Finds characters by name or number. |
| **Show archived** | Also shows archived characters. |
| **Show all characters** | Leaves the search and shows every character again. |
| **Characters** list | 50 characters per page, each with number and player. Click one to see their conditions. |
| **Previous** / **Next** | Moves between pages. |
| **Conditions** list | The conditions of the selected character, with the date they were assigned. Archived conditions are marked. |
| **Description** | The description of the selected condition. |
| **Assign…** | Gives the selected character a condition. |
| **Remove** | Takes the selected condition away from the character. |
| **Condition catalog…** | Opens the list of all conditions, to create and change them. |

## Create the conditions

1. Click **Condition catalog…**. The Condition catalog window opens.

   ![The Condition catalog window](images/en/conditions-5-catalog.png)

2. Click **New condition**.
3. Type the **Name** (up to 64 characters, unique) and the **Description** (up to 2,000 characters), for example the symptoms and what cures it. You can also give it [sample codes](#give-a-condition-sample-codes).

   ![The New condition dialog](images/en/conditions-6-new.png)

4. Click **Save**.

To change a condition, select it and click **Edit**.

![The Edit condition dialog](images/en/conditions-7-edit.png)

To hide a condition that is no longer used, select it and click **Archive**, then confirm. Characters that have it keep it, but it can no longer be assigned. Tick **Show archived** and click **Unarchive** to bring it back. Conditions are never deleted.

Click **Close** when you are done.

## Give a condition sample codes

A **sample code** is a short code that you write on a prop, such as `XK42` on a vial. A player who types or scans it on the [Medical analysis](Web-Medical-Analysis) page of the web app learns the name and the description of the condition.

1. In the **Condition catalog** window, click **New condition**, or select a condition and click **Edit**.
2. Under **Sample codes**, type a code of 3 to 16 letters and digits and click **Add code**. Capital letters do not matter: codes are always shown in capitals.
3. To take a code away, click **Remove** next to it.
4. Click **Save**. Nothing changes until you save.

A condition can have several codes, or none. Two conditions cannot have the same code: the window then names the code and the condition that already has it, archived ones included. The codes of an archived condition still work.

The catalog shows the **Sample codes** of the selected condition.

## Assign a condition to a character

1. Select the character in the **Characters** list. Use the search box to find them.
2. Click **Assign…**. The window lists the conditions the character does not have yet.
3. Click a condition to read its description.

   ![The Assign a condition dialog](images/en/conditions-2-assign.png)

4. Click **Assign** and confirm.

   ![Confirming the assignment](images/en/conditions-3-assign-confirm.png)

A character can have each condition only once.

## Remove a condition from a character

1. Select the character, then the condition in the **Conditions** list.
2. Click **Remove** and confirm.

   ![Confirming the removal](images/en/conditions-4-remove-confirm.png)

The condition stays in the catalog and can be assigned again later.
