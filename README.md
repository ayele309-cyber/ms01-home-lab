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
## Proxmox Installation

Installed Proxmox VE on the MINISFORUM MS-01 and reached its web management interface.

- [x] Install Proxmox VE
- [x] Access the web interface
- [x] Create the first virtual machine: vpn01 (VM 100)
![Proxmox vpn01 VM running with 2 CPUs, 2 GB RAM, and a 32 GB disk](proxmox-vpn01.png)
## WireGuard VPN

Configured WireGuard to practice secure access to the home lab.

- Configured a UDP port-forwarding rule on the home router.
- Connected the WireGuard client.
- Reached the Proxmox login page from my phone.

### Lessons Learned

- WireGuard uses UDP for its VPN traffic.
- TCP and UDP do not provide encryption by themselves.
- WireGuard and Wireshark serve different purposes: VPN connectivity and packet analysis.

### Next Steps

- Verify VPN access with phone Wi-Fi disabled.
- Add screenshots with sensitive information removed.
- Create a Windows Server VM for Active Directory and DNS practice.
