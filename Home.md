# Neumann Connect Wiki

This wiki collects what is known about the **Sennheiser Sound Control Protocol (SSC)** and the behaviour of Neumann KH DSP loudspeakers. The material was gathered while building the [Neumann Connect](https://github.com/Varitras/neumann-connect) Home Assistant integration. It describes the devices and the protocol; for installation and entity reference see the repository README.

## Source legend

Every factual statement carries one of these source marks.

| Mark | Meaning |
|---|---|
| **[measured]** | Read-only probe or write test on the project's own hardware (see table below). This includes the devices' own self-description: every leaf their `osc/schema` lists was read, and its type and range taken from their `osc/limits` |
| **[code]** | Behaviour of the integration's code or its SSC simulator |
| **[khtool]** | khtool, an independent SSC tool, cited only where it is still the only source of a statement. Qualified as **[khtool] (schema dump)** = the schema khtool read from the two tested devices; **[khtool] (source code / issue tracker)** = khtool's repository |
| **[manual]** | Neumann documentation |
| **[Sennheiser]** | Sennheiser's SSC v1 developer guide (for the EW-DX product line), cited only for general protocol rules. Where it and the Neumann devices disagree, the measurement wins and both are named |

Anything without one of these marks is either left out or labelled *not tested on hardware*.

## Protocol at a glance

| Fact | Source |
|---|---|
| JSON messages over TCP, port 45, one object per line | [measured], [code] |
| Devices are IPv6-only; link-local addresses (`fe80::/10`) need a scope ID | [measured] |
| Discovered via mDNS service `_ssc._tcp.local.` | [measured], [code] |
| Every typed leaf the device's own schema lists answers a get: 52 on the KH 120 II, 131 on the KH 750 (plus 12 untyped `osc/*` protocol nodes) | [measured] |
| A container query (e.g. `{"device":null}`) is answered with 404, not dumped | [measured] |
| A bundled message (several leaves, gets and sets mixed) is answered partially: working leaves are answered or applied, the rest come back as errors in the same line. The integration still polls one leaf per message to keep replies unambiguous | [measured], [code] |
| Error codes sit nested inside the request's address tree under `osc/error`, not flat | [measured] |
| `osc/schema` and `osc/limits` (introspection) work on both tested firmware versions; the `writeable` flag in `osc/limits` is unreliable | [measured] |
| Address patterns (`*`, `?`), `osc/xid`, `osc/ping`, `osc/version` and subscriptions work, but the integration does not use them | [measured], [code] |

Details: [[SSC-Protocol]].

## Hardware and firmware measured

| Model | Reports itself as (`device/identity/product`) | Firmware measured | Status |
|---|---|---|---|
| KH 120 II | `KH 120 II` | `1_7_3` | Tested [measured] |
| KH 750 DSP | `KH 750` (without "DSP") | `2_1_2` | Tested [measured] |

Only these two models are tested. KH 80 DSP, KH 150 and the AES67 variants (KH 120 II AES67, KH 150 AES67) are **not tested on hardware**.

Firmware versions are reported with underscores (`major_minor_patch`) [measured].

**KH 750 firmware 1.2.x:** khtool's source puts output level/mute under `audio/out5` instead of `audio/out` and names 1.2.4 explicitly [khtool] (source code); not tested on hardware. Details: [[SSC-Paths]]. Firmware `2_1_2` uses `audio/out`; `audio/out5` answers 404 there [measured].

## Pages

| Page | Content |
|---|---|
| [[SSC-Protocol]] | Wire format, requests and replies, error format and codes, introspection, patterns and subscriptions, timing |
| [[SSC-Paths]] | Path reference per model: type, range, readable/writable |
| [[Identity-and-Discovery]] | Identity paths, mDNS records, IPv6 addressing |
| [[Device-Behaviour]] | Standby, restarts, settings persistence, value formats |
| [[EQ]] | EQ containers and leaves, measured KH 750 layout |
| [[Troubleshooting]] | Typical connection and discovery problems |
| [[Limits-and-Untested]] | Protocol limits and everything not verified on hardware |

See also: [[SSC-Protocol]] · [[SSC-Paths]] · [[Limits-and-Untested]]
