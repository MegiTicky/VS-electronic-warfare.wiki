# ROM Computer

The **ROM Computer** is a special CC:Tweaked computer block that runs a user-configured startup script when activated by redstone.

## What Makes It Different

Unlike a normal CC computer, the ROM Computer:

- Stores its **startup script in the block**, not on a persistent filesystem
- Uses a **memory-only filesystem** — nothing survives a restart
- Is **retriggerable** — each redstone pulse runs the script again
- **Copies with schematics** — the script configuration is preserved when the block is copied

## Setup

1. Place the **ROM Computer** block in the world.
2. Right-click it to open the configuration UI.
3. Enter startup commands in the text editor (one command per line).
4. Click **Save** to store the script.

### Script Format

Each line is executed as a CC shell command. Lines starting with `#` are treated as comments and skipped.

Example:

```
# Download and run my program
pastebin run ABC123
```

## Activation

The script runs when the block receives a **redstone pulse** (rising edge). Only one activation is consumed per pulse — holding a signal continuously does not retrigger.

## UI Controls

| Button | Action |
|--------|--------|
| **Save** | Saves the current script text to the block |
| **Start** | Manually starts the computer without waiting for redstone |
| **Shutdown** | Stops the running computer |

## Status

The UI displays the current status:

| Status | Meaning |
|--------|---------|
| `waiting for configuration` | No script has been saved yet |
| `waiting for redstone` | Script is saved, waiting for a redstone pulse |
| `starting` | Computer is booting |
| `running line N` | Currently executing line N of the script |
| `completed` | All commands finished successfully |
| `error` | A command failed — error details shown in red |
| `stopped` | Manually shut down |

## Failure Behavior

- If a command fails, execution stops and the error line number is displayed.
- A double beep sound plays on failure.
- A single beep plays on successful start.

## Copy Behavior

When the ROM Computer is copied (schematic, pick block + place), the **script configuration** is transferred to the new block. The computer identity and filesystem are not copied — each copy starts fresh.
