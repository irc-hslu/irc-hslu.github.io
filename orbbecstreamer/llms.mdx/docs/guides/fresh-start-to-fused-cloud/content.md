# From a fresh install to a fused point cloud (https://irc-hslu.github.io/orbbecstreamer/docs/guides/fresh-start-to-fused-cloud)

















{/* SKELETON for the core release (operator/design/release-core.md, M7).
    Not for publication until every step is filled and has been followed
    literally on a fresh rig install. Each TODO names the milestone that
    fills it. Quote strings from source at the release tag. */}

This guide takes one rig from a fresh install to a live, fused point cloud
in the browser and in the Operator Console preview. Follow the steps in
order; each one ends with what you should see.

## Before you start [#before-you-start]

{/* TODO M7: supported rig (PC, GPU, driver, cameras, sync cables, ChArUco
    board), from the release's hardware list. */}

<Steps>
  <Step>
    ## Install the package [#install-the-package]

    Follow [Install the release package](/docs/getting-started/install-package)
    through the machine check.

    You should see `preflight: OK` at the end. The first start builds the
    segmentation engine, about 3 minutes, once. The cameras stay closed until
    step 3 (see [Cameras closed](/docs/operator#cameras-closed)).
  </Step>

  <Step>
    ## Open the Operator Console [#open-the-operator-console]

    In Chrome or Edge on the server PC, open `http://127.0.0.1:8080/operator`.
    See [Operator Console](/docs/operator).

    You should see the top bar chips **Connected**, **Setup lock: free** and
    **Ready** or **Needs setup**. If a banner reads **Opened as viewer**, the
    session lacks the [operator role](/docs/operator#the-operator-role); the
    banner names the cause.

        <img alt="Operator Console Overview: Connected, Setup lock: free, Ready and Streaming, 2 of 2 cameras connected with 2 needing attention, sync OK with a max offset of 0.61 ms, camera pose and depth range valid" src="__img0" />

    *Two-camera rig (two Femto Bolts, sync on). Both cameras read **Degraded**, so **Cameras** shows **2 cameras need attention**.*
  </Step>

  <Step>
    ## Check the cameras and their sync [#check-the-cameras-and-their-sync]

    Select **Start cameras** on **Overview** or **Cameras & sync**
    (see [Cameras closed](/docs/operator#cameras-closed)). If they don't start,
    read the reason, check cable and power, and select it again.

    The default config runs one camera. For a rig, set up serial numbers, one
    primary, sync cables and `sync.enabled: true`; see
    [More than one camera](/docs/getting-started/install-package#more-than-one-camera).

    Open **Cameras & sync**. You should see one row per camera, each **Connected**
    with health **OK**; the **Cameras** step of the **Setup checklist** checks the
    same. See [What each panel shows](/docs/operator#what-each-panel-shows).

        <img alt="Cameras & sync with two Femto Bolts: both Connected on USB 3, sync status OK, one Primary and one Secondary, frame-set spread 0.70 ms against a tolerance of 5.00 ms, both Degraded" src="__img1" />

    *Two-camera rig (two Femto Bolts, sync on). Both cameras read **Degraded**. The serial numbers are masked.*

    With sync on, each **Sync status** reads **OK**, one camera is **Primary**,
    the others **Secondary**, and the line above the table shows the frame-set
    spread against the tolerance. In the first minute health can read
    **Degraded** while the cameras sync their clocks; it turns **OK** by itself.

    {/* TODO M4: a secondary's Sync signal reads Not reported until protocol
        change 0029; what to do when a
        camera is out of sync. */}
  </Step>

  <Step>
    ## Apply sensor and profile settings [#apply-sensor-and-profile-settings]

    The defaults are already applied, so this is a review. Take the setup lock,
    look at **Colour sensor**, **Depth sensor** and **Stream profile**, change
    only what your scene needs, then **Leave setup**. See
    [Change sensor settings and the stream profile](/docs/operator#change-sensor-settings-and-the-stream-profile).

    You should see the **Sensors** and **Profiles** steps of the
    [setup checklist](/docs/operator#the-setup-checklist) without errors.

        <img alt="Colour sensor, read-only until you take the setup lock: Auto exposure off, Exposure 120, Gain 20, Auto white balance off, White balance 3700 K" src="__img2" />

        <img alt="Stream profile: the current profile, 640x576 depth, 1280x720 colour, 15 fps, above the profiles you can switch to" src="__img3" />

    *Two-camera rig (two Femto Bolts, sync on).*

    {/* TODO M4: first-run wizard, expected time about 5 minutes; screenshots of
        the sensor and profile screens. */}
  </Step>

  <Step>
    ## Calibrate the depth range [#calibrate-the-depth-range]

    Optional: without it the server uses a linear depth range. Follow
    [Calibrate the depth range](/docs/operator#calibrate-the-depth-range). The
    cameras must be running and the segmentation engine ready; see
    [Calibration](/docs/guides/calibration#before-a-depth-run-from-a-browser).

    You should see the figures update for about a minute, then **Result ready**
    with **Not in force until committed**. Commit it and wait for **Committed ·
    revision N**.

    {/* TODO M2: confirm on the rig with a live scene; real screenshot. */}
  </Step>

  <Step>
    ## Calibrate the camera poses [#calibrate-the-camera-poses]

    With one camera, skip this step: you should see **Pose valid · r1** on the
    server's card. With several cameras the server sends no video until the poses
    are calibrated.

    **Prepare the board.** Print the board the **Camera pose** screen draws (see
    [Calibration board](/docs/getting-started/install-package#calibration-board))
    and fix it to something rigid and flat. One person moves it.

    **Run it.** Start after the cameras have streamed for about 40 minutes:
    earlier poses are flagged `solved-before-warm-up`.

    1. Open **Camera pose** under **Calibration**, select **Take setup lock**,
       then **Start camera-pose calibration**.
    2. Hold the board still at each spot until the tile reads `Board seen (N
       corners)`, then move or tilt it, as the screen's instruction says. Cover
       every highlighted region until **Camera links** joins all cameras.
    3. At **Proposed camera pose**, select **Commit camera pose**, then **Leave
       setup**.

    Details: [Calibrate the camera poses](/docs/operator#calibrate-the-camera-poses).
    A run needs 5 board views (validated on one lab rig: two Femto Bolts, 5
    views, 0.10 px, 7.5 mm between the cameras).

    You should see **Camera pose committed (revision N)** and the top bar change
    from **Needs setup** to **Ready**.

        <img alt="Camera pose calibration with one camera: Camera pose: valid · revision 1, the ChArUco board description and Start camera-pose calibration" src="__img4" />

    *The default `live.yaml` (one Femto Bolt, sync off). The pose shown is the identity pose the server writes for one camera; no board calibration was run.*

    {/* TODO M2: real screenshots from the rig run (B3), two cameras with a board. */}
  </Step>

  <Step>
    ## Start streaming and watch the preview [#start-streaming-and-watch-the-preview]

    If the cameras are closed, select **Start cameras** on **Overview**. Then open
    **Preview** (`/operator/preview`) and choose **Cloud**. See
    [Watch the live preview](/docs/operator#watch-the-live-preview), which also
    covers browser requirements, and [First stream](/docs/getting-started/first-stream)
    for the client.

    You should see the server's card read **Streaming** and the cameras' points
    drawn in 3D, with the per-camera table below. The **Live** step of the
    **Setup checklist** confirms it: **Server ready**, **Streams available** and
    **Live images** each read **OK**.

        <img alt="Setup checklist, step 6 Live: Server ready OK, Streams available 1/1 OK, Live images OK; steps 1 to 4 done and step 5 Floor upcoming" src="__img5" />

    *Two-camera rig (two Femto Bolts, sync on).*

    {/* TODO M1: real (not test-pattern) preview screenshots; what a correct
        fused cloud looks like. */}
  </Step>

  <Step>
    ## Connect a viewer [#connect-a-viewer]

    On the server PC, open `http://127.0.0.1:8080`; see
    [First stream](/docs/getting-started/first-stream). For another computer on
    the LAN, follow
    [Remote viewers on the LAN](/docs/getting-started/install-package#remote-viewers-on-the-lan)
    and open `https://<server-hostname>.local:8443`. A LAN viewer has no operator
    role and can't open the Operator Console.

    You should see the same point cloud on the viewer as in the console's
    **Preview**.

    {/* TODO M6: confirm from a second machine on the rig run; real screenshot. */}
  </Step>

  <Step>
    ## Measure the floor (optional) [#measure-the-floor-optional]

    Measure the floor so the scene stands level. It needs a valid camera pose
    and the operator role. Open **Floor** under **Calibration**, then **Take
    setup lock**, **Measure floor**, **Commit floor**, **Level to floor** and
    **Commit placement**; nothing is levelled without the last commit. The
    cameras must see open floor. See
    [Measure the floor](/docs/operator#measure-the-floor).

    You should see `Floor: measured · revision N` and, in the client with
    **Show floor** on in the view settings, the floor grid under the scene.
  </Step>

  <Step>
    ## Check the network [#check-the-network]

    Open **Network** (`/operator/network`). See
    [The Operator Console's Network panel](/docs/guides/network#the-operator-consoles-network-panel).

    You should see one row for each connected session, your own marked
    **You**, with round-trip time, the rates in both directions and loss from
    the server to each viewer. A `≥` before a rate means the real value is at
    least that high; see [Read the estimates](/docs/guides/network#read-the-estimates).

        <img alt="The Network panel with six loopback sessions: this console (Operator, You), two more consoles and three viewers receiving about 22 Mbit/s each, with rates, round-trip time and loss" src="__img6" />

    *Two-camera rig, with three viewer tabs on the server PC. Consoles receive no video, so their **Media, Mbit/s** reads `— not measured`.*

    {/* TODO M6: the rig's healthy values, loopback and LAN viewer; screenshot. */}
  </Step>

  <Step>
    ## Add a second server and place it [#add-a-second-server-and-place-it]

    {/* TODO M5 (in core, last; owner 2026-10-12): multi-server fusion and placement; see
        [Placement](/docs/guides/placement). */}
  </Step>
</Steps>

## Expected result [#expected-result]

{/* TODO M7: the definition of done as the reader sees it: 10 minutes with
    0 dropped frame sets, restart and upgrade keep the setup. */}

## Troubleshooting [#troubleshooting]

{/* TODO M7: failures met during the rig walkthrough. */}
