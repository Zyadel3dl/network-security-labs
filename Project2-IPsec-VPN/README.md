# Project 2: Site-to-Site IPsec VPN

## Overview
A GNS3 lab demonstrating a route-based site-to-site IPsec VPN between two FortiGate firewalls across an IOSv ISP router. End-to-end ICMP connectivity was verified between the two LAN PCs.

## Topology
PC-A — FW-A — ISP — FW-B — PC-B

## Addressing
| Device / Interface | Address | Purpose |
| --- | --- | --- |
| ISP Gi0/0 | 198.51.100.1/30 | WAN link to FW-A |
| FW-A port1 | 198.51.100.2/30 | WAN |
| FW-A port2 | 10.10.10.1/24 | LAN A gateway |
| PC-A | 10.10.10.10/24, GW 10.10.10.1 | LAN A host |
| ISP Gi0/1 | 203.0.113.1/30 | WAN link to FW-B |
| FW-B port1 | 203.0.113.2/30 | WAN |
| FW-B port2 | 10.20.20.1/24 | LAN B gateway |
| PC-B | 10.20.20.10/24, GW 10.20.20.1 | LAN B host |

## VPN and traffic policy
- Tunnel: `S2S-IPsec`, IKEv2, route-based.
- Phase 1 proposal: `des-sha256`, DH group 14.
- Phase 2: `S2S-IPsec-P2`, proposal `des-sha256`, PFS enabled with DH group 14, auto-negotiate enabled.
- Phase 2 selectors: FW-A `10.10.10.0/24` to `10.20.20.0/24`; FW-B uses the reverse selectors.
- Static routes point each remote LAN through `S2S-IPsec`.
- LAN-to-VPN and VPN-to-LAN firewall policies allow ICMP; NAT is disabled.

## Verification
- IPsec tunnel status reported `selectors(total,up): 1/1` on both firewalls, with RX/TX packets and zero errors.
- PC-A successfully pinged PC-B, and PC-B successfully pinged PC-A.

## Encryption limitation
This FortiGate evaluation VM rejected AES proposals and exposed DES proposals, consistent with the low-encryption restriction of this lab image/license. DES is used only to complete this isolated simulation. Do not reuse this cryptographic configuration for a real network.

## Evidence
- `topology.png`
- `fw-a-ipsec-status.png`
- `fw-b-ipsec-status.png`
- `pc-a-to-pc-b-ping.png`
- `pc-b-to-pc-a-ping.png`

## Configuration archive
Sanitized device configuration outputs are included in `Project2-IPsec-VPN-Configs.txt`. Remove any `psksecret` line before saving or sharing that file; never include the plaintext pre-shared key.
