# Project 08: Dynamic Routing with RIPv2

A Cisco Packet Tracer lab demonstrating RIPv2 dynamic routing across three routers and three LANs. The routers exchange route information, install RIP-learned routes, provide end-to-end connectivity, and update reachability when the R2–R3 link is shut down and restored.

## Objectives
- Build a three-router, three-LAN topology with Cisco 2911 routers and 2960 switches.
- Configure IPv4 addressing on router interfaces and PCs.
- Enable RIPv2 and advertise connected networks.
- Verify learned routes, next hops, and RIP hop-count metrics.
- Test PC-to-PC connectivity between all three LANs.
- Observe routing changes after link failure and route recovery.

## Topology

![Three-router RIPv2 topology](screenshots/topology.png)

### Devices
| Device | Quantity | Role |
|---|---:|---|
| Cisco 2911 Router | 3 | R1, R2 (central), R3 |
| Cisco 2960 Switch | 3 | Access switches for LAN A, B, and C |
| PC-PT | 3 | PC0, PC1, and PC2 |

### Verified connections

The interface mapping was checked using `show cdp neighbors`.

| Local device | Local interface | Neighbor | Neighbor interface |
|---|---|---|---|
| R1 | G0/0 | SW1 | Fa0/2 |
| R1 | G0/1 | R2 | G0/1 |
| R2 | G0/0 | SW2 | Fa0/2 |
| R2 | G0/1 | R1 | G0/1 |
| R2 | G0/2 | R3 | G0/1 |
| R3 | G0/0 | SW3 | Fa0/2 |
| R3 | G0/1 | R2 | G0/2 |

## IPv4 Addressing Plan

LAN interfaces and PCs use /24 masks (`255.255.255.0`). Point-to-point transit links use /30 masks (`255.255.255.252`).

| Network | Device | Interface | IP address | Subnet mask | Default gateway |
|---|---|---|---|---|---|
| LAN A | R1 | G0/0 | 192.168.10.1 | 255.255.255.0 | — |
| LAN A | PC0 | FastEthernet0 | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| LAN B | R2 | G0/0 | 192.168.20.1 | 255.255.255.0 | — |
| LAN B | PC1 | FastEthernet0 | 192.168.20.10 | 255.255.255.0 | 192.168.20.1 |
| LAN C | R3 | G0/0 | 192.168.30.1 | 255.255.255.0 | — |
| LAN C | PC2 | FastEthernet0 | 192.168.30.10 | 255.255.255.0 | 192.168.30.1 |
| R1–R2 | R1 | G0/1 | 10.0.12.1 | 255.255.255.252 | — |
| R1–R2 | R2 | G0/1 | 10.0.12.2 | 255.255.255.252 | — |
| R2–R3 | R2 | G0/2 | 10.0.23.1 | 255.255.255.252 | — |
| R2–R3 | R3 | G0/1 | 10.0.23.2 | 255.255.255.252 | — |

## Router Interface Configuration

### R1
```cisco
interface gigabitEthernet 0/0
 ip address 192.168.10.1 255.255.255.0
 no shutdown
!
interface gigabitEthernet 0/1
 ip address 10.0.12.1 255.255.255.252
 no shutdown
```

### R2 (central router)
```cisco
interface gigabitEthernet 0/0
 ip address 192.168.20.1 255.255.255.0
 no shutdown
!
interface gigabitEthernet 0/1
 ip address 10.0.12.2 255.255.255.252
 no shutdown
!
interface gigabitEthernet 0/2
 ip address 10.0.23.1 255.255.255.252
 no shutdown
```

### R3
```cisco
interface gigabitEthernet 0/0
 ip address 192.168.30.1 255.255.255.0
 no shutdown
!
interface gigabitEthernet 0/1
 ip address 10.0.23.2 255.255.255.252
 no shutdown
```

## RIPv2 Configuration

`no auto-summary` disables classful automatic summarization. The `network 10.0.0.0` statement enables RIP on the transit interfaces whose addresses belong to the 10.0.0.0 major network.

### R1
```cisco
router rip
 version 2
 no auto-summary
 network 192.168.10.0
 network 10.0.0.0
```

### R2
```cisco
router rip
 version 2
 no auto-summary
 network 192.168.20.0
 network 10.0.0.0
```

### R3
```cisco
router rip
 version 2
 no auto-summary
 network 192.168.30.0
 network 10.0.0.0
```

## Observed RIP Routes

The submitted `show ip route` outputs confirmed these learned routes:

| Router | RIP-learned destination | Next hop | AD / metric |
|---|---|---|---|
| R1 | 192.168.20.0/24 | 10.0.12.2 | [120/1] |
| R1 | 192.168.30.0/24 | 10.0.12.2 | [120/2] |
| R1 | 10.0.23.0/30 | 10.0.12.2 | [120/1] |
| R2 | 192.168.10.0/24 | 10.0.12.1 | [120/1] |
| R2 | 192.168.30.0/24 | 10.0.23.2 | [120/1] |
| R3 | 192.168.20.0/24 | 10.0.23.1 | [120/1] |
| R3 | 192.168.10.0/24 | 10.0.23.1 | [120/2] |
| R3 | 10.0.12.0/30 | 10.0.23.1 | [120/1] |

In Cisco's routing table, `R` identifies a route learned through RIP. In `[120/2]`, 120 is the administrative distance and 2 is the RIP metric (hop count).

## Verification Commands

Run these commands on the routers:

```cisco
show cdp neighbors
show ip interface brief
show ip protocols
show ip route
show ip route rip
show ip rip database
```

## Connectivity Tests

The screenshots document successful tests between the LANs. All six directed PC-to-PC tests received 4 replies with 0% packet loss:

| Source | Destination | Result |
|---|---|---|
| PC0 (192.168.10.10) | PC1 (192.168.20.10) | PASS — 4/4 |
| PC0 (192.168.10.10) | PC2 (192.168.30.10) | PASS — 4/4 |
| PC1 (192.168.20.10) | PC2 (192.168.30.10) | PASS — 4/4 |
| PC1 (192.168.20.10) | PC0 (192.168.10.10) | PASS — 4/4 |
| PC2 (192.168.30.10) | PC0 (192.168.10.10) | PASS — 4/4 |
| PC2 (192.168.30.10) | PC1 (192.168.20.10) | PASS — 4/4 |

![PC0 connectivity tests](screenshots/pc0-connectivity-tests.png)

![PC1 connectivity tests](screenshots/pc1-connectivity-tests.png)

![PC2 connectivity tests](screenshots/pc2-connectivity-tests.png)

## Link Failure and Recovery Test

To simulate failure of the R2–R3 transit link, R2 G0/2 was shut down:

```cisco
configure terminal
interface gigabitEthernet 0/2
 shutdown
end
```

Observed results:
- PC0 ping to PC2 (`192.168.30.10`) failed with `Reply from 10.0.12.2: Destination host unreachable` (4 sent, 0 received, 100% loss).
- R2's routing table no longer contained connected network `10.0.23.0/30` or the RIP-learned route `192.168.30.0/24`.
- R2 retained its R1 transit link, LAN B, and the RIP route to LAN A.
- PC0 could still ping PC1 (`192.168.20.10`) successfully (4/4 replies, 0% loss).

![PC0 to PC2 failure after R2 G0/2 shutdown](screenshots/link-failure-pc0-to-pc2.png)

![PC0 to PC1 remains reachable while R2–R3 link is down](screenshots/pc0-to-pc1-during-link-failure.png)

### Restore the link

R2 G0/2 was restored with:

```cisco
configure terminal
interface gigabitEthernet 0/2
 no shutdown
end
```

The learner confirmed that the RIP route was successfully restored after `no shutdown`. A screenshot of the restored routing table has not yet been included.

## Project Structure

```text
Project-08-RIPv2-Dynamic-Routing/
├── README.md
├── router-config.txt
├── ip-addressing.txt
├── test-results.md
├── UPLOAD_CHECKLIST.md
├── topology.pkt                 # pending upload
└── screenshots/
    ├── topology.png
    ├── pc0-connectivity-tests.png
    ├── pc1-connectivity-tests.png
    ├── pc2-connectivity-tests.png
    ├── link-failure-pc0-to-pc2.png
    └── pc0-to-pc1-during-link-failure.png
```

## Learning Outcomes

Hands-on practice with IPv4 addressing, /30 transit links, RIPv2 configuration, route advertisement, hop-count metrics, routing-table verification, end-to-end connectivity, link-failure testing, and route recovery.
