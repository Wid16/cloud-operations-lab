# Architecture

This is the topology used for the **pre-backup acceptance run**. It separates two client networks from a service network, with one Linux router enforcing policy between them. The temporary backup path is not part of this topology.

![GNS3 topology showing access ports and the router trunk](../topology/network-topology.png)

## Layer 2 and addressing

SW1 port 3 is an 802.1Q trunk to R1 `ens3`, with native VLAN 1. R1 uses tagged subinterfaces for VLANs 10, 20 and 30; untagged `ens3` has no lab IPv4 address. SRV1 receives untagged frames on its access link, so its static address is on `ens3` rather than a VLAN subinterface.

| VLAN | SW1 access ports and endpoints | Network | R1 subinterface / gateway | Assignment |
|---|---|---|---|---|
| 10 | Port 0 → PC1 | `10.77.10.0/24` | `vlan10` / `10.77.10.1` | PC1 reserved `10.77.10.10`; pool `10.77.10.100–149`. |
| 20 | Port 1 → PC2; port 4 → PC3 | `10.77.20.0/24` | `vlan20` / `10.77.20.1` | PC2 reserved `10.77.20.10`; pool `10.77.20.100–149`; PC3 observed at `.100`. |
| 30 | Port 2 → SRV1 | `10.77.30.0/24` | `vlan30` / `10.77.30.1` | SRV1 static `10.77.30.10`; no DHCP pool. |

The [R1 Netplan file](../configs/r1/netplan/99-lab-network.yaml) defines the tagged interfaces, and the [routing sysctl](../configs/r1/sysctl.d/99-lab-routing.conf) persists IPv4 forwarding. The [SRV1 Netplan file](../configs/srv1/netplan/99-lab-network.yaml) sets the server's default route via R1. PC2 and PC3 are in the same broadcast domain, so their local traffic stays on SW1 and does not pass through R1's forward chain.

## From lease to application response

![DNS query and HTTP request and response through R1 and the NGINX proxy](../topology/request-flow.png)

1. **Address assignment:** [Kea](../configs/r1/kea/kea-dhcp4.conf) listens directly on R1's two client VLAN interfaces. DHCP stays local to the client segment; no relay is needed. The reservation or pool entry supplies an address, the local gateway and DNS server `10.77.30.10`.
2. **Name lookup:** The DNS query travels through R1 to [dnsmasq](../configs/srv1/dnsmasq.conf) on SRV1. The lab-only record `web.lab.test` points to `10.77.30.10`; dnsmasq binds that address, leaving the system resolver's loopback listeners alone.
3. **HTTP routing:** For a different subnet, a client sends the frame to its R1 gateway's MAC, but retains SRV1 as the destination IP. R1 forwards permitted TCP 80 to VLAN 30; SW1 delivers the frame untagged to SRV1. Established replies are permitted by the [nftables ruleset](../configs/r1/nftables.conf).
4. **Application forwarding:** [Compose](../app/compose.yaml) publishes `10.77.30.10:80` for `proxy`. The [proxy vhost](../app/proxy/conf.d/default.conf) connects to `http://web:8080` by Compose service name, not by a fixed container IP. The [backend vhost](../app/web/default.conf) serves the static site and its custom 404. The proxy serves a custom 502 but has no custom 504 page.

The proxy and backend share the default Compose bridge network. Only the proxy has a host port mapping; the backend listens on `8080` inside the bridge. Container addresses can change when a service is recreated.

## Traffic boundaries

| Path | Policy or result |
|---|---|
| Client → own R1 gateway, ICMP echo | R1 `input` allows gateway pings on VLANs 10 and 20. |
| Client VLANs → SRV1 TCP/UDP 53 and TCP 80 | R1 `forward` permits these service ports. Client name resolution and TCP 80 reachability were observed; R1-originated TCP DNS does not prove client TCP DNS forwarding. |
| Client VLANs → SRV1 ICMP or TCP 8080 | Not allowed by `forward`; TCP 8080 also has no host port mapping. A timeout here is not evidence that HTTP on port 80 is down. |
| PC1 ↔ PC2 ICMP | Routed client-to-client traffic defaults to drop; PC1 → PC2 echo requests have a dedicated counter. |
| SRV1 → R1 TCP 22 on VLAN 30 | Explicit R1 `input` exception allows management from SRV1's lab IP. R1 → SRV1 is R1-originated `output`, not client forwarding. [R1](../configs/r1/ssh/00-cloudlab.conf) and [SRV1](../configs/srv1/ssh/00-cloudlab.conf) enforce a designated login user and disable password, keyboard-interactive and root login. |
| Windows → GNS3 VM → SRV1 | Temporary SSH jump-host path to SRV1's NAT address for backup transfer, separate from the normal service path. See [backup and recovery](backup-and-recovery.md). |

## Design choices and limits

- **One trunk and one router** use fewer guest NICs and put routed policy in one place. They also make R1 and its trunk single points of failure and leave same-VLAN isolation outside R1's control.
- **One server IP for DNS and the HTTP entry point** keeps naming and routing simple. A failure of SRV1 can take both services down. There is no TLS, HA, external DNS forwarding or production exposure in this lab.
- **A separate backend with no host port** makes the reverse proxy the only web ingress. Service-name addressing avoids hard-coded container IPs, but the proxy may need a reload after backend recreation to pick up a changed address. `depends_on` orders startup, not readiness; `restart: unless-stopped` is not a health check or failover mechanism.
- **IPv4 default drop** is scoped to R1's `table ip filter`; it is not IPv6 enforcement or a host-wide security assessment. Pre-backup acceptance and a successful transfer do not establish post-backup connectivity or key cleanup.

Continue with [implementation](implementation.md), [validation](validation.md), [troubleshooting](troubleshooting.md), the [backup record](backup-and-recovery.md), or the [evidence index](../evidence/README.md). Return to the [portfolio overview](../README.md).
