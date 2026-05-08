# Sherry Codex Pet

Sherry is a custom desktop pet for the Codex app.

The character is a compact chibi sprite companion with brown bobbed hair, blue-gray eyes, a cream cardigan, lavender turtleneck, dark shorts, black tights, and burgundy boots. The `running` task-processing state shows Sherry crouching and typing on a small text-free laptop.

![Sherry animation contact sheet](qa/contact-sheet.png)

## Files

```text
pet.json
spritesheet.webp
qa/contact-sheet.png
qa/videos/*.mp4
```

`pet.json` is the Codex pet manifest. `spritesheet.webp` is the 1536 x 1872 animation atlas using 192 x 208 cells. QA files are included for visual review and are not required for installation.

## Installation

Copy this folder to the local Codex pets directory:

```text
~/.codex/pets/sherry
```

On Windows, the typical destination is:

```text
C:\Users\<name>\.codex\pets\sherry
```

The destination folder should contain at least:

```text
pet.json
spritesheet.webp
```

Restart Codex after replacing an existing pet, because the app may keep the sprite sheet in memory.

## Animation States

| State | Frames | Purpose |
|---|---:|---|
| `idle` | 6 | Default standing, breathing, and blinking |
| `running-right` | 8 | Moving right |
| `running-left` | 8 | Moving left |
| `waving` | 4 | Greeting gesture |
| `jumping` | 5 | Short jump reaction |
| `failed` | 8 | Failed or sad reaction |
| `waiting` | 6 | Waiting for input or response |
| `running` | 6 | Processing a task; crouched laptop typing |
| `review` | 6 | Reviewing or inspecting |

## Validation

The atlas was validated with the hatch-pet tooling:

```text
format: WEBP
mode: RGBA
size: 1536 x 1872
cell size: 192 x 208
validation errors: 0
validation warnings: 0
```

## License

This pet asset package is licensed under Creative Commons Attribution 4.0 International. See [LICENSE](LICENSE).

