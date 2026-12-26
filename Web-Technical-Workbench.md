🇮🇹 [Versione italiana](Web-Banco-tecnico) · [Back to the overview](Web-App)

# Technical workbench

![Building an item from two parts](images/en/web-technical-workbench-happy-path.webp)

Build items from the cards of other items. Scan the cards, start the work and wait. If the parts match a [recipe](Glossary#recipe), you get a [pickup code](Glossary#pickup-code): show it to a game master to collect the card of your item. Open the page with the **Technical workbench** button on the [character home](Web-Character-Home), or from [**Navigation**](Web-App#move-around).

It works like the [Biochemistry lab](Web-Biochemistry-Lab), but with items instead of ingredients.

## Who can use it

The button is there only for characters with a skill that has the [game flag](Management-Talents-and-Skills#game-flags) **Access Technical Workbench**. When a game master has opened **Technical workbench** [to everyone](Management-Game-Settings#open-to-everyone), every character can use it.

Some recipes also need a level. Each skill with **Improves Item Creation** raises your level by one.

![The Technical workbench page](images/en/web-technical-workbench-1-start.png)

## Build an item

1. Click **Scan card** and hold the QR code of an item card in front of the camera. Or click **Type card code**, type the **Code** printed on the card and click **Add card**. See [the other ways to add a card](Web-Biochemistry-Lab#put-cards-on-the-bench).
2. Add every card you want to use. Every card is one unit: for two of the same item, add two cards.
3. Click **Make**.
4. Wait. The work takes 45 seconds unless the game masters chose another [wait time](Management-Game-Settings#wait-times). Stay on the page: leaving it stops the work, and uses up nothing.

![Cards on the bench](images/en/web-technical-workbench-2-bench.png)

![Work in progress](images/en/web-technical-workbench-3-running.png)

When the wait is over, the page shows what you made and your **Pickup code**. The cards are used up. You find the code again in [My products](Web-My-Products).

![An item, with its pickup code](images/en/web-technical-workbench-4-made.png)

On a phone the page looks like this:

![The result on a phone](images/en/web-technical-workbench-5-made-phone.png)

If no item comes out, the page says why:

- **These parts make something beyond your skill.** The recipe exists, but your level is too low. You keep the cards.
- **These parts don't make anything.** No item has this recipe. You keep the cards, unless the game masters chose that [a failure uses them up](Web-Biochemistry-Lab#when-a-failure-uses-up-the-cards). In that case the bench warns you before you start.

![Parts that make something beyond your skill](images/en/web-technical-workbench-6-beyond-skill.png)

The other messages are the same as in the [Biochemistry lab](Web-Biochemistry-Lab#when-something-goes-wrong). Here **This card can't be used here.** means that the card is not an item card.

## Good to know

- Every item card goes on the bench, also the card of an item that was built here. It can be a part of something bigger.
- Each workbench has a bench of its own. Cards on one bench are not on the others.
- A character has one attempt at a time. Starting one here stops the one in a lab, and uses up nothing. The limit of 10 attempts a minute counts every workbench together.
- The organisers write the recipes and their levels in the Management app: see [Items](Management-Items#components).
