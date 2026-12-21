<!--
SPDX-FileCopyrightText: Copyright 2026 LG Electronics Inc.
SPDX-License-Identifier: Apache-2.0
-->

# QoSNetworkSimulator

This example shows how Pullpiri shares limited network bandwidth between Models
with different priorities and download deadlines. Its graphs use real sender and
receiver counters (TCP or UDP), not synthetic throughput. Vehicle movement and 4G/5G conditions
are emulated; the example does not connect to a physical modem or vehicle.

## Four Model types, not four deployed workers

CONFIG contains four Model types, all enabled by default. Names and priorities are
editable; the table uses the exact default display names from the implementation.

| Default name | Traffic represented | Default QoS level | Max rate | Download |
|---|---|---|---:|---:|
| `EmergncyLocation` | Emergency location updates | Emergency | 7 Mbps | 0 MB: continuous |
| `VideoPhone` | Video call | Realtime | 15 Mbps | 0 MB: continuous |
| `VideoStream` | Video streaming | BestEffort | 30 Mbps | 0 MB: continuous |
| `ADMapDownload` | Map download before arrival | Deadline | 80 Mbps | 500 MB |

Each Model type needs a sender and receiver in each of two comparison branches.
With all four enabled, `4 Model types × 2 branches × 2 endpoints = 16 workers` are needed. Only four of
them, the vehicle-side Models of the QoS branch (receivers for Download, senders for Upload),
are deployed through the artifact API; SimulatorControl creates the other 12 directly. Three
external Simulator Pods (one wireless Simulator plus a DDS Publisher and DDS Receiver) are also
created directly, making **19 experiment workers**. The DDS
Simulator publishes virtual vehicle speed and destination ETA over a dedicated DDS path
(`10.254.0.0/30`) and Pullpiri uses the received ETA as the Deadline remaining time. Disabling Deploy reduces the endpoint count.

Each Model has a **Traffic Generator** card in CONFIG: protocol (TCP or UDP), TCP congestion
control (BBR, CUBIC, Reno) and the sender max rate. A UDP sender adapts its rate to the
receiver's loss reports (UDP rate adaptation, on by default), like real UDP services; without
it a UDP sender ignores loss and keeps the wireless link full, which QoS cannot protect against.
The generator is `traffic_gen.py`.

## What is compared?

- **Original** runs the same workers without the `wanQoS` of the Network document registration.
- **QoS / Pullpiri** registers receiver Model requirements with the product allocator.
- Both branches use the same radio capacity settings, but independent queues and
  losses. A single run is not proof of improvement or a completion-time guarantee.

For example, at 20 Mbps, Emergency receives a 7-Mbps target and Realtime gets the
remaining 13 Mbps. Deadline and BestEffort can temporarily receive zero targets.
When capacity recovers, the allocator recalculates Deadline demand from remaining
bytes and time. Allocations are targets: loss and retransmission can make measured
receiver throughput lower.

## Simulator Screens

The Web is a simulator for comparing product QoS, not a production deployment component.
The captures below show the dashboard and CONFIG layout. Values shown are
capture-time settings; use the documented defaults and your saved CONFIG for a run.

### Web Dashboard

![QoS simulator dashboard comparing Original and Pullpiri](docs/images/overview.png)

Compare Original and Pullpiri receiver throughput, allocation targets and download
progress. The Internal panel shows captured call activity; an allocation target
is not a guarantee of measured throughput or completion time.

### CONFIG Settings

![CONFIG dialog for Model QoS, radio capacity and driving settings](docs/images/configuration.png)

CONFIG selects Model deployment, QoS levels, optional minima, download sizes, the
Traffic Generator (protocol, TCP congestion control, max rate) and radio/driving conditions. See [Screens and CONFIG](CONFIGURATION.md)
for the meaning of each field. These settings control the simulator, not production NIC provisioning.

## What can be tested

| Test | CONFIG | What to look at |
|---|---|---|
| Priority protection when capacity drops | 4G/5G ranges (default route 4G → 5G → 4G → 5G) or equal Min/Max for a fixed capacity | Emergency and Realtime RX of the QoS branch against Original |
| Wireless loss | PER (%) of each radio, 0 to 100 | RX of every Model and Deadline completion |
| Lending and reclaim of idle capacity | Lower the sender max rate of a higher Model, or use a fixed capacity | `borrowing` (`state`, `poolKbit`, `borrowedKbit`) and `kernelCeilMbps` in the QoS state |
| Deadline | Download (MB) of the Deadline Model, playback rate | Received bytes, `secondsLeft`, receiver completion counters |
| Transport behaviour | Traffic Generator: protocol, BBR / CUBIC / Reno, UDP rate adaptation | How each flow reacts under the same QoS |
| Direction | Download or Upload | Downlink HTB on the WAN bridge, Uplink HTB on the modem interface |
| Recovery of a preempted flow | Fixed 4G below Emergency + Realtime (for example 15 Mbps), then fixed 5G | Time until the Deadline flow is back above 10 Mbps |

Not covered by this example: a real modem or vehicle; the eBPF path when the image is built without nightly and
`bpf-linker` (the CLI fallback classifier is used then); the HTB Burst setting; more than four Model types on a small
budget; repeatability (the 4G/5G capacity sequence is random unless Min and Max are equal).

## Tests run so far

These runs used the HTB + fq_codel change of [eclipse-pullpiri/pullpiri#562](https://github.com/eclipse-pullpiri/pullpiri/pull/562)
on one lab host, in December 2026. Where noted, a second lab host (LXC) reported the same kind of run.
Setup: 75 s run (distance 2.5 km, speed Min = Max = 120 km/h, playback 1×), Deadline Model with TCP and 125 MB, the other three
Models UDP with rate adaptation on, 4G 8 to 25 Mbps / 5G 50 to 100 Mbps changing every 3 s unless a fixed capacity is stated.
Deadline received by the QoS branch (MB, one value per run, TCP BBR):

| Condition | 1 KB/s preempted floor | 8 KB/s preempted floor |
|---|---|---|
| PER 0 % | 57.1, 0.2 | 122.3, 115.1, 123.0 |
| PER 1 % | 0.2, 125.0 | 125.0, 106.2, 119.9 |
| PER 3 % | 59.8, 125.0 | 119.6, 125.0, 92.6 |
| Fixed 4G 15 Mbps for 18 s, then fixed 5G 80 Mbps, PER 3 % | 0.2, 0.2, 0.2 | 119.5, 119.6, 118.2 |

- With TCP BBR a Deadline flow that stayed at the 1 KB/s floor for about 18 s stalled near 0 Mbps after capacity returned in
  some runs. The second host recorded `ss -ti` for this: the BBR pacing rate stayed at about 7.5 kbit/s with the 1 KB/s floor and
  left that state after about 8 s with the 8 KB/s floor (3 of 3 controlled runs each: 0.18 / 51.2 / 0.17 MB against 90.0 / 122.2 / 121.8 MB).
- With TCP CUBIC the floor made no difference (about 27 MB in the fixed-capacity run, limited by 3 % PER).
- Emergency received more than the Original branch in every one of the nine runs with the 8 KB/s floor, Realtime in eight.
  VideoStream (BestEffort) received less in every run (about 72 to 74 % less at 3 % PER). The second host attributed about half of
  that drop to the simulator's UDP rate adaptation (`UDP_LOSS_HOLD` 2 % is below the 3 % PER); with adaptation off VideoStream
  received more, but the advantage of QoS for Emergency disappeared.
- Deadline completed (125 MB) in 2 of the 9 runs with the 8 KB/s floor: **completion by the deadline is not guaranteed.**
- The second host also ran Upload (PER 0 / 1 / 3 % and the fixed-capacity case) and an image built with nightly and `bpf-linker`
  reported the eBPF classifier (`ebpf-model-wan-ip`, TCX) in three runs on the first host.

Limits: two to three runs per condition, a random capacity sequence, CLI fallback classifier in most runs, and a single run is not
proof of improvement. Details and the product-side measurements are in the
[Network QoS guide](https://github.com/eclipse-pullpiri/pullpiri/blob/main/doc/guides/network-qos.md).


## Documentation

1. [Installation and initial configuration](INSTALL_RUN.md): prerequisites, builds and first start.
   For the Podman container, see [Running with Podman](container/CONTAINER.md).
2. [Screens and CONFIG](CONFIGURATION.md): Model settings, branches and graph interpretation.
3. [Product Network QoS](https://github.com/eclipse-pullpiri/pullpiri/blob/main/doc/guides/network-qos.md): interfaces, allocation examples and limits.
4. [한국어 안내](README_KO.md): Korean walkthroughs, including submitted YAML.

For submitted request details, see [Submitted YAML](YAML_VIEW.md).

The Web listener is configured in `config/web.conf`. Stock-kernel HTB classes with fq_codel
leaves enforce guarantees and ceilings and let idle bandwidth be borrowed; no custom kernel
module is needed. A zero allocation
retains an 8 KB/s (64 kbit/s) maintenance floor (1 KB/s before the HTB change of eclipse-pullpiri/pullpiri#562), so it is not a complete block.
There is no ACK injection or receiver read suspension. The unauthenticated HTTP
interface is intended only for access-controlled lab networks.
