# Network sensing (https://irc-hslu.github.io/orbbecstreamer/docs/client/developer/network-sensing)



Network sensing is the client side of the protocol 1.2 feature `network-sensing`. It only measures and reports. It changes no bitrate, budget or encoder setting.

This page covers passive sensing, the probe streams and the numbers on the viewer's server card. Adaptation that uses them is not built.

## What happens in a session [#what-happens-in-a-session]

1. The client lists `network-sensing` in `client.hello.features` and announces protocol 1.2.
2. With probes on, it also lists `network-probe` and `network-probe-c2s`. It never lists a probe feature without `network-sensing`.
3. The server answers with `server.hello.features`. Sensing is on only if **both** lists name it and the session is minor 2 or higher.
4. Until then nothing is sent, and the server's `server.network.report` and `server.network.sessions` are ignored without being parsed.
5. Once on, the client sends a `client.network.report` once a second and parses the server's reports. A malformed report fails that one connection with `invalid-message`.
6. When the session ends, the sensor stops and its numbers are discarded. A reconnect negotiates again and starts at sequence 0.

A server older than minor 2, or one that lists no feature, sees only extra feature strings. Each probe direction is on only when sensing is negotiated and both sides listed that direction's feature.

### Which runtimes offer it [#which-runtimes-offer-it]

* The viewer app does.
* The Operator Console's control runtime passes `networkSensing: true` itself.
* `networkSensing: true | false` and `networkProbes: true | false` in the runtime options override the defaults.
* Probes are on by default in a runtime that carries media. In a control-only runtime (`media: 'none'`) they default to off unless `networkProbes: true`. `networkProbes` has no effect without sensing.

## What the client measures [#what-the-client-measures]

| Report field                                                                  | Source                                                                             | Notes                                                                                                                                                           |
| ----------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `s2c.arrivalRateBps`                                                          | Bytes returned by every read on the session                                        | A 5 s window. Always `lowerBound: true`: the server only sends what the encoder produces.                                                                       |
| `rtt.pingMinUs`                                                               | Minimum of the [clock sync](/docs/client/developer/latency) pings in the last 30 s | One ping every 10 s, so at most three samples: confidence is `low` or `medium`.                                                                                 |
| `rtt.smoothedUs`, `minUs`, `variationUs`                                      | `WebTransport.getStats()`, if the browser has it                                   | Stock Chrome 155 has no `getStats`. Behind `--enable-experimental-web-platform-features` it returns only these three RTT values.                                |
| `s2c.burstRateBps`                                                            | Dispersion of s→c probe trains and of large media records                          | Median of the valid samples of the last 10 s. `basis` is `passive`, `active` or `mixed`; always `lowerBound: true`. `null` below 3 valid samples in the window. |
| `s2c.bytesReceived`, `c2s.bytesSent`, `c2s.bytesLost` and the packet counters | `getStats()`, if the browser fills them                                            | Chrome 155 does not, so they are `null`.                                                                                                                        |

Everything the browser cannot measure is `null`, never estimated:

* **Loss** in either direction.
* **The client's own send rate** (`estimatedSendRateBps`).
* **Queue delay** (`queueDelayP50Us`, `queueDelayP95Us`).
* **Anything while the page is hidden or media is suspended.** The report says `suspended: true`, withholds the rate and asks the server to hold probes (`holdProbes: true`, with `holdReasons` such as `hidden` or `suspended`).

`stats` says how much of `getStats` was usable: `unavailable`, `partial` or `available`. No estimate depends on `getStats` being there.

### Burst rate from media records [#burst-rate-from-media-records]

Every media record with a payload of at least 65536 bytes gives one dispersion sample, except a keyframe that is the first record of its stream. The sample uses the same rule as the probe trains (below). The meter runs only in a session that negotiated `network-sensing`. Samples that arrive while the page is held are dropped.

## Probe streams [#probe-streams]

A probe train is one short unidirectional stream: a `network.probe.header`, exactly `trainBytes` bytes, then FIN. A browser can only time bytes it reads, which is why probes are streams.

### The rate rule [#the-rate-rule]

The rate is `8 x (B - b1) / (t_last - t1)`. It counts only if:

* the train took at least 4 reads;
* the first read carried at most 25 % of it;
* no gap between reads exceeded 8 ms.

It is a lower bound, not capacity.

### s→c trains (feature `network-probe`) [#sc-trains-feature-network-probe]

The server opens them.

* The first frame of every incoming unidirectional stream is its type tag: `media.channel.header` makes a media channel, `network.probe.header` a probe train. Any other type, or a probe header when the feature is off, cancels that one stream with a warning.
* A malformed header is fatal for the connection. The header's `direction` must be `s2c` and `trainBytes` 16384..65536.
* The payload is advisory: a short train, a reset, extra bytes, or a train unfinished 2 s after its header loses that one sample and nothing else.
* Reads use one reused 64 KiB buffer per session and keep only running aggregates.
* One train is read at a time. A train that starts while another is still being read is cancelled.

### c→s trains (feature `network-probe-c2s`) [#cs-trains-feature-network-probe-c2s]

The client opens them.

* One 32 KiB train of zeros, at most one open stream.
* None in the first 30 s after `server.hello`, and at least 30 s between trains.
* Aborted if not done in 2 s.
* Sent only when the server's report has no `c2s.trainRateBps`, or the value is stale. A value counts as fresh for 120 s after the client first saw it or saw it change.

The state of the c→s probe is in the report (`c2s.probe`): `passive`, `probing`, `cooldown` or `held`, with `holdReasons`, `bytesLast60s`, `activeMsLast60s` and `lastProbeId`. It is `held` when an exclusion applies, and `passive` again after every exclusion has been clear for 5 s:

| Hold reason           | Condition on the client                                                                                                                         |
| --------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| `calibration`         | any calibration is running                                                                                                                      |
| `capture-start`       | capture is not running, the first 10 s after it started running, or a setup task is running                                                     |
| `rotation`            | streams ahead of their descriptor, a snapshot pending, a profile switch, or 10 s after a metadata revision change                               |
| `media-queue`         | media headers pending or the stream acceptor saturated                                                                                          |
| `session-start`       | the first 5 s                                                                                                                                   |
| `hidden`, `suspended` | the page is hidden or media is suspended; the same reasons are sent as `holdReasons` with `holdProbes: true` so the server holds its s→c probes |

`server-busy`, `cwnd-small` and `peer-hold` describe the server's own s→c episodes and never occur for the client's c→s probe.

### Stream credit [#stream-credit]

Chrome advertises about 100 incoming unidirectional streams. When the worst case (4 per bundle, 2 for probes) can exceed 90, the client sets `anticipatedConcurrentIncomingUnidirectionalStreams`. It uses the bundle count it was told (`expectedBundles`) or saw in the last session.

## What an estimate carries [#what-an-estimate-carries]

Every rate and delay is an object, or `null`:

```json
{ "value": 47100000, "basis": "passive", "source": "app", "windowMs": 3000,
  "samples": 3, "confidence": "medium", "lowerBound": true }
```

* `basis` is `passive` for passive sensing, `active` for probes.
* `windowMs` is the span the value covers: 5 s for the arrival rate, the latest poll within 5 s for `getStats` RTT, 30 s for the ping minimum.
* `samples` counts the one-second sub-samples behind the value.
* `confidence` measures **precision** only: `high` needs 5 or more samples with a spread (IQR / median) of at most 0.25, `medium` needs 3 and at most 0.5, otherwise `low`.
* `lowerBound: true` means the real capacity is at least this. Treat a value as capacity only when `lowerBound` is `false` and `confidence` is `medium` or `high`. The arrival rate is never capacity.

## When a report is sent [#when-a-report-is-sent]

The sensor evaluates every 250 ms.

* **Periodic**: one report per second. The first one is sent one second after the session starts.
* **Change**: an extra report with `trigger: "change"` when a condition holds in **two consecutive** evaluations, compared with the last report sent:
  * the arrival rate over the latest 3 s moved by 25 % or more and by at least 64 kbit/s;
  * `rtt.smoothedUs` moved by at least the larger of 25 % and 2000 µs;
  * `suspended`, `holdProbes` or the probe state changed;
  * an estimate appeared or vanished.
* **At most 4 reports in any rolling second**, periodic ones included.

A change of `confidence` or `lowerBound` alone does not trigger a report. `client.network.report` is a notification: it has no `requestId` and the server does not answer it.

## What the server sends [#what-the-server-sends]

`server.network.report` carries the server's own view: QUIC round trips, an approximate s→c delivery rate, loss in parts per million, the media rate, and cumulative counters. `server.network.sessions` lists every session on the server and is for operator sessions only. A viewer that receives one drops it with a warning.

How the client reads them:

* It keeps only the newest report. A report whose `sequence` does not increase is ignored with a warning.
* An unknown field is ignored with a warning.
* Every enum the server sends is an open string (`role`, probe `state`, `basis`, `confidence`, `trigger`, `source`, `scope`, `peerScope`, hold reasons). Nothing the server sends fails the connection for an unknown enum value.
* An unknown `confidence` counts as `low`. An unknown `basis`, `role` or probe `state` is kept and shown as "unknown".
* A report whose `scope` is not `connection` has its QUIC-derived estimates treated as `null`.
* `server.hello.role` and the probe stream header `direction` stay closed.
* A server report with `intervalMs` 0 that is not the first of the session is ignored with a warning.

## Where the numbers are [#where-the-numbers-are]

For each server, `connection.state.network` (`ServerRuntimeState.network`) holds:

| Field                | Meaning                                                              |
| -------------------- | -------------------------------------------------------------------- |
| `sensing`            | The feature is on for this session.                                  |
| `server`             | The latest accepted `server.network.report`, or `null`.              |
| `serverReceivedAtUs` | Client monotonic time when it arrived.                               |
| `client`             | The latest `client.network.report` this client sent, or `null`.      |
| `sessions`           | The latest `server.network.sessions` (operator sessions), or `null`. |

These values change about once a second. They are updated **without** notifying the state listeners, so cards and the renderer do not wake once a second. To read live numbers, listen for the connection event `network-estimates` (`source`: `negotiated`, `server`, `client` or `sessions`) and then read `state.network`. The viewer's server card shows one line from `networkSummaryOf` (below) under its strip.

## For the Operator Console [#for-the-operator-console]

Pure functions of `ServerRuntimeState` (exported from `src/state`). Re-read them on the `network-estimates` event.

| Export                                                                                                      | Returns                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| ----------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `networkSessionsOf(state)`                                                                                  | The latest `server.network.sessions`, every `Est` field kept (`value`, `basis`, `source`, `windowMs`, `samples`, `confidence`, `lowerBound`). `null` unless the connection is up, sensing is negotiated, the session is `operator`, and a message has arrived.                                                                                                                                                                                                                                           |
| `networkSessionsReceivedAtUs`, `networkSessionsAgeUs(state, nowUs)`, `isNetworkSessionsStale(state, nowUs)` | When it arrived, its age, and whether nothing came for more than twice the 1 s cadence. The list stays in the export while stale.                                                                                                                                                                                                                                                                                                                                                                        |
| `networkSummaryOf(state)`                                                                                   | Any role. What the card shows: `rateBps` (the server's `s2c.approxDeliveryRateBps`, else the client's `s2c.arrivalRateBps`), `rttUs` (the server's `rtt.smoothedUs`, else the client's, else `rtt.pingMinUs`), each with `value`, `confidence`, `lowerBound` and `from` (`server` or `client`); `confidence` (the rate's, else the RTT's); `capacity` (the rate has `lowerBound: false` and medium or high confidence). `null` unless connected with sensing; all fields `null` before the first report. |
| `ownNetworkViewOf(state)`                                                                                   | This console's latest `client.network.report` in the row shape (`self: true`, `sessionRef: null`). Client-measured fields only: `rtt`, `s2c.burstRateBps`, `s2c.queueDelayP95Us`, `s2c.arrivalRateBps`, `probe.c2s`; the rest is `null`. `report` holds the whole report.                                                                                                                                                                                                                                |

Rules:

* Unknown open strings (`peerScope`, `source`, hold reasons) pass through.
* A row with an unknown `scope` has its QUIC-derived estimates (`rtt`, `approxDeliveryRateBps`, `lossPpm`, `receivedRateBps`) set to `null`.
* A repeated `sessionRef` or a second `self` row is dropped with a warning.
* The list is cleared on disconnect and on every reconnect; the event then has `source: 'cleared'`.
* Silence raises no event. The console must re-read `isNetworkSessionsStale(state, nowUs)` on its own timer (once a second is enough).
* The Operator Console must pass `networkSensing: true` to its connection.

## Test it [#test-it]

The tests are in `client/src/tests/`: `networkMessages.test.ts`, `networkSensing.test.ts`, `networkSensingConnection.test.ts`, `networkSensingTransport.test.ts`, the probe tests (`probeReceiver`, `probeSender`, `networkProbe*`, `streamCredit`) and the simulated-link tests (`simulatedLink`, `networkSimulatedLink*`, `devNetsim`). Message conformance vectors are in `client/src/tests/networkVectors.ts` and exported to `protocol/vectors` with `npm run protocol:export`.

```bash
cd client
./node_modules/.bin/vitest run src/tests/networkSensing
```

The [mock server](/docs/client/developer/mock-server) implements the server side with the option `networkSensing: true`. It lists the feature for a client that offered it and records each report (`session.networkReports`). It sends reports only when a test asks (`sendNetworkReport`, `sendNetworkSessions`) or when you script them (below).

## Accuracy on a simulated link [#accuracy-on-a-simulated-link]

Every number in this section comes from a **simulated link**, not a live capture. The tests in `networkSimulatedLink*.test.ts` run the real sensor, probe sender, probe receiver and burst meters over `SimulatedLink` (`src/connections/simulatedLink.ts`), with a scripted server (`src/tests/netSimRig.ts`: one 15 Mbit/s media stream with a 1 s GOP, s→c probe trains within the budget). Time is virtual, so a run is reproducible.

The link is a model, not QUIC:

* a token bucket per direction behind a drop-tail queue, a one-way delay, uniform jitter, random loss and a 1 ms read granularity;
* a lost packet is sent again after one round trip, so loss shows as a stall;
* no congestion control: the scripted server skips a frame while more than 100 ms are queued.

It shows that the client's arithmetic and state machines give the right numbers when the transport behaves as modelled. It says nothing about Chrome's read chunking, QUIC pacing, or a real server.

| Link                        | What the client reports                      | Truth             | Error                 |
| --------------------------- | -------------------------------------------- | ----------------- | --------------------- |
| Cap 5 Mbit/s                | arrival 5.00, burst 5.00 (high)              | 5                 | 0 %                   |
| Cap 20 Mbit/s               | arrival 15.01, burst 19.88 (high)            | media 15, cap 20  | 0.1 %, -0.6 %         |
| Cap 100 Mbit/s              | arrival 15.01, burst 95.2 to 97.5 (high)     | media 15, cap 100 | 0.1 %, -2.5 to -4.8 % |
| RTT 2, 20, 80 ms, idle      | `pingMinUs` 4, 22, 82 ms (3 samples, medium) | 2, 20, 80         | +2 ms                 |
| Loss 0, 1, 5 % at 20 Mbit/s | arrival 15.01, 15.03, 15.03                  | 15                | 0.2 %                 |

What it shows:

* **Arrival** is within 5 % of the media rate when the link carries it, and equals the cap when it does not. Probe bytes count in it.
* **Burst rate** is a lower bound and stays at or below the cap. At 1 Gbit/s (`?netsim=lan`) every record arrives in three reads or fewer, so no sample passes the 4-read test and `burstRateBps` stays `null`.
* **RTT** from pings is the minimum of the last 30 s. On a nearly full link it includes the queue.
* **Step change** (cap 100 to 10 Mbit/s): arrival is within 5 % of the new rate about 5 s later, and a `change` report with the lower burst rate goes out at about 6 s.
* **Reports** come once a second, `sequence` has no gaps, and never more than 4 go out in a rolling second.
* **Active probes** (c→s): none in the first 30 s, then one 32 KiB train per 30 s, at most 64 KiB in any 60 s. With a fresh `c2s.trainRateBps` from the server the client stands down for 120 s.
* **Loss** can make the stream release held data in a few reads, giving a far too high sample. That is why the burst rate needs 3 valid samples in its 10 s window.
* **Unmeasurable** stays `null` on every link: `rtt.smoothedUs`, `minUs`, `variationUs` (no `getStats`), queue delay, client loss, send rate and the counters.

Still needing a real server and link: Chrome's read chunking, QUIC's congestion window and pacing, `getStats()` on a build that has it, and the real gateway's c→s caps.

### Try it by hand [#try-it-by-hand]

In the development build, add `?netsim=lan`, `?netsim=wifi-busy` or `?netsim=dsl` to the page address before you select **Add mock server**.

| Preset      | Link                                       |
| ----------- | ------------------------------------------ |
| `lan`       | 1 Gbit/s, 0.5 ms RTT                       |
| `wifi-busy` | 40 Mbit/s, 8 ms RTT, 6 ms jitter, 1 % loss |
| `dsl`       | 8 Mbit/s, 30 ms RTT, 400 kB queue          |

The mock's sessions then run over the simulated link, the server's name reads `Dev mock server (SIMULATED LINK: <preset>)`, and the card's network line shows the client's own numbers. Without `client/reference/hevc-web/` the mock sends no media, so only the RTT is informative. `node scripts/qa/netsim.mjs <port>` automates the run.

### Counters for live checks [#counters-for-live-checks]

* `ServerConnection.networkProbeStats`: per session, s→c trains (count, samples, bytes, discards by reason, the last 32 trains) and c→s episodes (count, completed, failed, bytes).
* `ServerConnection.mediaBurstStats`: the media burst meters' totals (`measured`, samples kept, `firstKeyframe`, discards by reason). `null` without sensing.
* On the dev server, `?networkSensing=0|1`, `?networkProbes=0|1` and `?latencyProbe=1` switch the offer for one page load. `window.__orbbec.network(entryId)` and `window.__orbbec.latency(entryId)` return the probe accounting and the per-stage latency report.
* `npm run bench:e2e -- --byob --sensing` adds the sensor's per-read counter to the Node media-path benchmark.

## Known limit [#known-limit]

The s→c probe caps are enforced by the server only. The client reads every well-formed train, one at a time, including a train during a calibration or beyond 5 % of the media bytes in a minute. The contract does not say how a receiver enforces the caps, so the client does not guess (an `it.fails` test marks it).

## Troubleshooting [#troubleshooting]

**The client sends no reports.** Check `connection.networkSensingActive`. The server must list `network-sensing` in `server.hello.features`; a server below protocol 1.2 never does.

**`stats` is always `unavailable`.** Stock Chrome 155 has no `getStats`. To try the RTT fields, start Chrome with `--enable-experimental-web-platform-features`.

**No probe trains arrive.** The server sends them only with `serving.network_probes` on (default off), media flowing, and `network-probe` in `server.hello.features`. Check `connection.networkProbeStats`.

**`arrivalRateBps` is `null`.** The page is hidden or media is suspended, or the session is younger than one second.

## Mock options for the network panel [#mock-options-for-the-network-panel]

### Scripted server reports [#scripted-server-reports]

`networkReports` (needs `networkSensing: true`; default off) makes the mock send a made-up `server.network.report` every `intervalUs` (default 1 s) to every session that negotiated the feature, any role, sequence from 0.

* Variants: `normal` (about 47 Mbit/s as a lower bound, RTT about 1.9 ms, medium confidence), `capacity` (no lower bound, high), `low-confidence`, `unknown-confidence` (read as low), `null-estimates`.
* Live: `mock.setNetworkReports(script | null)`.
* In the dev app, add `?mockNetwork=1` (or a variant name, for example `?mockNetwork=unknown-confidence`) before you select **Add mock server**.

### Scripted session lists [#scripted-session-lists]

`networkSessions` (needs `networkSensing: true`; default off) makes the mock send `server.network.sessions` to operator sessions that negotiated the feature: once in the replay before `server.operator.replay-complete`, then every `intervalUs` (default 1 s, at most 1 per second).

```ts
createMockServer({ scheduler, snapshot, roleGrant: 'operator', networkSensing: true,
  networkSessions: { sessions: 3, variant: 'unknown-enums' } });
```

* `sessions`: 0 to 64. Row 0 is the recipient (`self`), then operators, then viewers. In `normal`, every fifth row has `sensing: false`.
* `variant`: `normal` (the three confidence levels cycle), `null-estimates`, `lower-bound`, `confidence-low` / `-medium` / `-high`, `unknown-enums` (unknown `scope`, `peerScope`, `source`, hold reason), `stale-reports` (`clientReportAgeMs` far above 2 s).
* Live: `mock.setNetworkSessions(script | null)`, `mock.silenceNetworkSessions(durationUs)` (the list goes stale), `mock.networkSessionsMessage(session)`.
* Not negotiated: leave `networkSensing` off (minor 1, or minor 2 with `serverMinor: 2`), or connect without offering the feature. Viewers get nothing.
