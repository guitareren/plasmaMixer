# plasmaMixer

A tactile desktop audio widget for **KDE Plasma 6**. It has hardware-style rotary knobs with built-in live VU meters, output and microphone switching, per-application volume and frosted glass themes.

![KDE Plasma 6](https://img.shields.io/badge/KDE-Plasma%206-blue?logo=kde)
![License](https://img.shields.io/badge/License-GPL--3.0%2B-green)
![Built with](https://img.shields.io/badge/Built%20with-QML%20%7C%20QtQuick.Shapes%20%7C%20plasma--pa-orange)

---

## Features

- **Rotary knobs**:
  - Retro-style dials (−135° to +135°) for master output and microphone volume.
  - Drag up or down to turn them, or use the mouse wheel for fine steps.
- **Live VU meter inside the knob**: the current signal level is drawn as a pulse along the knob's arc. It uses `QtQuick.Shapes` (`PathAngleArc`), so there is no per-frame JavaScript drawing.
- **Device switching**: dropdowns to change the default output (speakers, headphones, HDMI…) and input (USB, headset, webcam, line-in) on the fly.
- **Per-application volume**: the Apps view lists every app that is playing audio (Spotify, browsers, games…), with its own volume and mute.
- **One-click view toggle**: the header icon switches between **Devices** and **Apps**.
- **Frosted glass themes**: Breeze (follows your Plasma colours), Warm Vintage Cream, Cyber Dark Glass and Nordic Frost. All four share one glass level with a bright rim and a soft top sheen. The cards float straight on the wallpaper, with no Plasma frame around them.
- **Low idle cost**: VU monitoring stops while a device is muted, the widget is hidden or the Apps view is open.
- **English and Turkish**: the language follows your system automatically. Any other language falls back to English.

---

## Requirements

- KDE Plasma 6
- Plasma's audio applet library (`plasma-pa`):
  - `plasma6-pa` on openSUSE
  - `plasma-pa` on Arch and Fedora
  - installed by default on most Plasma desktops
- PipeWire (with `pipewire-pulse`) or PulseAudio

---

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/guitareren/plasmaMixer.git ~/plasmaMixer
   ```

2. Link it into your local Plasma widgets folder:
   ```bash
   mkdir -p ~/.local/share/plasma/plasmoids
   ln -sfn ~/plasmaMixer ~/.local/share/plasma/plasmoids/io.github.guitareren.plasmamixer
   ```

3. Restart Plasma so it finds the new widget:
   ```bash
   systemctl --user restart plasma-plasmashell
   ```

4. Right-click the desktop, choose **Add Widgets…**, search for **plasmaMixer** and drag it onto the desktop.

### Update
```bash
cd ~/plasmaMixer && git pull && systemctl --user restart plasma-plasmashell
```

### Uninstall
Remove the widget from the desktop, then:
```bash
rm ~/.local/share/plasma/plasmoids/io.github.guitareren.plasmamixer
```

---

## Preview in a window

Try the widget in a standalone window without touching your desktop:

```bash
plasmawindowed io.github.guitareren.plasmamixer
```

---

## Related
- [spotyWidget](https://github.com/guitareren/spotyWidget): a sibling Spotify app and Plasma widget with a rotary volume knob, using the same glass styling.

## License
[GPL-3.0-or-later](LICENSE)
