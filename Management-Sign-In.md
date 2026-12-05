🇮🇹 [Versione italiana](Gestione-Accesso) · [Back to the overview](Management-App)

# Signing in

When the app starts, only the **Backend connection** panel on the left can be used. You must sign in and connect before any screen appears.

![The app before signing in](images/en/sign-in-1-empty.png)

## The controls

| Control | What it does |
| --- | --- |
| **API address** | The address of the backend. The usual value is `http://localhost:5000/api`. Change it only if your backend runs on another computer or port. A backend on another computer must use `https://`. |
| **Administrator account** | Your user name. |
| **Password** | Your password. The characters are hidden. |
| **Sign in** | Checks your user name and password with the backend. |
| **Language** (the box next to Sign in) | Switches the whole app between **English** and **Italiano**. You can change it at any time, even when signed in. |
| Status line (under the buttons) | Tells you what is happening, for example "Sign in to continue." or an error. |
| **Navigation** | The list of screens. It stays empty until you connect. |

The app remembers the API address and the language for the next time.

## How to sign in

1. Check the **API address**.
2. Type your user name in **Administrator account**.
3. Type your password in **Password**.

   ![User name and password typed in](images/en/sign-in-2-filled.png)

4. Click **Sign in**. The user name and password boxes fold away and you see **Administrator: *your name*** in green. **Sign in** becomes **Sign out**, and a **Connect** button appears.

   ![Signed in, before connecting](images/en/sign-in-3-signed-in.png)

5. Click **Connect**. The navigation list drops down with one entry for each screen you can use, and the button changes to **Reconnect**.

   ![Connected: the navigation list is open](images/en/sign-in-4-connected.png)

6. Click an entry in the **Navigation** list to open that screen.

## Other buttons

- **Reconnect** reloads the navigation list from the backend. Use it after the backend was restarted, or if a screen says the connection was lost.
- **Sign out** ends your session. The navigation list folds away and every screen closes. The session also ends by itself after a while; when that happens, sign in again.

## If something goes wrong

- **"Sign in to continue."** after clicking Sign in: the user name or the password is wrong. Type them again.
- **"The network service is unavailable"**: the backend is not running, or the API address is wrong.
- **Forgotten password**: another administrator cannot see it. The person who runs the backend can reset it.
