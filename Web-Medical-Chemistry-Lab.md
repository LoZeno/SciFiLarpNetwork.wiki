🇮🇹 [Versione italiana](Web-Laboratorio-di-chimica-medica) · [Back to the overview](Web-App)

# Medical chemistry lab

![Making a medicine from two ingredients](images/en/web-medical-chemistry-lab-happy-path.webp)

Make medicines from ingredient cards. Scan the cards, start the work and wait. If the ingredients match a [recipe](Glossary#recipe), you get a [pickup code](Glossary#pickup-code): show it to a game master to collect the card of your medicine. Open the page with the **Medical chemistry lab** button on the [character home](Web-Character-Home), or from [**Navigation**](Web-App#move-around).

It works like the [Biochemistry lab](Web-Biochemistry-Lab), which makes toxins and drugs.

## Who can use it

The button is there only for characters with a skill that has the [game flag](Management-Talents-and-Skills#game-flags) **Access Medical Chemistry Lab**. When a game master has opened **Medical chemistry lab** [to everyone](Management-Game-Settings#open-to-everyone), every character can use it.

Some recipes also need a level. Each skill with **Improves Medical Chemistry** raises your level by one.

![The Medical chemistry lab page](images/en/web-medical-chemistry-lab-1-start.png)

## Make a medicine

1. Click **Scan card** and hold the QR code of an ingredient card in front of the camera. Or click **Type card code**, type the **Code** printed on the card and click **Add card**. See [the other ways to add a card](Web-Biochemistry-Lab#put-cards-on-the-bench).
2. Add every card you want to use. Every card is one unit: for two of the same ingredient, add two cards.
3. Click **Make**.
4. Wait. The work takes 45 seconds unless the game masters chose another [wait time](Management-Game-Settings#wait-times). Stay on the page: leaving it stops the work, and uses up nothing.

![Cards on the bench](images/en/web-medical-chemistry-lab-2-bench.png)

![Work in progress](images/en/web-medical-chemistry-lab-3-running.png)

When the wait is over, the page shows what you made and your **Pickup code**. The cards are used up. You find the code again in [My products](Web-My-Products).

![A medicine, with its pickup code](images/en/web-medical-chemistry-lab-4-made.png)

On a phone the page looks like this:

![The result on a phone](images/en/web-medical-chemistry-lab-5-made-phone.png)

If no medicine comes out, the page says why:

- **These parts make something beyond your skill.** The recipe exists, but your level is too low. You keep the cards.
- **These parts don't make anything.** No medicine has this recipe. You keep the cards, unless the game masters chose that [a failure uses them up](Web-Biochemistry-Lab#when-a-failure-uses-up-the-cards). In that case the bench warns you before you start.

![Parts that make something beyond your skill](images/en/web-medical-chemistry-lab-6-beyond-skill.png)

The other messages are the same as in the [Biochemistry lab](Web-Biochemistry-Lab#when-something-goes-wrong).

## Good to know

- Toxins and drugs are not made here: their ingredients give **These parts don't make anything.**
- Each workbench has a bench of its own. Cards on one bench are not on the others.
- A character has one attempt at a time. Starting one at a workbench stops the one at another, and uses up nothing. The limit of 10 attempts a minute counts every workbench together.
- The recipes are made up for the game. Nothing on this page is real chemistry or medical advice.
- The organisers write the recipes and their levels in the Management app: see [Substances](Management-Substances#create-a-substance).
