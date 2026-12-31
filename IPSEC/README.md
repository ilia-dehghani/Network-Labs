# Site-to-Site IPSec VPN with NAT

![Topology](Screenshot%202026-12-31%20151342.png)

An IPSec VPN between two edge routers (R1 and R4), combined with NAT on the same routers.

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

## Addressing

| Site | LAN |
|---|---|
| Left (behind R1) | 192.168.10.0/24 |
| Right (behind R4) | 192.168.20.0/24 |

## Design

- IPSec lets hosts in the two LANs reach each other across R2 and R3
- NAT lets hosts reach the routers along the path, for example `3.3.3.2` and `2.2.2.1`
- NAT exemption keeps LAN-to-LAN traffic from being translated, so it still matches the VPN

## Verification

- Ping between VPC5 and VPC6
- `show crypto isakmp sa` and `show crypto ipsec sa` on R1 and R4
- `show ip nat translations` after pinging an intermediate router

## Files

| File | Description |
|---|---|
| `VPN.unl` | PNETLab lab topology |
| Screenshot (`.png`) | Topology diagram |

## Import through the file system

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
