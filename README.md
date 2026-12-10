# Project 1: Secure Enterprise Network with FortiGate

A segmented enterprise network built in GNS3, using a FortiGate firewall for inter-VLAN routing, NAT, and policy-based access control.

## Objectives
- Segment the network into Users and Servers VLANs
- Route between VLANs on the firewall, so all inter-VLAN traffic is inspected
- Apply least-privilege firewall policies with traffic logging
- Provide internet access through NAT
- Verify the design with functional and security tests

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

All other traffic is dropped by the implicit deny rule. Servers cannot initiate connections to Users. Logging is set to `all` on every policy.

## Testing and Results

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

## Files

| File | Description |
|---|---|
| `Lab1.gns3` | GNS3 project file |
| `FW-config.conf` | FortiGate configuration (passwords, certificates and keys removed) |
| `SW1-config.txt` | Switch running configuration |
| `topology.png` | Network diagram |
| `test-ping-success.png` | Successful connectivity tests |
| `fortigate-logs-*.png` | FortiGate traffic logs |
| `security-test-*.png` | Policy enforcement test, before and after |

## Skills Demonstrated
VLANs and 802.1Q trunking, inter-VLAN routing on FortiGate, firewall policy design (least privilege), NAT, DHCP, traffic logging, troubleshooting, configuration documentation.

---

# Project 2: Site-to-Site IPsec VPN

A route-based site-to-site IPsec lab connecting two LANs through an IOSv ISP router, with FortiGate firewalls on both ends. The IKEv2 tunnel was verified with an active Phase 2 selector and successful bidirectional LAN-to-LAN ping tests.

- [Project documentation, GNS3 file, sanitized configurations, and screenshots](Project2-IPsec-VPN/README.md)
- [GNS3 project](Project2-IPsec-VPN/Project2-IPsec-VPN.gns3)
- [Sanitized device configurations](Project2-IPsec-VPN/Project2-IPsec-VPN-Configs.txt)
- [Topology](Project2-IPsec-VPN/topology.png)

The evaluation VM restricted the available encryption proposals to DES. This configuration is documented for an isolated lab only, not for production use.
