# GLBP with Interface Tracking

![Topology](Screenshot%202026-12-31%20151250.png)

All three routers are in one GLBP group, with weighting that depends on the state of other interfaces. If the tracked interfaces (`e0/1`, `e0/2`) on a router fail, that router stops being an Active Virtual Forwarder (AVF).

## Prerequisites

PNETLab with the following files in `/opt/unetlab/addons/iol/bin/`:

| File | Used by |
|---|---|
| `i86bi_linux_l2-adventerprisek9-15.2c.bin` | SW1 |
| `i86bi-linux-l2-adventerprisek9-15.2c.bin` | Not used in this lab |
| `i86bi_linux_l2-adventerprisek9-ms.SSA.high_iron_20170202.bin` | Not used in this lab |
| `L2-ADVIPSERVICESK9-M-15.2-IRON-20170202.bin` | Not used in this lab |
| `L3-ADVENTERPRISEK9-M-15.2-M5.3.bin` | R3 |
| `L3-ADVENTERPRISEK9-M-15.4-2T.bin` | R1, R2 |
| `iourc` | All IOL nodes (license) |
| `keepalive.pl` | Helper script |

The images and license are not included in this repository. Use your own licensed copies. VPCS is built into PNETLab.

## Limitation

Tracking watches line protocol only, not IP reachability. The tracked interfaces are not connected to anything in the topology and are there for demonstration.

## Verification

- `show glbp` and `show track` on the routers
- Shut down the tracked interfaces on one router and check its weighting and AVF state

## Files

| File | Description |
|---|---|
| `glbp_dependency.unl` | PNETLab lab topology |
| Screenshot (`.png`) | Topology diagram |

## Import through the file system

1. From your computer, in this lab's folder, copy the lab to the PNETLab server:

   ```bash
   scp glbp_dependency.unl root@<pnetlab-ip>:/opt/unetlab/labs/
   ```

2. On the PNETLab server, fix the permissions:

   ```bash
   /opt/unetlab/wrappers/unl_wrapper -a fixpermissions
   ```

3. Refresh the PNETLab web interface and open the lab.

If an image name differs on your server, edit the node and select one you have, with the lab stopped.
