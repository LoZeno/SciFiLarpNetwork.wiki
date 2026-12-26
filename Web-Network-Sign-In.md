🇮🇹 [Versione italiana](Web-Accesso-alla-rete) · [Back to the overview](Web-App)

# Network sign-in

![Signing in by scanning an access card](images/en/network-sign-in-happy-path.webp)

How a player signs a character in to one [network](Management-Networks) on a [registered device](Web-Device-Registration), with the access code of the character's [network access card](Management-Events#print-network-access-cards), or with the [username and password](Web-Sign-In-Credentials) the character created.

Set up first: [Network selection](Web-Network-Selection), and for each character an [event](Management-Events) with today's [day](Management-Events#add-the-days), the character [registered](Management-Events#register-characters) for it, and a [printed access card](Management-Events#print-network-access-cards).

## Sign in

1. Open a network from [Network selection](Web-Network-Selection). Its sign-in screen opens.

   ![The sign-in screen of a network](images/en/network-sign-in-1-screen.png)

2. Click **Scan access card**. The camera starts at once.

   ![The access card scanner](images/en/network-sign-in-3-scanner.png)

3. Hold the QR code on the front of the access card up to the camera. The character signs in as soon as the code is read; there is no button to click.
4. The [character home](Web-Character-Home) opens, in the network's colours, with the character's title and name.

   ![A signed-in character](images/en/network-sign-in-4-home.png)

If the camera does not start, close other apps that use it and check that the browser may use the camera. You can also pick a photo of the card with **Decode a QR code from an image on this device**, or type the code instead.

Only one way to sign in is open at a time. Opening another one closes it, and stops the camera.

## Type the access code

Use this when the card cannot be scanned.

1. Click **Type access code**. The **Access code** field opens.

   ![Typing the access code](images/en/network-sign-in-7-type-code.png)

2. Type the code from the back of the access card, for example `K7QM-3XRP-W9TD`. Upper or lower case, spaces and dashes do not matter. The field hides what you type.
3. Click **Sign in**. The character's home opens.

## Use a username and password

Use this when the character has already [created its sign-in credentials](Web-Sign-In-Credentials). It needs no card.

1. Click **Use username and password**. The **Username** and **Password** fields open.

   ![Signing in with a username and password](images/en/network-sign-in-8-password.png)

2. Type both. Upper or lower case does not matter in the username, but it does in the password.
3. Click **Sign in**. The character's home opens.

A character without a username and password creates them with **Create sign-in credentials**, at the bottom: see [Sign-in credentials](Web-Sign-In-Credentials).

## When the sign-in is refused

![A refused sign-in](images/en/network-sign-in-2-refused.png)

A refused sign-in shows **CREDENTIALS: INVALID** and the reason:

| Reason | What to do |
| --- | --- |
| **This access code is not recognised.** | The code is mistyped, belongs to another event, or a newer card was printed for the character (the new card replaces the old code). Check the code, or [print a new card](Management-Events#print-network-access-cards). |
| **This username or password is not recognised.** | One of them is mistyped, or they were replaced or removed. If the password is forgotten, [create new credentials](Web-Sign-In-Credentials#change-a-username-or-a-forgotten-password) with the access card. |
| **This character or its player is not Active.** | The character is Retired, Dead or archived, or its player is inactive. See [Players and Characters](Management-Players-and-Characters). |
| **This character is not registered for today's game day.** | The event has no day for today, or the character is not [registered](Management-Events#register-characters) for it. |
| **This character cannot use this network.** | The character does not have this network. Change its [networks](Management-Players-and-Characters#networks-and-inboxes-of-a-character), or open another network. |

**Error** with **Too many sign-in attempts from this device. Wait a minute and try again.** means too many tries in a short time. Wait a minute.

After every failed try, the access code and the password are cleared, because the device is shared. The username stays.

## Sign out

Sign out before leaving the device, because the next player uses the same one.

1. Click **Sign out**, at the right of the bar with the network's name. There is no confirmation. The character's page closes at once.
2. The network's sign-in screen opens and says **You have signed out.**

   ![After signing out](images/en/network-sign-in-9-signed-out.png)

The browser's back button does not bring the character's page back.

If the server cannot be reached, the page says **Sign-out failed. You are still signed in.** The character stays hidden, but is still signed in on this device. Click **Retry** until the sign-in screen opens.

![A failed sign-out](images/en/network-sign-in-10-sign-out-failed.png)

## When the session ends

![The session has ended](images/en/network-sign-in-5-session-ended.png)

A character stays signed in until one of these happens:

- the player [signs out](#sign-out);
- the [game day](Glossary#game-day) ends (at 06:00 by default);
- the sign-in screen of any network opens on the same device, for example with the browser's back button: a device has only one signed-in character at a time;
- the network is disabled or taken off the device's list;
- the character loses the network, is Retired, Dead or archived, its player is made inactive, or it is unregistered from the game day;
- a new [access card](Management-Events#print-network-access-cards) is printed for the character: this also signs out anyone using the old card, but not anyone who signed in with a username and password;
- the character's [username and password](Web-Sign-In-Credentials) are replaced or removed: this signs out anyone who signed in with them.

Except after signing out, the character's page then goes back to the sign-in screen, at the latest when the page is opened again or its tab is shown again. The screen shows **Warning** and **Your session has ended. Sign in again.**

If the character signs in to another network in a second tab, the first tab opens the home of that network when it is shown again.

Signing in or out on one device does not sign the character out of another device.

## Network not found

![A network that is not on the device](images/en/network-sign-in-6-not-found.png)

**Error** with **Network not found** means the address names a network that is not on this device's list, or that was disabled. Click **Choose another network**.

## Good to know

- The game day runs from 06:00 to 06:00, so a sign-in at 02:00 on Sunday still belongs to Saturday's game day. The server administrator can change the hour with the `Events:GameDayEndsAt` setting (for example `05:00`). The server's own clock and time zone decide.
- An access code works only on the days of its event. A character with no card for today's event can sign in only with a [username and password](Web-Sign-In-Credentials), and must still be registered for the day.
- Use the **Language** list at the top right to change the language before signing in. Once a character is signed in, the language cannot be changed.
