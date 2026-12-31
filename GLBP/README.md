# GLBP Weighted Load Balancing

![Topology](Screenshot%202026-12-31%20151211.png)

R1, R2 and R3 form one GLBP group and share a virtual gateway using weighted load balancing.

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

## Weights

| Router | Weight | Approximate share of hosts |
|---|---|---|
| R1 | 200 | 44% |
| R2 | 150 | 33% |
| R3 | 100 | 22% |

The share applies to how ARP replies hand out virtual MAC addresses, not to traffic volume. With only two hosts, the ratio is not visible without repeated ARP requests.

## Verification

- `show glbp brief` and `show glbp` on the routers
- `show arp` on a VPCS host to see which virtual MAC it received

## Files

| File | Description |
|---|---|
| `glbp.unl` | PNETLab lab topology |
| Screenshot (`.png`) | Topology diagram |

## Import through the file system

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
