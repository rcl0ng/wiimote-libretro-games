# Troubleshooting

- **No core listed:** verify the Windows x64 DLL and matching info file are in the configured directories. Use Load Core to select the DLL directly.
- **Asked for a ROM:** use Start Core after loading the air hockey core; no external ROM is required.
- **No pointer movement:** verify IR calibration and independent vJoy axis movement in joy.cpl, then verify RetroArch left analog bindings and the Wiimote IR Hybrid core device type.
- **Both players move together:** check distinct vJoy devices, port mappings and core remaps.
- **Buttons do not match:** bind the logical RetroPad actions in the game guide rather than assuming a particular vJoy button number.
- **RetroBat entry missing:** check the included system configuration and .game marker, and refresh the game list. Direct contentless launch can help isolate frontend configuration issues.
- **Records missing:** check the configured save directory and back up existing files before attempting restoration.

When reporting a problem, include the game version, Windows/RetroArch/Lichtknarre/vJoy versions, input configuration, reproduction steps and relevant logs. Remove personal information from logs before posting.
