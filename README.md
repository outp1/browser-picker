# Browser Picker for Linux

A simple browser/profile picker for Linux using rofi (or dmenu). When you click a link, a menu appears allowing you to choose which browser or Firefox profile to open it with.

Perfect for i3wm and other minimal window managers on Arch Linux.

## Features

- Choose browser at link-click time
- Support for multiple Firefox profiles
- Support for private browsing windows
- Works with any browser (Firefox, Chromium, Brave, etc.)
- Uses rofi or dmenu for selection

## Installation

1. **Copy the script to your local bin:**
   ```bash
   cp browser-picker ~/.local/bin/
   chmod +x ~/.local/bin/browser-picker
   ```

2. **Copy the desktop entry:**
   ```bash
   mkdir -p ~/.local/share/applications
   cp browser-picker.desktop ~/.local/share/applications/
   update-desktop-database ~/.local/share/applications
   ```

3. **Set as default browser:**
   ```bash
   xdg-settings set default-web-browser browser-picker.desktop
   ```

4. **Test it:**
   ```bash
   xdg-open https://example.com
   ```

## Configuration

Edit `~/.local/bin/browser-picker` to customize your browser choices.

### Basic Configuration

The `browsers` array defines your options:
```bash
browsers=(
    "Firefox (Default Profile)|firefox"
    "Firefox (New Window)|firefox --new-window"
    "Firefox (Private Window)|firefox --private-window"
    "Chromium|chromium"
)
```

### Adding Firefox Profiles

1. **List your Firefox profiles:**
   ```bash
   firefox --ProfileManager
   # or
   cat ~/.mozilla/firefox/profiles.ini
   ```

2. **Add them to the script:**
   ```bash
   browsers=(
       "Firefox (Default)|firefox"
       "Firefox Work|firefox -P 'work' --new-instance"
       "Firefox Personal|firefox -P 'personal' --new-instance"
       "Firefox Private|firefox --private-window"
       "Chromium|chromium"
   )
   ```

### Using dmenu Instead of rofi

Change line 24 in the script from:
```bash
choice=$(printf '%s\n' "${browsers[@]}" | sed 's/|.*//' | rofi -dmenu -p "Open with:" -i)
```

to:
```bash
choice=$(printf '%s\n' "${browsers[@]}" | sed 's/|.*//' | dmenu -p "Open with:")
```

## Firefox Profile Flags

- `-P "ProfileName"` - Opens specific profile
- `--new-instance` - Forces separate process (prevents profile mixing)
- `--new-window` - Opens new window in same profile
- `--private-window` - Opens private browsing window

## Requirements

- `rofi` or `dmenu`
- `xdg-utils`
- One or more browsers (Firefox, Chromium, Brave, etc.)

Install on Arch Linux:
```bash
sudo pacman -S rofi xdg-utils firefox
```

## Troubleshooting

**Picker doesn't appear when clicking links:**
- Verify default browser: `xdg-settings get default-web-browser`
- Should return: `browser-picker.desktop`
- Restart applications that open links

**Script not found:**
- Ensure `~/.local/bin` is in your PATH
- Check script is executable: `ls -l ~/.local/bin/browser-picker`

## License

Public Domain / MIT - Use freely

## Author

Created for Arch Linux with i3wm
