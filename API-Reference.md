# API Reference

The Signaling Adapter (`signaling_adapter.py`) serves a small FastAPI app on
port **9090**.

## HTTP endpoints

### `GET /`

The dev demo page: a `<video>` element, a WebRTC client that negotiates a
connection on load, and keyboard/mouse capture wired to the input path below.
Not meant for production use — it's there so you can drive the worker from a
plain browser tab without a real front-end.

### `GET /ready`

Readiness probe. Returns `200 {"status": "READY", "pipeline": "PLAYING"}` once
the GStreamer pipeline is in the `PLAYING` state, `503` otherwise.

### `POST /sdp`

The only signaling endpoint that matters. Body:

```json
{"sdp": "<SDP offer text>", "type": "offer"}
```

The worker is always the *answerer* — it rejects anything with
`"type" != "offer"` (400). On success it returns the SDP answer:

```json
{"sdp": "<SDP answer text>", "type": "answer"}
```

What happens on the server: the offer's `m=video` payload types are scanned
for an H.264 codec with `packetization-mode=1` (constrained-baseline
preferred over plain baseline); if none is found, `400`. The pipeline's
`rtph264pay` is rebuilt to use that exact payload type *only if it changed*
from the currently running one (or the pipeline had errored) — otherwise the
existing `webrtcbin` is reused as-is, see [Architecture](Architecture). ICE
gathering is **not trickled**: the call blocks until gathering completes (up
to 10s, or 15s if `STUN_SERVER` is set) and the answer already contains every
candidate.

### `POST /ice`

Accepts one remote ICE candidate:

```json
{"candidate": "...", "sdpMLineIndex": 0}
```

This exists for a future trickle-ICE flow but isn't exercised by the current
non-trickle demo page — since the worker doesn't trickle its *own* candidates
back out anywhere (no WebSocket to the browser), a full round trip needs the
Java Signaling Server. See [Architecture](Architecture) and
[Troubleshooting](Troubleshooting).

### `POST /input`

HTTP fallback for input — mainly useful for `curl`/scripted testing, and as a
safety net for the browser client during the brief window before its Data
Channel opens. Body:

```json
{
  "keys_down": [17],
  "keys_up": [],
  "mouse": {"dx": 5, "dy": -2, "buttons": 1, "wheel": 0},
  "heartbeat": false
}
```

All fields are optional; send only what changed. `keys_down`/`keys_up` are
**Linux key codes** (`input-event-codes.h`), not JavaScript key codes — see
[Input Handling](Input-Handling) for the supported set and why the codes
matter. `mouse.buttons` is a bitmask (bit 0 = left, bit 1 = right, bit 2 =
middle); omit it to leave button state unchanged. `heartbeat: true` re-sends
the current held-keys/buttons state without changing it — the client sends
this once a second while something is held down, since the Input Injector
auto-releases everything if it stops hearing from the client (a dead tab
shouldn't leave WASD stuck held forever).

Returns `503` if the Input Injector isn't reachable on its Unix socket, `400`
if the payload fails validation (e.g. a key code outside `1..767`).

### `POST /restart`

Always returns `501`. This is intentional, not a stub waiting to be filled
in: in the current architecture the *browser* is the WebRTC offerer, so only
the browser can meaningfully restart ICE (`pc.restartIce()` + a fresh
`POST /sdp` on the same connection — which the adapter already handles
without discarding Data Channels, see [Architecture](Architecture)). There's
nothing for a *server-side* restart endpoint to do here.

## WebRTC Data Channels

The demo page creates both channels **before** calling `createOffer()`, so
they're negotiated in the very first offer/answer exchange — no separate
renegotiation round.

### `input` (ordered, reliable)

Same JSON shape as `POST /input` above, sent as a data channel string
message. The server-side handler (`_on_input_message`) runs the exact same
validation function (`_apply_input`) as the HTTP endpoint, so behavior is
identical either way — the Data Channel is just the lower-latency path once
it's open (no per-message TCP/HTTP overhead).

### `metrics` (unordered, `maxRetransmits: 0`)

Server → client only, no messages expected from the browser on this channel.
Once a second, once the channel reports `OPEN`, the adapter sends:

```json
{"fps": 30, "bitrate_kbps": 148.9, "width": 1280, "height": 720, "ts": 1732600000000}
```

These numbers come from pad probes on the live pipeline (frames counted after
`videoconvert`, bytes counted after `rtph264pay`) — they describe what the
worker actually encoded that second, not what the browser measured arriving
(that's what `RTCPeerConnection.getStats()` is for, client-side, if you need
it). `width`/`height` reflect the negotiated capture resolution and can be
`null` for the first tick or two before caps are available.

Unordered + zero retransmits is deliberate: a dropped metrics packet isn't
worth retransmitting a second late, the next one will be along in a second
anyway.
