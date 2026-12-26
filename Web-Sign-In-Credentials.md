🇮🇹 [Versione italiana](Web-Credenziali-di-accesso) · [Back to the overview](Web-App)

# Sign-in credentials

![Creating a username and password](images/en/sign-in-credentials-happy-path.webp)

How a player creates a username and password for a character, to sign in without scanning the [network access card](Management-Events#print-network-access-cards). This helps when the camera does not work, when the light is too low, or when the player prefers to type.

Set up first: the character needs a valid access card for today, as for the [network sign-in](Web-Network-Sign-In). The card proves who the character is; after that the username and password are enough.

## Create a username and password

1. Open the sign-in screen of a network the character has, and click **Create sign-in credentials**.

   ![Creating sign-in credentials](images/en/sign-in-credentials-1-form.png)

2. Give the access code: click **Scan access card** and hold the QR code on the front of the card up to the camera, or type the code from the back of the card in **Access code**. The QR code of the *character* card does not work here.
3. Type a **Username** of 3 to 32 characters. Spaces, accents and apostrophes are allowed, for example `K'tar Vos`. No two characters can have the same username.
4. Type a **Password** of 8 to 128 characters, and the same one again in **Confirm password**. The fields hide what you type.
5. Click **Create sign-in credentials**. The character is signed in, and its home opens.

From now on, the character can [sign in with the username and password](Web-Network-Sign-In#use-a-username-and-password) on every network it has.

## Change a username or a forgotten password

Create the credentials again, in the same way. The new username and password replace the old ones, which stop working at once. You can keep the same username.

Anyone signed in with the old username and password is signed out. Anyone signed in with the access card stays signed in.

## Error messages

![A username that is already used](images/en/sign-in-credentials-2-name-used.png)

After an error only the wrong field is emptied, so you do not type everything again.

| Message | What to do |
| --- | --- |
| **This access code is not recognised.** | The code is mistyped, belongs to another event, or a newer card was printed for the character. Check the code, or ask an organiser for a new card. |
| **Enter a username of 3 to 32 visible characters.** | Choose a longer or shorter username. |
| **This username is already used. Choose another one.** | Another character has it. Upper and lower case count as the same name. |
| **Enter a password of 8 to 128 characters.** | Choose a longer or shorter password. |
| **The passwords do not match. Enter them again.** | Type the same password in both fields. |
| **Too many sign-in attempts from this device. Wait a minute and try again.** | Wait a minute. Sign-ins and new credentials count together. |
| **The credentials could not be saved. Try again later.** | The server had a problem, and nothing changed. Try again. |

## Saved, but not signed in

![Credentials saved, sign-in refused](images/en/sign-in-credentials-3-saved.png)

**Done** with **Your sign-in credentials are saved.** and then **CREDENTIALS: INVALID** means the username and password are ready, but the character cannot sign in to this network now. The reason is under it; [Network sign-in](Web-Network-Sign-In#when-the-sign-in-is-refused) says what to do. Click **Back to sign in** to return.

## If a card or a password is stolen

Whoever holds a valid access card can create a username and password with it. **Printing a new card is not enough**: it stops the old card, but not a username and password already created with it. An administrator must do both:

1. [Print a new access card](Management-Events#print-network-access-cards) for the character.
2. Then click [Remove credentials](Management-Players-and-Characters#remove-sign-in-credentials) in the Management app.

Do it in this order, so the thief cannot create new credentials in between.

## Good to know

- Nobody can read a password, not even an administrator. Administrators and readers can see the username.
- The username and password also work at later events, without a new card, as long as the character is [registered](Management-Events#register-characters) for the day.
- The device is shared, so the browser does not offer to save the password.
