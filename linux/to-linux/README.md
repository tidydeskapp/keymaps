# Linux to Linux -- Keymap Profiles

These profiles are for users running **Tidy Desk App on Linux** who are connecting to another **Linux** remote device.

---

## What These Profiles Do

When both host and remote are Linux, keyboard shortcuts already match. The only adjustment needed is:

1. **Suppress the GNOME Activities overlay** so that pressing the Super key does not trigger the Activities view on your local desktop, allowing it to pass through to the remote Linux machine instead.

If both machines use identical keyboard layouts and desktop environments, you may not need a keymap profile at all. This profile is useful when you want the Super key to reach the remote machine rather than activating your local Activities view.

---

## Available Layouts

| File | Keyboard Layout | Description |
|------|----------------|-------------|
| [us.json](us.json) | US English (QWERTY) | Suppresses local Activities overlay. |

Since this profile does not remap letter or symbol keys, the US profile works for most layouts.

---

## Installation

1. Download the `.json` file:

   ```
   mkdir -p ~/.config/tidydesk/keymaps
   curl -L -o ~/.config/tidydesk/keymaps/linux-us.json \
     "https://raw.githubusercontent.com/tidydeskapp/keymaps/main/linux/to-linux/us.json"
   ```

2. Open Tidy Desk App.
3. Go to the device settings for your Linux connection.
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
