# Windows Wiimote setup

## Requirements

- Windows x64 and [RetroArch](https://www.retroarch.com/)
- Bluetooth-compatible Wiimotes and a suitable IR reference (sensor bar)
- Lichtknarre and a compatible vJoy installation
- Optional: RetroBat

Use the installation instructions supplied by your Lichtknarre and vJoy versions. Do not install conflicting virtual joystick drivers over a working setup.

## Configure input

1. Connect the Wiimotes in Lichtknarre and calibrate pointing for the display you will play on.
2. Configure the vJoy output so each player has a separate virtual joystick with independent X/Y axes and buttons.
3. Test both devices in Windows Game Controllers (run joy.cpl). Verify that each pointer moves its own axes and that buttons respond.
4. In RetroArch Settings > Input > RetroPad Binds (or Port Controls, depending on version), assign the corresponding vJoy device to each port. For the default air hockey configuration use vJoy 1 and 2.
5. Bind each player's axes to left analog X/Y and buttons to the RetroPad equivalents listed in the game guide. Set Analog to Digital Type to None, analog deadzone to 0.0 and sensitivity to 1.0 for air hockey. Keep Disable Left Analog in Menu enabled where available.
6. Load the game core and select the appropriate core device type in Quick Menu > Controls. Save a core remap rather than replacing global bindings.

Exact Lichtknarre plugin menus and vJoy button numbers vary with configuration. The mapping is not a universal button-number preset. Use the game guide for the logical bindings.

## Two players

Check each player separately, then together. Avoid assigning both ports to the same virtual device. If using HIDHide, ensure the intended frontend can see the virtual devices; do not hide working devices indiscriminately.
