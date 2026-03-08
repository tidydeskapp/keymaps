# Linux to Windows -- Keymap Profiles

These profiles are for users running **Tidy Desk App on Linux** who are connecting to a **Windows** remote device.

---

## What These Profiles Do

Linux and Windows share similar keyboard conventions (both use Ctrl for most shortcuts), so extensive remapping is not required. The primary adjustment is:

1. **Suppress the GNOME Activities overlay** so that pressing the Super/Win key does not trigger the Activities view on your Linux desktop, allowing the key to pass through to the remote Windows machine for the Start menu and Win+ shortcuts.

---

## Available Layouts

| File | Keyboard Layout | Description |
|------|----------------|-------------|
| [us.json](us.json) | US English (QWERTY) | Standard US keyboard. Suppresses Activities overlay. |

Additional keyboard layouts can be added as needed. Since this profile does not remap letter or symbol keys, the US profile works for most layouts. If you need a layout-specific variant, see the contributing guide in the [repository root](../../README.md).

---

## Installation

1. Download the `.json` file:

   ```
   mkdir -p ~/.config/tidydesk/keymaps
   curl -L -o ~/.config/tidydesk/keymaps/windows-us.json \
     "https://raw.githubusercontent.com/tidydeskapp/keymaps/main/linux/to-windows/us.json"
   ```

2. Open Tidy Desk App.
3. Go to the device settings for your Windows connection.
4. Under **Keyboard Mode**, select **Custom** and choose the profile you downloaded.

---

## Technical Details

Command applied:

```
gsettings set org.gnome.mutter overlay-key ""
```

Command on reset:

```
gsettings reset org.gnome.mutter overlay-key
```

---

## Requirements

- Linux host with GNOME desktop environment
- `gsettings` command available
- Tidy Desk App installed
