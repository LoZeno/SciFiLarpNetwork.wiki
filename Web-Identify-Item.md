🇮🇹 [Versione italiana](Web-Identifica-oggetto) · [Back to the overview](Web-App)

# Identify item

![Scanning an item card](images/en/web-identify-item-happy-path.webp)

Find out what an in-game [item](Glossary#item) is by scanning its card or typing the code on it. Open the page with the **Identify item** button on the [character home](Web-Character-Home), or from [**Navigation**](Web-App#move-around).

Every character can use it.

## Scan an item card

![The Identify item page](images/en/web-identify-item-1-start.png)

1. Click **Scan item card**. The camera starts at once.
2. Hold the QR code of the card up to the camera. The item appears as soon as the code is read.

![The item card scanner](images/en/web-identify-item-2-scanner.png)

If the camera does not start, close other apps that use it and check that the browser may use the camera. You can also pick a photo of the card with **Decode a QR code from an image on this device**. The QR code must be large and sharp in the photo.

## Type the code

When the QR code cannot be scanned, for example in bad light or without a camera, type the code instead.

1. Click **Type code**.
2. Type the **Code** printed on the back of the card, for example `7MJR-UKTX-YC5E`. Capital letters, spaces and hyphens do not matter.
3. Click **Identify**.

![Typing the code of an item card](images/en/web-identify-item-7-type-code.png)

A handheld scanner that works as a keyboard can be used here too: click **Type code**, then scan the QR code of the card.

## What the page shows

The item opens in a panel on top of the page. Click **Close** to go back and identify another card.

![An identified item](images/en/web-identify-item-3-item.png)

| Part | What it is |
| --- | --- |
| Title | The name of the item. |
| Picture | The picture of the item, if it has one. |
| **Type** | What kind of item it is. |
| **Description** | What the item looks like or is. |
| **Effect** | What the item does in the game. |
| **Charges** | How many times it can be used. |
| **Expires on** | The day after which it no longer works. |
| **Close** | Closes the panel, so that you can identify another card. |

A part that the item does not have is left out. The cost, the rarity, the components and the printed copies are never shown to players.

On a phone the page looks like this:

![An identified item on a phone](images/en/web-identify-item-6-item-phone.png)

## A card that is used up

When the organisers have [deactivated the card](Management-Items#deactivate-a-copy), the page still shows the item, with the notice **Used up**.

![An item whose card is used up](images/en/web-identify-item-4-used-up.png)

## When a card is refused

![The card of something else](images/en/web-identify-item-5-not-an-item.png)

| Message | What it means |
| --- | --- |
| **This is not an item.** | The card belongs to something else, such as a datapad, a substance or a character. |
| **This code is not recognized.** | No card of the game has this code. A [network access card](Glossary#network-access-card) gives this message too. |

Click **Scan item card** or **Type code** to try again.

## Good to know

- Identifying an item uses nothing up: the charges stay the same.
- Cards of an archived item can still be identified.
- If the picture cannot be loaded, the page shows the rest of the item without it.
- The organisers write the items in the Management app: see [Items](Management-Items).
