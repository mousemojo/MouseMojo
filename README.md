<p>
  <img src="images/mousemojo-dark.webp" alt="MouseMojo: Buttons &amp; gestures of a Logitech G502 X Plus (dark design)" width="100%">
</p>
<p>
  <img src="images/mousemojo-light.webp" alt="MouseMojo: Swipe gestures of an Elecom Huge Plus trackball (light design)" width="100%">
</p>

This is MouseMojo, an app for macOS which lets you freely remap button combinations, OS actions and more to any button of your mouse.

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

* Modification of Pointer/Scroll speed and acceleration, Pinch-Zoom, horizontal scrolling, smooth-scrolling, endless-scrolling, RGB control (depends on the mouse), OS actions (like mute, volume up, window left/right, etc.), Macros, open app, run command, freely configurable Swipe and Wheel gestures, etc.

There are already some devices tested, see the list below. Simpler Mice should just work. If you have a mouse with a special protocol there is the possibility to use the Mouse Wizard: It records your mouse-inputs, and can based on that change the way it communicates with the mouse or it can send a report to the App maker so that he can adapt the mouse detection based on that.
Already tested mice with example profiles are:

* Corsair Ironclaw Wireless SE (Bluetooth, USB dongle, USB cable)
* Corsair M65 RGB Ultra
* Elecom Huge Plus (Bluetooth, USB dongle, USB cable)
* Logitech G402
* Logitech G502 X Plus (USB dongle, USB cable)
* Logitech M585/M590 (Bluetooth)
* Logitech MX Ergo S (Bluetooth, USB dongle)
* Logitech MX Master 3S (Bluetooth)
* Nulea Trackball (Bluetooth, USB dongle)
* ProtoArc EM06 (Bluetooth, USB dongle, USB cable)
* Razer Basilisk X HyperSpeed (Bluetooth)
* Razer DeathAdder Essential (USB cable)

If you want to test it out, you can use the free test version here: [Beta Test Version](https://github.com/mousemojo/MouseMojo/releases/tag/v0.9.0.1-beta)

PS: There is also a Windows and Linux version planned, and also a HW dongle which runs the app if you do not want / cannot install SW on your machine. Let me know if you’re interested in it.

## How to:

* Connect your mouse, it should be shown under “Detected mouse devices” and under “Status on this computer” as “taken over”.
* Choose under “Detected mouse devices” the profile to be used for this mouse, or under “Manage profiles” assign the mouse to a profile.
* Go to “Buttons & Gestures” and check if all your buttons can be detected. Move them on the graphic to fit your actual mouse. Configure the actions as you like.
  * If some buttons are not connected, go to “Mouse wizard” and follow the instructions. If the buttons are still not connected, you can send the report to MouseMojo and the app will be adapted accordingly.


macOS 13 or later recommended



Protoarc EM06: To get the lower middle button detected, configure it as CTRL+UP in the Protoarc Hub. To reconfigure the scroll-button (Top-right) you need to reprogram the internal memory of the EM06, please contact me to give you a tool for that (MouseMojoHQ@gmail.com).
