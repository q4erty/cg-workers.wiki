# Getting Started

## Prerequisites

- Docker (the legacy builder is fine; a `buildx` deprecation warning is normal
  and harmless).
- On the host: `sudo modprobe uinput` once, if you plan to use the `uinput`
  input backend (the `xtest` backend, used by default, doesn't need it — see
  [Input Handling](Input-Handling)).
- ~2 GB free disk for the base image, another ~2-3 GB for the Xonotic image
  (the game's assets alone are ~1.2 GB).

All commands below assume you're in the repository root.

## 1. Build the base worker image

```bash
docker build -t gst-test workers/base
```

This installs GStreamer 1.24, Xvfb, the X11 utilities, Python (FastAPI,
`python-evdev`, `python-xlib`, `grpcio-tools`), and copies in the adapter/
injector scripts.

## 2. Run the plain demo (no game)

Good for a sanity check that video + input work at all before involving a
real game.

```bash
docker run --rm -it --network host --device /dev/uinput --cap-add SYS_ADMIN \
    -v "$(pwd)/workers/base:/worker" gst-test bash
```

Inside the container:

```bash
cd /worker
bash run_dev.sh
```

This starts Xvfb on `:99`, an `xterm` and `xeyes` as visible "content", the
Input Injector, and the Signaling Adapter. Open **http://localhost:9090** on
the host and reload — you should see the terminal and the eyes. Typing
WASD/etc. types into the `xterm` (there's no window manager, so keyboard focus
follows the mouse pointer — move the pointer over the terminal first). Click
the video to capture the mouse; the eyes will track it.

`--network host` is what makes `localhost:9090` on the host reach the
container directly, and it's also why Xvfb *must* run on `:99` (or any display
other than `:0`) — `:0` could collide with the host's own display.

## 3. Run Xonotic

### 3.1 Get the game archive

Download the Linux build from <https://xonotic.org/download> — the plain
`.zip` (not `-source.zip`, not `-mappingsupport.zip`), currently
`xonotic-0.8.6.zip`, and place it in `workers/xonotic/`:

```bash
mv ~/Downloads/xonotic-0.8.6.zip workers/xonotic/
```

The archive isn't committed to the repo (it's ~1.2 GB and xonotic.org's
mirrors are the canonical source) — the Dockerfile's `COPY xonotic-*.zip`
step will fail with `no source files were specified` if it's missing.

### 3.2 Build the Xonotic image

```bash
docker build --build-arg BASE_IMAGE=gst-test -t xonotic-worker workers/xonotic
```

Build from the **repository root**, pointing at `workers/xonotic` as the
build context — not from inside `workers/`. The build log prints
`ls -la /opt/xonotic` near the end; check it once if anything downstream
complains about a missing binary (see [Troubleshooting](Troubleshooting)).

### 3.3 Run it

```bash
docker run --rm -it --network host --device /dev/uinput --cap-add SYS_ADMIN \
    -v "$(pwd)/workers/xonotic:/worker/workers/xonotic" xonotic-worker bash
```

Inside the container:

```bash
cd /worker
bash run_xonotic.sh
```

First launch takes 10-60 seconds while the engine loads its `.pk3` assets —
the script waits for the game's window to actually appear before starting the
injector and adapter, so there's nothing to race against. Open
**http://localhost:9090**; you should see the Xonotic main menu. Click the
video to capture the mouse, use the keymap in
[Input Handling](Input-Handling) to navigate.

### Useful environment variables (`run_xonotic.sh`)

| Variable | Default | Meaning |
|---|---|---|
| `CG_DISPLAY` | `:99` | X display Xvfb listens on (never use `:0`, see above) |
| `CG_RESOLUTION` | `1280x720x24` | Xvfb screen size/depth; also the game's window size |
| `XONOTIC_DIR` | `/opt/xonotic` | Where the extracted game lives inside the image |
| `XONOTIC_FULLSCREEN` | `0` | `1` to try real fullscreen instead of a borderless window sized to the display |
| `XONOTIC_ARGS` | *(empty)* | Extra engine command-line arguments, appended as-is |

`run_dev.sh` supports the same `CG_DISPLAY`/`CG_RESOLUTION` (plus
`VIDEO_SOURCE`, which it sets to `ximagesrc` itself).

## Rebuilding after code changes

**Both** images need rebuilding after any change to `workers/base/*` — the
Xonotic image is `FROM` the base image, so it silently keeps using whatever
was baked into `gst-test` at its last build:

```bash
docker build -t gst-test workers/base
docker build --build-arg BASE_IMAGE=gst-test -t xonotic-worker workers/xonotic
```

If you only bind-mount `workers/xonotic` into `/worker/workers/xonotic` (as
shown above) rather than mounting all of `/worker`, the Python files
(`signaling_adapter.py` etc.) come from whatever's baked into the image, not
from your working tree — so a stale `gst-test` build is easy to miss. If
you see a traceback mentioning a function you know you already changed or
deleted, rebuild `gst-test` first.
