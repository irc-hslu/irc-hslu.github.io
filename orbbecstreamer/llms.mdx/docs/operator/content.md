# Operator Console (https://irc-hslu.github.io/orbbecstreamer/docs/operator)















The **Operator Console** is a status page for one OrbbecStreamer server. It
shows the cameras, readiness, streaming and calibration state, and a
[live preview](#watch-the-live-preview). With the
[operator role](#the-operator-role) it also changes the
[sensor settings and stream profile](#change-sensor-settings-and-the-stream-profile)
and calibrates the [depth range](#calibrate-the-depth-range) and the
[camera poses](#calibrate-the-camera-poses). It finds the server by itself.
Everything else is in the client's
[setup workspace](/docs/client/setup-workspace) or the server's
[camera calibration](/docs/server/camera-calibration).

## Open the console [#open-the-console]

You need the [installed release package](/docs/getting-started/install-package)
with the `orbbec-streamer` and `orbbec-streamer-web` services running and a
camera connected. The cameras stay closed until you open them (see
[Cameras closed](#cameras-closed)).

1. On the server PC, check both services:

   ```bash
   systemctl status orbbec-streamer orbbec-streamer-web
   ```

2. In Chrome or Edge **on the same PC**, open [http://127.0.0.1:8080/operator](http://127.0.0.1:8080/operator)
   (`http://localhost:8080/operator` works too).

The console opens on the server PC only. Other computers get `404` at
`https://<server-hostname>.local:8443/operator`, even with
[LAN viewers](/docs/getting-started/install-package#remote-viewers-on-the-lan)
on.

## The operator role [#the-operator-role]

The server gives each session one role when it opens.

| Role     | What the console can do                                                                                |
| -------- | ------------------------------------------------------------------------------------------------------ |
| Operator | Everything: change sensor settings and the stream profile, calibrate, take over the setup lock.        |
| Viewer   | Watch status and the preview. No setup lock, no calibration; sensor and profile screens are read-only. |

A session is an operator only when all of these hold:

* the console is open on the server PC (loopback connection);
* the page's address is one of `serving.console_origins` in
  `/etc/orbbec-streamer/live.yaml`. The package lists
  `http://127.0.0.1:8080` and `http://localhost:8080`.

Otherwise it opens as a viewer: a banner **Opened as viewer** (with
**Dismiss**) and the chip **Viewer: sensors and profiles read-only**. The
banner says why:

| Banner text (start)                                                                                             | Cause                                                                                                                                          |
| --------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| Operator access is granted only to a browser on the server machine. This page was opened from another computer. | The page's address isn't a loopback address.                                                                                                   |
| The server did not grant operator access to this page. It grants it only to its own console address             | The address isn't a console origin (proxy, tunnel or another port). Open `http://127.0.0.1:8080/operator` or `http://localhost:8080/operator`. |
| This server is older than the console (protocol 1.0; the console needs 1.1 for operator access).                | Update the server, then reload the page.                                                                                                       |
| Operator access was not granted after reconnecting.                                                             | An operator session came back as a viewer. Open the console again on the server PC.                                                            |

> **Port forwarding defeats the role check.** The server checks the source
> address and the page's origin. A proxy or an `ssh -L` tunnel on the server
> PC looks like loopback. If you forward ports to the server PC, don't rely
> on the role to keep remote users out.

If `serving.console_origins` is missing or empty, no session gets the role
and the server logs `serving.console_origins is empty: no session can be
granted the operator role`. For the terminal console, see
[Terminal console](/docs/operator/terminal-console).

## Expected result [#expected-result]

The console connects by itself; you enter no address or certificate. While
it connects, the page reads **Connecting to the server**. Then the top bar
shows these chips:

| Chip                                                                                   | Meaning                                                                         |
| -------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| **Settings and depth range · v… · protocol …**                                         | What this console may change. Hover for the reason.                             |
| **Viewer: sensors and profiles read-only**                                             | This session has no operator role. See [The operator role](#the-operator-role). |
| **Connected**                                                                          | The session to the server is open.                                              |
| **Setup lock: free**                                                                   | Nobody is changing the server's setup right now.                                |
| **Ready** or **Needs setup**                                                           | Whether the server has the calibration it needs.                                |
| **Streaming**, **Streaming: starting**, **Streaming: stopped** or **Paused for setup** | The server's capture and encode state.                                          |

The tab title names the worst state, for example `Needs setup — OrbbecStreamer`.
Rows that read **Not reported** or **Not measured** are values the server
doesn't send yet; each names the protocol change it waits for.

## What each panel shows [#what-each-panel-shows]

The left navigation also lists **Colour sensor**, **Depth sensor** and
**Stream profile**; see
[Change sensor settings and the stream profile](#change-sensor-settings-and-the-stream-profile).

* **Overview** lists Cameras, Sync, Streaming, Calibration, Placement,
  Network, License and Setup tasks, the worst first, and a **Depth
  calibration plot** row. A banner says where to fix a server that needs
  setup.
* **Cameras & sync** lists every camera with its connection (Connected or
  Disconnected) and health (OK, Degraded or Error). Open a row for its depth
  intrinsics. **Refresh** asks the server for its state again.
* **Network** (operator role only) shows the network estimates for every
  session. See [Network sensing](/docs/guides/network).
* **License** shows the server ID, with **Copy server id**.
* **Setup checklist** walks through the [setup steps](#the-setup-checklist).
  It opens by itself while the server needs setup.

**Theme** in the top bar: System (default), Dark or Light.

## Calibrate the depth range [#calibrate-the-depth-range]

The **Depth range calibration** screen (**Depth calibration
plot** under **Calibration** in the left navigation, or **Open depth range**
on the setup checklist) runs the
depth-range calibration: the server samples the depth it sees and fits the
depth-to-video-code mapping to it. See
[Calibration](/docs/guides/calibration) for what it does and what the
server needs first.

The Overview row shows the committed range, for example `Open the plot ·
committed range 500 to 4000 mm, revision 2`. The histogram exists only during
and right after a run; with no run the screen says `No plot to show.`

1. Select **Take setup lock**. The line reads `You hold the setup lock.`
   If another session holds it, you can only watch.

2. Select **Start depth-range calibration**, and have one person walk
   through the whole capture volume, near and far. A run takes up to about
   a minute (`setup.maximum_duration_seconds: 60`). The screen shows
   **Elapsed**, **Valid samples**, **Observed range**, **Reconstruction
   error** and a histogram of the depth codes.

3. When the run is solved, the card reads **Result ready** with **Not in
   force until committed**. Check **Valid samples** and **Reconstruction
   error**, then select **Commit result**.

   <img alt="The Depth range screen with a solved run: Result ready, solved; awaiting commit, Not in force until committed, the observed range and reconstruction error, the Commit result button, and the depth-code histogram" src="__img0" />

   *Captured against the client's mock server, so the server name and figures are made up.*

4. After **Waiting for the server to confirm**, the card reads
   **Committed · revision N** and **Previous revision: M**. The new range
   applies to every client.

5. Select **Leave setup**.

**Cancel run** stops a run. Nothing is committed without your click, and
losing the lock or the connection ends the run with nothing changed:

| Message                                                             | Meaning                                                                                                   |
| ------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| **Setup lock lost. The run ended and nothing was changed.**         | Your lease ended, for example because the console couldn't renew it. Take the lock again and start again. |
| **Connection lost. The run ended and nothing was changed.**         | The session to the server closed.                                                                         |
| **No foreground depth arriving. Is someone in the capture volume?** | The run sees no person. Step into view of every camera.                                                   |
| **Server did not confirm. Refresh, or run again.**                  | The commit wasn't confirmed in time. Select **Refresh** to see whether it came into force.                |
| **This will fail the same way again. Run the calibration again.**   | The server refused the commit for a reason a retry won't fix. Select **Run again**.                       |
| **Commit again, or cancel.**                                        | The server couldn't save the result. Try the commit again.                                                |

## Calibrate the camera poses [#calibrate-the-camera-poses]

The **Camera pose** screen (under **Calibration**, at
`/operator/calibration/pose`) calibrates the camera poses: you move a printed
ChArUco board through the cameras' views and the server computes where each
camera is. The setup checklist's **Calibration** step shows the same screen
while the pose isn't valid. With one camera you don't need it: the server
writes its identity pose at the first start.

It needs the [operator role](#the-operator-role). With it you can calibrate a
missing pose although the package sets `calibration.autocalibrate: false`.

Before you start, print the board the screen describes and fix it to
something rigid and flat. The default is `ChArUco board: 4 × 6 squares,
105 mm squares, 79 mm markers, dictionary DICT_4X4_50.` (see
[Calibration board](/docs/getting-started/install-package#calibration-board)).
The screen draws it and offers **Download board (SVG, print at 100 %)**; print
at 100 % and check that one square measures 105 mm. One person moves the
board. To print it from the server, see
[Camera pose calibration](/docs/server/camera-calibration).

To change the board while the server runs, edit `calibration.board` in
`live.yaml` and run `sudo systemctl reload orbbec-streamer`, or use the
**Board** screen (below). The committed pose stays valid and a run already
going keeps its board. See
[Reload the board without a restart](/docs/server/camera-calibration#reload-the-board-without-a-restart).

1. Select **Take setup lock**.

2. Read the board line and `The run times out after 2:00.` On a **Ready**
   rig the screen warns: `Recalibrating pauses streaming for every viewer
   until you commit or cancel. The current poses stay in force until then.`

   <img alt="The Camera pose screen before a run: the board description and diagram, the time limit, the pause warning and Start camera-pose calibration" src="__img1" />

3. Select **Start camera-pose calibration**. While the run lasts, the
   colour, depth and stream-profile controls are refused.

4. Move the board as the screen asks: flat and still at each spot, covering
   every highlighted region of every camera, and shown to two cameras at once
   where they overlap.

   * Each camera's tile shows its live colour image with the detected board
     drawn on it, a **Board** line (`Board seen (38 corners)` or `Board not
     seen`), the detection rate (`Detection 15 Hz`), a grid of regions
     (dashed while one still needs views), **Last view** (**Accepted**, or
     **Not accepted:** and the reason), **Accepted views** and **Error**.
   * On the right: **Accepted views** for the rig, **Time left**, the stages
     **Collecting**, **Solving** and **Result**, and **Camera links**
     (which cameras saw the board together).
   * One instruction says what to do next, for example `Show the board to
     Camera 2.`

   The server keeps a view once the board has been still for about 0.3 s.
   Before the next view, move the board at least 2 cm or turn it at least
   3°, and vary distance, tilt (15° to 45° works well) and place in the
   image: repeated poses don't count. See
   [Run a calibration](/docs/server/camera-calibration#run-a-calibration) for
   the rules and the log messages when no view is kept.

   <img alt="The Camera pose screen during a run: a tile per camera with its coverage grid, the accepted views, time left, the Collecting stage, the camera links and the next instruction" src="__img2" />

5. There is no button to end collecting. Once enough views are in, the stage
   moves to **Solving** and the server tries a solve after each new accepted
   view: keep showing the board at new spots. A successful solve shows
   **Proposed camera pose** with **Not in force until committed** and the
   last error per camera.

   <img alt="The Camera pose screen with a proposed pose: Not in force until committed, the last view error per camera, Commit camera pose and Discard proposal" src="__img3" />

   *Captured against the client's mock server, so the cameras and figures are made up.*

6. Select **Commit camera pose**. The screen reads **Camera pose committed
   (revision N)** and `The new poses are in force.` The server's state
   changes from **Needs setup** to **Ready**.

7. Select **Leave setup**.

The **Quality** section shows the last solve, the last run and the
**Committed poses**: **Reprojection error**, **Depth residual**,
**Observations**, **Per camera** and **Per camera pair** tables, and
**Advisories from the server** with what to do. A figure over its target is
marked **Above target**. **Calibration report** (operator role) fetches the
full report, with **Copy JSON**. The same figures are in
`journalctl -u orbbec-streamer` and
`/var/lib/orbbec-streamer/calibration/camera-pose.report.json`; see
[Calibration](/docs/guides/calibration). Let the cameras stream for about
40 minutes before you calibrate.

A view counts only if its own error is at most the limit the screen shows
(`1.00 px` by default). Spread the views over every region and both
distances: views from one spot can give a low error and still a wrong pose
elsewhere.

Nothing is committed without your click. **Cancel run** ends a run (with 10
or more views it asks `Cancel and discard <N> collected views? Nothing is
committed.`). **Discard proposal** throws a proposed pose away. The previous
pose stays in force either way.

| Message                                                                                        | Meaning                                                                                                                                              |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Not accepted:** `Show the whole board.` and similar                                          | The view didn't count. Follow the instruction: show the whole board, hold it flat and still, tilt it, show it to two cameras, or move to a new spot. |
| **The run timed out**                                                                          | No solution within the time limit. Select **Start again** and cover the regions the message names.                                                   |
| **Calibration failed** with `Not enough views from <cameras>: start again and cover its view.` | The solve failed for those cameras. Select **Start again**.                                                                                          |
| **The run ended** with `The setup lock is no longer yours.`                                    | Your lease ended or another session took the lock over. Nothing was committed.                                                                       |
| `Capture stopped. Start capture, then start again.`                                            | The cameras closed during the run. Nothing was committed.                                                                                            |
| `This server needs an operator to start camera-pose calibration. …`                            | No operator role and `calibration.autocalibrate` is `false`. Open the console on the server PC, or calibrate on the server.                          |
| `Live images before setup completes are sent to operator sessions only. …`                     | A viewer session sees no live images. Use the counts and the coverage grid.                                                                          |

### Pose drift and Auto-calibrate (no board) [#pose-drift-and-auto-calibrate-no-board]

The **Camera pose** screen also watches whether the cameras have moved.
Both features were tested in simulation only, not yet on the real rig.

* **Camera pose drift** reads `Camera poses look stable`, `Camera pose may
  have moved: <cameras>. Recalibrate camera pose.`, or why it can't watch
  (`Drift monitor warming up (cameras need about 40 min after start)`). It
  alerts at 5 mm or 0.3° (provisional) and only warns. A viewer sees only
  `Camera pose may have drifted`.
* **Auto-calibrate (no board)** refits the poses from the room, with people
  masked out. Keep the room clear and still, take the setup lock and select
  it. It needs a valid pose, person segmentation and warm cameras, and says
  why when it can't start. It ends with `Solved. Not in force until
  committed.`; cancel commits nothing.

## Set the calibration board [#set-the-calibration-board]

The **Board** screen (under **Calibration**, at
`/operator/calibration/board`) shows the board the server expects: **Type**, **Squares**, **Square size**, **Marker size**,
**Dictionary**, **Top-left square**, **Marker ids**, **Revision** and
**Source** (`Server configuration` or `Set from the console`). Change it
only to match the board you printed.

It needs the [operator role](#the-operator-role) and the setup lock. A
viewer sees `Viewer session: open the console on the server machine to
change the board.`

1. Select **Take setup lock**.
2. Select **Edit board** and enter the printed board's values. The preview
   shows the board as entered, with `Preview of the values above. Not
   applied yet.`
3. Select **Apply board**. The screen reads **Board applied**, and the
   board's revision goes up by one. The committed camera pose stays valid.

During a camera-pose run, `Board changes apply after the current run`.
**Reset to config board** (only for a board set from the console) returns to
the board in `live.yaml`, or the default. If the server refuses, **Board not
applied** gives the reason. See
[Set the board from the console](/docs/server/camera-calibration#set-the-board-from-the-console).

## Measure the floor [#measure-the-floor]

The **Floor** screen (under **Calibration**, at
`/operator/calibration/floor`) measures the floor from the running cameras'
depth, so the scene stands level. The setup checklist has it as an optional
step (**Skip: no floor levelling**). It needs a valid camera pose, the
operator role and the setup lock. Without a pose it reads `Calibrate camera
pose first` with **Open camera pose**. The cameras must see open floor: on
the lab rig, cameras at desk height looking at a wall were refused with
`normal-outside-gravity-gate` (flattest plane 94.4 degrees from up).

1. Keep the floor in view and clear of people and objects. Select **Take
   setup lock**, then **Measure floor**.
2. The screen shows the elapsed time, the frame sets used and the candidate
   plane's **Residual** and **Inlier share**. At `Solved. Not in force until
   committed.`, select **Commit floor**. The state line reads `Floor:
   measured · revision N`.
3. To level the scene, select **Level to floor**. It opens a placement draft
   (`Floor tilt X°, Y m below the anchor`); nothing is levelled yet. Select
   **Commit placement (expected revision N)**, or **Discard draft**.

**Cancel run** keeps the previous floor. A new camera-pose commit makes the
floor stale: `Floor: measured against older camera poses · revision N.
Measure again.` A failed run shows **The floor measurement failed** with the
server's message, for example `No flat floor was found. Clear the floor area
of people and objects, then measure again.` The client has the same
measurement; see [Calibrate the floor](/docs/client/calibrate-floor).

## Take over the setup lock [#take-over-the-setup-lock]

Only one session holds the setup lock, and it blocks everyone else's
changes. While another session holds it, the settings screens show `Ada
holds the setup lock. Settings are read-only until they leave setup or the
lock expires`. An operator can select **Take over** in the banner (on the
Depth range screen, next to the lock line). The dialog **Take over the
setup lock?** says:

* `<name> holds the setup lock. Taking it over ends their lease now, as if it had expired.`
* if a calibration run is going, that the run is abandoned and nothing is
  committed;
* `Your new lease lasts at most 30 minutes.`

Select **Take over** to confirm. A viewer has no button: `Only the operator
console on the server machine can take the lock over. Ask <name> to leave
setup, or wait until it expires.`

## Change sensor settings and the stream profile [#change-sensor-settings-and-the-stream-profile]

Three more screens are for [operator sessions](#the-operator-role). A viewer
sees `Colour settings are visible to operators only. Open the console on the
server machine.` (likewise for depth and profiles).

| Screen             | Address             | What you can change                                                                                     |
| ------------------ | ------------------- | ------------------------------------------------------------------------------------------------------- |
| **Colour sensor**  | `/operator/colour`  | Exposure, gain, white balance, brightness and power line frequency, each as far as the camera offers it |
| **Depth sensor**   | `/operator/depth`   | Noise removal, exposure and gain, each as far as the camera offers it                                   |
| **Stream profile** | `/operator/profile` | Which stream profile the server runs: depth mode, colour size and frame rate                            |

Changes need the operator role and the setup lock (`Take the setup lock to
change settings.`). Select **Take setup lock**, and **Leave setup** when
done. If another session holds the lock, see
[Take over the setup lock](#take-over-the-setup-lock).

**Colour sensor** and **Depth sensor**

* The tabs **All cameras** and one per camera choose which cameras a change
  reaches. A dot on a tab means the values differ.
* Switches and lists apply at once; sliders when you let go. **Applied:**
  shows the value the camera really took, which can differ from your request.
* **Restore defaults** resets the screen's settings.
* The server keeps the settings per camera and restores them after a restart.
* Some settings restart capture of the whole rig for a few seconds
  (`Applying this restarts capture of the whole rig for a few seconds.`).
  Settings stay locked until the cameras stream again.
* Settings are locked while a calibration runs. Commit or cancel the run
  first.
* `Not shown: …` lists settings this console doesn't offer; they keep their
  values.
* The depth mode is set on **Stream profile**. The Depth sensor screen shows
  `Alignment: colour aligned to depth (fixed: the protocol requires equal
  colour and depth tiles, §6).`

**Stream profile**

1. Choose a profile in **Stream profiles**. Each row shows its frame rate
   and sizes. A profile the cameras can't run is listed with the reason.
2. Select **Apply profile**. A dialog titled `Apply <profile>?` says
   `Streams pause for a few seconds (encoder restart).` and may list more
   consequences.
3. Select **Apply and restart streams**, or **Keep current profile**.

The top card shows the active profile and the switching state. A switch over
30 seconds shows `Switching for over 30 s. Check the Cameras panel; the card
follows the profile the server reports.` A failed profile leaves the previous
one active.

While the cameras are closed (see [Cameras closed](#cameras-closed)), these
screens show their state instead of controls.

## Watch the live preview [#watch-the-live-preview]

**Preview** in the left navigation (`/operator/preview`) shows the server's
live video. It only watches and uses its own video connection, so the
console works without it.

* **Cloud**, **Colour tiles** and **Depth tiles** switch the view.
* The camera chips hide or show a camera. A hidden camera, or a preview you
  leave, keeps its stream for 15 seconds, then closes it. Hiding the browser
  tab pauses the preview (**Paused while this tab is hidden**) and ends that
  wait at once. Hidden cameras stay hidden until you reload the page.
* The table shows each camera's stream statistics once a second. The line
  under it shows the capture-to-screen latency, `End-to-end N ms (p95 N ms)`
  (`End-to-end: measuring…` at first).

<img alt="Live preview in Colour tiles view: two camera tiles, and a table with frame sets per second, decode latency, dropped frame sets and the decoder for each camera" src="__img4" />

<img alt="Live preview in Cloud view: the two cameras' points drawn in 3D, with Pause drawing, Frame all and Reset view" src="__img5" />

*The pictures are a synthetic test pattern, not a camera.*

The preview needs a streaming server; otherwise it reads, for example, **No
preview while streaming is off**. A tile without a picture reads **Waiting
for first frame**.

* **Before the camera poses are committed**, an operator session still gets a
  preview: **Uncalibrated preview · foreground only · each camera is drawn
  in its own frame, so clouds do not line up yet**. Until the first-run
  segmentation engine is ready it adds **Whole scene may be shown until the
  foreground engine is ready.** Viewers and the client wait for the
  committed pose.
* **Browser support:** WebGPU and an HEVC decoder, as in the client (see
  [Check your browser](/docs/client/browser-requirements)). If WebGPU can't
  draw, the preview uses WebGL2 with an amber notice and a **What to do**
  link; see
  [When WebGPU can't draw](/docs/client/browser-requirements#when-webgpu-cant-draw).
  WebGL2 blends overlapping cameras and turns blending off where it can't
  work well; see
  [When blending turns itself off](/docs/client/viewer#when-blending-turns-itself-off).

## The setup checklist [#the-setup-checklist]

The **Setup checklist** has six steps, one per part of the setup:

| Step            | What it checks                                                                                                     |
| --------------- | ------------------------------------------------------------------------------------------------------------------ |
| **Cameras**     | Every camera is connected on a good link and captures in sync.                                                     |
| **Sensors**     | Review the colour and depth sensor settings. The defaults are already applied.                                     |
| **Profiles**    | Review the stream profile: depth mode, colour size and frame rate.                                                 |
| **Calibration** | Camera poses, so the clouds line up. The depth range is optional.                                                  |
| **Floor**       | Optional: measure the floor plane; see [Measure the floor](#measure-the-floor). Shown when the server supports it. |
| **Live**        | Streams are available.                                                                                             |

The checklist sets nothing itself, apart from the camera-pose screen in the
**Calibration** step. Change settings on the screens above.

## Cameras closed [#cameras-closed]

After it starts, the server's cameras stay closed until a client opens them
(see [Install the release package](/docs/getting-started/install-package#wait-for-the-first-start)).
The server's card in the [client](/docs/client/server-card) has the same
button.

* **Start cameras** is on **Overview**, **Cameras & sync** and the
  checklist's **Cameras** step while the cameras are closed or failed. Any
  session may select it, without the setup lock unless another session
  holds the lock. It reads **Starting cameras…** for up to a minute.
* **Stop cameras** is on **Overview** while the cameras run. It needs the
  [operator role](#the-operator-role) and the setup lock, and asks **Stop the
  cameras?** first: streaming and any calibration stop for every session.

While they are closed, the console shows status and the Cameras panel has no
rows:

| Text                                                                                         | Meaning                                        |
| -------------------------------------------------------------------------------------------- | ---------------------------------------------- |
| `Cameras are closed. Start the cameras to see them here.`                                    | The cameras are off. Select **Start cameras**. |
| `Opening cameras. They appear here when the server has them open.`                           | Opening; up to a minute.                       |
| `Camera start failed: <reason>. Check the cameras and cables, then start the cameras again.` | The open failed. No automatic retry.           |

The sensor and profile screens show the same text, and no calibration can
start until the cameras run.

## Connect by address instead [#connect-by-address-instead]

If the page's server offers no discovery, the console shows **This server
does not offer discovery. Enter its address.** and the **Connect to a
server** form:

1. In **Server address**, enter the gateway's address, for example
   `https://127.0.0.1:4443/orbbec`.
2. In **Certificate hash (SHA-256)**, paste the hash (hex, colon-separated hex
   or Base64). From `openssl x509 -fingerprint -sha256`, paste only the part
   after `=`. With the package, run
   `sudo /usr/lib/orbbec-streamer/tls/orbbec-tls status` and use the
   `sha256Hex` of the `webtransport` entry whose `role` is `current`. The
   `ca.sha256` value doesn't work here.
3. Select **Connect**.

The console remembers the server. **Change server** in the top bar switches;
**Find the server automatically** returns to discovery. A typed hash doesn't
follow certificate rotation (about every 6 days): enter the new hash, or use
discovery.

## Troubleshooting [#troubleshooting]

| Symptom                                                     | Cause and fix                                                                                                                                                                                                                                                                                                                        |
| ----------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| The page doesn't load at all                                | The web service isn't running. Run `sudo systemctl status orbbec-streamer-web` and `journalctl -u orbbec-streamer-web`.                                                                                                                                                                                                              |
| **Connecting to the server** for more than 10 seconds       | The gateway isn't up. Check `journalctl -u orbbec-streamer -f`. The console keeps retrying by itself.                                                                                                                                                                                                                                |
| **Can't reach the OrbbecStreamer server**                   | The server probably isn't running. Run `sudo systemctl start orbbec-streamer` (or use the [terminal console](/docs/operator/terminal-console)) and connect a camera. The console only shows commands (**Copy**). It retries by itself; **Retry now** tries at once. If the server is running, check `journalctl -u orbbec-streamer`. |
| **Connection lost** with **Retrying in … s**                | The server restarted. Wait; shown values date from the **Values as of** chip.                                                                                                                                                                                                                                                        |
| **Connection lost** and **It is not retried automatically** | The address or certificate hash is wrong. Fix it with **Change server**, then select **Retry now**.                                                                                                                                                                                                                                  |
| **This console does not match the server**                  | The page is from another version than the server. Select **Reload**.                                                                                                                                                                                                                                                                 |
| **The server closed the session**                           | A bug. Select **Copy details**, then **Reload**; report the text if it repeats.                                                                                                                                                                                                                                                      |
| **No cameras reported**                                     | The server sees no camera. Check the USB 3 cable and `journalctl -u orbbec-streamer`, then select **Refresh**.                                                                                                                                                                                                                       |
| **Opened as viewer** on the server PC                       | The address isn't a console origin, or `serving.console_origins` is missing from your `live.yaml`. See [The operator role](#the-operator-role).                                                                                                                                                                                      |
| Sensor and profile screens read `Cameras are closed. …`     | Select **Start cameras** on **Overview** or the server's card in the [client](/docs/client/server-card).                                                                                                                                                                                                                             |
| It doesn't work from another computer                       | Expected: the console is for the server PC only. Other computers can [view the cameras](/docs/getting-started/install-package#remote-viewers-on-the-lan).                                                                                                                                                                            |
