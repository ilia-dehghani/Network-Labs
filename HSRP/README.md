# First-Hop Redundancy with HSRP

A campus-style LAN in which two edge routers present one virtual default gateway using the Hot Standby Router Protocol (HSRP). A Layer 3 core switch routes for the access layer, and both routers have an uplink to an external network through NAT clouds.

## Objectives

- Provide a gateway that survives the loss of the active router
- Separate the access, core and edge roles
- Observe HSRP state changes during failover and recovery

## Topology

![Topology](Screenshot%202026-12-31%20150943.png)

## Background

HSRP is a Cisco protocol in which routers in a group share a virtual IP and MAC address. The **active** router forwards traffic sent to that address and the **standby** router takes over when hello messages stop arriving (by default, hello 3 s and hold 10 s). Priority decides the election, and a recovered router takes the active role back only if preemption is enabled.

## Design

- **R1:** active router
- **R2:** standby router
- **SW3:** core switch, performs the routing for the LAN
- **SW1, SW2:** access switches, two VPCS hosts each
- The links between the routers and SW3 are access ports, not trunks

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
   scp HSRP.unl root@<pnetlab-ip>:/opt/unetlab/labs/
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
| Normal operation | `show standby brief` | R1 is Active, R2 is Standby |
| Gateway failure | Shut down R1 `e0/0` | R2 becomes Active after the hold time |
| Recovery | Re-enable R1 `e0/0` | R1 reclaims the role if preemption is enabled |

## Known limitations

R2 does not forward traffic while R1 is active. The VLANs are not defined on the routers, so the load is not shared between them per VLAN. See the `HSRP-ROAS` lab for a design that does this.

## Possible extensions

- Track the uplink so that losing `e0/1` also triggers failover
- Add HSRP authentication
- Tune timers for faster convergence
