# Architecture

## Where the worker sits

The platform's overall design (see the main architecture doc) splits into two
planes:

- **Control Plane** — stateless Java/Kotlin services: API Gateway, User Service,
  the future Session Manager and Signaling Server. They handle auth, balance,
  and session orchestration.
- **Game Worker Plane** — this repo's `workers/`. Each worker is one Docker
  container running one game session for one player. It's stateful and it is
  *not* load-balanced; a Session Manager will eventually start/stop containers
  one at a time via the Docker SDK (dev) or the Kubernetes API (prod).

Today there is no Session Manager yet, so a worker is started and driven
directly (`docker run` + a shell script), and the browser talks to it directly
over plain HTTP/WebRTC — no signaling server in between. That's the piece this
wiki's [Home](Home) status table lists as "not started".

## Inside a worker: the GStreamer pipeline

The Signaling Adapter (`signaling_adapter.py`) builds this pipeline
programmatically (not via `gst-parse`, to get clearer errors on failure):

```
[videotestsrc | ximagesrc] → capsfilter(fps) → videoconvert → capsfilter(I420)
    → x264enc (zerolatency, ultrafast) → capsfilter(baseline H.264) → rtph264pay → webrtcbin
```

- **Video source** is chosen by the `VIDEO_SOURCE` env var: `videotestsrc`
  (a bouncing ball, for pipeline testing without any X session) or `ximagesrc`
  (captures an actual X display — this is what's used to stream Xonotic).
- **Payload type (pt)** for `rtph264pay` is *not* fixed. The worker is a WebRTC
  *answerer* — the browser's offer lists the H.264 payload types it supports
  (e.g. 97, 105, 126, ...), and the adapter picks a compatible one
  (`packetization-mode=1`, baseline profile) and rebuilds the encoder chain
  with that exact `pt` before answering. See [Troubleshooting](Troubleshooting)
  for why this matters.
- The pipeline is **not** rebuilt on every renegotiation — only when the
  payload type changes or the pipeline hit a GStreamer `ERROR` state. A same-pt
  re-offer (page reload, ICE restart) reuses the running `webrtcbin`, so it
  doesn't tear down already-open Data Channels for no reason.

## Signaling: who's the offerer

The browser is always the WebRTC **offerer**; the worker only answers. This is
a deliberate simplification for the current no-Java-server setup, and it has
one consequence worth knowing: the worker can't itself trigger an ICE restart
(there's no `/restart` that does anything server-side — see
[API Reference](API-Reference)). A restart has to come from the browser
(`pc.restartIce()` + a fresh offer to `POST /sdp`).

## Data flow, end to end

```
Browser                          Worker (this repo)
--------                          ------------------
RTCPeerConnection
  createDataChannel('input')
  createDataChannel('metrics')
  addTransceiver('video', recvonly)
  createOffer() ──── POST /sdp ──▶ pick H.264 pt, build/reuse pipeline,
                                    answer, start ICE gathering
              ◀──── SDP answer ───
  (ICE connects, video starts flowing over webrtcbin)

  DataChannel('input').send(JSON) ──▶ on-message-string ──▶ _apply_input()
                                        ──▶ Unix DGRAM socket (input.proto)
                                        ──▶ Input Injector ──▶ X session ──▶ game

                                    pad probes on the pipeline ──▶ MetricsCollector
              ◀── DataChannel('metrics') ◀── JSON once/second
```

Two processes run inside the container: the **Signaling Adapter** (owns the
GStreamer pipeline and the WebRTC/HTTP surface) and the **Input Injector**
(owns the virtual keyboard/mouse and writes into the X session). They talk to
each other over a Unix datagram socket (`/tmp/input.sock` by default) using a
small Protobuf message (`input.proto`) — see [Input Handling](Input-Handling).

## Two Docker images

- `workers/base` — the generic worker: GStreamer, the adapter, the injector,
  and `run_dev.sh` (Xvfb + `xterm`/`xeyes` as a stand-in "game" for testing the
  video/input pipeline without needing an actual game).
- `workers/xonotic` — built `FROM` the base image, adds Xonotic's runtime
  dependencies and a locally-provided game archive, plus `run_xonotic.sh`
  which launches the real game instead of the demo apps.

Splitting it this way keeps the generic worker infrastructure reusable for
whatever game gets added next (per the architecture doc's game catalog:
OpenRA, SuperTuxKart, ...) without duplicating the GStreamer/WebRTC plumbing.

## No GPU

Both images render with Mesa's `llvmpipe` (`LIBGL_ALWAYS_SOFTWARE=1`) — pure
CPU rasterization, no `/dev/dri` passthrough. That's a deliberate choice for
this dev setup (see [Getting Started](Getting-Started)): it's slow, but it
needs no GPU driver stack in the container and works identically on any host.
A GPU-accelerated `prod` profile (NVENC/VAAPI passthrough) is future work.
