# TV Gamma Dimmer

A small Windows app that dims your screen by adjusting the gamma ramp, letting
you go darker than your monitor's or TV's minimum brightness. Useful at night,
or when your panel simply won't get dim enough.

Fork of Screen Dimmer with global hotkeys and a configurable dimming floor.
Tuned on an old TV over HDMI, running an RTX 3070 Ti — see Compatibility.

## Features

- Adjustable brightness slider
- Global hotkeys that work while minimized or unfocused
- Original gamma is restored on exit
- No install, no background services, no telemetry

## Usage

For Normies:

1. Open the Releases page.
2. Download the latest .exe.
3. Run it. Windows will show a SmartScreen warning — ignore it.
4. Drag the slider, or use the hotkeys below.

For Techies:

    python screen_dimmer.py

Python 3.9+, no third-party dependencies (uses ctypes + tkinter).

## Hotkeys

Global — they work while the window is minimized or another app has focus:

    Ctrl + Alt + Up     Brightness +5% (hold to repeat)
    Ctrl + Alt + Down   Brightness -5% (hold to repeat)
    Ctrl + Alt + R      Reset to 100%

If a hotkey does nothing, another process probably owns it. Intel Graphics
binds Ctrl + Alt + Up/Down by default — disable that shortcut in Intel Graphics
Command Center, or edit the VK_* / MOD_* constants in screen_dimmer.py and
rebuild.

## Configuration

The floor of the dimming range is the MIN_BRIGHTNESS constant at the top of
screen_dimmer.py (default 0.47):

- Slider at 0%   -> gamma = MIN_BRIGHTNESS
- Slider at 100% -> gamma = 1.0 (normal)

Raise MIN_BRIGHTNESS if the screen becomes unreadable at the bottom of the
slider. Lower it (toward 0.1) if you want to go darker. Values below ~0.1
usually turn the picture fully black on most panels.

Note: the percentage in the UI is the slider position, not a literal gamma
value. 50% means "halfway between the dimming floor and normal", which is
brighter than 50% of the original gamma. Don't treat it as a physical
brightness percentage.

## How It Works

The app calls the Windows GDI SetDeviceGammaRamp API on the primary display's
device context. This is software-only brightness control — independent of the
monitor's hardware brightness setting, and independent of the OS brightness
slider (which most desktop monitors don't expose anyway).

On startup it saves the current ramp; on exit it restores it. While running,
every slider move writes a new ramp scaled linearly from the saved original.

## Compatibility

- Primary display only. GetDC(0) targets the monitor Windows marks as primary.
  Secondary monitors in a multi-monitor setup are not affected.
- Behavior depends heavily on your panel. Gamma ramps are interpreted
  differently by every monitor and TV — values that look good on one panel may
  be too dark, too bright, or cause color banding on another. The defaults were
  tuned on an old TV over HDMI with an RTX 3070 Ti. If your display reacts
  badly, adjust MIN_BRIGHTNESS first.
- Not restored on hard kill. If the app is killed from Task Manager or crashes,
  the original gamma is not restored — the screen stays dim. Fix by rebooting,
  or by launching the app again and pressing Reset.
- Reset restores the gamma active when the app started, not a factory baseline.
  If something else was already dimming the screen before launch, Reset will
  not undo that.

## Notes

- Gamma is applied system-wide.
- The dimming floor defaults to 0.47 — high enough to stay readable on most
  panels, low enough to actually help on a bright TV. Change it in the source
  if it doesn't fit your setup.

## License

MIT — see LICENSE.