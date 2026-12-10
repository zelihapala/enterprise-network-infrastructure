# Enterprise Network & Windows Server Infrastructure

**Status:** In Progress | **Type:** Hands-on Technical Lab

## Project Overview

This hands-on project simulates the design, implementation, configuration and management of an enterprise IT infrastructure for a fictional company with 70 employees across five departments.

Using Cisco Packet Tracer and Oracle VirtualBox, the project combines enterprise networking with Windows client-server administration, covering network segmentation, switching, routing, wireless connectivity, virtualization, DHCP, DNS and network security.

The project follows a structured implementation process, from initial infrastructure design to configuration, connectivity testing, security verification and systematic troubleshooting.

The objective is to develop and demonstrate practical technical skills relevant to IT Support, Network Administration, System Administration and Cybersecurity through realistic lab scenarios, technical documentation and verified implementation results.

## Company Scenario

A fictional company with 70 employees across two floors and five departments.

| Department | Desktops | Laptops |  Total |
| ---------- | -------: | ------: | -----: |
| Management |        2 |       3 |      5 |
| Finance    |        8 |       2 |     10 |
| HR         |        3 |       2 |      5 |
| Sales      |       22 |      18 |     40 |
| IT Support |        5 |       5 |     10 |
| **Total**  |   **40** |  **30** | **70** |

### Network Infrastructure

- 1 × Cisco ISR4331 Edge Router
- 1 × Cisco 1941 ISP Router
- 1 × Cisco 3650-24PS Layer 3 Core Switch
- 2 × Cisco 2960-24TT Access Switches
- 2 × Internal Servers and 1 External Web Server
- 4 × Wireless Access Points and 2 Network Printers
- 2 × BYOD Smartphones and 1 Guest Tablet
- 1 × Internet Cloud (symbolic)

Packet Tracer and VirtualBox are separate lab environments representing the same company.

## Project Objectives & Progress

### Infrastructure and Wireless Networking

- [x] Company scenario and initial network topology
- [x] Windows 11 client deployment
- [x] Physical network cabling
- [x] Switch port allocation and interface verification
- [x] Router interface activation using CLI and GUI
- [x] Corporate, BYOD and guest wireless configuration
- [x] Wireless device association and troubleshooting

### Switching, Routing and Network Services

- [x] Internal IPv4 addressing and subnetting
- [x] VLAN creation and access port assignment
- [x] Trunk port and allowed VLAN configuration
- [x] Spanning Tree forwarding verification
- [x] SVI and default gateway configuration
- [x] Layer 3 inter-VLAN routing
- [x] Routing table verification
- [x] Centralised DHCP configuration in Packet Tracer
- [x] DHCP relay configuration
- [x] Dynamic IP allocation for wired and wireless clients
- [x] Static IP configuration for servers and printers
- [x] Internal network connectivity testing
- [ ] DNS configuration in Packet Tracer
- [ ] Edge router IP configuration
- [ ] Static and default routing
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
- [ ] Network segmentation and security verification

### Windows Server Infrastructure

- [ ] Windows Server deployment
- [ ] Isolated client-server network
- [ ] Windows Server DHCP services
- [ ] Windows Server DNS services
- [ ] Client-server connectivity testing
- [ ] Windows network troubleshooting

### Final Testing and Validation

- [ ] End-to-end network testing
- [ ] Packet flow analysis
- [ ] Network security testing
- [ ] Controlled fault simulation and troubleshooting
- [ ] Final infrastructure validation

## Completed Work – Windows 11 Client Deployment

A Windows 11 Enterprise virtual machine was successfully deployed, configured and tested using Oracle VirtualBox.

### Virtual Machine Configuration

| Component        | Configuration                    |
| ---------------- | -------------------------------- |
| Hypervisor       | Oracle VirtualBox                |
| Operating System | Windows 11 Enterprise Evaluation |
| Hostname         | CLIENT-01                        |
| RAM              | 4 GB                             |
| Virtual CPU      | 2                                |
| Virtual Disk     | 80 GB                            |
| Firmware         | EFI                              |
| Network Mode     | NAT                              |

### Implementation Stages

1. Virtual machine creation and hardware configuration.
2. Windows 11 installation and local administrator setup.
3. Guest Additions installation and hostname configuration.
4. IP configuration, connectivity and DNS testing.
5. Snapshot creation, verification and safe shutdown.

### Network Verification

| Test                  | Result        |
| --------------------- | ------------- |
| IPv4 Address          | 10.0.2.15     |
| Subnet Mask           | 255.255.255.0 |
| Default Gateway       | 10.0.2.2      |
| Gateway Connectivity  | Passed        |
| Internet Connectivity | Passed        |
| DNS Resolution        | Passed        |
| Browser Access        | Passed        |
| Snapshot Verification | Passed        |

These tests were performed using VirtualBox NAT networking. The isolated client-server network is planned for a later stage.

## Completed Work – Cisco Packet Tracer

### V01 – Initial Network Topology

- Enterprise network architecture and departmental layout
- Network device selection and capacity planning
- Core and access switch architecture
- Server room, ISP and wireless infrastructure planning

### V02 – Physical and Wireless Connectivity

- Physical cabling and switch port allocation
- Cisco IOS interface verification
- Router interface activation using CLI and GUI
- Corporate, BYOD and guest wireless configuration
- WPA2-PSK authentication and AES encryption
- Wireless adapter installation
- Wireless association for 30 corporate laptops, two BYOD smartphones and one guest tablet
- Wireless troubleshooting and BSSID identification

### V04 – VLANs, Routing, DHCP and Connectivity

Building on the physical and wireless infrastructure established in V01 and V02, V04 introduces logical network segmentation, Layer 3 routing, centralised IP address management and internal network connectivity.

- Configuration of ten VLANs
- IPv4 addressing and subnetting
- Departmental access port assignment
- IEEE 802.1Q trunk configuration
- Allowed VLAN and Spanning Tree verification
- SVI and default gateway configuration
- Inter-VLAN routing on the Layer 3 core switch
- Centralised DHCP server configuration
- DHCP relay using IP helper addresses
- Dynamic IP allocation for wired and wireless devices
- Static IP configuration for servers and printers
- Corporate wireless association troubleshooting
- Internal network connectivity testing and verification

### VLAN and IPv4 Addressing Plan

| VLAN | Purpose         | Network          | Default Gateway |
| ---: | --------------- | ---------------- | --------------- |
|   10 | Management      | 192.168.10.0/24  | 192.168.10.1    |
|   20 | Finance         | 192.168.20.0/24  | 192.168.20.1    |
|   30 | HR              | 192.168.30.0/24  | 192.168.30.1    |
|   40 | Sales           | 192.168.40.0/24  | 192.168.40.1    |
|   50 | IT Support      | 192.168.50.0/24  | 192.168.50.1    |
|   60 | Servers         | 192.168.60.0/24  | 192.168.60.1    |
|   70 | Corporate Wi-Fi | 192.168.70.0/24  | 192.168.70.1    |
|   80 | BYOD            | 192.168.80.0/24  | 192.168.80.1    |
|   90 | Guest           | 192.168.90.0/24  | 192.168.90.1    |
|  100 | Printers        | 192.168.100.0/24 | 192.168.100.1   |

### Internal Connectivity Verification

| Test                                 | Result |
| ------------------------------------ | ------ |
| Same VLAN – Same Switch              | PASS   |
| Same VLAN – Different Switches       | PASS   |
| Different VLANs – Same Switch        | PASS   |
| Different VLANs – Different Switches | PASS   |
| Internal Server Connectivity         | PASS   |
| Network Printer Connectivity         | PASS   |
| Corporate Wireless Connectivity      | PASS   |
| BYOD and Guest Connectivity          | PASS   |

All eight connectivity test categories passed, establishing baseline internal network reachability before security restrictions are applied.

Printer testing confirms network reachability rather than actual print functionality.

### Current Implementation Status

Physical and wireless connectivity, VLAN segmentation, inter-VLAN routing, centralised DHCP and internal IP connectivity have been implemented.

DNS services, external routing, NAT/PAT and security restrictions remain pending in Packet Tracer.

The observed 100 Mbps uplink speed requires further investigation.

[Explore Packet Tracer Project Versions and Documentation](packet-tracer/)

## Technical Documentation

### Windows 11 Client Deployment

- [Windows 11 Client Deployment – Technical Report](docs/Windows11-Client-Deployment.pdf)
- [Windows 11 Implementation – 25 Screenshots](screenshots/)
- [Windows 11 Deployment – Step-by-Step Documentation](docs/windows-11-deployment.md)

### Cisco Packet Tracer

- [Packet Tracer Project Overview and Download Instructions](packet-tracer/README.md)
- [V01 – Initial Network Topology (.pkt)](packet-tracer/Enterprise-Network-V01-Initial-Topology.pkt)
- [V02 – Physical and Wireless Connectivity (.pkt)](packet-tracer/Enterprise-Network-V02-Physical-and-Wireless-Connectivity.pkt)
- [V01 & V02 – Network Implementation Report (PDF)](packet-tracer/Enterprise-Network-Implementation-Report-V01-V02.pdf)
- [V04 – VLANs, Routing, DHCP and Connectivity (.pkt)](packet-tracer/Enterprise-Network-V04-Vlans-Connectivity.pkt)
- [V04 – Network Implementation Report (PDF)](packet-tracer/Enterprise-Network-Implementation-Report-V04.pdf)

The V04 technical report contains nine pages and 48 implementation screenshots documenting network configuration, verification, troubleshooting and connectivity testing.

## Skills Demonstrated

### Windows and Virtualisation

- Virtual machine deployment
- Windows installation and local administration
- Virtual hardware configuration
- IPv4 configuration and connectivity testing
- DNS verification and snapshot management

### Networking

- Enterprise network architecture
- Network device selection
- Physical cabling and switch port management
- Cisco IOS CLI and interface configuration
- IPv4 addressing and subnetting
- VLAN configuration and logical network segmentation
- Access and trunk port configuration
- IEEE 802.1Q trunking
- Spanning Tree forwarding verification
- Layer 3 switching
- SVI and default gateway configuration
- Inter-VLAN routing
- Routing table interpretation
- Centralised DHCP configuration
- DHCP relay and IP helper addresses
- Static and dynamic IP addressing
- Wireless network configuration
- WPA2 authentication and AES encryption
- Wireless hardware installation
- MAC address and BSSID identification
- Server and printer network connectivity
- Network connectivity verification
- Systematic network troubleshooting

### Professional Skills

- Technical documentation
- Systematic problem-solving
- Configuration verification
- Technical troubleshooting
- Implementation planning
- Incremental project development
- Version control using Git and GitHub

---

This repository will be updated incrementally as each implementation stage is completed.

Previous Packet Tracer versions and technical reports will remain available to demonstrate the progressive development of the infrastructure.

All configurations are intended for a simulated laboratory environment.
