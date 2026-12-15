---
title: DNS Servers
description: Olilo public DNS resolver addresses and the supported ways to query them (plain DNS, DoT, DoH, DoQ), with setup steps per platform
category: Advanced
author: FingerlessGloves
lastUpdated: 15/12/2026
---

# Olilo Public DNS

Free public DNS from Olilo. Two UK sites, DNSSEC on, no EDNS Client Subnet.

DNSSEC on, no filtering, no query logging, no EDNS Client Subnet leaking your bits upstream. Speaks Do53, DoT, DoH, DoQ and DoH3.

## Resolver addresses

Any of these work. Use one from each site if you want a backup, even all 4 if your client lets you!

### London (Telehouse North)

| | DNS 1 | DNS 2 |
|---|---|---|
| IPv4 | `5.182.115.74` | `5.182.115.75` |
| IPv6 | `2a11:2646:1:2::4` | `2a11:2646:1:2::5` |

### Manchester

| | DNS 1 | DNS 2 |
|---|---|---|
| IPv4 | `87.82.225.20` | `87.82.225.21` |
| IPv6 | `2a0d:f900:2:50::20` | `2a0d:f900:2:50::21` |

## Encrypted DNS

This name points at both sites.

| Protocol | Address |
|---|---|
| DNS over TLS | `dns.as212683.net` (port 853) |
| DNS over HTTPS | `https://dns.as212683.net/dns-query` |
| DNS over QUIC | `dns.as212683.net` (UDP port 853) |

## Quick setup

| Platform | Steps |
|---|---|
| Android | Settings > Network & Internet > Private DNS. Enter `dns.as212683.net` |
| Windows 11 | Settings > Network > your adapter > DNS server assignment > Manual. Enter the addresses, turn on DNS over HTTPS and paste the DoH URL as the template. |
| Browsers | Firefox, Chrome, Edge. Settings > Secure DNS > custom provider. Paste the DoH URL. |
| iOS / macOS | Install the profile from [olilo.co.uk/as212683-dns.mobileconfig](https://olilo.co.uk/as212683-dns.mobileconfig). Then Settings > General > VPN, DNS & Device Management, tap the profile, Install. |
| Routers / servers | Use the IPs above. |
