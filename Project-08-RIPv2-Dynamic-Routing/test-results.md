# Test Results — Project 08: RIPv2 Dynamic Routing

## Baseline verification
- `show cdp neighbors` confirmed R1 G0/1 ↔ R2 G0/1 and R2 G0/2 ↔ R3 G0/1.
- Router-to-switch connections were R1 G0/0 ↔ SW1 Fa0/2, R2 G0/0 ↔ SW2 Fa0/2, and R3 G0/0 ↔ SW3 Fa0/2.
- Router interfaces were checked as up/up before RIP testing.

## RIP routing-table verification

Submitted `show ip route` outputs confirmed:

| Router | RIP route | Next hop | AD / metric |
|---|---|---|---|
| R1 | 192.168.20.0/24 | 10.0.12.2 | [120/1] |
| R1 | 192.168.30.0/24 | 10.0.12.2 | [120/2] |
| R1 | 10.0.23.0/30 | 10.0.12.2 | [120/1] |
| R2 | 192.168.10.0/24 | 10.0.12.1 | [120/1] |
| R2 | 192.168.30.0/24 | 10.0.23.2 | [120/1] |
| R3 | 192.168.20.0/24 | 10.0.23.1 | [120/1] |
| R3 | 192.168.10.0/24 | 10.0.23.1 | [120/2] |
| R3 | 10.0.12.0/30 | 10.0.23.1 | [120/1] |

`R` identifies a RIP-learned route. In `[120/metric]`, 120 is the administrative distance and the second value is the RIP hop-count metric.

## End-to-end connectivity

All six directed PC-to-PC tests succeeded with 4 replies and 0% packet loss:
- PC0 → PC1: PASS
- PC0 → PC2: PASS
- PC1 → PC2: PASS
- PC1 → PC0: PASS
- PC2 → PC0: PASS
- PC2 → PC1: PASS

## R2–R3 link failure

R2 G0/2 was shut down to simulate failure of the R2–R3 transit link.

Observed:
- PC0 ping to PC2 (192.168.30.10) failed with `Reply from 10.0.12.2: Destination host unreachable`; 4 packets sent, 0 received, 100% loss.
- R2's routing table no longer contained connected network 10.0.23.0/30 or RIP-learned route 192.168.30.0/24.
- R2 retained the R1 transit network, LAN B, and the RIP route to LAN A.
- PC0 to PC1 (192.168.20.10) remained successful: 4/4 replies and 0% loss.

## Link restoration

R2 G0/2 was restored with `no shutdown`. The learner confirmed that the RIP route was successfully restored. A screenshot of the post-restoration routing table is not included.

See the `screenshots/` directory for topology, baseline PC ping results, and link-failure evidence.
