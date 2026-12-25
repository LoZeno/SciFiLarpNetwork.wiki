🇮🇹 [Versione italiana](Gestione-Sostanze) · [Back to the overview](Management-App)

# Substances

**Substances** are the chemical materials of the game: ingredients, and the medicines, toxins and drugs made from them. Like [items](Management-Items), each substance is printed as **cards**, and each card is a **copy** with its own QR code and its own code to type. Players identify substances and make new ones at the workbenches of the game.

The screen works like the [Items](Management-Items) screen. This page explains what is different; see the Items page for printing, reprinting and deactivating copies.

Before creating substances, create at least one **substance type** (see below) and one **rarity**. Rarities are shared with items and are managed on the [Items](Management-Items#item-types-and-rarities) screen. Open the screen with **Substances** in the navigation list.

![The Substances screen](images/en/substances-1-list.png)

## Roles

Every substance has one of four **roles**, given by its type. The role decides what the workbenches of the game accept and make.

| Role | What it is | Recipe |
| --- | --- | --- |
| **Ingredient** | A building block used to make the other three. | None |
| **Medicine** | Something good, for example it restores health or cures a condition. | Ingredients |
| **Toxin** | Something harmful, such as a poison. | Ingredients |
| **Drug** | A temporary boost with a cost when it wears off. | Ingredients |

Effects and durations are written as text in the **Effect** field: the app does not run timers or change characters' scores.

## The controls

| Control | What it does |
| --- | --- |
| **Substance types** | Opens the list of substance types. |
| Type box | Shows only the substances of one type, or **All types**. |
| Search box and **Search** | Finds substances by text in the name, description or effect. |
| **Show archived** | Also shows archived substances. |
| Substance list | 50 substances per page, by name, each with its type. Hold **Ctrl** or **Shift** to select several for printing. |
| **New substance** / **Edit** / **Clone** / **Archive** | As for [items](Management-Items#the-controls). |
| **Copies of each substance**, **Preview cards**, **Print cards** | Print the cards of the selected substances (see [Print substance cards](#print-substance-cards)). |
| **Details** (right) | The selected substance: type, role, rarity, use mode, efficacy, cost, expiry, description, effect and picture. |
| **Recipe** | The ingredients needed, with their quantity, and the buttons **Add ingredient**, **Change quantity** and **Remove ingredient**. Only for medicines, toxins and drugs. |
| **Prints** and **Copies** | The printed copies, as for [items](Management-Items#deactivate-a-copy). |

![Recipe, prints and copies of a substance](images/en/substances-2-details-bottom.png)

## Substance types

1. Click **Substance types**. The list shows each type with its role.

   ![The Substance types window](images/en/substances-3-types.png)

2. Click **New substance type**.
3. Type the **Name** and choose the **Role**. **The role cannot be changed later**: to move substances to another role, create a new type. The name is printed on the back of the card, where everyone can read it. Choose one that does not give away the role.

   ![The New substance type dialog](images/en/substances-4-new-type.png)

4. Click **Save**.

**Rename**, **Archive** and **Unarchive** work as for [item types](Management-Items#item-types-and-rarities).

## Create a substance

1. Click **New substance**.
2. Type the **Name** (up to 64 characters, unique).
3. Choose the **Type** (its role is shown in brackets) and the **Rarity**.
4. Choose the **Use mode**: Inert, Contact, Ingestion, Inhalation or Injection.
5. Type the **Efficacy** (a whole number from 0 to 999) and the **Cost** (0 for no price).
6. The other fields are optional: **Expires on**, **Description**, **Effect** and **Picture** (not printed on the card). The description is printed on the back of the card, where everyone can read it. Do not give away the name or the effect there.

   ![The New substance dialog](images/en/substances-5-new.png)

7. For a medicine, toxin or drug, scroll down to **Recipe** and add its ingredients:
   1. Click **Add ingredient**.
   2. Search for the ingredient, click it, and type the **Quantity** (1 to 99).

      ![The Add ingredient dialog](images/en/substances-7-add-ingredient.png)

   3. Click **Save**. Repeat for each ingredient.

   ![The recipe of a new substance](images/en/substances-6-new-bottom.png)

8. Click **Save**.

Rules for recipes:

- Only ingredients can be in a recipe, up to 20 different ones.
- If an ingredient is already in the recipe, change its quantity instead of adding it again.
- Two substances cannot have exactly the same recipe. Empty recipes are allowed.

## Change a substance

Select the substance and click **Edit**. The type can only be changed to another type with the same role.

![The Edit substance dialog](images/en/substances-8-edit.png)

To change the recipe of a saved substance, use **Add ingredient**, **Change quantity** and **Remove ingredient** under **Recipe** on the main screen.

**Clone** works as for [items](Management-Items#clone-an-item): change the name, and change the recipe if it has one.

## Print substance cards

Printing works as for [items](Management-Items#print-item-cards): select the substances, type the **Copies of each substance**, click **Print cards** and confirm.

![Confirming the print](images/en/substances-9-print-confirm.png)

The cards are printed on both sides, cut, folded and stapled [like those of items](Management-Items#print-item-cards). All substances have the same layout:

| Part of the card | What is printed on it |
| --- | --- |
| Front | The QR code only. |
| Back | The code to type, the use mode, the type and the description. |
| Inside | The name on the left; the effect, the efficacy and the expiry date on the right. |

The **role** is never printed. The type and the description are on the outside, where everyone can read them, so they must not give away too much: a type called "Poison" tells players what they are holding.

![A sample substance card, outside and inside](images/en/substances-11-substance-card.png)

There are two kinds of card, each with its own [template](Management-Card-Templates), and **one print can contain only one kind**: **ingredient cards**, and **substance cards** for medicines, toxins and drugs. So print ingredients and the other substances separately. To print everything for an event at once, use [Event printing](Management-Event-Printing).

![A sample ingredient card, outside and inside](images/en/substances-10-ingredient-card.png)

## Deactivate a copy

It works as for [items](Management-Items#deactivate-a-copy): select the substance, the print and the copy, click **Deactivate** and confirm. **Turn back on** makes the copy work again.

A player who scans the card of a deactivated ingredient or medicine in [Identify substance](Web-Identify-Substance) still sees the substance, with the notice **Used up**.
