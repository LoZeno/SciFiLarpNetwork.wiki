🇮🇹 [Versione italiana](Web-Laboratorio-biochimico) · [Back to the overview](Web-App)

# Biochemistry lab

![Making a toxin from two ingredients](images/en/web-biochemistry-lab-happy-path.webp)

Make toxins and drugs from ingredient cards. Scan the cards, start the work and wait. If the ingredients match a [recipe](Glossary#recipe), you get a [pickup code](Glossary#pickup-code): show it to a game master to collect the card of what you made. Open the page with the **Biochemistry lab** button on the [character home](Web-Character-Home), or from [**Navigation**](Web-App#move-around).

## Who can use it

The button is there only for characters with a skill that has the [game flag](Management-Talents-and-Skills#game-flags) **Access Biochemistry Lab**. When a game master has opened **Biochemistry lab** [to everyone](Management-Game-Settings#open-to-everyone), every character can use it.

Some recipes also need a level. Each skill with **Improves Biochemistry** raises your level by one.

![The Biochemistry lab page](images/en/web-biochemistry-lab-1-start.png)

## Put cards on the bench

1. Click **Scan card** and allow the camera.
2. Hold the QR code of an ingredient card in front of the camera. The card appears under **On the bench**.
3. Do the same for every card you want to use.

![The scanner](images/en/web-biochemistry-lab-2-scanner.png)

Every card is one unit. If a recipe needs two of the same ingredient, scan two cards.

Without a camera, there are three other ways:

- Click **Type card code**, type the **Code** printed on the back of the card and click **Add card**. Capital letters, spaces and dashes do not matter.
- Click **Scan card**, then choose a picture of the QR code under **Decode a QR code from an image on this device**.
- With a handheld scanner that works as a keyboard, click **Type card code**, then scan the QR code of the card.

![Typing the code of a card](images/en/web-biochemistry-lab-3-type-code.png)

The bench shows each ingredient with its number of cards. Use the button next to an ingredient to remove one card, or **Reset** to empty the bench.

![Cards on the bench](images/en/web-biochemistry-lab-4-bench.png)

## Make something

1. Click **Make**.
2. Wait. The work takes 45 seconds unless the game masters chose another [wait time](Management-Game-Settings#wait-times). Stay on the page: leaving it stops the work. Click **Stop** to give up. Stopping uses up nothing.

![Work in progress](images/en/web-biochemistry-lab-5-running.png)

When the wait is over, the page shows one of these results:

| Result | What it means | Your cards |
| --- | --- | --- |
| **You made: …** | The cards match a recipe. The page shows what you made and your **Pickup code**. | Used up |
| **These parts make something beyond your skill.** | The recipe exists, but your level is too low. | Kept |
| **These parts don't make anything.** | No toxin or drug has this recipe. | Kept |
| **These parts don't make anything. They were used up.** | The same, in a game where failed attempts use up the cards. | Used up |

![A product, with its pickup code](images/en/web-biochemistry-lab-6-made.png)

Show the pickup code to a game master to collect the card. You find the code again in [My products](Web-My-Products). Click **Make something else** to go on.

![Parts that make something beyond your skill](images/en/web-biochemistry-lab-8-beyond-skill.png)

On a phone the page looks like this:

![The result on a phone](images/en/web-biochemistry-lab-7-made-phone.png)

## When a failure uses up the cards

Game masters can choose that a failed attempt uses up the cards too. The bench then warns you before you start: **If these parts make nothing, the cards are used up.** Parts beyond your skill are never used up.

![The warning on the bench](images/en/web-biochemistry-lab-11-warning.png)

## When something goes wrong

![A card that was used up elsewhere](images/en/web-biochemistry-lab-10-used-up.png)

| Message | What it means |
| --- | --- |
| **This card is already on the bench.** | You scanned the same card twice. Each card counts once. |
| **This card is used up.** | Somebody already used the card, or a game master deactivated it. |
| **This card can't be used here.** | It is not an ingredient card. Items, medicines, toxins and drugs do not go on this bench. |
| **This code is not recognized.** | No card has this code. Check it and type it again. |
| **A card on the bench was used up elsewhere. Replace it and try again.** | The card is marked **Used up** on the bench. Remove it. The other cards stay. |
| **The risk changed. Nothing was used up. Read the warning, then press Make again.** | While your bench was open, a game master made failed attempts use up cards. The bench now shows the warning, and your cards stay. |
| **This attempt was stopped. Nothing was used up. Try again.** | The character started another attempt, for example on a second device. A character has one attempt at a time. |
| **Too many attempts. Wait a minute and try again.** | A character can start at most 10 attempts a minute. |
| A message with **Retry** | The result did not arrive. **Retry** asks for the result again; it does not start a new attempt. |

## Good to know

- The bench keeps its cards while you look at another page, until you sign out or load the page again.
- A card past its expiry date still works.
- Medicines are made in the [Medical chemistry lab](Web-Medical-Chemistry-Lab), not here: ingredients that make a medicine give **These parts don't make anything.**
- The recipes are made up for the game. Nothing on this page is real chemistry or medical advice.
- The organisers write the recipes and their levels in the Management app: see [Substances](Management-Substances#create-a-substance).
