🇮🇹 [Versione italiana](Gestione-Reti) · [Back to the overview](Management-App)

# Networks

**Networks** are the in-game computer networks of your setting: for example one for each government, faction or planet. Characters belong to networks, news stories are published on a network, and players choose a network when they use the web app.

One network is the **default network**. Every PC always has it, and so does every NPC that was not removed from it. Characters can also have other networks, called **group networks** (see [Networks and inboxes of a character](Management-Players-and-Characters#networks-and-inboxes-of-a-character)). Create the networks and choose the default one **before** you create characters. Open the screen with **Networks** in the navigation list.

![The Networks screen](images/en/networks-1-list.png)

## The controls

| Control | What it does |
| --- | --- |
| **Search** | Filters the list by name or code as you type. |
| **Show disabled** | Also shows disabled networks. They are marked **(Disabled)**. |
| Network list | Every network, with its code in square brackets. The default network is marked **(Default)**. |
| **New** | Creates a network. |
| **Edit** | Opens the selected network for changes. |
| **Make default** | Makes the selected network the default one. The old default stops being the default, but characters with an open inbox in it, or with something in their [Storage](Web-Storage) there, keep it as a group network. |
| **Disable** / **Enable** | Disables the selected network, or enables it again. |

If no network is the default, a warning above the list tells you to choose one.

![A network selected](images/en/networks-2-selected.png)

## Create a network

1. Click **New**. The New network dialog opens.
2. Type the **Code**: 1 to 32 lower-case letters, digits and hyphens, for example `core-worlds`. **The code cannot be changed later.**
3. Type the **Name** and, if you want, a **Description** (up to 2,000 characters).
4. Choose a **Theme**: Blue, Red, Green, Yellow, Amber, Grey or Purple (see [The themes](#the-themes)). A small square beside each name shows the theme's colours. The theme sets the colours and the background that players see on this network, and the dialog shows that background under **Background image**.
5. If you want your own background picture, click **Choose image…** and pick a PNG, JPEG or WebP file (up to 2 MB and 4096 × 4096 pixels). It replaces the theme's background, and the dialog shows your picture instead. **Remove image** goes back to the theme's background.

   ![The New network dialog](images/en/networks-3-new.png)

6. Click **Save**.

## Change a network

1. Select the network in the list.
2. Click **Edit**. You can change everything except the code, which is shown but cannot be typed in. The dialog shows the network's own background image, or the theme's background if it has none.

   ![The Edit network dialog](images/en/networks-4-edit.png)

3. Click **Save**.

## The themes

Each theme has a background picture: a metal plate, a coloured grid and a disc with an emblem. A network without its own background image shows its theme's picture, so a new network looks finished from the start.

| Theme | Emblem on the disc |
| --- | --- |
| Blue | A four-pointed star |
| Red | A phoenix with its wings spread |
| Green | A heavy cogwheel |
| Yellow | Three nested octagons |
| Amber, Grey, Purple | A four-pointed star, like Blue, in their own colours |

## Choose the default network

1. Select the network.
2. Click **Make default** and confirm.

   ![Confirming the new default network](images/en/networks-5-make-default.png)

The default network must be enabled.

Every PC, and every NPC that has the default network, now has the new default network. Changing the default never closes an inbox or a Storage: a character with an open inbox in the old default, or with folders or files in its [Storage](Web-Storage) there, keeps that network as a group network, with its inbox, messages and files. A character that an administrator had already removed from the network does not get it back. The confirmation tells you how many characters keep it, each counted once, for example *3 characters keep the current default as a group network, so their inboxes and Storages stay open.* When there are none, it does not mention them.

## Disable or enable a network

1. Select the network.
2. Click **Disable** and confirm.

   ![Confirming that a network is disabled](images/en/networks-6-disable.png)

A disabled network keeps its characters, news and history, but it can no longer be chosen for new characters or new stories. The default network cannot be disabled: make another network the default first. To enable a network again, tick **Show disabled**, select it and click **Enable**.

Networks are never deleted.
