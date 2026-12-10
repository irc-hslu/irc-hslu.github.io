# Windows (planned) (https://irc-hslu.github.io/orbbecstreamer/docs/getting-started/windows)



**Planned, not available yet. Use [Ubuntu 26.04](/docs/getting-started/install-package) today.**

A Windows port of the server is designed but not built. The first target is
one lab PC, not a shipped product.

## What is planned [#what-is-planned]

* **A Windows 11 x64 PC** with an NVIDIA GPU and Orbbec cameras (Femto Bolt).
  Webcams would use Windows' own camera API.
* **An MSI installer**, built with WiX, that installs everything in one step.
* **Windows services** for the server and the page server, started and
  stopped from the service manager, like the systemd services on Ubuntu. A
  console mode stays for development.
* **Config and state** under `%ProgramData%\OrbbecStreamer`, programs under
  Program Files.
* **The same browser client and Operator Console,** and the same wire
  protocol as on Ubuntu.

## What it will need [#what-it-will-need]

* **An NVIDIA driver 580 or newer, installed by you.** The installer checks
  for it and never bundles it.
* **CUDA and TensorRT runtime files.** Windows has no equivalent of NVIDIA's
  apt repository. Bundling them with the installer is proposed, but not
  decided.
* **Performance on par with Ubuntu.** Before a Windows release, the same
  latency, throughput and drop measurements must be run on a Windows PC and
  on the Linux rig.

Ubuntu stays the reference platform.
