# Cloud Operations Lab

I built and operated an isolated GNS3 lab that takes a client from a DHCP lease to an HTTP response. The project demonstrates how to segment a network, publish only the required service, diagnose failures across layers, and verify a configuration backup off-host.

## Key results

- **VLAN segmentation:** Five ICMP echo requests from PC1 to PC2 timed out, and the matching firewall drop counter increased by five packets.
- **Reboot persistence:** After reboot, an HTTP request from R1 returned `200 OK` and served the v2 site.
- **Backup integrity:** SHA-256 checksums matched for all three archives transferred to Windows. A full restore was not tested.

The lab passed guided practical acceptance before backup. These results do not imply that the topology is currently restored.

## What I built

| Component | Role |
|---|---|
| GNS3, VMware, QEMU and VPCS | Run the virtual switch, two Ubuntu Server 24.04.4 LTS guests and three lightweight clients. |
| SW1 and R1 | SW1 separates the client and server VLANs. R1 uses 802.1Q subinterfaces (Netplan), Linux IPv4 forwarding and stateful nftables policy to route only approved traffic. |
| Kea on R1 | Gives clients reserved or dynamic IPv4 addresses, their VLAN gateway, and the lab DNS address. |
| dnsmasq and Docker Compose on SRV1 | Resolve `web.lab.test` locally and run an NGINX frontend proxy plus a separate NGINX static-site backend. |
| OpenSSH | Restricts guest logins to designated users with public-key authentication; provides a separate, temporary path for off-host backup transfer. |

## Topology and request path

![Pre-backup GNS3 topology with three VLANs and an 802.1Q trunk to R1](topology/network-topology.png)

| VLAN | Subnet | R1 gateway | Endpoints |
|---|---|---|---|
| 10 | `10.77.10.0/24` | `10.77.10.1` | PC1 reserved `10.77.10.10`; dynamic pool `.100–.149`. |
| 20 | `10.77.20.0/24` | `10.77.20.1` | PC2 reserved `10.77.20.10`; PC3 received `10.77.20.100` from `.100–.149`. |
| 30 | `10.77.30.0/24` | `10.77.30.1` | SRV1 static `10.77.30.10`; no DHCP pool. |

A client gets its lease from **Kea on R1**. It queries **dnsmasq on SRV1** through R1 for `web.lab.test`, then connects to **SRV1 TCP 80**, the only Compose port published on the host. The proxy forwards to **`web:8080`** by service name on the Compose network. The backend port is not published. See the [request-flow diagram](topology/request-flow.png) and [architecture](docs/architecture.md) for permitted, denied and administrative paths.

## What the checks showed

- **Addressing:** Client leases matched Kea logs and the lease file. PC1 and PC2 used reservations, while PC3 used the dynamic pool.
- **Segmentation:** Five PC1-to-PC2 pings timed out and increased the matching drop counter by **5 packets / 420 bytes**. PC3 could still ping PC2 on the same VLAN. Expected client ICMP timeouts to SRV1 did not prevent DNS or TCP 80 access.
- **Access:** Guest key logins succeeded and password-only login attempts were rejected. R1 got the expected DNS answer over UDP and TCP, and `NXDOMAIN` for a missing name. VPCS clients resolved `web.lab.test` and tested transport reachability; the HTTP status checks ran on R1.
- **Deployment and recovery:** I rebuilt only the backend for v2, recovered the app after separate controlled `502` and `504` exercises, recreated the stack from local images, and checked that the services returned after reboot.

![R1 firewall counter after five denied PC1-to-PC2 echo requests](evidence/03-security/02-firewall-drop-counters.png)

## Troubleshooting and backup highlights

Syntax validation did not catch a VLAN interface typo in a DNS forwarding rule; inspecting the loaded rules did. On SRV1, binding dnsmasq to the lab IP resolved the port-53 conflict without disabling `systemd-resolved`. Proxy logs distinguished a wrong upstream port with **connection refused** (`502`) from a stopped backend with **upstream timeout** (`504`); the fixes were to restore the port and restart the backend, respectively.

For backup, I transferred **seven files** to Windows with SCP via the GNS3 VM over a temporary NAT segment. Windows SHA-256 checks matched all **three configuration/application archives**. That verifies the received archive bytes, not a restore or authenticated backup provenance.

## Repository structure

| Path | Contents |
|---|---|
| [`configs/r1/`](configs/r1/) and [`configs/srv1/`](configs/srv1/) | Selected guest networking and service configurations. |
| [`app/`](app/) | Compose file, NGINX configurations, static site and error pages. |
| [`docs/`](docs/) and [`topology/`](topology/) | Build and operations notes; topology and request-flow diagrams. |
| [`evidence/`](evidence/) | Selected evidence and captions. |

## Read further

- **Build:** [Architecture](docs/architecture.md) · [Implementation and configuration files](docs/implementation.md)
- **Operate:** [Troubleshooting](docs/troubleshooting.md) · [Validation](docs/validation.md) · [Evidence index](evidence/README.md)
- **Recover:** [Backup and recovery](docs/backup-and-recovery.md)

**Limits:** This is a single-instance, IPv4-only lab with internal HTTP, not a production or high-availability deployment. Client TCP DNS forwarding was not isolated as a separate test. The repository contains selected configs and app source, not VM images, raw backups or private keys. Full restore was not tested; post-backup reconnection and regression testing, and verification of temporary SSH authorization removal, remain deferred.

**AI assistance:** I built and tested the lab; an AI assistant also helped with configuration syntax and troubleshooting. It also helped draft and edit this documentation, render the topology and request-flow diagrams, and review the repository before publication. I checked the written results.
