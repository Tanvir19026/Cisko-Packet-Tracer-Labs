# Project 07: Multi-Subnet Enterprise Network with DHCP, DNS and HTTP

A Cisco Packet Tracer project demonstrating three IPv4 LANs connected through a Cisco 2911 router, with centralized DHCP, DHCP relay, local DNS name resolution, and HTTP web access.

## Objectives

- Build three separate IPv4 subnets using one router and three access switches.
- Configure a static-addressed central server in the server LAN.
- Create a separate DHCP scope for each subnet.
- Use DHCP relay (`ip helper-address`) for the two remote client LANs.
- Distribute the DNS server address through DHCP.
- Resolve a custom DNS name to the central server.
- Access the HTTP page from clients in different subnets.
- Verify routing, DHCP leases, DNS resolution, and end-to-end connectivity.

## Topology

The supplied Packet Tracer topology contains:

| Device | Quantity | Names shown in the topology |
|---|---:|---|
| Cisco 2911 Router | 1 | Router0 |
| Cisco 2960 Switch | 3 | Switch2, Switch3, Switch4 |
| Server-PT | 1 | Server2 |
| PC-PT | 6 | PC2–PC7 |

### LAN layout

- **LAN 1 — Server LAN:** Switch2 connects Server2, PC2, and PC3. It connects to Router0 G0/0.
- **LAN 2 — Department A:** Switch3 connects PC4 and PC5. It connects to Router0 G0/1.
- **LAN 3 — Department B:** Switch4 connects PC6 and PC7. It connects to Router0 G0/2.

Each switch connects to a separate router interface, so each LAN is a separate IP subnet and broadcast domain.

### Topology screenshot

The topology is described above and is included in the Packet Tracer activity file. A topology image has not yet been uploaded to this folder.

## IPv4 Addressing Plan

Subnet mask for all three LANs: **255.255.255.0 (/24)**.

| Device / Interface | LAN | IPv4 address | Default gateway |
|---|---|---|---|
| Router0 G0/0 | LAN 1 | `192.168.10.1/24` | — |
| Router0 G0/1 | LAN 2 | `192.168.20.1/24` | — |
| Router0 G0/2 | LAN 3 | `192.168.30.1/24` | — |
| Server2 | LAN 1 | `192.168.10.2/24` | `192.168.10.1` |
| PC2, PC3 | LAN 1 | DHCP: `192.168.10.10+` | `192.168.10.1` |
| PC4, PC5 | LAN 2 | DHCP: `192.168.20.10+` | `192.168.20.1` |
| PC6, PC7 | LAN 3 | DHCP: `192.168.30.10+` | `192.168.30.1` |

Client lease addresses can vary depending on the order in which PCs request DHCP.

## Router Configuration

The router provides the default gateway for all three subnets. The DHCP server is in LAN 1, so DHCP requests from LAN 2 and LAN 3 must be relayed to Server2.

Reference configuration:

~~~cisco
enable
configure terminal
hostname R1

interface gigabitEthernet 0/0
 description SERVER_LAN
 ip address 192.168.10.1 255.255.255.0
 no shutdown
exit

interface gigabitEthernet 0/1
 description DEPARTMENT_A
 ip address 192.168.20.1 255.255.255.0
 ip helper-address 192.168.10.2
 no shutdown
exit

interface gigabitEthernet 0/2
 description DEPARTMENT_B
 ip address 192.168.30.1 255.255.255.0
 ip helper-address 192.168.10.2
 no shutdown
exit

end
write memory
~~~

> **Interface mapping:** This reference assumes the left, center, and right router links connect to Switch2, Switch3, and Switch4 respectively (G0/0, G0/1, and G0/2). Confirm the interface labels in the saved Packet Tracer file if cabling differs.

### Why is DHCP relay required?

A DHCP client initially sends a local broadcast to discover a DHCP server. Routers do not normally forward that broadcast to another subnet.

The command `ip helper-address 192.168.10.2` belongs on each router interface receiving DHCP broadcasts from a remote client subnet. The router relays those requests to Server2. Relay gateway information (GIADDR) identifies the client subnet and allows the DHCP server to choose the matching pool.

- LAN 1 clients share the server subnet, so they can reach Server2 directly; no relay is needed on G0/0.
- LAN 2 and LAN 3 clients are in different subnets, so relay is configured on G0/1 and G0/2.
- The helper address is the **DHCP server IP**, not the router gateway IP.

**Router interface screenshot:** pending upload.

## Server2 Configuration

### 1. Static IPv4 Configuration

Configure **Server2 → Desktop → IP Configuration → Static**.

| Field | Value |
|---|---|
| IPv4 address | `192.168.10.2` |
| Subnet mask | `255.255.255.0` |
| Default gateway | `192.168.10.1` |
| DNS server | `192.168.10.2` |

The server uses a static address so clients and the router relay can consistently reach its network services.

### 2. DHCP Service and Pools

Open **Server2 → Services → DHCP**, turn DHCP service ON, and create three distinct pools.

| Pool name | Subnet | Default gateway | DNS server | Start IP | Subnet mask | Max users |
|---|---|---|---|---|---|---:|
| `serverPool` | LAN 1 | `192.168.10.1` | `192.168.10.2` | `192.168.10.10` | `255.255.255.0` | 10 |
| `serverPool2` | LAN 2 | `192.168.20.1` | `192.168.10.2` | `192.168.20.10` | `255.255.255.0` | 10 |
| `serverPool3` | LAN 3 | `192.168.30.1` | `192.168.10.2` | `192.168.30.10` | `255.255.255.0` | 10 |

For remote clients, the relay information identifies the subnet so Server2 can select the correct pool.

**DHCP pools screenshot:** pending upload.

## DNS Configuration

Open **Server2 → Services → DNS** and turn DNS Service ON.

Create this A record:

| Name | Record type | Address |
|---|---|---|
| `www.rafi.com` | A Record | `192.168.10.2` |
| `www.test.com` | A Record | `192.168.10.2` |

All three DHCP pools distribute `192.168.10.2` as the DNS server address.

Client test:

~~~text
nslookup www.rafi.com
~~~

Expected mapping: `www.rafi.com` resolves to `192.168.10.2`.

### Submitted DNS screenshot

![DNS service and A record configuration](screenshots/dns.png)

## HTTP Web Service

Open **Server2 → Services → HTTP** and turn HTTP Service ON.

From a client PC, open **Desktop → Web Browser** and visit:

~~~text
http://www.rafi.com
~~~

The client should resolve the name through DNS and load the HTTP page hosted on Server2.

**HTTP browser screenshot:** pending upload.

## Client Configuration

On each PC, open **Desktop → IP Configuration → DHCP**.

| Client PCs | DHCP pool | Expected subnet | DNS server |
|---|---|---|---|
| PC2–PC3 | `serverPool` | `192.168.10.0/24` | `192.168.10.2` |
| PC4–PC5 | `serverPool2` | `192.168.20.0/24` | `192.168.10.2` |
| PC6–PC7 | `serverPool3` | `192.168.30.0/24` | `192.168.10.2` |

Use `ipconfig` to inspect the assigned IP address, subnet mask, default gateway, and DNS server.

## Verification Commands

### On Router0

~~~cisco
show ip interface brief
show running-config
show ip route
~~~

Expected: G0/0, G0/1, and G0/2 are up/up with the planned gateway addresses. The routing table should show the three directly connected networks.

### On client PCs

~~~text
ipconfig
ping 192.168.10.1
ping 192.168.10.2
nslookup www.rafi.com
ping www.rafi.com
~~~

Also test client-to-client connectivity between all three LANs and browse to `http://www.rafi.com` from a client in LAN 2 and LAN 3.

### Submitted connectivity screenshot

![Ping and DNS-name connectivity test output](screenshots/output.png)

The submitted output shows four successful replies (4/4, 0% packet loss) for `192.168.10.2`, `www.rafi.com`, and `www.test.com`. The source PC and its subnet are not visible, so this evidence confirms server reachability and DNS-name resolution from that PC, but does not by itself prove DHCP relay or remote-LAN routing.

## Test Results and Evidence

See [test-results.md](test-results.md) for the recorded results. Only the tests supported by the submitted connectivity screenshot are marked as passed; DHCP lease, remote-LAN, router-interface, and HTTP browser evidence remains pending.

## Project Structure

~~~text
Project-07-Multi-Subnet-DHCP-DNS-Web-Services/
├── topology.pkt
├── README.md
├── router-config.txt
├── ip-addressing.txt
├── dhcp-pools.txt
├── test-results.md
└── screenshots/
    ├── dns.png
    └── output.png
~~~

- `topology.pkt` — Packet Tracer simulation file (to be added).
- `screenshots/dns.png` — submitted DNS configuration screenshot.
- `screenshots/output.png` — submitted ping and DNS-name test output.
- Additional evidence screenshots are listed in [UPLOAD_CHECKLIST.md](UPLOAD_CHECKLIST.md).

## Learning Outcomes

This lab covers multi-subnet IPv4 design, router interfaces as default gateways, inter-subnet routing, centralized DHCP pools, DHCP relay and GIADDR, DNS A records, DNS settings distributed through DHCP, HTTP service, and end-to-end troubleshooting.
