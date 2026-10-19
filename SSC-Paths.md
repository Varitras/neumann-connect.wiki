# SSC Paths

Every SSC path the integration reads or writes, plus the paths that were probed on real hardware. Hardware results come from two models only: **KH 120 II** (firmware `1_7_3`) and **KH 750 DSP** (firmware `2_1_2`, reports its product as `KH 750`), two units of each. KH 80 DSP and KH 150 are **not tested on hardware**.

## Legend

Source marks **[measured]**, **[code]**, **[khtool]**, **[manual]** are defined on [[Home]]. On this page:

| Mark / cell | Meaning |
|---|---|
| **[measured]** | "write yes / write no" cells are write tests; "read yes" is a `get` probe. Types, ranges, units, options and `const` come from the device's own `osc/schema` and `osc/limits` answers plus the type of the actual reply |
| **[khtool] (source code / issue tracker)** | taken from the khtool repository; used only where no own measurement exists |
| yes / no | result of a measurement [measured] |
| used [code] | the integration writes this path; the write is not recorded as a separate hardware write test |
| not tested | not tested on hardware |
| – | does not apply to this model (not in that model's own schema, no entity) |

Every typed leaf in the device's own schema answers a `get`: 52 on the KH 120 II, 131 on the KH 750. The 12 untyped `osc/*` protocol nodes are excluded; see the protocol table. Both units of a model answer identically in status, type and length, every reply type matches the schema type, and no number lies outside the device's own min/max [measured].

The `writeable` flag in `osc/limits` is **not reliable**: all 17 fields measured as not writable (7 on the KH 120 II, 10 on the KH 750) are flagged `writeable` there [measured]. Only a write test decides.

Poll rates [code]: **fast** = every cycle (30 s); **slow** = every 10th cycle (5 min), cached in between; **setup** = read once when the entry is set up; **none** = never polled.

Error replies [measured]: the `[code, {"desc": text}]` pair sits inside the request's address tree under `osc/error`, e.g. `{"osc":{"error":[{"audio":{"out":{"dimm":[404,{"desc":"address not found"}]}}}]}}`. `404` = unknown path, with the pair at the first missing node; for a container query at the container; for an unknown leaf inside a bundle at the leaf's parent (e.g. `audio/out`, not `dimm`). `401` = set while the KH 750's CONTROL MODE switch is on LOCAL; `405` = set on a field that cannot be written; `406` = set with a value of the wrong type, or out of range on `ui/logo/brightness`; all three sit at the leaf; `454` = malformed `osc/schema` / `osc/limits` request. No `400` was seen in any probe of 2026-10-17. A message with several leaves is answered partially: existing leaves are answered or applied, the rest come back as errors in the same line [measured]. The integration still sends one leaf per message so every reply stays unambiguous; that is a design choice, not a device limit [code]. Details: [[SSC-Protocol]].

## Protocol (`osc/*`)

Rows marked [measured] were probed on one unit of each model, with the same answer on both models.

| Path | Use by the integration | KH 120 II | KH 750 | Source |
|---|---|---|---|---|
| `osc/error` | read from every reply; the first `[int, {...}]` pair anywhere in the tree gives code and text | present in error replies, pair nested in the address tree | same | [measured], [code] |
| `osc/schema` | discovery button, walked level by level, best effort | answered: one level as a list, containers `{}`, leaves `null` | answered, same form | [measured], [code] |
| `osc/limits` | discovery button, one request per leaf, best effort | answered: a list with one dict (always `type`; depending on the leaf `desc`, `units`, `min`, `max`, `inc`, `option`, `count`, `length`, `const`, `subscr`, `writeable`) | answered, same form | [measured], [code] |
| `osc/version` | not used | `"1.1"` | `"1.1"` | [measured] |
| `osc/ping` | not used | `null` | `null` | [measured] |
| `osc/xid` | not used | echoed in the same reply line as the answer (numbers and strings) | same | [measured] |
| `osc/feature/pattern` | not used | `"*?"` | `"*?"` | [measured] |
| `osc/feature/subscription` | not used | `true` | `true` | [measured] |
| `osc/state/subscribe` | not used | subscriptions work (see below) | same | [measured] |
| `osc/state/auth/access` | not used | read yes (String) | read yes (String) | [measured] |
| `osc/state/subscribe_reserve` | not used | read yes (Number) | read yes (Number) | [measured] |
| `osc/feature/timetag`, `osc/feature/baseaddr`, `osc/state/prettyprint` | not used | `false` each | `false` each | [measured] |

Malformed introspection requests (`[null]`, `[{}]`, `osc/limits` without a list) answer `454` "parameter address not found"; `{}` instead of `null` answers `406`; the pair sits under `osc/schema` or `osc/limits` [measured].

Discovery button: since integration 1.19.1 each `osc/schema` and `osc/limits` request returns as soon as the requested reply path arrives [code]. The full tree then took 3.4 s on a KH 120 II and 7.4 s on a KH 750 [measured]. Before, every reply waited a fixed 0.4 s settle window, and the walk stopped at its own 30 s limit with only part of the tree [measured], [code].

## Identity

| Path | Type | Values | KH 120 II | KH 750 | Poll | Entity / use | Source |
|---|---|---|---|---|---|---|---|
| `device/identity/product` | String, const | `KH 120 II` / `KH 750` | read yes | read yes | setup | device model | [measured], [code] |
| `device/identity/vendor` | String, const | `Georg Neumann GmbH` | read yes | read yes | setup (config flow) | device manufacturer, Neumann check | [measured], [code] |
| `device/identity/serial` | String, const | – | read yes | read yes | setup | config entry unique ID | [measured], [code] |
| `device/identity/version` | String, const | `major_minor_patch`, e.g. `1_7_3`, `2_1_2` | read yes | read yes | setup | firmware version (device info) | [measured], [code] |
| `device/identity/hw_version` | Number (integer), read-only, **not** const | – | read yes | read yes | slow | sensor *Hardware version* | [measured], [code] |

## Standby

| Path | Type | Range / values | Unit | KH 120 II | KH 750 | Poll | Entity | Source |
|---|---|---|---|---|---|---|---|---|
| `device/standby/enabled` | Boolean | – | – | read yes, **write yes** | read yes (follows the AUTO STANDBY switch), **write no** (`osc/limits` flags it writeable) | fast | KH 120 II: switch *Auto standby*; KH 750: binary sensor *Auto standby* | [measured], [code] |
| `device/standby/auto_standby_time` | Number (integer) | 1–240 | min | read yes, write yes | read yes, write yes | fast | number *Auto standby time* | [measured], [code] |
| `device/standby/level` | Number (integer) | −80 to −55 | dBu | read yes, write yes | read yes, write yes | fast | number *Standby threshold level* | [measured], [code] |
| `device/standby/countdown` | Number (integer) | 0–240 | min | read yes | read yes | fast | sensor *Standby countdown* (disabled by default) | [measured], [code] |

"write yes" applies with the CONTROL / CONTROL MODE switch on NETWORK. With a KH 750 on LOCAL, writes are refused with `401` and `auto_standby_time` read 19 instead of the 60 set over the network (KH 120 II not tested; see [[Device-Behaviour]]) [measured].

A speaker in standby does not answer SSC at all (both models) [measured]. Its entities become unavailable and recover on the first successful poll after wake-up [code]. See [[Device-Behaviour]].

## Outputs (`audio/out*`) and inputs (`audio/in/*`)

| Path | Type | Range / values | Unit | KH 120 II | KH 750 | Poll | Entity | Source |
|---|---|---|---|---|---|---|---|---|
| `audio/out/level` | Number (float) | 0–120 (entity step 0.5) | dB SPL | read yes, write used [code] | read yes, write used [code] | fast | number *Output level* | [measured], [code] |
| `audio/out/delay` | Number (integer) | 0–5760 (KH 120 II), 0–1000 (KH 750) | samples at 1/48 kHz | read yes, **write yes** | read yes, **write yes** | fast | number *Delay* | [measured], [code] |
| `audio/out/mute` | Boolean | – | – | read yes, **write yes** | read yes, **write yes** | fast | switch *Mute* | [measured], [code] |
| `audio/out/phaseinversion` | Boolean | – | – | read yes, write yes | **404** | fast (non-subwoofer models) | switch *Phase invert* (non-subwoofer models) | [measured], [code] |
| `audio/out/label` | String, const | e.g. `SUBWOOFER` | – | – | read yes | slow | sensor *Output label* | [measured], [code] |
| `audio/out5/level`, `audio/out5/mute` | Number / Boolean | as `audio/out` | – | **404** (not used) | **404** on `2_1_2`; firmware 1.2.x **not tested** (see below) | fast, only when detected | same entities as `audio/out/level` and `audio/out/mute` | [measured], [code], [khtool] (source code) |
| `audio/out1/level`, `audio/out2/level` | Number (float) | 0–120 (entity step 0.5) | dB SPL | – | read yes, write used [code] | fast | numbers *Output 1 level*, *Output 2 level* (disabled by default) | [measured], [code] |
| `audio/out1/delay`, `audio/out2/delay` | Number (integer) | 0–1000 | samples at 1/48 kHz | – | read yes, write used [code] | fast | numbers *Output 1 delay*, *Output 2 delay* (disabled by default) | [measured], [code] |
| `audio/out1/mute`, `audio/out2/mute` | Boolean | – | – | – | read yes, write used [code] | fast | switches *Output 1 mute*, *Output 2 mute* (disabled by default) | [measured], [code] |
| `audio/out1/label`, `audio/out2/label` | String, const | `OUT1`, `OUT2` | – | – | read yes; exposed read-only [code] | slow | sensors *Output 1 label*, *Output 2 label* (disabled by default) | [measured], [code] |
| `audio/out1/loudspeaker`, `audio/out2/loudspeaker` | String | `UNKNOWN`, `NEUMANN KH-80`, `NEUMANN KH-120`, `NEUMANN KH-310`, `NEUMANN KH-420` | – | – | read yes (`UNKNOWN` = no loudspeaker assigned); exposed read-only [code] | slow | sensors *Output 1 loudspeaker*, *Output 2 loudspeaker* (disabled by default) | [measured], [code] |
| `audio/in/interface` | String | `ANALOG ONLY`, `DIGITAL ONLY`, `DIGITAL DISCARDS ANALOG` | – | read yes, **write yes** | read yes, **write yes** | slow | select *Input interface* | [measured], [code] |
| `audio/in/current_input` | String, read-only | e.g. `ANALOG INPUT` | – | read yes | read yes | slow | sensor *Current input* | [measured], [code] |
| `audio/digital_bypass` | Boolean | – | – | – | read yes | slow | binary sensor *Digital bypass* | [measured], [code] |

The `audio/out/delay` and `audio/out/mute` write tests wrote back the value just read; the device echoed it [measured]. Out of range, the KH 750 clamps a delay set to its limit: `2000` was echoed and read back as `1000`, `-5` as `0` [measured]. The KH 120 II delay was not tested out of range.

### KH 750: `audio/out` or `audio/out5`

On firmware `2_1_2` the KH 750 keeps level and mute in `audio/out`; `audio/out5/level` and `audio/out5/mute` answer `404` [measured]. According to khtool's source code, KH 750 firmware 1.2.x (the only version named is 1.2.4) keeps them in `audio/out5` ([khtool] (source code), **not tested on hardware**). At setup the integration switches level and mute to `audio/out5` only if `audio/out/level` answers `404` **and** `audio/out5/level` answers a finite number; anything else keeps `audio/out`. Delay always stays in `audio/out`. Entities and backups always use the `audio/out` name, so a backup can be restored across both layouts [code].

## Front and rear panel settings (`ui/*`)

| Path | Type | Range / values | Unit | KH 120 II | KH 750 | Poll | Entity | Source |
|---|---|---|---|---|---|---|---|---|
| `ui/logo/brightness` | Number (integer) | 0–125 | % | read yes, write used [code]; out of range (`200`, `-10`) refused with `406`, value unchanged [measured] | – | fast | number *Logo brightness* | [measured], [code] |
| `ui/input_gain` | Number (float) | −15 to 0 | dB | read yes, **write no** | – | slow | sensor *Input gain* | [measured], [code] |
| `ui/input_select` | String | `MONO`, `AES3 R`, `AES3 L`, `ANALOG` | – | read yes, **write no** | – | slow | sensor *Input select* | [measured], [code] |
| `ui/bass_gain` | String of digits | `-6`, `-4`, `-2`, `0` | dB | read yes, **write no** | – | slow | sensor *Bass gain* | [measured], [code] |
| `ui/mid_gain` | String of digits | `-6`, `-4`, `-2`, `0` | dB | read yes, **write no** | – | slow | sensor *Mid gain* | [measured], [code] |
| `ui/treble_gain` | String of digits | `-2`, `-1`, `0`, `1` | dB | read yes, **write no** | – | slow | sensor *Treble gain* | [measured], [code] |
| `ui/output_level` | String of digits | `94`, `100`, `108`, `114` | dB SPL at 1 m for 0 dBu | read yes, **write no** | – | slow | sensor *Output level (SPL)* | [measured], [code] |
| `ui/control_mode` | String | `NETWORK`, `LOCAL` | – | read yes, **write no** (`405`) | read yes, **write no** (`405`) | fast | sensor *Control mode* (diagnostic) | [measured], [code] |
| `ui/bass_management` | String | `DISABLED`, `ACTIVE` | – | – | read yes, **write no** | slow | sensor *Bass management* | [measured], [code] |
| `ui/channel_b_input_mode` | String | `LFE-Mode II (>80Hz -> Output B)`, `LFE-Mode I (<120Hz)`, `Ext.BM LFE (fullrange)`, `STEREO (right)` | – | – | read yes, **write no** | slow | sensor *Channel B input mode* | [measured], [code] |
| `ui/subwoofer_input_gain` | Number (float) | −12 to 2 | dB | – | read yes, **write no** | slow | sensor *Subwoofer input gain* | [measured], [code] |
| `ui/subwoofer_low_cut` | Number (float) | −12 to 0 | dB | – | read yes, **write no** | slow | sensor *Subwoofer low cut* | [measured], [code] |
| `ui/subwoofer_output_level` | String of digits | `94`, `100`, `108`, `114` | dB SPL at 1 m for 0 dBu | – | read yes, **write no** | slow | sensor *Subwoofer output level* | [measured], [code] |
| `ui/subwoofer_phase` | String of digits | `0`, `-45`, `-90`, `-135` | degree | – | read yes, **write no** | slow | sensor *Subwoofer phase* | [measured], [code] |
| `ui/subwoofer_phase_inversion` | String of digits | `0`, `-180` | degree | – | read yes, **write no** | slow | sensor *Subwoofer phase inversion* | [measured], [code] |

Every `ui/*` field measured as not writable is flagged `writeable` in the device's own `osc/limits`, yet a set is refused; where the reply was recorded it was `405`: `ui/input_gain` on the KH 120 II, `ui/bass_management` and `ui/auto_standby` on the KH 750, `ui/control_mode` on both [measured]. The values carry no unit suffix on the wire [measured].

`ui/control_mode`: writing its current value `NETWORK` answered `405` "method not allowed" on both models, so the field is read-only over SSC [measured]. On the KH 750 it reads `LOCAL` or `NETWORK` according to the switch position, so the mode follows the switch and cannot be set over SSC; in LOCAL the device still answers reads but refuses writes with `401` (KH 120 II not tested; see [[Device-Behaviour]]) [measured]. Both manuals describe a switch on the back (CONTROL on the KH 120 II, CONTROL MODE on the KH 750) that selects Local or Network, so the mode is set by that switch [manual]. The integration exposes the field as a read-only diagnostic sensor; a restore does not write it [code]. `ui/logo/brightness` is not in the KH 750's own schema [measured] and is not polled there [code]; its behaviour on the KH 750 is not tested on hardware.

## Device

| Path | Type | Range / values | Unit | KH 120 II | KH 750 | Poll | Entity | Source |
|---|---|---|---|---|---|---|---|---|
| `device/name` | String | max. 52 characters | – | read yes, write used [code] | read yes, write used [code] | slow | text *Device name* (disabled by default) | [measured], [code] |
| `device/identification/visual` | Boolean | – | – | read yes, write used [code] | read yes, write used [code] | fast | switch *Identify* | [measured], [code] |
| `device/restore` | String | `""`, `FACTORY_DEFAULTS` | – | read returns an empty string | read returns an empty string | none | button *Restore factory defaults* (disabled by default; second press 2–30 s after the first) | [measured], [code] |
| `device/save_settings` | Boolean | `true` | – | **404** | **404** | none | no entity | [measured], [code] |
| `device/temperature` | Number (integer) | 0–500 | K (shown in °C) | – | read yes | fast | sensor *Device temperature* | [measured], [code] |

- `device/identification/visual`: after a set the device keeps flashing for several minutes [measured], which is why Identify is a switch and not a button [code].
- `device/save_settings`: according to a statement by the khtool maintainer in the khtool issue tracker, only the KH 80 needs an explicit save for changes to survive a power cycle ([khtool] (issue tracker); **not tested on hardware**). The integration sends it only to `KH 80` / `KH 80 DSP`: after each accepted write except Identify, once per EQ reset and once per backup restore (not after a factory reset). A `404` reply means "nothing to save" [code].

## Meters and warnings

| Path | Type | Range / values | Unit | KH 120 II | KH 750 | Poll | Entity | Source |
|---|---|---|---|---|---|---|---|---|
| `m/in/level` | Number list, 2 values (one per input channel) | −160 to 6 | dB | read yes | read yes | fast | sensor *Input level (live)* | [measured], [code] |
| `m/in/clip` | Boolean list, 2 values | – | – | read yes | read yes | fast | binary sensor *Input clipping* (on if any channel clips) | [measured], [code] |
| `m/out/level` | Number list, 3 values (A, B, subwoofer per the device's description) | −160 to 6 | dB | – | read yes | fast | sensor *Output level (live)* (disabled by default) | [measured], [code] |
| `m/out/clip` | Boolean list, 3 values | – | – | – | read yes | fast | binary sensor *Output clipping* (disabled by default) | [measured], [code] |
| `warnings` | list with 1 string (the schema says String) | `["NO_WARNING"]` when fine | – | read yes | read yes | fast | binary sensor *Warning* (on for anything other than `NO_WARNING`) | [measured], [code] |

Meters and the standby countdown are left out of backups [code].

## EQ

Each EQ container has six leaves. Each leaf is an array with one entry per band.

| Leaf | Type [measured] | Range / values [measured] | Unit [measured] | Poll [code] | Entity [code] |
|---|---|---|---|---|---|
| `enabled` | Boolean | – | – | slow | switch *{container} enabled* (writes the whole array; on if any band is on) |
| `gain` | Number (float) | −99 to 24 | dB | none | set to 0 by button *{container}: reset to flat* |
| `boost` | Number (float) | −99 to 24 | dB | none | set to 0 by button *{container}: reset to flat* |
| `frequency` | Number (float) | 10–24000 | Hz | none | – (backup only) |
| `q` | Number (float) | 0.1–16 | – | none | – (backup only) |
| `type` | String | `PARAMETRIC`, `LOSHELF`, `HISHELF`, `LOWPASS`, `HIGHPASS`, `BANDPASS`, `NOTCH`, `ALLPASS`, `HI6DB`, `LO6DB`, `INVERSION` | – | none | – (backup only) |

| Model | Containers | Bands | Source |
|---|---|---|---|
| KH 120 II | `audio/out/eq2` | 10 | [measured], [code] |
| KH 120 II | `audio/out/eq3` | 20 | [measured], [code] |
| KH 750 | `audio/out/eq2`, `audio/out/eq3`, `audio/out1/eq2`, `audio/out1/eq3`, `audio/out2/eq2`, `audio/out2/eq3` | 10 each | [measured], [code] |
| KH 750 | `eq1/in1`, `eq1/in2` under `audio/out`, `audio/out1`, `audio/out2` (crossover) | 2 each | [measured]; not used by the integration [code] |

All six leaves answer in every container on both models [measured]. A query on the container itself (`audio/out/eq2`) answers `404` at the container [measured]. Details and the crossover values: [[EQ]]. Writing the current value back to each of the six leaves of `audio/out/eq2` was accepted and echoed on both models [measured]; the integration writes `enabled`, `gain` and `boost`, and a restore writes all six [code]. `gain` acts on every frequency while the band is on, `boost` is the filter's height, and a one-band write (`null` elsewhere) changes only that band (see [[EQ]]) [measured].

## Paths that answer 404

Every path below was rejected on all four units (two per model) in the 2026-10-17 probe [measured]. The `404` code itself is recorded where a raw reply or an earlier probe holds it.

| Path | Answers 404 on | In the device's own schema? | Source |
|---|---|---|---|
| `audio/out/eq1/<leaf>`, `audio/out1/eq1/<leaf>`, `audio/out2/eq1/<leaf>` | KH 750 (`2_1_2`); KH 120 II has no `eq1` | KH 750: **yes**, but one level deeper: `eq1/in1` and `eq1/in2` with 2 bands each, which do answer | [measured] |
| `audio/out5/level`, `audio/out5/mute` | KH 120 II and KH 750 (the `404` sits at `out5`, the first missing node) | no | [measured] |
| `audio/out/dimm` | KH 120 II and KH 750 | no | [measured] |
| `device/save_settings` | KH 120 II and KH 750 | no | [measured] |
| `audio/out/phaseinversion` | KH 750 | no (the KH 120 II has it and answers) | [measured] |
| `device/identity/hw_revision`, `device/identity/manufacturer` | KH 120 II and KH 750 | no | [measured] |
| `audio/out/eq2/bypass`, `audio/out/eq2/order` | KH 120 II and KH 750 | no | [measured] |

No typed leaf the device's own schema lists answers `404` [measured]. The integration does not use `eq1` [code].

## Listed in the schema, not used by the integration

These leaves are in the device's own schema. The non-`osc` rows answer a `get` on both units of each model [measured]; the `osc/*` nodes were probed on one unit per model. The integration does not read or write them [code]. Writes are **not tested on hardware**, except `ui/auto_standby` (refused, see below).

| Path | Model | Measured reply and `osc/limits` details |
|---|---|---|
| `audio/out*/mute_persist` | both (`out1`, `out2` on KH 750 only) | Boolean |
| `audio/out*/mixer/levels` | both (`out1`, `out2` on KH 750 only) | list of 2 floats, −100 to 0 dB |
| `audio/out*/eq1/in1/*`, `audio/out*/eq1/in2/*` | KH 750 | crossover, 2 bands per leaf (see [[EQ]]) |
| `ui/auto_standby` | KH 750 | String `OFF` / `ON`, flagged writeable; writing its current value (`ON`) answered `405`, so it is read-only; follows the AUTO STANDBY switch [measured] |
| `device/update/enable`, `device/update/startover` | both | Boolean |
| `device/auth/exclusive`, `device/system` | both | String, max. 64 characters, flagged writeable |
| `device/time`, `device/timeprecision` | both | Number (integer), const |
| `device/network/ether/macs` | both | a single String (not a list), const; carries the MAC address |
| `osc/*` other than `osc/error`, `osc/schema`, `osc/limits` | both | see the protocol table above |

### Measured, not used: address patterns, transaction id, subscriptions

All of these work on both models but are not used by the integration [measured], [code].

- **Address patterns** (`*` and `?`): `{"audio":{"out":{"*":null}}}` returns every leaf directly under `audio/out` in one line; sub-containers such as `eq2` are not included. `out?` matches `out1` / `out2`. No match answers `{}`, not an error [measured].
- **`osc/xid`**: a request carrying `{"osc":{"xid":4711}}` gets its answer plus `"osc":{"xid":4711}` in the same line; strings work too [measured].
- **Subscriptions** (`osc/state/subscribe`), measured on both models with the same results [measured]:
  - the request is echoed, then one initial notification per address follows;
  - changing values notify about 5 times per second; a value that does not change sends only the initial notification;
  - the default lifetime is about 10 s, after which notifications stop silently (no `310` message arrives);
  - `lifetime` and `max` are honoured (`max` 1000 ms gives one notification per second); `count` limits the stream but not exactly (5 gave 7 notifications); `min` had no visible effect;
  - re-sending the same subscription resets the lifetime;
  - `{"#":{"cancel":true}, <address>}` ends it;
  - an unknown address answers `210` "partial success" with `failed_addresses` (code `454`); a pattern subscribes the leaves and lists the sub-containers as failed (`406`; `mixer`, `eq2`, `eq3`, plus `eq1` on the KH 750).
- **Pitfall:** a reply line can carry two top-level `"osc"` keys, e.g. a `210` error plus the subscription echo. Standard JSON parsers keep only the last one, so the error is lost [measured].

See also: [[SSC-Protocol]] · [[EQ]] · [[Device-Behaviour]] · [[Limits-and-Untested]]
