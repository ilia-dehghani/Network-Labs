# Weighted Gateway Load Balancing with GLBP

Three routers form one Gateway Load Balancing Protocol (GLBP) group. Hosts use a single virtual IP address, while the group hands out different virtual MAC addresses so that all three routers forward traffic in proportion to their weights.

## Objectives

- Run active-active gateway redundancy with one virtual IP
- Distribute hosts unevenly according to router weight
- Observe how forwarding roles move after a failure

## Topology

![Topology](Screenshot%202026-12-31%20151211.png)

## Background

GLBP elects one **Active Virtual Gateway (AVG)**, which answers ARP requests for the virtual IP. Each forwarding router is an **Active Virtual Forwarder (AVF)** with its own virtual MAC. With weighted load balancing, the AVG hands out those MACs in proportion to each router's weight.

## Design

| Router | Weight | Approximate share of hosts |
|---|---|---|
| R1 | 200 | 44% |
| R2 | 150 | 33% |
| R3 | 100 | 22% |

The share applies to how ARP replies hand out virtual MAC addresses, not to traffic volume. With only two hosts, the ratio is not visible without repeated ARP requests.

## Device inventory

| Node | Type | Image | RAM |
|---|---|---|---|
| SW1 | Cisco IOL | `L2-ADVIPSERVICESK9-M-15.2-IRON-20170202.bin` | 1024 MB |
| SW3 | Cisco IOL | `L2-ADVIPSERVICESK9-M-15.2-IRON-20170202.bin` | 1024 MB |
| R1 | Cisco IOL | `L3-ADVENTERPRISEK9-M-15.4-2T.bin` | 1024 MB |
| R2 | Cisco IOL | `L3-ADVENTERPRISEK9-M-15.2-M5.3.bin` | 1024 MB |
| R3 | Cisco IOL | `L3-ADVENTERPRISEK9-M-15.2-M5.3.bin` | 1024 MB |
| VPC8 | VPCS host | Built in | 128 MB |
| VPC9 | VPCS host | Built in | 128 MB |

## Cabling

| Endpoint A | Endpoint B |
|---|---|
| SW1 `e0/0` | VPC8 `eth0` |
| SW1 `e0/1` | VPC9 `eth0` |
| SW1 `e0/2` | SW3 `e0/0` |
| SW3 `e0/1` | R1 `e0/0` |
| SW3 `e0/2` | R2 `e0/0` |
| SW3 `e0/3` | R3 `e0/0` |
| R1 `e0/1` | NAT cloud (external network) |
| R2 `e0/1` | NAT cloud (external network) |
| R3 `e0/1` | NAT cloud (external network) |

## Prerequisites

PNETLab with the following files in `/opt/unetlab/addons/iol/bin/`:

| File | Used by |
|---|---|
| `i86bi_linux_l2-adventerprisek9-15.2c.bin` | Not used in this lab |
| `i86bi-linux-l2-adventerprisek9-15.2c.bin` | Not used in this lab |
| `i86bi_linux_l2-adventerprisek9-ms.SSA.high_iron_20170202.bin` | Not used in this lab |
| `L2-ADVIPSERVICESK9-M-15.2-IRON-20170202.bin` | SW1, SW3 |
| `L3-ADVENTERPRISEK9-M-15.2-M5.3.bin` | R2, R3 |
| `L3-ADVENTERPRISEK9-M-15.4-2T.bin` | R1 |
| `iourc` | All IOL nodes (license) |
| `keepalive.pl` | Helper script |

The images and license are not included in this repository. Use your own licensed copies. VPCS is built into PNETLab.

## Deployment

1. From your computer, in this lab's folder, copy the lab to the PNETLab server:

   ```bash
   scp glbp.unl root@<pnetlab-ip>:/opt/unetlab/labs/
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
| Normal operation | `show glbp brief` | One AVG and three forwarders |
| Host view | `show arp` on a VPCS host | A GLBP virtual MAC for the gateway |
| Router failure | Shut down one router's `e0/0` | Another router takes over its virtual MAC and hosts keep connectivity |

## Possible extensions

- Add interface tracking to lower weights when an uplink fails
- Add GLBP authentication
- Add more hosts to show the distribution
