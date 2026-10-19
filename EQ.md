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
- All six leaves of `audio/out/eq2` accept a set on both models: the test wrote back each leaf's current value, and the device echoed it [measured]. The integration writes `enabled` (switch), `gain` and `boost` (reset) and all six on restore [code].
- **Changing one band** [measured]: an array of the container's full length with `null` in every place but one changes only that band; the other bands keep their values. A shorter array answers 406 `not acceptable` and changes nothing. Tested on 2026-10-19 with `gain` on one band of every container of both models (KH 120 II `eq2`, `eq3`; KH 750 `eq2`, `eq3`, `eq1/in1`, `eq1/in2` on `out`, `out1` and `out2`): written, read back, other bands untouched, restored.

Request format, e.g. reading the `enabled` array of one container:

```json
{"audio":{"out":{"eq2":{"enabled":null}}}}
```

Asking for a container instead of a leaf does not return its leaves: the tested speakers answered the container queries `{"device":null}` and `{"audio":{"out":{"eq2":null}}}` with 404 at the container, on both models [measured]. The integration asks for one leaf per message, which keeps every reply unambiguous; this is a design choice, not a device limit [code]. Error format and bundled messages: [[SSC-Protocol]].

## What gain and boost do

Measured on a KH 750 with a 50 Hz sine at input B and the Sub output meter, which sits after the EQ [measured]:

| Band on `audio/out/eq2` | gain +6 | boost +6 | both +6 |
|---|---|---|---|
| PARAMETRIC 50 Hz, Q 1 (on the tone) | +6.0 dB | +6.0 dB | +12.1 dB |
| PARAMETRIC 500 Hz, Q 4 (far from the tone) | +6.1 dB | 0.0 dB | – |

- `gain` lifts or lowers **every frequency** while the band is on, also for the pass types: a low pass at 200 Hz with gain +6 raised the 50 Hz tone in its pass band by 5.4 dB [measured].
- `boost` is the **height of the filter** (peak or shelf) around the band frequency [measured].
- At the band frequency both add up. "Reset to flat" (gain and boost to 0) therefore really makes a band flat [measured], [code].

## Filter shapes

21 cases on the KH 750 (same setup) were within about 0.7 dB of the analog RBJ cookbook prototypes with `gain` flat and `boost` as the height: `PARAMETRIC`, `LOSHELF`, `HISHELF`, `LOWPASS` and `HIGHPASS` (2nd order with Q), `NOTCH`, `HI6DB` and `LO6DB` (1st order); `ALLPASS` and `INVERSION` changed no level [measured].

- `BANDPASS` is the constant-skirt form: its centre is +20·log10(Q) dB (Q 2: +6.0 dB measured) [measured].
- A peak beside the tone read 0.7–0.8 dB below the prototype, so the device's Q may be defined slightly narrower [measured].
- A notch on the tone read −68 dB, the floor of the measurement [measured].

## Clicks

By ear on the KH 750 (50 Hz sine, low level) [measured]:

- No click when switching a band on or off, for `gain` or `boost` steps of 0.5 and 3 dB, a frequency step 50 → 60 Hz or Q 1 → 2.
- A slight click for a type change `PARAMETRIC` → `LOSHELF`.
- `audio/out/mute` on clicked slightly to clearly, mute off clearly to loudly: muting around EQ changes would add clicks, not remove them.
- Writing several leaves one after another can pass through large level jumps (for example a high pass still at its old frequency) and click loudly.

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
- **What the outputs drive** [measured]: `audio/out` is the KH 750's own woofer, not the sum of all outputs: a flat +6 dB (`gain`) on a band of `out/eq2` moved the Sub output meter by +6.1 dB and the meters A and B by 0.2–0.3 dB. `out1` is output socket A and `out2` socket B: +3 dB on `out1/eq2` moved meter A by +3.1 dB, on `out2/eq2` meter B by +3.1 dB, the other meters by at most 0.1 dB. The integration's name "main output" for `out` therefore means the subwoofer path [code].
- **`eq1` is the crossover, one level deeper.** `eq1` has no leaves of its own: `audio/out/eq1/enabled` answers 404 [measured]. Its leaves sit under `eq1/in1` and `eq1/in2`, 2 bands each, all six leaves [measured].
- Crossover settings read on both units (every band of `in1` and `in2` identical):

  | Output | `type` | `frequency` | `q` | `enabled` | `gain`, `boost` | Source |
  |---|---|---|---|---|---|---|
  | `out` | `LOWPASS` | 80 Hz | 0.7 | true | 0 | [measured] |
  | `out1`, `out2` | `HIGHPASS` | 80 Hz | 0.7 | true | 0 | [measured] |

- `eq1/in1` acts on **input A**, `eq1/in2` on **input B**: +6 dB gain on an `in2` band moved a tone on input B by +5.7 dB, on `in1` by +0.5 dB [measured].
- The crossover is write-tested (one band, restored; see [Structure](#structure)) but not exposed by the integration [measured], [code].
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
