# Linux to macOS -- Keymap Profiles

These profiles are for users running **Tidy Desk App on Linux** who are connecting to a **macOS** remote device.

---

## What These Profiles Do

When controlling a Mac from a Linux host, keyboard shortcuts do not map correctly by default. macOS uses the Command key (mapped to Super/Win on standard keyboards) for most shortcuts, while Linux uses Ctrl.

These profiles:

1. **Swap Left Ctrl and Left Super** so that pressing Ctrl on your keyboard sends Command to the Mac. This means Ctrl+C, Ctrl+V, Ctrl+Tab, and other common shortcuts work as expected on the remote Mac.
2. **Suppress the GNOME Activities overlay** so that pressing the Super key during the swap does not trigger the Activities view on your Linux desktop.

---

## Available Layouts

| File | Keyboard Layout | Description |
|------|----------------|-------------|
| [us.json](us.json) | US English (QWERTY) | Standard US keyboard. Swaps Ctrl and Super. |
| [gb.json](gb.json) | UK English (QWERTY) | UK keyboard. Swaps Ctrl and Super, sets GB input source. |
| [ar.json](ar.json) | Arabic | Arabic keyboard. Swaps Ctrl and Super, sets Arabic input source. |

---

## Installation

1. Download the `.json` file matching your keyboard layout.

   To download directly from the command line (example for US layout):

   ```
   mkdir -p ~/.config/tidydesk/keymaps
   curl -L -o ~/.config/tidydesk/keymaps/macos-us.json \
     "https://raw.githubusercontent.com/tidydeskapp/keymaps/main/linux/to-macos/us.json"
   ```

2. Open Tidy Desk App.
3. Go to the device settings for your Mac connection.
4. Under **Keyboard Mode**, select **Custom** and choose the profile you downloaded.

Alternatively, set the keyboard mode to **Auto**. If you place a profile with `"matchSystemNames": ["macOS"]` in the keymaps directory, the app will apply it automatically when connecting to any Mac.

---

## Technical Details

These profiles use GNOME `gsettings` to modify XKB options at the desktop level. The remapping is applied when the screenshare session begins and reverted when it ends.

Commands applied:

```
gsettings set org.gnome.mutter overlay-key ""
gsettings set org.gnome.desktop.input-sources xkb-options "['ctrl:swap_lwin_lctl']"
```

Commands on reset:

```
gsettings reset org.gnome.mutter overlay-key
gsettings reset org.gnome.desktop.input-sources xkb-options
```

The GB and Arabic profiles additionally set `org.gnome.desktop.input-sources sources` to the appropriate XKB layout identifier.

---

## Requirements

- Linux host with GNOME desktop environment
- `gsettings` command available (standard on GNOME-based distributions)
- Tidy Desk App installed

---

## Notes

- These profiles swap the **left** Ctrl and Super keys only. The right-side keys are not affected.
- If you use a non-standard keyboard layout not listed here, you can copy any profile and modify the `sources` value in the `apply` section to match your XKB layout identifier. Run `localectl list-x11-keymap-layouts` to see available layouts.
