🇮🇹 [Versione italiana](Web-Registrazione-del-dispositivo) · [Home](Home)

# Device registration

Players use the web app on the **devices** you set up at the venue: computers, tablets and phones in a browser. Before a browser can show the web app, an administrator must **register** it as a device and choose which [networks](Management-Networks) it opens. A device opens only the networks on its list, so a faction's terminal cannot show another faction's network.

Every page of the web app first checks the device. A browser that is not registered goes straight to the **Register this device** screen.

## Register a device

1. Open the web app in the device's browser. The **Register this device** screen opens.
2. An administrator types the **Administrator account** and **Password** and clicks **Sign in**. Only [administrators](Glossary#administrator) can register devices: a [reader](Glossary#reader) is refused and signed out at once.

   ![The administrator signs in](images/en/device-registration-1-sign-in.png)

3. Type the **Device name**: 1 to 64 characters, for example `Cargo bay terminal`. Each device needs a different name. The name cannot be changed later.
4. Click the networks this device opens. A selected network has a check mark and a thick white outline; the others are dimmed. For a new device the [default network](Glossary#default-network) is already selected. Each button has the colours of its network's theme.

   ![The device name and two selected networks](images/en/device-registration-2-form.png)

5. Click **Register**. **Register** stays off until the device has a name and at least one network.
6. The screen says **Device registered.** and signs the administrator out. Click **Continue** to open the web app.

   ![The device is registered](images/en/device-registration-3-registered.png)

**Cancel** signs the administrator out and goes back to the sign-in.

### Which networks to choose

The screen gives this advice under the networks:

- **Public terminals** should all have the default network.
- A group's **internal devices** should have only the group's network.
- A group's **public interface devices** should have the default network and the group's network.

If no default network is set, the screen says **No default network is set.** If no network is enabled, it says so, and you cannot register the device: enable a network in the Management app first.

## Change a device's networks

1. Open `/device-registration` in the browser of a registered device, for example `http://your-server/device-registration`.
2. An administrator signs in. The screen is now called **Change this device's networks** and shows the device's name. The name cannot be changed here.
3. Click networks to select or clear them, then click **Save**. The screen says **Networks saved.**

![A registered device's networks](images/en/device-registration-4-registered-device.png)

**Cancel** signs the administrator out and opens the web app.

A [disabled](Management-Networks#disable-or-enable-a-network) network stays on the device's list, but the device does not open it and the screen does not show it. When you enable the network again, the device opens it again.

## Good to know

- **Never let the browser save the administrator password on a device.** Players use these browsers. If the browser offers to save it, say no. On venue terminals, turn off password saving in the browser settings.
- The registration is stored in the browser as a cookie. It lasts 400 days and renews every time the device is used. Clearing the browser's cookies or data, or using a private window or another browser, removes the registration: register the device again, with a new name.
- If someone else changes the same device at the same time, the screen says so, keeps your choice and reloads: click **Save** again.
- If the device's registration was removed, the screen says **This device's registration was removed. Register it again.**
- The administrator is signed out after registering, after **Cancel**, and when the screen is left, so the device never keeps an administrator signed in.
- Use the **Language** list at the top right to change the language of the screen.
