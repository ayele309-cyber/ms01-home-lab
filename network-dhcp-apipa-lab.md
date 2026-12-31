# DHCP / APIPA Connectivity Troubleshooting (HD-008)

**Lab date:** December 31, 2026  
**Status:** DHCP failure and later connectivity checks verified; DHCP lease restoration not independently confirmed.

## Scenario

A domain-joined Windows 11 virtual workstation was unable to contact its DHCP server during a lab connectivity exercise. Practice distinguishing IPv4 address assignment, routing, and DNS resolution before declaring an incident resolved.

## Investigation

From an administrative Windows session, attempted DHCP lease renewal and inspected the network configuration:

~~~cmd
ipconfig /renew "Ethernet"
ipconfig /all
~~~

| Evidence | Observation | Meaning |
| --- | --- | --- |
| DHCP renewal | Request timed out; unable to contact DHCP server | The client did not obtain a lease during this attempt |
| IPv4 configuration | Autoconfiguration IPv4 address in 169.254.0.0/16 with a /16 subnet mask | APIPA link-local fallback; not a normal routed DHCP address |
| DHCP | Enabled | The client was configured to request an address |
| Adapter | VirtIO Ethernet adapter listed | The guest recognized its network adapter |
| DNS configuration | Internal DNS server configured | DNS configuration existed; reachability had to be tested separately |

An attempted temporary lab firewall-rule command was documented, but its creation was not confirmed by the available screenshot. A later query for enabled outbound blocking rules returned no matching objects. Neither result independently proves the root cause of DHCP failure or the cleanup of a specific test rule.

## Connectivity retest

A later Windows screenshot recorded the following successful checks:

| Test | Observed result |
| --- | --- |
| Ping the local IPv4 gateway | Four replies, zero packet loss |
| Ping an external IPv4 address | Four replies, zero packet loss |
| Resolve a public hostname using the internal DNS server | Successful non-authoritative answer |

These tests indicate functioning IPv4 routing and name resolution at the time of the retest. They do not independently prove that the client obtained a new DHCP lease or that the same temporary rule was removed.

## Next verification steps (not yet documented as passed)

Run on the affected Windows workstation, not on the domain controller. Verify the correct host with `hostname` before making any changes.

~~~powershell
hostname
Get-NetIPConfiguration
ipconfig /all
Get-NetFirewallRule -Name "lab-block-dhcp" -ErrorAction SilentlyContinue
nslookup <internal-domain-controller>
nltest /dsgetdc:<lab-domain>
~~~

- Confirm the expected non-APIPA IPv4 address, DHCP server, lease information and IPv4 gateway. If using a static address instead, record that as a separate configuration rather than claim DHCP recovery.
- Check whether the explicitly named temporary firewall rule exists; if appropriate, remove only that authorized lab rule and recheck. Do not disable the firewall.
- Validate name resolution and domain-controller discovery from the client, then document the final result.

## Separate remote-access issue

A separate Remote Desktop attempt to the domain controller displayed a connection error. Its Proxmox console was accessible; this does not prove Remote Desktop connectivity. Check the VPN or LAN route, Remote Desktop configuration, service status and permitted firewall rules before declaring that separate issue resolved. No successful RDP session was captured in the reviewed evidence.

## Lessons learned

- APIPA (Automatic Private IP Addressing) is an IPv4 link-local fallback when a DHCP-enabled client cannot obtain a lease.
- DHCP address assignment, gateway reachability, Internet connectivity, and DNS resolution are distinct checks.
- Successful ping and DNS lookup are useful recovery evidence but are not proof of dynamic address assignment.
- Verify the affected machine and record the before-and-after configuration. Do not infer the cause of an incident solely from an error message.

Original screenshots were reviewed privately. Identifiers, network addresses, management URLs and raw images are omitted from this public case study.

[Return to the home lab portfolio](README.md)
