# Limits and Untested

This page lists what the integration has **not** verified on real hardware, the protocol limits that apply even on tested devices, and protocol features that were measured but are not used.

Source marks **[measured]**, **[code]**, **[khtool]**, **[manual]**, **[Sennheiser]**: see the legend on [[Home]]. Statements marked [khtool] are not verified on own hardware.

## Tested hardware

| Model | SSC product name | Firmware | Status | Source |
|---|---|---|---|---|
| KH 120 II | `KH 120 II` | `1_7_3` | Tested | [measured] |
| KH 750 DSP | `KH 750` (no "DSP") | `2_1_2` | Tested | [measured] |

On both, every typed leaf the device's own schema lists answers a get: 52 on the KH 120 II, 131 on the KH 750 [measured]; the 12 untyped `osc/*` protocol nodes are covered in [[SSC-Paths]]. Everything else on this page is either untested or a limit observed on these two models.

## Not verified on hardware

| Item | What the integration does | Status | Source |
|---|---|---|---|
| KH 80 DSP | Listed in the model tables (`KH 80`, `KH 80 DSP`) | Not tested on hardware | [code] |
| KH 120 (without "II") | Listed in the logo-brightness model table; unknown whether this model speaks SSC at all | Not tested on hardware | [code] |
| KH 150 | Listed in the model tables | Not tested on hardware | [code] |
| AES67 variants (KH 120 II AES67, KH 150 AES67) | Listed in the model tables; the exact product name these devices report over SSC is unknown | Not tested on hardware | [code] |
| Value ranges on untested models | Untested models get the ranges of the tested model of the same kind (level, delay, standby, logo brightness; delay max 5760 samples for monitors, 1000 for the subwoofer); other models may differ | Not tested on hardware | [code] |
| KH 750 firmware 1.2.x output level/mute | Uses `audio/out5/level` / `audio/out5/mute` only if `audio/out/level` answers 404 and `audio/out5/level` is a finite number; otherwise `audio/out`. Firmware 1.2.4 is the version reported to use `out5`. Since 1.19.1 the 404 is actually recognised in the speakers' nested error format | Reported, not tested on hardware. On `2_1_2`, `audio/out` is used and `audio/out5` answers 404 | [code], [khtool] (source code), [measured] |
| KH 80 save behaviour | After each accepted write (except Identify), each EQ reset and each restore, `device/save_settings` is sent only to models reporting `KH 80` or `KH 80 DSP`. A 404 is treated as "nothing to save"; any other error is reported to the user | Not tested on hardware. That the KH 80 needs an explicit save is a khtool-side statement | [code], [khtool] (issue tracker) |
| `device/save_settings` on KH 120 II / KH 750 | Not sent | Measured 404 on both (path does not exist) | [measured] |
| KH 805 II / KH 810 II / KH 870 II | Not in the model tables, so no model-specific entities | Completely untested | [code] |

### Facts taken only from khtool

These come from khtool's source code or its maintainer's statements in the khtool issue tracker, and are **not** measured by this project:

| Statement | Source |
|---|---|
| KH 750 level/mute path is chosen by firmware version: 1.0, 1.1 and 2.x use `audio/out`, anything else (named example: 1.2.4) uses `audio/out5` | [khtool] (source code) |
| The KH 80 forgets changes at power-off unless `device/save_settings` is sent; other KH DSP models save automatically | [khtool] (issue tracker) |

## Protocol limits

| Limit | Effect | Source |
|---|---|---|
| One leaf per message (design choice) | The device does not dump containers: `{"device":null}` and the EQ container `audio/out/eq2` answer 404 [measured]. A message with several leaves (gets and sets mixed) is answered partially: existing leaves are answered or applied, the rest come back as errors in the same line [measured]. The integration still sends one leaf per message so that every reply belongs to exactly one path; every value costs one request (see [[SSC-Protocol]]) [code] | [measured], [code] |
| Error position | The `[code, {"desc": text}]` pair sits inside the request's address tree under `osc/error`, not flat. Its position does not always name the failed leaf: an unknown path reports at the first missing node, an unknown leaf in a bundle at its parent. Since 1.19.1 the integration reads the first such pair anywhere in the tree and ignores its position | [measured], [code] |
| Polling cost | Cost scales with path count. To limit it, rarely changing paths are polled only every 10th cycle (fast cycle every 30 s), about 38 % (KH 120 II) / 46 % (KH 750) fewer requests than polling everything | [code], [measured] |
| No transaction id sent | The device echoes an `osc/xid` in the same reply line [measured], but the integration does not send one [code]. A late trailing line for a path therefore cannot be told apart from a fresh answer to the same path. Lines already queued are discarded before each request; one landing in between can be mis-assigned. Both tested devices answer a leaf query with exactly one line, so this mainly concerns other firmware | [measured], [code] |
| No authentication | SSC has no authentication: requests are answered without any login [measured], so any host on the same LAN segment can send commands, and mDNS records (including the announced serial) can be forged. The integration therefore confirms the serial over SSC before it accepts a changed address (see [[Identity-and-Discovery]]). Forging was not tested on hardware. The 401 `authorisation needed` a KH 750 returns for writes on LOCAL comes from the rear switch, not from a login | [measured], [code] |
| Control mode LOCAL | With the CONTROL / CONTROL MODE switch on LOCAL, every change from Home Assistant is refused with 401 `authorisation needed`; reads keep working, so entities stay available. The device then uses its local settings instead of the network configuration (measured: a different output level and auto standby time). Measured on the KH 750; KH 120 II not tested (see [[Device-Behaviour]]) | [measured] |
| Standby | A speaker in standby does not answer SSC at all; entities become unavailable until it wakes (see [[Device-Behaviour]]) | [measured] |
| Connection slots | The integration keeps one connection open per speaker [code]. With it connected, 3 more connections to each model were accepted and the next one timed out at connect, without refusal or reset [measured]: probably 4 per speaker. When other clients (Neumann software such as MA 1, scripts) use up the slots, a new connection, including the integration reconnecting, times out instead of being refused | [measured], [code] |
| Out-of-range set | Depends on the path: the KH 750 clamps `audio/out/delay` (`2000` gave `1000`, `-5` gave `0`); the KH 120 II refuses `ui/logo/brightness` `200` and `-10` with 406 and keeps the value. Other paths not tested | [measured] |

## The `writeable` flag is unreliable

Both firmwares answer `osc/schema` and `osc/limits` [measured]; the integration uses them only for the *Run device discovery* button [code]. `osc/limits` reports a `writeable` flag per leaf [measured], and the khtool schema dump carries the same flag [khtool] (schema dump). Write tests disagree with it in both directions:

- **Flagged writeable, but writes are refused:** the 17 fields below, 7 on the KH 120 II and 10 on the KH 750 [measured]; where the reply was recorded (`ui/input_gain`, `ui/bass_management`, `ui/control_mode`, `ui/auto_standby`) it was 405 "method not allowed" [measured]. The integration exposes them as read-only sensors or binary sensors (KH 750 `device/standby/enabled`; `ui/control_mode` as a diagnostic sensor) [code]; only `ui/auto_standby` is not used [code]. The control mode is set by the CONTROL / CONTROL MODE switch on the back [manual]; on the KH 750 `ui/control_mode` reads `LOCAL` or `NETWORK` according to the switch (KH 120 II not tested), and `device/standby/enabled` and `ui/auto_standby` follow the AUTO STANDBY switch [measured].
- **Writable, but without the flag:** `audio/out/mute`, `audio/out/delay`, `device/standby/auto_standby_time` and `device/standby/level` (both models) accept writes although `osc/limits` does not flag them [measured]. `audio/out/level` and `ui/logo/brightness` carry no flag either [measured]; the integration writes them in normal use [code], without a separate hardware write test.

Only a write test decides.

| Model | Fields flagged writeable but measured as not writable | Source |
|---|---|---|
| KH 120 II (7) | `ui/input_gain`, `ui/input_select`, `ui/bass_gain`, `ui/mid_gain`, `ui/treble_gain`, `ui/output_level`, `ui/control_mode` | [measured] |
| KH 750 (10) | `ui/bass_management`, `ui/channel_b_input_mode`, `ui/subwoofer_input_gain`, `ui/subwoofer_low_cut`, `ui/subwoofer_output_level`, `ui/subwoofer_phase`, `ui/subwoofer_phase_inversion`, `device/standby/enabled`, `ui/control_mode`, `ui/auto_standby` | [measured] |

Paths that do not exist at all (404) on both tested models: `audio/out/dimm`, `device/save_settings` [measured]. `audio/out/phaseinversion` is a 404 on the KH 750 [measured].

The writable input selection path is `audio/in/interface` (confirmed writable on both tested models) [measured].

## Measured, but not used by the integration

Both tested models support these; the integration polls single leaves instead [code].

| Feature | Measured behaviour | Source |
|---|---|---|
| KH 750 crossover (`eq1`) | `audio/out`, `out1` and `out2` each have `eq1/in1` and `eq1/in2` with 2 bands; `eq1/<leaf>` itself is 404. `in1` acts on input A, `in2` on input B; write-tested on 2026-10-19 (one band, restored). Not exposed (see [[EQ]]) | [measured] |
| Address patterns | `*` and `?` work in any position; at the leaf level they return only leaves, not sub-containers (`{"audio":{"out":{"*":null}}}` returns every leaf of `audio/out`, but not `eq2`), while `{"audio":{"*":{"level":null}}}` returns `level` of every output. No match returns `{}`. `osc/feature/pattern` is `"*?"` | [measured] |
| Transaction id | `osc/xid` (number or string) is echoed in the same line as the answer | [measured] |
| Ping / version | `osc/ping` answers `null`; `osc/version` is `"1.1"` | [measured] |
| Subscriptions (`osc/state/subscribe`) | `osc/feature/subscription` is `true`. A subscription is acknowledged with an echo, followed by one initial notification per address; changing values then notify about 5 times per second, unchanging ones only initially. The default lifetime is about 10 s and ends silently (no termination message). `lifetime` and `max` are honoured; `count` limits the stream but not exactly (5 gave 7 notifications); `min` showed no visible effect; re-sending renews the lifetime; `{"#":{"cancel":true}, <address>}` cancels. An unknown address gives error 210 with `failed_addresses` 454; a pattern lists the sub-containers as failed (406). Measured on both models with the same results. A subscription belongs to its connection [Sennheiser] | [measured], [Sennheiser] |
| Pitfall: duplicate `"osc"` key | One reply line can carry two top-level `"osc"` members (e.g. error 210 plus the subscription echo, seen on both models); standard JSON parsers keep only the last one. The integration sends neither xid nor subscriptions, and a single get carries only one `osc` | [measured], [code] |

See also: [[Home]] · [[SSC-Protocol]] · [[SSC-Paths]] · [[EQ]]
