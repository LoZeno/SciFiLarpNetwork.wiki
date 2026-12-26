🇮🇹 [Versione italiana](Gestione-Prodotti-dei-banchi-di-lavoro) · [Back to the overview](Management-App)

# Workbench products

What the characters made at the workbenches of the web app, such as the [Medical chemistry lab](Web-Medical-Chemistry-Lab), the [Biochemistry lab](Web-Biochemistry-Lab) and the [Technical workbench](Web-Technical-Workbench). Here you print the card of each product and hand it over to the player, who shows you a [pickup code](Glossary#pickup-code).

Set up first: [Substances](Management-Substances) or [Items](Management-Items) with a recipe, and a skill with the right [game flag](Management-Talents-and-Skills#game-flags).

Open the screen with **Workbench products** in the navigation list. [Readers](Glossary#reader) see the list but cannot change anything.

![The Workbench products screen](images/en/workbench-products-1-waiting.png)

## The controls

| Control | What it does |
| --- | --- |
| **Pickup code** and **Find by pickup code** | Finds the waiting or printed product with this code. Empty the box and search again to go back to the list. |
| **Show all products** | Also shows the products that are printed, handed over or cancelled. Without the tick, the list shows only the waiting ones. |
| Product list | 50 products per page, the newest first. Click a product to select it, and click it again to deselect it. You can select several. |
| **Previous** / **Next** | Moves between pages. |
| **Reload** | Loads the list again. |
| **Print cards** | Prints the cards of the selected waiting products. |
| **Hand over** | Records that the player collected the card. |
| **Reprint** | Prints the cards of the selected printed products again. |
| **Cancel product** | Cancels the selected product. |

A new product appears by itself while the screen is open.

## The states

| State | What it means | What you can do |
| --- | --- | --- |
| **Waiting** | The character made it. It has no card yet. | Print it, or cancel it |
| **Printed** | Its card is printed. | Hand it over, reprint it, or cancel it |
| **Handed over** | The player has the card. | Nothing more |
| **Cancelled** | It was cancelled. Its pickup code and its card do not work. | Nothing more |

![All the products, with their states](images/en/workbench-products-2-all.png)

## Print the cards

1. Click the waiting products you want to print.
2. Click **Print cards** and confirm. The products become **Printed**.

   ![Confirming the print](images/en/workbench-products-4-print.png)

3. The cards open as a PDF. Print, cut and fold them [like the other cards](Management-Items#print-item-cards).

Items and substances have different cards, so they do not print together: **Print cards** and **Reprint** work only while all the selected products are of one kind.

Each product gets one new card, a [copy](Glossary#copy) like any other. If a card is lost or spoiled before the player collects it, tick **Show all products**, select the product and click **Reprint**.

## Hand over a product

1. Ask the player for the pickup code. The player finds it in [My products](Web-My-Products).
2. Type the code in the **Pickup code** box and click **Find by pickup code**. Capital letters do not matter.
3. Select the product. If it is still **Waiting**, print its card first.
4. Click **Hand over**, type the player's pickup code and click **Hand over**.

   ![Handing over a product](images/en/workbench-products-5-hand-over.png)

5. Give the card to the player.

If the code belongs to another product, the window says **This pickup code does not match.** and nothing changes.

## Cancel a product

Use this for a product that must not reach the player.

1. Select one product that is waiting or printed.
2. Click **Cancel product** and confirm. **This cannot be undone.**

   ![Confirming the cancellation](images/en/workbench-products-6-cancel.png)

The pickup code stops working, and so does the card if it was printed. The cards the character used do not come back.

## When something goes wrong

| Message | What it means |
| --- | --- |
| **One of these products is already printed. Reload the list.** | Another administrator printed it in the meantime. |
| **The print did not finish. The cards may already be made…** | No clear answer came back. Tick **Show all products**. If your products are **Printed**, select them and click **Reprint**. |
| **Print the card before handing it over.** | The product is still waiting. |
| **This product was already handed over.** | Another administrator handed it over in the meantime. |
| **This product was cancelled.** | Another administrator cancelled it in the meantime. |
| **No waiting or printed product has this pickup code.** | The code is wrong, or the product was already handed over or cancelled. |
| **1 selected product changed or left this page, so it is no longer selected.** | The list changed while you were selecting. Check the selection before you go on. |
| **Live updates are not available…** | The connection for live updates is down. Click **Reload** to see new products. |

## Good to know

- The game masters choose how long the work takes, and whether a failed attempt uses up the cards, in [Game settings](Management-Game-Settings).
- A product keeps its place in the list even when its substance or item is archived later, and its card can still be printed.
