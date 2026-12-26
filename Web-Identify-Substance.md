🇮🇹 [Versione italiana](Web-Identifica-sostanza) · [Back to the overview](Web-App)

# Identify substance

![Scanning a substance card](images/en/web-identify-substance-happy-path.webp)

Find out what an [ingredient](Glossary#ingredient), a medicine, a toxin or a drug is by scanning its card or typing the code on it. Open the page with the **Identify substance** button on the [character home](Web-Character-Home), or from [**Navigation**](Web-App#move-around).

## Who can use it

The button is there only for characters with a skill that has one of two [game flags](Management-Talents-and-Skills#game-flags). The flag also decides which substances the character can identify:

| Game flag | What the character can identify |
| --- | --- |
| **Gives Chemical Identification** | Ingredients and medicines |
| **Gives Toxin Identification** | Ingredients, toxins and drugs |

A character with both flags can identify every substance.

When a game master has opened **Substance identification** or **Toxin identification** [to everyone](Management-Game-Settings#open-to-everyone), every character counts as having that flag.

## Scan a substance card

![The Identify substance page](images/en/web-identify-substance-1-start.png)

1. Click **Scan substance card**. The camera starts at once.
2. Hold the QR code of the card up to the camera. The substance appears as soon as the code is read.

![The substance card scanner](images/en/web-identify-substance-2-scanner.png)

If the camera does not start, close other apps that use it and check that the browser may use the camera. You can also pick a photo of the card with **Decode a QR code from an image on this device**. The QR code must be large and sharp in the photo.

## Type the code

When the QR code cannot be scanned, for example in bad light or without a camera, type the code instead.

1. Click **Type code**.
2. Type the **Code** printed on the back of the card, for example `7MJR-UKTX-YC5E`. Capital letters, spaces and hyphens do not matter.
3. Click **Identify**.

![Typing the code of a substance card](images/en/web-identify-substance-7-type-code.png)

A handheld scanner that works as a keyboard can be used here too: click **Type code**, then scan the QR code of the card.

## What the page shows

The substance opens in a panel on top of the page. Click **Close** to go back and identify another card.

![An identified substance](images/en/web-identify-substance-3-substance.png)

| Part | What it is |
| --- | --- |
| Title | The name of the substance. |
| Picture | The picture of the substance, if it has one. |
| **Type** | What kind of substance it is. |
| **Role** | **Ingredient**, **Medicine**, **Toxin** or **Drug**. |
| **Description** | What the substance looks like or is. |
| **Effect** | What the substance does in the game. |
| **Use mode** | How the substance is taken, for example **Injection**. |
| **Efficacy** | How strong the substance is. |
| **Expires on** | The day after which it no longer works. |
| **Close** | Closes the panel, so that you can identify another card. |

A part that the substance does not have is left out. The recipe, the cost, the rarity and the printed copies are never shown to players.

A toxin or a drug shows the same parts:

![An identified toxin](images/en/web-identify-substance-8-toxin.png)

On a phone the page looks like this:

![An identified substance on a phone](images/en/web-identify-substance-6-substance-phone.png)

## A card that is used up

When the organisers have [deactivated the card](Management-Substances#deactivate-a-copy), the page still shows the substance, with the notice **Used up**.

![A substance whose card is used up](images/en/web-identify-substance-4-used-up.png)

## When a card is refused

![A substance the character cannot identify](images/en/web-identify-substance-5-not-identifiable.png)

| Message | What it means |
| --- | --- |
| **You can't identify this substance.** | The character does not have the skill for this kind of substance, for example a toxin without **Gives Toxin Identification**. See [Who can use it](#who-can-use-it). |
| **This is not a substance.** | The card belongs to something else, such as an item, a datapad or a character. |
| **This code is not recognized.** | No card of the game has this code. A [network access card](Glossary#network-access-card) gives this message too. |

Click **Scan substance card** or **Type code** to try again.

## Good to know

- Identifying a substance uses nothing up: the card can still be used.
- Cards of an archived substance can still be identified.
- The substances are made up for the game. Nothing on this page is real medical advice.
- If the picture cannot be loaded, the page shows the rest of the substance without it.
- The organisers write the substances in the Management app: see [Substances](Management-Substances).
