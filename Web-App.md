🇮🇹 [Versione italiana](App-web)

# Web app user guide

The web app is what players use during the event. It runs in a browser, on the computers, tablets and phones that the organisers set up at the venue. A player chooses an in-game network and signs a character in with its access card, or with a username and password.

The web app is still being built. Device registration, network selection, network sign-in, sign-in credentials, the character home, the contacts and the About page are ready. The other features a character opens from its home are not ready yet.

Like the [Management app](Management-App), the web app talks to the **backend** (the server), so the backend must be running.

![The sign-in screen of a network](images/en/network-sign-in-1-screen.png)

## Screens

| Screen | Who uses it | What it is for |
| --- | --- | --- |
| [Device registration](Web-Device-Registration) | Organisers, once per device | Registers the browser with a code, which decides the networks it opens |
| [Network selection](Web-Network-Selection) | Players | Choose one of the device's networks |
| [Network sign-in](Web-Network-Sign-In) | Players | Sign a character in, by scanning its access card, typing its code, or with a username and password, and sign it out |
| [Sign-in credentials](Web-Sign-In-Credentials) | Players | Create or replace a character's username and password with its access card |
| [Character home](Web-Character-Home) | Players | See who is signed in, the character's inbox address and the features it can open |
| [Contacts](Web-Contacts) | Players | Keep the inbox addresses of other people, with a name and notes |
| [About](Web-About) | Anyone | See the versions of the web app and the server, the copyright and the licence |

A device with only one network skips network selection.

## Before the event

The web app needs data from the Management app. Prepare it in this order:

1. Create the [networks](Management-Networks), with their themes and background pictures.
2. Create the [players and characters](Management-Players-and-Characters) and give each character its networks.
3. Create the [event](Management-Events), add its days and register the characters.
4. [Print the network access cards](Management-Events#print-network-access-cards) and hand them out.
5. Issue a registration code for each device in [Registered devices](Management-Registered-Devices#register-a-new-device), then [register the device](Web-Device-Registration#register-a-device).

## The look of the screens

Each network has its own colours and background, from its [theme](Management-Networks#the-themes). Screens that do not belong to one network, such as device registration and network selection, are blue.

## Language

The web app is in English and Italian. The **Language** list is at the top right of device registration, network selection, network sign-in and sign-in credentials. Once a character is signed in, the language cannot be changed.
