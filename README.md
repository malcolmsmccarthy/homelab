# Home lab

My home network and lab: a Proxmox host, a firewall with intrusion detection, two Raspberry Pis, managed switching
and a mesh VPN that joins everything, home or away. AI coding agents (the Claude Science app, later Claude Code) do most
of the hands-on work, under a change process I run: nothing changes without my approval, every config file is backed
up first, and every change is logged on the device it touched. The rules are in [CHANGE-CONTROL.md](CHANGE-CONTROL.md).

This repository publishes the architecture by role, the rules, blank record templates and three case studies. The
device records and change logs themselves stay private, with every address and host name.

## Architecture by role

```mermaid
flowchart TB
  internet([Internet]) --- fw["Firewall: OPNsense with Suricata IDS"]
  fw --- lan
  subgraph lan ["LAN: Netgear GS108Tv3 on OpenWrt (main switch), Cisco Catalyst 2960L (802.1Q trunk), TP-Link EAP650"]
    hv["Proxmox VE host: 8 containers, 1 VM"]
    pi["Raspberry Pi 5: file share, web, jump host"]
    printer["Raspberry Pi 5: 3D printer host"]
    macs["MacBook Pro, Mac Studio"]
  end
  mesh{{"Tailscale mesh VPN"}} -.- hv
  mesh -.- pi
  mesh -.- printer
  mesh -.- macs
```

The diagram shows roles, not cabling: which cable runs where beyond the trunk is not on record.

| machine | what it runs |
|---|---|
| Lenovo System x3650 M5, 2 × Xeon E5-2690 v4 | Proxmox VE 9.2: 8 LXC containers and 1 VM (below) |
| Firewall | OPNsense with Suricata IDS; reached only from the LAN, through the jump host |
| Raspberry Pi 5 | Samba file share, nginx, one container, Tailscale; the ssh jump host for the firewall |
| Raspberry Pi 5 on a Voron Trident | Klipper, Moonraker and Crowsnest |
| Cisco Catalyst 2960L | the Proxmox host and an 802.1Q trunk to the rest of the LAN |
| Netgear GS108Tv3 on OpenWrt | the main switch |
| TP-Link EAP650 | Wi-Fi, on one PoE uplink |
| MacBook Pro, Mac Studio | clients; a live dashboard of every machine runs on the MacBook |

Proxmox guests, by role (measured 2026-12-14: 8 containers running, 2 retired and stopped, 1 VM):

| guest | runs |
|---|---|
| ShrimpLab database | PostgreSQL 17 with TimescaleDB and row-level security |
| ShrimpLab broker | Mosquitto MQTT with mutual TLS |
| NVR | Frigate |
| Footage archive | nginx behind a login gate; see the case study |
| Agent workstation | Claude Code; shares the project tree with the Macs over SMB |
| Study cards | Anki sync server |
| Device manuals | nginx |
| One private app | not listed |
| VM | a self-hosted photo library |

The firewall, switch, access point and one Pi run from a 12 V DC rack power shelf:
[diagrams/rack-power.svg](diagrams/rack-power.svg).

## Who did what

- **AI agents, under my approval:** most configuration and every case study's changes. Among them: the Catalyst's
  VLANs, OpenWrt on the GS108Tv3, and the Pi's first Frigate setup.
- **Me, by hand:** the access point's setup; the Voron Trident printer, built from the LDO kit start to finish; the
  12 V power shelf (wired, measured at 12.07 V, fuse drawer fixed; Claude drew the schematic).
- **Me, from agent-written commands:** ShrimpLab's PostgreSQL row-level security and ingest role, its MQTT
  certificates and the broker's access lists.

The records behind it: 607 dated entries in 15 device change logs since 2026-10-05 (counted 2026-12-14).

## In this repository

| path | what |
|---|---|
| [CHANGE-CONTROL.md](CHANGE-CONTROL.md) | how a change is made here, by an agent or by me |
| [templates/](templates/) | blank `DEVICE.md` and `CHANGELOG.md` records |
| [ssh/config.example](ssh/config.example) | the ssh mesh block every machine carries, with example names |
| [case-studies/](case-studies/) | [memory stalls on the agent workstation](case-studies/memory-stalls.md), [serving the footage archive after a disk moved](case-studies/footage-archive.md), [how the security audit was run](case-studies/security-audit-method.md) |
| [diagrams/](diagrams/) | the 12 V rack power shelf |

Related: [shrimplab](https://github.com/malcolmsmccarthy/shrimplab) (aquarium monitor firmware, bridge and schema),
[shrimplab-docs](https://github.com/malcolmsmccarthy/shrimplab-docs) (its engineering documents) and
[live-edit-indicator](https://github.com/malcolmsmccarthy/live-edit-indicator) (the VS Code extension through which I
approve the agents' code changes).

## License

[CC BY 4.0](LICENSE). © 2026 Malcolm McCarthy.
