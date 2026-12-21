<p>
  <img src="images/mousemojo-dark.webp" alt="MouseMojo: Buttons &amp; gestures of a Logitech G502 X Plus (dark design)" width="100%">
</p>
<p>
  <img src="images/mousemojo-light.webp" alt="MouseMojo: Buttons &amp; gestures of an Elecom Huge Plus trackball" width="100%">
</p>
<p>
  <img src="images/mousemojo-ring.webp" alt="MouseMojo: MojoRing with quick actions" width="100%">
</p>

This is MouseMojo, an app which lets you freely remap button combinations, OS actions and more to any button of your mouse.

I know that there exists already a lot of similar SW, but from what I have seen most of them lack on several points, e.g.:

* Some do not allow any gesture possibilities: E.g. some only allow wheel-gestures, some only swipe gestures, multiple swipe-gestures are often not supported.
* You have to use different SW for different mouse vendors, as each vendor has its own SW with its own disadvantages.
* Some applications do not support chords, and most of them do not support chords in combination with gestures.
* Most applications cannot simulate pinch-zoom.
* etc.

This SW tries to solve it for all mice, with that you can e.g. configure a simple 5 button mouse like the Logitech M590 (Left, Right, Middle, Forward, Back) for following 15 actions:

* Screenshot, Mission Control, Show Desktop, Look Up, Spotlight, Pinch Zoom, CMD+C, CMD+V, browser tab control (next, previous, close, new tab), Window management (left/right/maximize)

It also wants to support Trackballs, like Elecom, and also has specific functions for it like a scroll-button (which lets you scroll with the ball while holding the button).

## List of available functions:

* Modification of Pointer/Scroll speed and acceleration, Pinch-Zoom, horizontal scrolling, smooth-scrolling, endless-scrolling, RGB control (depends on the mouse), OS actions (like mute, volume up, window left/right, etc.), Macros, open app, run command, freely configurable Swipe and Wheel gestures, configurable Ring with quick actions, etc.

## Tested Devices (with example profiles):


There are already some devices tested, see the list below. Simpler Mice should just work. If you have a mouse with a special protocol there is the possibility to use the Mouse Wizard: It records your mouse-inputs, and can based on that change the way it communicates with the mouse or it can send a report to the App maker so that he can adapt the mouse detection based on that.
Already tested mice with example profiles are:

* Corsair Ironclaw Wireless SE (Bluetooth, USB dongle, USB cable)
* Corsair M65 RGB Ultra
* Elecom Huge Plus (Bluetooth, USB dongle, USB cable)
* Kensington Slimblade Pro (Bluetooth, USB dongle, USB cable)
* Keychron Nape Pro (Bluetooth, USB dongle, USB cable)
* Logitech G402
* Logitech G502 X Plus (USB dongle, USB cable)
* Logitech M585/M590 (Bluetooth)
* Logitech MX Ergo S (Bluetooth, USB dongle)
* Logitech MX Master 3S (Bluetooth)
* Nulea Trackball (Bluetooth, USB dongle)
* ProtoArc EM06 (Bluetooth, USB dongle, USB cable)
* Razer Basilisk X HyperSpeed (Bluetooth)
* Razer DeathAdder Essential (USB cable)
* Elecom Deft Pro Trackball (Bluetooth, USB dongle, USB cable)

If you want to test it out, you can use the free test version here (macOS/Windows/Linux): [Beta Test Version](https://github.com/mousemojo/MouseMojo/releases/tag/v0.9.1-beta)

PS: There is also a HW dongle planned, which runs the app if you do not want / cannot install SW on your machine. Let me know if you’re interested in it.

## How to:

* Connect your mouse, it should be shown under “Detected mouse devices” and under “Status on this computer” as “taken over”.
* Choose under “Detected mouse devices” the profile to be used for this mouse, or under “Manage profiles” assign the mouse to a profile.
* Go to “Buttons & Gestures” and check if all your buttons can be detected. Move them on the graphic to fit your actual mouse. Configure the actions as you like.
  * If some buttons are not connected, go to “Mouse wizard” and follow the instructions. If the buttons are still not connected, you can send the report to MouseMojo and the app will be adapted accordingly.


macOS 13 / Windows 11 or later recommended. For proper use disable similar SW like X-Mouse Button Control, SteerMouse, Elecom Mouse Assistant, etc., there might be issues when they are working simultaneously.

## Restrictions:

* Mac/Win: Ironclaw Profile Up/Down reallocation does not work over BT.
* Mac/Win: Ironclaw LED Control does not work over BT.
* Mac/Win/Linux: The scroll button on the EM06 gets not recognized unless the firmware of the EM06 is adapted (contact MouseMojoHQ@gmail.com).
* Mac/Win/Linux: The lower middle button of the EM06 needs to be mapped to CTRL+UP in the EM06 SW.
* Win: Elecom Huge Plus in BT needs to have CTRL+F10, CTRL+F11, CTRL+F12 configured from the Elecom Mouse Assistant in HW Mode.
* Mac/Win/Linux: Nape Pro nees to be configured like that in the on-board storage: M1 -> Left-Click, M2 -> Right-Click, 01 -> Back, 02 -> Middle-Click, 03 -> Forward, 04 -> CTRL+F12
* Win: USBPcap needs to be installed if the mouse has 6 or more buttons and does not support HID++ or does not have on-board storage. From the already tested mice these are affected: Elecom Huge Plus (USB+Dongle), Logitech G502 X Plus (USB+Dongle), Corsair Ironclaw Wireless SE (BT). 
* Mac/Win/Linux: Smooth Scrolling might scroll multiple pages in pdf viewers, for that you can assign Smooth-Scrolling ON/OFF as key binding.
* Win: The Windows App is not yet signed. (Click More info → Run anyway to start the installation)
* Mac: If there is a "opening failed" failure after a reinstallation, please restart the Mac.

