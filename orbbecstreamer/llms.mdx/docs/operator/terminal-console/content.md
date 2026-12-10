# Terminal console (preview) (https://irc-hslu.github.io/orbbecstreamer/docs/operator/terminal-console)



`orbbec-console` is the Operator Console for a terminal, shipped with the
release package. It starts and stops the server service, shows live status
(cameras, calibration, streaming), takes the setup lock, and runs and commits
calibrations. The browser [Operator Console](/docs/operator) offers more
screens.

<Callout type="warn">
  **The server PC is a single-operator machine.** The server admits the
  terminal console from the server PC only (loopback). Until it gets an
  authentication token, any local user or process on the server PC can take
  the same control: the setup lock, depth-range calibration and commits. Give
  accounts on the server PC only to people who may operate it. See
  [What the terminal console can't do](#what-the-terminal-console-cant-do).
</Callout>

## Run it [#run-it]

On the server PC:

```bash
orbbec-console
```

| Key                | Action                                          |
| ------------------ | ----------------------------------------------- |
| `s`                | Start the server, when it isn't started         |
| `x`                | Stop the server, after a confirmation           |
| `l`, `L`           | Take or release the setup lock                  |
| `c`                | Start a camera-pose calibration run (see below) |
| `d`                | Start a depth-quantization calibration run      |
| `a`                | Cancel the running calibration                  |
| `k`                | Commit the solved result, after a confirmation  |
| `Tab`, `Shift+Tab` | Move between panes                              |
| `m`                | Minimise or reopen the focused pane             |
| `r`                | Reopen all panes                                |
| `?`                | Help                                            |
| `q`, `Ctrl+C`      | Quit                                            |

The lock and calibration keys need a server that accepts the console. Each
pane lists only the keys that work now. Commit always asks first (`Commit the
solved <kind> result? It replaces revision N.`).

The terminal must be at least 80 columns by 24 rows; with less height,
unfocused panes collapse to their titles. States are also written in words,
and `NO_COLOR` is respected.

**Expected result:** while the service is stopped, the chip **SERVER NOT
STARTED** and `Server not started  The orbbec-streamer service is not
running.`, then `Press s to start it`. Once the server is up, the console
connects by itself and fills its panes: Status, Cameras, Calibration,
Streaming and Log.

### When the server refuses the console [#when-the-server-refuses-the-console]

The console shows the chip **REFUSED BY SERVER** and a headline, and retries
every 60 seconds. Starting and stopping still work.

| Headline                                                             | Cause and fix                                                                                                                                                                |
| -------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **This server does not admit the terminal console**                  | Set `serving.allow_missing_origin: true` (loopback only; the package sets it) and restart the service, or use the browser console at `http://127.0.0.1:8080/operator`.       |
| **The terminal console is admitted only over loopback**              | `--server` names another machine or this machine's network address. On the server PC use `--server https://127.0.0.1:<port>`; from another computer use the browser console. |
| **This server did not admit the terminal console from this address** | `--server` names a host name and the connection came from the network. Use `--server https://127.0.0.1:<port>` and check `serving.allow_missing_origin` is `true`.           |
| **The server refused the terminal console**                          | Cause unclear. Use the browser console, or check `journalctl -u orbbec-streamer`.                                                                                            |

### When the server is at its session limit [#when-the-server-is-at-its-session-limit]

The chip reads **SERVER AT SESSION LIMIT** with **The server is not taking
new sessions**: the per-address limit (`serving.max_sessions_per_ip`; package
8, server default 4) or the total (`serving.max_sessions`) is reached, or the
server is shutting down. Close another console or browser tab; the console
retries by itself.

## What the terminal console can't do [#what-the-terminal-console-cant-do]

`orbbec-console` asks for the
[operator role](/docs/operator#the-operator-role). The server gives it when
the console runs on the server PC and `serving.allow_missing_origin` is
`true` (the package sets it). The header shows **Role: Operator** or **Role:
Viewer (no setup lock)**.

Only an operator can take the setup lock and calibrate. As a viewer, `l` and
`calibrate` print `The setup lock needs the operator role: run this console
on the server machine; the server must allow connections without Origin
(serving.allow_missing_origin).` and `calibrate` exits with code `9`.

| It can                                                           | It can't                                                              |
| ---------------------------------------------------------------- | --------------------------------------------------------------------- |
| Take and release the plain setup lock (`l`, `L`)                 | Take over a lock another session holds                                |
| Run, cancel and commit a depth-range calibration (`d`, `a`, `k`) | Change sensor settings or the stream profile; use the browser console |
| Start and stop the service (`s`, `x`) and show status            | Open or close the cameras                                             |

When another session holds the lock, wait, ask its holder to leave setup, or
take it over in the browser console.

### With the cameras closed [#with-the-cameras-closed]

The server keeps its cameras closed until a client opens them, unless
`serving.start_capture_on_launch` is `true` (the package doesn't set it). The
terminal console shows status but can't open them: use **Start cameras** in
the browser [Operator Console](/docs/operator#cameras-closed) or on the
server's card in the [client](/docs/client/server-card).

## Start and stop without sudo [#start-and-stop-without-sudo]

Members of the group `orbbec-operators` may start, stop and restart
`orbbec-streamer` without an admin password. Replace `<user>` with the
account name:

```bash
sudo adduser <user> orbbec-operators
```

Log out and in again to apply it; `sudo deluser <user> orbbec-operators`
removes it. Enabling or disabling at boot, and other services, still need an
admin. Without the group the console shows the command instead
(`sudo systemctl start orbbec-streamer`).

## Check the state from a script [#check-the-state-from-a-script]

```bash
orbbec-console status --json
```

It prints one JSON line with `status` (`ok`, `not-started`, `unreachable`,
`at-capacity` or `refused`), the version and a message, then exits:

| Exit code | Meaning                                                                 |
| --------- | ----------------------------------------------------------------------- |
| `0`       | OK                                                                      |
| `2`       | The server isn't started                                                |
| `3`       | The server can't be reached, or is at its session limit (`at-capacity`) |
| `7`       | The server refused the console                                          |

## Calibrate from a script [#calibrate-from-a-script]

```bash
orbbec-console calibrate depth --commit
```

This calibrates the depth range, and a missing camera pose, using the
[operator role](#what-the-terminal-console-cant-do).

* Without `--commit` the run stops at a solved result.
* `--timeout 120s` sets how long to wait.
* `Ctrl+C` cancels the run and releases the setup lock.

| Exit code | Meaning                                                                                   |
| --------- | ----------------------------------------------------------------------------------------- |
| `0`       | Committed, or solved and ready to commit                                                  |
| `3`       | The server can't be reached, or is at its session limit                                   |
| `4`       | The calibration failed                                                                    |
| `5`       | The setup lock isn't available                                                            |
| `6`       | The server refused the command; the reason code is printed                                |
| `7`       | The server refused the console                                                            |
| `8`       | Interrupted after the commit was sent: it may or may not be in force; check with `status` |
| `9`       | The setup lock needs the operator role (this console is a viewer)                         |
| `130`     | Interrupted                                                                               |

## Try it without hardware [#try-it-without-hardware]

```bash
orbbec-console --demo
```

This runs the console against a built-in fake server with three cameras.
`orbbec-console --demo-calibration` plays a calibration run with the setup
lock. In an 80×24 terminal, `--demo` looks like this:

```text
OrbbecStreamer console <version> DEMO: scripted fake server          CONNECTED
▸ Status ready · unlocked · stopped ────────────────────────────────────────────
  Server   Demo rig (fake-server)  round trip 0.1 ms
  State    ready · lock unlocked · stream: stopped · revision 11
  Sync     Not reported — needs protocol change 0029
  License  Not reported — needs protocol change 0031
  Setup    Not reported — needs protocol change 0032
  Cameras 3 of 3 connected ─────────────────────────────────────────────────────
  ● Camera 1       cam-a    depth 640x576  connected
  ● Camera 2       cam-b    depth 640x576  connected
  ● Camera 3       cam-c    depth 640x576  connected
  Calibration pose valid, depth valid, network missing ─────────────────────────
  camera-pose         valid     rev 3
  depth-quantization  valid     rev 2
  network             missing   rev 0
  Lock     unlocked
  Keys     l take the setup lock
  Streaming (no room; Tab to it to open) stopped ───────────────────────────────
  Log  ─────────────────────────────────────────────────────────────────────────
  22:33:58  connected to Demo rig (fake-server), revision 11
Tab focus · m minimise · r restore all · ? help · q quit
```

**Not reported — needs protocol change …** rows are values the server doesn't
send yet, not errors.

In `--demo-calibration`, press `l`, then `d`. After about 10 seconds the run is solved and waits for your commit (`k`).

## Other options [#other-options]

| Option                            | Meaning                                                                                                                      |
| --------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| `--version`                       | Print the version, for example `orbbec-console 0.1.7`                                                                        |
| `--server https://host:port/path` | Connect to this address instead of the one the package publishes                                                             |
| `--cert-hash <hash>`              | Trust this SHA-256 certificate hash instead of the published ones: 64 hex characters, in either case, with or without colons |

These options may also come before a command, for example
`orbbec-console --server https://127.0.0.1:4443/orbbec status`.

The console reads the address and certificate hashes from
`/etc/orbbec-streamer/tls/public/transport.json` before every connection, so
rotated certificates need no action. The default address is
`https://127.0.0.1:4443/orbbec`. If you moved the WebTransport endpoint:

1. Add `transport_url = https://<IP address>:<port>/orbbec` under `[tls]` in
   `/etc/orbbec-streamer/tls.conf`. The host must be an IP address; other
   values are ignored with a warning.
2. Run `sudo systemctl start orbbec-tls-renew.service` (or wait up to an hour
   for the timer).

## Troubleshooting [#troubleshooting]

| Symptom                                                   | Cause and fix                                                                                                                                |
| --------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| `orbbec-console: command not found`                       | It ships with the package. Check with `dpkg -l orbbec-streamer`.                                                                             |
| Starting asks for admin rights or prints a `sudo` command | You aren't in `orbbec-operators`, or haven't logged in again since joining. See [Start and stop without sudo](#start-and-stop-without-sudo). |
| **REFUSED BY SERVER** while the server runs               | See [When the server refuses the console](#when-the-server-refuses-the-console).                                                             |
| **SERVER AT SESSION LIMIT**                               | Too many sessions from this machine. See [When the server is at its session limit](#when-the-server-is-at-its-session-limit).                |
| The calibration keys don't appear                         | They show only when the action is possible, for example `k` only after a run is solved.                                                      |
