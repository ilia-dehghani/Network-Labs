# HSRP with Router-on-a-Stick

![Topology](Screenshot%202026-12-31%20151054.png)

HSRP combined with router-on-a-stick (ROAS). Both routers forward traffic, each for a different VLAN, and each backs up the other.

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

## Design

| VLAN | Active | Standby |
|---|---|---|
| 10 | R1 | R2 |
| 20 | R2 | R1 |

- R1 and R2 perform the inter-VLAN routing
- SW3 is the distribution switch and does no routing
- SW1 and SW2 are access switches, two VPCS hosts each

## Verification

- `show standby brief` on R1 and R2
- Shut down one router's `e0/0` and check that the other becomes active for both VLANs

## Files

| File | Description |
|---|---|
| `HSRP_ROAS.unl` | PNETLab lab topology |
| Screenshot (`.png`) | Topology diagram |

## Import through the file system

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
