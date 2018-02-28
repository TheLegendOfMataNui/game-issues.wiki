# Default `Bionicle.ini`:

```ini
; This is the LEGO Bionicle ini file

[GraphicsOptions]
ResolutionW=640
ResolutionH=480
Windowed=1
BitDepth=32
SvpOther=0
SvpRad=0
Fog=1
ParticleDetail=4

[Misc]
Language=0
ControlOption=1
cheat=LEGOTester
```

<br>

# Options:

## `GraphicsOptions`:

### `ResolutionW` & `ResolutionH`: 

These option are ignored by default, though it is possible to patch the EXE to get them working again.

They would define the resolution of the main game window.

### `Windowed`:

This option is ignored. It would presumably launch the game in windowed mode. There is not yet a patch to re-enable it.

### `BitDepth`:

This option is ignored. It would presumably be for reducing the color depth. The default is the highest color depth already though.

### `SvpOther`:

This option appears to be ignored, though some have reported it fixed texture loading issues in some levels. Purpose unknown. SVP stands for **S**oftware **V**ertex **P**rocessing.

### `SvpRad`:

This option is used for fixing the Levels All-Black issue (issue #1). Unknown what exactly it does. SVP stands for **S**oftware **V**ertex **P**rocessing.

### `Fog`:

This option is presumably for enabling or disabling fog effects. Untested.

### `ParticleDetail`:

This option is presumably for setting the detail level for particle effects. Untested.

<br>

## `Misc`:

### `Language`:

Presumably for changing the game's language. Untested.

### `ControlOption`:

- `1`: Keyboard + Mouse
- `2`: Keyboard + Number Pad

Information provided by [2Tie](https://github.com/TheLegendOfMataNui/game-issues/issues/4#issuecomment-366645712).

### `cheat`:

If set to `LEGOTester` or perhaps `NoGreenCapes`, it enables the debug menu (see issue #5).
