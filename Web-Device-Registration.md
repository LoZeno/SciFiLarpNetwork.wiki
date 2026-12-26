🇮🇹 [Versione italiana](Web-Registrazione-del-dispositivo) · [Back to the overview](Web-App)

# Device registration

![Registering a device with a code](images/en/device-registration-happy-path.webp)

Players use the web app on the **devices** you set up at the venue: computers, tablets and phones in a browser. Before a browser can show the web app, it must be **registered** as a device with a **registration code**. The code decides which [networks](Management-Networks) the device opens. A device opens only the networks on its list, so a faction's terminal cannot show another faction's network.

Every page of the web app first checks the device. A browser that is not registered goes straight to the **Register this device** screen.

## Register a device

1. In the Management app, an [administrator](Glossary#administrator) issues a registration code with the networks this device should open. See [Registered devices](Management-Registered-Devices#register-a-new-device).
2. Open the web app in the device's browser. The **Register this device** screen opens.
3. Type the **Registration code**, for example `UXWU-7GBY`. Upper or lower case, spaces and dashes do not matter.
4. Type the **Device name**: 1 to 64 characters, for example `Hangar kiosk`. Each device needs a different name. The name cannot be changed later.

   ![The registration code and the device name](images/en/device-registration-1-code.png)

5. Click **Register**. **Register** stays off until both fields are filled.
6. The screen shows **Done** and **Device registered.** Click **Continue** to open [network selection](Web-Network-Selection).

   ![The device is registered](images/en/device-registration-3-registered.png)

No administrator account or password is ever typed on the device.

### When the code is refused

The screen shows **Error** and the reason, above the form:

![A code that is not valid](images/en/device-registration-2-wrong-code.png)

| Message | What to do |
| --- | --- |
| **This registration code is not valid. Check it and try again.** | Check the code for typing mistakes. |
| **This registration code was already used or cancelled. Ask an administrator for a new one.** | Ask for a new code. |
| **This registration code has expired. Ask an administrator for a new one.** | Codes last 10 minutes. Ask for a new code. |
| **Too many registration attempts from this device. Wait a minute and try again.** | Wait a minute. A device can try 10 codes a minute. |
| **A selected network no longer exists or was disabled. Reload the screen.** | Every network of the code was disabled after it was issued. Ask for a new code. |

## See a registered device

Open `/device-registration` in the browser of a registered device, for example `http://your-server/device-registration`. The screen shows the device's name and its networks. Click **Continue** to open [network selection](Web-Network-Selection).

![A registered device](images/en/device-registration-4-registered-device.png)

Only an administrator can change a device's networks, in the Management app: see [Change a device's networks](Management-Registered-Devices#change-a-devices-networks).

A [disabled](Management-Networks#disable-or-enable-a-network) network stays on the device's list, but the device does not open it and the screen does not show it. When you enable the network again, the device opens it again.

## Good to know

- The registration is stored in the browser as a cookie. It lasts 400 days and renews every time the device is used. Clearing the browser's cookies or data, or using a private window or another browser, removes the registration: register the device again with a new code, and remove the old one in [Registered devices](Management-Registered-Devices#unregister-a-device).
- If the device's registration was removed in the Management app, the device must be registered again with a new code.
- Use the **Language** list at the top right to change the language of the screen.
