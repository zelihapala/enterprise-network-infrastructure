# Enterprise Network & Windows Server Infrastructure

**Status:** In Progress | **Type:** Hands-on Technical Lab

## Project Overview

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
- [ ] Physical network cabling
- [ ] IPv4 addressing and subnetting
- [ ] VLANs, trunking and inter-VLAN routing
- [ ] Corporate, BYOD and guest wireless networks
- [ ] ACLs, NAT/PAT, SSH and port security
- [ ] Windows Server deployment
- [ ] Isolated client-server network
- [ ] DHCP and DNS services
- [ ] Network testing and troubleshooting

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

## Technical Documentation

- [Windows 11 Client Deployment – Technical Report](docs/Windows11-Client-Deployment.pdf)
- [Windows 11 Implementation – 25 Screenshots](screenshots/)
- [Windows 11 Deployment – Step-by-Step Documentation](docs/windows-11-deployment.md)

## Skills Demonstrated

Virtualisation, Windows deployment, local administration, virtual hardware configuration, IPv4 addressing, connectivity testing, DNS verification, snapshot management and technical documentation.

---

This repository will be updated incrementally as each implementation stage is completed.
