# Linux Host -- Keymap Profiles

Profiles for users running **Tidy Desk App on Linux** (GNOME desktop).

These profiles use `gsettings` to modify XKB keyboard options at the GNOME level. Remapping is applied when a screenshare session begins and reverted when it ends.

---

## Remote OS Directories

| Connecting to | Directory | Status |
|---------------|-----------|--------|
| macOS         | [to-macos/](to-macos/) | Tested -- US, GB, Arabic layouts |
| Windows       | [to-windows/](to-windows/) | Initial profile |
| Linux         | [to-linux/](to-linux/) | Initial profile |

---

## Requirements

- GNOME desktop environment
- `gsettings` command available (standard on Ubuntu, Fedora, and other GNOME-based distributions)
