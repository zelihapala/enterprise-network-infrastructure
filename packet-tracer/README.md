# Enterprise Network – Cisco Packet Tracer

## Project Overview

A practical enterprise network project designed for a fictional company with 70 employees, five departments and two office floors.

The project demonstrates the progressive design, implementation, configuration and troubleshooting of an enterprise network infrastructure.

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

## Technical Documentation

### V01 & V02 – Implementation Report

[View Implementation Report – V01 & V02 (PDF)](Enterprise-Network-Implementation-Report-V01-V02.pdf)

The report includes implementation steps, configuration screenshots, interface verification, wireless connectivity and troubleshooting procedures.

### V04 – Implementation Report

[View Implementation Report – V04 (PDF)](Enterprise-Network-Implementation-Report-V04.pdf)

A nine-page technical report documenting VLAN configuration, trunking, Layer 3 routing, centralised DHCP, IP addressing and connectivity testing.

The report includes 48 implementation screenshots, configuration verification, troubleshooting procedures and test results.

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
- [ ] DNS configuration

### External Network Connectivity

- [ ] Router IP address configuration
- [ ] Static routing
- [ ] Default route configuration
- [ ] NAT/PAT configuration
- [ ] External network connectivity

### Network Security

- [ ] Access Control Lists (ACLs)
- [ ] Departmental access restrictions
- [ ] BYOD access restrictions
- [ ] Guest network isolation
- [ ] Server and printer access restrictions
- [ ] SSH configuration
- [ ] Switch port security
- [ ] Unused switch port shutdown

### Testing and Validation

- [x] Same-VLAN connectivity testing
- [x] Cross-switch connectivity testing
- [x] Inter-VLAN connectivity testing
- [x] Server connectivity testing
- [x] Printer network connectivity testing
- [x] Corporate wireless connectivity testing
- [x] BYOD and Guest baseline connectivity testing
- [ ] DNS resolution testing
- [ ] External connectivity testing
- [ ] ACL and network security testing
- [ ] Packet flow analysis
- [ ] Final network validation

## Project Status

**In Progress – Current Version: V04**

Physical and wireless connectivity, VLAN segmentation, inter-VLAN routing, centralised DHCP and internal network connectivity have been implemented.

The next stages will focus on DNS, external network connectivity, static routing, NAT/PAT and network security.

New project versions will be added as implementation progresses. Previous versions and technical reports will remain available to demonstrate the progressive development of the network infrastructure.

All configurations and credentials are intended exclusively for a simulated laboratory environment.

---

[Back to Main Project](../README.md)
