[README.md](https://github.com/user-attachments/files/35948819/README.md)
# X Company Office Network

A small-office network designed, built, secured and verified in **Cisco Packet Tracer**.

The scenario is a newly opened single-floor office for **7 employees**, all using desktop PCs. The network provides VLAN segmentation, inter-VLAN routing, DHCP, NAT, internal services (DNS, HTTP, FTP), isolated staff and guest Wi-Fi, and a hardened management plane (SSH, port security, access control lists).
# X Company Office Network

A small-office network designed, built, secured and verified in **Cisco Packet Tracer**.

The scenario is a newly opened single-floor office for **7 employees**, all using desktop PCs. The network provides VLAN segmentation, inter-VLAN routing, DHCP, NAT, internal services (DNS, HTTP, FTP), isolated staff and guest Wi-Fi, and a hardened management plane (SSH, port security, access control lists).

![Network topology](topology/topology.png)

> All passwords in this project are lab-only credentials and are intentionally not documented here. In a production network, credentials would be unique per device and managed centrally (AAA).

---

## Highlights

- **Five VLANs plus an unused/native VLAN**, with a router-on-a-stick design (802.1Q trunk, one subinterface per VLAN)
- **DHCP on the router** with excluded ranges so each pool only hands out a fixed, small range
- **NAT (PAT overload)** for the staff and guest VLANs only
- **Four inbound extended ACLs** (named, per VLAN) enforcing guest isolation, an internal-only staff Wi-Fi, a restricted camera VLAN and admin-only management access
- **Internal services** on a server: DNS, HTTP, FTP
- **Hardening:** SSH v2 only (no Telnet), SSH restricted to one admin PC with a VTY `access-class`, port security, PortFast with BPDU Guard, unused ports shut down in a black-hole VLAN, non-default native VLAN
- **Documentation:** IP/VLAN plan, port map, access policy, test evidence and a troubleshooting log

---

## Topology and devices

```
Internet server -- ISP-RT-01 -- X-RT-01 --(802.1Q trunk)-- X-SW-01 -- PCs, printer, server, camera, 2 APs
```

| Device | Model | Role |
|---|---|---|
| X-RT-01 | Cisco 2911 | Office router: inter-VLAN routing, DHCP, NAT, ACLs |
| X-SW-01 | Cisco 2960-24TT | Access switch: VLANs, port security |
| ISP-RT-01 | Cisco 2911 | Simulated ISP router |
| ISP-SRV-01 | Server | Simulated internet server (HTTP, DNS) |
| X-SRV-01 | Server | Office server (DNS, HTTP, FTP) |
| X-PC-01 to X-PC-07 | PC | Employee desktops (X-PC-01 is the admin PC) |
| X-PRNT-01 | Printer | Network printer |
| X-CAM-01 | PC | Simulates an IP camera |
| X-AP-01 | Access point | Staff Wi-Fi (SSID `X-STAFF`) |
| X-AP-02 | Access point | Guest Wi-Fi (SSID `X-GUEST`) |
| X-SMP-01 | Smartphone | Staff Wi-Fi test client |
| GST-01 | Smartphone | Guest Wi-Fi test client |

**Naming convention:** `X-<TYPE>-<NN>` for company devices. Simulated external devices (`ISP-...`) and the guest phone do not carry the `X-` prefix because they do not belong to the company.

---

## Addressing plan

### VLANs

| VLAN | Name | Subnet | Gateway | DHCP range | Purpose |
|---|---|---|---|---|---|
| 10 | MANAGEMENT | 10.10.10.0/24 | 10.10.10.1 | none (static only) | Switch and router management |
| 20 | STAFF | 10.10.20.0/24 | 10.10.20.1 | .200 - .220 | Wired PCs, printer, office server |
| 30 | GUEST | 10.10.30.0/24 | 10.10.30.1 | .200 - .220 | Guest Wi-Fi |
| 40 | CAMERA | 10.10.40.0/24 | 10.10.40.1 | none (static only) | IP camera |
| 50 | STAFF-WIFI | 10.10.50.0/24 | 10.10.50.1 | .200 - .220 | Staff Wi-Fi |
| 999 | UNUSED | - | - | - | Native VLAN on the trunk and parking VLAN for disabled ports |

Every gateway is the first usable address (`.1`) of its subnet and lives on a router subinterface.

### Static addresses

| Device | VLAN | IP address | Gateway |
|---|---|---|---|
| X-SW-01 (management SVI) | 10 | 10.10.10.22 | 10.10.10.1 |
| X-PC-01 (admin PC) | 20 | 10.10.20.10 | 10.10.20.1 |
| X-SRV-01 | 20 | 10.10.20.15 | 10.10.20.1 |
| X-PRNT-01 | 20 | 10.10.20.16 | 10.10.20.1 |
| X-CAM-01 | 40 | 10.10.40.21 | 10.10.40.1 |

The DHCP pools use the `.200 - .220` range; every other address of the subnet is excluded from DHCP so static devices can never collide with leased addresses.

### WAN links (point-to-point /30)

| Link | Device and interface | IP address |
|---|---|---|
| X-RT-01 to ISP-RT-01 | X-RT-01 Gi0/1 | 198.51.100.2/30 |
| | ISP-RT-01 Gi0/0 | 198.51.100.1/30 |
| ISP-RT-01 to ISP-SRV-01 | ISP-RT-01 Gi0/1 | 203.0.113.1/30 |
| | ISP-SRV-01 Fa0 | 203.0.113.2/30 (gateway 203.0.113.1) |

The WAN ranges come from the documentation-reserved blocks `198.51.100.0/24` and `203.0.113.0/24`, so they are public-looking (NAT is meaningful) without colliding with real internet addresses.

### Internal DNS records (X-SRV-01)

| Name | Address |
|---|---|
| file.x.local | 10.10.20.15 |
| printer.x.local | 10.10.20.16 |

---

## Switch port map (X-SW-01)

| Port | Connected device | VLAN | Mode | Description |
|---|---|---|---|---|
| Fa0/1 - Fa0/7 | X-PC-01 to X-PC-07 | 20 | access | X-PC-01 ... X-PC-07 |
| Fa0/8 | X-PRNT-01 | 20 | access | X-PRNT-01 |
| Fa0/9 | X-SRV-01 | 20 | access | X-SRV-01 |
| Fa0/10 | X-CAM-01 | 40 | access | X-CAM-01 |
| Fa0/11 | X-AP-01 | 50 | access | X-AP-01 |
| Fa0/12 | X-AP-02 | 30 | access | X-AP-02 |
| Fa0/13 - Fa0/24 | unused | 999 | shutdown | UNUSED |
| Gi0/1 | X-RT-01 | trunk | trunk | allowed 10,20,30,40,50, native 999 |
| Gi0/2 | unused | 999 | shutdown | UNUSED |

Each access point gets its own access port in its own VLAN, so one SSID maps to one VLAN. This sidesteps the limited multi-SSID/VLAN support of the Packet Tracer access points.

---

## Design decisions

| Decision | Reason |
|---|---|
| Router-on-a-stick instead of a Layer 3 switch | Uses a basic 2960 and demonstrates trunks, 802.1Q and subinterfaces. For 7 users the single 1 Gbps trunk is not a bottleneck |
| Native VLAN 999 on the trunk, with a matching native subinterface on the router | Keeps untagged traffic out of VLAN 1 and out of every user VLAN, which reduces the VLAN-hopping surface |
| No DHCP in MANAGEMENT and CAMERA | Management and camera devices use static addresses, so a rogue device cannot obtain an address in these networks |
| Separate VLAN for staff Wi-Fi (not the wired staff VLAN) | A compromised phone cannot reach wired PCs, the printer or management |
| Staff Wi-Fi is internal-only (no internet) | Limits data exfiltration from a compromised wireless device |
| Guest DNS points to the simulated ISP server | Guests never need to contact an internal server, so the guest rule stays a single deny for the whole internal range |
| NAT only for VLAN 20 and VLAN 30 | Management, camera and staff Wi-Fi networks do not need internet access |
| Port security (sticky, max 1) only on single-device ports | Many wireless clients share one AP port, so the rule would block legitimate devices there. AP ports rely on VLAN separation, ACLs and BPDU Guard instead |
| Admin access tied to one reserved address (X-PC-01, 10.10.20.10) | Simple and auditable for a lab. In production this would be a dedicated management workstation or jump host |

---

## Access control

All ACLs are named extended ACLs applied **inbound** on the router subinterface of the VLAN they protect. VLAN 10 (management) and the native subinterface carry no user devices, so they have no ACL (adding one risks locking out management).

Because ACLs are stateless, replies from the server to staff Wi-Fi and the camera enter the router on the STAFF subinterface. Explicit "reply" permits therefore sit **before** the deny rules in `STAFF-IN`.

### Policy

| Source | Destination | Service | Action |
|---|---|---|---|
| GUEST | Internet | Any | Allow |
| GUEST | All internal VLANs | Any | Deny |
| STAFF-WIFI | X-SRV-01 | DNS, HTTP, FTP | Allow |
| STAFF-WIFI | Everything else, including internet | Any | Deny |
| CAMERA | X-SRV-01 | FTP (recording upload) | Allow |
| CAMERA | Everything else, including internet | Any | Deny |
| STAFF | Internet | Any | Allow |
| STAFF | MANAGEMENT | Any | Allow only from the admin PC, deny for all others |
| STAFF | STAFF-WIFI, CAMERA, GUEST | Any | Deny |
| X-SRV-01 | STAFF-WIFI, CAMERA | Replies | Allow |
| Any VLAN | Router | DHCP (UDP 67/68) | Allow |

### GUEST-IN (Gi0/0.30)

| # | Action | Source | Destination | Service |
|---|---|---|---|---|
| 1 | Permit | Any | Any | DHCP (UDP 68 to 67) |
| 2 | Deny | Any | 10.10.0.0/16 | Any |
| 3 | Permit | Any | Any | Any |

### CAMERA-IN (Gi0/0.40)

| # | Action | Source | Destination | Service |
|---|---|---|---|---|
| 1 | Permit | 10.10.40.21 | 10.10.20.15 | FTP (TCP 20, 21) |
| 2 | Deny | Any | Any | Any |

### STAFF-WIFI-IN (Gi0/0.50)

| # | Action | Source | Destination | Service |
|---|---|---|---|---|
| 1 | Permit | Any | Any | DHCP (UDP 68 to 67) |
| 2 | Permit | 10.10.50.0/24 | 10.10.20.15 | DNS (UDP/TCP 53) |
| 3 | Permit | 10.10.50.0/24 | 10.10.20.15 | HTTP (TCP 80) |
| 4 | Permit | 10.10.50.0/24 | 10.10.20.15 | FTP (TCP 20, 21) |
| 5 | Deny | Any | Any | Any |

### STAFF-IN (Gi0/0.20)

| # | Action | Source | Destination | Service |
|---|---|---|---|---|
| 1 | Permit | Any | Any | DHCP (UDP 68 to 67) |
| 2 | Permit | 10.10.20.10 (admin PC) | 10.10.10.0/24 | Any |
| 3 | Deny | Any | 10.10.10.0/24 | Any |
| 4 | Permit | 10.10.20.15 (X-SRV-01) | 10.10.50.0/24 | Any (replies) |
| 5 | Permit | 10.10.20.15 (X-SRV-01) | 10.10.40.0/24 | Any (replies) |
| 6 | Deny | Any | 10.10.50.0/24 | Any |
| 7 | Deny | Any | 10.10.40.0/24 | Any |
| 8 | Deny | Any | 10.10.30.0/24 | Any |
| 9 | Permit | Any | Any | Any |

### NAT

A standard ACL (`access-list 1`) permits only `10.10.20.0/24` and `10.10.30.0/24`. Those sources are translated to the WAN interface address (`198.51.100.2`) with PAT overload. VLANs 10, 40 and 50 are not translated and therefore cannot get replies from the internet; the ACLs above are what actually blocks them.

---

## Hardening summary

| Area | Configuration |
|---|---|
| Device access | `enable secret`, password encryption, login banner, console and VTY idle timeouts |
| Remote management | SSH version 2 with a local user and a 2048-bit RSA key, `transport input ssh` (Telnet disabled), `no ip domain-lookup` |
| Management scope | Switch is reachable only from the management VLAN, which STAFF-IN only opens to the admin PC. The router's VTY lines use an `access-class` that only accepts the admin PC |
| Layer 2 | Port security (sticky, maximum 1, violation `restrict`) on Fa0/1 - Fa0/10, PortFast and BPDU Guard on Fa0/1 - Fa0/12 |
| Unused ports | `shutdown`, parked in VLAN 999 and labelled `UNUSED` |
| Trunk | Allowed VLAN list limited to 10, 20, 30, 40, 50; native VLAN 999 |
| Wi-Fi | WPA2-PSK with a different passphrase per SSID, one SSID per VLAN |

The console idle timeout was disabled during lab work to avoid repeated logins; the production value is 5 minutes (`exec-timeout 5 0`).

---

## Verification

Each test is documented with a screenshot in `docs/evidence/`.

| # | Category | Test | Expected | Result |
|---|---|---|---|---|
| 1 | Connectivity | PCs ping their gateway and the office server | Success | Pass |
| 2 | DHCP | All PCs lease 10.10.20.200-220, X-SMP-01 leases 10.10.50.x, GST-01 leases 10.10.30.x | Success | Pass |
| 3 | DNS and HTTP | `http://file.x.local` opens from a staff PC (name resolves to 10.10.20.15) | Success | Pass |
| 4 | FTP | Staff PC logs in to X-SRV-01 over FTP | Success | Pass |
| 5 | NAT | Staff PC and GST-01 ping 203.0.113.2 | Success | Pass |
| 6 | NAT scope | Camera and staff Wi-Fi ping 203.0.113.2 | Fail | Pass |
| 7 | Guest isolation | GST-01 pings or browses to X-SRV-01 and staff devices | Fail | Pass |
| 8 | Staff Wi-Fi | X-SMP-01 opens `http://10.10.20.15` | Success | Pass |
| 9 | Staff Wi-Fi | X-SMP-01 reaches the internet or a staff PC | Fail | Pass |
| 10 | Camera | X-CAM-01 uploads to X-SRV-01 over FTP | Success | Pass |
| 11 | Camera | X-CAM-01 reaches the internet | Fail | Pass |
| 12 | Management | Admin PC (X-PC-01) pings the switch (10.10.10.22) | Success | Pass |
| 13 | Management | Another staff PC (X-PC-02) pings 10.10.10.22 | Fail | Not yet run |
| 14 | SSH | Admin PC opens SSH to the switch and the router | Success | Pass |
| 15 | SSH | Telnet to the switch | Connection closed | Pass |
| 16 | SSH | SSH to the router from a non-admin source | Refused | Pass (refused from the switch's own address) |
| 17 | SSH | SSH to the router from X-PC-02 | Refused | Not yet run |
| 18 | Port security | Replace the PC on Fa0/7 with a new PC | Violation counter increases | Not yet run |
| 19 | Wi-Fi | Two wireless clients on one AP | Both work | Not yet run |

ACL hit counters (`show access-lists`) confirm which rule handled each test.

---

## Troubleshooting log

| Symptom | Cause | Fix |
|---|---|---|
| DHCP pool appeared as `<STAFF>` | The angle brackets of a command template were typed literally | Removed the pool and recreated it with the plain name |
| `ip address` rejected on a subinterface | The 802.1Q encapsulation was not set first | Set `encapsulation dot1Q <vlan>` before the IP address |
| `interface vlan 10` entered on the router | A switch-style SVI command was used instead of a subinterface | Removed the stray interface and created `Gi0/0.10` |
| Banner lost its first character | The first character after `banner motd` is the delimiter | Wrote the banner with `#` followed by a space |
| WAN link did not come up | The two /30 addresses were not in the same block (a network address was used as a host) | Used `.1` and `.2` of the same /30 block |
| Router showed no default route | Route is installed only when the exit interface is up/up | Brought up the ISP side first, then verified `show ip route` |
| Guest phone received a 169.254.x.x address | No DHCP reply reached the phone | Verified the wireless settings and renewed the DHCP request; the phone leased 10.10.30.200 |
| `http://dosya.x.local` returned "Host Name Unresolved" | The DNS record was created as `file.x.local` | Used the correct name |
| CLI kept returning to the login prompt | Console idle timeout of 5 minutes | Disabled the console timeout during lab work |
| `show interfaces trunk` printed nothing | The trunk was not operational yet (router side down) | Verified with `show interfaces <port> switchport` until the router side was up |
| `terminal length` not accepted | Command unsupported in this switch CLI | Exported configs with `show startup-config` and paged with the space bar |
| SSH to the router: "Connection refused" | Router had no local user and a missing or insufficient RSA key | Created the local user and regenerated a 2048-bit RSA key |
| SSH from the switch to the router refused | Expected: the VTY `access-class` only permits the admin PC | Documented as evidence that the restriction works |

---

## Known limitations

- **Single trunk:** all inter-VLAN traffic shares one 1 Gbps link to the router. A Layer 3 switch would remove this bottleneck.
- **No redundancy:** one router, one switch and one ISP link. Production designs add redundant uplinks (EtherChannel), a second switch and a backup line.
- **Stateless ACLs:** replies need explicit rules. A stateful firewall would track sessions automatically.
- **Wired staff DNS:** staff PCs only receive the internal DNS server, which has no forwarder, so internet access from wired PCs is tested by IP address. A second DNS entry in the staff pools would add name resolution for internet hosts.
- **Camera is simulated:** a PC stands in for the IP camera, and recording upload is simulated with FTP.
- **Admin access tied to one address:** acceptable in a lab, not a long-term access control.
- **Credentials:** the same lab password is used for privileged mode and the SSH user for convenience.

## What would change in a real deployment

- PoE switch for APs and cameras; Layer 3 core switch with SVIs for inter-VLAN routing
- 802.1X / WPA2-Enterprise for staff Wi-Fi and device health checks
- Central authentication (AAA with RADIUS/TACACS+) and unique credentials per device
- A dedicated out-of-band management network or jump host instead of a single reserved address
- Syslog and NTP for logging, SNMP or a monitoring tool, scheduled configuration backups
- A stateful firewall at the edge and DHCP snooping with Dynamic ARP Inspection on the switch

---

## Repository structure

```
x-company-office-network/
├── README.md
├── LICENSE
├── topology/
│   ├── x-office-network.pkt      Packet Tracer project file
│   └── topology.png              Topology screenshot
├── configs/
│   ├── X-RT-01.txt               Office router configuration
│   ├── X-SW-01.txt               Switch configuration (+ VLAN and trunk output)
│   └── ISP-RT-01.txt             Simulated ISP router configuration
└── docs/
    └── evidence/                 Test screenshots
```

## How to use

1. Open `topology/x-office-network.pkt` in Cisco Packet Tracer.
2. Compare device behaviour with the verification table above, or re-run the tests from the staff, guest and camera devices.
3. Review the saved configurations in `configs/`.

![Network topology](topology/topology.png)

> All passwords in this project are lab-only credentials and are intentionally not documented here. In a production network, credentials would be unique per device and managed centrally (AAA).

---

## Highlights

- **Five VLANs plus an unused/native VLAN**, with a router-on-a-stick design (802.1Q trunk, one subinterface per VLAN)
- **DHCP on the router** with excluded ranges so each pool only hands out a fixed, small range
- **NAT (PAT overload)** for the staff and guest VLANs only
- **Four inbound extended ACLs** (named, per VLAN) enforcing guest isolation, an internal-only staff Wi-Fi, a restricted camera VLAN and admin-only management access
- **Internal services** on a server: DNS, HTTP, FTP
- **Hardening:** SSH v2 only (no Telnet), SSH restricted to one admin PC with a VTY `access-class`, port security, PortFast with BPDU Guard, unused ports shut down in a black-hole VLAN, non-default native VLAN
- **Documentation:** IP/VLAN plan, port map, access policy, test evidence and a troubleshooting log

---

## Topology and devices

```
Internet server -- ISP-RT-01 -- X-RT-01 --(802.1Q trunk)-- X-SW-01 -- PCs, printer, server, camera, 2 APs
```

| Device | Model | Role |
|---|---|---|
| X-RT-01 | Cisco 2911 | Office router: inter-VLAN routing, DHCP, NAT, ACLs |
| X-SW-01 | Cisco 2960-24TT | Access switch: VLANs, port security |
| ISP-RT-01 | Cisco 2911 | Simulated ISP router |
| ISP-SRV-01 | Server | Simulated internet server (HTTP, DNS) |
| X-SRV-01 | Server | Office server (DNS, HTTP, FTP) |
| X-PC-01 to X-PC-07 | PC | Employee desktops (X-PC-01 is the admin PC) |
| X-PRNT-01 | Printer | Network printer |
| X-CAM-01 | PC | Simulates an IP camera |
| X-AP-01 | Access point | Staff Wi-Fi (SSID `X-STAFF`) |
| X-AP-02 | Access point | Guest Wi-Fi (SSID `X-GUEST`) |
| X-SMP-01 | Smartphone | Staff Wi-Fi test client |
| GST-01 | Smartphone | Guest Wi-Fi test client |

**Naming convention:** `X-<TYPE>-<NN>` for company devices. Simulated external devices (`ISP-...`) and the guest phone do not carry the `X-` prefix because they do not belong to the company.

---

## Addressing plan

### VLANs

| VLAN | Name | Subnet | Gateway | DHCP range | Purpose |
|---|---|---|---|---|---|
| 10 | MANAGEMENT | 10.10.10.0/24 | 10.10.10.1 | none (static only) | Switch and router management |
| 20 | STAFF | 10.10.20.0/24 | 10.10.20.1 | .200 - .220 | Wired PCs, printer, office server |
| 30 | GUEST | 10.10.30.0/24 | 10.10.30.1 | .200 - .220 | Guest Wi-Fi |
| 40 | CAMERA | 10.10.40.0/24 | 10.10.40.1 | none (static only) | IP camera |
| 50 | STAFF-WIFI | 10.10.50.0/24 | 10.10.50.1 | .200 - .220 | Staff Wi-Fi |
| 999 | UNUSED | - | - | - | Native VLAN on the trunk and parking VLAN for disabled ports |

Every gateway is the first usable address (`.1`) of its subnet and lives on a router subinterface.

### Static addresses

| Device | VLAN | IP address | Gateway |
|---|---|---|---|
| X-SW-01 (management SVI) | 10 | 10.10.10.22 | 10.10.10.1 |
| X-PC-01 (admin PC) | 20 | 10.10.20.10 | 10.10.20.1 |
| X-SRV-01 | 20 | 10.10.20.15 | 10.10.20.1 |
| X-PRNT-01 | 20 | 10.10.20.16 | 10.10.20.1 |
| X-CAM-01 | 40 | 10.10.40.21 | 10.10.40.1 |

The DHCP pools use the `.200 - .220` range; every other address of the subnet is excluded from DHCP so static devices can never collide with leased addresses.

### WAN links (point-to-point /30)

| Link | Device and interface | IP address |
|---|---|---|
| X-RT-01 to ISP-RT-01 | X-RT-01 Gi0/1 | 198.51.100.2/30 |
| | ISP-RT-01 Gi0/0 | 198.51.100.1/30 |
| ISP-RT-01 to ISP-SRV-01 | ISP-RT-01 Gi0/1 | 203.0.113.1/30 |
| | ISP-SRV-01 Fa0 | 203.0.113.2/30 (gateway 203.0.113.1) |

The WAN ranges come from the documentation-reserved blocks `198.51.100.0/24` and `203.0.113.0/24`, so they are public-looking (NAT is meaningful) without colliding with real internet addresses.

### Internal DNS records (X-SRV-01)

| Name | Address |
|---|---|
| file.x.local | 10.10.20.15 |
| printer.x.local | 10.10.20.16 |

---

## Switch port map (X-SW-01)

| Port | Connected device | VLAN | Mode | Description |
|---|---|---|---|---|
| Fa0/1 - Fa0/7 | X-PC-01 to X-PC-07 | 20 | access | X-PC-01 ... X-PC-07 |
| Fa0/8 | X-PRNT-01 | 20 | access | X-PRNT-01 |
| Fa0/9 | X-SRV-01 | 20 | access | X-SRV-01 |
| Fa0/10 | X-CAM-01 | 40 | access | X-CAM-01 |
| Fa0/11 | X-AP-01 | 50 | access | X-AP-01 |
| Fa0/12 | X-AP-02 | 30 | access | X-AP-02 |
| Fa0/13 - Fa0/24 | unused | 999 | shutdown | UNUSED |
| Gi0/1 | X-RT-01 | trunk | trunk | allowed 10,20,30,40,50, native 999 |
| Gi0/2 | unused | 999 | shutdown | UNUSED |

Each access point gets its own access port in its own VLAN, so one SSID maps to one VLAN. This sidesteps the limited multi-SSID/VLAN support of the Packet Tracer access points.

---

## Design decisions

| Decision | Reason |
|---|---|
| Router-on-a-stick instead of a Layer 3 switch | Uses a basic 2960 and demonstrates trunks, 802.1Q and subinterfaces. For 7 users the single 1 Gbps trunk is not a bottleneck |
| Native VLAN 999 on the trunk, with a matching native subinterface on the router | Keeps untagged traffic out of VLAN 1 and out of every user VLAN, which reduces the VLAN-hopping surface |
| No DHCP in MANAGEMENT and CAMERA | Management and camera devices use static addresses, so a rogue device cannot obtain an address in these networks |
| Separate VLAN for staff Wi-Fi (not the wired staff VLAN) | A compromised phone cannot reach wired PCs, the printer or management |
| Staff Wi-Fi is internal-only (no internet) | Limits data exfiltration from a compromised wireless device |
| Guest DNS points to the simulated ISP server | Guests never need to contact an internal server, so the guest rule stays a single deny for the whole internal range |
| NAT only for VLAN 20 and VLAN 30 | Management, camera and staff Wi-Fi networks do not need internet access |
| Port security (sticky, max 1) only on single-device ports | Many wireless clients share one AP port, so the rule would block legitimate devices there. AP ports rely on VLAN separation, ACLs and BPDU Guard instead |
| Admin access tied to one reserved address (X-PC-01, 10.10.20.10) | Simple and auditable for a lab. In production this would be a dedicated management workstation or jump host |

---

## Access control

All ACLs are named extended ACLs applied **inbound** on the router subinterface of the VLAN they protect. VLAN 10 (management) and the native subinterface carry no user devices, so they have no ACL (adding one risks locking out management).

Because ACLs are stateless, replies from the server to staff Wi-Fi and the camera enter the router on the STAFF subinterface. Explicit "reply" permits therefore sit **before** the deny rules in `STAFF-IN`.

### Policy

| Source | Destination | Service | Action |
|---|---|---|---|
| GUEST | Internet | Any | Allow |
| GUEST | All internal VLANs | Any | Deny |
| STAFF-WIFI | X-SRV-01 | DNS, HTTP, FTP | Allow |
| STAFF-WIFI | Everything else, including internet | Any | Deny |
| CAMERA | X-SRV-01 | FTP (recording upload) | Allow |
| CAMERA | Everything else, including internet | Any | Deny |
| STAFF | Internet | Any | Allow |
| STAFF | MANAGEMENT | Any | Allow only from the admin PC, deny for all others |
| STAFF | STAFF-WIFI, CAMERA, GUEST | Any | Deny |
| X-SRV-01 | STAFF-WIFI, CAMERA | Replies | Allow |
| Any VLAN | Router | DHCP (UDP 67/68) | Allow |

### GUEST-IN (Gi0/0.30)

| # | Action | Source | Destination | Service |
|---|---|---|---|---|
| 1 | Permit | Any | Any | DHCP (UDP 68 to 67) |
| 2 | Deny | Any | 10.10.0.0/16 | Any |
| 3 | Permit | Any | Any | Any |

### CAMERA-IN (Gi0/0.40)

| # | Action | Source | Destination | Service |
|---|---|---|---|---|
| 1 | Permit | 10.10.40.21 | 10.10.20.15 | FTP (TCP 20, 21) |
| 2 | Deny | Any | Any | Any |

### STAFF-WIFI-IN (Gi0/0.50)

| # | Action | Source | Destination | Service |
|---|---|---|---|---|
| 1 | Permit | Any | Any | DHCP (UDP 68 to 67) |
| 2 | Permit | 10.10.50.0/24 | 10.10.20.15 | DNS (UDP/TCP 53) |
| 3 | Permit | 10.10.50.0/24 | 10.10.20.15 | HTTP (TCP 80) |
| 4 | Permit | 10.10.50.0/24 | 10.10.20.15 | FTP (TCP 20, 21) |
| 5 | Deny | Any | Any | Any |

### STAFF-IN (Gi0/0.20)

| # | Action | Source | Destination | Service |
|---|---|---|---|---|
| 1 | Permit | Any | Any | DHCP (UDP 68 to 67) |
| 2 | Permit | 10.10.20.10 (admin PC) | 10.10.10.0/24 | Any |
| 3 | Deny | Any | 10.10.10.0/24 | Any |
| 4 | Permit | 10.10.20.15 (X-SRV-01) | 10.10.50.0/24 | Any (replies) |
| 5 | Permit | 10.10.20.15 (X-SRV-01) | 10.10.40.0/24 | Any (replies) |
| 6 | Deny | Any | 10.10.50.0/24 | Any |
| 7 | Deny | Any | 10.10.40.0/24 | Any |
| 8 | Deny | Any | 10.10.30.0/24 | Any |
| 9 | Permit | Any | Any | Any |

### NAT

A standard ACL (`access-list 1`) permits only `10.10.20.0/24` and `10.10.30.0/24`. Those sources are translated to the WAN interface address (`198.51.100.2`) with PAT overload. VLANs 10, 40 and 50 are not translated and therefore cannot get replies from the internet; the ACLs above are what actually blocks them.

---

## Hardening summary

| Area | Configuration |
|---|---|
| Device access | `enable secret`, password encryption, login banner, console and VTY idle timeouts |
| Remote management | SSH version 2 with a local user and a 2048-bit RSA key, `transport input ssh` (Telnet disabled), `no ip domain-lookup` |
| Management scope | Switch is reachable only from the management VLAN, which STAFF-IN only opens to the admin PC. The router's VTY lines use an `access-class` that only accepts the admin PC |
| Layer 2 | Port security (sticky, maximum 1, violation `restrict`) on Fa0/1 - Fa0/10, PortFast and BPDU Guard on Fa0/1 - Fa0/12 |
| Unused ports | `shutdown`, parked in VLAN 999 and labelled `UNUSED` |
| Trunk | Allowed VLAN list limited to 10, 20, 30, 40, 50; native VLAN 999 |
| Wi-Fi | WPA2-PSK with a different passphrase per SSID, one SSID per VLAN |

The console idle timeout was disabled during lab work to avoid repeated logins; the production value is 5 minutes (`exec-timeout 5 0`).

---

## Verification

Each test is documented with a screenshot in `docs/evidence/`.

| # | Category | Test | Expected | Result |
|---|---|---|---|---|
| 1 | Connectivity | PCs ping their gateway and the office server | Success | Pass |
| 2 | DHCP | All PCs lease 10.10.20.200-220, X-SMP-01 leases 10.10.50.x, GST-01 leases 10.10.30.x | Success | Pass |
| 3 | DNS and HTTP | `http://file.x.local` opens from a staff PC (name resolves to 10.10.20.15) | Success | Pass |
| 4 | FTP | Staff PC logs in to X-SRV-01 over FTP | Success | Pass |
| 5 | NAT | Staff PC and GST-01 ping 203.0.113.2 | Success | Pass |
| 6 | NAT scope | Camera and staff Wi-Fi ping 203.0.113.2 | Fail | Pass |
| 7 | Guest isolation | GST-01 pings or browses to X-SRV-01 and staff devices | Fail | Pass |
| 8 | Staff Wi-Fi | X-SMP-01 opens `http://10.10.20.15` | Success | Pass |
| 9 | Staff Wi-Fi | X-SMP-01 reaches the internet or a staff PC | Fail | Pass |
| 10 | Camera | X-CAM-01 uploads to X-SRV-01 over FTP | Success | Pass |
| 11 | Camera | X-CAM-01 reaches the internet | Fail | Pass |
| 12 | Management | Admin PC (X-PC-01) pings the switch (10.10.10.22) | Success | Pass |
| 13 | Management | Another staff PC (X-PC-02) pings 10.10.10.22 | Fail | Not yet run |
| 14 | SSH | Admin PC opens SSH to the switch and the router | Success | Pass |
| 15 | SSH | Telnet to the switch | Connection closed | Pass |
| 16 | SSH | SSH to the router from a non-admin source | Refused | Pass (refused from the switch's own address) |
| 17 | SSH | SSH to the router from X-PC-02 | Refused | Not yet run |
| 18 | Port security | Replace the PC on Fa0/7 with a new PC | Violation counter increases | Not yet run |
| 19 | Wi-Fi | Two wireless clients on one AP | Both work | Not yet run |

ACL hit counters (`show access-lists`) confirm which rule handled each test.

---

## Troubleshooting log

| Symptom | Cause | Fix |
|---|---|---|
| DHCP pool appeared as `<STAFF>` | The angle brackets of a command template were typed literally | Removed the pool and recreated it with the plain name |
| `ip address` rejected on a subinterface | The 802.1Q encapsulation was not set first | Set `encapsulation dot1Q <vlan>` before the IP address |
| `interface vlan 10` entered on the router | A switch-style SVI command was used instead of a subinterface | Removed the stray interface and created `Gi0/0.10` |
| Banner lost its first character | The first character after `banner motd` is the delimiter | Wrote the banner with `#` followed by a space |
| WAN link did not come up | The two /30 addresses were not in the same block (a network address was used as a host) | Used `.1` and `.2` of the same /30 block |
| Router showed no default route | Route is installed only when the exit interface is up/up | Brought up the ISP side first, then verified `show ip route` |
| Guest phone received a 169.254.x.x address | No DHCP reply reached the phone | Verified the wireless settings and renewed the DHCP request; the phone leased 10.10.30.200 |
| `http://dosya.x.local` returned "Host Name Unresolved" | The DNS record was created as `file.x.local` | Used the correct name |
| CLI kept returning to the login prompt | Console idle timeout of 5 minutes | Disabled the console timeout during lab work |
| `show interfaces trunk` printed nothing | The trunk was not operational yet (router side down) | Verified with `show interfaces <port> switchport` until the router side was up |
| `terminal length` not accepted | Command unsupported in this switch CLI | Exported configs with `show startup-config` and paged with the space bar |
| SSH to the router: "Connection refused" | Router had no local user and a missing or insufficient RSA key | Created the local user and regenerated a 2048-bit RSA key |
| SSH from the switch to the router refused | Expected: the VTY `access-class` only permits the admin PC | Documented as evidence that the restriction works |

---

## Known limitations

- **Single trunk:** all inter-VLAN traffic shares one 1 Gbps link to the router. A Layer 3 switch would remove this bottleneck.
- **No redundancy:** one router, one switch and one ISP link. Production designs add redundant uplinks (EtherChannel), a second switch and a backup line.
- **Stateless ACLs:** replies need explicit rules. A stateful firewall would track sessions automatically.
- **Wired staff DNS:** staff PCs only receive the internal DNS server, which has no forwarder, so internet access from wired PCs is tested by IP address. A second DNS entry in the staff pools would add name resolution for internet hosts.
- **Camera is simulated:** a PC stands in for the IP camera, and recording upload is simulated with FTP.
- **Admin access tied to one address:** acceptable in a lab, not a long-term access control.
- **Credentials:** the same lab password is used for privileged mode and the SSH user for convenience.

## What would change in a real deployment

- PoE switch for APs and cameras; Layer 3 core switch with SVIs for inter-VLAN routing
- 802.1X / WPA2-Enterprise for staff Wi-Fi and device health checks
- Central authentication (AAA with RADIUS/TACACS+) and unique credentials per device
- A dedicated out-of-band management network or jump host instead of a single reserved address
- Syslog and NTP for logging, SNMP or a monitoring tool, scheduled configuration backups
- A stateful firewall at the edge and DHCP snooping with Dynamic ARP Inspection on the switch

---

## Repository structure

```
x-company-office-network/
├── README.md
├── LICENSE
├── topology/
│   ├── x-office-network.pkt      Packet Tracer project file
│   └── topology.png              Topology screenshot
├── configs/
│   ├── X-RT-01.txt               Office router configuration
│   ├── X-SW-01.txt               Switch configuration (+ VLAN and trunk output)
│   └── ISP-RT-01.txt             Simulated ISP router configuration
└── docs/
    └── evidence/                 Test screenshots
```

## How to use

1. Open `topology/x-office-network.pkt` in Cisco Packet Tracer.
2. Compare device behaviour with the verification table above, or re-run the tests from the staff, guest and camera devices.
3. Review the saved configurations in `configs/`.
