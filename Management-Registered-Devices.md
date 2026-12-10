🇮🇹 [Versione italiana](Gestione-Dispositivi-registrati) · [Back to the overview](Management-App)

# Registered devices

Players use the web app on the [devices](Glossary#device) you set up at the venue: computers, tablets and phones in a browser. A device opens only the [networks](Management-Networks) on its list. On this screen you give out the **registration codes** that register new devices, and you see, change and remove the devices already registered.

Create the [networks](Management-Networks) and choose the default one first. Open the screen with **Registered devices** in the navigation list.

![The Registered devices screen](images/en/devices-1-list.png)

## The controls

| Control | What it does |
| --- | --- |
| Device list | Every registered device in name order: its **Name**, its **Networks** in their theme colours, when it was **Registered**, and who **Registered by**. A disabled network is dimmed and marked **(Disabled)**. |
| **Edit networks** | Changes which networks the device opens. |
| **Unregister** | Removes the device. |
| **Issue registration code** | Makes a code that registers one new device. |
| Unused registration codes | The codes not used yet and not expired, with their **Networks**, who **Issued by** them, and when they **Expires**. The code itself is never shown again. |
| **Cancel code** | Stops the code from working. |

[Readers](Glossary#reader) see both lists but none of the buttons.

## Register a new device

1. Click **Issue registration code**.
2. Click the networks the device should open. A selected network is shown in a brighter version of its colour, with a check mark. The [default network](Glossary#default-network) is selected at the start. At least one network must stay selected. The advice under the buttons helps you choose:
   - **Public terminals** should all have the default network.
   - A group's **internal devices** should have only the group's network.
   - A group's **public interface devices** should have the default network and the group's network.

   ![Choosing the networks of a new code](images/en/devices-2-issue-code.png)

3. Click **Issue code**. The code appears, for example `4HT4-WJGQ`, with the time it expires and its networks.

   ![The registration code](images/en/devices-3-issued-code.png)

4. Type the code on the device, or click **Copy** and send it to whoever is at the device. **The code is shown only now**: after **Close** you cannot see it again.
5. On the device, open the web app and register it with the code and a name. See [Device registration](Web-Device-Registration).

The device then appears in the list, registered by the administrator who issued the code. Its code leaves the unused list.

A code works **once** and lasts **10 minutes**. It only registers a device: it gives no other access. If it expires, issue a new one.

## Cancel a code

Click **Cancel code** beside it. A device that tries the code is told it was already used or cancelled. Do this when a code was given to the wrong person, or is no longer needed.

## Change a device's networks

1. Click **Edit networks** on the device's row.
2. Click networks to select or clear them. At least one must stay selected.

   ![Changing a device's networks](images/en/devices-4-edit-networks.png)

3. Click **Save**.

The device's own screen shows the new networks the next time it opens. A [disabled](Management-Networks#disable-or-enable-a-network) network is not in the dialog, but it stays on the device's list: the device opens it again when the network is enabled.

## Unregister a device

1. Click **Unregister** on the device's row.
2. Confirm.

   ![Confirming that a device is unregistered](images/en/devices-5-unregister.png)

The device can no longer open any network, and its name is free again. **This cannot be undone**: to use the device again, register it with a new code.

Unregister a device when it is lost or stolen, when it leaves the game, or when someone may have copied its registration to another browser.

## Good to know

- If someone else removed the device or the code at the same time, the screen reloads and says so. Nothing is lost.
- If someone else changed the same device at the same time, the dialog says so and keeps your choice: click **Save** again to keep it, or **Cancel** to see their change.
- If a network was disabled while you were choosing, the screen says so and reloads.
