# Enterprise Network – Cisco Packet Tracer

## Project Overview

A practical enterprise network project designed for a fictional company with 70 employees, five departments and two office floors.

The project demonstrates the progressive design, implementation, configuration, security and troubleshooting of an enterprise network infrastructure.

## Project Versions

### V01 – Initial Network Topology

[View Project File (.pkt)](Enterprise-Network-V01-Initial-Topology.pkt)

- Enterprise network design and departmental layout
- Network device selection and capacity planning
- Core and access switch architecture
- Server room and ISP infrastructure
- Wireless network and printer planning

### V02 – Physical and Wireless Connectivity

[View Project File (.pkt)](Enterprise-Network-V02-Physical-and-Wireless-Connectivity.pkt)

- Physical cabling and switch port allocation
- Router interface activation using CLI and GUI
- Corporate, BYOD and Guest wireless configuration
- WPA2-PSK authentication and AES encryption
- Wireless adapter installation and device connectivity
- Interface verification and wireless troubleshooting
- Access point isolation testing and BSSID identification

### V04 – VLANs, Routing, DHCP and Connectivity

[View Project File (.pkt)](Enterprise-Network-V04-Vlans-Connectivity.pkt)

Building on V01 and V02, this version focuses on logical network segmentation, Layer 3 switching, centralised IP address management and internal network connectivity.

- IPv4 addressing and subnetting
- Creation of ten VLANs
- Departmental VLAN and access port assignment
- Dedicated VLANs for servers, printers, Corporate Wi-Fi, BYOD and Guest devices
- IEEE 802.1Q trunk configuration
- Allowed VLAN configuration
- Spanning Tree forwarding verification
- Switch Virtual Interface (SVI) configuration
- Default gateway configuration
- Layer 3 inter-VLAN routing
- Routing table verification
- Centralised DHCP server configuration
- DHCP relay using IP helper addresses
- Dynamic IP allocation for wired and wireless clients
- Static IP configuration for servers and printers
- Corporate wireless association troubleshooting
- Internal network connectivity testing
- Configuration verification and saving

#### V04 Connectivity Test Results

| Test | Description                          | Result |
| ---- | ------------------------------------ | ------ |
| 01   | Same VLAN – Same Switch              | PASS   |
| 02   | Same VLAN – Different Switches       | PASS   |
| 03   | Different VLANs – Same Switch        | PASS   |
| 04   | Different VLANs – Different Switches | PASS   |
| 05   | Internal Server Connectivity         | PASS   |
| 06   | Network Printer Connectivity         | PASS   |
| 07   | Corporate Wireless Connectivity      | PASS   |
| 08   | BYOD and Guest Connectivity          | PASS   |

These tests establish baseline internal IP connectivity before the implementation of access control lists and security restrictions.

Printer testing confirms network reachability rather than actual print functionality.

### V05 – Network Services, External Connectivity and Security

[View Project File (.pkt)](Enterprise-Network-V05-Final-Implementation.pkt)

Building on V04, this version focuses on DNS services, external network access, network security and secure remote administration.

- Internal DNS server configuration
- DNS A records for internal servers and network printers
- Edge router and ISP router connectivity
- Core switch and edge router Layer 3 connectivity
- ISP router and external web server connectivity
- Router interface IP address configuration
- Static routing and default routing
- NAT/PAT configuration using interface overload
- External network connectivity testing
- Extended Access Control List (ACL) configuration
- Guest VLAN access restrictions
- BYOD VLAN access restrictions
- DHCP and DNS exceptions within security policies
- Switch port security on 40 desktop access ports
- Sticky MAC address configuration
- Restrict violation mode configuration
- Controlled MAC address violation testing
- Security violation counter verification
- Connectivity recovery after restoring the authorised MAC address
- Shutdown of unused ports on all three switches
- SSH version 2 configuration on the core switch
- RSA 2048-bit key generation
- Local administrator authentication
- SSH access restrictions for the IT Support VLAN
- Authorised and unauthorised SSH connection testing
- External DNS record configuration
- HTTP web server connectivity testing
- Configuration verification and saving

#### V05 Connectivity and Security Test Results

| Test                                        | Expected Behaviour     | Result |
| ------------------------------------------- | ---------------------- | ------ |
| 01 – Corporate PC to internal server        | Allowed                | PASS   |
| 02 – Corporate PC to external server        | Allowed                | PASS   |
| 03 – Guest device to internal server (ICMP) | Blocked                | PASS   |
| 04 – Guest device to external server        | Allowed                | PASS   |
| 05 – BYOD device to internal server (ICMP)  | Blocked                | PASS   |
| 06 – BYOD device to external server         | Allowed                | PASS   |
| 07 – Authorised MAC address                 | Allowed                | PASS   |
| 08 – Unauthorised MAC address               | Blocked                | PASS   |
| 09 – Security violation counter             | Violation recorded     | PASS   |
| 10 – Original MAC address restored          | Connectivity recovered | PASS   |
| 11 – SSH from IT Support VLAN               | Allowed                | PASS   |
| 12 – SSH from Management VLAN               | Blocked                | PASS   |
| 13 – Corporate DNS and HTTP access          | Allowed                | PASS   |
| 14 – Guest DNS and HTTP access              | Allowed                | PASS   |
| 15 – BYOD DNS and HTTP access               | Allowed                | PASS   |

These tests demonstrate that external network access remains available while the implemented security policies restrict selected internal access and unauthorised network administration.

Guest and BYOD devices retain access to the required DNS and DHCP services.

The external network and web server represent a simulated internet environment within Cisco Packet Tracer.

## Technical Documentation

### V01 & V02 – Implementation Report

[View Implementation Report – V01 & V02 (PDF)](Enterprise-Network-Implementation-Report-V01-V02.pdf)

The report includes implementation steps, configuration screenshots, interface verification, wireless connectivity and troubleshooting procedures.

### V04 – Implementation Report

[View Implementation Report – V04 (PDF)](Enterprise-Network-Implementation-Report-V04.pdf)

A nine-page technical report documenting VLAN configuration, trunking, Layer 3 routing, centralised DHCP, IP addressing and connectivity testing.

The report includes 48 implementation screenshots, configuration verification, troubleshooting procedures and test results.

### V05 – Implementation Report

[View Implementation Report – V05 (PDF)](Enterprise-Network-Implementation-Report-V05.pdf)

An eight-page technical report documenting DNS configuration, external routing, NAT/PAT, access control, port security, secure remote administration and connectivity testing.

The report explains what was configured, how each configuration was implemented, why it was required and how the results were verified.

It includes 36 practical implementation screenshots, configuration examples, security tests and troubleshooting procedures.

## How to Open the Packet Tracer Files

A compatible version of Cisco Packet Tracer must be installed on your computer.

1. Click on the desired `.pkt` project file above.
2. Click the **Download raw file** button on GitHub.
3. Launch Cisco Packet Tracer.
4. Go to **File > Open**.
5. Select the downloaded `.pkt` file.

You can then explore the network topology, inspect device configurations and test the implemented network features.

GitHub does not support opening `.pkt` files directly in the browser.

Each version represents a different stage of network implementation.

## Implementation Progress

### Network Design and Physical Infrastructure

- [x] Enterprise network topology
- [x] Network device selection
- [x] Physical cabling
- [x] Switch port allocation
- [x] Router interface activation
- [x] Physical interface verification

### Wireless Networking

- [x] Corporate wireless configuration
- [x] BYOD wireless configuration
- [x] Guest wireless configuration
- [x] WPA2-PSK and AES configuration
- [x] Wireless adapter installation
- [x] Wireless connectivity troubleshooting

### Logical Network Configuration

- [x] IPv4 addressing and subnetting
- [x] VLAN creation
- [x] Access port configuration
- [x] Trunk port configuration
- [x] Allowed VLAN configuration
- [x] Spanning Tree forwarding verification
- [x] SVI and default gateway configuration
- [x] Inter-VLAN routing
- [x] Routing table verification

### Network Services

- [x] Centralised DHCP configuration
- [x] DHCP relay configuration
- [x] Dynamic IP address allocation
- [x] Static IP configuration for servers
- [x] Static IP configuration for printers
- [x] DNS server configuration
- [x] Internal DNS records
- [x] External DNS record
- [x] HTTP web server configuration

### External Network Connectivity

- [x] Router IP address configuration
- [x] Core switch routed interface configuration
- [x] Static routing
- [x] Default route configuration
- [x] NAT/PAT configuration
- [x] External network connectivity

### Network Security

- [x] Access Control Lists (ACLs)
- [x] BYOD access restrictions
- [x] Guest network isolation through routed ACLs
- [x] DHCP and DNS access exceptions
- [x] Core switch SSH configuration
- [x] SSH access restrictions
- [x] Switch port security
- [x] Sticky MAC address configuration
- [x] Restrict violation mode
- [x] Unused switch port shutdown
- [ ] Departmental access restrictions
- [ ] Additional server and printer access restrictions

### Testing and Validation

- [x] Same-VLAN connectivity testing
- [x] Cross-switch connectivity testing
- [x] Inter-VLAN connectivity testing
- [x] Server connectivity testing
- [x] Printer network connectivity testing
- [x] Corporate wireless connectivity testing
- [x] BYOD and Guest baseline connectivity testing
- [x] DNS resolution testing for the external web server
- [x] External connectivity testing
- [x] Guest and BYOD ACL testing
- [x] Port security violation testing
- [x] Security violation counter verification
- [x] Connectivity recovery testing
- [x] Authorised SSH connection testing
- [x] Unauthorised SSH connection testing
- [x] Corporate, BYOD and Guest HTTP testing
- [ ] Additional internal DNS resolution verification
- [ ] Active NAT translation table verification
- [ ] Additional ACL and security policy verification
- [ ] Telnet rejection testing
- [ ] Simulation Mode packet flow analysis
- [ ] Additional controlled troubleshooting scenarios
- [ ] Final network validation

### Network Documentation

- [x] V01 and V02 implementation report
- [x] V04 implementation report
- [x] V05 implementation report
- [ ] Complete IP addressing and VLAN table
- [ ] Network access control matrix
- [ ] Router and switch configuration files
- [ ] Final implementation and testing report

## Project Status

**In Progress – Current Version: V05**

Physical and wireless connectivity, VLAN segmentation, inter-VLAN routing, centralised DHCP, DNS, static routing, NAT/PAT and external network connectivity have been implemented.

Network security has been improved through Guest and BYOD access restrictions, switch port security, unused port shutdown and restricted SSH administration.

The next stage, V06, will focus on final network validation, packet flow analysis, additional security verification, controlled troubleshooting and configuration documentation.

Previous versions and technical reports will remain available to demonstrate the progressive development of the network infrastructure.

All configurations and credentials are intended exclusively for a simulated laboratory environment.

---

[Back to Main Project](../README.md)
