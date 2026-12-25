![XController: your phone as a PC game controller](images/banner.png)

# XController

Turn your Android phone into a game controller for your Windows PC. It connects over Wi-Fi or a USB cable, and your PC sees a standard game controller. Up to four phones can play at once.

### [⬇ Download for Windows](https://github.com/Aryan9059/XController/releases/latest/download/XController.exe)

One file, about 73 MB. Nothing else to download. Then get the phone app [on Google Play](https://play.google.com/store/apps/details?id=com.jeblabs.xcontroller).

| You need | |
| --- | --- |
| **PC** | Windows 10 or 11, 64-bit |
| **Phone** | Android 9 or newer |
| **Connection** | The same Wi-Fi, a phone hotspot or a USB cable |

## Set up

![Open both. Play. The phone app beside the Windows app, which says Connected.](images/connect.png)

1. **Set up the PC, once.** Open `XController.exe` and click **Install driver**. Choose **Yes** when Windows asks.
2. **Get the phone app.** Install XController from [Google Play](https://play.google.com/store/apps/details?id=com.jeblabs.xcontroller) and open it.
3. **Tap your PC.** With both on the same Wi-Fi, your PC appears under **Nearby PCs**.
4. **Play.** Leave the PC app open and start any game that supports Xbox controllers.

> [!NOTE]
> If Windows says it protected your PC, click **More info**, then **Run anyway**. The app isn't code-signed yet, so Windows doesn't recognize it.

### Play over USB

![Plug in for the lowest lag. A tablet connected to a laptop by cable.](images/usb.png)

For the lowest lag, connect a cable and turn on **USB tethering** on your phone. Your PC then appears with a **USB** tag. Tethering can use your mobile data, so turn mobile data off if you don't want that.

## Controls

| Control | How to use it |
| --- | --- |
| **Sticks** | Touch and drag. Let go and quickly touch again to press the stick in (L3, R3). |
| **Triggers** (LT, RT) | Press for a full pull. Slide your finger up to ease off. |
| **D-pad, bumpers, A B X Y** | Work like on any controller. |
| **Middle buttons** | The arrows are Back and Start. The logo between them is Home. |
| **Status**, at the top | Shows your player number. Tap it to disconnect. |

## Make it yours

| | |
| --- | --- |
| <img src="images/players.png" alt="Four phones playing on one PC" width="400"> | <img src="images/tilt.png" alt="A phone turned like a steering wheel" width="400"> |
| **Four players.** Each phone is its own controller, with its own vibration. | **Tilt and gyro.** Steer by turning the phone, or use it to fine-tune your aim. |
| <img src="images/layout.png" alt="Resizing the buttons in the layout editor" width="400"> | <img src="images/colors.png" alt="Controllers in green, orange, blue and pink" width="400"> |
| **Your layout.** Move and resize every control. | **Your color.** Pick one in Settings. |

## Something not working?

| Problem | Try this |
| --- | --- |
| **The PC isn't in the list** | Click **Allow** in the PC app, then refresh on the phone. You can also type the address shown in the PC app into **Manual connection**. |
| **You're on guest or public Wi-Fi** | These often stop devices from seeing each other. Use a hotspot or USB instead. |
| **The driver is missing** | Click **Install driver**. If the message stays, restart your PC. |
| **The game doesn't see the controller** | Press `Win + R`, type `joy.cpl` and press Enter. The controller listed there should react when you touch the phone. |

There is no pairing code: while the PC app is open, any phone on your network with XController can connect. Close it when you aren't playing.

Still stuck? [Open an issue](https://github.com/Aryan9059/XController/issues) or email [hello@jeblabs.com](mailto:hello@jeblabs.com).

---

Made by [Jeb Labs](https://jeblabs.com) · [Website](https://jeblabs.com/xcontroller)

XController is not affiliated with or endorsed by Microsoft. It includes the [ViGEmBus](https://github.com/nefarius/ViGEmBus) driver by Nefarius. All licenses are in the PC app: right-click its tray icon and choose **Third-party notices**.
