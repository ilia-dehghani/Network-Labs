# Per-VLAN Load Sharing with HSRP and Router-on-a-Stick

Two routers perform inter-VLAN routing over 802.1Q trunks and run one HSRP group per VLAN. Each router is the active gateway for one VLAN and the standby for the other, so both forward traffic while still backing each other up.

## Objectives

- Route between VLANs with router subinterfaces
- Share the load by placing each VLAN's active gateway on a different router
- Keep both VLANs reachable when one router fails

## Topology

![Topology](Screenshot%202026-12-31%20151054.png)

## Background

With router-on-a-stick, one physical router interface carries several VLANs, each on its own 802.1Q subinterface. Running a separate HSRP group on each subinterface lets priority choose a different active router per VLAN.

## Design

| VLAN | Active | Standby |
|---|---|---|
| 10 | R1 | R2 |
| 20 | R2 | R1 |

- R1 and R2 perform the inter-VLAN routing
- SW3 is the distribution switch and does no routing
- SW1 and SW2 are access switches, two VPCS hosts each

## Device inventory

| Node | Type | Image | RAM |
|---|---|---|---|
| SW1 | Cisco IOL | `L2-ADVIPSERVICESK9-M-15.2-IRON-20170202.bin` | 1024 MB |
| SW2 | Cisco IOL | `L2-ADVIPSERVICESK9-M-15.2-IRON-20170202.bin` | 1024 MB |
| SW3 | Cisco IOL | `i86bi_linux_l2-adventerprisek9-ms.SSA.high_iron_20170202.bin` | 1024 MB |
| R1 | Cisco IOL | `L3-ADVENTERPRISEK9-M-15.2-M5.3.bin` | 1024 MB |
| R2 | Cisco IOL | `L3-ADVENTERPRISEK9-M-15.2-M5.3.bin` | 1024 MB |
| VPC | VPCS host | Built in | 128 MB |
| VPC7 | VPCS host | Built in | 128 MB |
| VPC8 | VPCS host | Built in | 128 MB |
| VPC9 | VPCS host | Built in | 128 MB |

## Cabling

| Endpoint A | Endpoint B |
|---|---|
| SW1 `e0/0` | SW3 `e0/0` |
| SW1 `e0/1` | VPC `eth0` |
| SW1 `e0/2` | VPC7 `eth0` |
| SW2 `e0/0` | SW3 `e0/1` |
| SW2 `e0/1` | VPC8 `eth0` |
| SW2 `e0/2` | VPC9 `eth0` |
| SW3 `e0/2` | R1 `e0/0` |
| SW3 `e0/3` | R2 `e0/0` |
| R1 `e0/1` | NAT cloud (external network) |
| R2 `e0/1` | NAT cloud (external network) |

## Prerequisites

PNETLab with the following files in `/opt/unetlab/addons/iol/bin/`:

| File | Used by |
|---|---|
| `i86bi_linux_l2-adventerprisek9-15.2c.bin` | Not used in this lab |
| `i86bi-linux-l2-adventerprisek9-15.2c.bin` | Not used in this lab |
| `i86bi_linux_l2-adventerprisek9-ms.SSA.high_iron_20170202.bin` | SW3 |
| `L2-ADVIPSERVICESK9-M-15.2-IRON-20170202.bin` | SW1, SW2 |
| `L3-ADVENTERPRISEK9-M-15.2-M5.3.bin` | R1, R2 |
| `L3-ADVENTERPRISEK9-M-15.4-2T.bin` | Not used in this lab |
| `iourc` | All IOL nodes (license) |
| `keepalive.pl` | Helper script |

The images and license are not included in this repository. Use your own licensed copies. VPCS is built into PNETLab.

## Deployment

1. From your computer, in this lab's folder, copy the lab to the PNETLab server:

   ```bash
   scp HSRP_ROAS.unl root@<pnetlab-ip>:/opt/unetlab/labs/
   ```

2. On the PNETLab server, fix the permissions:

   ```bash
   /opt/unetlab/wrappers/unl_wrapper -a fixpermissions
   ```

3. Refresh the PNETLab web interface and open the lab.

If an image name differs on your server, edit the node and select one you have, with the lab stopped.

## Test plan

| Scenario | Action | Expected result |
|---|---|---|
| Normal operation | `show standby brief` | R1 Active for VLAN 10, R2 Active for VLAN 20 |
| Trunking | `show interfaces trunk` on SW3 | VLANs 10 and 20 are allowed towards both routers |
| Inter-VLAN routing | Ping between hosts in different VLANs | Replies received |
| Router failure | Shut down R1 `e0/0` | R2 becomes Active for both VLANs |

## Possible extensions

- Track the uplinks
- Add HSRP authentication
- Add a second distribution switch to remove SW3 as a single point of failure
