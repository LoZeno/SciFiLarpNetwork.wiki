🇮🇹 [Versione italiana](Gestione-Account-amministratore) · [Back to the overview](Management-App)

# Administrator accounts

This screen lists the people who can sign in to the Management app, and lets you add new ones. Open it with **Administrator accounts** in the navigation list.

![The Administrator accounts screen](images/en/accounts-1-list.png)

## The controls

| Control | What it does |
| --- | --- |
| Account list | Every account, with its **User name**, **Role** and the date and time it was **Created**. Click a row to select it. |
| **New account** | Opens the dialog to create an account. |
| **Make administrator** / **Make reader** | Changes the role of the selected account. The label shows the role the account would get. |

There are two roles:

- **Administrator**: can see and change all data, and every account.
- **Reader**: can only look at the data. Good for helpers who must check things during the event without changing them.

A reader sees this screen too, but without the buttons.

## Add an account

1. Click **New account**. The dialog opens.

   ![The New administrator account dialog](images/en/accounts-3-new-empty.png)

2. Type the **User name**: 3 to 64 characters. It must start with a letter or a digit, and may only use letters, digits, spaces and `. _ @ + -`.
3. Type the **Password**: 12 to 128 characters.
4. Type the same password again in **Confirm password**.
5. Choose the **Role**. A new account is a **Reader** unless you change it.

   ![The dialog filled in](images/en/accounts-4-new-filled.png)

6. Click **Save**. The new account appears in the list. **Cancel** closes the dialog without saving.

If something is wrong, the dialog shows the error and stays open. For safety, the two password boxes are always emptied after you click Save: type the password again before saving a second time.

Tell the new person their user name and password. They sign in as explained in [Signing in](Management-Sign-In).

## Change a role

1. Click the account in the list.

   ![An account selected](images/en/accounts-2-selected.png)

2. Click **Make administrator** (or **Make reader**).
3. Confirm. The confirmation tells you what the account will be able to do.

   ![The confirmation](images/en/accounts-5-confirm.png)

There must always be at least one administrator. If you select the only administrator, **Make reader** is switched off and a note explains why.

![The only administrator cannot become a reader](images/en/accounts-6-last-admin.png)

If you remove your own administrator role, the screen tells you that you can no longer change accounts.

## What this screen cannot do

You cannot delete an account or change a password here. Only the person who runs the backend can reset a password.
