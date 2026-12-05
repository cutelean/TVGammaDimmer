# Screen Dimmer

A simple Windows application that dims your screen by adjusting the gamma ramp, allowing you to reduce brightness beyond your monitor's minimum setting.
Useful when your monitor won't get as dim as you'd like at night.

## Features

- Adjustable brightness slider
- Automatically restores original gamma when closed
- Literally just dims your screen. That's all this app does. And it's free!

## Usage

### For Normies

1. Click on the latest release on the left sidebar of this page
2. Download the .exe file
3. Run the .exe file. Windows will throw a warning - just ignore it.
4. That's it!

### For Techies

1. Run the application:
   ```bash
   python screen_dimmer.py
   ```
2. There is no step 2.


## How It Works

The application uses Windows GDI (Graphics Device Interface) API to adjust the gamma ramp of your display. This allows for software-based brightness control that works independently of your monitor's hardware brightness settings.

## Notes

- The gamma settings are applied system-wide
- Original gamma is automatically restored when the application closes
- Minimum brightness is set to 10% to prevent the screen from becoming completely unusable


# Add global hotkeys and configurable dimming floor (tested on old TV + RTX 3070 Ti)

## Hotkeys

Global hotkeys (work even when the window is minimized or another app is focused):

| Shortcut | Action |
|----------|--------|
| `Ctrl + Alt + ↑` | Increase brightness by 5% (hold to repeat) |
| `Ctrl + Alt + ↓` | Decrease brightness by 5% (hold to repeat) |
| `Ctrl + Alt + R` | Reset to 100% |

If the hotkeys don't work, another program may already own them. Intel Graphics drivers, in particular, bind `Ctrl + Alt + ↑/↓` by default. Disable that shortcut in the Intel Graphics Control Panel, or edit the `VK_*` / `MOD_*` constants in `screen_dimmer.py` to pick different keys.

## Configuration

- `MIN_BRIGHTNESS` (default `0.47`) in `screen_dimmer.py` — the gamma floor. The slider goes from 0% (= `MIN_BRIGHTNESS`) to 100% (= normal gamma). Raise it if your screen becomes unreadable at the minimum; lower it if you want to go darker (down to ~`0.1` is safe; below `0.1` the screen may go fully black).
- The percentage shown in the UI is the **slider position**, not the literal gamma value. `50%` means "halfway between the floor and normal", which is brighter than 50% of the original gamma.

## Compatibility notes

- Applies to the **primary display only**. Multi-monitor setups will only dim the monitor configured as "primary" in Windows.
- Tested on: an old TV over HDMI, paired with an RTX 3070 Ti. Gamma behavior varies wildly between monitors and TVs; what looks good on one panel may be too dark, too bright, or produce color banding on another. If your panel reacts badly, lower `MIN_BRIGHTNESS`.
- If you kill the process from Task Manager instead of closing the window, the original gamma will **not** be restored. Reboot, or run the app and hit "Reset", to fix it.