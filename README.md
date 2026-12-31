[Completion summary and commands](COMPLETION.md)

# Internet and the public portal both down after a WAN optic swap

_Incident response · WAN · NAT_

**Status: Verified.** Completed on 2026-12-31; every requirement was machine-checked against the network built in BuildTheNet and passed.

Snapshot taken 2026-12-31. Built in a simulation — no physical or production equipment was involved.

## Scenario

The office reaches the internet and the SaaS application again · Customers reach the portal on 203.0.113.211 · Addressing and the access lists stay as designed

## Requirements

| # | Requirement | Status | Checked by |
|---|---|---|---|
| 1 | Gi0/2 is the NAT outside again: the office is translated and the portal is published. | Passed | Sandbox check |

## Topology

![Topology diagram](topology.svg)

## Addressing

| Device | Interface | Address | Mask | Mode | Gateway |
|---|---|---|---|---|---|
| SLC-RTR-EDGE | Gi0/0 | 10.134.0.1/24 | 255.255.255.0 | routed |  |
| SLC-RTR-EDGE | Gi0/1 | 172.16.31.1/24 | 255.255.255.0 | routed |  |
| SLC-RTR-EDGE | Gi0/2 | 203.0.113.210/29 | 255.255.255.248 | routed |  |
| SLC-ISP-Gateway | Gi0/0 | 203.0.113.209/29 | 255.255.255.248 | routed |  |
| SLC-ISP-Gateway | Lo0 | 8.8.8.8/32 | 255.255.255.255 | routed |  |
| SLC-ISP-Gateway | Lo1 | 198.51.100.102/32 | 255.255.255.255 | routed |  |
| SLC-Office-PC-1 | Fa0 | 10.134.0.57/24 | 255.255.255.0 | VLAN 1 | 10.134.0.1 |
| SLC-Office-PC-2 | Fa0 | 10.134.0.109/24 | 255.255.255.0 | VLAN 1 | 10.134.0.1 |
| SLC-DMZ-Web | Fa0 | 172.16.31.50/24 | 255.255.255.0 | routed | 172.16.31.1 |

## Device configurations

Running-configs as `show running-config` prints them in the BuildTheNet sandbox. <removed>

- [SLC-RTR-EDGE](configs/SLC-RTR-EDGE.txt)
- [SLC-SW-OFFICE](configs/SLC-SW-OFFICE.txt)

---

Built on [BuildTheNet](https://www.buildthenet.io/live)
