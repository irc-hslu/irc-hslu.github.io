# Use the browser client (https://irc-hslu.github.io/orbbecstreamer/docs/client)



The OrbbecStreamer client is a web page that shows 3D point clouds from one or more capture servers in one shared 3D view. You also use it to set up each server: calibrate its depth and place it in the scene. New to the client? Start with the [Tour of the client](/docs/client/tour).

## Find the page for your task [#find-the-page-for-your-task]

| Task                                                              | Page                                                          |
| ----------------------------------------------------------------- | ------------------------------------------------------------- |
| Install and start the client                                      | [Run the client](/docs/client/dev-build)                      |
| Find out what your browser supports                               | [Check your browser](/docs/client/browser-requirements)       |
| Connect to a server, or to the mock server                        | [Add a server](/docs/client/add-a-server)                     |
| Understand a server’s status                                      | [Read a server card](/docs/client/server-card)                |
| Orbit, pan, zoom and blend cameras                                | [Move around the 3D view](/docs/client/viewer)                |
| View the point clouds in a headset (experimental, off by default) | [View in VR](/docs/client/view-in-vr)                         |
| View the point clouds on a glasses-free 3D display (experimental) | [View on a 3D display](/docs/client/3d-display)               |
| Play recorded files instead of a server                           | [Play a recording](/docs/client/playback)                     |
| Hold a server’s setup lock                                        | [Set up a server](/docs/client/setup-workspace)               |
| Run and commit a depth calibration                                | [Calibrate depth](/docs/client/calibration)                   |
| Measure the floor and level a server to it                        | [Calibrate the floor](/docs/client/calibrate-floor)           |
| Refine camera poses without a board                               | [Auto-calibrate without a board](/docs/client/auto-calibrate) |
| Move a server for everyone                                        | [Place a server in the scene](/docs/client/placement-editing) |
| Line up servers in your view only                                 | [Move an anchor in your view](/docs/client/world-anchors)     |
| Show a webcam without depth                                       | [2D cameras](/docs/client/2d-cameras)                         |
| Run a user study                                                  | [Study mode](/docs/client/study-mode)                         |
| Look up any control, its range and default                        | [What you can tweak](/docs/client/what-you-can-tweak)         |

## What works today [#what-works-today]

* **Servers.** The client connects to capture servers over WebTransport; the server package serves the page on port 8443. The mock server and recordings work without a server.
* **Video.** HEVC colour and depth decode with the browser's WebCodecs where it returns exact frames, otherwise with the built-in WASM decoder. See [Check your browser](/docs/client/browser-requirements).
* **Not yet tried on hardware:** headset viewing, the 3D display and webcam (2D) servers.

## Words used on the client’s screens [#words-used-on-the-clients-screens]

* **Server card**: the box in the side panel that shows one server’s status and buttons
* **Setup lock**, or **lease**: only the client that holds it can change a server’s setup. It runs out 15 seconds after its last renewal; the holder renews it every 5 seconds.
* **Revision**: a version number that goes up by one with each change to a server’s calibration or placement
* **Placement**: where a server’s point cloud sits relative to a named reference point, the **anchor**
* **Draft**: a placement change made in your browser and not sent yet
* **Bundle**: a colour video stream and a depth video stream that a server sends together, for one or more cameras
* **Snapshot**: a full copy of a server’s state, fetched when the client needs to catch up
* **Shared updates**: calibration results and placement changes that a server sends to every client that asked for them
* **Mock server**: a simulated capture server in the development build, for trying the client without hardware

Developers: see [Test the client](/docs/client/developer/test-the-client), [Mock server](/docs/client/developer/mock-server) and [Contract gaps and interim behaviour](/docs/client/developer/interim-behaviour).
