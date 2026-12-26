🇮🇹 [Versione italiana](Gestione-Oggetti) · [Back to the overview](Management-App)

# Items

**Items** are the objects of the game: weapons, tools, components and so on. On this screen you describe each kind of item and print its **cards**. Each printed card is a **copy** of the item with its own QR code and its own code to type, so players can identify it in the game.

An item can be made of other items, its **components**: for example a pistol made of a power cell and two focusing coils.

Before creating items, create at least one **item type** and one **rarity** (see below). Open the screen with **Items** in the navigation list.

![The Items screen](images/en/items-1-list.png)

## The controls

### Items (left)

| Control | What it does |
| --- | --- |
| **Item types** | Opens the list of item types (see [Item types and rarities](#item-types-and-rarities)). |
| **Rarities** | Opens the list of rarities. |
| Type box | Shows only the items of one type, or **All types**. |
| Search box and **Search** | Finds items by text in the name, description or effect. |
| **Show archived** | Also shows archived items. |
| Item list | 50 items per page, by name, each with its type. Click one to see its details. Hold **Ctrl** or **Shift** to select several items for printing. |
| **Previous** / **Next** | Moves between pages. |
| **New item** | Creates an item. |
| **Edit** | Changes the selected item. |
| **Clone** | Creates a new item starting from a copy of the selected one. |
| **Archive** / **Unarchive** | Hides an item that is no longer used, or brings it back. An archived item cannot be printed or used as a component; its printed copies keep working. |
| **Copies of each item** | How many cards to print for each selected item (1 to 50). |
| **Preview cards** | Opens the cards of the selected items with a sample QR code. Nothing is saved. |
| **Print cards** | Creates the copies and opens their cards to print. |

### Details (right)

The selected item: name, type, rarity, cost, charges, expiry, description, effect and picture. Below them:

![Components, prints and copies of an item](images/en/items-1b-details-bottom.png)

| Control | What it does |
| --- | --- |
| **Components** | The items this item is made of, with their quantity, and the [recipe level](#recipe-level). |
| **Add component** / **Change quantity** / **Remove component** | Change the components (see [Components](#components)). |
| **Prints** | Every time the item was printed: when, by whom, how many copies and how many are still active. |
| **Reprint whole print** | Prints all the copies of the selected print again, with the same QR codes and codes to type. |
| **Copies** | The copies of the selected print, each with its QR code and **(Active)** or **(Deactivated)**. |
| **Reprint** | Prints the selected copy again, with the same QR code and code to type. |
| **Deactivate** / **Turn back on** | Stops a copy from working in the game (for example when it is used up), or makes it work again. |

## Item types and rarities

Every item has a **type** (for example Weapon, Tool, Component) and a **rarity** (for example Common, Uncommon, Rare). Each game chooses its own.

1. Click **Item types**. The Item types window opens.

   ![The Item types window](images/en/items-2-types.png)

2. Click **New item type**, type the **Name** and click **Save**. Names must be unique.

   ![The New item type dialog](images/en/items-3-new-type.png)

3. To change a name, select it and click **Rename**. To hide a type that is no longer used, click **Archive**: items that already have it keep it, but new items cannot use it. Tick **Show archived** and click **Unarchive** to bring it back.
4. Click **Close**.

**Rarities** work the same way, with **New rarity**. They also have an order: select a rarity and click **Move up** or **Move down**. Lists show rarities in this order.

![The Rarities window](images/en/items-4-rarities.png)

## Create an item

1. Click **New item**.
2. Type the **Name** (up to 64 characters, unique).
3. Choose the **Type** and the **Rarity**.
4. Type the **Cost** (a whole number, 0 for items with no price). The other fields are optional:
   - **Charges**: how many times it can be used, from 1 to 999.
   - **Expires on**: the expiry date.
   - **Description**: what the item **looks like**, not what it does. It is public: it is printed on the back of the card, and every player sees it when they pick up the card.
   - **Effect**: what the item does. It is printed inside the card.
   - **Picture**: click **Choose image…** to add a PNG, JPEG or WebP picture up to 2 MB. **Remove image** takes it away. The picture is not printed on the card.

   ![The New item dialog](images/en/items-5-new-item.png)

5. Click **Save**.

To add components, select the new item and use **Add component** (see below).

## Change an item

Select the item and click **Edit**. Change what you need and click **Save**.

![The Edit item dialog](images/en/items-7-edit-item.png)

Printed copies always show the item's current details, so you do not need to reprint them after a change, unless you changed what is printed on the card.

## Clone an item

Cloning is the quickest way to make a similar item, for example a stronger version of a weapon.

1. Select the item and click **Clone**. The dialog opens with all the fields, the picture and the components of the original.

   ![The Clone item dialog](images/en/items-8-clone.png)

2. Change the **Name**: two items cannot have the same name.
3. If the item has components, change them at the bottom of the dialog: two items cannot have the same components with the same quantities.

   ![The components of the clone](images/en/items-8b-clone-bottom.png)

4. Click **Save**. Copies are never cloned.

## Components

1. Select the item and click **Add component**.
2. Type part of the component's name and click **Search**. Click the component in the results.
3. Type the **Quantity** (1 to 99).

   ![The Add component dialog](images/en/items-9-add-component.png)

4. Click **Save**.

To change how many are needed, select the component and click **Change quantity**. To take it away, click **Remove component** and confirm.

Rules:

- An item can have up to 20 different components.
- An item cannot contain itself, not even through its components.
- If a component is already in the list, change its quantity instead of adding it again.
- Two items cannot have exactly the same components and quantities.

## Recipe level

An item with components has a **Recipe level**, a whole number from 0 to 99. It is the level a character needs at the [Technical workbench](Web-Technical-Workbench) to make it. The character's level is the number of its skills with the [game flag](Management-Talents-and-Skills#game-flags) **Improves Item Creation**. Leave the level at 0 if your game does not use levels: then every character who can use the workbench can make it.

Click **Edit** to change the level. The box is there only when the item has components, and an item without components goes back to level 0. **Clone** copies the level.

## Print item cards

1. Select one or more items in the list.
2. Type how many **Copies of each item** you need.
3. Click **Preview cards** to check them, then **Print cards**.
4. Confirm. Each card is a new copy with its own QR code and code to type.

   ![Confirming the print](images/en/items-10-print-confirm.png)

5. The cards open as a PDF. Print it **on both sides of the paper**, and choose **flip on long edge** in the print window.
6. Cut along the solid lines, fold each card along the dashed line like a book, with the QR code on the front, and staple it shut.

A print can make up to 200 cards. Each A4 sheet has four cards.

| Part of the card | What is printed on it |
| --- | --- |
| Front | The type and the QR code. |
| Back | The code to type, the description and the charges. |
| Inside | The name on the left; the effect and the expiry date on the right. |

![A sample item card, outside and inside](images/en/items-12-card-sample.png)

A stapled card does not show what the item is called or does. Players find out by [identifying it](Web-Identify-Item), or by opening the staple when they use it. Thicker paper keeps the inside from showing through. Print one sheet first, to check that your printer lines up the two sides.

The **code to type** is for when the QR code cannot be scanned. It never changes, and it stops and starts working together with the QR code. Cards printed before this layout get their code when you reprint them.

If the PDF does not open, the copies are made anyway: select their print under **Prints** and click **Reprint whole print**.

To print the items for a whole event together with substances and datapads, use [Event printing](Management-Event-Printing). To change how the cards look, see [Card templates](Management-Card-Templates).

## Deactivate a copy

When a physical card is used up, lost or must stop working:

1. Select the item, then the print under **Prints**, then the copy under **Copies**.
2. Click **Deactivate** and confirm.

   ![Confirming the deactivation](images/en/items-11-deactivate-confirm.png)

The copy can no longer be used in the game. A player who scans its card in [Identify item](Web-Identify-Item) still sees the item, with the notice **Used up**. **Turn back on** makes it work again. Copies are never deleted.
