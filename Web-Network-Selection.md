🇮🇹 [Versione italiana](Web-Selezione-della-rete) · [Back to the overview](Web-App)

# Network selection

![Choosing a network](images/en/network-selection-happy-path.webp)

The first screen players see on a [registered device](Web-Device-Registration). It shows the [networks](Management-Networks) this device opens, so the player can pick one.

Set up first: [Networks](Management-Networks) and [Device registration](Web-Device-Registration).

## Choose a network

1. Open the web app in the device's browser, for example `http://your-server/`. The **Choose a network** screen opens.

   ![The networks of a device](images/en/network-selection-1-networks.png)

2. Click a network.
3. The network's sign-in screen opens, with its name on a bar in its colour, over its background picture.

   ![The sign-in screen of one network](images/en/network-selection-2-sign-in.png)

   Sign a character in there: see [Network sign-in](Web-Network-Sign-In). Click **Choose another network** to go back to the list.

## What the screen shows

| Shown | Why |
| --- | --- |
| One tile per network | Only the device's [enabled](Management-Networks#disable-or-enable-a-network) networks. A disabled network is hidden until you enable it again. |
| The order | The [default network](Glossary#default-network) first, then the others by name. |
| The picture on a tile | The network's uploaded background picture. A network without one shows its theme's picture. |
| The colour of the name bar | The colour of the network's theme. |

A device with **only one** network skips this screen and opens that network straight away. Its screen has no **Choose another network** link.

## When something is wrong

![A device with no open networks](images/en/network-selection-3-no-networks.png)

A problem shows **Warning** when there is nothing to open, or **Error** when something failed, then the message:

| Message | What to do |
| --- | --- |
| **This device has no open networks. Ask an organizer.** | Every network of the device is disabled. Enable one in [Networks](Management-Networks#disable-or-enable-a-network), or change the device's networks in [Registered devices](Management-Registered-Devices#change-a-devices-networks). **Open the registration screen** shows the device's name. |
| **Network not found** | The address names a network that is not on the device's list, or that was disabled. Click **Choose another network**. See [Network sign-in](Web-Network-Sign-In#network-not-found). |
| An error with **Retry** | The server could not be reached. Click **Retry**. |

A browser that is not registered goes to the **Register this device** screen instead.

## Good to know

- Each network has its own address, `/networks/<network code>/sign-in`. You can bookmark it on a device, but the device still opens only the networks on its list.
- Use the **Language** list at the top right to change the language of the screen.
