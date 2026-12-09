# View on a 3D display (https://irc-hslu.github.io/orbbecstreamer/docs/client/3d-display)





Glasses-free 3D viewing is experimental. It is off by default. **The team has not tried it on a real 3D display.** Everything below was checked only against a simulation (see [The simulation](#the-simulation)). Treat it as a test build.

## What you need [#what-you-need]

* A 3D display that DisplayXR supports, for example the Acer SpatialLabs View Pro. The team has not confirmed any display works with this client.
* The DisplayXR Browser, a Chromium build that adds the `inline-3d` session. Ordinary Chrome, Edge and Firefox do not have it.
* The client opened over HTTPS, or on `localhost`.

## Turn it on [#turn-it-on]

Open the client in the DisplayXR Browser with `?displayxr=1` added to the address, for example `https://<server-hostname>.local:8443/?displayxr=1`.

In any other browser the flag changes nothing visible, except one line in the renderer notes of the side panel: `Glasses-free 3D is not available in this browser. Use the DisplayXR Browser on a 3D display.`

If you add both `?xr=1` and `?displayxr=1`, VR wins and the renderer notes say `Glasses-free 3D was not started because VR (?xr=1) is on.`

## Start and stop [#start-and-stop]

When the browser can do it, a **3D display** button appears next to the side-panel toggle. It is a toggle: pressed means on. Press **Space** or **Enter** on it from the keyboard.

* On start, the 3D view draws one image per eye side by side, and the browser weaves them for the panel. The cloud sits on the glass at the orbit camera's distance. Orbit and zoom keep working. The display's head tracking should move the eyes; that has only been seen in the simulation.
* On stop, the view returns to the normal 2D picture.
* If the display stops sending frames, the view ends and a message says `Glasses-free 3D ended: the display stopped sending frames.` Press the button to try again.

With the flag on and the display found, the client draws with WebGL2, because the DisplayXR session is WebGL only. The renderer notes say `The 3D view uses WebGL2 because glasses-free 3D needs it.` WebGPU is not used in this mode, and the blended point rendering is off while it runs.

## The simulation [#the-simulation]

Because no 3D display was available, the client has a fake DisplayXR for development. On the dev server only, `?displayxr=sim` replaces the display runtime with a simulation: two views from a slowly swaying virtual head, side-by-side viewports and a timer instead of the display's frames. While it runs, the page shows a red **SIMULATED 3D DISPLAY** label. It weaves nothing: the canvas shows the two eye images side by side.

<img alt="The simulated 3D display: the empty scene's floor grid drawn as two eye images side by side, with the red SIMULATED 3D DISPLAY label. Synthetic: headless Chrome, no 3D display, brightness raised." src="__img0" />

*Synthetic image: headless Chrome for Testing, the dev server and the simulated display. Not a photo of a 3D display. Brightness is raised so the grid shows.*

## Not yet known [#not-yet-known]

These need a real display and have not been checked: how good the weave looks, the delay of head tracking, the speed at 4K, how comfortable the depth is, and what happens when the graphics device is lost.

## Troubleshooting [#troubleshooting]

* **No button.** The browser is not the DisplayXR Browser, the page is not on HTTPS, or `inline-3d` is off in the browser. Read the renderer notes in the side panel.
* **The picture looks doubled.** The browser is not weaving: the canvas shows the two eye images side by side. Check that the page is the front tab and the display is in 3D mode.
