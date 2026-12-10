# 2D cameras (https://irc-hslu.github.io/orbbecstreamer/docs/client/2d-cameras)



A server can have a 2D camera, such as a webcam, instead of a depth camera. The client shows these two kinds without extra steps.

## A camera with no depth [#a-camera-with-no-depth]

A camera with no depth appears in the 3D view as a flat picture: a rectangle that shows the camera's whole colour image.

* It sits 1.5 m in front of the camera, in the same place as that camera's points would be, so it follows the server's placement.
* Points of other servers in front of it hide it, and points behind it do not.
* It has no points, so it adds nothing to the point count, and the client does not report missing depth for it.
* When every camera of a server is a 2D camera, the server card shows the depth calibration as a neutral **Depth missing** chip, not a problem, because that calibration needs measured depth.

The picture is drawn on WebGPU and on WebGL2, which VR uses. In VR it is not dimmed or faded with the panel (not built). The depth test was checked with a synthetic scene read back from a real GPU on WebGPU and WebGL2; it has not been checked on a headset.

## A camera with estimated depth [#a-camera-with-estimated-depth]

A camera whose depth is estimated from a single colour image draws a normal point cloud. Its row in the server card's **Layout** list carries the mark **Estimated depth**. The row says in brackets that the depth comes "from a single colour image; less accurate than measured depth".

## Place a 2D camera against the depth cameras [#place-a-2d-camera-against-the-depth-cameras]

A webcam server starts with a placement you set by hand. **Align to depth cameras** does it from the pictures: it compares the webcam's estimated point cloud with the point clouds of the depth servers that are already placed, and moves the webcam's placement to where the two fit.

1. Place the depth servers first, then open the setup workspace of the webcam server and go to **Placement**.
2. Put the webcam roughly where it is, within about 0.3 m and 10 degrees (**Edit**, then the fields or **Move in 3D**). The fit starts from the open draft, or from the server placement when there is no draft. From further away it may refuse ("too far off to align from"), or land on a wrong pose that still looks like a good fit, so always check the result before you commit.
3. Select **Align to depth cameras**. It reads the clouds, then shows how far it **moved** and **turned** the camera, the **fit** (RMS of the points that agree, in cm) and the **overlap** (share of the webcam's points within 5 cm of a depth camera's points).
4. The result is a **draft**. Look at it in the 3D view, change it by hand if you like, then **Commit**. Nothing is sent before that, and a draft you changed while it was running is not overwritten.

The action appears only for a server whose cameras all have estimated or no depth and at least one has estimated depth, and only while another placed server with measured depth is connected. A server with only `none` cameras has no point cloud, so it does not get the action: place it by hand. It needs the WebGPU engine, because the clouds are read back from the GPU; on WebGL2 and in VR the button says so.

**Scale.** Estimated depth has no reliable metric scale, so the fit solves one as well. A placement has no scale (it is rigid, and the contract has no field for one), so the draft takes the position and rotation only, and the result says how far the estimate looked off (for example "about 25 % too far"). Points of this camera stay at the estimate's scale. If the number is large, look at the camera's depth model.

It refuses, and changes nothing, when the two views share too little (aim the camera at some of the same walls and floor), when a cloud has too few points, or when the fit does not settle (place the camera roughly by hand first). **Cancel** stops it at any time; a reconnect during the run also drops it.

**Checked on simulated data only.** The accuracy was measured on a synthetic room (floor, two walls and a box) seen by a depth camera and a 2D camera with a known pose error, a depth scale error of 0.6 to 1.6 and noise: the camera landed within 1 cm and 0.2 degrees in 15 runs. No real webcam server and no real room has been tried. Real estimated depth has larger and structured errors, so check the draft before you commit.

## Try it [#try-it]

The client is tested against the mock server only. No server with a real webcam exists yet, so everything on this page is simulated. In the development build, open the client with `?mockDepthSource=none` or `?mockDepthSource=estimated`, then select **Add mock server**. The mock has one camera with that source. The `none` mock shows the reference colour picture as a flat rectangle, and the `estimated` mock shows the reference point cloud with the mark.

With `?mockDepthSource=estimated`, **Align to depth cameras** uses a simulated room instead of the GPU and is labelled **SIMULATED**. Add a second, ordinary mock server (it counts as the depth camera) and place the webcam mock roughly first, because the simulated room is not where the mock sits.

See [mock server](/docs/client/developer/mock-server) for the other mock switches.
