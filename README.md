\# Cloud Operations Lab



A hands-on infrastructure and cloud operations project built using GNS3, Ubuntu Server, Linux networking, Docker Compose, and NGINX.



\## Project Overview



This project simulates a segmented infrastructure environment with centralized network services, security policies, containerized application deployment, and operational troubleshooting.



The objective is to demonstrate practical skills in infrastructure administration, network engineering, system security, application deployment, and service recovery.



\## Technologies



\- GNS3

\- VMware

\- Ubuntu Server

\- Netplan

\- IEEE 802.1Q VLANs

\- Kea DHCP

\- dnsmasq

\- nftables

\- OpenSSH

\- Docker and Docker Compose

\- NGINX

\- Git and GitHub



\## Network Architecture



| VLAN | Subnet | Gateway |

|---|---|---|

| VLAN 10 | 10.77.10.0/24 | 10.77.10.1 |

| VLAN 20 | 10.77.20.0/24 | 10.77.20.1 |

| VLAN 30 | 10.77.30.0/24 | 10.77.30.1 |



The application server (SRV1) operates within VLAN 30 at `10.77.30.10`.



The internal application is accessible through `web.lab.test`.



\## Implemented Features



\- VLAN segmentation and inter-VLAN routing

\- Centralized DHCP with static reservations and dynamic allocation

\- Internal DNS resolution

\- Stateful firewall policies

\- SSH public-key authentication and hardening

\- Containerized web application deployment

\- NGINX reverse proxy

\- Custom HTTP error pages

\- Application version upgrade from v1 to v2

\- Service restart policies and reboot persistence

\- Configuration backup and SHA-256 integrity verification

\- Secure file transfer through an SSH jump host



\## Operational Troubleshooting



The project includes practical troubleshooting scenarios involving:



\- Network connectivity and firewall restrictions

\- DNS resolution

\- HTTP 404 Not Found

\- HTTP 502 Bad Gateway

\- HTTP 504 Gateway Timeout

\- Backend service interruption and recovery

\- Container rebuilding and application upgrades

\- SSH authentication and connectivity



\## Repository Structure



```text

cloud-operations-lab/

├── app/

├── configs/

│   ├── r1/

│   └── srv1/

├── docs/

├── evidence/

└── topology/

```



\## Security Notice



This repository contains selected and sanitized configurations intended for educational and portfolio purposes. Private credentials, SSH private keys, virtual machine images, and original backup archives are excluded.



Configurations containing credential placeholders require environment-specific values before deployment.



\## Project Status



Core implementation and operational validation completed.



Configuration backups were successfully transferred to Windows and verified using SHA-256 checksums.



Post-backup topology restoration and regression testing remain pending.



\## Author



Wid16



Independent hands-on infrastructure and cloud operations portfolio project.

