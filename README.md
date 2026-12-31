# Custom Notes for Pip-Boy 3000A

Adds personal notes to the original DATA → NOTES screen while keeping the factory Fallout notes, images and audio holotapes intact.

## Install

### Option 1: Copy files directly to the SD card

1. Power off the Pip-Boy and open its SD card on your computer.
2. Back up your existing SD card's `JS/NOTES.JS` and any existing custom Notes files to your computer. If you already use custom notes, back up `DATA/F3/MYNOTES.JSON` and `DATA/NV/MYNOTES.JSON` if present.
3. Download this repository (Code → Download ZIP, then extract it).
4. Open the repository's [JS folder](JS/). Copy **only these three files** into the existing `JS` folder at the root of your Pip-Boy SD card. Merge the files into that folder; do not replace the entire folder.

```text
Pip-Boy SD card/
└── JS/
    ├── NOTES.JS
    ├── NOTES.STOCK
    └── NOTES_EDIT.JS
```

| File | Purpose |
| --- | --- |
| [NOTES.JS](JS/NOTES.JS) | Custom integration that inserts personal notes into the stock Notes list and opens the editor. |
| [NOTES.STOCK](JS/NOTES.STOCK) | Preserved factory Notes module; renders the original notes, images and audio holotapes. |
| [NOTES_EDIT.JS](JS/NOTES_EDIT.JS) | Native keyboard-based editor for adding, editing, saving and deleting personal notes. |

These are the original pretokenized Espruino files. Download/copy them unchanged; don't paste them into a text editor or convert their encoding.

5. Safely eject the SD card and restart the Pip-Boy.

### Option 2: File Explorer on Pip-Boy.com (no SD card removal)

1. Download the repository ZIP and extract it on your computer.
2. Connect your Pip-Boy 3000A to your computer using a USB data cable. Open the [Pip-Boy.com File Manager](https://www.pip-boy.com/3000/file-manager) in Chrome or Edge and connect to your device.
3. In the SD Card Explorer, open the `JS` folder. Download a backup of your current `NOTES.JS` and any existing custom Notes files before replacing them.
4. In the File Uploader, choose `NOTES.JS`, `NOTES.STOCK`, and `NOTES_EDIT.JS` from the downloaded repository's `JS` folder. Set the upload directory to `JS` on the SD card, then upload all three files. Existing files with matching names will be replaced.
5. Verify that all three files appear in the SD card's `JS` directory, disconnect safely, and restart your Pip-Boy.

No additional holotape, firmware image, JSON template or changes to the original factory `DATA/F3/NOTES.DAT` and `DATA/F3/NOTES.IMG` (or their `DATA/NV/` equivalents) files are required. Keep the factory data and sound files already on your device. The editor needs the firmware's built-in `Pip.createKeyboard` API. Compatibility with a specific firmware version should be verified on-device.

## Use

- Go to **DATA → NOTES** and select **+ ADD NOTE**.
- Select the title to enter text with the native Pip-Boy keyboard.
- Choose **EDIT BODY** to edit lines, add a line or remove the final line. Choose **SAVE NOTE** when finished.
- To edit or delete a personal note later, highlight it and hold the selection knob. Factory notes remain available and are not editable by this add-on.

## Data and limits

Your personal notes are stored separately on the SD card, in the active theme's directory:

- Fallout 3: `DATA/F3/MYNOTES.JSON`
- New Vegas: `DATA/NV/MYNOTES.JSON`

The file is created when the first note is saved. The editor verifies a temporary `.NEW` file before committing changes and keeps a `.BAK` backup. The limits are 20 notes total, an 80-character title, a 1,600-character body, a maximum of 24 lines per body, and 8 KB for the entire JSON store.

No personal notes or saved data are included in this repository.

## Uninstall / recover

Restore the matching factory `JS/NOTES.JS` from your original SD-card backup. If you do not have that backup, the included `NOTES.STOCK` is the factory module preserved by this version; use it as `NOTES.JS` only if it matches your firmware. The custom companion files may then be removed. Keep your `MYNOTES.JSON` and `.BAK` if you may reinstall later.

If the Notes screen reports a corrupt notes file, back up both the JSON and its backup before troubleshooting; don't delete or overwrite the only copy.

## About this package

Maintains the original November 2026 integrated Notes files byte-for-byte. Only the three required install files are provided in `JS/`. The previous unused `NOTES.PREV` version remains available in repository history, not in the install package. The factory module is a backup from the owner's device.
