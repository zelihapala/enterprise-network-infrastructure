# Windows 11 Client Deployment

**Status:** Completed  
**Environment:** Oracle VirtualBox  
**Operating System:** Windows 11 Enterprise Evaluation  
**Hostname:** CLIENT-01

## Overview

This implementation establishes a functional Windows 11 client for future client-server administration, network services and IT support tasks.

The following 25 figures document the deployment, configuration and verification process.

## Phase 1 – Virtual Machine Creation & Configuration

### 01. Virtual Machine Name and ISO

I selected the Windows 11 ISO as the bootable installation media and defined the virtual machine name.

![Virtual Machine Name and ISO](../screenshots/01-vm-name-and-iso.png)

### 02. Virtual Hardware Configuration

I allocated 4 GB RAM, two virtual CPUs and an 80 GB virtual disk with EFI enabled.

![Virtual Hardware Configuration](../screenshots/02-virtual-hardware-configuration.png)

### 03. Virtual Machine Creation Summary

I reviewed the configuration before creating the virtual machine to ensure the selected resources and installation settings were correct.

![VM Creation Summary](../screenshots/03-vm-creation-summary.png)

### 04. Virtual Machine Configuration

I verified the virtual hardware, storage, TPM 2.0, Secure Boot and NAT network settings.

![VM Configuration](../screenshots/04-vm-configuration.png)

## Phase 2 – Windows 11 Installation

### 05. Windows Installation Option

I selected the Windows 11 installation option to deploy the operating system within the virtual environment.

![Windows Installation Option](../screenshots/05-windows-installation-option.png)

### 06. Installation Disk Selection

I selected the 80 GB virtual disk as the installation destination, keeping the guest operating system separate from the physical host.

![Installation Disk Selection](../screenshots/06-installation-disk-selection.png)

### 07. Clean Installation Confirmation

I confirmed the Windows 11 Enterprise Evaluation edition and clean installation settings.

![Clean Installation](../screenshots/07-clean-installation-confirmation.png)

### 08. Windows Installation Progress

I monitored the operating system installation before proceeding with the initial configuration.

![Installation Progress](../screenshots/08-windows-installation-progress.png)

### 09. Initial Windows Updates

I allowed Windows Setup to check for available features and security updates.

![Windows Updates](../screenshots/09-initial-windows-updates.png)

### 10. Windows Sign-in Options

I reviewed the available sign-in options to select an account suitable for the independent lab environment.

![Sign-in Options](../screenshots/10-windows-sign-in-options.png)

### 11. Local Lab Account Setup

I created a dedicated local administrator account to manage the client before domain integration.

![Local Account Setup](../screenshots/11-local-lab-account-setup.png)

### 12. Windows Desktop

I successfully reached the Windows 11 desktop, confirming that the initial installation and sign-in process had completed.

![Windows Desktop](../screenshots/12-windows-desktop.png)

## Phase 3 – Windows Client Configuration

### 13. Guest Additions Setup

I launched the VirtualBox Guest Additions installer to improve integration between the host and guest operating systems.

![Guest Additions Setup](../screenshots/13-guest-additions-setup.png)

### 14. Guest Additions Components

I reviewed the available installation components and guest integration features.

![Guest Additions Components](../screenshots/14-guest-additions-components.png)

### 15. Guest Additions Installation

I monitored the installation of Guest Additions to improve display handling and virtual machine usability.

![Guest Additions Installation](../screenshots/15-guest-additions-installation.png)

### 16. Windows System Information

I reviewed Windows system information to verify that the operating system recognised the allocated virtual hardware resources.

![System Information](../screenshots/16-windows-system-information.png)

### 17. Client Computer Naming

I renamed the computer to CLIENT-01, establishing a consistent naming convention for future infrastructure administration.

![Computer Naming](../screenshots/17-client-computer-naming.png)

### 18. Hostname Verification

I used the `hostname` command to independently verify the configured computer name.

![Hostname Verification](../screenshots/18-hostname-verification.png)

## Phase 4 – Network Configuration & Connectivity Testing

### 19. IP Configuration

I used `ipconfig /all` to verify the DHCP-assigned IPv4 address, subnet mask and default gateway.

| Parameter       | Value         |
| --------------- | ------------- |
| IPv4 Address    | 10.0.2.15     |
| Subnet Mask     | 255.255.255.0 |
| Default Gateway | 10.0.2.2      |
| Network Mode    | NAT           |

![IP Configuration](../screenshots/19-ip-configuration.png)

### 20. Default Gateway Connectivity

I used `ping 10.0.2.2` to verify connectivity between the Windows client and its virtual default gateway.

All four packets received successful replies with 0% packet loss.

![Gateway Connectivity](../screenshots/20-default-gateway-test.png)

### 21. Internet Connectivity and DNS Resolution

I used `ping 8.8.8.8` to verify external IP connectivity and `nslookup google.com` to test DNS resolution.

Both tests succeeded. Testing these separately helps distinguish network connectivity issues from DNS-related problems.

![Internet and DNS Testing](../screenshots/21-internet-connectivity-and-dns.png)

### 22. Browser Connectivity

I successfully accessed an online search results page using Microsoft Edge, confirming application-level internet connectivity.

![Browser Connectivity](../screenshots/22-browser-connectivity.png)

## Phase 5 – Snapshot & Recovery

### 23. Snapshot Creation

I created a baseline snapshot to provide a rollback point before implementing additional infrastructure services.

A snapshot supports recovery during lab testing but does not replace an independent backup.

![Snapshot Creation](../screenshots/23-snapshot-creation.png)

### 24. Snapshot Verification

I verified that the CLIENT-01 clean installation snapshot was available in VirtualBox Manager.

![Snapshot Verification](../screenshots/24-snapshot-verification.png)

### 25. Virtual Machine Shutdown

I verified that the virtual machine was powered off and the baseline snapshot remained available for future implementation stages.

![VM Shutdown](../screenshots/25-vm-shutdown.png)

## Implementation Results

| Verification                 | Result    |
| ---------------------------- | --------- |
| Virtual Machine Deployment   | Passed    |
| Windows 11 Installation      | Passed    |
| Local Account Configuration  | Passed    |
| Guest Additions Installation | Completed |
| Hostname Verification        | Passed    |
| IPv4 Configuration           | Passed    |
| Default Gateway Connectivity | Passed    |
| External IP Connectivity     | Passed    |
| DNS Resolution               | Passed    |
| Browser Connectivity         | Passed    |
| Snapshot Verification        | Passed    |

## Conclusion

The Windows 11 client has been successfully deployed, configured and tested.

CLIENT-01 provides a functional baseline for future Windows Server integration, network services and IT support activities.

The initial network tests were performed using VirtualBox NAT networking. The isolated client-server environment has not yet been implemented.

## Technical Report

[View the complete Windows 11 deployment report (PDF)](Windows11-Client-Deployment.pdf)

[Return to Project Overview](../README.md)
