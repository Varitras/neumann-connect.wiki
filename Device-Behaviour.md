# Device Behaviour

How the speakers behave in operation, as far as it is known. Tested hardware: **KH 120 II** (firmware `1_7_3`) and **KH 750 DSP** (firmware `2_1_2`; it reports its product as `KH 750`). KH 80 DSP and KH 150 are **not tested on hardware** (see [[Limits-and-Untested]]).

Source marks **[measured]**, **[code]**, **[khtool]**, **[manual]**: see the legend on [[Home]].

## Overview

| Topic | Behaviour | Source |
|---|---|---|
| Standby | The speaker does not answer SSC at all (no TCP connection). It looks exactly like a powered-off speaker. Seen on KH 120 II and KH 750. | [measured] |
| Standby | Standby switches off the network interface, signal processing and amplifiers (KH 120 II/KH 150 and KH 750 DSP manuals). | [manual] |
| Wake-up | Standby ends when a strong enough input signal arrives; return to playback takes about 5 s. | [manual] |
| Settings persistence | KH 120 II and KH 750 keep their last settings through power-off and network disconnect. | [manual] |
| Explicit save | `device/save_settings` answers 404 on KH 120 II and KH 750. | [measured] |
| Explicit save (KH 80) | KH 80 needs `{"device":{"save_settings":true}}` for changes to survive a power cycle. Not tested on hardware. | [khtool] (issue tracker: maintainer statement, khtool issue 5) |
| Several connections | Simultaneous TCP connections to one speaker are served: two on a KH 120 II, three on a KH 750; the first keeps working after the others open and after they close. With the integration connected, 3 more connections per speaker were accepted and the next one timed out at connect: probably 4 per speaker (see [[SSC-Protocol]]). | [measured], [code] |
| Answer time | One leaf query: 1–47 ms (mean 19 ms), always exactly one line. | [measured] |
| Push updates | The speakers support subscriptions (`osc/state/subscribe`); the integration does not use them and polls instead (see [[Limits-and-Untested]]). | [measured], [code] |

## Standby and wake-up

| Aspect | Detail | Source |
|---|---|---|
| SSC in standby | No answer, no connection - not merely rejected requests. Both tested models. | [measured] |
| Entities in standby | Become *unavailable*; this is expected, not an error. | [code] |
| Log | One info line when the speaker drops out and one when it is back - no error entries. | [code] |
| Recovery | A running entry keeps polling every 30 s and recovers on the first successful poll after wake-up. | [code], [measured] |
| Wake trigger | Sufficient input signal; about 5 s until playback resumes. | [manual] |
| Auto standby (KH 750) | Switched on and off only with the AUTO STANDBY switch on the back [manual]; `device/standby/enabled` and `ui/auto_standby` (`ON`/`OFF`) both follow the switch: with the switch on OFF they read `false` / `OFF`; back on ON, `ui/auto_standby` read `ON` at once, while `device/standby/enabled` still read `false` and read `true` about 5 s later; an untouched second KH 750 stayed `true` / `ON` [measured]. This explains why both refuse writes; writing the current value of `ui/auto_standby` answered 405 [measured]. With the switch on ON, the subwoofer goes to standby after 90 min without input signal; the delay and the standby signal level can be changed over the network [manual]: `device/standby/auto_standby_time` (1–240 min) and `device/standby/level` (threshold, −80 to −55 dBu) [measured]. On firmware `2_1_2`, LOCAL mode (CONTROL MODE switch) reports 19 min [measured]; the manual's 90 min (edition 02/21) may describe older firmware. The owner recalls a firmware update shortening the time (owner recollection, not verified). | [manual], [measured] |
| Auto standby (KH 120 II) | Analog input: standby when the reproduced level stays below a threshold; digital inputs: without digital clock or with a muted digital signal; wakes when a digital signal is present [manual]. With CONTROL on Local the delay is fixed at 90 min and the threshold is internal [manual]. With CONTROL on Network both are set over the network: `device/standby/auto_standby_time` (1–240 min) and `device/standby/level` (threshold, −80 to −55 dBu) [measured], [manual]. What a KH 120 II reports over SSC in Local mode is not tested on hardware; the LOCAL measurements below are from the KH 750. | [manual], [measured] |

### Standby paths

| Path | Meaning | KH 120 II | KH 750 | Source |
|---|---|---|---|---|
| `device/standby/enabled` | Auto standby on/off | read and write | read, follows the AUTO STANDBY switch [measured]; write refused (on/off is the switch [manual]) | [measured], [manual] |
| `device/standby/auto_standby_time` | Delay, 1–240 min | read and write | read and write | [measured] |
| `device/standby/level` | Threshold, −80 to −55 dBu | read and write | read and write | [measured] |

"Write" here means CONTROL / CONTROL MODE on NETWORK. With the KH 750 on LOCAL, writes are refused with 401 and `auto_standby_time` reads 19 instead of the network value (see [Control mode](#control-mode-local--network)) [measured].

## Reboot and firmware restart

| Aspect | Detail | Source |
|---|---|---|
| Reboot while Home Assistant runs | A few poll cycles fail, then polling picks up again; the config entry is not reloaded. | [code] |
| Firmware version shown | Re-read at every setup of the entry; after a firmware update during operation it stays stale until the entry is reloaded or Home Assistant restarts. | [code] |
| Firmware update duration | About 10 s per KH 120 II, about 1.5 min per KH 750 DSP (update via Neumann's own software). | [manual] |
| Reboot duration over SSC | Not tested on hardware. | - |

## Factory reset

Two-press confirmation and the KH 80 DSP switch sequence: [[Troubleshooting]].

| Aspect | Detail | Source |
|---|---|---|
| SSC command | Write `FACTORY_DEFAULTS` to `device/restore`. | [code] |
| Reading `device/restore` | Returns an empty string. | [measured] |
| Lost reply | The integration treats a missing reply as "reset may have run" (a reset is expected to reboot the device) and discards all cached values. | [code] |
| Device reaction to an SSC-triggered reset | Not tested on hardware. | - |
| Manual reset, KH 120 II / KH 150 | Power on; while booting (logo red), toggle the CONTROL switch up and down until the logo is white for a few seconds; it then flashes red quickly for a few seconds and returns to white. | [manual] |
| Manual reset, KH 750 DSP | Power on; while booting (power LED red), toggle the AUTO STANDBY switch until the LED is green for a few seconds; the LED then flashes red while defaults are applied and finally turns green. | [manual] |

## Settings persistence

| Model | Behaviour | Source |
|---|---|---|
| KH 120 II | Keeps last saved settings when switched off, unplugged or disconnected from the network. `device/save_settings` is 404. | [manual], [measured] |
| KH 750 DSP | Keeps its settings when disconnected from network or power. `device/save_settings` is 404. | [manual], [measured] |
| KH 80 DSP | Needs an explicit `device/save_settings`; the integration sends it to the KH 80 only, after every accepted change (except Identify), once per restore and once per EQ reset. A 404 answer is ignored. Not tested on hardware. | [khtool] (issue tracker), [code] |
| Other models | Not measured. | - |

## Control mode LOCAL / NETWORK

| Aspect | Detail | Source |
|---|---|---|
| SSC leaf | `ui/control_mode`, values `NETWORK` / `LOCAL`; answers a get on both models. | [code], [measured] |
| Who sets it | The switch on the back (CONTROL on the KH 120 II, CONTROL MODE on the KH 750) selects Local or Network. | [manual] |
| Rear switch in LOCAL | The speaker ignores network commands; only the rear-panel controls work. | [manual] |
| LOCAL over SSC | `ui/control_mode` reads `LOCAL` with the switch on LOCAL and `NETWORK` with it on NETWORK. **Reads** keep working: every path read in LOCAL mode answered, so entities stay available. **Writes** are refused with 401 `authorisation needed`, even one that sends back the current value (`audio/out/mute` `false`). **Values change:** the device uses its local settings instead of the network configuration: `audio/out/level` read 96.0 (100.0 on NETWORK) and `device/standby/auto_standby_time` 19 (60 on NETWORK); `device/standby/countdown` read 19 (audio was playing, so it was not counting down). Back on NETWORK, `ui/control_mode` read `NETWORK`, the time 60 and the level 100.0 again, and the same mute write was accepted (echo). Measured on the KH 750; KH 120 II not tested. | [measured] |
| Rear switch in NETWORK | Rear-panel controls marked with * are ignored; without an active controlling software the last network configuration is used. | [manual] |
| Writing over SSC | Refused: writing the current value `NETWORK` answered 405 "method not allowed" on both models, although `osc/limits` flags the field writeable. The mode follows the switch (see above), so it cannot be set over SSC. | [measured] |
| Integration | Exposes it as a read-only diagnostic sensor *Control mode* (NETWORK / LOCAL), enabled by default; a backup restore does not write it. The select of earlier versions is removed from the entity registry at setup. | [code] |

## Connections and timing

| Aspect | Detail | Source |
|---|---|---|
| Parallel connections | Simultaneous connections are answered (two tested on a KH 120 II, three on a KH 750); a lingering socket blocks nothing while a slot is free. With the integration's own connection open, a 4th extra connection timed out at connect on both models (no refusal), so probably 4 per speaker. On the KH 750, requests sent on two connections at the same time were each answered on their own connection (20 of 20 pairs, 17–80 ms). | [measured] |
| Leaf answer time | 1–47 ms, mean 19 ms, exactly one line per answer. | [measured] |
| Full KH 750 slow cycle (54 paths) | 1.55 s. | [measured] |
| Full backup | KH 120 II, 37 paths: about 1.0 s. KH 750, 89 paths: about 2.5 s. | [measured] |
| Client timeouts | Connect/response timeout 3.0 s. Every request names the reply path it waits for (the leaf for a get or set, `osc/schema` / `osc/limits` for discovery), and reading stops as soon as that path or an `osc/error` has arrived. The 0.4 s settle window only applies while an answer is still incomplete, e.g. on a firmware that splits a reply across lines. | [code] |
| Error replies | Arrive as one line like a value, with the error code nested in the request's address tree (see [[Limits-and-Untested]]). | [measured] |
| Device discovery button (schema walk) | KH 120 II: 3.4 s for 64 schema paths; KH 750: 7.4 s for 143 (all typed leaves plus the untyped `osc` nodes). Before 1.19.1 every reply sat out the full 0.4 s settle window, so the walk stopped at its 30 s limit after 50 paths. | [measured], [code] |
| Poll schedule | Every 30 s, cycle limit 25 s; slow paths every 10th cycle (per-path rates in [[SSC-Paths]]). | [code] |

See also: [[SSC-Protocol]] · [[SSC-Paths]] · [[Troubleshooting]] · [[Limits-and-Untested]]
