# GLBP Weighting with Interface Tracking

This lab isolates one GLBP behavior: tying a router's forwarding eligibility to the state of other interfaces. Three routers share a LAN segment, and failures of the tracked interfaces reduce a router's ability to act as a forwarder.

## Objectives

- Link GLBP weighting to tracked objects
- Make a router give up its forwarder role when its tracked interfaces fail
- Observe recovery when the interfaces return

## Topology

![Topology](Screenshot%202026-12-31%20151250.png)

## Background

Each GLBP router has a weighting. A tracked object that goes down subtracts a set amount from it. When the weighting falls below the lower threshold, the router stops being an AVF, and it resumes once the weighting rises above the upper threshold.

## Design



## Device inventory

| Node | Type | Image | RAM |
|---|---|---|---|
| R1 | Cisco IOL | `L3-ADVENTERPRISEK9-M-15.4-2T.bin` | 1024 MB |
| R2 | Cisco IOL | `L3-ADVENTERPRISEK9-M-15.4-2T.bin` | 1024 MB |
| SW1 | Cisco IOL | `i86bi_linux_l2-adventerprisek9-15.2c.bin` | 1024 MB |
| R3 | Cisco IOL | `L3-ADVENTERPRISEK9-M-15.2-M5.3.bin` | 1024 MB |

## Cabling

| Endpoint A | Endpoint B |
|---|---|
| R1 `e0/0` | SW1 `e0/0` |
| R2 `e0/0` | SW1 `e0/1` |
| SW1 `e0/2` | R3 `e0/0` |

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

## Deployment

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

## Test plan

| Scenario | Action | Expected result |
|---|---|---|
| Normal operation | `show glbp` and `show track` | Tracked objects are up and routers forward |
| Tracked failure | Shut down `e0/1` and `e0/2` on one router | Weighting drops and that router gives up its AVF role |
| Recovery | Re-enable the interfaces | Weighting is restored |

## Known limitations

Tracking watches line protocol only, not IP reachability. The tracked interfaces are not connected to anything in the topology and are there for demonstration.

## Possible extensions

- Track IP reachability with IP SLA, since line protocol alone misses upstream failures
- Cable the tracked interfaces to real uplinks
