# Input Handling

## The path from browser to game

```
Browser → POST /input or DataChannel('input')   [JSON, Linux key codes]
        → Signaling Adapter: _apply_input() validates, tracks "what's held"
        → InputForwarder (input_bridge.py): builds a Protobuf PlayerInput snapshot
        → Unix datagram socket (/tmp/input.sock, INPUT_SOCK env var)
        → Input Injector (input_injector.py): diffs against previous snapshot,
          emits real key-down/key-up (and mouse move/button/wheel) events
        → X session (Xvfb) → the game reads them like any other input device
```

Two things matter about the wire format, both explained fully in the
[API Reference](API-Reference)'s `POST /input` section:

- **Key codes are Linux key codes**, not JavaScript `KeyboardEvent.code`
  strings. The browser demo page's `KEYMAP` table does that translation.
- **State, not events.** The JSON carries "these keys are now held" —
  `keys_down`/`keys_up` are diffs the *adapter* applies to its own tracked
  state before forwarding a `PlayerInput` snapshot down the wire. The
  Injector is what turns snapshot-vs-previous-snapshot into actual key-down
  and key-up events. This split exists specifically so that a dropped UDP
  packet can't leave a key stuck: the next snapshot always carries the
  complete picture, not an increment.

## `input.proto`

```protobuf
message PlayerInput {
  uint64 sequence = 1;
  uint64 timestamp_ms = 2;
  message KeyboardState { repeated uint32 pressed_keys = 1; }
  message MouseState {
    int32 delta_x = 1;
    int32 delta_y = 2;
    uint32 button_mask = 3;   // bit0=left, bit1=right, bit2=middle
    int32 wheel_delta = 4;
  }
  message GamepadState {      // accepted, currently ignored by the Injector
    uint32 gamepad_id = 1;
    repeated float axes = 2;
    repeated uint32 buttons = 3;
  }
  oneof input {
    KeyboardState keyboard = 10;
    MouseState mouse = 11;
    GamepadState gamepad = 12;
  }
}
```

`input_pb2.py` isn't checked in — `input_bridge.load_proto()` generates it
from `input.proto` on first use via `grpcio-tools`, in whichever directory the
adapter/injector is running from. There's nothing to keep in sync manually as
long as `input.proto` and the generated file live next to each other.

## Two injector backends

`input_injector.py --backend {xtest,uinput,dry-run}` (default: `xtest`,
overridable via `INJECT_BACKEND`).

### `xtest` (default)

Writes events straight into the X server via the XTEST extension
(`python-xlib`), targeting whatever `$DISPLAY`/`--display` points at. No
`/dev/uinput`, no extra container capabilities, no effect on the host. **This
is the one that actually works with Xvfb** — Xvfb doesn't expose the virtual
input devices the `uinput` backend creates (see
[Troubleshooting](Troubleshooting)), so `xtest` is what both `run_dev.sh` and
`run_xonotic.sh` use.

### `uinput`

Creates real kernel input devices (`cg-virtual-keyboard`, `cg-virtual-mouse`)
via `/dev/uinput` (`python-evdev`). Needs the container started with
`--device /dev/uinput --cap-add SYS_ADMIN`, and the events land in the
**host's** input subsystem — a real desktop session on the host would see
them too. Kept in the code for a possible future move to a real Xorg/Wayland
session (a compositor *can* see `uinput` devices, unlike Xvfb), but not used
by either run script today.

### `dry-run`

Logs what it would do and touches nothing. Useful for exercising the
adapter↔injector wiring without a display at all.

### Self-test

```bash
python3 input_injector.py --selftest --backend xtest --display :99
```

Connects, sends a `KEY_W` down+up, and — for `xtest` — opens a *second* X
connection to independently confirm the X server actually received both
events (not just that the call didn't throw). For `uinput`, it instead prints
the device's entry from `/proc/bus/input/devices`.

## Supported keys

41 keys, chosen to cover Xonotic's menus and gameplay — not a general-purpose
keyboard. Anything outside this set is accepted (validated as
`1 <= code <= 767`) but silently dropped by the Injector with one logged
warning per unknown code (so a browser bug doesn't spam the log).

| Group | Keys |
|---|---|
| Movement | `W A S D` |
| Modifiers | `Space` `Shift` `Ctrl` `Alt` |
| Menu / console | `Esc` `Enter` `Tab` `Backspace` `` ` `` (grave, console) |
| Navigation | `↑ ↓ ← →` |
| Weapon slots | `0`–`9` |
| Other letters | `Q E R T Y P F G H Z X C V B` |

Extending this set means adding entries in two places that must agree:
`KEYBOARD_KEYS` in `input_injector.py` (Linux key code → name, used by both
backends and cross-checked against `python-evdev`'s own constants at
`uinput`-backend startup) and `KEYMAP` in the demo page's JS
(`KeyboardEvent.code` → the same Linux key code). A real front-end (not the
dev demo page) would need its own copy of that same mapping.

## Mouse

Deltas are raw pixel movement from the browser's Pointer Lock API
(`movementX`/`movementY`), sent as-is — there's no scaling to the video's
display size, which is the right behavior for an FPS (relative mouselook) but
would feel off for anything that expects absolute cursor positioning.
