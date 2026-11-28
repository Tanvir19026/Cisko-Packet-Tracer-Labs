# Project 07 Upload Checklist

The documentation and configuration reference files are already in this folder. Add the Packet Tracer file and evidence screenshots using these exact paths so the README image links work.

## Packet Tracer file

- [ ] `topology.pkt` — save or upload the completed Cisco Packet Tracer project.

## Screenshots

Upload each image into the `screenshots/` folder:

- [ ] `screenshots/topology.png` — full topology showing Router0, all three switches, Server2, and all six PCs.
- [ ] `screenshots/router-interface.png` — Router0 output of `show ip interface brief` with all three interfaces up/up.
- [ ] `screenshots/dhcp-pools.png` — Server2 DHCP page showing all three configured pools.
- [ ] `screenshots/dhcp-clients.png` — client IP Configuration or `ipconfig` evidence from LAN 1, LAN 2, and LAN 3.
- [x] `screenshots/dns.png` — uploaded DNS configuration screenshot.
- [ ] `screenshots/dns-lookup.png` — `nslookup` output resolving the domain names to `192.168.10.2`.
- [ ] `screenshots/http-browser.png` — a client browser showing `http://www.rafi.com`.
- [x] `screenshots/output.png` — uploaded ping and DNS-name test output.

## Evidence status

The uploaded `dns.png` and `output.png` screenshots are embedded in the Project 07 README. The output screenshot shows successful replies to `192.168.10.2`, `www.rafi.com`, and `www.test.com`; it does not show the source PC's LAN, so it does not independently verify DHCP relay or remote-LAN routing.

Remaining screenshots and the Packet Tracer file can be added using the paths above. The README already references the two uploaded images.
