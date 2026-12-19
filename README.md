# MS-01 Home Lab

I am building this home lab to practice IT support and cybersecurity skills and document what I learn.

## Equipment
- **Lab computer:** MINISFORUM MS-01
- **Processor:** Intel Core i9-13900H, 14 cores and 20 logical processors
- **Memory:** 64 GB RAM
- **Storage:** Kingston OM8TAP41024K1-A00 NVMe SSD, 954 GB shown in Windows
- **Operating system:** Windows 11 Pro
- **Virtualization:** Enabled
- **Management laptop:** Used to access GitHub and document the lab
## Planned Projects
- Install and configure Proxmox
- Set up Windows Server with Active Directory and DNS
- Connect a Windows 11 client to the domain
- Practice Ubuntu administration
- Analyze network traffic with Wireshark
- Explore security monitoring with Wazuh

## Progress
- [x] Confirm the MS-01 hardware specifications
- [ ] Plan the network and virtual machines
- [ ] Complete and document the first lab

## Documentation
Each project will include its goal, setup steps, screenshots, troubleshooting notes, and lessons learned.
## Hardware Verification

Confirmed the CPU specifications and that hardware virtualization is enabled.

![CPU specifications and virtualization enabled](cpu-virtualization.png)
## Network Verification

The MS-01 connects by Ethernet to a TP-Link extender, which connects wirelessly to the Verizon router.

- Router connectivity: 4 replies, 0% packet loss.
- Internet connectivity: 4 replies, 0% packet loss.
- DNS: Successfully resolved github.com.

These checks confirm basic connectivity; they do not measure download speed or long-term stability.

![Network connectivity and DNS tests](Network-verification.png)
