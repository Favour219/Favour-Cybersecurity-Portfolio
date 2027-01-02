# Cybersecurity Home Lab Architecture

## Lab Objective

Build a controlled cybersecurity home lab for practicing security monitoring, log analysis, threat detection, and incident investigation without affecting the host system.

## Host System

- Device: FAVOUR
- Processor: Intel Core i7-8565U @ 1.80 GHz
- RAM: 16 GB (15.3 GB usable)
- System Type: 64-bit operating system, x64-based processor
- Operating System: Windows 11

## Hypervisor

- Virtualization Software: Oracle VM VirtualBox
- Purpose: Create and manage virtual machines for the cybersecurity lab

## Guest Virtual Machine

- Guest Operating System: Windows 10
- RAM Allocation: 4 GB
- CPU Allocation: 2 virtual processors
- Virtual Disk: 60 GB
- Purpose: Security monitoring, log analysis, threat detection, and incident investigation

## Network Configuration

### Adapter 1: Bridged Adapter

- Network Mode: Bridged Adapter
- Network Interface: Intel(R) Wi-Fi 6 AX200 160MHz
- Purpose: Provide the Windows SOC-Lab VM with connectivity
  through the host's physical network.
- Security Consideration: The VM may be accessible to other
  devices on the physical network, depending on firewall
  and network configurations.

### Adapter 2: Host-only Adapter

- Network Mode: Host-only Adapter
- Network Interface: VirtualBox Host-Only Ethernet Adapter
- Purpose: Provide a separate virtual network for communication
  between the host and connected lab virtual machines.
- Security Consideration: Host-only networking does not
  independently provide internet connectivity.

## Security Controls

- Document and monitor the Bridged and Host-only network adapters used in the lab.
- Keep the Windows VM separate from the host system.
- Take a clean baseline snapshot before conducting security experiments.
- Avoid storing passwords, credentials, or other sensitive information in the GitHub repository.
- Use the VM for controlled cybersecurity exercises rather than testing on the host system.

## Resource Limitations

- Host RAM: 16 GB
- RAM allocated to Windows VM: 4 GB
- CPU allocated to Windows VM: 2 virtual processors
- Run one major virtual machine at a time to maintain host performance.
- Avoid running resource-intensive applications on the host while the lab is active.

## Lab Architecture Diagram

```text
             Internet
                |
         Physical Network
                |
        +-------+-------+
        |  Host Laptop  |
        |  Windows 11   |
        |  16 GB RAM    |
        +-------+-------+
                |
            VirtualBox
           (Hypervisor)
                |
        +-------+-------+
        | Windows 10    |
        | SOC-Lab VM    |
        | 4 GB RAM      |
        | 2 vCPUs       |
        +-------+-------+
                |
       +--------+--------+
       |                 |
 Bridged Adapter   Host-only Adapter
       |                 |
 Physical Network   Isolated Lab Network
```
