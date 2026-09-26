# Troubleshooting

Real problems hit while building this worker, in the order you're likely to
hit them.

## ICE gathering hangs / times out, no candidates at all

**Symptom:** `POST /sdp` eventually fails with `ICE gathering не завершился
за 10с`, and the log shows the SDP negotiation getting as far as "Answer
created, waiting for ICE gathering..." and then nothing — no
`ICE gathering state: gathering`, no candidates.

**Cause:** the browser's `RTCPeerConnection` had nothing to negotiate. A bare
`new RTCPeerConnection()` with no track, no transceiver, and no data channel
produces an offer with **zero `m=` lines** — `webrtcbin` builds an answer for
an empty offer, there's no transport to gather candidates *for*, and nothing
ever happens.

**Fix:** always call `pc.addTransceiver('video', {direction: 'recvonly'})`
(and/or `createDataChannel(...)`) *before* `createOffer()`. The adapter
also checks for this now and returns a clear `400` ("Offer без m-line") if it
happens again.

## `TimeoutError: ICE gathering не завершился за 10с`, but the offer looks fine

**Symptom:** offer has a proper `m=video` line, the log shows negotiation
proceeding, but ICE gathering never starts (`_check_if_negotiation_is_needed`
logs like *"no local description set"* or *"unassociated transceiver"* if you
run with `GST_DEBUG=webrtcbin:6`).

**Cause:** `rtph264pay`'s payload type (`pt`) didn't match anything the
browser's offer advertised. `webrtcbin` couldn't find a compatible
transceiver for the offered codecs, silently negotiated the connection as
receive-only/inactive, and gathering for a transport nobody's using doesn't
produce anything useful in time.

**Fix:** don't hardcode `pt`. Parse the offer's `m=video` section for an
H.264 entry with `packetization-mode=1`, extract its `pt`, and set
`rtph264pay`'s `pt` property to match before answering (see
`_pick_h264_pt()` in `signaling_adapter.py`). This is why the pipeline gets
rebuilt when `pt` changes — see [Architecture](Architecture).

## `AttributeError: 'GstSdp' object has no attribute 'sdp_message_parse_string'`

**Symptom:** `POST /sdp` returns `500` with this exact traceback, right after
the container otherwise looks like it started fine (Xvfb up, pipeline
`PLAYING`, `Uvicorn running`).

**Cause:** stale Docker image. `sdp_message_parse_string` was an earlier,
since-replaced call (current code uses `sdp_message_parse_buffer`) — this
error means the *code inside the image* predates the fix, even though the
source file on disk is current. It shows up specifically when only
`workers/xonotic` gets rebuilt/rebind-mounted but `workers/base`'s image
(`gst-test`) is stale, since the Xonotic image is `FROM` it and bakes in
whatever `gst-test` had at build time.

**Fix:** `docker build -t gst-test workers/base` first, *then* rebuild
`xonotic-worker`. See [Getting Started](Getting-Started)'s "Rebuilding after
code changes" section — same root cause produces `can't open file
'/worker/input_injector.py'` if a whole new file was added since the last
`gst-test` build, not just an edited one.

## `xinput list` under Xvfb never shows the `uinput` virtual devices

**Symptom:** `input_injector.py --selftest` (default `uinput` backend)
succeeds and even shows the devices in `/proc/bus/input/devices` — but
`DISPLAY=:99 xinput list` only shows `Virtual core pointer/keyboard` and
`Xvfb mouse/keyboard`, never `cg-virtual-keyboard`.

**Cause:** this isn't a bug, it's how Xvfb works. `uinput` devices are real
kernel input devices; a normal X server (or Wayland compositor) picks them up
through the OS's input stack, but **Xvfb has no such backend** — it only
knows about its own synthetic `Xvfb mouse`/`Xvfb keyboard` devices.
`/dev/uinput` events never reach it, no matter how correctly they're
generated.

**Fix:** use the `xtest` backend instead, which writes directly into the X
server via the XTEST extension rather than going through the kernel input
layer at all. Confirmed working against a real Xvfb instance (candidates and
key events observed on the X server side, not just "the call didn't error").
See [Input Handling](Input-Handling).

## Keys get "stuck" (stay held forever)

**Symptom:** press W, the character keeps moving after releasing it.

**Cause:** an injector that only ever emits key-*down* and never key-*up* —
easy to do by accident if you model input as "these keys are pressed" without
also diffing against what was pressed *last* time.

**Fix:** the Injector always compares the incoming snapshot against its own
previously-applied state and emits both directions: keys that dropped out of
`pressed_keys` get an explicit key-up. There's also a watchdog
(`INPUT_HELD_TIMEOUT_S`, default 3s): if nothing's heard from the client for
that long while something is still held, everything gets released
automatically — covers a crashed tab or a dropped connection, not just a
missing key-up in one packet.

## Docker build fails with `unable to prepare context` or `COPY failed: no source files were specified`

**Symptom:** either the build context path is wrong, or `COPY xonotic-*.zip`
fails.

**Cause, most common:** building from the wrong working directory. The build
*context* is whatever directory you pass as the last argument to
`docker build` — `docker build -t xonotic-worker workers/base` (note:
`base`, not `xonotic`) will happily find *a* `Dockerfile` there and fail in
confusing ways trying to `COPY` a zip file that was never meant to be in that
folder.

**Fix:** always build from the repository root, and double-check which
`Dockerfile` you're pointing at:

```bash
docker build -t gst-test workers/base
docker build --build-arg BASE_IMAGE=gst-test -t xonotic-worker workers/xonotic
```

If `workers/base/Dockerfile` or `workers/xonotic/Dockerfile` is missing
entirely, check whether it got *moved* instead of copied at some point —
`workers/base/Dockerfile` starts with `FROM ubuntu:24.04`;
`workers/xonotic/Dockerfile` starts with `ARG BASE_IMAGE=gst-test`. If one is
sitting in the other's folder, `head -3 Dockerfile` tells you immediately
which is which.

## Xonotic engine binary not found (`xonotic-linux*-glx/sdl`)

**Symptom:** `run_xonotic.sh` prints "Не нашёл исполняемый файл движка" and
lists the extracted directory's contents.

**Cause:** the archive's internal layout differs from what was expected
(e.g. a different top-level folder name, or the release only ships the SDL
binary, not GLX).

**Fix:** the Dockerfile already prints `ls -la /opt/xonotic` and the list of
`xonotic-linux*` files during the build — check that output first. The
launch script tries, in order: `xonotic-linux-glx.sh`, `xonotic-linux64-glx`,
`xonotic-linux-sdl.sh`, `xonotic-linux64-sdl`. If the real filename doesn't
match any of these, add it to that list in `run_xonotic.sh`.
