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

- [x] Company scenario and initial network topology
- [x] Windows 11 client deployment
- [x] Physical network cabling
- [x] Switch port allocation and interface verification
- [x] Router interface activation using CLI and GUI
- [x] Corporate, BYOD and guest wireless configuration
- [x] Wireless device association and troubleshooting
- [ ] IPv4 addressing and subnetting
- [ ] VLANs, trunking and inter-VLAN routing
- [ ] Static routing
- [ ] ACLs, NAT/PAT, SSH and port security
- [ ] Windows Server deployment
- [ ] Isolated client-server network
- [ ] DHCP and DNS services
- [ ] End-to-end network testing and troubleshooting
- [ ] Network segmentation and security verification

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

Physical links and wireless associations have been established. End-to-end IP connectivity, routing and network segmentation remain pending.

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
- Wireless network configuration
- WPA2 authentication and AES encryption
- Wireless hardware installation
- MAC address and BSSID identification
- Network troubleshooting

### Professional Skills

- Technical documentation
- Systematic problem-solving
- Configuration verification
- Version control using Git and GitHub

---

This repository will be updated incrementally as each implementation stage is completed.
