# Windows Server, Active Directory and Domain-Joined Windows 11

## Objective

Build a small simulated enterprise environment in Proxmox to practice identity administration, DNS, domain joining and Tier 1 desktop support.

## Virtual machines

| VM ID | Proxmox name | Operating system / role |
|---|---|---|
| 100 | vpn01 | WireGuard VPN (existing project) |
| 101 | Win-Client | Windows 11; hostname WIN11-CLIENT01 |
| 102 | DC01 | Windows Server 2025 Standard Evaluation; AD DS and DNS |

## 1. Deploy Windows Server and Active Directory

I installed Windows Server in VM 102, configured DC01, installed Active Directory Domain Services (AD DS) and DNS Server, and promoted the server to a domain controller for a new forest named `corp.test` (NetBIOS: `CORP`).

![AD DS forest creation](dc01-domain-creation.jpeg)

I verified both services were running using PowerShell:

```powershell
Get-Service NTDS, DNS
```

![Running AD DS and DNS services](dc01-ad-dns-services.jpeg)

Additional checks using `nslookup dc01.corp.test`, `nltest /dsgetdc:corp.test`, and `net share` confirmed name resolution, DC discovery, and the presence of SYSVOL and NETLOGON shares. An earlier `dcdiag` run reported SystemLog errors, so I still need to rerun the complete health check rather than assume that every test passes.

## 2. Join Windows 11 to the domain

I created VM 101, installed Windows 11, named the client WIN11-CLIENT01 and configured it to use DC01 for domain DNS resolution. I used System Properties (`sysdm.cpl`) to join `corp.test`.

![Windows 11 domain join for WIN11-CLIENT01](win11-client-domain-join.jpeg)

I verified the join on the client with `dsregcmd /status`. The output showed `DomainJoined : YES`, `DomainName : CORP`, and `WIN11-CLIENT01.corp.test`.

![Verified Windows 11 domain membership](win11-client-domain-verified.jpeg)

I also verified that the computer object appeared in Active Directory Users and Computers on DC01.

![Computer object registered in Active Directory](ad-computer-object.jpeg)

## 3. Create organizational units, users and security groups

I created five organizational units: IT, Human Resource, Finance, Sales, and Workstations.

![Organizational units in corp.test in corp.test](ad-organizational-units.jpeg)

In the IT OU, I created the test user John Smith and a security group named IT-Staff.

![IT organizational unit with test user and security group](ad-user-and-security-group.jpeg)

### Troubleshooting group membership

When looking up John Smith, I initially saw "Name Not Found" because the object picker was set to look for groups or built-in security principals instead of users. I used the group's **Members** tab to add the user and confirmed the resulting membership.

![Object picker troubleshooting](ad-group-lookup-troubleshooting.jpeg)

![John Smith verified as a member of IT-Staff](ad-group-membership-verified.jpeg)

## Skills demonstrated

- Proxmox virtual machine administration
- Windows Server 2025 deployment and AD DS/DNS configuration
- Windows 11 domain joining and verification
- Organizational unit, user and security group administration
- Troubleshooting directory-object lookup and documenting results

## Follow-up case studies

- [Verified domain sign-in, password reset, user/group management and account unlock](it-support-specialist-lab.md).
- [Verified departmental share access and drive mapping](file-server-access-lab.md).
- [Verified Group Policy deployment, scope and rollback](gpo-scope-validation.md).
- [Windows Event Viewer troubleshooting](windows-event-viewer-lab.md).

**Remaining:** Confirm whether the client computer needs to be moved into the Workstations OU, and rerun full domain-controller health diagnostics.

The images are original lab evidence. Passwords, private keys, screenshots containing personal account details, and publicly routable network addresses are excluded. Photos have been cropped to remove the surrounding background and browser address bars.
