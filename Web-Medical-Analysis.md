🇮🇹 [Versione italiana](Web-Analisi-medica) · [Back to the overview](Web-App)

# Medical analysis

![Analysing the blood sample of a character](images/en/web-medical-analysis-happy-path.webp)

Find out which [conditions](Glossary#condition) a character has by scanning their card, which stands for a blood sample. Or scan or type the [sample code](Glossary#sample-code) on a prop, to see which condition it shows. Open the page with the **Medical analysis** button on the [character home](Web-Character-Home), or from [**Navigation**](Web-App#move-around).

## Who can use it

The button is there only for characters with a skill that has the [game flag](Management-Talents-and-Skills#game-flags) **Gives Medical Analysis**. When a game master has opened **Medical analysis** [to everyone](Management-Game-Settings#open-to-everyone), every character can use it.

![The Medical analysis page](images/en/web-medical-analysis-1-start.png)

## Scan a character card or a sample

1. Click **Scan sample** and allow the camera.
2. Hold the QR code of the character's card in front of the camera. A sample code that is printed as a QR code works too.

The character can be anyone, also a retired or a dead one. Ask the player for their character card, not for their network access card.

![The scanner](images/en/web-medical-analysis-8-scanner.png)

Without a camera, there are two other ways:

- Choose a picture of the QR code under **Decode a QR code from an image on this device**.
- With a scanner that works as a keyboard, click the **Scanner input** field, scan the card, and click **Use code**.

A character card has no code to type.

## Type a sample code

1. Click **Type sample code**.
2. Type the **Sample code** written on the prop, for example `XK42` on a vial. A code has 3 to 16 letters and digits. Capital letters do not matter.
3. Click **Analyse**.

![Typing a sample code](images/en/web-medical-analysis-2-type-code.png)

## Wait for the result

The analysis takes some time, 30 seconds unless the game masters chose another [wait time](Management-Game-Settings). Stay on the page: leaving it stops the analysis. Click **Stop analysis** to give up.

![A running analysis](images/en/web-medical-analysis-3-running.png)

## The result

When the wait is over, the page shows the **Name** and the **Description** of the condition. Click **Close** to analyse another sample.

![The condition a sample shows](images/en/web-medical-analysis-4-condition.png)

For a character card, it shows every condition the character had when the analysis started. It never shows whose card it is.

![The conditions of a character](images/en/web-medical-analysis-9-character.png)

A character without conditions gives **The subject is healthy.**

![A healthy character](images/en/web-medical-analysis-10-healthy.png)

Any other QR code gives **This is not a blood sample.**, for example the one of an item card, or of a character card that was replaced.

![A code that is not a blood sample](images/en/web-medical-analysis-11-not-blood-sample.png)

When no condition has the sample code, the result is **Sample not recognized.**

![A sample that is not recognized](images/en/web-medical-analysis-5-not-recognized.png)

On a phone the page looks like this:

![The result on a phone](images/en/web-medical-analysis-6-condition-phone.png)

## When something goes wrong

![An analysis that was stopped](images/en/web-medical-analysis-7-stopped.png)

| Message | What it means |
| --- | --- |
| **This analysis was stopped. Start it again.** | The character started another analysis, for example on a second device. A character has one analysis at a time. |
| **Use 3 to 16 letters and digits for a sample code.** | The code is too short, or has other characters in it. Check it and type it again. |
| **Too many analyses. Wait a minute and try again.** | A character can start at most 10 analyses a minute. |
| A message with **Retry** | The result did not arrive. **Retry** asks for the result again; it does not start a new analysis. |

## Good to know

- An analysis uses nothing up: the same sample can be analysed again.
- The conditions are made up for the game. Nothing on this page is real medical advice.
- The organisers write the conditions and their sample codes in the Management app: see [Conditions](Management-Conditions#give-a-condition-sample-codes).
