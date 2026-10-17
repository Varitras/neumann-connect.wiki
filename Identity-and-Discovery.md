# Identity and Discovery

How the integration identifies a speaker, finds it on the network, keeps the stored address valid, and what the "Run device discovery" button records.

Source marks **[measured]**, **[code]**, **[khtool]**, **[manual]**: see the legend on [[Home]]. Tested hardware: KH 120 II firmware `1_7_3`, KH 750 DSP firmware `2_1_2`, two units of each. Types and flags below are what the speakers report about themselves via `osc/limits`, checked by reading every leaf. Other models (KH 80 DSP, KH 150, ...) are **not tested on hardware** (see [[Limits-and-Untested]]).

## Identity fields

All fields live under `device/identity/` and are read one leaf path at a time (see [[SSC-Protocol]]; type and poll details in [[SSC-Paths]]).

| Path | Value format | Used for | Source |
|---|---|---|---|
| `product` | Text, e.g. `KH 120 II`, `KH 750` | Device model; decides which entities and poll paths exist | [measured], [code] |
| `vendor` | Text, `Georg Neumann GmbH` on both tested models | Device manufacturer; check whether the device is a Neumann product | [measured], [code] |
| `serial` | Text (type String) | Config entry unique ID, device identifier, identity check | [measured], [code] |
| `version` | Firmware version with underscores, `major_minor_patch`, e.g. `1_7_3`, `2_1_2` | Device firmware (`sw_version`) | [measured], [code] |
| `hw_version` | Integer (type Number) | Diagnostic text sensor "Hardware version" | [measured], [code] |

Notes:

- `device/identity/hw_revision` and `device/identity/manufacturer` do not exist on the tested models (answer 404 on both models; rejected on all four units in the 2026-10-17 probe). [measured]
- `osc/limits` marks `serial`, `product`, `vendor` and `version` as constant; for `hw_version` it reports `const` false and `writeable` false, so it is read-only but not constant. [measured]
- Any identity answer that is not plain text or a number (list, object, boolean, empty) is treated as "no value". [code]
- Serial numbers in logs are masked; only the last three characters stay visible. Serials of three characters or fewer are not masked. [code]
- Model and firmware version are re-read at every setup and the stored values updated if they changed. A firmware update while Home Assistant keeps running shows up after the next reload or restart. [code]
- If a device does not report a product, the model is shown as `KH DSP`. [code]

### "KH 750" vs. "KH 750 DSP"

| Item | Value | Source |
|---|---|---|
| Product name reported over SSC by the KH 750 DSP | `KH 750` (no "DSP") | [measured] |
| Names the integration accepts for subwoofer features | `KH 750` and `KH 750 DSP` | [code] |

### Non-Neumann SSC devices

SSC is not Neumann-only. A device whose `vendor` does not contain "neumann" is not rejected: setup shows a warning with the reported product and vendor and continues after confirmation. A device that does not expose `vendor` at all counts as Neumann. [code]

## Device discovery button

"Run device discovery" is a diagnostic button. It is not the network search below: it asks one configured speaker for everything it can tell about itself [code].

| Part | What it reads | Limits | Source |
|---|---|---|---|
| Known paths | Every path the integration knows for the model, one leaf per message; a path the device rejects is skipped | 120 s for the whole part; on timeout or lost connection nothing is recorded and the previous discovery is kept | [code] |
| Schema walk | The device's own tree via `osc/schema`, one level per request, then `osc/limits` for every leaf | Best effort: 30 s, at most 500 nodes and 10 levels; if the device refuses, this part stays empty | [code] |

- Both tested firmwares answer `osc/schema` and `osc/limits` [measured]. `osc/schema` returns one level of the tree as a list (containers as `{}`, leaves as `null`), so the tree has to be walked level by level [measured].
- `osc/limits` returns per leaf always `type`, and depending on the leaf `desc`, `units`, `min`, `max`, `inc` (step), `option`, `count`, `length`, `const`, `subscr` and `writeable` [measured].
- The `writeable` flag is not reliable: 17 fields flagged writable refuse writes (7 on the KH 120 II, 10 on the KH 750); where the reply was recorded it was 405 [measured]. Writable fields such as `audio/out/mute` and `audio/out/delay` carry no flag at all [measured]. A discovery result therefore says nothing reliable about which settings can be changed.
- Every typed leaf the schema lists answers a normal get: 52 on the KH 120 II, 131 on the KH 750 [measured]. The 12 untyped `osc/*` protocol nodes are not counted (see [[SSC-Paths]]).
- Since 1.19.1 every schema and limits request names the reply it waits for, so the client returns as soon as that reply arrives instead of waiting out its 0.4 s settle time [code]. Measured with the button's code on real speakers: KH 120 II in 3.4 s with 64 schema entries (all 52 typed leaves plus 12 untyped `osc` protocol nodes), KH 750 in 7.4 s with 143 entries (131 plus 12) [measured]. Before, each reply waited the full settle time and the walk stopped at its 30 s limit after 50 leaves, less than half of the KH 750 tree [measured].
- The result is written as a JSON file to `<config>/neumann_kh/` (not served over HTTP) and kept in a Home Assistant store per serial; a notification names the file path [code]. The export carries the masked serial only [code].
- A run that read nothing is refused and the previous discovery is kept [code].

## mDNS / Zeroconf

| Item | Value | Source |
|---|---|---|
| Service type | `_ssc._tcp.local.` (declared in `manifest.json`) | [measured], [code] |
| Port | 45 | [measured], [code] |
| TXT keys | `txtvers`, `model`, `sscvers` (`1.1`), `id` | [measured] |
| TXT `id` | The device serial | [measured] |
| TXT key used by the integration | `id` only | [code] |
| Addresses in the record | Global IPv6 **and** link-local IPv6 | [measured] |
| Unsolicited announcements | None observed (7 min passive capture) | [measured] |
| Record TTLs | AAAA 120 s; PTR/SRV/TXT 4500 s | [measured] |

Consequence of the TTLs: Home Assistant's passive discovery re-reads a changed address only when the PTR record is refreshed at 75 % of its TTL, i.e. after roughly 56 minutes. (TTL [measured]; refresh timing derived from Home Assistant / python-zeroconf behaviour, not observed on hardware.)

python-zeroconf defaults to IPv4 only; a browse with default settings found none of these IPv6-only devices. [measured]

### Three ways discovery is used

| Path | Trigger | What it does | Source |
|---|---|---|---|
| Scan | "Search network automatically" in the setup dialog | Active 4 s mDNS search, then asks each candidate for its identity (at most 32 records resolved, 20 s budget for resolving them) | [code] |
| Passive discovery | Home Assistant receives an announcement | Updates a known entry or offers a new speaker | [code] |
| Relocate | After a failed setup of an entry with a stored serial | Searches for the entry's speaker by serial (see below) | [code] |

## Link-local vs. global address

SSC on the tested speakers is IPv6-only. [measured]

| Property | Link-local (`fe80::/10`) | Global |
|---|---|---|
| Needs a scope ID / interface | Yes | No |
| Derived from | The device MAC | The prefix delegated by the ISP |
| Stays valid | As long as the speaker is on the same network segment | Until the ISP prefix changes |
| Preferred by the integration | **Yes** | Only if no link-local address is announced |

Sources: [code] `discovery.pick_host`, [measured] observation below.

Why link-local is preferred: a stored global address dies with the next ISP prefix change (e.g. a forced reconnect). Observed after an ISP prefix change: entries with a stored global address failed to set up; the speakers still answered on their link-local addresses. [measured]

Address rules applied by the integration [code]:

- An IPv4 address is never picked; an announcement without any IPv6 address is rejected (`no_ipv6`), and the scan skips such a record.
- Link-local is detected as `fe80::/10` (third hex digit `8`..`b`), not by the text prefix `fe80`.
- A discovered link-local address carries its scope ID (`%<scope>`), so no separate interface is stored.
- Manual entry: a link-local address requires the network interface (or `fe80::1%eth0` notation in the address field).
- Home Assistant and the speakers must share the same layer-2 segment, because link-local addresses and mDNS do not cross routers.

## Following a moved speaker

The serial is the anchor. An address is only ever changed for the entry whose serial the device at the new address reports. [code]

| Situation | Behaviour | Source |
|---|---|---|
| Announcement for a known serial, address unchanged | Nothing happens, no network contact | [code] |
| Announcement for a known serial, new address or port | The device at the new address is asked for its serial; on a match the entry's host/port are updated and the entry reloads | [code] |
| Setup fails (speaker off, unreachable, wrong device) | **Relocate**: 4 s mDNS search, each candidate other than the current address asked for its serial (8 in parallel), first exact match becomes the new address; Home Assistant's next scheduled retry then connects | [code] |
| Relocate finds only the current address | Nothing is written | [code] |
| Entry has no stored serial | No relocate and no identity check; the address must be fixed via **Reconfigure** | [code] |
| Address changed manually via **Reconfigure** | Device must report the stored serial, otherwise aborted with "wrong device", nothing changed | [code] |

After an ISP prefix change, link-local preference, passive discovery and relocate together brought all affected entries back without user action. [measured]

## Wrong device at a stored address

Every setup of an entry with a stored serial reads the serial before the first poll. [code]

- Serial matches: setup continues.
- Different serial, or an answer that is not a usable serial: setup fails as "not ready" and the log names the expected serial and the answered one, both masked. If the serial cannot be read at all (no connection, timeout, device error), setup also fails as "not ready". In both cases nothing of the other device is published, and relocate searches for the real speaker. [code]
- The check is fail-closed: silence does not count as a match. [code]

The same exact-serial comparison is used for relocate, reconfigure and passive discovery. [code]

### Announcements without or with a disagreeing serial

| Case | Behaviour | Source |
|---|---|---|
| Announcement without TXT `id` | Ignored (`no_serial`) | [code] |
| Unknown device that reports no serial itself | Not offered via passive discovery (`no_serial`); manual setup and scan still accept it, with `host_port` as unique ID | [code] |
| Unknown device whose reported serial differs from TXT `id` | The serial reported by the device wins | [code] |
| Known serial announced, but the device answers a different serial | Ignored (`wrong_device`), entry unchanged | [code] |

Limitation: SSC and mDNS have no authentication. The serial check catches stale or wrong records, not a device on the same segment that deliberately claims another speaker's serial. [code] Setup problems: [[Troubleshooting]].

See also: [[SSC-Protocol]] · [[Troubleshooting]] · [[Limits-and-Untested]]
