VPN-Based Adaptive Focus System

This project is currently under development. Source code is not included as the project is ongoing. This repository documents the system design, architecture, and rationale.

Overview

An Android-based system for reducing digital distraction through network-traffic regulation rather than outright application blocking. The project grew out of a common studying problem: apps like YouTube, Instagram, or Snapchat can be genuinely useful (tutorials, revision, learning) while also encouraging distracting continuous use. Simply blocking them removes their useful side too.

Core question: How can distraction be reduced without completely removing access to an application that may still be useful?

Why Not Just Block the App?

Traditional focus apps hard-block selected apps for a set time. This project takes a different approach: instead of making an app completely inaccessible, its network performance is degraded just enough that continuous use becomes inconvenient — while the app remains available when genuinely needed (e.g. looking up a tutorial).

The goal is behavioral intervention through controlled network performance, not hard access control.

Core Idea
Selected distracting application
        ↓
Traffic routed through VPN
        ↓
Traffic regulation / flow control
        ↓
Controlled bandwidth / increased delay
        ↓
Slower app experience
        ↓
User naturally disengages
Architecture
User
  ↓
Focus App UI (select controlled apps)
  ↓
Android VPN Service (VpnService)
  ↓
VPN tunnel / virtual interface
  ↓
Traffic processing & app classification
  ↓
Flow Controller → Queue → Threshold check → Throttling
  ↓
Network

Response traffic follows the reverse path. Android's VpnService is used as the traffic-control layer, rather than modifying the internal behavior of target applications.

Flow Control

Since a single app can generate a large volume of packets, traffic is buffered in a queue and released at a controlled drain rate rather than being delayed arbitrarily:

Queue — buffers incoming packets for a controlled app
Threshold-based control — traffic condition determines how aggressively throttling is applied (low traffic → lighter control, high traffic → stronger throttling)
Controlled release — slowing the drain rate increases the app's perceived latency without blocking it outright
Critical App Exclusion

Not every app should be throttled — a banking app, for example, shouldn't suddenly slow down mid-transaction. The architecture includes an allowlist mechanism so critical applications bypass the control layer entirely:

Application → Is it controlled?
                 → No  → Normal traffic
                 → Yes → VPN traffic control
Design Rationale
Why VPN, not app-level blocking: VpnService lets the system intercept and process traffic at the network layer without needing access to or modification of each target app internally.
Why queues over arbitrary delay: A queue allows traffic to be buffered and released at a controlled rate, giving fine-grained control over the induced delay instead of an all-or-nothing block.
Why thresholds: Adapting throttling aggressiveness to traffic volume keeps the system responsive under light use and only intervenes meaningfully under sustained heavy use — hence "adaptive," not simply "blocking."
Technical Challenges

Handling high packet volume without overloading the app, causing excessive memory use, freezing the UI, or destabilizing the device — this is the main reason queue management and controlled draining are central to the design rather than a simpler blunt-force throttle.

Current Status & Future Work

The system is under active development. Planned evaluation includes:

Latency introduced by the control mechanism
Throughput under varying threshold settings
Packet-processing overhead
Overall device/system stability during sustained use

No performance numbers are published yet, as these have not been formally measured.
