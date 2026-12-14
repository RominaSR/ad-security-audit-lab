# 00 · Infrastructure

The lab reproduces a small organisation's network: servers, users and administration in separate zones, with one firewall controlling every flow between them.

![OPNsense and its four interfaces](../images/00-infrastructure/01_opnsense_four_interfaces.png)

## Zones and addressing

| Zone | Network | Firewall address | Machines | VirtualBox mode |
| --- | --- | --- | --- | --- |
| WAN | home network | — | firewall uplink | Bridged adapter |
| SERVERS | 192.168.54.0/24 | 192.168.54.254 | NORYVEXA-DC01 (.20), Ubuntu server (.10) | Internal network `NORYVEXA-SERVERS` |
| USERS | 192.168.229.0/24 | 192.168.229.254 | Windows 11 clients, Kali (audit) | Internal network `NORYVEXA-USERS` |
| MANAGEMENT | 192.168.109.0/24 | 192.168.109.254 | firewall administration from the host | Host-only adapter |

## Why these VirtualBox network modes

| Mode | What the VM can reach | Used for |
| --- | --- | --- |
| NAT | Only VirtualBox's private router; Internet, but no other VM | Not used: it bypasses the firewall (see [troubleshooting](99-troubleshooting.md)) |
| Bridged | The physical network, like any other device | The firewall's WAN |
| Internal network | Only the VMs attached to the same network name | SERVERS and USERS: they can only talk through the firewall |
| Host-only | The VMs and the physical host | MANAGEMENT |

**Segmentation** is the point: a compromised workstation in USERS cannot reach a server directly; every flow crosses the firewall, where it can be allowed, denied and logged.

## Resource plan

The host has 16 GB of RAM, about 4 GB of which are used by Windows 11 and VirtualBox.

| VM | RAM | vCPU | When |
| --- | --- | --- | --- |
| OPNsense firewall | 1.5 GB | 1 | Always on |
| NORYVEXA-DC01 | 3–6 GB | 2 | Always on |
| Ubuntu server | 2 GB | 1 | Always on |
| Windows 11 client | 3 GB | 2 | When testing the domain |
| Kali | 2 GB | 2 | Only for audits, instead of the client |

This limit is also why the lab has a single domain controller: see the accepted risk in [02 · Security audit](02-security-audit.md).
