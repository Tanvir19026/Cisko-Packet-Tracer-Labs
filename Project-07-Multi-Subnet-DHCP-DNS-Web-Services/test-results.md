# Project 07 - Test Results

The project configuration has been prepared for documentation. Tests marked Pass are supported by the screenshot shared in the conversation. Other tests remain pending until additional screenshots or command outputs are uploaded.

| Test ID | Test | Expected result | Status | Evidence |
|---|---|---|---|---|
| TC-01 | Router0 `show ip interface brief` | G0/0, G0/1, G0/2 are up/up | Pending evidence | screenshots/router-interface.png |
| TC-02 | PC2 and PC3 DHCP leases | Addresses in 192.168.10.0/24, gateway 192.168.10.1 | Pending evidence | screenshots/dhcp-clients.png |
| TC-03 | PC4 and PC5 DHCP relay | Addresses in 192.168.20.0/24, gateway 192.168.20.1 | Pending evidence | screenshots/dhcp-clients.png |
| TC-04 | PC6 and PC7 DHCP relay | Addresses in 192.168.30.0/24, gateway 192.168.30.1 | Pending evidence | screenshots/dhcp-clients.png |
| TC-05 | LAN 2 and LAN 3 reach Server2 | Ping to 192.168.10.2 succeeds | Pending evidence | screenshots/connectivity-tests.png |
| TC-06 | DNS lookup from remote LAN | www.rafi.com resolves to 192.168.10.2 | Pending evidence | screenshots/dns-lookup.png |
| TC-07 | Domain ping from remote LAN | Ping www.rafi.com succeeds | Pending evidence | screenshots/connectivity-tests.png |
| TC-08 | HTTP access from remote LAN | http://www.rafi.com loads the Server2 page | Pending evidence | screenshots/http-browser.png |
| TC-09 | Ping Server2 by IP from the PC shown in the submitted screenshot | 192.168.10.2 replies 4/4 with 0% loss | Pass (shared screenshot) | Conversation screenshot; upload as screenshots/connectivity-tests.png |
| TC-10 | Ping Server2 by DNS names from the PC shown in the submitted screenshot | www.rafi.com and www.test.com both resolve to 192.168.10.2 and reply 4/4 | Pass (shared screenshot) | Conversation screenshot; upload as screenshots/connectivity-tests.png |

## Submitted connectivity screenshot

The command-prompt screenshot shared in the conversation shows successful replies (4 sent, 4 received, 0% loss) for each of these tests:

- `ping 192.168.10.2`
- `ping www.rafi.com` — resolved to `192.168.10.2`
- `ping www.test.com` — resolved to `192.168.10.2`

These results confirm reachability to the Server2 IP and successful name resolution for the two shown names from the PC used for the screenshot. The source PC and its subnet are not visible, so this screenshot alone does not verify DHCP relay or remote-LAN routing. To add this evidence to the repository, upload the screenshot as `screenshots/connectivity-tests.png`.

## Notes

- DHCP leases must be checked with `ipconfig` or the PC IP Configuration window.
- The DNS lookup should show the configured DNS server (192.168.10.2) and the A record result (192.168.10.2).
- Repeat ping tests after initial ARP resolution if the first echo request times out.
- Do not mark a test as passed based only on its expected output.
