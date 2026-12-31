# Site-to-Site IPSec VPN with NAT Exemption

Two LANs are connected across a routed path of four routers. R1 and R4 are the VPN endpoints and also perform NAT, while R2 and R3 act as transit routers. Traffic between the LANs is encrypted and excluded from translation; other traffic is translated.

## Objectives

- Build an IPSec tunnel between two edge routers
- Run NAT and VPN together on the same device
- Verify that only LAN-to-LAN traffic is encrypted

## Topology

![Topology](Screenshot%202026-12-31%20151342.png)

## Background

IPSec protects traffic in two stages: **IKE phase 1** authenticates the peers and builds a secure management channel, and **phase 2** negotiates the security associations that encrypt data. On IOS, NAT is applied before encryption on outbound traffic, so VPN traffic must be excluded from NAT to keep matching the encryption policy.

## Design

- IPSec lets hosts in the two LANs reach each other across R2 and R3
- NAT lets hosts reach the routers along the path, for example `3.3.3.2` and `2.2.2.1`
- NAT exemption keeps LAN-to-LAN traffic from being translated, so it still matches the VPN

## Addressing

| Site | LAN |
|---|---|
| Left (behind R1) | 192.168.10.0/24 |
| Right (behind R4) | 192.168.20.0/24 |

## Device inventory

| Node | Type | Image | RAM |
|---|---|---|---|
| R1 | Cisco IOL | `L3-ADVENTERPRISEK9-M-15.4-2T.bin` | 1024 MB |
| R2 | Cisco IOL | `L3-ADVENTERPRISEK9-M-15.4-2T.bin` | 1024 MB |
| R3 | Cisco IOL | `L3-ADVENTERPRISEK9-M-15.4-2T.bin` | 1024 MB |
| R4 | Cisco IOL | `L3-ADVENTERPRISEK9-M-15.4-2T.bin` | 1024 MB |
| VPC5 | VPCS host | Built in | 128 MB |
| VPC6 | VPCS host | Built in | 128 MB |

## Cabling

| Endpoint A | Endpoint B |
|---|---|
| R1 `e0/0` | VPC5 `eth0` |
| R1 `e0/1` | R2 `e0/0` |
| R2 `e0/1` | R3 `e0/0` |
| R3 `e0/1` | R4 `e0/1` |
| R4 `e0/0` | VPC6 `eth0` |

## Prerequisites

PNETLab with the following files in `/opt/unetlab/addons/iol/bin/`:

| File | Used by |
|---|---|
| `i86bi_linux_l2-adventerprisek9-15.2c.bin` | Not used in this lab |
| `i86bi-linux-l2-adventerprisek9-15.2c.bin` | Not used in this lab |
| `i86bi_linux_l2-adventerprisek9-ms.SSA.high_iron_20170202.bin` | Not used in this lab |
| `L2-ADVIPSERVICESK9-M-15.2-IRON-20170202.bin` | Not used in this lab |
| `L3-ADVENTERPRISEK9-M-15.2-M5.3.bin` | Not used in this lab |
| `L3-ADVENTERPRISEK9-M-15.4-2T.bin` | R1, R2, R3, R4 |
| `iourc` | All IOL nodes (license) |
| `keepalive.pl` | Helper script |

The images and license are not included in this repository. Use your own licensed copies. VPCS is built into PNETLab.

## Deployment

1. From your computer, in this lab's folder, copy the lab to the PNETLab server:

   ```bash
   scp VPN.unl root@<pnetlab-ip>:/opt/unetlab/labs/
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
| Tunnel traffic | Ping VPC6 from VPC5 | Replies received |
| Phase 1 | `show crypto isakmp sa` | State `QM_IDLE` (IKEv1) |
| Phase 2 | `show crypto ipsec sa` | Encrypt and decrypt counters increase |
| NAT | Ping a transit router, then `show ip nat translations` | A translation entry for the host |
| NAT exemption | Ping between LANs, then check translations | No entry for LAN-to-LAN traffic |

## Possible extensions

- Move to IKEv2
- Replace the crypto map with a virtual tunnel interface to carry a routing protocol
- Use certificates instead of a shared key
