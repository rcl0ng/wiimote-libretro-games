# Neo Air Hockey Plus — v0.42

## Install in RetroArch

Extract the full Windows x64 package. Copy the DLL from RetroBat/emulators/retroarch/cores into your configured RetroArch cores directory, and the matching .info file from RetroBat/emulators/retroarch/info into your core info directory. Load Core > Neo Air Hockey Plus > Start Core (no content required). If the display name differs, select neoairhockey_plus_libretro.dll directly.

## Wiimote controls

Follow the [input setup guide](wiimote-setup.md). In Quick Menu > Controls, select **Wiimote IR Hybrid (left analog + buttons)** for each port, mapped to its own player. Save Core Remap.

| Wiimote | RetroPad | Action |
|---|---|---|
| IR pointing | Left analog X/Y | Move mallet |
| B | B | Trigger / confirm |
| A | A | Reload / back |
| D-pad | D-pad | Menus (mallet movement with RetroPad device type) |
| Plus | Start | Confirm / pause |
| Minus | Select | Records / detail |

An optional default remap is included under ConfigReference. Do not overwrite an existing working remap.

## RetroBat (optional)

Close RetroBat and RetroArch. Back up existing configuration and saves. Merge the **contents** of the package's RetroBat folder into your RetroBat root, not a nested RetroBat folder. Review the included system definition before merging into a customized setup. The optional .game file is a frontend marker, not a ROM. The supplied Launch-Neo-Air-Hockey-Plus.cmd supports direct contentless launch. Read INSTALL-FIRST.txt for package-specific details.

## Play

First to seven goals. Strike the puck to serve. Select One Player or Two Players, profiles and mallet colors. Solo mode offers Easy, Medium and Hard, plus side selection using D-pad left/right. Rematch retains sides. Guest play does not save permanent records.

Player Stats: select a profile; left/right cycles VS and the three solo difficulty records. Select cycles opponent or solo difficulty. Up/down selects Back or Delete Profile. Trigger/Start confirms; Reload returns.

Deletion requires a separate confirmation and a continuous trigger hold of about two seconds. A backup is required before deletion. Earlier save states become invalid after deletion.

## Saves

Back up neoairhockey-plus-profiles.dat in the configured save directory. The package documents migration from v0.2, the .v02.bak backup and .before-delete.bak backup. Close the game before restoring a backup. Older Neo Geo cartridge states are incompatible.

## Build status

The supplied v0.42 package includes native test results, screenshots, source and Windows structural checks. The developer has since confirmed that v0.42 has been playtested and approved for release. See TEST-REPORT.md in the package.
