# 01 - VMware Setup

## Overview

This section documents the VMware Workstation configuration used for the OPNsense Firewall Lab.

## Lab Environment

- Hypervisor: VMware Workstation
- Firewall: OPNsense
- Firewall OS: FreeBSD
- WAN: VMware Bridged Network
- LAN: VMware Host-only Network
- LAN Network: 192.168.0.0/24
- OPNsense LAN IP: 192.168.0.2/24

## Network Design

The lab uses two virtual network adapters:

### WAN

- VMware Network Adapter: VMnet0
- Network Mode: Bridged
- Physical Network: Host Wi-Fi/Ethernet
- Purpose: Provides external network/Internet connectivity to OPNsense

### LAN

- VMware Network Adapter: VMnet1
- Network Mode: Host-only
- Network: 192.168.0.0/24
- OPNsense LAN IP: 192.168.0.2/24
- Purpose: Internal lab network

## OPNsense Interfaces

| Interface | Device | Configuration |
|---|---|---|
| LAN | em0 | 192.168.0.2/24 |
| WAN | em1 | DHCP |

## Connectivity Verification

The OPNsense console was used to verify external connectivity.

A successful ping to:

`8.8.8.8`

confirmed that the WAN connection was working.

## Status

✅ VMware networking configured  
✅ OPNsense WAN configured  
✅ OPNsense LAN configured  
✅ Internet connectivity verified
