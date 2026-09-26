# Cloud Gaming Platform — Worker Wiki

This wiki documents the **Game Worker** component of the Cloud Gaming Platform pet
project: the Docker container that runs a game, captures its screen, encodes it to
H.264 and streams it to a browser over WebRTC, while relaying keyboard/mouse input
back into the game.

It does **not** cover the Control Plane services (User Service, API Gateway, the
future Session Manager / Signaling Server) — this wiki is scoped to the worker only.

## Pages

- **[Architecture](Architecture)** — Control Plane vs. Worker, the GStreamer
  pipeline, the two Docker images, how video and input flow end to end.
- **[Getting Started](Getting-Started)** — build the images and run the worker
  locally, both the plain demo (`run_dev.sh`) and the real game (`run_xonotic.sh`).
- **[API Reference](API-Reference)** — every HTTP endpoint and WebRTC Data Channel
  the Signaling Adapter exposes.
- **[Input Handling](Input-Handling)** — how keyboard/mouse input gets from the
  browser to the game, the two injector backends, and the supported key set.
- **[Troubleshooting](Troubleshooting)** — real problems we hit while building
  this and how they were fixed, so you don't have to rediscover them.

## Current status

| Piece | State |
|---|---|
| Video capture → H.264 → WebRTC | ✅ working (`videotestsrc` and `ximagesrc`) |
| Keyboard/mouse input (HTTP + Data Channel) | ✅ working |
| Xonotic running inside the worker | ✅ working (software rendering, no GPU) |
| WebRTC metrics Data Channel (fps/bitrate) | ✅ working |
| Trickle ICE | ⏳ deferred — needs the Java Signaling Server's WebSocket |
| Server-driven ICE restart | ⏳ deferred — same reason; restart is client-driven today |
| Java Signaling Server / Session Manager | ⏳ not started |

## Repository layout

```
workers/
  base/                   # generic worker image: GStreamer + signaling adapter + input injector
    Dockerfile
    signaling_adapter.py  # FastAPI app: WebRTC signaling, video pipeline, input/metrics
    input_injector.py     # writes keyboard/mouse events into the X session
    input_bridge.py       # shared Protobuf loading + HTTP↔injector glue
    input.proto           # PlayerInput wire format
    run_dev.sh            # dev demo: Xvfb + xterm/xeyes, no game
  xonotic/                # Xonotic-specific image, built FROM the base image
    Dockerfile            # unpacks a locally-provided Xonotic .zip
    run_xonotic.sh         # Xvfb + Xonotic (software rendering) + injector + adapter
    xonotic-0.8.6.zip     # NOT in the repo — download it yourself, see Getting Started
```
