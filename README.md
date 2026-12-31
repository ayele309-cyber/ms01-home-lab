# MS-01 Home Lab — IT Support Portfolio

Hands-on Tier 1 IT support and Windows administration practice in a virtualized home lab. The case studies demonstrate a help-desk workflow: investigate, make an authorized lab change, validate the result, and document the outcome.

**Current phase:** IT support only. Cybersecurity projects are deferred until this phase is complete.

## IT support projects

| Project / ticket | Skills demonstrated | Evidence status |
| --- | --- | --- |
| [Lab infrastructure](#lab-infrastructure) | Proxmox VE, virtualization, network connectivity and remote management | Setup documented; off-Wi-Fi VPN test pending |
| [Active Directory and Windows 11](active-directory-lab.md) | AD DS, DNS, domain join, organizational units, security groups | Verified |
| [HD-001 — Domain discovery and DNS](it-support-specialist-lab.md#1-domain-connectivity-and-identity) | Domain membership, secure channel, DNS and domain-controller discovery | Verified |
| [HD-002 — User and group administration](it-support-specialist-lab.md#2-user-and-group-administration) | ADUC, PowerShell, user and group membership | Verified |
| [HD-003 — Password reset](it-support-specialist-lab.md#3-help-desk-case-password-reset) | Reset, required password change, restored domain sign-in | Resolved |
| [HD-004 — File server and network drive mapping](file-server-access-lab.md) | NTFS and SMB permissions, authorized/denied access, file operations, manual and GPO drive mapping | Verified for tested IT share |
| [HD-005 — Account lockout and unlock](it-support-specialist-lab.md#6-help-desk-case-account-lockout-and-recovery-hd-005) | Lockout policy, detection, manual unlock, restored access | Resolved; final policy reset not reverified |
| [HD-006 — Group Policy scope and rollback](gpo-scope-validation.md) | GPO deployment, IT vs. non-IT comparison, policy refresh, rollback | Verified |
| [HD-007 — Event Viewer troubleshooting](windows-event-viewer-lab.md) | Authentication events, lockout/unlock correlation, GPO operational logs | GUI investigation verified |
| [HD-008 — DHCP / APIPA troubleshooting](network-dhcp-apipa-lab.md) | DHCP timeout diagnosis, APIPA identification, connectivity and DNS retests | Symptoms and connectivity recovery checks verified; DHCP lease restoration pending evidence |

The [IT support lab walkthrough](it-support-specialist-lab.md) includes detailed hands-on steps and PowerShell commands. The [earlier AD support project](ad-support-project.md) preserves the original investigation and links to the later completed case studies.

## Lab infrastructure

### Equipment
- **Lab computer:** MINISFORUM MS-01
- **Processor:** Intel Core i9-13900H, 14 cores and 20 logical processors
- **Memory:** 64 GB RAM
- **Storage:** Kingston OM8TAP41024K1-A00 NVMe SSD, 954 GB shown in Windows
- **Initial operating system:** Windows 11 Pro; now running Proxmox VE
- **Virtualization:** Enabled
- **Management laptop:** Used to access GitHub and document the lab

### Hardware Verification

Confirmed the CPU specifications and that hardware virtualization is enabled.

![CPU specifications and virtualization enabled](cpu-virtualization.png)

### Network Verification

In the initial network setup, the MS-01 connected by Ethernet to a TP-Link extender, which connected wirelessly to the Verizon router.

- Router connectivity: 4 replies, 0% packet loss.
- Internet connectivity: 4 replies, 0% packet loss.
- DNS: Successfully resolved github.com.

These checks confirm basic connectivity; they do not measure download speed or long-term stability.

![Network connectivity and DNS tests](Network-verification.png)

### Proxmox Installation

Installed Proxmox VE on the MINISFORUM MS-01 and reached its web management interface.

- [x] Install Proxmox VE
- [x] Access the web interface
- [x] Create the first virtual machine: vpn01 (VM 100)

![Proxmox vpn01 VM running with 2 CPUs, 2 GB RAM, and a 32 GB disk](proxmox-vpn01.png)

### WireGuard VPN

Configured WireGuard to practice secure access to the home lab.

- Configured a UDP port-forwarding rule on the home router.
- Connected the WireGuard client.
- Reached the Proxmox login page from my phone.

#### Lessons Learned

- WireGuard uses UDP for its VPN traffic.
- TCP and UDP do not provide encryption by themselves.
- WireGuard and Wireshark serve different purposes: VPN connectivity and packet analysis.

#### VPN follow-up

- Verify VPN access with phone Wi-Fi disabled.
- Document additional remote-access troubleshooting as needed.

### Windows Server and Active Directory

| VM ID | VM | Role |
| --- | --- | --- |
| 100 | vpn01 | WireGuard VPN |
| 101 | Win-Client | Windows 11 (WIN11-CLIENT01) |
| 102 | DC01 | Windows Server 2025, AD DS, DNS |
| 106 | FS01 | Windows Server file-server lab |

- Created the `corp.test` Active Directory forest and verified AD DS and DNS services.
- Joined WIN11-CLIENT01 to the domain and verified `DomainJoined: YES` and its computer object in AD.
- Created IT, Human Resource, Finance, Sales, and Workstations organizational units.
- Created test user John Smith and the IT-Staff security group; verified group membership.
- Documented an object-picker lookup error and how it was resolved.

![AD DS and DNS services running on DC01](dc01-ad-dns-services.jpeg)

![Windows 11 domain membership verification](win11-client-domain-verified.jpeg)

[Read the full Active Directory lab walkthrough and view all nine cropped original screenshots](active-directory-lab.md).

## Remaining IT support validation

- Capture the post-recovery IPv4 address, DHCP lease and gateway on the affected Windows client; verify removal of any temporary lab-only DHCP test rule and retest domain connectivity.
- Troubleshoot the separate Remote Desktop connection to DC01; successful console access through Proxmox is not an RDP test.
- Rerun the full domain-controller health checks; earlier `dcdiag` output included SystemLog errors.
- Verify the final account-lockout policy state and capture fresh sign-in after the final manual unlock if needed.
- Optional enhancements: fresh GPO drive deployment without an existing mapping, other department-share access tests, detailed GPO report, PowerShell event queries, workstation inactivity policy, off-Wi-Fi VPN test, and Ubuntu administration.

## Evidence and documentation

Completed items are based on the recorded lab evidence described in each case study. Partial or planned checks are labeled separately; this repository does not imply a live production environment. Existing cropped lab screenshots are retained, and recent raw screenshots are kept private. No new credentials, private keys, management URLs or environment-specific network identifiers are included.

