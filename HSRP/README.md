# HSRP Gateway Redundancy

![Topology](Screenshot%202026-12-31%20150943.png)

Two routers provide a redundant gateway using HSRP. If R1 fails, R2 takes over as the active router.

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

- **R1:** active router
- **R2:** standby router
- **SW3:** core switch, performs the routing for the LAN
- **SW1, SW2:** access switches, two VPCS hosts each
- The links between the routers and SW3 are access ports, not trunks

## Limitation

R2 does not forward traffic while R1 is active. The VLANs are not defined on the routers, so the load is not shared between them per VLAN. See the `HSRP-ROAS` lab for a design that does this.

## Verification

- `show standby brief` on R1 and R2
- Shut down R1's `e0/0` and check that R2 becomes active

## Files

| File | Description |
|---|---|
| `HSRP.unl` | PNETLab lab topology |
| Screenshot (`.png`) | Topology diagram |

## Import through the file system

1. From your computer, in this lab's folder, copy the lab to the PNETLab server:

   ```bash
   scp HSRP.unl root@<pnetlab-ip>:/opt/unetlab/labs/
   ```

2. On the PNETLab server, fix the permissions:

   ```bash
   /opt/unetlab/wrappers/unl_wrapper -a fixpermissions
   ```

3. Refresh the PNETLab web interface and open the lab.

If an image name differs on your server, edit the node and select one you have, with the lab stopped.
