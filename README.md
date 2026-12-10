# Enterprise Network & Windows Server Infrastructure

**Status:** In Progress | **Type:** Hands-on Technical Lab | **Packet Tracer Version:** V06 (Completed)

## Project Overview

This hands-on project simulates the design, implementation, configuration and management of an enterprise IT infrastructure for a fictional company with 70 employees across five departments.

Using Cisco Packet Tracer and Oracle VirtualBox, the project combines enterprise networking with Windows client-server administration, covering network segmentation, switching, routing, wireless connectivity, virtualisation, DHCP, DNS and network security.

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
- [x] DNS configuration in Packet Tracer
- [x] Internal and external DNS records
- [x] Edge router IP configuration
- [x] Static and default routing
- [x] NAT/PAT configuration
- [x] Simulated external network connectivity
- [x] External HTTP service configuration

### Network Security

- [x] Extended Access Control Lists (ACLs)
- [x] Standard ACL for SSH access
- [x] BYOD access restrictions
- [x] Guest network isolation from internal resources
- [x] DHCP and DNS exceptions for restricted networks
- [x] SSH version 2 configuration on the core switch
- [x] SSH access restricted to the IT Support VLAN
- [x] Switch port security on desktop access ports
- [x] Sticky MAC address learning
- [x] Port security restrict mode
- [x] Controlled MAC address violation testing
- [x] Connectivity recovery after a security violation
- [x] Unused switch port shutdown
- [x] Guest and BYOD security verification
- [ ] Remaining departmental access restrictions
- [ ] Additional server and printer access restrictions

### Windows Server Infrastructure

- [ ] Windows Server deployment
- [ ] Isolated client-server network
- [ ] Windows Server DHCP services
- [ ] Windows Server DNS services
- [ ] Client-server connectivity testing
- [ ] Windows network troubleshooting

### Final Testing and Validation

- [x] Internal network connectivity testing
- [x] External IP connectivity testing
- [x] External DNS and HTTP connectivity testing
- [x] Guest and BYOD ACL testing
- [x] Authorised corporate connectivity testing
- [x] Port security violation and recovery testing
- [x] Authorised and unauthorised SSH access testing
- [x] Additional NAT translation verification
- [ ] Additional ACL verification
- [ ] Telnet rejection testing
- [x] Packet flow analysis using Simulation Mode
- [x] ARP, ICMP, DHCP and DNS packet analysis
- [ ] Additional controlled fault simulation and troubleshooting
- [x] Network access matrix documentation
- [ ] Network configuration file documentation
- [ ] Final infrastructure validation
- [x] DHCP address release and renewal
- [x] Inbound and outbound PDU inspection
- [x] DNS resolution verification using nslookup
- [x] IP addressing and VLAN table documentation
- [x] Final Packet Tracer validation within the selected lab scope
- [x] V06 technical report

Additional departmental access restrictions, separate Telnet testing, further ACL verification and individual configuration file exports remain available for future development.

Final infrastructure validation will also include the Windows Server and client-server networking stages.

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

### V04 – Internal Connectivity Verification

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

All eight connectivity test categories passed, establishing baseline internal network reachability before security restrictions were applied.

Printer testing confirms network reachability rather than actual print functionality.

### V05 – DNS, External Connectivity and Network Security

V05 builds on the existing network by introducing DNS services, simulated external network access and additional security controls.

The aim is to provide external connectivity while protecting internal resources and maintaining network access for authorised users.

#### DNS and External Connectivity

- Internal DNS server configuration
- DNS A records for internal servers and network printers
- External web server DNS record
- Edge router and ISP network configuration
- Static and default routing
- NAT/PAT configuration
- External IP connectivity testing
- HTTP service configuration and browser testing

#### Network Access Control

- Extended ACL configuration for Guest and BYOD VLANs
- Restrictions on access to internal network resources
- DHCP and DNS traffic exceptions
- External connectivity maintained for Guest and BYOD devices
- Corporate user connectivity verification
- ACL match counter verification

#### Switch Port Security

- Port security configured on 40 desktop access ports
- Maximum of one secure MAC address per protected port
- Sticky MAC address learning
- Restrict violation mode
- Secure MAC address table verification
- Controlled MAC address change to simulate an unauthorised device
- Security violation counter verification
- Restoration of the original MAC address
- Successful connectivity recovery

#### Switch Hardening and Secure Remote Access

- Shutdown of unused ports on both access switches
- Shutdown of unused ports on the core switch
- Local administrator authentication
- Generation of 2048-bit RSA keys
- SSH version 2 configuration
- SSH-only remote access on configured VTY lines
- Standard ACL restricting SSH access to the IT Support VLAN
- Successful authorised SSH login
- Rejection of an unauthorised SSH connection

### V05 – Security and Connectivity Verification

| Test                               | Expected Behaviour        | Result |
| ---------------------------------- | ------------------------- | ------ |
| Corporate PC to internal server    | Allowed                   | PASS   |
| Corporate PC to external server    | Allowed                   | PASS   |
| Guest tablet to internal server    | Blocked                   | PASS   |
| Guest tablet to external server    | Allowed                   | PASS   |
| BYOD smartphone to internal server | Blocked                   | PASS   |
| BYOD smartphone to external server | Allowed                   | PASS   |
| Sticky MAC address learning        | Successful                | PASS   |
| Unauthorised MAC address traffic   | Blocked                   | PASS   |
| Security violation counter         | Increased                 | PASS   |
| Original MAC address restored      | Connectivity recovered    | PASS   |
| Unused switch ports                | Administratively disabled | PASS   |
| IT Support SSH connection          | Allowed                   | PASS   |
| Management PC SSH connection       | Blocked                   | PASS   |
| Corporate HTTP and DNS access      | Allowed                   | PASS   |
| Guest HTTP and DNS access          | Allowed                   | PASS   |
| BYOD HTTP and DNS access           | Allowed                   | PASS   |

The security tests demonstrate that the implemented controls restrict selected unauthorised traffic while maintaining the required connectivity.

External connectivity represents a simulated ISP and web server environment within Cisco Packet Tracer rather than access to the live internet.

### V06 – Final Validation and Packet Analysis

V06 builds on the previous implementation stages by examining network traffic, verifying active NAT translations and documenting the completed Packet Tracer infrastructure.

The aim is to understand how network protocols operate within the configured environment and develop practical skills in packet inspection, network verification and troubleshooting.

#### Simulation Mode and Packet Analysis

- Cisco Packet Tracer Simulation Mode
- Protocol filtering and event list inspection
- ARP broadcast and Gratuitous ARP packet analysis
- ICMP packet analysis
- DHCP packet analysis
- DHCP address release and renewal
- DNS query and response analysis
- Inbound and outbound PDU inspection
- Ethernet and wireless frame inspection
- Source and destination MAC address inspection
- Source and destination IPv4 address inspection
- UDP source and destination port inspection
- DNS resolution using nslookup

#### NAT/PAT Verification

- External connectivity testing
- Active NAT translation table inspection on R1
- Inside Local and Inside Global address identification
- Outside Global address identification
- Verification of ICMP address translation

The NAT translation table confirmed that internal client traffic was successfully translated by the edge router.

#### Network Documentation

- IP addressing and VLAN table
- Network access control matrix
- Packet analysis screenshots
- NAT translation verification screenshots
- Final Packet Tracer project file
- Final technical implementation report

### V06 – Final Validation Results

| Test                 | Observation                                    | Result   |
| -------------------- | ---------------------------------------------- | -------- |
| ARP Packet Analysis  | Broadcast traffic and ARP fields inspected     | Verified |
| ICMP Packet Analysis | ICMP traffic and packet headers inspected      | Verified |
| DHCP Packet Analysis | DHCP traffic and UDP ports 67 and 68 inspected | Verified |
| DHCP Address Renewal | Client IPv4 configuration successfully renewed | PASS     |
| DNS Packet Analysis  | DNS query and response packets inspected       | Verified |
| DNS Resolution       | www.example.com resolved to 203.0.113.10       | PASS     |
| NAT/PAT Verification | Active address translations displayed on R1    | PASS     |

Simulation Mode was used to observe selected network protocols and examine packet information within the implemented infrastructure.

DHCP packet inspection and successful IP address renewal were verified. The complete four-stage DHCP DORA process was not individually captured.

The V06 technical report documents the practical validation activities, IP addressing and VLAN allocation, and the network access control matrix.

### Current Implementation Status

**Current Packet Tracer Version: V06 – Completed**

Physical and wireless connectivity, VLAN segmentation, inter-VLAN routing, centralised DHCP, DNS, external routing, NAT/PAT and selected network security controls have been implemented.

Packet flow analysis, DHCP address renewal, DNS resolution and active NAT translation verification have also been completed.

The observed 100 Mbps uplink speed remains an item for further investigation.

The Packet Tracer implementation is complete within the selected lab scope. Additional configuration verification, controlled troubleshooting scenarios and individual configuration file exports remain available for future development.

The next stage of the project will focus on Windows Server infrastructure deployment, isolated virtual networking, DHCP, DNS and client-server connectivity using Oracle VirtualBox.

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
- [V05 – DNS, External Connectivity and Network Security (.pkt)](packet-tracer/Enterprise-Network-V05-Final-Implementation.pkt)
- [V05 – Network Implementation Report (PDF)](packet-tracer/Enterprise-Network-Implementation-Report-V05.pdf)
- [V06 – Final Validation and Packet Analysis (.pkt)](packet-tracer/Enterprise-Network-V06-Final-Validation.pkt)
- [V06 – Final Validation Report (PDF)](packet-tracer/Enterprise-Network-Implementation-Report-V06.pdf)

The V04 technical report contains nine pages and 48 implementation screenshots documenting network configuration, verification, troubleshooting and connectivity testing.

The V05 technical report contains eight pages documenting DNS, external routing, NAT/PAT, network security, controlled security violation testing and connectivity verification through practical implementation screenshots.

The V06 technical report contains six pages documenting ARP, ICMP, DHCP and DNS packet analysis, NAT translation verification, IP addressing, VLAN allocation and the network access control matrix.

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
- Static and default routing
- Centralised DHCP configuration
- DHCP relay and IP helper addresses
- Static and dynamic IP addressing
- DNS server configuration and name resolution
- DNS A record management
- NAT/PAT configuration
- Wireless network configuration
- WPA2 authentication and AES encryption
- Wireless hardware installation
- MAC address and BSSID identification
- Server and printer network connectivity
- HTTP connectivity testing
- Internal and external network connectivity verification
- Systematic network troubleshooting
- Simulation Mode and packet flow analysis
- ARP and ICMP packet inspection
- DHCP packet inspection and address renewal
- DNS query and response analysis
- Protocol filtering and event list interpretation
- PDU inspection
- Ethernet and wireless frame interpretation
- IPv4 and UDP header inspection
- NAT translation table interpretation
- IP addressing and VLAN documentation

### Network Security

- Standard and extended Access Control Lists
- Guest network isolation
- BYOD access restrictions
- Network segmentation and access control
- Switch port security
- Sticky MAC address learning
- MAC address violation testing
- Security violation counter interpretation
- Network connectivity recovery
- Unused switch port shutdown
- RSA key generation
- SSH version 2 configuration
- Restricted remote administration
- Authorised and unauthorised access testing
- Security configuration verification
- Network access control matrix documentation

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

All configurations and credentials are intended exclusively for a simulated laboratory environment.
