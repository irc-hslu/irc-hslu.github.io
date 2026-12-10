# Windows (not released) (https://irc-hslu.github.io/orbbecstreamer/docs/getting-started/windows)



**No Windows release yet. Use [Ubuntu 26.04](/docs/getting-started/install-package) today.**

The MSI installer is built, and its install, upgrade and uninstall are tested
in CI on a Windows runner. That test uses a stub service, with no GPU and no
cameras. No MSI is attached to any release, and the Windows server is not
finished. This page says what the installer will do.

## Install [#install]

You need a Windows 11 x64 PC with an NVIDIA GPU and Orbbec cameras (Femto
Bolt). Install these first:

* **An NVIDIA driver 580 or newer.** The MSI does not bundle it or check for
  it. A missing driver is reported by the preflight check, not by the installer.
* **The Visual C++ runtime.** The lab-PC MSI does not install it.

Then run the MSI as administrator, by double-click or silently:

```powershell
msiexec /i OrbbecStreamer.msi /qn /norestart
```

It installs:

* **Programs** in `C:\Program Files\OrbbecStreamer`: `bin`, `python`, `web`,
  `client`, `models`, `licenses`.
* **Config and state** in `%ProgramData%\OrbbecStreamer`: `config`, `state`,
  `tls`, `engines`, `license`, `logs`.
* **Three services,** each on its own virtual account, started at install:

  | Service               | Start                               |
  | --------------------- | ----------------------------------- |
  | `OrbbecLicenseHelper` | automatic                           |
  | `OrbbecStreamer`      | delayed automatic, after the helper |
  | `OrbbecStreamerWeb`   | automatic                           |

  `OrbbecStreamer` restarts after 5 s, 30 s and 120 s if it fails.

CUDA and TensorRT files are not in the MSI yet. 64-bit Windows only.

## Upgrade [#upgrade]

Run the newer MSI. It replaces the old version in place.

* An edited `live.yaml` and `tls.conf` are kept.
* Everything in `%ProgramData%\OrbbecStreamer` stays.
* A downgrade is refused. Uninstall first, then install the older version.

## Uninstall [#uninstall]

Remove it in Settings > Apps, or run:

```powershell
msiexec /x OrbbecStreamer.msi /qn
```

* The services and the program files are removed.
* `%ProgramData%\OrbbecStreamer` stays: config, state, certificates, engines,
  license and logs. There is no option to delete it. Delete it yourself if you
  want a clean machine.
* The machine tuning below is undone, except where noted.

## What it tunes on the machine [#what-it-tunes-on-the-machine]

The installer runs `orbbec-machine-setup.ps1` as SYSTEM. It never fails the
install: problems become warnings in the MSI log. It records every change in
`%ProgramData%\OrbbecStreamer\state\installer-items.json`, and uninstall
undoes only what that record lists.

None of these settings has been measured on Windows yet. Some may be dropped.

* **Power plan:** switches to High performance. Uninstall restores the
  previous plan, if ours is still active.
* **PCIe link power saving (ASPM):** off on the active plan, on AC power.
  Uninstall restores the old value.
* **USB selective suspend:** off on the active plan, on AC power. Uninstall
  restores the old value.
* **USB selective suspend per Orbbec device:** off for every Orbbec USB device
  Windows knows (vendor `2BC5`). It takes effect after you re-plug the camera
  or restart. Uninstall restores the old value, unless someone changed it
  since.
* **Orbbec camera metadata:** registers frame metadata for hardware-sync
  timestamps, with Orbbec's own script. Uninstall keeps these keys, because
  other Orbbec software uses them.
* **Firewall:** two inbound rules, for `OrbbecStreamer page (TCP 8443)` and
  `OrbbecStreamer WebTransport (UDP 4443)`. They allow the local subnet only,
  on Domain and Private networks only. Both services listen on loopback until
  you turn on LAN viewers in `live.yaml`. Uninstall removes the rules.
* **Service recovery:** delayed start and the restart actions above. They go
  away with the service.

The MSI also sets two Windows Error Reporting entries for our programs: no
upload, and local mini dumps in `%ProgramData%\OrbbecStreamer\logs\dumps`.
Uninstall removes them.

## New camera after install [#new-camera-after-install]

Plug in the camera, then run as administrator:

```powershell
powershell -ExecutionPolicy Bypass -File "C:\Program Files\OrbbecStreamer\bin\orbbec-machine-setup.ps1" -Cameras
```

## Not done yet [#not-done-yet]

* A Windows server build. The MSI has placeholder files for it.
* A test on a real GPU and cameras.
* Performance on par with Ubuntu. That needs the same latency, throughput and
  drop measurements on a Windows PC and on the Linux rig.
* Signing. The MSI is for lab PCs, not a shipped product.

Ubuntu stays the reference platform.
