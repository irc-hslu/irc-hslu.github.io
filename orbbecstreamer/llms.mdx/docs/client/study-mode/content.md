# Study mode (https://irc-hslu.github.io/orbbecstreamer/docs/client/study-mode)



Study mode shows the same live scene in one of six cells and records how the session ran. A cell is a representation (`video` or `cloud`) on a display (`monitor`, `hmd` or `autostereo`).

## Parameters [#parameters]

Add them to the address. They work in the packaged build, like `?xr=1` and `?displayxr=1`.

| Parameter                        | Effect                                                                                                                                                                                                                             |
| -------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `?rep=cloud`                     | 3D point cloud. The default.                                                                                                                                                                                                       |
| `?rep=video`                     | One camera's colour from the same stream the cloud uses, on a flat quad. No points, no extra stream. See [The video cell](#the-video-cell).                                                                                        |
| `?display=monitor`               | A normal 2D screen. The default.                                                                                                                                                                                                   |
| `?display=hmd`                   | A VR headset through WebXR. Same path as `?xr=1`. Needs a browser with `immersive-vr` and the WebGL2 engine.                                                                                                                       |
| `?display=autostereo`            | An autostereoscopic display. Same path as `?displayxr=1`. Needs the DisplayXR Browser (`inline-3d`) and the WebGL2 engine.                                                                                                         |
| `?study=1`                       | Study layout, answers and the session log.                                                                                                                                                                                         |
| `?addDelayMs=120`                | Hold every decoded frame set 120 ms before it is shown. 0 to 2000.                                                                                                                                                                 |
| `?videoCamera=cam-a`             | The capture camera that defines the view in every cell, and whose colour the video cell shows. Default: the first camera in (server id, bundle id, camera id) order. A name no connected server has stops the cell with a message. |
| `?angle=20`                      | Monitor only: the vertical visual angle the camera image occupies on the screen, in degrees, 2 to 120. Default 20.                                                                                                                 |
| `?screenCm=69`                   | Monitor only: diagonal of the screen in centimetres, 10 to 1000. Default 60; the log says when it was assumed.                                                                                                                     |
| `?viewCm=60`                     | Monitor only: eye to screen distance in centimetres, 10 to 1000. Default 60.                                                                                                                                                       |
| `?orbitDeg=30`                   | Orbit limit around the start in degrees, 0 to 90. Default 30.                                                                                                                                                                      |
| `?freezeTimeoutS=20`             | Seconds to wait for the view to start (every configured server holding a bundle, or the `?videoCamera=` camera appearing), 1 to 600. Default 20.                                                                                   |
| `?targetM=2`                     | Depth of the orbit target, of the video quad and of the 3D display's zero parallax, in metres, 0.3 to 10. Default 2 (a person standing in front of the camera).                                                                    |
| `?clip=lab-2`                    | A free-text label for the scene or clip. Written to the log and to every response; the analysis joins the correct answers from its own clip table.                                                                                 |
| `?pid=P07`                       | The participant id: 1 to 64 characters of `A-Z a-z 0-9 _ -`. Written to the log. Anything else stops the cell with a message.                                                                                                      |
| `?task=nearer,marker,rating,ssq` | Which answers are asked, a comma list. Default `nearer,rating`. `ssq` is the Simulator Sickness Questionnaire and cannot be combined with another task.                                                                            |
| `?q=acr,comfort`                 | The rating questions, a comma list of `acr` (Overall quality, Bad to Excellent), `comfort` or `realism`. Default `acr`. An unknown key stops the cell.                                                                             |
| `?block=B2`                      | A block label, 1 to 32 characters. Written to the log and to every response.                                                                                                                                                       |
| `?practice=1`                    | Marks the session as practice. Written to the log and to every response.                                                                                                                                                           |

If you give `rep` or `display`, that cell alone decides which view runs: `?display=monitor&xr=1` does not start VR. Without both, `?xr=1` and `?displayxr=1` work as before.

### A cell that cannot run [#a-cell-that-cannot-run]

If the browser cannot run the cell, the view is replaced by a message that names it, for example `Cell "cloud" on "hmd" (3D point cloud on a VR headset) cannot run in this browser: no WebXR immersive-vr session is available.` `hmd` and `autostereo` are refused the same way on a page that runs on WebGPU (a development-build `?engine=webgpu`). An unknown value (`?rep=VR`), a bad delay (`?addDelayMs=-5`) or an invalid `?pid=`, `?block=`, `?practice=`, `?task=` or `?q=` gets the same treatment. The client never shows another cell instead, because that would silently corrupt a session. No server is connected and nothing is logged.

## The same view in every cell [#the-same-view-in-every-cell]

All six cells show the same picture from the same place: **one capture camera**, the one whose colour the video cell shows. The cloud is rendered from that camera's optical centre, looking down its axis, with the camera's image up and its real vertical field of view, and the video is that camera's image drawn at the same size. So a subject sits at the same place in the video and in the cloud, at any depth. The choice is deterministic: `?videoCamera=`, or the first camera in (server id, bundle id, camera id) order. With several servers the default waits until every configured server holds a bundle, so the arrival order cannot change it; give `?videoCamera=` to start on one server. The viewpoint is **frozen** as soon as the chosen camera's bundle has geometry (no frame needed) and the log names the server, bundle and camera.

* **Monitor.** The page must be **full screen**: the study control covers the view with a **Start** button that enters it, and covers it again if the participant leaves. The camera image then occupies `?angle=` degrees of the screen's height as seen from `?viewCm=`. The client works that out from the canvas height over the screen height, times the physical screen height from `?screenCm=` (diagonal, with the screen's own pixel aspect), and again on every resize. **Without `?screenCm=` the client assumes 60 cm and notes it in the log**: give the real diagonal for a real monitor. The log keeps the canvas and screen size, whether the page was full screen, the canvas angle and the field of view used, and whether the angle fitted the canvas.
* **3D display.** The camera's own field of view, with zero parallax at `?targetM=`, where the video quad sits and fills the glass. The display's physical size belongs to the display runtime and is not known to the page, so the log says so instead of an assumed size.
* **HMD.** The stage puts the camera's optical centre on the head's start pose at scale 1 with the head's heading, and places itself once the viewpoint is frozen (an HMD cell entered earlier waits; it never falls back to life size). The video screen is the camera's image plane at `?targetM=`, so it subtends the camera's own field of view. **The stage is locked in a study**: grab, scale, snap turn, height and the Life size and Tabletop presets do nothing, and the log counts each attempt. The stage never pitches or rolls, so the camera's pitch and roll are not applied; the log gives their size. `?angle=` does not apply: a headset shows the real angle.

The orbit camera and the video quad are exact for a pinhole camera with the principal point at the image centre; a real offset of a few pixels shifts the cloud by that much and is not corrected.

### The view waits for the camera [#the-view-waits-for-the-camera]

Nothing is drawn, and the study control covers the page with "Waiting for the view to start", until the viewpoint is frozen, and no answer is taken meanwhile. If it is still not frozen after `?freezeTimeoutS=` seconds (a server never sent a bundle, or the wanted camera never appeared), the cell stops: the cover names the servers without a bundle, the session log records the same reason in `blockedReason`, and answers stay refused. An HMD session before the freeze never places the stage, and the same stop is logged. While any cover is up (waiting, full screen needed, or stopped) the rest of the control is inert and **Start** has the focus. If the browser refuses the full-screen request, the cover shows the reason and the log notes it.

### Known limits of the matched view [#known-limits-of-the-matched-view]

* **fx and fy.** The cloud camera has one field of view with square pixels. The client takes the vertical field of view from `fy` and scales the horizontal projection by `fx / fy`, so a subject lands where the camera image has it (the ratio is logged as `horizontalScale`; a test with `fx != fy` checks it within 2 %).
* **Principal point.** A principal point away from the image centre is not modelled: the whole view sits off the camera image by that offset.
* **HMD pitch and roll.** The stage never pitches or rolls, so a camera that is tilted looks level in the headset; `pitchDeg` and `rollDeg` in the log give the gap.

### Orbit limit [#orbit-limit]

On the monitor and the 3D display (cloud cell) the view can turn `?orbitDeg=` degrees left, right, up and down around the target `?targetM=` straight ahead of the camera, and the distance can change by 20 %. There is no panning, by mouse or by Ctrl and the arrow keys. The arrow keys and the mouse orbit through the same limits. The video cell does not orbit. The headset is free.

### The video cell [#the-video-cell]

The chosen camera's colour tile, drawn from the colour texture the cloud cell samples (the same decoded frame: no second decode, no second stream), on that camera's image plane at `?targetM=`. No points are drawn.

| Display    | What the participant sees                                                                                |
| ---------- | -------------------------------------------------------------------------------------------------------- |
| Monitor    | The image at `?angle=` degrees high, letterboxed in the window, the rest background colour, no orbit.    |
| HMD        | A flat virtual screen fixed in the room, subtending the camera's field of view from the start head pose. |
| 3D display | The image flat on the glass; both eyes see it identically.                                               |

The software tests project a test subject at 2 m through the cloud camera of each cell and through the video quad, and require the image positions to agree within 2 %.

## Added delay [#added-delay]

The cells have different latencies. `?addDelayMs=n` pads a fast cell to the slowest one. Each decoded frame set waits `n` ms (plus up to one display frame, about 16 ms) before it is uploaded for drawing. The wait is released from the engine's frame, which also runs inside a headset session, with a 20 ms timeout as a fallback if the render loop is parked. It comes after the latency probe's pairing stamp, so the log's `total` latency includes it, and the per-bundle fps and the pair tap count a frame set only when it leaves the queue.

The queue is sized for the delay at 60 sets/s on 8 bundles (`n` ms of frames each). If it still overflows, the oldest frame set is dropped, its frames are closed, and the drop is counted for that bundle under the reason `delay` in `droppedByReason`. Frame sets still held when a session ends are closed without counting as drops. The log's `addDelay` shows the delay as it happened (mean and maximum hold time, released and dropped counts).

## Study layout [#study-layout]

`?study=1` hides the side panel and its toggle, the renderer and decoder chips, the notices and the developer controls. Nothing tells the participant how the stream is doing: no cell name and no connection words (the connection state is in the log). In the headset there is no status pill and no panel either. What stays:

* the view (and the **Enter VR** or **3D display** button for those displays);
* a small box in the bottom-left corner with a neutral spinner until the first frame set is shown, **Download session log** and the two questions below.

The client connects to the server it was loaded from, as it does without study mode. Servers you added earlier are reconnected too.

### Answers [#answers]

Both questions are plain buttons and radio buttons, so the mouse and the keyboard work. They are on the page, so a participant can answer before entering VR. There is no in-headset UI yet.

`?task=` picks which are shown.

* **Which is nearer?** (`nearer`) `A` or `B`. A second press within 300 ms of the last answer is ignored (key repeat, double click).
* **Which marker?** (`marker`) Five buttons, 1 to 5. Same repeat and 300 ms rules.
* **SSQ** (`ssq`) The Simulator Sickness Questionnaire (Kennedy et al. 1993), asked before and after each display block on its own page (`?study=1&task=ssq`): no view, no full screen, no wait for the camera. 16 symptoms, each None, Slight, Moderate or Severe (0 to 3). **Submit** is enabled when all 16 are answered; it records 16 responses in item order (`question` is the item key, for example `fatigue`, `nausea`) and the form is then closed. `rtMs` is the time since the page started.
* **Rating** (`rating`) One 5-point group per question in `?q=`, each with its own **Submit**. `acr` is the ITU-T P.910 Absolute Category Rating scale: 1 Bad, 2 Poor, 3 Fair, 4 Good, 5 Excellent, under "Overall quality". Choosing a number only selects it; **Submit** records it, so arrow-keying through the numbers logs nothing. After **Submit** the selection clears, so the next clip starts without an answer.

The participant view never shows the clip, block, practice flag or participant id.

Every answer is one response with a sequence number (1, 2, 3...), the time, the cell, the clip, the value, and the fields listed under [`responses`](#responses). No answer is taken before the view is frozen. A line under the questions says `Answer 3 recorded: …`, so each confirmation reads differently. Changing an answer adds a new response; the log keeps all of them.

## Session log [#session-log]

**Download session log** writes a JSON file named `orbbec-study-<rep>-<display>-<start time>.json`. In a development build, `window.__orbbec.studyLog()` returns the same object. Every ring below is bounded and keeps the newest rows; the `overwritten` and `droppedResponses` fields count what was lost.

Top level (`schemaVersion` is `3`; it changes when a field changes meaning):

| Field                                               | Meaning                                                                                                                                                                                                                                                                                                                                                                    |
| --------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `schemaVersion`                                     | Version of this file layout.                                                                                                                                                                                                                                                                                                                                               |
| `cell`                                              | `{ rep, display }`.                                                                                                                                                                                                                                                                                                                                                        |
| `clip`, `pid`, `block`, `practice`                  | `?clip=`, `?pid=` and `?block=` (or `null`), and `?practice=` (`false` by default).                                                                                                                                                                                                                                                                                        |
| `questions`, `tasks`                                | The rating question keys and the answer tasks shown.                                                                                                                                                                                                                                                                                                                       |
| `addDelayMs`, `addDelay`                            | The configured delay, and `{ configuredMs, meanHeldMs, maxHeldMs, released, dropped }` as measured.                                                                                                                                                                                                                                                                        |
| `engine`                                            | `webgpu`, `webgl2` or `none`.                                                                                                                                                                                                                                                                                                                                              |
| `latencyProbe`                                      | Always `true` in study mode.                                                                                                                                                                                                                                                                                                                                               |
| `userAgent`, `screen`                               | Browser user agent; screen `width`, `height`, `devicePixelRatio`.                                                                                                                                                                                                                                                                                                          |
| `xr.immersiveVr`, `inline3d`                        | Whether this browser reported `immersive-vr` support and a usable `inline-3d` runtime.                                                                                                                                                                                                                                                                                     |
| `clocks`                                            | A map naming the clock of every time field, as below.                                                                                                                                                                                                                                                                                                                      |
| `timeOriginMs`, `startedEpochMs`                    | `performance.timeOrigin` and `Date.now()` at the start, both epoch milliseconds. `timeOriginMs` plus a `performance.now()` value is epoch milliseconds.                                                                                                                                                                                                                    |
| `startedMs`, `stoppedMs`, `downloadedMs`            | `performance.now()` milliseconds. `stoppedMs` is `null` while the page runs.                                                                                                                                                                                                                                                                                               |
| `sampleIntervalMs`, `overwritten`                   | `1000`; samples lost to the 7200-sample ring (2 hours).                                                                                                                                                                                                                                                                                                                    |
| `notes`                                             | Plain-text facts about the run, such as a server that gave no clock offset.                                                                                                                                                                                                                                                                                                |
| `droppedResponses`                                  | Answers refused after the 5000-response cap.                                                                                                                                                                                                                                                                                                                               |
| `events`                                            | `{ tMs, kind }`: `xr-enter` and `xr-exit` when the pose source changed, and `trial-start` once, stamped with the display time of the first frame presented after the viewpoint froze and every cover (waiting, full screen needed, stopped) was down, so the clip is on screen.                                                                                            |
| `viewpoint`                                         | The frozen start viewpoint, or `null` until the chosen camera has geometry: `camera` (`serverId`, `bundleId`, `cameraId`, `chosenBy`), `eye`, `target`, `targetM`, `cameraVerticalFovDeg`, `horizontalScale`, `pitchDeg`, `rollDeg`, `angleDeg`, `screen` (`diagCm`, `viewCm`, `assumed`; `null` outside a monitor cell) and `clamp` (`orbitDeg`, `radiusPct`, `panning`). |
| `monitor`                                           | Monitor cells: `{ canvasHeightPx, screenWidthPx, screenHeightPx, fullscreen, canvasAngleDeg, fovDeg, fits }` at the start and after each size change (newest 32).                                                                                                                                                                                                          |
| `xrStage`                                           | HMD cells: the stage `placements` actually used (`scale`, `yaw`, `x`, `y`, `z`; the first is the start) and `blocked`, the grab, scale, turn and height attempts the locked stage refused. `null` outside an HMD cell.                                                                                                                                                     |
| `blockedReason`                                     | Why the cell stopped (a `?videoCamera=` no server has), or `null`.                                                                                                                                                                                                                                                                                                         |
| `samples`, `frames`, `stalls`, `poses`, `responses` | Below.                                                                                                                                                                                                                                                                                                                                                                     |

### Clocks [#clocks]

Every time in the file is on the page's `performance.now()` clock unless this table says otherwise (the file's own `clocks` field says the same):

| Field                                                                                                                                | Clock                                                                                                                                                 |
| ------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| `startedMs`, `stoppedMs`, `downloadedMs`, `samples[].t`, `responses[].t`, `responses[].trialStartMs`, `events[].tMs`, `poses.timeMs` | `performance.now()` milliseconds.                                                                                                                     |
| `frames.bundles[].presentMs`, `stalls.startMs`                                                                                       | The display time of the drawn frame: `performance.now()` milliseconds, and the XRFrame time inside an immersive session.                              |
| `frames.bundles[].captureUs`                                                                                                         | The server's capture clock in microseconds.                                                                                                           |
| `samples[].servers[].bundles[].sendDelayUs`                                                                                          | Microseconds on the server's monotonic clock, measured by the server: capture to the first header byte entering the stream. Needs no clock offset.    |
| `clockOffsetUs`                                                                                                                      | Server clock minus the page clock, in microseconds (section 14). `captureUs - clockOffsetUs` is `performance.now()` microseconds, **not** epoch time. |

### `samples` (1 Hz) [#samples-1-hz]

Each sample has `t` (epoch ms) and `servers`, one entry per server:

| Field                               | Meaning                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| ----------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `entryId`, `serverId`, `connection` | The client's id for the server, the server's id, and `connecting`, `connected`, `error` or `disconnected`.                                                                                                                                                                                                                                                                                                                                                              |
| `clockOffsetUs`, `rttUs`            | Server clock minus client clock, and the smallest round-trip time in the clock-sync window, both in microseconds. `null` before clock sync.                                                                                                                                                                                                                                                                                                                             |
| `latency`                           | Latency stages (below).                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| `latencyNote`                       | Why the latency stages are incomplete, or `null`.                                                                                                                                                                                                                                                                                                                                                                                                                       |
| `bundles[]`                         | Per camera bundle: `bundleId`, `fps` (frame sets per second over 2 s), `dropped` (all frame sets lost this session), `droppedByReason` (non-zero reasons only), `decodePath` (`path/reason` for `colour` and `depth`, for example `webcodecs/probe-exact` or `wasm/probe-inexact`). `sendDelayUs`: `{ median, last }` in microseconds, the median over the last 1 s and the newest value, or `null` when the server does not offer `send-delay` or has not measured it. |

`latency` has five stages, each `{ p50Ms, p95Ms, count }` over the probe's last 512 frame sets, or `null` with no samples yet:

| Stage              | From to                                                                                |
| ------------------ | -------------------------------------------------------------------------------------- |
| `captureToArrival` | Capture on the server to the last network byte here (server plus network).             |
| `decode`           | Decoder input to decoder output.                                                       |
| `pairWait`         | Decoded until the colour and depth frames were paired.                                 |
| `present`          | Draw to the animation frame after it (an upper bound for the hand-off to the display). |
| `total`            | Capture to present, including the added delay.                                         |

For `captureToArrival`, `decode` and `pairWait` the value is the slower of the colour and depth channels. The capture time is moved onto the client clock with the clock offset, so `captureToArrival` and `total` carry an error of up to half the RTT. The stages are described in [Latency](/docs/client/developer/latency).

### `frames` [#frames]

One ring per bundle (up to 216000 rows each, 2 hours at 30 sets/s, so a busy bundle cannot push out another). `frames.bundles[]` has `id` (`serverId/bundleId`), `overwritten` (rows lost to that bundle's ring), and the parallel arrays `frameSetNumber`, `captureUs` (below 2^53, so exact) and `presentMs` (when the first drawn frame showed it), oldest first. A row is added when the renderer draws a new frame set, so it also works inside a headset session. `frameSetNumber` is `null` if the pair was not seen (it matches on capture time).

### `stalls` [#stalls]

A stall is a gap between two presented frame sets of one bundle above 2 frame intervals. Parallel arrays `bundle` (an index into `frames.bundles`), `startMs` (when the last frame set before the gap was shown) and `durationMs`. A stall is written when the next frame set arrives; a gap still running at download is in `open` (same fields, `durationMs` up to the download). `intervalMs` is each bundle's running average frame interval (the gap the 2x rule uses; 0 before two frames).

### `poses` [#poses]

The head pose in a headset session, otherwise the orbit camera, sampled at 30 Hz on a due-time schedule, so a 60 or 72 Hz loop still gives 30 samples per second (up to 108000 rows, 1 hour). Parallel arrays `timeMs`, `source` (`1` head pose, `0` orbit camera), and the flat arrays `position` (x, y, z in metres per row) and `orientation` (quaternion x, y, z, w per row).

### `responses` [#responses]

One row per answer:

| Field                               | Meaning                                                                                                             |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| `t`, `seq`                          | Time (`performance.now()` ms) and sequence number.                                                                  |
| `cell`, `clip`, `block`, `practice` | As in the top level (`clip`, `block` may be `null`).                                                                |
| `kind`, `value`                     | `nearer` (`A` or `B`), `marker` (1 to 5), `rating` (1 to 5) or `ssq` (0 to 3).                                      |
| `question`                          | The question key for `rating` or the item key for `ssq`, else `null`.                                               |
| `trialStartMs`, `rtMs`              | The `trial-start` time and `t - trialStartMs`. An answer before the trial started is refused, so neither is `null`. |

The client sees one `trial-start` per page. When the server switches replay clips inside the page, the analysis assigns each answer to its clip and counts `rtMs` from that clip's first shown frame (see [Running a session](#running-a-session)). The correct answer is not in the log; join it from your clip table by clip id.

## Log schema changes [#log-schema-changes]

* **v3.** New: kind `ssq` (`value` 0 to 3, `question` the item key; allowed without `trial-start`, `trialStartMs` is the page start). The rating selection clears after Submit.
* **v2.** New: `pid`, `block`, `practice`, `tasks`, `questions` (top level), the `trial-start` event, and `question`, `block`, `practice`, `trialStartMs`, `rtMs` on each response. Changed: `kind` can be `marker`; `question` (the rating text) is replaced by `questions` (keys), and `?q=` takes keys, not free text.
* **v1.** First version.

## Running a session [#running-a-session]

Two scripts in `client/scripts/study/` (Node 22, no install):

1. **Plan.** `node plan.mjs --pid P07 --n 7 --base https://<server-hostname>.local:8443/ --delays delays.json --screen-cm 69` prints the pages of participant 7 as a checklist. The displays come in blocks, ordered by participant (all 6 orders of the 3 displays). Inside a block the two representations alternate, and the starting one flips every 6 participants, so 12 participants cover every combination. Each block is an SSQ page, the two cells and another SSQ page, with a 2 min break after the headset block. `delays.json` maps a cell to its added delay, for example `{ "video-monitor": 40 }`. A cell it leaves out gets 0 ms and is named at the top.
2. **Run.** On the server machine, start the experimenter page: `node experimenter.mjs --pid P07 --n 7 --base https://<server-hostname>.local:8443/ --clips clips.json --delays delays.json`, then open `http://127.0.0.1:8090/`. It shows the same pages as the plan, one step at a time, with a timer for the session and the step.

   * **Clips.** `clips.json` lists the server's clip ids: `{ "practice": ["p1"], "spatial": ["m1", "m2"], "rating": ["r1", "r2"] }`. Each cell gets the practice clips (first cell of a display block only), then the spatial clips, then the rating clips, shuffled per participant and cell; the same participant always gets the same order. **Start first clip** and **Next clip** (key `N`) tell the server to switch through its clip endpoint (`127.0.0.1:8099`, `--admin` to change it); the participant page stays open. A refused switch shows the server's answer and does not move on.
   * **Steps.** **Next step** (key `S`) moves to the next page. Open the participant page from the link, or point the study PC's browser at `http://<listen>/go`, which always redirects to the current page (start with `--listen <LAN address>:8090` for that).
   * **Log.** Every step, clip switch (with the server's `clipSeq`), refused switch and note goes to `/mnt/data8/orbbec/paper/sessions/<pid>/experimenter.jsonl` (`--out` to change it). Restarting with the same `--pid` resumes at the logged step and clip.

   Press **Download session log** at the end of each participant page.
3. **Collect.** `node collect.mjs --logs <folder of logs> --server-log <server frame log> --out <folder>` writes:

   * `sessions.csv`: one row per page, with its duration, response count, frames shown, capture-to-present p50 and p95 (median over the 1 Hz samples), stalls, drops and why it stopped.
   * `responses.csv`: one row per answer. With `--server-log`, the clip comes from the server's `clipId` for the frame shown at the time of the answer, and `rtMs` counts from that clip's first frame on this screen (`rtFrom` `server-clip`). Without it, `rtMs` comes from the page (`rtFrom` `page`).
   * `ssq.csv`: the SSQ scores per page (nausea, oculomotor, disorientation and total, with the Kennedy weights).

   The join matches each frame's bundle and capture time to the server frame log, as in [Latency](/docs/client/developer/latency).
4. **Dry run.** Before a study day, `node dry-run.mjs --server https://127.0.0.1:4443/orbbec --cert-hash-file <gateway-cert.sha256> --clips clips.json --server-log <frames.jsonl>` plays a whole session on a replay server in headless Chrome for Testing, with no participant. It fills each SSQ page, switches through every clip and answers, then checks that every answer was assigned to the clip on screen. It writes the logs, the tables and `report.json` under `/mnt/data8/orbbec/paper/dry-run/`. It uses port 5173. Headless Chrome has no headset or 3D display, so those cells must refuse, and the report says so.

## The latency probe [#the-latency-probe]

The probe runs in the client only. The protocol has no feature to negotiate for it. What it needs from the server is clock sync (section 14 of the wire format), which every server runs. If a connected server gives no clock offset, `clockOffsetUs` is `null`, the stages that start at the server's capture (`captureToArrival`, `total`) stay `null`, and the file says so in `notes`.

## HMD cells on PC VR [#hmd-cells-on-pc-vr]

The headset cells run as PC VR: a Quest 3 over Meta Quest Link or Air Link, and Chrome with WebXR on the Windows study PC. All six cells then share one PC and its D3D11 decoder. **We have not tried this on our hardware yet.**

1. In the Meta Quest Link app, open Settings, General, and set Link as the active OpenXR runtime.
2. Connect Link or Air Link **before** you start Chrome.
3. In `chrome://flags`, set the WebXR runtime to Default (or OpenXR).
4. Open the client with `display=hmd`, for example `https://<server-hostname>.local:8443/?study=1&rep=cloud&display=hmd`.

Chrome reports the controllers as `oculus-touch`.

A second PC on the LAN needs no flag; if it cannot connect, see [Remote viewers on the LAN](/docs/getting-started/install-package#remote-viewers-on-the-lan).

### Dry run without a headset [#dry-run-without-a-headset]

The XRMimic OpenXR runtime (github.com/rdeioris/XRMimic) lets you run a headset cell on a desktop.

1. Install XRMimic and make it the active OpenXR runtime.
2. Pick its Quest 3 preset.
3. Start Chrome.
4. Open the cell with `display=hmd` and press **Enter VR**.

The headset view appears in a desktop window. This checks the page and the log, not how the cell looks or feels in a real headset.

## Not built yet [#not-built-yet]

* The video, framing and orbit limit are tested in software (a test subject's image position agrees within 2 % between the cloud and the video in every cell) but **not yet tried on hardware**: the HMD cells (a headset over PC VR), the 3D display, and a second PC on the LAN. The screen-size assumption matters until a monitor is measured.
* Questions inside the headset.
