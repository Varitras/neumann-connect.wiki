# SSC Protocol

Neumann KH DSP speakers are controlled over the Sennheiser Sound Control protocol (SSC, version 1). This page covers the protocol as it was observed on real hardware and as this integration implements it.

**Tested hardware:** KH 120 II (firmware `1_7_3`) and KH 750 DSP (firmware `2_1_2`). The KH 750 DSP reports its product as `KH 750`. Behaviour on other models or firmware versions is **not tested on hardware**.

Source marks **[measured]**, **[code]**, **[khtool]**, **[manual]**, **[Sennheiser]**: see the legend on [[Home]]. Where Sennheiser's general developer guide and the Neumann devices disagree, the measurement wins and both are named.

## Transport

| Property | Value | Source |
|---|---|---|
| Transport | TCP | [measured], [code] |
| Port | 45 | [measured], [code] |
| Address family | IPv6 only; the devices have no IPv4 address | [measured] |
| Address type used | Link-local (`fe80::/10`); this needs a scope ID (interface), e.g. `fe80::1%eth0` | [measured], [code] |
| Scope handling | The client appends `%<interface>` automatically when the address is link-local, has no scope yet and an interface is configured; setup requires an interface for a link-local address. It detects link-local by the range `fe80::/10`, not by a `fe80` string prefix. | [code] |
| Network segment | Home Assistant and the speaker must share the same layer-2 segment, because link-local addresses are not routed | [measured] |
| Global addresses | A global IPv6 address changes when the provider prefix changes, while the device stays reachable on link-local [measured]. The integration therefore prefers link-local addresses when it stores one [code]. | [measured], [code] |
| Authentication | None: requests are answered without any login, so anyone in the segment can talk to the speaker. See [[Limits-and-Untested]]. The 401 `authorisation needed` a KH 750 returns for writes on LOCAL comes from the rear switch, not from a login. | [measured] |
| Standby | A speaker in standby does not answer SSC at all. No connection is possible, so standby looks the same as powered off (both models). See [[Device-Behaviour]]. | [measured] |
| mDNS | Service `_ssc._tcp.local.`, port 45, TXT key `sscvers` = `1.1`; details in [[Identity-and-Discovery]] | [measured] |
| Other Sennheiser products | Sennheiser's guide makes UDP the mandatory transport and TCP optional; its example product speaks UDP over IPv4 only. Do not assume the Neumann transport for other SSC devices. | [Sennheiser] |

## Framing

- One JSON object per line. [measured], [code]
- The devices end each reply line with CR+LF (`\r\n`). [measured]
- The client terminates requests with CR+LF. It splits replies on LF, so replies ending in either CR+LF or LF are accepted. [code]
- Lines that are not valid JSON, or that are valid JSON but not an object, are ignored. [code]
- The client refuses to send non-finite numbers (`NaN`, `Infinity`), because they are not valid JSON. [code]

## Requests and answers

An address such as `/audio/out/level` is written as nested JSON objects. A `get` puts `null` at the leaf; a `set` puts the new value there. [measured], [code]

| Operation | Request | Answer | Source |
|---|---|---|---|
| get | The path as nested objects, with `null` at the leaf | The same nesting with the current value at the leaf | [measured], [code] |
| set | The same nesting with the new value at the leaf | The same nesting with the value the device now holds (echo) | [measured], [code] |
| several leaves in one message | Several leaves in one tree; gets and sets may be mixed | Every leaf that works is answered or applied; the rest come back as errors in the **same line** | [measured] |
| error | any | An `osc/error` tree; the code sits nested at the failed address (see [Error replies](#error-replies)) | [measured], [code] |

Sennheiser's guide allows a device to adapt an out-of-range set value instead of failing, and to reply with the adapted value [Sennheiser]. On the Neumann devices the reaction depends on the path. Only two paths were tested, each value restored afterwards [measured]:

| Path | Set | Answer | Value afterwards | Source |
|---|---|---|---|---|
| `audio/out/delay` on the KH 750 (range 0–1000) | `2000`, `-5` | Echo `1000` and `0`: clamped to the limit, the "adapted value" behaviour | `1000`, `0` | [measured], [Sennheiser] |
| `ui/logo/brightness` on the KH 120 II (range 0–125) | `200`, `-10` | 406 `not acceptable` | unchanged | [measured] |

Other paths are not tested on hardware; a client should compare the echo with the value it sent.

Every message gets a reply [Sennheiser]; on the tested devices every leaf query was answered [measured]. Silence means the device or the connection is gone.

### Example exchange (placeholder values)

```text
-> {"audio":{"out":{"level":null}}}
<- {"audio":{"out":{"level":85.0}}}

-> {"audio":{"out":{"level":80.0}}}
<- {"audio":{"out":{"level":80.0}}}

-> {"audio":{"out":{"dimm":null}}}
<- {"osc":{"error":[{"audio":{"out":{"dimm":[404,{"desc":"address not found"}]}}}]}}
```

The `dimm` example reflects a real observation: `audio/out/dimm` does not exist, and both tested models answer it with exactly this line [measured].

## Containers and bundled messages

| Query | Result | Source |
|---|---|---|
| One concrete leaf, e.g. `{"device":{"name":null}}` | Answered | [measured] |
| Every typed leaf the device's own `osc/schema` lists | Answered: 52 of 52 on the KH 120 II, 131 of 131 on the KH 750 (the 12 untyped `osc/*` protocol nodes are covered in [[SSC-Paths]]) | [measured] |
| Container, e.g. `{"device":null}` or the EQ container `audio/out/eq2` | 404 at the container; a container is not dumped (both models) | [measured] |
| Bundled get with one unknown leaf, e.g. `{"audio":{"out":{"level":null,"dimm":null}}}` | One line: the known value plus a 404 for the rest | [measured] |
| Bundled set of two valid leaves | Both set, one echo | [measured] |
| Bundled set, one valid and one unknown or read-only leaf | The valid leaf is set; the other comes back as 404 or 405 in the same line | [measured] |
| Get and set mixed in one message | Both answered | [measured] |
| Address pattern (`*`, `?`) | See [Address patterns](#address-patterns-xid-ping-and-version) | [measured] |

Example of a partial answer (both models) [measured]:

```text
-> {"audio":{"out":{"level":null,"dimm":null}}}
<- {"audio":{"out":{"level":100.0}},"osc":{"error":[{"audio":{"out":[404,{"desc":"address not found"}]}}]}}
```

The integration still sends **one leaf per message**. That is a design choice, not a device limit: one leaf per message keeps every reply unambiguous. Polling cost grows with the number of paths. [code] Per-path reference: [[SSC-Paths]].

## Error replies

`osc/error` is a list. The `[code, {"desc": text}]` pair is **not** flat under `osc/error`; it sits inside a copy of the request's address tree [measured]:

```text
{"osc":{"error":[{"audio":{"out":{"dimm":[404,{"desc":"address not found"}]}}}]}}
```

Where the pair sits [measured]:

| Case | Code and `desc` | Position of the pair | Source |
|---|---|---|---|
| Unknown path | 404 `address not found` | The first missing node: `audio/out5/level` gets it at `out5` | [measured] |
| Container get | 404 `address not found` | The container | [measured] |
| Unknown leaf inside a bundle | 404 `address not found` | The leaf's **parent** (`audio/out`, not `dimm`) | [measured] |
| Set on an unknown path | 404 `address not found` | The leaf, as for a get | [measured] |
| Set while the KH 750's CONTROL MODE switch is on LOCAL (even with the current value) | 401 `authorisation needed` | The leaf | [measured] |
| Set on a read-only field | 405 `method not allowed` | The leaf | [measured] |
| Set with a wrong value type (e.g. a string for `mute`) | 406 `not acceptable` | The leaf | [measured] |
| Set with an out-of-range value on a path that refuses it (`ui/logo/brightness`, KH 120 II) | 406 `not acceptable` | The leaf | [measured] |
| Malformed `osc/schema` or `osc/limits` request | 454 `parameter address not found`; `{}` instead of `null` gives 406 | `osc/schema` or `osc/limits` | [measured] |
| Subscription partly or wholly failed | 210 `partial success`, with `failed_addresses` | `osc/state/subscribe` | [measured] |

Because the position varies (first missing node, parent, leaf), it does not reliably name the failed path. [measured]

### Error codes

| Code | Observed meaning | Source |
|---|---|---|
| 210 | Subscription request partly failed; `failed_addresses` lists the failed addresses with their own code (406 for a container, 454 for an unknown address) | [measured] |
| 401 | `set` while the KH 750's CONTROL MODE switch is on LOCAL; reads still work. `desc` `authorisation needed`, which Sennheiser's error list contains as well. KH 120 II not tested | [measured], [Sennheiser] |
| 404 | The path does not exist on this model, or a container was queried | [measured] |
| 405 | `set` on a field that cannot be written. Sennheiser's error list has no 405 | [measured], [Sennheiser] |
| 406 | Wrong value type in a `set`, an out-of-range value on some paths (`ui/logo/brightness`; `audio/out/delay` on the KH 750 clamps instead), or a wrong argument form in `osc/schema` / `osc/limits` | [measured] |
| 454 | Malformed `osc/schema` / `osc/limits` request; unknown address in a subscription | [measured] |

No 400 was seen in any probe of the full command tree, the error cases or the bundled messages; its real format on Neumann is not recorded [measured]. Sennheiser's guide lists 400 (`message not understood`) among other codes such as 310 (`subscription terminates`) and 414 (`request too complex`) [Sennheiser].

How the client reads errors [code]:

- Since integration version 1.19.1 it takes the first `[int, {...}]` pair anywhere in the `osc/error` tree; a flat pair is read as well. Its position is ignored.
- It turns the pair into a device error that keeps the numeric code and uses the `desc` text in the message.
- Code 404 is handled separately, as "this model does not have the path": for example the KH 750 firmware 1.2.x output detection and a missing save command on the KH 80 DSP.
- Earlier versions expected a flat pair and therefore read no code at all from real devices.

### Writable or not

The device's own `osc/limits` reports a `writeable` flag [measured], and the khtool schema dump carries the same flag [khtool] (schema dump). It is unreliable: 17 fields that `osc/limits` reports as writable refuse a write, 7 on the KH 120 II and 10 on the KH 750, among them `ui/control_mode` on both models; where the reply was recorded it was 405. It also fails the other way: `audio/out/delay` and `audio/out/mute` accept writes on both models but carry no `writeable` flag at all, and neither does `audio/out/level`, which the integration writes in normal use [code]. Only a write test on hardware shows whether a field can be written. [measured] The fields concerned are listed in [[SSC-Paths]] and [[Limits-and-Untested]].

## Introspection: osc/schema and osc/limits

Both tested firmware versions answer `osc/schema` and `osc/limits` [measured].

| Request | Answer | Source |
|---|---|---|
| `{"osc":{"schema":null}}` | One level of the tree **as a list**: `[{"device":{},"osc":{},"audio":{},"m":{},"ui":{},"warnings":null}]`; containers are `{}`, leaves `null` | [measured] |
| `{"osc":{"schema":[{"audio":null}]}}` | The next level below `audio`; walk the tree level by level | [measured] |
| `{"osc":{"limits":[{"audio":{"out":{"level":null}}}]}}` | The leaf as a list with one object: always `type` (`Number`, `String`, `Boolean`); depending on the leaf also `desc`, `units`, `min`, `max`, `inc` (step), `option` (allowed values), `count`, `length`, `const`, `subscr`, `writeable` | [measured] |
| `[null]`, `[{}]`, or `limits` without a list | 454 nested at `osc/schema` / `osc/limits` | [measured] |
| `{}` instead of `null` at the address | 406 nested at `osc/schema` / `osc/limits` | [measured] |

The `writeable` flag in the answer is unreliable; see [Writable or not](#writable-or-not). [measured]

How the integration uses it [code]:

| Item | Behaviour | Source |
|---|---|---|
| Discovery button | Walks the full tree with `osc/schema` and asks `osc/limits` for every leaf, as a best-effort part of the discovery export. A failure keeps whatever was read up to that point (empty if the device refuses `osc/schema` altogether); the known-paths part is kept. | [code] |
| Walk limits | At most 500 nodes, depth 10, 30 s overall | [code] |
| Duration since 1.19.1 | KH 120 II: 3.4 s for 64 entries (all 52 typed leaves plus 12 untyped `osc` nodes); KH 750: 7.4 s for 143 entries (131 plus 12) | [measured] |
| Before 1.19.1 | Each reply waited out the fixed 0.4 s settle window, so the walk stopped at its 30 s limit after 50 leaves, less than half of a KH 750's tree | [measured] |

## Address patterns, xid, ping and version

The devices support these protocol features. The integration does **not** use any of them. [measured], [code]

| Feature | Request | Answer | Source |
|---|---|---|---|
| Supported pattern characters | `{"osc":{"feature":{"pattern":null}}}` | `"*?"` | [measured] |
| Pattern `*` | `{"audio":{"out":{"*":null}}}` | Every **leaf** directly under `audio/out` in one line; sub-containers such as `eq2` are not included | [measured] |
| Pattern in a container name | `{"audio":{"*":{"level":null}}}` | `level` of every output (one on the KH 120 II, three on the KH 750) | [measured] |
| Pattern `?` | `{"audio":{"out?":{"level":null}}}` | `out1` and `out2` on the KH 750 | [measured] |
| No match | e.g. `out?` on the KH 120 II | `{}`, no error | [measured] |
| Transaction id | `{"osc":{"xid":4711},"audio":{"out":{"level":null}}}` | The answer plus `"osc":{"xid":4711}` in the **same line**; string ids work too | [measured] |
| Ping | `{"osc":{"ping":null}}` | `{"osc":{"ping":null}}` | [measured] |
| Protocol version | `{"osc":{"version":null}}` | `"1.1"` | [measured] |
| Subscription support | `{"osc":{"feature":{"subscription":null}}}` | `true` | [measured] |

## Subscriptions

A client can ask the device to push value changes instead of polling. Request: `{"osc":{"state":{"subscribe":[ <address tree> ]}}}`; parameters go in a `"#"` key of the tree, e.g. `{"#":{"lifetime":3},"m":{"in":{"level":null}}}`. The integration does **not** use subscriptions; it polls. [measured], [code]

The details below were measured on both models, one unit each, with the same results [measured].

| Aspect | Observed | Source |
|---|---|---|
| Acknowledgement | An echo of the request (with `"#"` if given), then one initial notification per address | [measured] |
| Notification | Identical to a get reply, e.g. `{"m":{"in":{"level":[-121.3,-121.4]}}}` | [measured] |
| Rate | A changing value about every 0.2 s (5 per second); a value that does not change sends only the initial notification | [measured] |
| Default lifetime | About 10 s, then notifications stop **silently**. Sennheiser's guide expects a 310 message at the end; none arrived | [measured], [Sennheiser] |
| `lifetime` (s) | Honoured: 3 stops after about 3 s | [measured] |
| Renewal | Sending the same subscription again resets the lifetime (renewed at 0, 2.5 and 5 s with lifetime 3: notifications until about 8 s) | [measured] |
| `count` | Limits the stream, but not exactly: 5 ended after 7 notifications including the initial one | [measured] |
| `max` (ms) | Honoured: 1000 gave one notification per second | [measured] |
| `min` (ms) | No visible effect | [measured] |
| Cancel | `{"#":{"cancel":true}, <address>}` is echoed; no further notifications | [measured] |
| Several addresses | One tree with several leaves works | [measured] |
| Pattern `audio/out/*` | The leaves are subscribed; the sub-containers are refused with 210 and `failed_addresses` (406 each): `mixer`, `eq2`, `eq3`, plus `eq1` on the KH 750 | [measured] |
| Unknown address | 210 with `failed_addresses` value 454 (not 404) | [measured] |
| Listing | `{"osc":{"state":{"subscribe":null}}}` returned `[{}]` while a subscription was active, so it is no use as a check | [measured] |
| Scope | A subscription belongs to its connection | [Sennheiser] |

Notifications arrive on the same connection as normal replies, so a reader has to route lines by their content (or by xid), not by "the next line answers my last request". [measured]

### Pitfall: two "osc" keys in one reply

A reply line can carry **two top-level `"osc"` members in one object**. Measured on both models with a subscription whose pattern partly failed [measured]:

```text
{"osc":{"error":[{"osc":{"state":{"subscribe":[210,{"desc":"partial success","failed_addresses":{...}}]}}}]},"osc":{"state":{"subscribe":[...]}}}
```

Standard JSON parsers keep only the last member, so the error disappears without notice. A client that combines errors with subscriptions or xid has to parse with a hook that keeps duplicate keys (in Python, `object_pairs_hook`). The integration uses a standard parser; it is not affected today, because a single get or set without xid or subscription carries at most one `osc` member. [measured], [code]

## Matching replies to requests

The integration sends no transaction id, although the devices would echo `osc/xid`. An answer is matched to its request by its path. [measured], [code]

What this means for the client: [code]

- Requests on one connection are serialized behind a lock, so only one request is outstanding at a time.
- Before each request, the client discards any complete lines still waiting on the socket.
- If a request is cancelled or times out, the connection is dropped. A late answer to that request can then not be read as the answer to the next request.
- Known limit: a late extra line for path X that arrives after the discard but before the real answer cannot be told apart from a fresh answer to X. In the timing measurement on the tested hardware every leaf query was answered with exactly one line, so the case is not expected there. [measured]

## Response timing

| Item | Value | Source |
|---|---|---|
| Answer to one leaf query | Exactly one line, after 1-47 ms (mean 19 ms), in 20 of 20 queries on both models | [measured] |
| Full KH 750 slow cycle (54 paths), one request per path | 1.55 s | [measured] |
| Connect / response timeout | 3.0 s | [code] |
| Settle window | 0.4 s, only while an answer is still incomplete | [code] |
| Hard limits per answer | 256 lines, 10 s, 4 MiB; a single line may be at most 1 MiB | [code] |

How the client reads an answer [code]:

1. Every request names the path it expects in the reply (`expect_path`): the leaf for a get or set, `osc/schema` or `osc/limits` for the discovery walk. The client returns as soon as that path, or an `osc/error`, has arrived.
2. While the answer is still incomplete, each new line restarts the 0.4 s settle window, and lines are merged into one result. This only matters for firmware that splits an answer across lines, which the tested devices did not do [measured].
3. If no valid JSON object line arrives within the timeout, the request fails. If any hard limit is reached, the connection is dropped and opened again on the next request.

Waiting a fixed settle time after every reply instead costs that time per request: the discovery walk before 1.19.1 is the measured example (see [Introspection](#introspection-oscschema-and-osclimits)). [measured]

## Several connections at once

Connections open at the same time to one speaker were all answered: two on a KH 120 II, three on a KH 750. The first connection kept working after the others were opened and after they were closed. A connection left open does not block a new one while a free slot remains. [measured]

On the KH 750, requests sent on two connections at the same moment were each answered on their own connection, 20 of 20 pairs, in 17–80 ms [measured].

| Item | Observed | Source |
|---|---|---|
| Integration | Keeps one connection open per speaker and reuses it | [code] |
| Extra connections | With the integration connected, a probe opened 3 more connections to each model; each answered a get | [measured] |
| The next one | Timed out at connect: no refusal, no reset (both models) | [measured] |
| Total | Probably 4 connections per speaker. That the integration held exactly one at that moment follows from its code, not from an observation | [measured], [code] |

Practical consequence: when the Neumann software (e.g. MA 1) and other clients use up the slots, a new connection, for example the integration reconnecting, times out instead of being refused. [measured], [code]

See also: [[SSC-Paths]] · [[Identity-and-Discovery]] · [[Device-Behaviour]] · [[Troubleshooting]]
