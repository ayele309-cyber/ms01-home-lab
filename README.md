# MS-01 Home Lab

I am building this home lab to practice IT support and cybersecurity skills and document what I learn.

## Equipment
- **Lab computer:** MINISFORUM MS-01
- **Processor:** Intel Core i9-13900H, 14 cores and 20 logical processors
- **Memory:** 64 GB RAM
- **Storage:** Kingston OM8TAP41024K1-A00 NVMe SSD, 954 GB shown in Windows
- **Initial operating system:** Windows 11 Pro; now running Proxmox VE
- **Virtualization:** Enabled
- **Management laptop:** Used to access GitHub and document the lab
## Project Roadmap
- [x] Install and configure Proxmox
- [x] Set up Windows Server with Active Directory and DNS
- [x] Connect a Windows 11 client to the domain
- [x] Create organizational units, a test user, and a security group
- [x] Verify additional AD user and IT-Staff group membership
- [x] Practice password reset and verify forced-change prompt
- [x] Complete John's password change and verify domain sign-in
- [x] Create departmental file-server folders and inspect NTFS permissions
- [ ] Publish SMB shares and verify allowed/denied access
- [x] Detect account lockout, practice unlock command, and verify restored domain sign-in
- [x] Repeat account lockout recovery workflow and verify original policy rollback before repeat test
- [x] Verify manual account unlock with before-and-after lockout checks
- [x] Create, link, refresh and verify an IT OU Group Policy restriction
- [ ] Verify GPO rollback and test a user outside the IT OU
- [ ] Practice Ubuntu administration
- [ ] Analyze network traffic with Wireshark
- [ ] Explore security monitoring with Wazuh

## Progress
- [x] Confirm the MS-01 hardware specifications
- [x] Plan the network and virtual machines
- [x] Document Proxmox, WireGuard, and Active Directory evidence

## Documentation
Each project will include its goal, setup steps, screenshots, troubleshooting notes, and lessons learned.
## Hardware Verification

Confirmed the CPU specifications and that hardware virtualization is enabled.

![CPU specifications and virtualization enabled](cpu-virtualization.png)
## Network Verification

In the initial network setup, the MS-01 connected by Ethernet to a TP-Link extender, which connected wirelessly to the Verizon router.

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
- Document additional remote-access troubleshooting as needed.

## Windows Server and Active Directory Lab

| VM ID | VM | Role |
| --- | --- | --- |
| 100 | vpn01 | WireGuard VPN |
| 101 | Win-Client | Windows 11 (WIN11-CLIENT01) |
| 102 | DC01 | Windows Server 2025, AD DS, DNS |
| 106 | FS01 | Windows Server file-server lab (in progress) |

- Created the `corp.test` Active Directory forest and verified AD DS and DNS services.
- Joined WIN11-CLIENT01 to the domain and verified `DomainJoined: YES` and its computer object in AD.
- Created IT, Human Resource, Finance, Sales, and Workstations organizational units.
- Created test user John Smith and the IT-Staff security group; verified group membership.
- Documented an object-picker lookup error and how it was resolved.

![AD DS and DNS services running on DC01](dc01-ad-dns-services.jpeg)

![Windows 11 domain membership verification](win11-client-domain-verified.jpeg)

[Read the full Active Directory lab walkthrough and view all nine cropped original screenshots](active-directory-lab.md).

## IT Support Specialist Project — December 25–28, 2026

Practiced Tier 1 support tasks using Active Directory, PowerShell, DNS troubleshooting and a file-server lab. Verified user and group management, a completed password reset and forced password change with successful domain sign-in, domain discovery, departmental folder creation, an initial NTFS permissions audit, account lockout recovery with successful domain sign-in, and Group Policy deployment with enforced Control Panel restrictions.

[Read the IT Support Specialist lab, troubleshooting cases and commands](it-support-specialist-lab.md).

### Group Policy (GPO) — verified exercise

- Created and linked `IT-ControlPanel-Restriction` to the IT OU in `corp.test`.
- Enabled the user-side policy restricting Control Panel and PC settings.
- Used `gpupdate /force` and `gpresult /r` to verify the policy on the Windows 11 client.
- Confirmed Control Panel was blocked for the IT test user.
- Rollback and out-of-scope user testing remain pending.

[View the GPO exercise, command explanations and troubleshooting notes](it-support-specialist-lab.md#7-group-policy-lab-restrict-control-panel-access-hd-006).

### Next Steps

- Verify GPO rollback and scope with a non-IT test user; rerun domain controller health checks.
- Complete FS01 identity/domain checks, configure group-based NTFS and SMB permissions, and test authorized and unauthorized access from Windows 11.
- Document the remaining support tickets.
