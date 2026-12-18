# Project 1: Secure Enterprise Network with FortiGate

A two-VLAN campus network on a single FortiGate: inter-VLAN routing on the firewall so every flow between users and servers is inspected, DHCP for the user VLAN, source-NAT for internet access, and explicit least-privilege policy with full session logging. Built and verified in GNS3 with a Cisco IOSvL2 access switch and a Windows Server host.

## Design decisions

**Inter-VLAN routing on the firewall, not on the switch.** The switch is a pure
Layer 2 device with one 802.1Q trunk to the FortiGate (Gi0/0 to port2, VLANs 10
and 20 tagged). Routing on the firewall means a policy sits between users and
servers, so the "servers cannot initiate connections to users" rule is enforced
by the same device that logs it. A Layer 3 switch would have moved that traffic
past the inspection point.

**Least privilege, with the default deny logged.** Users reach the internet and
the server subnet; servers reach the internet for updates only. Nothing else is
permitted. An explicit `Deny-All` policy sits at the end of the policy list with
`logtraffic all`, so a blocked flow produces evidence instead of silence.

**Management access is in-band on the server VLAN.** HTTPS and SSH are enabled on
the VLAN20 interface (192.168.20.1) and the admin account is restricted with a
trusthost entry for 192.168.20.0/24. The WAN interface answers ping only, so
there is no admin listener on the untrusted side.

**DHCP on the FortiGate, static addressing on the server.** User hosts take leases
from 192.168.10.100-200; the server keeps 192.168.20.10 so policy objects and the
RDP test are stable.

## Lab environment

| Component | Image / version | Note |
|---|---|---|
| GNS3 | 2.2.61 | `Lab1.gns3` |
| FortiGate | `FGT_VM64_KVM-v7.0.13.M-build0566-FORTINET.out.kvm.qcow2` | FortiOS 7.0.13 build 0566, 10 interfaces, second disk `empty30G.qcow2` for logs |
| Access switch | `viosl2-adventerprisek9-m.SSA.high_iron_20180619.qcow2` | Cisco IOSvL2, IOS 15.2 |
| Server | `win2k12r2-fortigate.qcow2` | Windows Server 2012 R2 |
| Clients | VPCS | PC1 192.168.10.100, PC2 192.168.10.101 (DHCP) |
| WAN | GNS3 NAT cloud (`nat0` -> `virbr0`) | FortiGate port1 on DHCP |

## Topology

![Topology](topology.png)

| Device | Role |
|---|---|
| FortiGate 7.0.13 | Firewall, inter-VLAN routing, DHCP server, NAT |
| Cisco IOSvL2 (SW1) | Layer 2 switch with 802.1Q trunk |
| Windows Server 2012 R2 | Server in the SERVERS VLAN |
| VPCS x2 | Client PCs in the USERS VLAN |

## IP Addressing

| VLAN | Name | Network | Gateway |
|---|---|---|---|
| 10 | USERS | 192.168.10.0/24 | 192.168.10.1 |
| 20 | SERVERS | 192.168.20.0/24 | 192.168.20.1 |

- FortiGate `port1`: WAN, DHCP from the GNS3 NAT cloud
- FortiGate `port2`: 802.1Q trunk to SW1 (VLAN 10 and 20)
- DHCP for USERS: 192.168.10.100 - 192.168.10.200
- SERVERS use static addressing (Windows Server: 192.168.20.10)

## Firewall Policies

| # | Name | From | To | Services | NAT |
|---|---|---|---|---|---|
| 1 | Users-to-Internet | VLAN10 | port1 | HTTP, HTTPS, DNS, PING | Yes |
| 2 | Users-to-Servers | VLAN10 | VLAN20 | PING, DNS, RDP | No |
| 3 | Servers-to-Internet | VLAN20 | port1 | HTTP, HTTPS, DNS, PING | Yes |
| 4 | Deny-All | any | any | ALL | No |

Policy 4 is an explicit deny with logging enabled. Denied traffic that reaches it appears in Forward Traffic with action `deny`. Servers cannot initiate connections to Users. Logging is set to `all` on every policy.

Management access is in-band. HTTPS and SSH are enabled on the VLAN20 interface (192.168.20.1) and the admin account is restricted with a trusthost entry for 192.168.20.0/24. `port1` on the WAN side answers ping only, so there is no admin listener on the untrusted side.

## Verification

**Functional tests** (`test-ping-success.png`)
- Users receive an IP from the FortiGate DHCP server
- Users reach the gateway, the server, and the internet

**Traffic logs** (`fortigate-logs-1.png`, `-2.png`, `-3.png`)
- Forward Traffic logs show sessions matched to the correct policy

**Security test**
1. Before: Users can ping the server (`security-test-before.png`)
2. The PING service was removed from the Users-to-Servers policy
3. After: the ping is blocked by the firewall (`security-test-after.png`)
4. The policy was then restored

## Troubleshooting Notes

**DHCP clients did not receive leases.**
The FortiGate DHCP server had VCI matching enabled (`vci-match enable`, restricted to FortiSwitch and FortiExtender). Clients that do not send a Vendor Class ID, such as VPCS, were ignored. Resolved with:

```
config system dhcp server
  edit 1
    set vci-match disable
  next
end
```

**Ping to the server failed even though routing was correct.**
Windows Firewall was blocking inbound ICMP on the server. Resolved by adding an inbound ICMPv4 allow rule.

## Limitations and what I would do differently

- The switch has no management VLAN or management IP in this build; that and a
  logging host are the next step, not tested state.
- FortiOS 7.0.13 is used because it is the FortiGate VM image available as a GNS3
  appliance for this lab. FortiOS 7.0 passed End of Support on 30 September 2025,
  so this is a lab constraint, not a deployment recommendation; current work would
  start on 7.4 or 7.6.
- The server runs Windows Server 2012 R2 because a prebuilt GNS3 qcow2 exists for
  it. Microsoft ended support for 2012 R2 on 10 October 2023. It is a test host
  for RDP and ICMP behaviour only; nothing here should be read as a recommendation
  to run 2012 R2.
- Policies match services, not applications or users. A production build would add
  an application control profile and an IPS sensor on the internet-facing policy.
- No redundancy: one firewall, one switch, one link. The graduation project
  (two FortiGates on separate paths with OSPF) is the answer to that, and it is not in
  this repository.

## Repository layout

```
FW-config.conf              FortiGate configuration, sanitized (FortiOS 7.0.13)
SW1-config.txt              Cisco IOSvL2 running configuration, sanitized
Lab1.gns3                   GNS3 project file
README.md                   This document
LICENSE                     MIT
.gitignore                  GNS3 runtime and editor artefacts
topology.png                Topology diagram
test-ping-success.png       Functional test: DHCP lease and pings
fortigate-logs-1.png        Forward Traffic log
fortigate-logs-2.png        Forward Traffic log
fortigate-logs-3.png        Forward Traffic log
security-test-before.png    Policy test: ping allowed
security-test-after.png     Policy test: ping blocked
```

## Related repositories

The other labs in this series each have their own repository:

- [project2-ipsec-vpn](https://github.com/Zyadel3dl/project2-ipsec-vpn) - site-to-site IPsec VPN between two FortiGates through an IOSv ISP router.
- [project3-sdwan-dual-isp](https://github.com/Zyadel3dl/project3-sdwan-dual-isp) - dual-ISP SD-WAN with a health check and automatic failover.
- [campus-network-noc](https://github.com/Zyadel3dl/campus-network-noc) - the graduation project: a highly available campus network with a NOC.
