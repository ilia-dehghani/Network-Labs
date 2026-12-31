# Cisco Enterprise Networking Labs

Five PNETLab labs on two problems that come up in enterprise networks: keeping the default gateway available, and connecting sites securely over a shared path.

## Labs

| Lab | Focus | Technologies |
|---|---|---|
| [HSRP](HSRP/) | Active/standby gateway redundancy | HSRP, Layer 3 switching |
| [HSRP with ROAS](HSRP-ROAS/) | Per-VLAN load sharing | HSRP, 802.1Q, inter-VLAN routing |
| [GLBP](GLBP/) | Active-active gateways | GLBP weighted load balancing |
| [GLBP tracking](GLBP-Dependency/) | Failure-aware forwarding | GLBP, object tracking |
| [IPSec VPN](IPSec/) | Secure site-to-site connectivity | IPSec, NAT, NAT exemption |

## Skills demonstrated

- Designing redundant first-hop gateways and comparing HSRP with GLBP
- Segmenting a LAN with VLANs and routing between them
- Combining VPN encryption with address translation

## HSRP and GLBP at a glance

| | HSRP | GLBP |
|---|---|---|
| Forwarding routers per group | One | Up to four |
| Load sharing | Across several groups | Within one group |
| Virtual MAC addresses | One per group | One per forwarder |

## Environment

PNETLab with Cisco IOL images and VPCS hosts. Each lab's README lists its prerequisites, deployment steps and test plan.

## Repository structure

Each lab folder holds a `README.md`, the `.unl` topology and a topology screenshot.
