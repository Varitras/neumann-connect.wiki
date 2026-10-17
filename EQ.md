# EQ

The speakers have parametric EQs organised in **containers**. Each container holds a fixed number of **bands**, and each parameter is stored as one array with one entry per band. The integration reads and writes these arrays over SSC.

Source marks **[measured]**, **[code]**, **[khtool]**, **[manual]**: see the legend on [[Home]]. Tested hardware: KH 120 II firmware `1_7_3`, KH 750 DSP firmware `2_1_2`, two units of each. Ranges, units and filter types on this page are what the speakers report about themselves via `osc/limits`; value types and array lengths come from reading every leaf.

## Structure

A container lives under an output path, e.g. `audio/out/eq2`. Below it there are six leaves. Each leaf is an array with one entry per band.

| Leaf | Value type | Range / options | Source |
|---|---|---|---|
| `enabled` | Boolean | – | [measured] |
| `gain` | float, dB | -99 … 24 | [measured] |
| `boost` | float, dB | -99 … 24 | [measured] |
| `frequency` | float, Hz | 10 … 24000 | [measured] |
| `q` | float | 0.1 … 16 | [measured] |
| `type` | string | `PARAMETRIC`, `LOSHELF`, `HISHELF`, `LOWPASS`, `HIGHPASS`, `BANDPASS`, `NOTCH`, `ALLPASS`, `HI6DB`, `LO6DB`, `INVERSION` | [measured] |

- All six leaves exist as per-band arrays in every EQ container of both models, with the types above [measured].
- Both models report the same ranges and filter types for every EQ container, including the KH 750 crossover [measured].
- Every value read was inside the reported range [measured].
- `bypass` and `order` do not exist: `audio/out/eq2/bypass` and `audio/out/eq2/order` answer 404 `address not found` on both models [measured].
- All six leaves of `audio/out/eq2` accept a set on both models: the test wrote back each leaf's current value, and the device echoed it [measured]. Changing a value was not part of that test. The integration writes `enabled` (switch), `gain` and `boost` (reset) and all six on restore [code].

Request format, e.g. reading the `enabled` array of one container:

```json
{"audio":{"out":{"eq2":{"enabled":null}}}}
```

Asking for a container instead of a leaf does not return its leaves: the tested speakers answered the container queries `{"device":null}` and `{"audio":{"out":{"eq2":null}}}` with 404 at the container, on both models [measured]. The integration asks for one leaf per message, which keeps every reply unambiguous; this is a design choice, not a device limit [code]. Error format and bundled messages: [[SSC-Protocol]].

## Layout per model

### KH 120 II

| Container | Bands | Source |
|---|---|---|
| `audio/out/eq2` | 10 | [measured], [code] |
| `audio/out/eq3` | 20 | [measured], [code] |

The KH 120 II has no `eq1`: `audio/out/eq1/enabled` is rejected, and the device's schema lists only `eq2` and `eq3` [measured].

### KH 750 DSP (reports itself as `KH 750`), firmware `2_1_2`

| Output | Container | Bands | Source |
|---|---|---|---|
| main output `out` | `audio/out/eq1/in1`, `audio/out/eq1/in2` (crossover) | 2 each | [measured] |
| main output `out` | `audio/out/eq2` | 10 | [measured], [code] |
| main output `out` | `audio/out/eq3` | 10 | [measured], [code] |
| output 1 `out1` | `audio/out1/eq1/in1`, `audio/out1/eq1/in2` (crossover) | 2 each | [measured] |
| output 1 `out1` | `audio/out1/eq2` | 10 | [measured], [code] |
| output 1 `out1` | `audio/out1/eq3` | 10 | [measured], [code] |
| output 2 `out2` | `audio/out2/eq1/in1`, `audio/out2/eq1/in2` (crossover) | 2 each | [measured] |
| output 2 `out2` | `audio/out2/eq2` | 10 | [measured], [code] |
| output 2 `out2` | `audio/out2/eq3` | 10 | [measured], [code] |

- Both KH 750 units gave the same results [measured].
- **`eq1` is the crossover, one level deeper.** `eq1` has no leaves of its own: `audio/out/eq1/enabled` answers 404 [measured]. Its leaves sit under `eq1/in1` and `eq1/in2`, 2 bands each, all six leaves [measured].
- Crossover settings read on both units (every band of `in1` and `in2` identical):

  | Output | `type` | `frequency` | `q` | `enabled` | `gain`, `boost` | Source |
  |---|---|---|---|---|---|---|
  | `out` | `LOWPASS` | 80 Hz | 0.7 | true | 0 | [measured] |
  | `out1`, `out2` | `HIGHPASS` | 80 Hz | 0.7 | true | 0 | [measured] |

- The crossover is not write-tested and not exposed by the integration [measured], [code].
- KH 80 DSP, KH 150 and other KH 750 firmware versions: not tested on hardware. Every model that is not a KH 750 gets the KH 120 II layout [code].

## What the integration exposes

Each `eq2`/`eq3` container gets two entities. Both are in the entity category "Configuration" and are enabled by default [code].

| Entity | Name | Behaviour | Source |
|---|---|---|---|
| Switch | `{container} enabled` | Writes the same value to every entry of the `enabled` array. Shows "on" when at least one band is enabled. | [code] |
| Button | `{container}: reset to flat` | Sets `gain` and then `boost` of every band to `0.0`. | [code] |

Container names all start with "EQ" (e.g. "EQ2 Main output", "EQ3 Output 1"). This keeps them together when the configuration list is sorted alphabetically [code].

Entity count: 4 on the KH 120 II (2 containers) and 12 on the KH 750 (6 containers) [code].

### What "reset to flat" writes

| Leaf | Written value |
|---|---|
| `gain` | `[0.0, …]` (one entry per band) |
| `boost` | `[0.0, …]` (one entry per band) |
| `frequency`, `q`, `type`, `enabled` | unchanged |

Source: [code]. The button only zeroes `gain` and `boost`. It does not restore `frequency`, `q`, `type` or `enabled` to factory values [code]. A rejected write appears as an error in Home Assistant. During the reset, other device actions such as backup or restore are blocked, so a backup cannot capture a half-written EQ curve [code].

### Why only one switch and one button per container

Mapping every parameter of every band to its own entity would create 6 containers × 10 bands × 6 parameters = **360 entities** on the KH 750 [code]. For that reason the integration offers one switch and one reset button per container only [code].

## Polling, backup, restore

- The `enabled` arrays are read on the slow poll cycle, i.e. every 10th cycle. With the fixed 30 s poll interval that is every 5 minutes. `gain`, `boost`, `frequency`, `q` and `type` are not polled [code]. Poll rates of all paths: [[SSC-Paths]].
- A backup stores all six leaves of every `eq2`/`eq3` container. A restore writes all six back (backup and restore buttons: [[Troubleshooting]]). Without `frequency`, `q` and `type`, the restored EQ would differ from the one that was saved [code]. The crossover `eq1` is not part of the backup [code].
- During a backup, paths the device rejects (for example with 404) are skipped. A lost connection or the time limit aborts the backup [code].
- The device discovery button records the crossover leaves with their limits, because it walks the device's own schema (see [[Identity-and-Discovery]]) [code], [measured].

See also: [[SSC-Paths]] · [[Troubleshooting]] · [[Limits-and-Untested]]
