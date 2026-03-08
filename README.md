# Tidy Desk App -- Keymap Profiles

This repository contains keymap configuration profiles for [Tidy Desk App](https://github.com/tidydeskapp/community). Each profile remaps keyboard input on your host machine so that shortcuts behave correctly when controlling a remote device running a different operating system.

---

## How It Works

When you connect to a remote device, Tidy Desk App can apply a keymap profile that adjusts your local keyboard behavior. For example, when a Linux host controls a macOS remote, the profile swaps Ctrl and Super so that Cmd+C on the remote maps naturally to your Ctrl key.

Profiles are JSON files. Place them in:

```
~/.config/tidydesk/keymaps/
```

The app detects them automatically and makes them available under **Advanced Keymap** in the device settings.

---

## Profile Matrix

Find the row matching your host OS and the column matching the remote OS you are connecting to.

| Host \ Remote | macOS | Windows | Linux |
|---------------|-------|---------|-------|
| **Linux**     | [linux/to-macos](linux/to-macos/) | [linux/to-windows](linux/to-windows/) | [linux/to-linux](linux/to-linux/) |
| **macOS**     | [macos/to-macos](macos/to-macos/) | [macos/to-windows](macos/to-windows/) | [macos/to-linux](macos/to-linux/) |
| **Windows**   | [windows/to-macos](windows/to-macos/) | [windows/to-windows](windows/to-windows/) | [windows/to-linux](windows/to-linux/) |

Each directory contains:
- One or more `.json` keymap profiles (organized by keyboard layout)
- A `README.md` with setup instructions specific to that combination

---

## Keyboard Layouts

The default profile in each directory assumes a US keyboard layout. Where applicable, additional profiles are provided for other layouts:

| File name | Layout |
|-----------|--------|
| `us.json` | US English (QWERTY) |
| `gb.json` | UK English (QWERTY) |
| `ar.json` | Arabic |

You only need to download the single file that matches your setup. There is no need to clone this entire repository.

### Downloading a Single Profile

1. Navigate to the directory matching your host and remote OS above.
2. Click the `.json` file for your keyboard layout.
3. Click **Raw**, then save the file to `~/.config/tidydesk/keymaps/`.
4. Restart Tidy Desk App or open the Advanced Keymap dialog to select the new profile.

---

## Profile Format

Each profile is a JSON file with this structure:

```json
{
  "id": "unique-identifier",
  "name": "Display Name",
  "description": "What this profile does",
  "matchSystemNames": ["RemoteOS"],
  "apply": [
    { "gsettings": ["schema", "key", "value"] }
  ],
  "reset": [
    { "gsettings_reset": ["schema", "key"] }
  ]
}
```

| Field              | Purpose |
|--------------------|---------|
| `id`               | Unique identifier. A user profile with the same `id` as a bundled profile will override it. |
| `name`             | Display name shown in the app. |
| `description`      | Brief explanation shown in the keymap selection dialog. |
| `matchSystemNames` | List of remote OS names for automatic detection. |
| `apply`            | Commands executed when the profile is activated. |
| `reset`            | Commands executed when the profile is deactivated, restoring defaults. |

---

## Contributing

If you have a tested keymap profile for a combination not yet covered, open a pull request in this repository. Please include:

- The keyboard layout and host/remote OS combination.
- A brief description of what the profile remaps and why.
- Confirmation that you have tested it with Tidy Desk App.

---

## Status

| Combination | Status |
|-------------|--------|
| Linux to macOS | Tested -- US, GB, Arabic layouts available |
| Linux to Windows | Initial profile provided |
| Linux to Linux | Initial profile provided |
| macOS to * | Placeholder -- pending macOS host support |
| Windows to * | Placeholder -- pending Windows host support |

---

Copyright Tidy Desk App. All rights reserved.
