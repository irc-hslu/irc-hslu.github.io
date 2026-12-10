# Changelog (https://irc-hslu.github.io/orbbecstreamer/docs/changelog)



Newest first. To upgrade, see [Upgrade](/docs/getting-started/install-package#upgrade).

**Downgrading:** an older server refuses to start with config keys it doesn't
know. Before you downgrade, delete the keys the older version doesn't know
(each section lists them). The server and the gateway are replaced
together: never copy either binary between versions.

## v0.1.8 (2026-12-09) [#v018-2026-12-09]

* **Webcams (2D cameras):** a USB webcam can be a server's camera
  (`vendor: "uvc"`, always the only camera of its server). It streams a flat
  picture (`depth_source: none`, the default) or a point cloud with depth
  estimated on the GPU from the colour image (`depth_source: estimated`,
  shown as **Estimated depth**). Estimated depth needs the webcam's
  intrinsics: `intrinsics_path` or `horizontal_fov_deg`. The first start
  builds the model engine (about 3 minutes, once).
  `orbbec_streamer --uvc-test` checks that the server sees the webcam.
  The Operator Console names each camera's depth source (**Measured depth**,
  **Estimated depth**, **Colour only (no depth)**).
* **Depth models included:** MoGe-2 ViT-S and Depth Anything V2 Metric
  Hypersim Small ship as ONNX files in
  `/usr/share/orbbec-streamer/models/mono-depth/`, with their licences. The
  package is larger because of them.
* **Placement** in the Operator Console (`/operator/placement`) puts a
  camera, such as a webcam, into the shared world.
* **LAN viewers work in Chrome without the flag:** remote viewers get the
  hash-pinned WebTransport certificate, so the `--origin-to-force-quic-on`
  workaround is no longer needed (not yet tried from a second machine).
* **Default server id** is `orbbec-streamer@<host>` (or `@<host>:<port>` off
  the default port), so two servers on one host no longer collide.
* **Fixes:** the gateway retries a failed certificate reload; a failed
  estimated-depth solve is counted instead of sending an all-zero frame; the
  console shows lock refusals on every screen, no longer flags the Femto
  Bolt's normal drop rate, and keeps **Stop** available while its own start
  is pending; viewers no longer freeze a bundle when a frame read is slow,
  free GPU memory after a render failure, and remember removed discovered
  servers.
* **Upgrade:** 0.1.7 and earlier upgrade in place. No packaged configuration
  changed, so apt asks no questions. Webcam camera ids change format
  (`uvc:Logitech BRIO/72E9FCD0` becomes `uvc:Logitech-BRIO-72E9FCD0`), so
  viewer or console state kept per camera id may reset once.
* **Downgrade to 0.1.7:** works for Femto Bolt rigs. 0.1.7 has no webcam
  support: restore a Femto Bolt `live.yaml` first.
* After upgrading straight from a 0.1.0 pre-release (poc.9 or earlier), or
  after removing (not purging) 0.1.4 or earlier and installing again, enable
  the services by hand: `sudo systemctl enable --now orbbec-streamer`.

## v0.1.7 (2026-10-28) [#v017-2026-10-28]

* **Pose drift warning:** while the cameras stream, the server compares each
  camera pair with a baseline it takes itself after a 40-minute warm-up. The
  **Camera pose** screen and the server card show **Drift ok**, **Drift
  suspected** or **Drift not monitored**. It only warns; nothing is
  recalibrated by itself. The thresholds (5 mm / 0.3°) are provisional.
* **Auto-calibrate (no board):** an operator can refine the camera poses from
  the scene itself. It commits only what passes its checks.
* **Camera-pose calibration on the real rig:** a camera pair is solved from
  the depth of all shared board views together (4.67 mm / 0.51 px on two
  Femto Bolts). A run needs 5 board views instead of 20.
* **End-to-end latency** (capture to screen, median and p95) in the preview
  stats strip.
* **WebXR** (off unless enabled): on a slow headset the session lowers detail
  step by step. Tested only in simulation.
* **Fixes:** the preflight accepts a newer CUDA minor; the page server finds
  the transport through `transport.json`; `orbbec-tls` and the renewal timer
  behave correctly after an interrupted remove.
* **Upgrade:** from 0.1.6 in place, with no questions. Camera poses from
  0.1.6 stay valid; recalibrating is optional. From 0.1.5 or earlier, see
  v0.1.6.
* **Downgrade to 0.1.6:** works. It ignores `camera-pose.drift-baseline.json`
  and `pose-refine.report.json` next to the pose. Delete any setting 0.1.6
  doesn't know first. If you set `network_probes`, delete that line too (see
  [Active probes](/docs/guides/network#active-probes)).

## v0.1.6 (2026-10-22) [#v016-2026-10-22]

The calibration release.

* **Calibration board** can be changed on the Operator Console's **Board**
  screen (saved in `/var/lib/orbbec-streamer/calibration/board.json`). An
  invalid board in the config falls back to the default board.
* **Live feedback while calibrating:** camera tiles with the detected board
  corners, why views are rejected and why a run is stuck. A view needs only
  two cameras to see the board, held still for about 0.3 s.
* **All cameras solved together,** with quality figures, advisories and a
  saved report per calibration kind.
* **Floor step** (Operator Console wizard and **Calibration → Floor**): fits
  the floor and proposes a placement with the floor at height 0. The viewer
  has **Show floor** and **Pitch**, **Roll** and **Height**. Saved in
  `/var/lib/orbbec-streamer/calibration/floor.json`.
* **Lens correction** of depth and aligned colour on the GPU. A camera with
  an unsupported lens model streams unrectified, with a warning.
* **Cleaner edges, on by default:** no colour bleeding onto background depth,
  flying pixels removed, and an edge-aware depth filter that no longer fills
  holes (about 0.06 ms per camera).
* **Only the operator changes setup** (protocol change 0048): taking the
  setup lock and running calibrations need the operator role. Viewers,
  including LAN viewers, see why setup is off. The page server no longer
  serves the Operator Console to the LAN.
* **Fixes:** live video no longer stops after a depth-range commit followed
  by a capture reopen; capture reopens after a damaged or deleted
  `camera-pose.json`; a calibration started during a profile switch is
  refused (`rig-restarting`).
* **Known issue:** with person segmentation on (`mask.backend: rvm`, the
  default), only the 640×576 depth profiles work. Other depth sizes (320×288,
  1024×1024) need `mask.backend: fill_all`.
* **Upgrade:** from 0.1.5 and earlier in place. The packaged `live.yaml`
  changed, so apt asks about it if you edited yours; keep your version.
* **Downgrade to 0.1.5:** works with the packaged `live.yaml`. 0.1.5 refuses
  settings new in 0.1.6 (for example `processing.seam_filter_enabled`,
  `processing.bilateral_fill_holes`, `processing.mask_foreground_threshold`):
  remove any you added.

## v0.1.5 (2026-10-21) [#v015-2026-10-21]

A packaging and certificate hotfix; the server, gateway and clients are as
in 0.1.4.

* **Certificate renewal no longer stops silently** on a PC whose clock is not
  NTP-synchronised. Once certificates exist, renewal runs while the clock is
  plausible. Otherwise it waits; once the clock is right, run
  `sudo /usr/lib/orbbec-streamer/tls/orbbec-tls --allow-unsynced renew`. The
  first certificate setup still needs a synchronised clock.
* **A damaged certificate or key file is issued again** on the next renewal.
  A damaged certificate authority stops renewal with a message naming
  `sudo /usr/lib/orbbec-streamer/tls/orbbec-tls regenerate-ca --yes`; LAN
  viewers then trust the new authority again.
* **`regenerate-ca` works after a wrong clock.**
* **LAN viewers get the renewed page certificate;**
  `sudo systemctl reload orbbec-streamer-web` works.
* **A failed server reload is retried** on every renewal run.
* **Remove, then install, works like a first install:** the server is enabled
  and started (cameras closed).
* **Your disabled services stay disabled** across upgrades.
* **Purge leaves no configuration behind,** including `*.dpkg-old` and
  `*.dpkg-dist` files.
* **Upgrade:** from 0.1.4 and earlier in place; apt asks nothing.
* **Downgrade to 0.1.4:** works, but 0.1.4 turns the three services back on
  and lacks the renewal fixes.

## v0.1.4 (2026-10-21) [#v014-2026-10-21]

* **Blending in the WebGL2 view, on by default:** overlapping cameras are
  blended as on WebGPU. It turns itself off with software rendering, a GPU
  without 16-bit float targets, or when blending takes more than 40 % of the
  frame time for 2 s. **Blend anyway** in the View section turns it back on.
* **Stricter stream checks in the client:** a video stream whose codec string
  doesn't match is not decoded, and the card says why. A skipped or repeated
  metadata revision makes the client ask for a fresh snapshot.
* **Old debug recordings are refused:** recordings made by v0.1.0-poc.5 or
  older. Recordings from poc.6 and later play.
* **New default calibration board:** ChArUco 4×6 squares, 105 mm squares,
  79 mm markers, `DICT_4X4_50`.
  `/usr/lib/orbbec-streamer/bin/orbbec_streamer --print-charuco-board board.png`
  prints it as a 300 dpi PNG. To keep a board printed from the earlier
  default (7×5, 80 mm), set `calibration.board` in `live.yaml`:
  `squares_x: 7`, `squares_y: 5`, `square_length_m: 0.08`,
  `marker_length_m: 0.06`, `dictionary: DICT_5X5_100`.
* **The real board in the Operator Console:** the camera-pose screen shows
  the configured board's artwork with a print-ready SVG download at physical
  size. Print at 100 % and measure a square before calibrating.
* **Depth calibration plot** entry in the console's navigation.
* **Calmer sync status with two or more cameras:** a skipped frame slot counts
  once, against that camera. `degraded` now means a camera's own drops exceed
  1 % over 30 s, or 3 fall within 10 s, or its jitter is above tolerance.
* **WebXR** (experimental, off): three VR panel toggles that did nothing are
  hidden. Checked only on an emulated headset.
* **Upgrade:** from 0.1.3 and earlier in place; apt asks nothing.
* **Downgrade to 0.1.3:** works; the WebGL2 view draws the nearest point
  again and the old default board returns.

## v0.1.3 (2026-10-18) [#v013-2026-10-18]

* **Camera-pose calibration is no longer mirrored in Y:** the server sends
  each camera's pose with +Y up. Only multi-camera setups with a calibrated
  pose were affected; a placement chosen on a mirrored scene may need
  placing again.
* **`orbbec-console` finds the server by itself again:** `transport.json`
  carries the fields the console reads, so `--server`/`--cert-hash` is not
  needed.
* **Hardware check:** `orbbec-streamer-preflight` warns (never fails) below
  the recommended server hardware: `floor-gpu`, `floor-cpu`, `floor-ram`.
* **Clearer connection problems in the client,** with a tip, retries at least
  1 s apart, and the network rate and round-trip time on the server card.
* **The 3D view falls back to WebGL2** when WebGPU is software-only or fails
  at its first frame, with a **What to do** link. A video decoder that fails
  switches that stream to the built-in WebAssembly decoder.
* **Up to 16 video decoders per viewer** (colour and depth for 8 cameras),
  up from 8. Provisional: measured on stand-in hardware.
* **The 3D view recovers after a lost graphics context** (WebGL2).
* **Server logs** placement commits and per-session media drops.
* **WebXR** (experimental, off): VR viewing for Apple Vision Pro and Meta
  Quest 3/3S, checked only on an emulated headset.
* **Downgrade to 0.1.2:** works, but brings back mirrored poses and the
  console needing `--server`/`--cert-hash`.

## v0.1.2 (2026-10-17) [#v012-2026-10-17]

* **Network page** (`/operator/network`, operators only) also shows, per
  session, the media rate the server hands to the connection.
* **Path estimate without probe traffic:** the client times large media
  records as they arrive, a lower bound of the path's capacity.
* **Active probes complete but off by default** (`serving.network_probes:
  false`). Leave the key off; it is for two-host measurements only.
* **Two servers on one PC work with real cameras:** a server opens only its
  own cameras. Checked on two Femto Bolts, one server per camera.
* **Operator Console fixes:** the header shows the negotiated protocol
  version; a secondary camera that doesn't report its sync signal is no
  longer shown as Degraded; the Colour and Depth tiles no longer show a stale
  "Points drawn" count.
* **Downgrade to 0.1.1:** no config change. Going back to 0.1.0 or earlier:
  first remove an uncommented `network_probes` line; those versions refuse it
  at start.

## v0.1.1 (2026-10-16) [#v011-2026-10-16]

* **Passive network sensing** (protocol 1.2): client and server estimate the
  network path from the traffic already flowing and exchange a report about
  once a second. The Network page shows it. Nothing acts on it yet.
* **More robust clients:** a stream type the client doesn't know is ignored
  instead of dropping the session.
* **Operator Console:** the server name menu has About and Copy details.
* **`live.yaml`:** the packaged file gains a commented-out `network_probes:
  false` line. If you edited yours, apt asks on upgrade: keep your version.
* **Downgrade to 0.1.0 and earlier:** servers poc.9 and earlier refuse
  `serving.lan_viewers` (`Unsupported serving key: lan_viewers`); delete that
  line.

## v0.1.0 (2026-10-16) [#v010-2026-10-16]

The first complete release: install one package, start the cameras,
calibrate, and view the fused 3D stream in a browser.

* One package for Ubuntu 26.04 with an NVIDIA GPU: the server, the page
  server with the browser client and the Operator Console, `orbbec-console`,
  a preflight check, a support report, a per-install certificate authority
  with automatic rotation, udev rules and an operator group.
* Install starts the server with the cameras closed. Upgrades keep the
  service state, `live.yaml` edits, calibration and the engine cache.
* Calibration from the Operator Console: depth range, and camera pose for
  several cameras with a ChArUco board.
* Several cameras with hardware sync, and several servers in one view.
* Remote viewers on the LAN (opt-in).
* Browser decoding with WebCodecs, or the bundled WebAssembly HEVC decoder
  where the browser has no exact hardware path.

## v0.1.0 proof-of-concept builds [#v010-proof-of-concept-builds]

Pre-releases for evaluation, before v0.1.0 (2026-10-05 to 2026-10-15):
poc.1 to poc.11 and rc.1.

* **poc.1 to poc.6** were built by hand, server PC only. The engine was built
  by hand until poc.6, which builds it on the first start.
* **poc.4:** installing no longer starts the cameras.
* **poc.5:** the depth-quantization revision persists across restarts.
* **poc.9:** cameras start closed; **Start cameras** on the page. The
  Operator Console arrives, with the operator role and
  `serving.console_origins`.
* **poc.10:** **Start cameras** from the Operator Console; install starts the
  server with the cameras closed; several servers in one view; remote viewers
  on the LAN.
* **poc.11:** camera-pose calibration in the Operator Console.
* **rc.1:** release candidate for v0.1.0; no product changes from poc.11.
* **Downgrading to poc.9 or earlier:** delete `serving.lan_viewers` from
  `live.yaml` (poc.8 and earlier also `serving.console_origins`).
