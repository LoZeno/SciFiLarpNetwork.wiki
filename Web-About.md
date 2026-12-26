🇮🇹 [Versione italiana](Web-Informazioni) · [Back to the overview](Web-App)

# About

![Opening the About page](images/en/about-happy-path.webp)

Shows which version of the web app is running, who holds the copyright, and the licence. Organisers use it to check that a device runs the same release as the server.

Set up first: nothing. Anyone can open it, on any device, signed in or not.

![The About page](images/en/about-1-page.png)

## Open the page

Click **About** in the bar at the top of any player screen. While a character is signed in, it is next to **Sign out**.

![The About link next to Sign out](images/en/about-4-link-in-bar.png)

## What the page shows

| Part | What it is |
| --- | --- |
| **Product** | The name of the software |
| **Web client version** | The version of the screens in this browser |
| **Server version** | The version of the backend (the server) |
| **Copyright** | Who holds the copyright |
| **Licence** | The licence of the software, GPL-3.0-or-later |
| **Links** | **Source code**, **User guide** (this wiki) and **Licence text**. They open in a new tab and need the internet. |
| **Back** | Goes back to the screen you came from, or to [network selection](Web-Network-Selection) if you opened the page directly |

A version looks like `0.1.0+cb68800`: the release number, then the code of the exact build.

## When the versions differ

If the web client and the server come from different releases, the page warns that some screens may not work. Install the same release on both.

![The warning about different releases](images/en/about-2-different-releases.png)

## When the server is older than the About page

A server installed before the About page existed cannot tell its version. The page shows the **Server version** as **Unknown**. It warns that the server comes from an older release and not all features may work as expected. Install the same release on both.

![The warning about an older server](images/en/about-5-older-server.png)

## When the server cannot be reached

The page still shows the web client's version. It says **The server's information could not be loaded.** Click **Retry** once the server is running again.

![The server information could not be loaded](images/en/about-3-server-unavailable.png)

## Good to know

- Opened from a page of a signed-in character, it has the same bar and [**Navigation**](Web-App#move-around) as the other pages. Opened directly, or from a screen before sign-in, it is blue and has neither, so it never shows the character someone else left signed in.
- The page has no **Language** list. It keeps the language of the screen you came from.
- The venue may have no internet. Then the links do not open, but the rest of the page works.
